# Review guidelines

[All guidelines](../README.md)

## Review inputs

Identify the candidate revision or stable diff, requested outcome, acceptance criteria, and changed files. Include relevant untracked files. Identify applicable repository policies and available verification evidence. If the candidate changes during review, identify what you must review again.

For material changes, use a reviewer independent of the implementation. Select reviewers for relevant expertise. Use the consuming project's policy to select tools and reviewer counts. Do not substitute an automated tool's silence for a completed review.

For changes to authorization, publication, or recovery paths, consider an independent review of the design before implementation as well as of the integrated candidate. Use design review to look for missing authority checks; inspect recovery and receipt behavior on the integrated candidate.

## What to review

- Check correctness, supported behavior, security/privacy boundaries, state ownership, error paths, compatibility obligations, and maintainability in the changed scope.
- Trace effects through affected callers and contracts. For instructions, check prerequisites, permissions, stop conditions, and contradictory or duplicated rules.
- Compare claims with actual evidence. Read passing results rather than reflexively repeating them. If evidence is missing, stale, contradictory, or does not exercise the claimed boundary, run a focused check.
- For effect-producing and access-controlled paths, check refusals, identities that are internally consistent but wrong, and interruption and restart between a durable write and its external effect, not only the successful path.
- Apply the [ADR review rules](architecture-decisions.md#review) when technical decisions are affected. Check the candidate against applicable accepted records, decision authority/evidence, and any authorized replacement; do not treat implementation or passing checks as acceptance.
- Keep the candidate stable. Unless explicitly assigned otherwise, report findings without editing the implementation during review.

## Actionable findings

For each blocking finding, give a specific location, violated requirement or supported invariant, reachable trigger, observable impact, and evidence. Classify severity by impact and likelihood, not personal preference.

```text
Finding: short description and severity
Location: path and line or symbol
Basis: acceptance criterion, contract, or repository rule
Trigger and evidence: input/state and observed failure or code path
Impact: affected user-visible behavior
Remedy: smallest sufficient correction
```

Separate demonstrated defects from questions, optional suggestions, and unproven risks. Do not require new abstractions, dependencies, permanent checks, or extra supported behavior merely because they can be useful. Escalate a real scope or policy decision to the owner.

## Disposition and completion

For each finding, record its disposition:

- Fixed, with evidence.
- Not applicable, with reasoning.
- Explicitly accepted risk, with the responsible person's approval.

Keep deferred findings visible with an owner and next action. Do not silently resolve them.

After fixes, verify the affected behavior. Review the updated scope against the final candidate. Reply to review threads. Resolve only findings whose disposition has supporting evidence. Explain out-of-scope requests and leave them open for the owner to decide.

Route fixable findings to the implementer who owns the change, and keep an owner and next action on the candidate until the findings are dispositioned. A rejection must not leave work claimed with nobody acting on it. If the integrator changes an authorization, publication, or recovery path after the final review, return that change to the reviewer for a focused check before delivery.

For stacked changes, review each layer as it will merge. A fix in a later layer does not make an earlier layer independently ready. Flag dependent PRs that need retargeting; the authorized delivery owner retargets them before a merged base branch is deleted.

State the candidate, verdict, blocking findings, verification performed or supplied, and remaining gaps in your final review. Lead with the recommendation, such as **Recommend merge** or **Recommend not merging**, followed by the decisive reason. If a reviewer times out, is unavailable, or a required check is missing, report the review as incomplete or blocked. Do not report approval. For a waiver, record who authorized which exception. Do not present a waiver as a clean review. Review approval does not authorize merge, release, deployment, or publication.

When a PR review is to be published, use an actual human-readable PR comment or submitted review identifying the reviewed candidate by its exact head revision; a PR body or private report alone is not the published review. Confirm publication and retain its link. If the head changes afterward, compare the new diff with the reviewed one, review the changes, rerun affected checks, and update the published result. If publication is unauthorized or fails, report the gap without claiming it was posted.
