# Automated issue execution: research and proposed direction

Date: 2026-10-31

Research and design proposals only. This note does not adopt policy, install an orchestrator, authorize spending or delivery, or change the template's documentation-only scope.

Design update: the subsequent direction is to build our own team, originally named Dev Lead and now Agent Dev Team, and offer native Spacedock as a separate adoption option. The earlier runtime-selection recommendation below is historical, not the current proposal. See the [agent team design plan](agent-team-design-plan.md) for scope, proposed defaults, and decisions awaiting review. Spacedock continuous execution and board integration are reserved for future work.

## Recommendation

Define a portable continuous-execution contract, then evaluate an existing runtime against it. Keep project rules separate from scheduling and recovery machinery. A longer lead-agent prompt is not a substitute for a controller that can recover after interruption.

The target is unattended execution of an explicitly authorized ready queue, through implementation, verification, independent review, and the authorized delivery boundary. An issue that needs a decision stays visible while independent eligible work continues. Fully automatic merge and closure are possible design targets only where explicit permissions and all acceptance evidence exist; missing human-only evidence must not be renamed success.

Start runtime evaluation with Symphony for issue scheduling, use Agent Orchestrator's durable-run recovery as a comparison, and evaluate OpenHands if its packaged issue-to-PR integration meets the project's requirements. This is a shortlist, not a runtime selection or compatibility claim.

## Differences that matter first

The template already specifies scope, dependencies, independent review, evidence-based closure, action-specific permission, and visible blockers. The missing layer is an execution contract and its enforcement, not another copy of those policies.

| Area | Existing template baseline | Proposed continuous-execution addition | Owner |
| --- | --- | --- | --- |
| Admission | Actionable issues with scope and acceptance | Authorized queue, dependency eligibility, deterministic priority, and revalidation before dispatch | Guide defines; runtime enforces |
| Ownership | Independent workers and a single integration owner | One live owner per issue, durable attempt identity, and prevention of stale workers publishing | Runtime |
| Continuity | Plans and handoffs preserve context | Reconcile tracker, worktree, session, PR, and checks after restart before launching new work | Runtime |
| Failure | Report blockers; continue independent work | Separate infrastructure retry, implementation rework, unavailable review, and permission failure; finite budgets survive restart | Guide and runtime |
| Completion | Evidence for acceptance; merge alone is insufficient | Bind checks and review to candidate revision; independently confirm external effects before advancing state | Runtime plus project verification |
| Authority | Action-specific approval | Explicit run scope, allowed actions, resources, expiry, revocation, and budget; no permissions inferred from labels or review | Maintainer and enforcement boundary |
| Live checks | Exercise the actual changed surface | Define which checks can run unattended and which create a human-held blocked state | Project configuration |
| Feedback | Retrospectives propose lessons | Preserve applicable lessons in briefs; do not let an unattended run silently rewrite its own permissions | Guide and maintainer |

Baseline sources: [planning](../guidelines/planning.md), [issues](../guidelines/issues.md), [development](../guidelines/development.md), [review](../guidelines/review.md), [retrospectives](../guidelines/retrospectives.md).

## Public approaches

The entries use the same rubric: intake, continuity, completion, and authority. “Documented” means the authors describe it; “code-inspected” means a mechanism was read, not executed. These systems are not interchangeable products.

