# Development guidelines

[All guidelines](../README.md)

## Scope and plan

- Start with the user-visible outcome, observable acceptance criteria, and explicit exclusions. For a small change, write a short plan in the issue or conversation.
- Use the [planning guidelines](planning.md) for work units, dependencies, requirement coverage, and verification plans.
- Before editing, read the relevant implementation, repository instructions, and existing patterns. Distinguish current behavior from proposals.
- Choose the smallest complete change. Ask about consequential ambiguity. Do not ask for facts already available in the repository.
- Divide work only at independent boundaries. Give each worker a scope, shared contract, and acceptance criteria. Assign one integration owner for shared files. Parallel activity does not permit conflicting edits.

## Architecture and code patterns

- Document real entry points and data flow: input → validation → transformation → side effect/output. Name external dependencies and the owner of each mutable or persistent state.
- Where useful, keep domain computation separate from transport, persistence, and presentation. Inject external I/O at boundaries so you can exercise behavior without live services. Avoid abstraction without an actual need.
- Before side effects, validate untrusted inputs. Preserve distinctions such as unavailable, invalid, empty, and failed. Do not turn an error into a success-shaped default.
- Make async ownership explicit. Bound external work. Where supported, propagate cancellation. Release owned resources on success, error, and cancellation. Before consequential actions, validate potentially stale state again. Do not add retries without a defined retry policy and safe side effects.
- Use the project's naming, formatting, and error conventions. Prefer local state and explicit dependencies to hidden mutable globals. Avoid unnecessary allocation and copying on performance-sensitive paths.
- When changing a contract, migrate all affected callers. After migration, remove obsolete code. Add a compatibility layer only for a documented compatibility requirement.
- Follow the [ADR process](architecture-decisions.md) for significant technical choices, including those discovered during implementation. Read applicable accepted decisions before dependent work; surface conflicts and propose replacements rather than silently departing from them. Decision acceptance is not implementation evidence or delivery permission.

### Maintain architecture.md

