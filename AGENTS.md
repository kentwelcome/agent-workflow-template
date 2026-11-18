# Repository Guidelines

## Project Overview

This documentation-only template provides reusable guidelines for agents that assist with software development. It contains no application or workflow engine. Start with [README.md](README.md), then read the relevant guide.

This file describes the template repository only. During adoption, generate the target project's `AGENTS.md` from its files and the user's context. Do not copy this file as the target's instructions. Preserve existing target instructions, distinguish facts from plans, and link to the separate guidelines and `LEARNING.md`.

## Architecture & Data Flow

The current structure and state boundaries are documented in [architecture.md](architecture.md). The main entry points are:

- `README.md`: English onboarding, adoption instructions, and guideline index. `README.zh-TW.md` is its Traditional Chinese translation.
- `AGENTS.md`: repository-specific navigation, constraints, and verified tooling facts.
- `guidelines/`: separate, English-only planning, development, architecture-decision, review, issue, retrospective, team-adoption, and template-update guides for agents.
- `LEARNING.md`: English-only project lessons and a record of each retrospective.
- `teams/`: Agent Dev Team and Spacedock runbooks. These are instructions, not an execution engine or verified live integration.
- `.agents/skills/`: agent skills. `lead-development` is the optional, opt-in delegation entry for adopting projects with a selected team; `refine-docs` maintains this template only and is not adopted. No host registration is configured or verified here.
- `docs/`: human-facing guides. The agent-team guide has English and Traditional Chinese versions with equivalent examples and permission boundaries; keep the pair aligned when changing either. This does not require translations in adopting projects.

The suggested work flow is request → scoped issue or plan → implementation → verification → review and finding disposition → authorized delivery → retrospective and reusable learning. These are human/agent responsibilities, not automated stages. Small changes need only a brief plan; do not create a workflow system merely to follow these guides.

Keep each policy in its owning guide and link to it instead of duplicating it here. This template's two README versions must preserve the same meaning. Neither language overrides the other. Resolve substantive disagreements with the maintainer. These README translation requirements apply only to this template repository. Do not include them in generated project instructions. Preserve the target project's README language.

Before planning work, read relevant entries in [LEARNING.md](LEARNING.md). Lessons do not override project rules. Keep the separate guideline files during adoption. Every retrospective must update `LEARNING.md` as required by the [retrospective guide](guidelines/retrospectives.md).

Maintain template versions and adoption-impact notes under the [template update rules](guidelines/template-updates.md). That guide stays in this template repository; exclude it from project adoption and read it from the selected newer template revision for upgrades. `VERSION` identifies this template, not an adopting application's version. A version change does not authorize a tag, release, commit, or push.

## Key Directories

- `guidelines/`: English-only guidance for agents. Filenames identify the activity.
- `teams/`: team-specific runbooks and provider procedures; adopt only the selected team. Team names follow `Agent <Function> Team`; roles are named separately.
- `.agents/skills/`: skill instructions; adopt `lead-development` only on explicit opt-in.
- `research/`: design rationale and acceptance plans, not runtime configuration.
- `docs/`: human-facing usage walkthroughs, separate from agent instructions.

There are no application source, test, build, or script directories. Do not invent directories or describe code that does not exist.

## Development Commands

| Activity | Current support |
| --- | --- |
| Build / run | Not applicable: Markdown documentation, no application entry point. |
| Tests / coverage | No automated suite or coverage target configured. |
| Lint / format | No linter or formatter configured; follow the Markdown conventions below. |
| Preview | Open `README.md` in a Markdown preview and follow its relative links. |

Do not suggest `npm test`, `bun test`, or a build command as working here. When a consuming project adopts the template, replace this section with commands verified against that project's manifests and scripts.

## Post-merge checkout

After an authorized PR merge is confirmed, return this checkout to `main`, fetch the latest remote code with `git fetch origin`, and update local `main` with `git merge --ff-only origin/main`. Fetching alone does not update the working tree.

Preserve local changes. If switching branches would overwrite work, or local `main` cannot fast-forward, stop and report the blocker rather than resetting, discarding changes, or forcing the update. This cleanup does not authorize another merge, commit, push, tag, or release.

## Code Conventions & Common Patterns

- Use ATX Markdown headings, fenced code blocks with language labels, relative links, UTF-8, LF line endings, and a final newline. Keep prose concise and examples runnable or explicitly illustrative.
- Use lowercase kebab-case guide filenames, such as `development.md`; preserve `AGENTS.md` and `README.md` entry-point names.
- In this template repository only, change both README language versions together. Preserve command names, paths, identifiers, requirement strength, and permission boundaries across the README translation.
- State the current repository's facts separately from advice for future projects. Do not prescribe a runtime, test framework, reviewer service, or workflow tool that is not installed here.
- When adapting to code, favor explicit module boundaries and state ownership, dependency injection at external-I/O boundaries, and observable error and async cleanup behavior. These are design principles, not implemented modules in this repository. See [development guidance](guidelines/development.md).
- Preserve unrelated user changes. Never put credentials, private transcripts, customer data, personal filesystem paths, or assumed publication permissions into the template.

## Important Files

- [README.md](README.md) and [README.zh-TW.md](README.zh-TW.md): English and Traditional Chinese adoption steps and guide indexes.
- [Planning](guidelines/planning.md): task breakdown, dependencies, requirement coverage, and verification plans.
- [Development](guidelines/development.md): scope, architecture, implementation, QA, delivery, and handoff.
- [Architecture decisions](guidelines/architecture-decisions.md): significant technical choices during research, design, and implementation, with decision evidence and preserved history.
- [Review](guidelines/review.md): evidence-backed findings and review completion.
- [Issues](guidelines/issues.md): actionable feature and bug reports.
- [Retrospectives](guidelines/retrospectives.md): evidence, corrective actions, and durable learning.
- [LEARNING.md](LEARNING.md): English-only learning records, initially empty for a new project.
- [Architecture](architecture.md): current documentation structure, state ownership, external dependencies, and limits.
- [Agent teams](guidelines/agent-teams.md): team selection, naming, project binding, prerequisites, the optional lead-development entry, and verification boundaries.
- [lead-development skill](.agents/skills/lead-development/SKILL.md): optional delegation entry; it links to the team runbook and shared policies instead of restating them.
- [Human user guide](docs/agent-team-guide.md) and [Traditional Chinese version](docs/agent-team-guide.zh-TW.md): example-led team setup, management, review, and delivery.
- [VERSION](VERSION) and [CHANGELOG.md](CHANGELOG.md): template version and adoption-impact history.
- [Template updates](guidelines/template-updates.md): adoption version records, source provenance, and customization-preserving upgrades.
- [Contributing](CONTRIBUTING.md): preparing reusable upstream feedback and using the template-only PR template without exposing private project content.

## Runtime/Tooling Preferences

No Node, Bun, Python, package manager, or Spacedock installation is required to use these documents. No dependency manifest, lockfile, or CI workflow is supplied. Use available local tools for one-off verification without adding a dependency or claiming it is required for adopters.

## Testing & QA

For documentation changes, preview the rendered Markdown and open local links. In this template repository, compare both README language versions for meaning. Verify that examples and tooling claims match available files. Verify that instructions contain no private details or unintended grants of authority. Report exactly what you verified and what you did not.

A successful render or link check does not prove agents will follow a policy. If instruction behavior needs validation, exercise representative tasks separately and report the observed limits. Do not add standing CI, paid evaluations, or a numeric coverage target without an explicit project decision.
