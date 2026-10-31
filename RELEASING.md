# Template release process

This procedure is for maintainers of this template repo. Do not copy it into adopting projects. Releases publish a reviewed template baseline, not an application or an orchestration engine.

## 1. Review and refine the content

Before each release, identify the candidate changes since the previous release. For the first release, review the complete template. Read the current [architecture](architecture.md), [review guidelines](guidelines/review.md), and [version rules](guidelines/template-updates.md#maintain-source-versions).

- Review guideline consistency across the shared guides, team runbooks, adoption instructions, architecture, and human guides. Check policy ownership, prerequisites, permissions, stop conditions, and claims about supported behavior. Resolve contradictions rather than adding a second rule.
- Refine English and Traditional Chinese wording. Keep facts, conditions, requirement strength, and permission boundaries intact. Compare both README versions and both human guides for equivalent meaning. Keep agent-facing guides in English.
- Preview the Markdown and verify local links, anchors, examples, file references, and tooling claims. Check for private information. Record verification limits; document checks do not establish agent compliance or live team support.
- Obtain independent review for material changes under the review guidelines. Resolve blocking findings and verify the final candidate. Any later content change requires review of the affected scope.

When authorized to commit, make a signed-off content commit for the review fixes and wording changes. Do not include the version bump, changelog update, or release notes in this commit. If no content changes are needed, record the review result without creating an empty commit.

## 2. Prepare the version and release notes

Only after the content review is complete:

1. Select the release version using the existing version rules. The first release may use the unreleased version already in `VERSION`; later releases need a new version. Do not reuse a published version for different content.
2. Set `VERSION` to the selected `MAJOR.MINOR.PATCH`, without a `v` prefix, and keep its final newline.
3. Update `CHANGELOG.md` with a release section bearing the same version and the intended release date. Replace that version's unreleased status. Describe changes, adoption impact, required migration actions, and known limitations. Remove stale statements that the selected version is still an unreleased worktree; do not change illustrative version examples merely because a new version is being released.
4. Use that versioned changelog section as the source for the GitHub Release notes. The release title and notes must identify the same version. Include migration guidance and limits, not just a list of commits. Do not claim that a release has been published before publication succeeds.
5. Review the metadata diff and confirm that the version, release notes, and release-status statements agree. Recheck changed Markdown and links. If this exposes a policy or wording defect, fix and review it in a content commit before completing the metadata commit.

When authorized, make a separate signed-off release-metadata commit containing the version, changelog, and related release-status corrections. Do not combine or squash it with the content-review commit. Keep unrelated changes out of both commits. If publication is delayed, update the intended date and commit the correction with authorization before tagging.

## 3. Tag and publish with explicit authorization

Review completion does not grant delivery permission. Obtain explicit authorization for commit, push, tag, and GitHub Release publication; approval of one does not authorize the others. Do not change repository visibility as part of a release.

1. Identify the full commit SHA containing the reviewed content and final release metadata. Check the DCO sign-off on each release-preparation commit. Confirm that `VERSION` at that SHA matches the changelog entry and intended release notes.
2. After push authorization, push the intended commits to the release branch and verify the remote SHA. Do not include unrelated work.
3. After tag authorization, create and push `vMAJOR.MINOR.PATCH` at that exact SHA. Check for an existing tag first; do not move or overwrite a published baseline. Verify the remote tag resolves to the intended SHA.
4. After publication authorization, create the GitHub Release for the verified tag using the reviewed changelog section. Check the published title, version, date, notes, tag, and resolved SHA. If a step fails, report the actual state and remaining action; do not report the release as complete.

The release record consists of the versioned changelog entry, immutable source commit, tag, and GitHub Release. Report the release URL and exact SHA after verification. Adopting projects then follow the [template update guide](guidelines/template-updates.md); publication does not automatically update them.
