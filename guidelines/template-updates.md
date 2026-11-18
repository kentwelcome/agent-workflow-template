# Template versions and updates

[All guidelines](../README.md)

## Scope and ownership

Use this guide to record which template baseline a project adopted and to review later changes without losing project customizations. This is a documentation procedure, not an updater, installer, or workflow engine. It does not fetch, apply, or publish changes automatically.

This guide belongs to the template repository only. Do not copy `guidelines/template-updates.md` into an adopting project or require a local copy for updates. The project retains its adopted workflow files, version marker, and source/adaptation record. When a newer template is provided, read this guide from its selected source revision through authorized access. If the source cannot be read, report the missing access. Do not create a replacement guide in the target.

The template maintainer owns the source [`VERSION`](../VERSION) and [`CHANGELOG.md`](../CHANGELOG.md). A maintainer-approved template change must update the changelog and, when needed, the source version. The adopting project's maintainer owns its adoption record, local policy decisions, and approval of upgrades. An agent may prepare changes within the granted scope; it does not gain permission to commit, push, tag, release, install, launch teams, or change remote state.

Keep these two files distinct:

- Source `VERSION`: the template's plain semantic version, with a final newline.
- Target root `.agent-workflow-template-version`: the plain source version adopted after successful verification, also with a final newline. Write it only at completion.

Do not replace a target application's `VERSION`, package version, or release process. The target marker is not executable configuration. It records an adopted baseline, not byte-for-byte identity with the template or proof that agents follow its policies.

## Maintain source versions

For template releases, follow the [release process](../RELEASING.md). Complete consistency review and wording refinement before preparing release metadata. Keep content-review changes and version/changelog updates in separate commits.

Use `MAJOR.MINOR.PATCH` without a `v` prefix in `VERSION` and the target marker. Record the affected policies, adoption changes, and any migration actions in the changelog.

| Change | Version rule |
| --- | --- |
| Typo, broken link, or clarification that does not change policy strength, permissions, or adoption behavior | Patch increment |
| Compatible addition that preserves existing policy and adoption behavior | Minor increment |
| Incompatible policy, permission, or adoption behavior change | Major increment; before `1.0.0`, minor increment |

A patch must not silently weaken or strengthen a policy or widen permission. Classify by the effect on adopters, not the number of edited lines. Explain breaking changes and the required migration even before `1.0.0`.

Use the changelog's unreleased section for work that is not yet a stable baseline. Before presenting an adoption or upgrade baseline, identify an immutable full source commit SHA. That commit must contain the version and all intended template changes. Confirm the `VERSION` contents at that exact commit.

A branch name, a version string alone, or a dirty worktree is not a reproducible baseline. If a tag is used, resolve it to the full commit SHA and record both. Do not assume a tag exists because `VERSION` does.

The initial `0.1.0` worktree is an unreleased baseline, not evidence of a published release or tag. Committing, tagging, or publishing it requires separate authorization. Local adaptation may be prepared while a baseline is pending, but must not be recorded as a completed versioned adoption until the immutable source and verification requirements are satisfied. Do not invent a SHA for uncommitted content. Once a version is published, do not move its baseline to different content; use a new version for later changes.

## Record a clean adoption