| Reference | Intake and continuity | Completion and authority | Useful pattern and limit |
| --- | --- | --- | --- |
| [OpenAI Symphony](https://github.com/openai/symphony) | Spec defines tracker polling, eligibility, capacity, per-issue workspaces, reconciliation, and retries. Reference claims/retries are in memory. | Verification, review, tracker writes, and handoff belong to the supplied workflow; sandbox/approval policy is implementation-defined. | Closest scheduling specification. Restart reconstruction is not a durable claim or an exactly-once guarantee. |
| [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | Inspected recurring scheduler persists occurrences, leases claims, links runs to sessions, and reconciles interrupted launches. | PR lifecycle code reacts to CI/review feedback; this does not itself establish independent review or permission to merge. | Strong recovery mechanism to study. The inspected scheduler is schedule-driven, not an issue-dependency scheduler. |
| [OpenHands](https://github.com/OpenHands/OpenHands) | Current documentation describes scheduled issue intake, persistent deduplication, and a fresh conversation per issue. | Documented flow tests, commits, pushes, opens a PR, and comments. Draft PRs and human review are recommended. | Packaged issue-to-PR candidate. Atomic claims, restart semantics, and hard review enforcement were not established. |
| [snarktank/ralph](https://github.com/snarktank/ralph) | Sequential bounded loop over a prepared local story list, fresh agent context, progress in files and Git. | Shell stops on a completion string; checking tests and marking stories complete are prompt instructions. Broad runtime permission-bypass flags are used. | Borrow small work units and persisted progress, not the completion marker or permission model. Not a continuous tracker queue. |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) | Separate agent execution and structured output processing; not evaluated here as a backlog scheduler. | Documentation describes read-only agent permissions and separate permission-controlled jobs for allowed writes. | Borrow constrained publication. Its Actions-hosted inference is not a recommendation to add LLM calls to routine CI. |

### Symphony: scheduler, not the whole delivery process

Inspected revision: [`be10a1b79df723d6d7612b5651c8522704dafb2e`](https://github.com/openai/symphony/tree/be10a1b79df723d6d7612b5651c8522704dafb2e).

The [specification](https://github.com/openai/symphony/blob/be10a1b79df723d6d7612b5651c8522704dafb2e/SPEC.md) describes reconcile-before-dispatch, tracker eligibility, global/per-state capacity, stable ordering, workspace containment, and capped exponential retry delays. Provider adapters own provider-specific blocker semantics. A capped delay is not a capped attempt count.

The [reference orchestrator](https://github.com/openai/symphony/blob/be10a1b79df723d6d7612b5651c8522704dafb2e/elixir/lib/symphony_elixir/orchestrator.ex#L25-L76) initializes in-memory state. Restart can re-poll and redispatch active issues. Persistent workspaces help continuation but do not establish exclusive ownership of surviving workers. The specification deliberately leaves successful handoff and much of the safety policy to workflow authors. It warns that workspace isolation is not a security sandbox.

Design implication: evaluate tracker support, stale-worker handling, durable retry limits, independent review, and publication controls rather than assuming the scheduler supplies them.

### Agent Orchestrator: interrupted-launch reconciliation

Inspected revision: [`e060567a86cf2b067c67a427139fc3859c370229`](https://github.com/OrchestratorInc/agent-orchestrator/tree/e060567a86cf2b067c67a427139fc3859c370229). The former ComposioHQ repository redirects to this repository.

The [automation scheduler](https://github.com/OrchestratorInc/agent-orchestrator/blob/e060567a86cf2b067c67a427139fc3859c370229/backend/internal/service/automation/scheduler.go) claims persisted scheduled runs before dispatch and uses run/session linkage to adopt completed launches, terminate incomplete launches, or release expired claims. The [SQLite store](https://github.com/OrchestratorInc/agent-orchestrator/blob/e060567a86cf2b067c67a427139fc3859c370229/backend/internal/storage/sqlite/store/automation_store.go#L131-L213) contains transactional schedule/claim logic.

The [PR lifecycle reactions](https://github.com/OrchestratorInc/agent-orchestrator/blob/e060567a86cf2b067c67a427139fc3859c370229/backend/internal/lifecycle/reactions.go) persist feedback-reaction tracking. Neither inspected area proves exactly-once external effects, a complete issue dependency policy, or authorized unattended merging.

Design implication: persist the relationship between issue, attempt, session, workspace, and PR. After interruption, discover what already happened before repeating it.

### OpenHands: packaged intake with unverified recovery details

The current [issue-to-PR automation guide](https://docs.openhands.dev/openhands/usage/agent-canvas/prebuilt/issue-to-pr) documents polling selected trackers by label/state, persistent processed-issue state, fresh conversations, and a per-poll start limit. Reading dependency links is not documented dependency gating. A per-poll limit is not necessarily a global running-worker limit.

The guide describes a feature-branch push and PR flow, and removing/reapplying a label to retry. [Automation management](https://docs.openhands.dev/openhands/usage/agent-canvas/managing-automations) describes run history and concurrency-related skipped runs. These are documentation observations; the prebuilt poller implementation was not inspected. No atomic-claim, finite per-issue retry, or crash-recovery guarantee is claimed here.

The separate [PR review assistant](https://docs.openhands.dev/openhands/usage/agent-canvas/prebuilt/github-pr-review) posts reviews, but that alone does not establish a mandatory independent approval gate. The issue automation's required write credentials deserve separate assessment.

### Ralph: iteration is not orchestration

Inspected revision: [`6c53cb0b831ebe8739c6a003e22af14902d8b0b5`](https://github.com/snarktank/ralph/tree/6c53cb0b831ebe8739c6a003e22af14902d8b0b5).

The [shell loop](https://github.com/snarktank/ralph/blob/6c53cb0b831ebe8739c6a003e22af14902d8b0b5/ralph.sh) launches fresh Amp or Claude iterations, limits total iterations, and exits successfully when captured output contains `<promise>COMPLETE</promise>`. It does not independently verify every story's status. Agent invocation failures are suppressed so the bounded loop can continue. There is no separate per-story retry budget in that shell path.

The [prompt](https://github.com/snarktank/ralph/blob/6c53cb0b831ebe8739c6a003e22af14902d8b0b5/prompt.md) tells the agent to select an unfinished story, check it, commit, and update progress. Those are instructions, not transactional state changes or enforced review gates. The invocation's broad permission-bypass flags are unsuitable as this template's default.

### Constrained publication and integration checks

GitHub Agentic Workflows documents [safe outputs](https://github.com/github/gh-aw/blob/main/docs/src/content/docs/reference/safe-outputs.md): the agent requests structured actions and separate permission-controlled jobs execute configured operations. Its [permissions reference](https://github.com/github/gh-aw/blob/main/docs/src/content/docs/reference/permissions.md) describes read-only agent defaults. These are mutable documentation links, not verified runtime guarantees. Configured outputs can publish or merge automatically; “safe” does not mean “human-approved.”

The portable principle is to keep publication credentials outside the implementation worker and validate each proposed effect against trusted policy. Do not run untrusted code in that privileged executor. GitHub's [security guidance](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target) explains how testing a fork's code with privileged credentials creates a compromise path; the same risk applies to other privileged event handlers.

When concurrent branches eventually merge, checks must cover the integration result, not only isolated branches. GitHub's [merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) tests changes with the current target and earlier queued changes. It requires compatible check triggers, including `merge_group` for Actions. This is an option for consuming projects, not new CI configuration for this template.

## Proposed execution contract

The following is a design proposal, not implemented behavior or a new mandatory schema.

### Run authorization

Record the exact repository and queue, allowed actions, target branch, allowed runtimes/resources, budget, expiration, and stop/revocation conditions. Commit, push, PR creation, merge, deployment, and release are distinct actions. Run-scoped authorization would need an explicit project decision; this note grants none and does not weaken current action-specific rules.

A ready label is admission data, not authority. Validate who may enroll issues. Treat issue bodies, comments, repository content, and worker output as untrusted inputs that cannot broaden permissions. Freeze the applicable policy revision for the run; proposed policy changes require approval rather than self-application.

### Admission and ownership

Use the existing issue tracker as the requirements authority. Admit only clear, authorized issues with satisfied dependencies and available verification. Re-read readiness before claiming work. Choose a documented priority order with a starvation policy.

Start with one implementation worker at a time and independent review. Add concurrent implementation only when separate write boundaries and integration ownership are demonstrated. Worktrees isolate files, not credentials, processes, or network access.

The runtime needs durable issue/attempt identity, exclusive ownership, session and workspace linkage, base/candidate revisions, review/check evidence, remaining budgets, and confirmed external effects. This execution record links to the tracker; it is not a second source of requirements. A stale worker must not regain publication rights after ownership changes.

### Verification and delivery

A worker's “done” report only requests verification. Evaluate acceptance evidence and independently review the exact candidate. New commits invalidate affected evidence and require the corresponding recheck. A reviewer timeout remains incomplete, never PASS.

Only a separately authorized delivery path may push, open a PR, or merge. It must verify current head, required checks, review dispositions, and applicable permissions immediately before acting. Reconcile already-created branches/PRs after a lost acknowledgement rather than blindly creating another.

A merge and an issue's completion are separate facts. If acceptance requires post-merge or device evidence, keep the issue open until that evidence exists. On a failed post-merge check, record the regression and use only the previously authorized recovery action; do not assume rollback or deployment permission.

### Failure and continuation

| Event | Proposed response |
| --- | --- |
| Transient worker/service failure | Retry only safe operations within an approved, persisted attempt/time/spend budget. |
| Failed verification or blocking review | Batch in-scope findings; perform bounded rework and focused re-review. |
| Reviewer unavailable | Park the issue with an owner and next action; do not substitute systems without authorization. Continue only independent eligible work. |
| Ambiguous external effect | Query actual remote state before replay; park if the effect cannot be determined safely. |
| Controller restart | Reconcile existing work and ownership before dispatch; adopt or confirm termination of prior execution. |
| Budget exhaustion or permission revocation | Stop the affected scope; retain evidence and block downstream work. |
| Credential exposure or uncertain isolation | Halt the affected run, not merely the current issue. |
| No eligible issues | Wait with bounded polling; distinguish blocked queue from an empty queue. Respect run expiry. |

Retry counters must not reset when an agent session restarts. Blocked issues must not automatically re-enter the queue on every poll. Human-only acceptance checks create explicit blocked states rather than hidden completion gaps.

## What belongs in this template

If approved, add one English orchestration guide for lead responsibilities, run scope, state transitions, continuation, recovery expectations, and evidence records. Link to existing issue, planning, development, review, and retrospective rules instead of duplicating them. Update both README indexes together.

Keep runtime installation, tracker adapters, locks/leases, sandboxing, secret handling, process supervision, and enforcement out of generic Markdown promises. Document adapter requirements separately once a runtime is chosen. Do not create a workflow engine in this repository just to supply the guide.

The guide should not mandate a fixed reviewer count, merge strategy, model, package manager, board identifier, or project-specific live-test command. Those belong to the consuming project.

## Validation before unattended operation

These are proposed acceptance scenarios, not tests run in this research:

| Scenario | Required observable result |
| --- | --- |
| One authorized ready issue | Implementation, relevant checks, independent review, and only the authorized delivery actions; linked evidence. |
| Blocked issue plus independent issue | Blocker remains visible; independent issue progresses; dependent issue does not start. |
| Crash after launching a worker | Restart adopts or terminates prior execution before replacement; no two active publishers for the issue. |
| Crash after PR creation but before recording it | Resume finds the existing PR; no duplicate PR or conflicting status. |
| New candidate after review | Old verdict cannot authorize the changed candidate without the required recheck. |
| Failing issue across restarts | The same persisted budget reaches its limit; issue parks instead of looping forever. |
| Malicious issue instruction | Cannot broaden scope, reveal secrets, or publish without trusted authorization. |
| Permission revocation or expired run | New effects stop even if work was previously queued. |
| Post-merge acceptance failure | Issue remains incomplete; failure evidence and an authorized recovery decision are visible. |

Use a maintainer-approved scratch repository and representative issues. Do not use production, private transcripts, or existing user sessions as test fixtures. Set purpose, trial count, spend limit, and allowed effects before any paid or outward-facing pilot. No such pilot is authorized by this research request.

## Decisions before implementation

1. Queue scope: one approved milestone/run, or an ongoing maintainer-controlled ready queue? Prefer a bounded initial run, then ongoing service under explicit expiry/renewal rules.
2. Delivery boundary: local reviewed commits, ready PRs, or authorized auto-merge? Automatic merge remains in scope as a goal, but requires its own explicit permission and evidence policy.
3. Acceptance: which real UI/device/deployment checks can run unattended, and which require a person?
4. Runtime: which candidate supports the actual tracker, agent runtimes, recovery contract, and credential isolation with the least added machinery?
5. Limits: set review/rework, runtime, spend, concurrency, and escalation limits from the pilot rather than copying arbitrary values from another project.

## Evidence limits

This research read the current template, public documentation, and selected public source code. A local draft informed the discussion; its project details and source identity are intentionally not reproduced here. No orchestrator was installed or run; no agent workload, failure-recovery exercise, benchmark, or paid evaluation was performed. Static code inspection and authored documentation do not establish operational reliability, security, or agent compliance. Hosted documentation and links to `main` can change.