- Create or update `architecture.md` at the project root during project creation or template adoption. Keep it as the current architecture overview, based on repository evidence, not an unimplemented design.
- Describe the system's purpose, entry points, major components and boundaries, data flow, external dependencies, and state ownership. Link to relevant code and detailed design documents. For an empty project, state what exists and label proposed architecture and unresolved decisions separately.
- Link applicable ADRs for decision rationale under the [document ownership rules](architecture-decisions.md#adoption-and-document-ownership). Keep accepted but unimplemented decisions distinct from the current system; do not duplicate the decision log here.
- Preserve existing architecture documentation. Reuse its verified content or link to detailed sections from `architecture.md`; do not create competing overviews or discard project decisions.
- The agent making an architecture-affecting change must update `architecture.md` in the same change, before declaring the work complete. This includes changes to components, interfaces, data flow, dependencies, state ownership, or deployment structure. Remove obsolete descriptions and check affected diagrams and links against the implementation.
- Before delivery, check whether the change affects the architecture overview. If it does not, leave the file unchanged; do not add a ceremonial update. Link to `architecture.md` from the project's README and `AGENTS.md`, keeping their architecture summaries short.

## Instructions and documentation

Treat agent instructions as behavior. Name the actor, scope, prerequisites, allowed effects, required output, and stop conditions. Put prerequisites before actions. Link to shared rules instead of copying them into several files.

Keep examples public-safe. Distinguish illustrative commands from verified project commands. When behavior or policy changes, update related documentation and any affected existing translations. Do not create translations unless the project requires them. Do not claim that a documented policy is automatically enforced.

## Runtime and tooling

Use the consuming project's declared runtime, package manager, lockfile, and supported versions. Verify commands from manifests or scripts. Do not infer them from another repository. Update lockfiles through the package manager, not by hand. Before adding dependencies, workflow systems, or permanent enforcement mechanisms, obtain a justified project decision.

## Verification and QA

- Select checks from the changed behavior and acceptance criteria. Exercise the actual changed CLI, API, UI, or workflow boundary. Compilation and unit tests do not establish every integration claim.
- For bugs, use the reported failure as evidence. When practical, add a failing-before/passing-after regression test. Do not repeat costly or destructive failures merely to verify a report.
- Test consumer-visible behavior, boundaries, errors, state transitions, and cleanup. Prefer deterministic, isolated tests with temporary resources, explicit fixtures, and controlled external dependencies. Avoid tests that only match source text or echo mocks.
- Keep routine CI deterministic and credential-free. Keep paid/model-backed checks opt-in and separate from routine PR gates. Before execution, obtain explicit approval of purpose, cost, and scope. Obtain applicable authorization for real service access and outward-facing effects.
- Use realistic, authorized cases for live evaluations. Use synthetic fixtures for isolated tests, not as substitutes for missing real-world evidence. Preserve inconclusive results rather than manufacturing a difference.
- Report each command or scenario, result, and limitation. Do not report skipped or blocked checks as passes. Treat coverage percentages and reviewer counts as project decisions, not universal defaults.
- Match each claim to the evidence layer that can establish it. A fixture or payload check, an API readback, the rendered surface, deployed health, and a person completing the journey prove different things. Record which layer each acceptance criterion reached. When text that people read or copy is checked only at the payload level, render it on the real surface or an authorized preview before merge where one exists; otherwise record the missing evidence and keep that acceptance open.
- Make results attributable. Run checks through the project's documented commands and supported runtime, not an ad hoc interpreter. If a check needs dependencies, confirm the installed environment matches the candidate using the project's documented procedure; a matching lockfile does not prove the installed modules match. Prefer named, narrowly selected checks, and run suites serially where contention affects timing. Allow at most one isolated rerun for a timeout-only failure, and compare a suspected pre-existing failure on the exact base revision. A later narrower pass does not make the broader run a pass.

For service or agent-tool scenarios, preflight the actual caller-facing endpoint and complete inputs before authorized costly work. Check caller decisions separately from transport success when interpretation is part of the outcome. Keep independent checks independent, and preserve inconclusive results.

Distinguish a completed command or trial from termination of its controller and owned resources. On success, failure, or cancellation, confirm authorized cleanup and process termination separately; report uncertain cleanup rather than claiming completion.

When a change performs an external effect after a durable write, test the gap: interrupt between the write and the effect, restart twice, and exercise a definite refusal. Persist intent per item before acting, and bind each receipt to its own attempt. Before retrying an effect whose outcome is unknown, check the destination state; a late or missing receipt is not proof of failure. Never repeat a successful effect to obtain another receipt.

For documentation-only changes, verify rendering, local links, examples, and factual claims. If the project maintains translations, also verify their meaning. These checks establish document quality, not agent compliance.

### Live verification and rollout

Prepare the live scenario and rollout steps while the change is in review, so the live window is not spent discovering missing prerequisites. Before asking for merge or deployment that a live check depends on, confirm in the execution record:

- The exact candidate, configuration, and runtime that will run.
- Every role the scenario needs, mapped to a real account and checked against the code's identity and authorization rules, including any requirement for a distinct reviewer or approver.
- Destinations, credentials, sign-in state, and saved state the scenario relies on, and that test artifacts cannot leak into a normal publication path.
- The call or quota budget, including idle polling and retries during the window.
- Rollback, where it applies: test the prior release against an authorized, isolated copy of representative state written by the new release, and name automatic deployment triggers and every service they move. Record unavailable evidence and the recovery plan, and distinguish a planned rollback from a verified one. Restoring files or service status alone is not a verified rollback.
- The observation target, stop conditions, deadline, and what happens to background work and the service at the deadline. Agree that disposition before starting.

An unconfirmed item blocks the live run that depends on it, not unrelated work.

During the run, treat a person's reported action as evidence. An empty read means "not visible in this read", not "not done": check receipts and known propagation delay before asking anyone to repeat an action. Separate product failures from mismatches in the verification tooling, and never weaken a failed check to obtain a pass.

## Delivery and handoff

Preserve unrelated work and secrets. A request to edit does not authorize other actions:

- Commit, push, open a PR, or merge.
- Release, deploy, publish, or delete data.

Obtain explicit, action-specific authorization. Do not infer authorization from a passing review. When authorized to commit, use focused commits with DCO sign-off (`git commit -s`).

Identify the effects the agreed delivery needs together, at the start: commit and push, PR, merge, the named deployment target, a bounded live check, rollback, and tracker updates, as applicable. Name effects that happen automatically, such as deployment on merge. Ask once for the missing ones, offering an explicit hold option, and record which are granted, withheld, or left for a later decision. Do not ask again for an effect already granted and still applicable; ask again when scope, risk, destination, or cost changes. Before each effect, follow the selected process and stop if its grant or gate is missing. Silence or an interrupted answer is not approval.

Before delivery, obtain independent review for material changes under the project's review policy. Do not invent a mandatory reviewer count. Update affected contracts and docs. Remove temporary verification artifacts. Leave unresolved work visible.

Keep implementation, deployment, and live acceptance as separate outcomes: merged does not mean deployed, and deployed does not mean verified. Refresh one current-state handoff at merge, deployment, and closure, and mark superseded statements rather than leaving them as current.

Keep your handoff short:

```text
Outcome: what changed and which acceptance criteria are satisfied
Changes: relevant files and contract changes
Evidence: commands/scenarios, results, and candidate revision
Limits: unverified behavior, blockers, and outstanding decisions
Next action: concrete action and required owner/authorization
```
