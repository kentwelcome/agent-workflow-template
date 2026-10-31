# Agent teams

[All guidelines](../README.md)

## Scope and availability

Team adoption is optional. Use this guide to offer no team, Dev Lead, or Spacedock during template adoption. It defines preparation, not a command that launches agents. The template supplies runbooks; the selected host and tools execute them. It has no scheduler, lock service, or permission enforcement engine.

| Option | Procedure | Execution boundary |
| --- | --- | --- |
| No team | Adopt the shared project guidelines only | No new team files, team binding, installation, or launch. Architecture maintenance and issue-tracker setup still apply. |
| Dev Lead | [Lead](../teams/dev-lead/README.md), [worker](../teams/dev-lead/worker.md), and [reviewer](../teams/dev-lead/reviewer.md) | One explicitly launched lead, one implementation worker at a time, and independent review. Continuous issue processing is confined to an authorized run. |
| Spacedock | [Native adoption](../teams/spacedock/README.md) | Prepare the project's native workflow using the installed version's supported mechanisms. Our continuous-execution and automated board integration remain future work. |

These runbooks are authored procedures, not evidence that a particular host or provider integration works. Record availability per target project and capability: not checked, blocked with a reason, or verified with a dated scenario and result. A successful document preview is not an execution check. Do not advertise the whole team as verified because one scenario passed.

## Select and prepare

1. Read the target's existing instructions, architecture, commands, learning records, tracker, and workflow within authorized access. Preserve them. Follow the [planning guide](planning.md) for unresolved requirements and dependencies.
2. If the user has not made a choice, briefly offer **no team**, **Dev Lead**, or **Spacedock** and ask once. An explicit “no team” is a complete choice, not a missing prerequisite. Do not activate both teams against the same issues. Preserve an existing team/workflow; declining a new team does not authorize removing or stopping it. Switching active work requires an explicit migration decision and reconciliation first.
3. Follow the [architecture maintenance rule](development.md#maintain-architecturemd) and [issue-tracking setup rule](issues.md#set-up-issue-tracking), including when no team is chosen. If the user chooses no team, record that choice briefly, omit new team files and bindings, and finish ordinary template adoption without team capability checks. Remove inapplicable team-file links from adopted shared instructions. The remaining steps apply only when a team is chosen. Tracker setup does not enable automated Spacedock board integration; local preparation must stop before unauthorized remote creation.
4. Copy or adapt only the selected team's runbooks into the project's existing documentation structure. Preserve separate shared guidelines. Repair relative links after relocation; remove template-only research references and links to unselected team files from the adopted instructions rather than copying unrelated files to satisfy them. Do not copy this template's project facts, research history, local configuration, credentials, or other projects' learning records. Keep the target README language.
5. Produce the project binding below. Link the selected runbook and binding from the target's `AGENTS.md`; do not replace existing instructions with a second competing entry point. Verify required host capabilities using documented, authorized operations. Do not infer that an available tool is authorized to act.
6. Apply the selected team's preparation checks. Dev Lead needs proven ownership, worker lifecycle, durable records, and a provider mapping before dispatch. Spacedock needs its preparation-only boundary before invoking any commissioning path. Missing prerequisites block dependent steps, not unrelated documentation work.
7. Present the preparation result for review. Report existing content preserved, changed files, selected team and tracker, capability evidence, blocked steps, and exact next action. Do not install, launch, initialize Git, commit, or modify remote state as a side effect of adoption.

## Project binding

For an opted-in team, use ordinary project instructions, not a new manifest or a file that pretends to be executable configuration. Reuse the project's existing documentation location. Each value must be observed, selected by the maintainer, or explicitly unresolved; examples are not defaults.

| Required information | What to record |
| --- | --- |
| Project and team | Repository identity, selected team, runbook location, and existing workflow preservation or approved migration. |
| Policy | Links to project guidelines, `architecture.md`, learning records, and any resolved conflicts with native team behavior. |
| Host and tools | Actual host/tool versions, worker dispatch/completion/stop capabilities, supported waiting and resume mechanisms, evidence, and missing prerequisites. |
| Issue destination | Confirmed project/board identity and link from tracker setup. No credentials or private authentication payloads. |
| Verification and review | Verified project commands, acceptance surfaces, reviewer requirements, and any unavailable device/service checks. An empty project has no invented build command. |
| Evidence | Durable location, ownership, access, and retention for sanitized outcomes and artifacts. Do not publish raw transcripts or secrets. |
| Entry and resume | Real host-specific instructions, required inputs, and stop conditions. No invented universal launcher or unsupported flag. |
| Permissions | Actions that require authorization and where the current grant is obtained. Persisted settings describe capabilities, not standing permission. |

Add the selected team's specific fields from its runbook. Dev Lead uses its provider mapping, ownership mechanism, record location, control actors, queue rules, and finite limits. Spacedock uses native workflow definitions and state, not blank Dev Lead ledger fields.

An illustrative preparation request, not an installed command:

```text
Adapt this template to the current project.
Ask whether I want no team, Dev Lead, or Spacedock.
```

The user may name their choice in the initial request instead. Do not make users repeat the setup checklist: read project evidence, apply these rules, and ask only for unresolved choices or permissions. For a selected team, short management requests inherit its project binding and runbook; before execution, present the concrete scope, costs, limits, and effects that need approval. A short prompt does not waive prerequisites or grant unmentioned actions. If a requested effect conflicts with preparation boundaries, report it before acting.

## Verify preparation and execution separately

Preparation checks apply to both an existing project and an empty project. Exercise no-team and both opt-in choices: no-team adoption adds no team files/binding or team execution prerequisite; opt-in binds only the selected team. Confirm policies and README language survive, links resolve in their adopted locations, architecture describes facts separately from plans, and missing capabilities are reported rather than simulated. An empty or non-Git project must not trigger implicit installation, initialization, staging, or commit.

Before a live pilot, obtain a concrete authorization naming the scratch project and tracker, host/version, permitted operations, resources, trial count, expected cost and cap, finite retry/time limits, expiry, and control actors. Read-only tracker discovery and local document work do not authorize a paid or externally mutating pilot.

Use the [design plan's acceptance scenarios](../research/agent-team-design-plan.md#acceptance-and-requirement-coverage) during template development. In an adopted project, retain the relevant checks in project-specific verification instructions rather than copying this research file or leaving this template-only link unresolved. Exercise the selected runbook's scenarios and record actual results. A blocked scenario stays unverified; do not rename a document check as an integration test.

Before delivery, follow the [independent review](review.md) and [delivery authorization](development.md#delivery-and-handoff) policies. Team selection, a board status, successful checks, and review approval do not authorize commit, push, PR creation, merge, release, or deployment.
