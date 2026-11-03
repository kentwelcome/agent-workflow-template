# Contribute workflow improvements

Use this guide to bring reusable improvements from an adopted project back to this template. It also applies to direct template contributions. This is a documented procedure, not an automatic synchronization tool. No agent team is required.

This guide and the [PR template](.github/pull_request_template.md) stay in this repo. Do not copy them into adopted projects or replace those projects' contribution guides or PR templates. Adoption adds only the short feedback instruction described in the [README](README.md#adopt-in-a-new-project), using the existing source record. Existing projects receive that instruction through an authorized template update.

## Ask for feedback preparation

In the adopted project, ask:

```text
Prepare feedback to the workflow template from our guideline improvements.
```

The agent prepares a reusable diff and completed PR description for review. It does not commit, push, create a fork, or publish a PR. Resolve the source and affected files from available records before asking the user for missing information.

## Prepare the contribution

1. Read the project's instructions, adoption record, `.agent-workflow-template-version`, and relevant adapted files. Reuse the recorded source repo, version, full commit SHA, and path mappings. Do not require another metadata file or upload the adoption record.
2. Read the source repo's current contribution guide and files through authorized access. Identify the upstream destination and full comparison commit SHA. Do not guess a different destination if the recorded source is ambiguous or inaccessible.
3. Identify reusable improvements in the requested scope. Where the adoption baseline is available, compare it with the adapted files, then check which changes still apply to current upstream. Exclude project-specific policies, permissions, configuration, and unrelated work. If upstream already covers the improvement, report that and do not create an empty or duplicate PR.
4. Prepare the focused change in a separate template checkout, using current upstream paths and conventions. Do not replace the adopted project's remote, copy whole customized files, or transplant its Git history. Keep the adopted repo unchanged during feedback preparation, including its version marker and source record.
5. Inspect the proposed diff and PR text for private information before any upload. Remove private project names, URLs, issue links, local paths, credentials, raw logs, transcripts, and revealing examples. A source project name or URL is not required. Describe the reusable problem without exposing its private origin.
6. Follow the [review guidelines](guidelines/review.md). Check policy consistency, wording, permissions, links, and Markdown rendering. Compare translations when changed. For behavior claims, distinguish actual project observations from verification of the generalized proposal; document checks alone do not establish agent compliance. Report unperformed checks and limitations.
7. Fill the [PR template](.github/pull_request_template.md). Show the user the exact proposed diff, completed description, comparison revision, verification results, and any excluded categories of project-specific changes. Keep exclusions generic rather than listing private details. Mark checklist items only when their checks were actually completed.

If the adoption baseline is missing or unavailable, state that explicitly. A focused improvement can still be proposed against current upstream, but do not describe it as an exact historical diff since adoption. For direct contributions, mark the adopted baseline as not applicable.

If current upstream cannot be read, prepare only a sanitized explanation and report the access blocker. Do not claim a current-upstream patch is ready. If the contribution guide or PR template is absent from an older adopted revision, read it from the same source repo's current revision rather than requiring an upgrade first. If still absent, report the missing prerequisite instead of inventing upstream instructions.

## Deliver the reviewed change

Preparation is not permission to publish. Obtain explicit authorization for each delivery action: commit, push to the named destination, and PR creation. Fork creation also requires authorization when needed; do not assume write access or change repository visibility. Before any upload, confirm the exact diff and PR text are approved for disclosure. This applies even when the destination repo is private.

When authorized:

- Use DCO-signed commits. Keep content changes separate from the changelog update, following the [release process](RELEASING.md). Record the improvement and adoption impact under unreleased changes; do not bump `VERSION` or publish a release merely to contribute feedback.
- Check the current upstream revision again. If upstream moved, reconcile the proposed change and repeat affected verification and review before delivery. Do not silently publish a materially changed proposal.
- Push only the contribution branch to the approved repo or fork. Create the PR against the template's intended base branch, not against the adopted application's repo.
- Supply the completed template explicitly when creating a PR through an agent, CLI, or API. Do not assume the interface inserts it. GitHub's browser template is available after it is merged into the default branch; it does not create the diff or enforce privacy checks.
- Verify the created PR's destination, base, head commit, description, and URL. Report failures without claiming publication succeeded. Publish review results separately when authorized under the review guidelines; a PR description is not a published review.

PR creation does not authorize merge. An upstream merge does not upgrade the adopted project or advance its marker. Use the separate [template update procedure](guidelines/template-updates.md) for that.
