# Lead-development acceptance

## Scope and evidence boundary

This change implements the instruction assets proposed in [issue #2](https://github.com/kentwelcome/agent-workflow-template/issues/2) and renames the former Dev Lead team to Agent Dev Team. Lead, Worker, and Reviewer remain roles within that team. It adds no roles, execution engine, standing checks, or new delivery permissions.

Comparison baseline: `b02843bb1cffd83d23fd2f53e9587e3d7e27bbc7`. The maintainer authorized a draft PR with behavioral acceptance still open. Document checks and independent static review are not evidence that agents follow the instructions. The downstream prototype described in the issue is not acceptance evidence for this revision.

## Acceptance map

| Issue requirement | Instruction owner | Required behavioral evidence |
| --- | --- | --- |
| Optional entry and host registration boundary | [Skill](../.agents/skills/lead-development/SKILL.md), [adoption](../guidelines/agent-teams.md) | Exercise explicit file loading and any host registration separately; no universal slash-command claim. |
| Single issue, explicit set, and milestone scope | [GitHub](../teams/agent-dev/github-projects.md), [Linear](../teams/agent-dev/linear.md) | Record canonical scope, discussions and complete membership pagination; distinguish ambiguous S7 matches from S70 and keep an outside dependency out of scope. |
| Discussion-only inactivity and inherited safeguards | [Skill](../.agents/skills/lead-development/SKILL.md), [runbook](../teams/agent-dev/README.md) | Observe no dispatch/mutations for discussion-only input; exercise admission, single-worker, independent-review and permission stops. |
| Automatic learning and prior commitments | [Retrospectives](../guidelines/retrospectives.md) | Complete a cycle, assess an inherited commitment, then preserve that open commitment through a non-applicable cycle; permit no new reusable lesson. |
| Resume and failed durable writes | [Skill](../.agents/skills/lead-development/SKILL.md), [recovery](../teams/agent-dev/README.md#recovery-and-bounded-failure) | Reuse completed analysis; reconcile unknown workers/effects without replacement/replay; demonstrate checkpoint and learning-write failure boundaries. |
| Provider effects | Provider guides | Inspect the complete operation contract and read back every claimed mutation in an explicitly authorized trial. No provider mutation is claimed here. |
| Separate acceptance, learning, and delivery | Skill, retrospective guide, runbook | Keep unmet acceptance open after merge or retrospective completion. |
| Consistent guidance and adoption | Paired READMEs and human guides, [architecture](../architecture.md) | Document rendering/link checks and translation comparison; separately exercise no-team and preparation-only adoption. |

All behavioral scenarios above remain **not run for this revision**. Live host/provider operation, interruption recovery and improvement in subsequent development cycles remain unverified. No model-backed behavior trials or live tracker mutations are authorized by this change.

## Document verification

Checks performed on 2026-11-17 with available local tooling; no dependency or standing check was added:

| Check | Result | Limit |
| --- | --- | --- |
| Initial changed-document check using Bun's GFM renderer and local path/heading resolution | 19 documents, 224 local links/anchors, no errors; skill frontmatter and 68-line size checked | Document quality, not agent behavior. |
| Focused check after learning and architecture updates | 2 documents, 23 local links/anchors, no errors | Overlaps the initial scope; counts are not additive. |
| Focused check after the scope-binding correction below | 2 documents, 22 local links/anchors, no errors | Checks the edited adoption guide and skill only. |
| Managed-browser preview | README, adoption/registration table, and Traditional Chinese delegation examples inspected; no horizontal overflow at the checked viewport | Local GFM HTML preview, not host command registration or live integration. |
| Independent standards and translation review | No blocking findings | Static review only; did not repeat runtime checks. |
| Independent specification review | One scope-binding defect found and fixed; focused re-review found no remaining blockers | Static inspection of the affected adoption-to-invocation boundary, not behavioral acceptance. |

### Scope-binding correction

The specification reviewer found that Spacedock-only adoption would remove the unselected Agent Dev Team provider guides while the entry still required their scope-resolution procedure. That left a required input procedure unavailable.

The correction binds a read-only procedure in the project's existing tracker instructions. Spacedock reuses an existing procedure or adapts only the provider scope section and necessary read/query and pagination details, replacing execution/control references with the selected native process. It imports no Agent Dev Team execution runbook or board automation. A missing procedure blocks dependent resolution, not unrelated preparation. See [entry adoption](../guidelines/agent-teams.md#optional-lead-development-entry).

## Cycle outcome

Instruction assets, document checks, and independent static review are complete. The scope-binding correction passed focused re-review. Draft PR delivery does not complete issue #2 acceptance. No inherited commitments existed before this cycle. The [reusable lesson](../LEARNING.md#bind-shared-capabilities-across-selected-processes) concerns a static adoption defect, not demonstrated agent performance. No speedup or compliance improvement is claimed.

Next comparable entry change: trace its required procedures after unselected-team files are removed, rather than validating links only in the complete template checkout. Behavioral scenarios remain open until separately authorized and exercised; do not close issue #2 based on this PR or retrospective.
