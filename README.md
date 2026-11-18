# Agent Workflow Template

[English](README.md) | [繁體中文](README.zh-TW.md)

Guidelines for agents that assist with software development.

## Purpose and current scope

This repository provides working agreements for new projects. It includes [Repository Guidelines](AGENTS.md) and separate guides for agents.

The template contains documentation, with no application code or workflow engine. Reading the guides requires no runtime, package manager, or agent platform. It has no build process, test suite, or CI pipeline.

See [architecture.md](architecture.md) for the current documentation structure and boundaries.

The current template version is in [VERSION](VERSION). [CHANGELOG.md](CHANGELOG.md) records the changes. The current `0.3.0` baseline is untagged and unreleased. A version file does not mean a release or tag exists.

## Guideline documents

| Activity | Guide | Use it for |
| --- | --- | --- |
| Planning | [Planning guidelines](guidelines/planning.md) | Task breakdown, dependencies, requirement coverage, and verification plans |
| Development | [Development guidelines](guidelines/development.md) | Scope, architecture, code patterns, QA, permissions, and handoff |
| Technical decisions | [Architecture decision records](guidelines/architecture-decisions.md) | Significant choices during research, design, and implementation; rationale, approval, and decision history |
| Review | [Review guidelines](guidelines/review.md) | Independent review, specific findings, and how to resolve them |
| Issues | [Issue guidelines](guidelines/issues.md) | Features, bug reports, acceptance criteria, and blockers |
| Retrospectives | [Retrospective guidelines](guidelines/retrospectives.md) | Improvements based on evidence and lessons for future work |
| Learning | [Project learning](LEARNING.md) | Reusable lessons and a record of every retrospective |
| Agent teams | [Team adoption](guidelines/agent-teams.md) | Choose no team, Agent Dev Team, or Spacedock; opting in prepares a team without launching it |
| Template updates | [Template update guidelines](guidelines/template-updates.md) | Record adoption provenance and review later changes without overwriting project customizations |

## Working principles

- Define an outcome that you can observe. Make the smallest change that delivers the full outcome.
- Describe module boundaries, data flow, dependencies, and state ownership.
- Verify the changed behavior. Report the evidence and its limits.
- Separate defects that block delivery from optional suggestions. Record how you resolve each finding.
- Keep paid or model-based checks optional. Keep them separate from routine CI checks that produce repeatable results.
- Get approval for each delivery step and external action. Review approval does not grant permission to publish.
- Use retrospective evidence to write specific lessons. State the conditions in which each lesson applies.

Projects can adapt these defaults. The documents do not enforce checks or approval steps. They prescribe no fixed reviewer count or coverage percentage.

## Agent team runbooks

New to managing an agent team? Follow the [human user guide](docs/agent-team-guide.md), which walks through a task-list app example from setup to review and delivery. It is also available in [Traditional Chinese](docs/agent-team-guide.zh-TW.md).

Agent teams are optional. Choose no team to use the project guidelines without adding team files or setup requirements.

Choose [Agent Dev Team](teams/agent-dev/README.md) for our Lead/Worker/Reviewer process with GitHub Projects or Linear procedures, or [Spacedock](teams/spacedock/README.md) for native workflow preparation. These are reusable instructions, not an installed orchestration engine. Target-host operation and provider integrations remain unverified until their authorized acceptance scenarios run.

Spacedock continuous execution and automated board integration remain future work. Basic project-level tracker selection applies to either team. Follow the [adoption guide](guidelines/agent-teams.md) for prerequisites, project bindings, and verification boundaries.

