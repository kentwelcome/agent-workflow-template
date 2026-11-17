# Agent team design plan

Status: Instructional assets authored; document smoke checks and independent standards/spec reviews passed. Live execution and integration acceptance remain unverified.

Date: 2026-10-31

Naming update: this plan designed the team under the name Dev Lead. It is now Agent Dev Team, with runbooks under `teams/agent-dev/`. The text below uses the current name and paths; the design, roles, and decisions are unchanged.

## Review summary

Offer optional agent-team adoption: no team, or one of two team implementations:

- **Agent Dev Team:** our own lead, worker, and independent reviewer process. Its planned scope includes continuous issue execution and GitHub Projects or Linear monitoring and control.
- **Spacedock:** a project-specific workflow built with native Spacedock stages, workers, review, feedback, and gates. Continuous execution and board integration are reserved for future work in this option.

Both use the same project development policies. They do not share an execution engine, state schema, or control interface. The template now provides team runbooks; it does not provide a running team or evidence of operational support.

Current design: natural-language adoption, no team unless the user opts in, and at most one selected team per project with project-specific instructions linked from `AGENTS.md`. Keep user prompts short; agents apply the detailed runbooks and surface unresolved decisions and permissions. For Agent Dev Team, start with one explicitly launched lead and one implementation worker at a time; build GitHub Projects support before Linear, without removing Linear from delivery scope. For Spacedock, establish a preparation-only native authoring and validation path for the selected installation before use.

The maintainer authorized implementing the reusable assets described here. That instruction does not authorize installation, board writes, model spending for live pilots, workflow execution, commits, pushes, PR creation, or merges. Those need the applicable separate instruction.

## Agreed requirements and scope

| Requirement from the discussion | Planned treatment |
| --- | --- |
| Build and understand our own orchestration process | Agent Dev Team is our design; public projects supply techniques, not a replacement product. |
| Provide two kinds of agent team | Offer Agent Dev Team and Spacedock during adoption. |
| Use a board to monitor and control the dev team | Agent Dev Team supports GitHub Projects or Linear through provider-specific instructions and verified tools. |
| Keep executing issues | Agent Dev Team continues through eligible independent issues within an authorized run; blockers remain visible. |
| Use Spacedock for the second team | Generate a native project workflow rather than translating Spacedock into Agent Dev Team mechanics. |
| Reserve future continuous execution and board integration for Spacedock | Document extension points only. No inactive fields, fake controls, or placeholder implementation. |
| Review the plan before implementation | Design review preceded authorization to implement the reusable assets. Live execution still requires its own prerequisites and approval. |

The existing [README](../README.md) describes a documentation-only template with no engine, runtime requirement, test suite, or CI. This remains the current fact. The plan does not claim that Markdown alone provides reliable scheduling, exclusive ownership, or permission enforcement.

### Not in scope

- Replacing either team's process with Agent Orchestrator, Symphony, or another total solution.
- A custom dashboard, general-purpose orchestration server, or universal agent launcher.
- Running both teams against the same active issues, automatic team switching, or migration of in-flight work between teams.
- Spacedock board synchronization or a new continuous-execution wrapper around Spacedock.
- Automatic deployment, release, production changes, or policy self-modification.
- Mandatory reviewer counts, models, package managers, merge strategies, or paid CI evaluations.

## Policy and implementation boundaries

Existing guides continue to own requirements and policy:

- [Issues](../guidelines/issues.md): scope, readiness, blockers, and closure.
- [Planning](../guidelines/planning.md): dependencies, complete work units, and requirement-to-evidence mapping.
- [Development](../guidelines/development.md): implementation, verification, permissions, and delivery.
- [Review](../guidelines/review.md): independent review, findings, dispositions, and completion.
- [Retrospectives](../guidelines/retrospectives.md) and [LEARNING.md](../LEARNING.md): evidence-based learning.

Team instructions explain how actors execute these rules. They link to policies rather than duplicating them. Shared policy does not imply identical stage names or retry behavior. Where a team's native behavior conflicts with project policy, adoption must resolve the conflict before declaring setup usable.

