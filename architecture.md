# Architecture

## Current system

This repository is a documentation-only template for agents assisting with software development. It contains no application entry point, orchestration engine, persistent runtime, or automated board integration. Reading it requires no agent platform or package manager.

## Components and boundaries

| Component | Responsibility |
| --- | --- |
| [README.md](README.md) and [README.zh-TW.md](README.zh-TW.md) | Equivalent English and Traditional Chinese introductions, indexes, and adoption instructions. This bilingual requirement belongs to the template, not to adopting projects. |
| [AGENTS.md](AGENTS.md) | Repository-specific agent entry point, navigation, constraints, and verified tooling facts. It is not copied as an adopting project's instructions. |
| [Human user guide](docs/agent-team-guide.md) and [Traditional Chinese version](docs/agent-team-guide.zh-TW.md) | Example-led setup and management walkthroughs for people. They explain the agent-facing policies without replacing them or adding an execution interface. |
| [Guidelines](guidelines/development.md) | Separate English policy owners for planning, development, [architecture decisions](guidelines/architecture-decisions.md), review, issues, retrospectives, and [team adoption](guidelines/agent-teams.md). |
| [Agent Dev Team runbooks](teams/agent-dev/README.md) | Lead, Worker, Reviewer, and GitHub Projects/Linear procedures. They specify roles and recovery obligations; they do not implement a scheduler or lock. |
| [lead-development skill](.agents/skills/lead-development/SKILL.md) | Optional opt-in entry for delegating an issue, explicit issue set, or named milestone to the selected team. It links to the team runbook, provider guides, and shared policies rather than restating them. No host registration, launcher, or configuration is supplied; `/lead-development` is valid only where a target host's registration is verified. |
| [Spacedock runbook](teams/spacedock/README.md) | Native workflow preparation and validation recipe. Spacedock supplies its own execution/state mechanisms when separately installed in a target environment. |
| [LEARNING.md](LEARNING.md) | Reusable lessons and retrospective records. A new project starts with its own learning history. |
| [Design plan](research/agent-team-design-plan.md) | Design rationale, scope, acceptance scenarios, and remaining operational verification. Research is not runtime configuration. |
| [VERSION](VERSION), [CHANGELOG.md](CHANGELOG.md), and [template update guide](guidelines/template-updates.md) | Template-owned version identity, adoption-impact history, and agent-led upgrade procedure. The update guide stays here rather than being copied into adopting projects. These do not implement an automatic updater. |
| [Release process](RELEASING.md) | Template-only consistency review, wording refinement, separate content and release-metadata commits, and authorized tag/publication procedure. Not copied into adopting projects. |
| [Contribution guide](CONTRIBUTING.md) and [PR template](.github/pull_request_template.md) | Upstream-only procedure and PR structure for reusable workflow feedback. Adopted projects receive only a short instruction in their generated `AGENTS.md`, reusing existing source metadata. No synchronization service or team dependency is added. |

## Adoption and execution flow

A user request enters through the README or project instructions. The adopting agent reads repository evidence and shared policies, offers no team, Agent Dev Team, or Spacedock, and prepares project-specific instructions, architecture, and tracker information. No-team adoption adds no team files, binding, or lead-development entry. Opt-in adoption prepares only the selected team and reports missing prerequisites; the lead-development entry is a separate opt-in on top of a selected team. Short user prompts rely on the detailed agent-facing instructions rather than repeating their checklists. Execution is a separate authorized activity in the target project, not a process running in this template repository.

Both teams link to shared policy. Agent Dev Team uses its own role and provider procedures. Spacedock uses native stages, reports, and gates; it does not consume the Agent Dev Team execution record. The lead-development entry resolves the selected process from the project binding and adds no execution ledger of its own. No shared engine, universal launcher, or cross-team state schema is supplied.

## State and external dependencies

The template stores Markdown instructions, design records, and project lessons in Git. It stores no worker sessions, live queue, credentials, or control state.

Adopting projects record the completed template baseline in `.agent-workflow-template-version`, separate from their application version. Their existing instructions retain the exact source revision, adapted locations, and deliberate deviations. An upgrade compares old and new template sources with local customizations and advances the marker only after verification. The marker is provenance, not proof of identical files or runtime compatibility.

In a target project, the issue tracker owns requirements, priority, and dependencies. An Agent Dev Team execution record owns attempt linkage and execution evidence under the lead's control. The chosen host must supply or support verified exclusive ownership and lifecycle operations; Markdown is not a lock. Spacedock instead owns native workflow state. `LEARNING.md` stays the curated lesson index and retrospective record, including open commitments carried between delegated cycles; it links execution records rather than duplicating them. Project instructions describe permissions but are not authorization grants.

The shared ADR guide separates research evidence, technical choices, and implementation progress across research, design, and implementation. An adopting project's ADRs own decision rationale and history; `architecture.md` owns its current-system description. Existing ADR conventions and decision authority are preserved. A new log is created only for a qualifying decision; this template supplies guidance and an illustrative record format, not another project's decision history or an approval engine.

GitHub Projects and Linear are optional target-project services selected during adoption. Using Spacedock requires a compatible installation and a verified preparation-only path. The runbooks describe these boundaries without installing dependencies or granting access.

## Verification limits and future work

The team files and the lead-development skill are instructional assets. Live delegation, host command registration, provider writes/controls, interruption recovery, and Spacedock execution require separately authorized target-environment verification before they can be called supported. The [design plan](research/agent-team-design-plan.md#implementation-work-units-after-approval) records those acceptance obligations. The [lead-development acceptance record](research/lead-development-acceptance.md) maps the entry's acceptance criteria; its behavior scenarios have not been run, so that acceptance remains open.

Spacedock continuous execution and automated board integration remain future work. A custom dashboard, general orchestration server, universal launcher, and automatic daemon supervision are not implemented.

Update this file under the [architecture maintenance rule](guidelines/development.md#maintain-architecturemd) when these boundaries change.