A project with a selected team can also opt in to the [lead-development entry](guidelines/agent-teams.md#optional-lead-development-entry). It delegates one issue, an explicit issue set, or a named milestone through the selected team's rules. The portable form asks the agent to read the adopted skill. Use `/lead-development` only where the host's registration was verified. This template installs no command. Illustrative requests:

```text
Read [adopted skill path] and lead development of [actual issue link]. Do not commit or push.
Read [adopted skill path] and lead development of [issue link A] and [issue link B] only.
Read [adopted skill path] and lead development of the [milestone name] milestone in [tracker project].
Using [adopted skill path], explain how you would split [milestone name]. Do not start work or change the tracker.
```

The last request is discussion only: it starts no worker and changes nothing. Invocation does not bypass team prerequisites or grant commit, push, PR, merge, paid-run, or tracker-write permission.

## Adopt in a new project

1. Inspect the target project and read the context supplied by the user. Read existing instructions, product documentation, source files, manifests, and scripts. Separate implemented behavior from planned work.
2. Generate a project-specific `AGENTS.md` in English. Do not copy this template's `AGENTS.md` or treat its repository facts as defaults. If the target already has one, update it without discarding existing instructions. Base its content on the target project and the user's requirements.
3. Copy or merge the project guidelines and `LEARNING.md` without overwriting existing policies or learning records. Exclude `guidelines/template-updates.md`: it stays in this template repo. For project updates, read it from the selected template source revision. Do not copy `.git`, local configuration, private evidence, or credentials. For a new project, start with empty learning sections instead of importing another project's history.
4. Add guide links to the project README. Preserve its product documentation. Adapt the policies to the project. Record policy changes in the guide that owns each topic.

   The two README versions introduce this template only. Do not copy them into the target project or create a translated README as part of adoption. Keep the target project's existing README language. For a new README, use the project's chosen language.
5. Get the maintainer's agreement on permissions and review requirements. Do not copy another project's permission to push, publish, or spend money.
6. Create or update root `architecture.md` under the [architecture maintenance rules](guidelines/development.md#maintain-architecturemd). Link it from the project's README and `AGENTS.md`. Adopt the [ADR guide](guidelines/architecture-decisions.md#adoption-and-document-ownership), preserve existing decision records and authority, and link the actual or intended decision-log location from `AGENTS.md`. Create records only when a qualifying decision arises; do not copy another project's decisions.
7. Establish issue tracking under the [tracker setup rules](guidelines/issues.md#set-up-issue-tracking): ask which Linear project to use or whether to create a GitHub Project board. Preserve existing trackers and obtain authorization before remote creation.
8. Choose no team, Agent Dev Team, or Spacedock under the [team adoption guide](guidelines/agent-teams.md). If you opt in, adapt only the selected team's files, repair relocated links, and record missing prerequisites. Add the lead-development entry only if the maintainer also opts in to it. Otherwise, finish adoption without adding a team. Preparation does not launch teams or install tools.
9. Verify each documented command in the intended environment. Preview the Markdown. Open each local link.
10. Only after full adoption verification, record the source repo, source version, and immutable full commit SHA. The source `VERSION` at that SHA must match the recorded version. Record adapted paths or sections and deliberate deviations in the target `AGENTS.md` or linked adoption notes. If a source tag is available, resolve it to its full SHA. Do not invent a tag or commit for uncommitted content. Then write the plain source version and a newline to the target root `.agent-workflow-template-version`. Do not overwrite the application's `VERSION` or package version. If verification is incomplete or the source cannot be identified, report what is pending without marking adoption complete. Follow the [template update guidelines](guidelines/template-updates.md).

The generated `AGENTS.md` must describe the project's purpose, architecture, data flow, directories, commands, code patterns, important files, runtime, and QA. Link to `architecture.md`, the selected issue tracker, the separate guidelines, and `LEARNING.md`. Keep the architecture summary brief and do not duplicate full policies.

Also add this short feedback instruction to the generated `AGENTS.md`, using its existing template source record:

> When asked to contribute workflow improvements upstream, read the contribution guide from the recorded template source. Prepare a reusable diff and PR description for review. Do not publish without authorization.

Keep `CONTRIBUTING.md` and `.github/pull_request_template.md` in the template repo; do not copy them or replace the target project's contribution guide or PR template. This feedback path needs no new target metadata file, scripts, services, CI, or agent team.

For an empty project, use the supplied context and identify decisions that remain open. Do not invent source directories, tooling, or commands. Ask about missing decisions that block setup. If repository evidence conflicts with the supplied context, report the conflict before choosing either. Follow the project's decision and authorization rules when resolving it.

Keep the separate, English-only guideline files for agents. `AGENTS.md` is the entry point, not a replacement for the guides. Every retrospective must update the English-only `LEARNING.md` under the [retrospective guidelines](guidelines/retrospectives.md).

An example adoption request:

```text
Adapt this template to the target project using its files and my supplied context.
Generate project-specific AGENTS.md content. Do not copy the template's AGENTS.md.
Preserve existing project instructions and distinguish current facts from plans.
Keep the separate English guides and LEARNING.md.
Preserve the target README language; do not add a translation.
Verify the documented commands and links. Report unresolved decisions and verification gaps.
Do not commit, push, publish, or perform other unauthorized external actions.
```

If the agent tool does not load `AGENTS.md` automatically, tell it to read the file. Markdown files do not install tool integrations or enforce a workflow.

## Update an adopted project

Read the [template update guidelines](guidelines/template-updates.md) from the selected newer template revision, not from the adopting project. Projects do not need a copy of that file. Compare the exact old and new source revisions alongside the target project's customizations; do not replace adapted files wholesale. Preserve project instructions, architecture, learning records, language, permissions, and the selected team or no-team choice. A recorded version identifies the adopted baseline, not byte-for-byte identity with the source.

Ask for a plan first:

```text
Plan an update from our recorded template baseline to [accessible source revision].
Read the update instructions from that template revision. Show the changes and conflicts for review before applying.
```

Do not guess a missing baseline or silently switch teams. Apply only the reviewed scope within project permissions. Only after full verification, update source provenance and write the marker last. If an update fails, leave the old marker in place and report pending work. This is a documented process, not an automatic updater.

## Contribute improvements

If you improved the adopted workflow, ask your agent:

```text
Prepare feedback to the workflow template from our guideline improvements.
```

The agent follows the upstream [contribution guide](CONTRIBUTING.md), prepares a focused change against current upstream, and fills the [PR template](.github/pull_request_template.md) for review. It excludes private project details and reports verification limits. Commit, push, and PR creation require explicit authorization. Contributing does not update the project's adopted version.

## Maintain the template

Follow the template-only [release process](RELEASING.md) before publishing a version. Review guideline consistency and refine wording first. Commit content changes separately from version and changelog updates.

Keep each policy in one English guide. This template's README has a Chinese translation. Update these two README versions together so that their meaning stays the same. This requirement does not apply to projects that adopt the template. Preserve filenames, examples, permissions, and the strength of each requirement. Ask the maintainer to resolve differences in meaning.

Neither README language takes priority over the other.

For this repository, verify the document display, links, consistency, examples, and claims about tools. Verify that examples contain no private information.

The repository has no build, test, or lint command. Document checks do not establish whether agents obey the instructions. That requires a separate evaluation of agent behavior.
