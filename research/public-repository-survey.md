# Public repository survey

Date: 2026-10-31

Research findings only. The candidates in this note are proposals for later discussion, not adopted policy.

## Differences worth considering

| Peer | More explicit practice | Difference from this template | Possible use and cost |
| --- | --- | --- | --- |
| Agent OS | Ask why a repeated code pattern exists before recording it as a standard. | Our `AGENTS.md` already comes from project evidence. This adds an explicit distinction between an observed pattern and an approved convention. | Record rationale and exceptions for uncertain conventions. Avoid approval prompts for every routine fact. |
| Spec Kit | Map requirements to tasks and tasks back to requirements. | Our issues already have outcome-based acceptance criteria. This adds a concrete way to find uncovered requirements and unrequested work. | Use a small coverage table for larger plans. Do not require a separate artifact chain for every edit. |
| OpenSpec | Keep durable behavior requirements separate from proposed changes. | Our guides already separate scope from implementation. OpenSpec adds named change operations and preservation rules. | Label additions, modifications, removals, and renames during material guideline changes. A spec database is unnecessary here. |
| Superpowers | Choose the instruction form from the observed failure. | Our retrospectives already produce evidence-based lessons. This adds a rubric for how to write the corrective instruction. | Use a prohibition for a discipline failure, a recipe for an output problem, or a required field for an omission. |
| AI Dev Tasks | Approve parent tasks before generating detailed subtasks. | Our baseline already requires a plan proportional to the change. This adds a separate approval point inside decomposition. | Useful for uncertain large work. Too much ceremony for a fully specified small change. |
| AGENTS.md | Document nested instruction scope and precedence. | Our root `AGENTS.md` links to separate activity guides. Nested files address directory-specific rules in larger projects. | Consider during adoption in a large repository. Host support remains a separate question. |
| AI Dev Workflow Templates | Put production, data, accessibility, migration, and downstream-impact questions in the planning template. | Our development guide already covers scope, state, external I/O, errors, and async cleanup. These fields make some risk prompts more concrete. | Use applicable prompts only. Its blanket prohibition on unrequested verification conflicts with our baseline. |

Recommended first candidates:

1. Distinguish observed patterns from approved conventions when generating project instructions.
2. Use bidirectional requirement-to-task traceability for larger work.

Both extend our current evidence requirements without a new runtime or standing review process.

## Baseline and source limits

This repository is a documentation-only template. Its `AGENTS.md` describes the current repository and directs adopters to generate project-specific instructions from evidence. Separate guides own development, review, issues, and retrospectives. `LEARNING.md` records lessons and retrospective results.

The baseline already includes:

- Outcomes, acceptance criteria, exclusions, independent work boundaries, and visible blockers.
- Explicit state ownership, external-I/O boundaries, error behavior, and async cleanup.
- Behavior verification, with paid model checks subject to approval.
- Independent review for material changes, actionable evidence, finding dispositions, and renewed review after relevant changes.
- Action-specific delivery permission and DCO sign-off.
- Evidence-based retrospectives, one or two corrective actions, and lessons with applicability, action, reason, and source.

The comparison does not treat these existing practices as missing.

This survey inspected public source files. It did not install or run the projects, execute their workflows, or conduct agent behavior trials. Authored instructions describe expected behavior. Code inspection can show an enforcement mechanism, but does not prove that agents obey it. The survey does not establish performance, superiority, or exhaustive absence of a practice.

Most citations use observed Git revisions. The AI Dev Workflow Templates citations use `main`, so their contents can change.

## Agent OS

