# Issue guidelines

[All guidelines](../README.md)

## Make work actionable

Use a title that names the problem or desired outcome. Explain who is affected and why the work matters. State the scope, exclusions, known dependencies, and observable acceptance criteria. Keep proposed solutions separate from established requirements.

Use the project's existing tracker or planning files. Do not create a second board, identifier scheme, or workflow merely to use this template. For a small task, a short written brief can be enough.

Use the [planning guidelines](planning.md) to divide requirements into work units and connect them to verification. Keep this issue as the source for its requirements and acceptance criteria.

## Feature or improvement

```text
Outcome: what the user can do after the change
Context: current limitation and why it matters
Scope / exclusions: included and deliberately excluded behavior
Acceptance: observable outcomes and how to verify each
Dependencies / decisions: prerequisites, owner, and unresolved choices
```

Write acceptance criteria that measure the intended value, not only implementation steps. "Add an export button" is incomplete if the intended outcome is "export the selected records in the documented format." Name evidence that can disprove completion.

## Bug report

```text
Expected / actual: behavior that differs
Reproduction: minimal safe steps, input, and frequency
Environment: relevant versions, platform, and configuration
Evidence: redacted errors, logs, screenshots, or failing check
Impact: affected users or supported behavior
Workaround: if known, with limitations
```

Treat the reported observation as evidence. Separate confirmed facts from suspected causes and unknowns. Request only missing information needed to act. Do not attach credentials, private transcripts, or customer data. Use sanitized evidence or an authorized restricted channel.

## Readiness, blockers, and closure

Start work when its outcome, boundaries, and acceptance are clear enough to execute. You do not need a full design for every detail. If a decision materially changes scope, cost, risk, or external effects, record the recommended option. Before acting, obtain the required decision.

Keep blocked work visible. State the missing prerequisite, what you tried, who can unblock it, and the next action. Continue related work only if it is independent.

Close an issue only in one of these cases:

- You have evidence for its acceptance criteria.
- An authorized decision explicitly cancels or supersedes it.

Where available, link the implementation and verification. An associated merged PR does not automatically establish acceptance. Keep unmet criteria open. Move them to a clearly linked issue only with an explicit scope decision.
