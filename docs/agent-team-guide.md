# How to use an agent team

[English](agent-team-guide.md) | [繁體中文](agent-team-guide.zh-TW.md) · [Template README](../README.md)

## 1. Adopt the template

Open your project in your agent host: the app or terminal where you talk to the agent.
Replace the location below with an actual authorized local template checkout or an accessible repo URL. Do not use an invented URL.

```text
Adapt the template at [accessible template location] to this project.
Read its adoption guide and ask whether I want no team, Dev Lead, or Spacedock.
```

The agent reads the project first, preserves existing instructions, and asks which option you want. Reply with one short choice:

| Choice | Example reply | Result |
| --- | --- | --- |
| No team | “No team.” | Adopt the shared guidelines, architecture, and tracker setup without a team. |
| Dev Lead | “Prepare Dev Lead only.” | Prepare one lead, one implementation worker at a time, and independent review. |
| Spacedock | “Prepare Spacedock only.” | Prepare a native workflow with stages, independent validation, and human gates. |

No team means no new team files, project binding, installation, or team run. It does not silently remove an existing team.
An opt-in prepares instructions only. It does not install tools, initialize Git, or start workers. Tracker creation also needs separate permission.
The agent preserves existing instructions, workflows, learning records, and README language. It reports overlap before changes and asks only about unresolved decisions.

## 2. Try Task Garden

**Task Garden** is a fictional existing task-list app. These examples are not completed work or real issue identities.
Use a scratch repo and your chosen existing GitHub Project or Linear project.

| Issue | Expected result | Readiness |
| --- | --- | --- |
| Reject empty task titles | Empty or whitespace-only titles show a message and create no task. Valid titles still work. | Ready after the agent establishes scope and project checks. |
| Filter completed tasks | The filter respects your decision about initial visibility and preserves existing task behavior. | Blocked until you decide whether completed tasks are initially visible. |
| Document keyboard shortcuts | Describe the app's actual existing shortcuts and their use. Do not add or invent shortcuts. | Ready. If none exist, the agent reports that fact before changing scope. |

Ask the agent to match these briefs to actual issues. If issues do not exist, authorize their creation separately before a run.
The agent reports the actual issue links, current requirements, and queue membership. Local briefs alone do not authorize execution.
The blocked filter does not prevent independent work. Your visibility decision alone does not authorize filter implementation.

## 3. Plan Dev Lead work

```text
Plan work on [actual issue links]. Leave the filter blocked.
```

The agent proposes a bounded plan before execution. It shows the scope, allowed actions, checks, independent review, and human acceptance steps.
It states the purpose, trial count, and expected total cost.
It also states hard caps, time and retry limits, expiry, and the control procedure.
The agent handles the operational details through the [Dev Lead runbook](../teams/dev-lead/README.md). Missing prerequisites block the affected work.

After you read the proposal, approve only that exact plan:

> Approve only plan [presented plan reference] for [actual issue links], within its stated actions, costs, and limits.

This approval does not extend the plan or replace separate delivery authorization. A missing capability does not authorize installation or a live trial.

## 4. Manage the team

Use the authenticated host conversation or control channel that the agent established. These prompts express intent, not CLI commands.

| What you want | Example prompt |
| --- | --- |
| Status | “Show progress, blockers, and remaining limits.” |
| Prioritize | “Do the shortcut documentation next. Leave the filter blocked.” |
| Pause | “Pause new assignments and delivery. Report the active work.” |
| Stop | “Stop active work safely and preserve the changes.” |
| Resume | “Reconcile the current run, then resume within valid approval.” |
| Recover | “Recover the interrupted run before starting replacement work.” |
| Review | “Show the candidate, check results, and independent review.” |

Pause is not an instant kill. The agent reports active work and distinguishes a requested stop from a confirmed stop.
Resume and recovery reconcile ownership, sessions, requirements, uncertain effects, and remaining limits. They do not reset costs or renew expired approval.
If ownership, controls, or termination remain unknown, replacement work stays blocked.

## 5. Review and deliver

> Show how this candidate meets each acceptance criterion, including independent review and any missing checks.

For Task Garden, inspect empty, whitespace-only, and valid titles. Compare the shortcut documentation with the actual app.
A missing UI check remains an acceptance gap. “Looks good” and review approval do not authorize delivery.
After you inspect the presented candidate and target, use a separate request for each delivery action:

- “Commit candidate [presented candidate] with DCO sign-off. Do not push.”
- “Push commit [reviewed commit] to [named remote and branch].”
- “Create a PR for [reviewed branch/commit] against [named target]. Do not merge.”
- “Merge [actual PR] at [reviewed candidate] after the required checks and reviews pass.”

These are separate examples, not advance approval of a delivery sequence. Candidate or requirement changes need reassessment.
Ordinary team prompts do not replace delivery authorization.
Issue closure needs acceptance evidence or an explicit cancellation decision and authorized tracker writes.

## 6. Use Spacedock instead

Choose Spacedock instead of the Dev Lead loop for the same work. Do not run both teams against the same issues.
Keep the tracker for manual planning. Automated board integration and our continuous-execution wrapper remain future work.

| Intent | Example prompt |
| --- | --- |
| Prepare | “Prepare a native Spacedock workflow for Task Garden. Do not launch it.” |
| Plan | “Show the native workflow plan for [actual issue links]. Leave the filter blocked.” |
| Status | “Show the native workflow status and blockers.” |
| Gate rework | “Request rework on this gate candidate: [specific correction].” |
| Gate approval | “Approve this presented gate candidate for [named next stage] only.” |
| Resume | “Reconcile native state and live workers before resuming within valid approval.” |

The agent uses the actual installed native entry procedure, not a universal command. Preparation does not invoke commissioning or launch a pilot.
Before operation, the agent reports required Git/state effects, costs, limits, and permissions.
Native gate approval does not authorize commit, push, PR, or merge.
This template supplies documents only. Actual tools, access, and permissions are required. Missing prerequisites stay explicit, not simulated.
For details, see [team adoption](../guidelines/agent-teams.md), the [Dev Lead runbook](../teams/dev-lead/README.md), and the [Spacedock runbook](../teams/spacedock/README.md).