Source revision: [`e892e61d322759165e7d9173e92c1010406c9f4d`](https://github.com/buildermethods/agent-os/tree/e892e61d322759165e7d9173e92c1010406c9f4d).

The inspected commands discover project standards, index them, select relevant standards for a task, and shape a specification.

Distinctive practices:

- Discovery reads representative code and looks for unusual, repeated, project-specific choices. This is a useful filter against generic framework advice.
- Each proposed standard gets questions about rationale and exceptions, followed by a draft and approval. Repetition in code alone does not establish intended policy.
- An index holds short descriptions separately from the full standards. Task selection can use the index before loading full content.
- Injection distinguishes live references from copied content. References favor freshness. Copies are self-contained but can become stale.
- Related skills are surfaced without automatic invocation.

Sources: [discover standards](https://github.com/buildermethods/agent-os/blob/e892e61d322759165e7d9173e92c1010406c9f4d/commands/agent-os/discover-standards.md), [index standards](https://github.com/buildermethods/agent-os/blob/e892e61d322759165e7d9173e92c1010406c9f4d/commands/agent-os/index-standards.md), [inject standards](https://github.com/buildermethods/agent-os/blob/e892e61d322759165e7d9173e92c1010406c9f4d/commands/agent-os/inject-standards.md).

The discovery rubric and rationale questions can transfer to documentation. The index is useful only if the standards collection becomes difficult to navigate.

The fixed approval loops, `AskUserQuestion` calls, and plan-mode requirement add host assumptions and interaction cost. Shaping also prescribes a bundle of planning artifacts. These are workflow choices, not requirements for this template. [Shaping instructions](https://github.com/buildermethods/agent-os/blob/e892e61d322759165e7d9173e92c1010406c9f4d/commands/agent-os/shape-spec.md).

The installer implements profile copying and inheritance. That mechanism does not enforce compliance with the copied standards. [Installer](https://github.com/buildermethods/agent-os/blob/e892e61d322759165e7d9173e92c1010406c9f4d/scripts/project-install.sh).

## Spec Kit

Source revision: [`7370e592f3cd9c06e5b698983957e227c75b30e2`](https://github.com/github/spec-kit/commit/7370e592f3cd9c06e5b698983957e227c75b30e2), committed 2026-10-30.

The current feature flow is constitution, specification, plan, tasks, implementation, then convergence. Implementation and convergence repeat until the stated scope is satisfied. The README also presents independent bug-fixing and idea-assessment processes through optional extensions. These are separate entry points, not mandatory feature phases. [README](https://github.com/github/spec-kit/blob/7370e592f3cd9c06e5b698983957e227c75b30e2/README.md).

Distinctive practices:

- Requirements-quality checklists have separate ownership and meaning. A checked item means reviewer approval of requirement quality, not completed implementation. New custom items remain unchecked. [Checklist command](https://github.com/github/spec-kit/blob/7370e592f3cd9c06e5b698983957e227c75b30e2/templates/commands/checklist.md).
- Clarification asks at most five material questions, one at a time. Each accepted answer updates the specification immediately and removes contradictory wording. [Clarify command](https://github.com/github/spec-kit/blob/7370e592f3cd9c06e5b698983957e227c75b30e2/templates/commands/clarify.md).
- Read-only analysis compares specifications, plans, and tasks. It finds requirements without tasks, tasks without requirements, inconsistent terms, and conflicting decisions. [Analyze command](https://github.com/github/spec-kit/blob/7370e592f3cd9c06e5b698983957e227c75b30e2/templates/commands/analyze.md).
- Convergence compares the present implementation with the full feature intent. Findings use `missing`, `partial`, `contradicts`, and `unrequested`. Remediation tasks append to the existing task file without rewriting its history. [Converge command](https://github.com/github/spec-kit/blob/7370e592f3cd9c06e5b698983957e227c75b30e2/templates/commands/converge.md).
- User-story task groups include an independent outcome and validation statement. Parallel markers require different files and no dependencies. Our independent work boundaries already cover much of this principle. [Task template](https://github.com/github/spec-kit/blob/7370e592f3cd9c06e5b698983957e227c75b30e2/templates/tasks-template.md).

Portable candidates are checklist meanings, requirement coverage, and the four gap labels. A mandatory specification chain and repeated convergence rounds add overhead for small documentation changes.

The task template makes test tasks optional unless the feature specification requests them. That does not justify omitting behavior evidence required by our guides.

Agent integrations, prerequisite scripts, extension hooks, presets, catalogs, and executable workflows are product infrastructure. Their existence does not demonstrate that an agent obeyed the templates.

## OpenSpec

Source revision: [`27c0515724decc633818c735ee596481eec78a8b`](https://github.com/Fission-AI/OpenSpec/commit/27c0515724decc633818c735ee596481eec78a8b), committed 2026-10-30, release commit for 1.16.0.

The README presents optional exploration, proposal, implementation, and archive. The proposal creates the required planning artifacts. Implementation updates tracked tasks. Archive assesses synchronization of change deltas into durable specs. Expanded profiles include verification and other commands. [README](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/README.md).

Distinctive practices:

- Durable capabilities name lasting system behavior. Individual changes use `ADDED`, `MODIFIED`, `REMOVED`, and `RENAMED` requirement sections.
- Modified requirements preserve the full updated block and scenarios. Removed requirements state a reason and migration information. This limits accidental loss during synchronization.
- Pure refactors, tooling, and documentation changes can explicitly omit specs through `skip_specs: true`. Technical design is conditional on complexity. The instructions prohibit invented requirements merely to satisfy validation.
- Each tracked task includes its verification method. Each task group owns the tests and documentation its work needs. Final groups are for broader integration checks.
- Verification distinguishes `Not applicable` from `Not verified`. Missing evidence cannot count as a passing check. Removal checks look for behavior that must now be absent.

Sources: [default schema](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/schemas/spec-driven/schema.yaml), [verification generator](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/src/core/templates/workflows/verify-change.ts).

The proposal generator imposes a planning-only boundary. It stops for a fresh implementation request even if the initial request asked to build. This is more restrictive than general permission to complete an already authorized task. [Proposal generator](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/src/core/templates/workflows/propose.ts).

Archive can proceed with incomplete artifacts or tasks after confirmation. It can also proceed without spec synchronization. Verification is advisory. Therefore, archived status is not equivalent to our completed-and-reviewed delivery standard. [Archive generator](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/src/core/templates/workflows/archive-change.ts).

The CLI, dependency graph, generated commands, tracked task locations, synchronization, and cross-repository stores are system features. Source code implements scenario-presence and graph-validity checks. Those checks do not establish semantic correctness. The proposal generator explicitly describes artifact status as file-existence only. [Requirement schema](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/src/core/schemas/base.schema.ts), [graph validation](https://github.com/Fission-AI/OpenSpec/blob/27c0515724decc633818c735ee596481eec78a8b/src/core/artifact-graph/schema.ts).

## Superpowers

Source revision: [`2ce8aa15d05bd57213e6f746f953aafb7ded7a8b`](https://github.com/obra/superpowers/tree/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b).

The inspected skills cover design, planning, implementation with subagents, review, completion evidence, and skill authoring.

Distinctive practices:

- Instruction form depends on the failure. Discipline failures get prohibitions and responses to rationalizations. Output problems get recipes. Omissions get required fields.
- Skill changes use a no-guidance control and fresh-context trials. The instructions specify at least five repetitions per wording variant and stop if the control does not show the problem.
- Skill descriptions identify activation conditions without summarizing the workflow. This aims to prevent agents from using the description instead of reading the instructions.
- A plan-specific workspace and durable ledger record task identity, commit ranges, review dispositions, and rulings. Recovery consults the ledger and Git instead of conversation memory.
- Bootstrap guidance makes skill activation an aggressive default, with a stated subagent exemption and user-instruction precedence.

Sources: [skill authoring](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/writing-skills/SKILL.md), [subagent development](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/subagent-driven-development/SKILL.md), [activation rules](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/using-superpowers/SKILL.md).

Failure-shaped instruction writing can improve our retrospective actions. Controlled behavior comparisons are a possible experiment, subject to our explicit approval for paid runs.

Mandatory test-first development and compulsory skill trials are stronger than our proportional verification policy. Full-suite requirements also assume a software project with a test suite. [TDD skill](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/test-driven-development/SKILL.md), [completion skill](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills/verification-before-completion/SKILL.md).

Subagent dispatch, workspace helpers, and bootstrap hooks are runtime mechanisms. The session-start hook implements instruction injection, not proof of compliance. Execution autonomy in the skills does not replace our paid-run approval or action-specific permissions. [Hook configuration](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/hooks/hooks.json), [hook script](https://github.com/obra/superpowers/blob/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/hooks/session-start).

## AI Dev Tasks

Repository: `snarktank/ai-dev-tasks`. Source revision: [`efbffaac10e68c94e14aaa587c79b7d5015b5ebd`](https://github.com/snarktank/ai-dev-tasks/tree/efbffaac10e68c94e14aaa587c79b7d5015b5ebd).

The inspected workflow turns a feature request into a PRD, then an approved task breakdown.

Distinctive details include:

- A PRD structure with goals, user stories, functional requirements, non-goals, success metrics, and open questions.
- Parent-task approval before detailed subtasks.
- A relevant-files list alongside the task breakdown.
- Checkbox updates as implementation progresses.

Sources: [PRD instructions](https://github.com/snarktank/ai-dev-tasks/blob/efbffaac10e68c94e14aaa587c79b7d5015b5ebd/create-prd.md), [task instructions](https://github.com/snarktank/ai-dev-tasks/blob/efbffaac10e68c94e14aaa587c79b7d5015b5ebd/generate-tasks.md).

The PRD fields overlap substantially with our outcome, acceptance, and exclusion requirements. The separate approval of parent tasks is the clearer process difference.

Jest and a feature-branch default are project assumptions. They cannot become universal guidance for adopters. The inspected Markdown prescribes agent behavior. This survey did not demonstrate host enforcement.

## AGENTS.md

Repository: `agentsmd/agents.md`. Source revision: [`d001185d792eb6402a58e4cbef1c228b309ec25d`](https://github.com/agentsmd/agents.md/tree/d001185d792eb6402a58e4cbef1c228b309ec25d).

This peer explains an instruction-file convention rather than a complete development workflow.

The inspected usage and FAQ components document nested `AGENTS.md` files, precedence, and tool configuration. This supports directory-specific guidance in larger repositories. It does not replace the activity-specific guides used here. [Usage section](https://github.com/agentsmd/agents.md/blob/d001185d792eb6402a58e4cbef1c228b309ec25d/components/HowToUseSection.tsx), [FAQ section](https://github.com/agentsmd/agents.md/blob/d001185d792eb6402a58e4cbef1c228b309ec25d/components/FAQSection.tsx).

The portable idea is explicit instruction scope. The overhead is more files and potential conflicts across directory boundaries. The published guidance does not demonstrate identical precedence or configuration support in every agent host. Adoption needs the target host's documented behavior.

## AI Dev Workflow Templates

Repository: `DamiMartinez/ai-dev-workflow-templates`. Sources use `main`. This survey did not record a pinned revision for these files.

The inspected templates cover task planning, bug fixes, code review, and commit preparation.

Distinctive details include:

- Planning prompts for production impact, data preservation, nonfunctional requirements, accessibility, migration, and downstream effects. These can make applicable risks visible earlier. [Planning template](https://github.com/DamiMartinez/ai-dev-workflow-templates/blob/main/templates/001_task_planning.md).
- Explicit review prompts for authorization, injection risks, and sensitive logging. These are concrete examples for our existing evidence-based review. [Review template](https://github.com/DamiMartinez/ai-dev-workflow-templates/blob/main/templates/003_code_review.md).
- A bug template that prohibits tests and verification unless requested and assumes a virtual environment. The prohibition conflicts with our behavior-verification requirements. The environment assumption does not apply universally. [Bug template](https://github.com/DamiMartinez/ai-dev-workflow-templates/blob/main/templates/002_bug_fix.md).
- Commit-message approval and Conventional Commits. Its sample command lacks our DCO sign-off. Message approval also does not replace separate permission to commit or push. [Commit template](https://github.com/DamiMartinez/ai-dev-workflow-templates/blob/main/templates/004_git_commit_workflow.md).

Applicable risk questions can transfer without copying the full templates. A fixed environment or blanket verification prohibition cannot. These files are authored prompts, not demonstrated enforcement.

## Candidates for a later change

No guideline change follows automatically from this survey.

1. **Observed versus approved conventions.** Generated project instructions can label uncertain patterns and record the rationale after maintainer approval. This extends our existing distinction between facts and plans.
2. **Bidirectional traceability for larger work.** A small mapping can expose acceptance criteria with no task and tasks with no approved outcome.
3. **Evidence status vocabulary.** `Not applicable` can describe an intentional exclusion. `Not verified` can describe an applicable claim without usable evidence.
4. **Failure-shaped corrective instructions.** A retrospective action can choose a recipe, prohibition, required field, or observable condition based on the failure.
5. **Applicable risk prompts.** Production effects, data preservation, accessibility, migration, and downstream impact can appear when the change makes them relevant.

Any later adoption must preserve independent review, action-specific delivery permissions, DCO, paid-run approval, and retrospective learning. Runtime installation, workflow engines, nested instruction files, and recurring evaluations require their own project decision.
