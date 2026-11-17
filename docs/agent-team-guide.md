# How to use an agent team

[English](agent-team-guide.md) | [繁體中文](agent-team-guide.zh-TW.md) · [Template README](../README.md)

## 1. Adopt the template

Open your project in your agent host: the app or terminal where you talk to the agent.
Replace the location below with an actual authorized local template checkout or an accessible repo URL. Do not use an invented URL.

```text
Adapt the template at [accessible template location] to this project.
Read its adoption guide and ask whether I want no team, Agent Dev Team, or Spacedock.
```

The agent reads the project first, preserves existing instructions, and asks which option you want. Reply with one short choice:

| Choice | Example reply | Result |
| --- | --- | --- |
| No team | “No team.” | Adopt the shared guidelines, architecture, and tracker setup without a team. |
| Agent Dev Team | “Prepare Agent Dev Team only.” | Prepare one Lead, one implementation Worker at a time, and independent review by a Reviewer. |
| Spacedock | “Prepare Spacedock only.” | Prepare a native workflow with stages, independent validation, and human gates. |

No team means no new team files, project binding, installation, or team run. It does not silently remove an existing team.
An opt-in prepares instructions only. It does not install tools, initialize Git, or start workers. Tracker creation also needs separate permission.
The agent preserves existing instructions, workflows, learning records, and README language. It reports overlap before changes and asks only about unresolved decisions.

The source template version is in [VERSION](../VERSION). The current `0.1.0` baseline is untagged and unreleased.

After full adoption verification, the agent records the source repo, source version, and immutable full commit SHA. The source `VERSION` at that SHA must match the recorded version. The agent records adapted paths or sections and deliberate deviations in the target `AGENTS.md` or linked adoption notes. If a tag is available, it resolves the tag to its full SHA. It does not invent a source revision for uncommitted content.

The agent writes the plain source version and a newline to the target root `.agent-workflow-template-version` last. It does not change the app's `VERSION` or package version. If source evidence or verification is missing, adoption remains incomplete and the agent reports pending work. See the [template update guidelines](../guidelines/template-updates.md).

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

## 3. Plan Agent Dev Team work

```text
Plan work on [actual issue links]. Leave the filter blocked.
```

The agent proposes a bounded plan before execution. It shows the scope, allowed actions, checks, independent review, and human acceptance steps.
It states the purpose, trial count, and expected total cost.
It also states hard caps, time and retry limits, expiry, and the control procedure.
The agent handles the operational details through the [Agent Dev Team runbook](../teams/agent-dev/README.md). Missing prerequisites block the affected work.

After you read the proposal, approve only that exact plan:

> Approve only plan [presented plan reference] for [actual issue links], within its stated actions, costs, and limits.

This approval does not extend the plan or replace separate delivery authorization. A missing capability does not authorize installation or a live trial.

### Optional: delegate through lead-development

If your project adopted the [lead-development entry](../guidelines/agent-teams.md#optional-lead-development-entry), name the scope in one request. The portable form asks the agent to read the adopted skill. Use `/lead-development` instead only where the agent recorded a verified registration for your host.

| Scope | Example request |
| --- | --- |
| One issue | “Read [adopted skill path] and lead development of [actual issue link]. Do not commit or push.” |
| Explicit set | “Read [adopted skill path] and lead development of [issue link A] and [issue link B] only.” |
| Milestone | “Read [adopted skill path] and lead development of the [milestone name] milestone in [tracker project].” |
| Discussion only | “Using [adopted skill path], explain how you would split [milestone name]. Do not start work or change the tracker.” |

The lead resolves the exact scope first. One issue stays one issue. A set does not pull in outside dependencies; they stay visible as blockers. For a milestone, the lead reads its full membership. The name must match exactly or uniquely: `S7` never selects `S70`, and several matches get a question, not a guess. A discussion-only request starts no worker and changes nothing.

With Agent Dev Team, the entry uses the same runbook and limits as above; with Spacedock, it uses the native entry procedure in section 6. The lead reuses only approvals that already apply; otherwise it asks once for the bounded plan before work starts. Each delivery action still needs its own request. At the end of a cycle, the lead records findings and open commitments under the [retrospective guide](../guidelines/retrospectives.md). It does not change governing policy without your approval.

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

Choose Spacedock instead of the Agent Dev Team loop for the same work. Do not run both teams against the same issues.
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
For details, see [team adoption](../guidelines/agent-teams.md), the [Agent Dev Team runbook](../teams/agent-dev/README.md), and the [Spacedock runbook](../teams/spacedock/README.md).

## 7. Update the adopted template

Use an actual accessible source revision:

```text
Plan a workflow update to [accessible template version or revision].
Read the update instructions from that template, not from this project.
Show the changes and conflicts for review before applying.
```

The agent compares the exact old and new source revisions alongside your project's customizations. A version marker records an adopted baseline, not byte-for-byte identity. Missing baseline evidence must be resolved, not guessed. Updates preserve project instructions, architecture, learning records, language, permissions, and the selected team or no-team choice. They do not silently switch teams or delete project code because it is absent upstream.

Apply only the reviewed scope within project permissions. After full verification, update source provenance and write the version marker last. If verification fails, keep the old marker and report pending work. The [update guide](../guidelines/template-updates.md) stays in the template repo. Do not copy it into your project. When needed, the agent reads it from the selected newer template source revision. This is not an automatic updater and grants no commit, push, release, installation, or team-launch permission.