Follow the [README adoption steps](../README.md#adopt-in-a-new-project) and [team adoption guide](agent-teams.md). Do not copy this template's project-specific `AGENTS.md`, product-independent README, architecture facts, or learning history into the target as project facts.

1. Identify the intended source repository and immutable full commit SHA. Read `VERSION`, the changelog, and the applicable instructions at that commit. If a tag was supplied, verify its resolved SHA rather than relying on its name. Do not mix files from different source revisions.
2. Read the target's instructions, policies, architecture, learning records, README language, team choice, tracker, and permission boundaries. Preserve existing content and unrelated local changes. For an empty project, record missing facts rather than inventing tooling or commands.
3. Adapt the separate shared guidelines except this template-only update guide, and generate or merge project-specific instructions. Adopt no team or only the selected team's files under the team guide. Do not introduce a new team selection merely because an upstream version includes a team.
4. Add a concise adoption record to target `AGENTS.md` or its linked existing adoption notes. Record the items below; the plain version marker is not a substitute for this provenance.
5. Complete the verification checklist and report evidence and gaps. Write `.agent-workflow-template-version` last, only after the required checks pass and unresolved policy decisions are settled.

The adoption record must contain:

- Source repository identity, version, and full immutable commit SHA; the tag as well if one was used. The version must match source `VERSION` at that SHA. Use a credential-free repository identity, never an authenticated URL or personal filesystem path.
- Adapted source paths and their target paths or sections, including merged `AGENTS.md` sections and relocated guides. Identify relevant source content deliberately omitted.
- Deliberate deviations from source guidance, with their project rationale and applicable maintainer decisions. Record adaptations as adaptations, not as upstream rules.
- The selected team or explicit no-team choice, and how an existing workflow is preserved. Link an existing project binding rather than duplicating it.
- Verification results, gaps, and the decisions needed to complete adoption. Do not label pending work complete or use notes as standing permission for later actions.

Preserve the target README language. Keep shared agent-facing guidelines and learning records separate. Preserve existing `LEARNING.md` entries; a new project starts with empty learning sections, not the source project's retrospective history. Maintain project-specific architecture under the [development guide](development.md#maintain-architecturemd).

Follow the [ADR adoption rules](architecture-decisions.md#adoption-and-document-ownership). Preserve the target's decision log, IDs, statuses, approval evidence, and decision authority during adoption and upgrades. Merge guidance and links without importing source-project ADRs or rewriting accepted target decisions.

## Upgrade an adopted project

An upgrade is a reviewed merge of upstream changes and target customizations, not a replacement copy.

1. Read the target marker and adoption record. Resolve the old source SHA and confirm its `VERSION` matches the recorded old version. Identify the new immutable source SHA. Read its `VERSION`, intervening changelog entries, and `guidelines/template-updates.md` from that source revision. Resolve any supplied tag. No target-local update guide is required. If either baseline is unknown or unavailable, follow the unversioned-project procedure below before claiming an upgrade diff.
2. Preserve the target's current instructions, adoption record, marker, and affected files using an available, authorized local recovery method. Include uncommitted and untracked content; do not assume a Git commit contains all current work. Record the starting state and intended recovery scope without staging, committing, resetting, or discarding unrelated changes.
3. Compare the exact old source revision with the exact new source revision. Separately compare the target's adapted files and sections with the old source baseline. Review both differences together to distinguish upstream changes, target customizations, and conflicts. Read added, removed, renamed, and relocated source files, not just the changelog summary.
4. Propose the target changes before applying them. Map each relevant upstream change to a target path or section, explain conflicts and breaking changes, and identify checks and unresolved decisions. Do not change the target application's version or release process. Obtain the review or approval required by the target's policies.
5. Apply the agreed adaptation while preserving project policies, product documentation, architecture facts, learning records, README language, team choice, tracker, and permission boundaries. Resolve conflicts explicitly; do not select the upstream text merely because it is newer. An upstream deletion does not authorize deleting target project code or project-specific documentation.
6. Repair links and update the adoption record to describe the new source SHA, adapted paths, and deliberate deviations. Keep any in-progress record clearly pending; the previous marker still denotes the last completed baseline, not the partially updated files.
7. Perform the verification checklist. Report actual results, pending changes, and blocked checks. Only when all required checks pass and decisions are settled, finalize the adoption record and update the marker to the new version as the last change.

For a no-team project, keep no team: add no team files, binding, installation, launch, or team-execution prerequisite. Preserve any pre-existing workflow; no-team adoption is not authority to remove or stop it. Remove inapplicable links from adapted shared guidance instead of importing unselected teams to satisfy them.

For a selected-team project, update only that team's adopted files and shared guidance. Preserve its project binding, provider choices, permissions, and capability evidence. A new runbook does not verify the host or grant permission to run it. Do not switch teams, activate another team, or launch workers as an upgrade side effect. If a policy change requires migration, present it as a separate explicit decision before dependent work proceeds.

## Recover from an interrupted or failed update

If a required check fails, a conflict remains, or the baseline cannot be verified, leave the old marker unchanged. For initial adoption, leave the marker absent. Record the attempted source SHA, affected paths, pending changes, failure evidence, and exact remaining decisions or checks in the adoption notes. Report whether partial changes remain; the old marker alone does not mean the worktree was restored.

Use the preserved starting content to restore only this update's edits when restoration is appropriate and authorized. Never use a broad reset or overwrite to remove unrelated user changes. If the update was interrupted after record or marker writes, inspect both against the actual completed checks and preserved starting state; restore the last completed record and marker if completion was not established. Do not infer completion from a marker that was written early.

To resume, reread current files and pending notes, recover the exact intended baselines, and reassess intervening target changes. Repeat affected checks after corrections. Keep incomplete changes visibly pending until verification succeeds; do not advance the marker to make a failed upgrade appear current.

## Existing projects without reliable version records

A missing marker is not version `0.0.0`. Do not infer an old version from similar wording, filenames, adoption dates, or a guessed tag. A marker without a reliable source SHA is insufficient for an exact old-source comparison.

First inspect available local adoption notes and repository history within authorized access. If they establish the exact prior source SHA and its version, record that evidence, compare it with current customizations, and verify the existing adoption before creating or correcting a completed marker. Do not pretend the current files are identical to that source.

If the old baseline cannot be established, state that it is unknown. Preserve current target files and prepare a fresh adoption comparison against one known immutable source revision. Review relevant source guidance against the current target, record decisions and deviations, and complete the same verification checklist. This establishes a new baseline; it does not reconstruct a historical upgrade diff. Leave the marker absent, or retain the existing unverified marker with an explicit warning in the notes, until the new baseline is fully verified. Do not invent old provenance to bypass review.

## Observable verification checklist

Use this checklist for initial adoption, a fresh baseline, and upgrades. Record each applicable check's evidence and result. A blocked required check prevents marking completion; an inapplicable check needs a reason. Do not run unapproved tools, installs, paid work, remote mutations, or team pilots just to fill the checklist.

- [ ] Source identity is credential-free. Each required source SHA is full and immutable, and the recorded version matches `VERSION` read at that exact SHA. Any recorded tag was resolved to that SHA. No worktree-only content is represented by a committed baseline.
- [ ] The source change list covers the exact old-to-new revisions, including additions, removals, renames, breaking changes, and migrations. For clean adoption or an unknown old baseline, the record explicitly says why an old-to-new comparison does not apply.
- [ ] The target customization comparison covers every affected adopted path and section. The reviewed mapping accounts for each relevant source change as applied, adapted, deliberately omitted, or blocked. Conflicts and policy decisions have recorded dispositions.
- [ ] Target `AGENTS.md` describes actual project facts and links to the separate guidelines, architecture, and learning records. Architecture facts remain distinct from plans. Existing project policies, product documentation, learning entries, unrelated local work, and README language are preserved.
- [ ] The adoption record contains the source version and SHA, path/section mapping, deviations, team choice, and verification results. It contains no credentials, private transcripts, or implied standing authorization.
- [ ] No-team adoption adds no team files or binding and requires no team pilot. Selected-team adoption contains only that team's new or updated runbooks, preserves the binding and existing workflow, and does not switch or launch teams. Capability claims remain limited to observed evidence; new or changed execution behavior is not called verified without an authorized scenario.
- [ ] Relative links and anchors resolve in their actual target locations, including relocated guides. This template-only update guide is not copied into the project, and adopted instructions do not require a target-local copy. Remove template-only and unselected-team links, or replace update references with the recorded template source location. Changed Markdown has been previewed.
- [ ] New or changed command examples match available project tooling. Required commands have actual results from the intended environment; unavailable checks remain blocked, not passed. An empty or documentation-only project has no invented build or test command. Document checks are not claimed as proof of agent behavior.
- [ ] Permission boundaries remain intact. No implicit installation, Git initialization, staging, commit, push, tag, release, remote creation, paid evaluation, or team launch occurred. The target application's version and release configuration remain separate.
- [ ] Recovery content covers affected files and local changes. Any failed or interrupted attempt retains the last completed marker, or no marker for initial adoption, with partial changes and remaining work reported honestly.
- [ ] All required checks and decisions are complete before the marker is written. The final marker contains only the verified source semantic version and a newline, and the finalized adoption record identifies its exact source commit.

A rendered document, resolved link, or recorded version does not establish live team integration or policy compliance. Follow the project's [review](review.md) and [delivery authorization](development.md#delivery-and-handoff) rules separately; completing this checklist grants no publication permission.