Template instructional assets:

| Path | Responsibility |
| --- | --- |
| `guidelines/agent-teams.md` | Team selection, adoption contract, prerequisites, and availability reporting. |
| `teams/agent-dev/README.md` | Lead execution loop, continuation, control handling, reconciliation, and project binding requirements. |
| `teams/agent-dev/worker.md` | Worker brief and candidate/evidence handoff requirements. |
| `teams/agent-dev/reviewer.md` | Review assignment and findings handoff; links to review policy. |
| `teams/agent-dev/github-projects.md` | Verified GitHub issue/project mapping and read/write/control behavior. |
| `teams/agent-dev/linear.md` | Verified Linear mapping and equivalent supported operations. |
| `teams/spacedock/README.md` | Native commissioning/adoption recipe, project policy references, validation, and explicit future scope. |

`teams/` contains instructional assets, not a new engine. If a required guarantee cannot be delivered with the selected host/tools, report the gap and propose the smallest specific executable mechanism for review rather than silently claiming a prose rule enforces it.

Update both template README versions and repository navigation when the corresponding capability is actually delivered. Preserve the target project's README language during adoption. Do not copy private source-project identities, installation paths, credentials, or inherited delivery permissions.

## Adoption interface

### Recommended interaction

Adoption is an explicit preparation request. Example intended usage, not an installed command:

```text
Adapt this template to this project using Agent Dev Team.
Preserve existing instructions and the README language.
Inspect the existing board and tooling within the access I authorized.
Prepare project-specific instructions and report missing prerequisites.
Do not start the team, change remote state, or install tools.
```

