# Retrospective guidelines

[All guidelines](../README.md)

## When and why

Use a retrospective after meaningful delivery, a coordination failure, an incident, or repeated friction. Do not require a ceremony for every small edit. Improve the next comparable task. Do not use the retrospective as a commit summary or to grade individuals.

When a project chooses milestone closeout retrospectives, distinguish accepted milestone delivery, completed retrospective analysis, and delivery of any resulting changes. On resume, reuse completed analysis and reconcile any pending review or delivery instead of repeating it. A milestone policy does not itself grant permission to commit, publish, merge, or start another run.

## Start with evidence

Record the scope, intended outcome, observed outcome, and relevant evidence links. Separate facts from interpretations. Before comparing measurements, explain surprising results and reconcile conflicting measurements. If evidence is unavailable or inconclusive, say so.

```text
Context: task or period and intended outcome
What worked: observed practice and evidence
What to improve: observed failure/friction, impact, and contributing cause
Next-run actions: concrete change, owner, and when to apply it
Verification: how to tell whether the action helped
Open questions: missing evidence or decisions
```

Prefer one or two specific actions over a long list of generic advice. Tie each action to an observed problem and a way to evaluate improvement. Do not expand product scope or impose a new tool or gate without authorization.

## Curate durable learning

A reusable lesson includes an applicability condition, a concrete action, why it helps, and a source:

```text
When: a review relies on evidence from a candidate that later changed
Do: identify the affected checks and review the changed scope again
Because: earlier evidence may no longer describe the delivered candidate
Source: link to the review or retrospective that established the lesson
```

Store reusable lessons in [LEARNING.md](../LEARNING.md). Keep approved policy in the guide that owns the topic. Link to that policy instead of copying its rules into the learning record.

Remove private details. Generalize only as far as the evidence supports. Merge duplicate lessons. If their assumptions no longer hold, retire or revise them.

A retrospective does not authorize policy changes or external actions. Propose substantive policy changes for approval. After approval, update the owning guide and any affected existing documentation. On the next relevant task, verify whether the adopted action helped. If the evidence disagrees, revise the action.

## Update the learning record after every run

Before declaring any retrospective complete, update [LEARNING.md](../LEARNING.md):

1. Read the existing lessons and retrospective records.
2. Add, revise, merge, or retire lessons based on this run's evidence. Preserve unrelated lessons.
3. Add a short run record with the date, scope, evidence reference, and lesson changes.
4. Include the next action or unresolved decision in the run record.
5. If there is no new reusable lesson, record that outcome and its reason. Do not invent a lesson.
6. Verify that the learning record reflects the evidence, limits, and actions from this retrospective.

For each lesson, state when it applies, what to do, why it helps, and its source. Separate proposed policy changes from approved rules.

When adding the first entry, replace the initial empty-state text. Keep previous run records. Use evidence references to local files, issues, or observed scenarios without exposing private transcripts.

If you cannot update LEARNING.md, report the blocker and leave the retrospective incomplete. Include the changed learning path in your handoff. Updating this file does not authorize a commit or publication.
