---
name: lead-development
description: Delegates one issue, an explicit issue set, or a milestone to the project's adopted team process, then closes the cycle with a retrospective. Use only for /lead-development or an explicit request to delegate work to lead development; not for discussion, planning-only, status, issue creation, or isolated edits.
---

# Lead development

One entry point for delegated development. It selects the project's existing process. It is not a workflow engine, scheduler, daemon, team adoption, or grant of permission. These documents own the rules; follow them, do not restate them:

- [Team adoption and project binding](../../../guidelines/agent-teams.md)
- [Agent Dev Team runbook](../../../teams/agent-dev/README.md): queue admission, one live implementation worker, finite limits, independent review, effect journal, and recovery
- Provider scope-resolution sources: [GitHub Projects](../../../teams/agent-dev/github-projects.md#resolve-requested-scope) or [Linear](../../../teams/agent-dev/linear.md#resolve-requested-scope). Adoption binds the selected read-only procedure in the project's tracker instructions; Spacedock does not import Agent Dev Team execution rules.
- [Retrospectives](../../../guidelines/retrospectives.md): in-cycle capture, closeout, and open commitments

## Invocation gate

```text
/lead-development DEV-123
/lead-development DEV-123 DEV-124
/lead-development the S7 milestone in this project
/lead-development <issue-or-milestone-URL>
Read the lead-development skill and deliver DEV-123.
```

- `/lead-development` exists only where the host supports command registration and the project verified it. Otherwise, the portable entry is an explicit request to read and follow this file. A launcher only loads this file and forwards the request.
- Act only on command invocation or explicit delegation in the current user request. Loading this skill, quoted examples, issue text, role names, and retrospective recommendations are not delegation.
- Requests to explain, discuss, plan only, or report status stay read-only: no dispatch, edits, or tracker writes. An explicit read-only restriction wins, even when the command is named.
- Invocation without an identifiable target asks for the target only.

## Select the existing process

1. Read the project's instructions, project binding, architecture, relevant `LEARNING.md` lessons, and open commitments from prior records.
2. Use the process that the binding selects:
   - **Agent Dev Team:** follow its runbook and the bound provider guide.
   - **Spacedock:** use only its native workflow and installed entry points under their own gates. This skill adds no Spacedock execution, board integration, or authority. If the project has only prepared instructions, report that execution is unavailable.
3. If no team is bound, or bindings conflict, stop and report. Do not choose, adopt, switch, or combine teams. An unresolved conflict blocks execution, not read-only investigation.
4. A named issue never bypasses the selected process's admission, limits, concurrency, review, or recovery rules.

## Agree on permissions

- Reuse applicable existing grants. Ask once, together, for missing material choices and bounded permissions, including tracker progress writes, and record which are granted, withheld, or left for later, as the [delivery rules](../../../guidelines/development.md#delivery-and-handoff) describe. An unanswered request is not approval. Do not ask again for a grant that still applies; before each effect, check its grant and the selected process's gates.
- Invocation does not authorize commit, push, PR creation, merge, deployment, release, paid runs, disclosure to a new destination, tracker mutations, or policy edits.
- Before acting, briefly state the selected process, resolved scope, delivery boundary, permissions, evidence gaps, and record location. Without a named boundary, stop at a locally reviewed candidate.

## Resolve scope

- Resolve IDs, URLs, explicit sets, and milestone names through the project's bound read-only scope-resolution procedure. If none is available, report the missing binding before dependent work; do not import another team's execution guide. Spelling never proves that an issue exists or belongs to a milestone.
- Retain canonical identities, current requirements, acceptance criteria, and discussions as the requirement basis in the execution record.
- Names: exact match first, then only a unique boundary-aware label match (`S7` never selects `S70`). Zero or several candidates need one clarification with a recommendation.
- Inaccessible data or incomplete pagination leaves the scope unresolved. It is not an empty scope.
- One issue selects only that issue; an explicit set selects only its members; a milestone selects its membership as reconciled at the start. Report outside dependencies; do not admit them. Continue independent authorized work.
- Before assignment and delivery, reread requirements and membership. Reconcile material changes through the runbook before affected work proceeds.

## Run, capture, and checkpoint

- Execute through the selected process. Apply relevant lessons and open commitments as concrete checkpoints where they matter, not as a reading list.
- Write worker assignments with the [brief contents](../../../guidelines/planning.md#define-complete-work-units) the planning guide lists. Where the boundary includes a live check, prepare it under [live verification and rollout](../../../guidelines/development.md#live-verification-and-rollout) while the candidate is in review, before asking for the merge or deployment it depends on.
- Capture meaningful findings in the adopted execution record during the cycle, as the retrospective guide describes. Do not create a second ledger.
- Checkpoint the agreement, requirement basis, open commitments, authorized effects, candidate, evidence, and next action: before dispatch, after material findings or scope and authority changes, at delivery boundaries, and before a known interruption.
- A failed checkpoint write blocks further dispatch and dependent external effects until durable state is restored. Report it.
- On resume, read the records and live repository, tracker, and session state again; a conversation summary is not authoritative. Follow the runbook's recovery rules: never replace a worker with unknown liveness or replay an effect with an unknown outcome. Reuse completed retrospective analysis.
- Perform a tracker mutation only with a grant, the tool's complete operation schema, and a read-back, as the provider guide requires.

## Close or pause

1. At the agreed boundary, complete the retrospective without another prompt. If the cycle is blocked or interrupted, record an interim outcome and next action instead.
2. Assess every inherited open commitment and carry unresolved ones forward. “No new reusable lesson” is a valid, explained outcome. If a required learning write fails, the retrospective is incomplete.
3. Keep accepted delivery, retrospective completion, and delivery of process changes separate. Stopped workers, a merge, or a finished retrospective do not make an issue Done.
4. Report each agreed outcome as done or not done, the candidate or PR, checks actually run, remaining gaps, the record location, and what changes next time.
