# Changelog

This file records template changes and adoption impact, not the adopting project's releases. See [template updates](guidelines/template-updates.md) for version rules and the upgrade procedure. A version entry does not mean a Git tag or GitHub Release exists.

## 0.3.0 — Unreleased

- Add an optional `lead-development` skill that follows the selected project process, resolves bounded tracker scope, and triggers the shared learning loop. Slash-command registration remains host-specific and unverified; no launcher is installed.
- Rename the Dev Lead team to Agent Dev Team and move its runbooks from `teams/dev-lead/` to `teams/agent-dev/`. Adopters should update links and team labels without changing role names, permissions, or existing execution state.
- Require delegated cycles to capture meaningful evidence, consolidate retrospectives at their agreed boundary, and carry unresolved commitments forward. Preserve existing execution records; automatic learning does not authorize policy changes.
- Behavioral acceptance for issue #2 remains open. Document checks and static review do not establish host/provider operation or agent compliance.
- Add a shared ADR process and record format for significant technical choices during research, design, implementation, and review. Adoption preserves existing decision logs and authority; new logs start only when a qualifying decision arises. No team, generator, CI, or execution permission is added.

## 0.2.0 — Unreleased

- Add concise progress reporting and candidate-bound published review guidance.
- Clarify caller-boundary verification, independent checks, cleanup evidence, and retrospective analysis versus delivery.
- Add an upstream contribution guide and feedback PR template. Adoption adds only a short instruction to the target `AGENTS.md`; project contribution files, source records, and version markers remain unchanged during feedback preparation.
- Require returning this template checkout to local `main`, fetching, and fast-forwarding after an authorized PR merge, without discarding local work.
- Adopters should merge these additions with their existing policies and permissions; no automated team execution or delivery authorization is added.

## 0.1.0 — Unreleased

Initial versioned baseline. No release date or tag is assigned yet.

### Included

- Shared planning, development, review, issue, retrospective, and learning guidance.
- Root `architecture.md` maintenance and project-level issue-tracker selection rules.
- Optional Dev Lead or Spacedock team instructions, with no-team adoption supported.
- English and Traditional Chinese human guides with short management prompts.
- Template version tracking and a customization-preserving upgrade procedure kept in the template repo, not copied into adopting projects.
- A template-only release process with consistency review and wording refinement before separate release-metadata commits.

### Adoption impact

For new adoption, follow the version-recording procedure after verifying the adopted files. The target's `.agent-workflow-template-version` identifies its template baseline, not its application version. Retain the exact source revision and adaptation notes in the project's instructions.

For projects adopted before version tracking existed, do not assume they match `0.1.0`. Establish their source baseline from evidence, or perform the documented baseline reconciliation before assigning a version. Do not replace customized instructions or project learning with template copies.

### Limits

Team runbooks are instructional assets, not an orchestration engine. Live host/provider acceptance and Spacedock execution remain unverified. This version does not grant installation, execution, remote-write, or delivery permissions.