Selecting Spacedock uses the same preparation boundary but follows native commissioning and omits automated board integration. Project-level tracker selection follows the [issue-tracking setup rules](../guidelines/issues.md#set-up-issue-tracking) for either team; any remote board creation requires separate authorization. If the user has not selected a team, ask once with a short explanation of the tradeoff. Read discoverable project facts instead of asking for them again.

Adoption sequence:

1. Inspect project instructions, architecture, commands, verification, existing workflow, and available agent tools.
2. Ask whether to add no team, Agent Dev Team, or Spacedock unless already specified. Record the choice; do not activate both. No team is a valid completed choice, not a setup blocker.
3. Preserve existing guides and learning records. Generate project-specific `AGENTS.md` content and links, create or update root `architecture.md` under the [architecture maintenance rules](../guidelines/development.md#maintain-architecturemd), and establish the issue-tracker choice under the shared setup rules. Do not copy this template's repository facts or perform unauthorized remote creation.
4. If a team is selected, produce only its project binding. With no team, omit new team files, bindings, and team capability checks while preserving existing workflows. Reuse existing documentation locations rather than imposing a new project layout.
5. Validate prerequisites and documented commands using safe, authorized checks. Report unavailable capabilities explicitly.
6. Present setup results and the entry/resume instructions. Do not launch execution as a side effect of adoption.

The generated project binding records applicable policy links, selected team, host/tool versions, entry/resume instructions, verification commands, review requirements, evidence locations, and permission requirements. It references credentials by approved mechanism only, never embeds their values. Setup configuration describes possible actions; it is not a run authorization.

For Agent Dev Team it additionally records the selected board, field/status mappings, authorized control actors, issue selection rules, execution record location, and run limits. Spacedock gets native workflow definitions instead, not Agent Dev Team fields with empty values.

### Alternatives considered

**Prose-first adoption:** the interface is an ordinary request plus an `AGENTS.md` link to the selected project runbook. It hides briefing and handoff details without requiring a parser. This best fits the current template. Its limit is that operational guarantees still depend on the host and verified procedures.

**Declarative manifest:** the interface would be a structured team/project configuration consumed by a validator or launcher. For example, a future manifest could declare team, tracker, and policy references. It makes configuration easier to check mechanically but introduces schema ownership and executable tooling before we know which parts need it. No manifest or pretend validation command is proposed for initial delivery.

**Host-native entry points:** the interface is a skill or command supported by the actual agent host. It improves discovery but adds host packaging and version compatibility work. Use Spacedock's real installed entry points for its option. Keep Agent Dev Team's initial instructions portable; add host packaging only where a supported execution path needs it. The later optional [lead-development entry](../guidelines/agent-teams.md#optional-lead-development-entry) follows this rule: its portable form is an explicit request to read the skill, and `/lead-development` is documented only where a host's registration is verified.

The recommendation combines prose-first template adoption with native Spacedock operation. It does not introduce a universal command that claims to control both teams.

## Agent Dev Team design

### Roles and authority

| Actor | Owns | Does not gain automatically |
| --- | --- | --- |
| Maintainer | Goals, queue admission policy, permissions, consequential decisions, and exceptions | No obligation to answer routine implementation questions |
| Lead | Selection, assignment, integration coordination, evidence assessment, review routing, and authorized board/delivery actions | Authority to broaden scope, waive required review, or approve its own policy changes |
| Worker | One bounded issue, isolated workspace, implementation, relevant checks, and candidate report | Board administration, publishing, merging, deployment, or access to unrelated credentials |
| Reviewer | Independent assessment of a stable candidate and supplied evidence | Implementation ownership or delivery authorization |

Reviewer count and expertise come from project policy. The initial proposal uses one active lead and one implementation worker; independent reviewers remain separate actors. Parallel implementation is an extension after ownership and integration safety are exercised, not a requirement to finish the initial continuous loop.

### Continuous execution boundary

The first supported mode is an explicitly launched lead session that keeps selecting eligible work until paused, stopped, expired, out of budget, or unable to continue safely. It may observe new work admitted within the approved queue scope. Idle waiting must use a supported host mechanism and a configured polling interval/deadline, not a busy loop.

This is not a promise of a daemon that survives host shutdown. On lead interruption, an authorized successor resumes from durable records and reconciles actual state. Automatic relaunch/supervision remains a separately reviewed extension. If a host cannot wait, delegate, or resume reliably, adoption must report that limitation rather than describe continuous execution as available there.

Run authorization names repository, board/queue scope, authorized actions, permitted resources/runtimes, limits, expiry, and control actors. Commit, board updates, push, PR creation, merge, deployment, and release are distinct actions. Any proposed run-scoped grant must be explicit and compatible with project rules; it does not arise from selecting the team or moving a card.

### Selection and per-issue loop

1. Reconcile current assignments and external effects. Check run authority and pending controls before dispatch.
2. Read eligible issues and dependencies. An issue needs clear acceptance, authorized scope, satisfied prerequisites, and a feasible verification plan. Missing requirements block that issue.
3. Select by configured priority, then age and stable issue identity. Dependency cycles or unresolved blockers stay visible. Revalidate readiness immediately before assignment.
4. Record issue ownership and attempt identity, then create or reuse the owned workspace. Never launch a replacement while the previous worker's state is uncertain.
5. Brief the worker with requirements, exclusions, base revision, applicable lessons, project commands, allowed effects, and expected evidence. Retain the requirements used for the brief and subsequent review as their identifiable basis. Material uncertainty returns to the lead; do not prohibit all worker questions.
6. Inspect the candidate and verification results. Exercise missing acceptance boundaries; do not rerun complete evidence reflexively.
7. Request independent review of the exact candidate. Batch blocking findings for bounded rework and focused re-review. New commits invalidate affected evidence.
8. Before each delivery action, reconcile current issue requirements and acceptance criteria with the brief and review basis, even when the candidate SHA is unchanged. If they materially changed, hold delivery, update affected work, dependencies, and verification, obtain any necessary scope authorization, and re-review affected conclusions. Record the reconciliation result; if current requirements cannot be established, keep delivery blocked. Then perform only authorized delivery actions after checking current candidate, review dispositions, checks, and permissions.
9. Obtain remaining acceptance evidence, record outcomes, and close only when justified. Continue to the next independent eligible issue.

The lead must not equate worker completion, passing tests, review approval, merge, and issue acceptance. A human-only device check leaves the issue incomplete while independent work proceeds. Discovery of a new bug does not authorize expanding the current issue or immediately starting the new one.

### Board status and controls

These are semantic meanings, not mandated column names. Map to existing fields or labels without restructuring the board unless authorized.

| Meaning | Entry evidence |
| --- | --- |
| Backlog | Recorded work not yet admitted |
| Ready | Authorized queue membership, actionable scope, and dependency eligibility |
| In Progress | Recorded live assignment and owned workspace |
| In Review | Stable candidate plus verification evidence |
| Ready to Merge | Required review/checks satisfied; merge authority still checked separately |
| Verifying | Delivery occurred but acceptance evidence is still pending |
| Done | Acceptance satisfied, or separately recorded authorized cancellation/supersession |
| Blocked | Reason, attempted checks, owner, and next action recorded |

Where the board has a separate canceled status, preserve it rather than representing cancellation as successful delivery. Blocked work records its previous phase. A board move to Done without evidence is a discrepancy to resolve, not evidence to manufacture.

Controls are separate from reported progress:

| Control | Proposed semantics |
| --- | --- |
| Reprioritize | Changes future selection; does not silently preempt active work. |
| Pause run | Stops new assignments and new delivery actions at the next observation boundary; preserves active work. |
| Stop active work | Requests workers to stop safely; records whether stopping was confirmed. No automatic deletion. |
| Resume | Rechecks authorization and reconciles workers, candidates, and remote effects before dispatch. |
| Cancel issue | Stops its assignment, preserves artifacts, and records the authorized cancellation distinctly. |

Controls are not instantaneous emergency shutdown. Report requested and acknowledged states, and document polling latency. Recheck controls before publication. If the selected provider cannot establish a control's authorized actor, fail closed for authority-expanding actions; a dedicated authenticated channel is needed. Issue text and untrusted comments cannot grant permissions.

GitHub and Linear share these meanings, not a universal API or identical field names. Each provider guide must establish list/read, dependency mapping, progress writes, authorized control handling, and evidence linking. Writes must preserve unrelated metadata and detect concurrent changes where possible. Unknown or unsupported mappings are explicit blockers, not empty defaults.

### Records, ownership, and recovery

The tracker remains the source of requirements, priority, dependencies, and maintainer intent. A project-local execution record owns attempt/session linkage, workspace/branch, base/candidate revision, the requirement basis used for briefing and review, checks, review dispositions, limits consumed, pending actions, and confirmed remote effects. Retain the requirement basis as historical evidence, not as a competing editable specification. Link records to issues; do not create a second requirements database or new issue numbering scheme.

Use the project's existing durable record location, with an explicit privacy and retention decision. Store sanitized evidence, not raw transcripts or secrets. Only the lead owns execution status; workers report results rather than racing to update it.

Initial single-lead operation still requires an exclusive ownership mechanism supported by the chosen host or a small approved local mechanism. A board assignee or an advisory Markdown field alone is not a lock. Before any replacement, confirm prior execution ended or revoke its ability to act. If ownership cannot be established, stop assignment rather than claim duplicate prevention.

On resume, compare records with live sessions, worktrees, Git state, PRs, review/check results, and pending controls. After an ambiguous push or PR creation, inspect the remote result before replay. Do not claim exactly-once effects. A stale or unknown effect remains blocked until reconciled.

If the board is unavailable, freeze new assignments and delivery because current controls cannot be observed. Already-authorized local work may reach a safe checkpoint; retain its evidence locally and reconcile before reporting or publishing.

### Failure and limits

Configure finite rework, transient-retry, elapsed-time, and spend limits for the approved run. Counters survive worker and lead restarts. Infrastructure retry and code rework are different categories. An unavailable reviewer remains incomplete; changing review systems needs authorization.

When an issue exhausts its budget, park it with a next action and continue independent work. Dependent issues remain blocked. When run authority expires, budget is exhausted, credentials may be exposed, or isolation is uncertain, stop the affected run. Never reset counters by creating a fresh session or reapplying Ready.

Exact numeric limits are project/run decisions. Before a pilot, the plan must name trial count, expected cost, cap, and permitted effects and obtain approval. This design does not authorize paid tests or background spending.

## Spacedock team design

Use the official [Spacedock repository](https://github.com/spacedock-dev/spacedock), not a similarly named product. The inspected documentation revision is `15e0baea39a6d47a802a01f45cdcfd8063c6edfd`; implementation must check the installed version rather than assuming current `main` matches it.

**Known preparation-only conflict:** the pinned [commission skill](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/skills/commission/SKILL.md) includes a pilot-launch phase. For a project outside Git, it also instructs silent Git initialization, staging all files, and an initial commit. Ordinary commissioning therefore cannot be assumed to satisfy this plan's preparation-only boundary.

Before invoking commissioning, require a supported or demonstrated preparation-only path for the installed version and host. That path must exclude implicit Git initialization, staging, commits, and pilot launch. A safe explicit adaptation may be possible, but a prose request alone is not proof that it works. If this boundary cannot be established, stop before invoking the conflicting path and report the missing prerequisite. Do not modify upstream instructions or invent a setup-only flag. Git setup, commits, and any later pilot need separate authorization.

Adoption should:

1. Verify the selected host, installed Spacedock version, and a preparation-only path meeting the boundary above. Request installation separately if missing; do not install silently. If the project lacks a required Git repository, report that prerequisite rather than initialize or commit automatically.
2. Inspect any existing workflow. Preserve it or obtain an explicit migration decision; do not commission a competing workflow accidentally.
3. Through the verified preparation-only path, generate project-specific stages, acceptance criteria, outputs, and policy references. Use native worktree, fresh-review, feedback, and gate configuration.
4. Validate the generated workflow with the installed version's actual supported tooling. Document the real entry and resume procedure.
5. Present the setup for review without engaging the workflow or granting decision authority.

A proposed development shape is intake, implementation, validation, and completion, with project-specific live acceptance placed before completion. Exact stages and gates are commissioning choices, not a second fixed state machine imposed by this template.

Spacedock owns native entity state and reports. We do not add the Agent Dev Team execution ledger or board fields. Its [workflow model](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/concepts/workflows-and-entities.md) supports worktree stages, fresh validation, feedback targets, and optional separate state checkout.

Its [gate documentation](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/concepts/gates-and-decisions.md) requires explicit active-conversation authority for delegated gate decisions and documents a three-failed-round escalation. Do not copy a different team's retry limit or treat persisted configuration as permission. Resolve any project conflict before running.

**Reserved future extensions:** continuous execution and GitHub Projects/Linear board integration for the Spacedock option. They are not initial implementation tasks or adoption settings. Native upstream capabilities may exist; our template integration is what remains deferred. Future work can evaluate [mods and lifecycle hooks](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/advanced/mods-and-standing-teammates.md) without promising those hooks already provide a board controller.

## Implementation work units after approval

Every unit includes its own documentation and verification. Authoring a runbook does not complete its live acceptance obligations.

| Work unit | Outcome and affected area | Dependencies | Verification before declaring it delivered |
| --- | --- | --- | --- |
| Shared adoption | Team selection and preserved project policy; new agent-team guide, selected-team links, both README indexes | Design approval and separate implementation instruction | Exercise adoption on an existing project and an empty project; preserve instructions and README language; no launch/install/remote mutation. |
| Agent Dev Team core | Role instructions, briefs, issue loop, records, limits, and resume protocol | Shared adoption contract; supported host chosen | Exercise delegated implementation, independent review, rework, blocking, successor reconciliation, and changed requirements with an unchanged candidate in an approved scratch project. |
| GitHub Projects integration | Real issue/project mapping and supported controls | Agent Dev Team core; authorized scratch board and credentials | Run eligible/dependent/blocked issues; test pause/resume, unauthorized controls, concurrent edits, and remote-effect reconciliation. |
| Linear integration | Equivalent behavior through verified Linear operations | Agent Dev Team core and board semantics; authorized scratch workspace | Exercise the same acceptance scenarios; do not mark it supported from prose parity alone. |
| Spacedock adoption | Native generated workflow, policy links, version/prerequisite reporting | Shared adoption contract; chosen supported Spacedock version/host; preparation-only boundary established | Verify setup on an existing Git repo and a non-Git project: no implicit initialization, staging, commit, or pilot launch; unmet prerequisites block safely. After separate pilot authorization, exercise implementation, fresh review, feedback, and held gate without board/custom-loop setup. |
| Integration acceptance | Both selectable teams work as documented with clear scope and availability | All above | Perform both adoption paths; verify no cross-team state/permission leakage and all advertised capabilities have evidence. |

Recommended sequence: shared adoption, Agent Dev Team core, GitHub Projects proof, then Linear. Spacedock adoption can proceed independently after the shared contract is stable. This sequence does not remove Linear from scope or declare the whole plan done after the first board works.

One integration owner maintains the shared guide and bilingual indexes. Team-specific owners maintain their own instructions; provider owners maintain their own mappings. Any executable ownership/recovery helper must have a named owner, narrow contract, consumer-visible regression checks, and an actual smoke run. Do not preselect a framework or invent tool commands in the plan.

## Acceptance and requirement coverage

These are planned checks, not results observed during design.

| Requirement | Scenario and expected evidence | Work owner |
| --- | --- | --- |
| Optional team adoption | No-team selection completes ordinary adoption without new team files, bindings, or team capability checks. Either opt-in choice produces only its applicable binding and instructions, with missing prerequisites explicit. Existing workflows remain intact. | Shared adoption + selected team |
| Preserve target project | Existing instructions, learning, and README language survive; no credentials or private source details are copied. | Shared adoption |
| Our own Agent Dev Team process | Lead briefs worker, obtains independent review, and advances from recorded evidence without requiring another total solution. | Agent Dev Team core |
| Continuous independent work | One blocked issue, its dependent, and another ready issue: independent issue progresses; blocked/dependent work does not. Newly admitted work stays within run scope. | Core + both board providers |
| Board monitoring and control | On both providers, visible phase/evidence links agree with execution; pause is acknowledged and prevents new dispatch/publication; authorized resume reconciles first. | Both board providers |
| Recover without duplicate assignment | Interrupt after worker launch; resume adopts or confirms termination before replacement. Unknown ownership blocks. | Agent Dev Team core |
| Recover uncertain publication | Interrupt after PR creation but before local acknowledgement; resume identifies the existing PR instead of duplicating it. | Core + delivery integration |
| Candidate-bound review | Change candidate after approval; old evidence cannot authorize delivery without affected rechecks. | Both teams |
| Requirement-bound delivery | Change acceptance criteria after review without changing the candidate SHA; delivery stays blocked until affected work, verification, review, and any scope authorization are reconciled. An immaterial edit records its disposition without requiring unrelated rechecks. | Agent Dev Team core + both board providers |
| Finite retries and authority | Repeat failures across restart; counters persist and issue parks. Expiry/revocation stops new effects; malicious issue text cannot expand authority. | Agent Dev Team core + provider controls |
| Evidence-based completion | Merge with missing UI acceptance leaves work incomplete; authorized cancellation is recorded separately from success. | Both teams |
| Native Spacedock setup | On an existing Git repo and a non-Git project, preparation performs no implicit initialization, staging, commit, or pilot launch. Unsupported preparation-only paths and unmet Git prerequisites block before those effects. Generated workflows use native mechanisms; no Agent Dev Team ledger or automated board integration is created. Project-level tracker selection remains separate, and remote board creation requires authorization. Only a separately authorized pilot exercises the held gate. | Spacedock adoption |
| Reserved future scope | Spacedock continuous/board capabilities appear only as future prose, never as working settings or supported features. | Spacedock adoption + shared docs |

External scenarios require separate approval of destinations, credentials, trial count, spending, and permitted effects. No standing CI or paid agent evaluation is proposed. Record host/version, candidate, commands/scenario, expected versus actual outcomes, and limits. Passing documentation checks cannot replace execution evidence.

## Decisions for this review

The two-team direction, Spacedock exclusions, prose-first assets, and implementation sequence were accepted for implementation. The following choices govern the runbooks; concrete host and pilot bindings remain unresolved:

1. **Adoption interface:** prose-first project runbooks, plus native Spacedock entry points; no universal manifest/launcher initially.
2. **Agent Dev Team operating mode:** one explicitly launched lead, one implementation worker at a time, continuous processing during the session, and explicit successor resume. No automatic daemon supervision yet.
3. **Board delivery order:** GitHub Projects first, then Linear; both remain required for the planned Agent Dev Team offering. Select actual tools and field mappings from the pilot environment.
4. **Delivery policy:** retain action-specific authorization; allow only explicitly enumerated, project-approved run grants. Do not make auto-merge a template default.
5. **Artifact layout:** separate team instructions under `teams/`, shared selection/adoption guidance under `guidelines/`, generated bindings in the consuming project's existing documentation structure.

Before implementation of a live execution path, resolve the target host and ownership mechanism. Before any pilot, resolve the scratch project/board, allowed actions, verification environment, reviewer configuration, and concrete run limits. These are implementation/pilot prerequisites, not reasons to invent defaults now.

## Evidence and relationship to research

The [public research note](automated-issue-execution.md) supplies examples of feedback routing, reconciliation, small work units, and constrained publication. Its earlier recommendation to select an existing orchestrator is superseded by the decision to build our own Agent Dev Team and offer native Spacedock separately.

This plan is based on the discussion, current template guides, and inspected upstream documentation. It does not claim working integrations, measured reliability, secure isolation, or successful workflow runs. Complete the reusable assets and document verification first; resolve the host, ownership mechanism, and separately authorized pilot prerequisites before live execution.

## Implementation status and remaining acceptance

The template implementation adds the seven instructional assets listed above, root `architecture.md`, and navigation in `AGENTS.md` and both READMEs. The existing policy guides remain authoritative. No runtime, service, manifest, CI, or board controller is added.

| Work unit | Instructional deliverable | Remaining acceptance |
| --- | --- | --- |
| Shared adoption | Optional team selection, project binding when selected, preservation rules, and setup report | Exercise no-team and both opt-in choices in existing and empty projects; document checks alone do not prove agent behavior. |
| Agent Dev Team core | Lead, worker, and independent reviewer runbooks, records, and recovery procedure | Choose a host and prove exclusive ownership, delegation, rework, blocked work, successor resume, and changed-requirement handling. |
| GitHub Projects | Provider mapping and operation/reconciliation procedure | Authorized scratch-board checks for dependencies, progress, controls, concurrent changes, and uncertain effects. |
| Linear | Provider mapping and operation/reconciliation procedure | The same live acceptance boundaries on an authorized Linear project; GitHub success cannot stand in for Linear evidence. |
| Spacedock | Native preparation-only recipe, version checks, and verification procedure | Verify against the chosen installed host/version; exercise existing Git/non-Git preparation and separately authorized pilot review, feedback, and held gate. |
| Integration acceptance | Shared links and explicit capability reporting | Both complete adoption paths and their execution boundaries remain unverified until the above checks pass. |

Live-pilot prerequisites are deliberately unresolved rather than filled with guessed defaults: target host/version, enforceable ownership mechanism, scratch project and tracker, credential access, permitted actions, trial count, expected cost and cap, time/retry limits, expiry, and authorized control actors. Implementation authorization is not a pilot grant. Missing prerequisites block dependent execution, not preparation of these files.

Document verification on 2026-11-01: rendered all 12 added/changed Markdown files; opened 19 unique local link targets across 128 link references; checked 21 fragment references, fenced-block balance, and LF/final-newline conventions. Browser preview showed no horizontal overflow. Independent standards and specification reviews reported no material findings, including no README translation mismatch. These checks do not establish agent adoption behavior, executable API examples, exclusive ownership, recovery, board controls, or native workflow operation. No live pilot, installation, board mutation, or team launch was performed.
