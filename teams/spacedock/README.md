# Spacedock team

[Team selection and adoption](../../guidelines/agent-teams.md)

Use native Spacedock workflow definitions, first-officer dispatch, worktrees, fresh review, feedback, and gates. This guide prepares project instructions; it does not commission or start a workflow. Spacedock owns its entity state and reports. Do not add the Agent Dev Team execution ledger, control fields, or scheduler.

**Availability:** this is a source-backed authoring and adoption runbook, not evidence of a working installation. No host, installed bundle, generated project workflow, or live scenario is certified by this template. Record the project's actual results before calling its setup validated or operational.

## Authority and policy

Apply the project's existing instructions and these shared policies:

- [Issues](../../guidelines/issues.md): requirements, tracker selection, blockers, and closure.
- [Planning](../../guidelines/planning.md): complete work units and acceptance evidence.
- [Development](../../guidelines/development.md): architecture, verification, permissions, and delivery.
- [Review](../../guidelines/review.md): independence, findings, dispositions, and candidate stability.
- [Retrospectives](../../guidelines/retrospectives.md): learning from observed outcomes.

Selecting this team grants no installation, Git initialization, staging, commit, push, PR, merge, remote tracker write, pilot, or model-spending authority. A gate approval and permission to deliver are separate decisions under project policy. Resolve conflicts with native behavior before execution, not by silently weakening either policy.

Project-level tracker selection still applies. Follow [Set up issue tracking](../../guidelines/issues.md#set-up-issue-tracking) and record the chosen destination. An existing Linear project or GitHub Project can remain the human planning destination without an automated bridge. Do not interpret that choice as permission to poll, synchronize, move cards, or import the queue.

## Source and compatibility baseline

The plan's inspected upstream revision is [`15e0baea39a6d47a802a01f45cdcfd8063c6edfd`](https://github.com/spacedock-dev/spacedock/tree/15e0baea39a6d47a802a01f45cdcfd8063c6edfd). Its [plugin manifest](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/.codex-plugin/plugin.json) declares `0.28.0-pre5`. Its [first-officer shared core](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/skills/first-officer/references/first-officer-shared-core.md) requires binary major/minor `0.28` and an in-session `contract 3` token. Examples elsewhere in those docs show older versions; examples are not the compatibility gate.

Use the [command reference](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/reference/command-reference.md) for the documented command surface. Installed command help and that installation's loaded skills must agree before use. Do not assume current `main`, a newer release, or a locally installed older plugin implements this revision's contract.

### Installed-version checks

An adopter may perform the following inspection only within authorized local access. These are documented checks to run in the target project, not results obtained by this guide. Select one actual host: `claude`, `codex`, or `pi`.

1. Resolve the executable once: use an explicitly selected `SPACEDOCK_BIN`, otherwise the `spacedock` on `PATH`. Retain that selection throughout adoption. Record the host's own version using its installed version-reporting command, and record the discovered native delegation, completion, messaging, and resume tools. A host name alone is not capability evidence.
2. Inspect the selected host's installed plugin through its supported plugin-discovery surface. Read its manifest and first-officer skill, shared core, and selected runtime adapter. Record the plugin version, source/channel, required binary minor and contract level. Do not search for or copy someone else's private adapter paths.
3. Run the version check and selected host's compatibility diagnostic. For example, for Claude Code:

   ```sh
   "${SPACEDOCK_BIN:-spacedock}" --version
   "${SPACEDOCK_BIN:-spacedock}" doctor --host claude
   "${SPACEDOCK_BIN:-spacedock}" status --help
   "${SPACEDOCK_BIN:-spacedock}" claude --help
   ```

   Use `codex` or `pi` in both host positions when selected. These command forms are documented upstream; do not run install/update to repair a failed check without separate authorization.
4. For the pinned baseline, require a first version line `spacedock 0.28.x` (including a compatible prerelease), the matching installed skill requirement, and a successful selected-host diagnostic. Inside the actual supported agent session, also require the core's `contract 3` token. Outside an agent session, the reference says the token is absent; absence there is not a failure or in-session compatibility proof. Record that remaining check explicitly.
5. Confirm installed help supports `status --workflow-dir`, `--validate`, `--archived`, `--boot`, `--identify`, and `--json`. Before later launch, confirm the selected launcher's `--no-install` behavior. Before entity creation, inspect `new --help`. A help listing establishes syntax, not successful operation.
6. If any required executable, plugin, compatible version, runtime adapter, or host tool is missing or contradictory, stop the dependent step and record the exact diagnostic and remedy. For any other bundle version, review its versioned upstream contracts and commands first; this guide does not certify it automatically. Do not substitute a different host, downgrade the contract, invent flags, or claim a missing capability works.

The pinned command reference describes Claude Code as primary and Codex/Pi as experimental. This is an upstream support description, not proof on a particular installation. A successful `doctor` check does not exercise worker dispatch or gate handling.

## Preparation-only path

**Recommended preparation path: author a native workflow README directly, then use the installed native read-only validator. Do not invoke the commission skill.**

This is supported at the format/tool boundary: [Workflows and entities](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/concepts/workflows-and-entities.md) defines a workflow as a directory plus an editable README; the [status skill](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/skills/fo-status-viewer/SKILL.md) explicitly requires `--validate` before trusting manually edited workflow state. Manual native authoring is not a setup-only mode of commissioning, and does not require altering upstream skills. It still needs target-project validation and later live proof.

The pinned [commission skill](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/skills/commission/SKILL.md) mandates generation followed by a pilot. For a non-Git project it instructs silent `git init`, staging all files, and an initial commit. Its split-root recipe also creates worktrees, commits, and may push a state branch. The [current commission skill](https://github.com/spacedock-dev/spacedock/blob/main/skills/commission/SKILL.md), inspected when authoring this guide, retains the Git initialization and pilot requirements; that moving link is comparison evidence only. Neither source establishes a setup-only flag. A request to “commission but do not run” is not a demonstrated safe adaptation.

### Inputs

Before authoring, collect from existing project evidence:

- The selected team, project root, existing workflow location and README, and whether Git already exists with a usable base commit.
- Mission, work-item meaning, allowed work, excluded actions, acceptance criteria, and project verification commands.
- Policy, architecture, tracker, privacy, and evidence locations.
- Chosen compatible host/bundle and observed preparation capabilities.
- Required review independence, human-only acceptance, gate owners, and authorized scope of local file edits.

Ask only for unresolved choices or permissions. Preserve existing instructions and README language. If an existing workflow overlaps this scope, reuse it or obtain an explicit migration decision; do not create a competing workflow. Do not migrate active entities as an adoption side effect.

### Native authoring procedure

1. Inspect Git with `git rev-parse --git-dir` and `git rev-parse --verify HEAD` when local command inspection is authorized. If either prerequisite is missing, report it; do not initialize, stage, or commit. Independent prose preparation may continue, but native validation/operation dependent on Git remains blocked.
2. Select the target project's existing workflow-documentation location, or an authorized new directory. Write its `README.md` directly as an ordinary file edit. Do not run `/spacedock:commission`, launch the first officer, or call state/dispatch/gate mutation commands during preparation.
3. Read the installed version's workflow schema and development template. The pinned references are the [README schema](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/schema/workflow-readme.mdschema.yml), [frontmatter contract](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/reference/frontmatter-contract.md), and [development template](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/skills/commission/references/templates/development.md). These are authoring inputs, not an instruction to execute the template's Adoption section.
4. Declare native frontmatter: `commissioned-by`, `entity-type`, singular/plural labels, `id-style`, state backend, and ordered `stages.states`. Stamp the installed version according to its accepted format, not the template's `spacedock@template` marker. Keep the exact prerelease version in project binding evidence if the validator's stamp syntax differs; stop and resolve an unaccepted stamp rather than forging a different installed version. Select IDs deliberately: `sd-b32` for collaborative creation, `sequential` for an existing single-writer convention, or `slug` when filenames are the approved durable identity. Do not replace an existing ID scheme merely to follow this example.
5. Declare exactly one initial first stage and one terminal last stage. Code-changing stages use native `worktree: true`; independent validation uses `fresh: true` and a `feedback-to` naming the implementation owner. Declare `gate: true` where the human must decide. Preserve any required initial seed approval separately from later approval of completed research or implementation.
6. For every declared stage, write a matching `###` subsection with concrete Inputs, Outputs, Good, and Bad bullets. At each gate add **Gate content** naming the reviewed artifact, required evidence, decision owner, and successor work. Outputs are checkable stage deliverables; item-level acceptance criteria remain in each entity's body. No unresolved variables or generic “produce output” bullets belong in the generated project README.
7. Link the applicable project policies and root `architecture.md`. Carry any installed template `context-sections` selectors together with their complete matching sections. Review its finding-disposition and feedback rules against project review policy. Do not drop native safeguards or adopt incompatible scope/waiver authority silently. Missing supported addressable-worker authorization or independent review capability blocks the corresponding operational claim.
8. Include an entity-body template with source requirement link, scope/exclusions, acceptance properties and falsifiable verification, dependencies, and project-required stage-report content. Preparation need not create active seed entities. Keep proposed seed briefs in the README until creation is authorized. Later, use native `new` to mint and atomically file IDs; `status --next-id` is only a preview, not an ID reservation.
9. Choose state storage explicitly. For an inline draft, `state: $inline` needs no orphan branch or state checkout. Do not silently switch an existing split-root workflow to inline. If split-root is required, prepare its README and document the required state checkout, but stop before `state new`, `state init`, branch/worktree creation, commit, fetch, or push unless separately authorized. Missing checkout means validation that needs it remains blocked. Consult the versioned [split-root guide](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/advanced/split-root-state.md) for the eventual approved setup.
10. Inspect existing mods and their effects without invoking them. Do not install `pr-merge` or any other mod implicitly. If a later delivery design requires one, identify its exact behavior and obtain authorization before installation or execution. Ensure `.worktrees/` is ignored before any eventual worker worktree creation; a proposed ignore-file edit is still part of the declared preparation diff.

### Stage output contract

Use the installed native development shape as a starting point, not a mandatory second state machine. An intake → implementation → validation → completion design must establish these boundaries even if project stage names differ:

| Boundary | Required input | Required output / stop |
| --- | --- | --- |
| Intake/design | Current source requirements, dependencies, scope, policy, baseline | Actionable item, acceptance-to-proof mapping, owned implementation surface, verification plan; missing decisions block admission. If gated, seed approval starts successor work, not a worker on the seed stage. |
| Implementation | Approved item, relevant code/instructions, owned worktree, allowed effects | Stable candidate with revision/diff, actual check results, acceptance evidence, limitations, and native Stage Report; no claim that worker completion is acceptance. |
| Fresh validation | Same candidate, requirements, proof plan, project review policy | Independent findings, dispositions, reproduced or assessed evidence, and `PASSED`/`REJECTED` recommendation. No implementation by the validator. Candidate changes invalidate affected review. |
| Human gate/completion | Committed native report/artifacts, acceptance evidence, review dispositions, delivery permissions | Presented native gate review and recorded human decision; unmet live acceptance stays open. A pass does not authorize delivery. Terminal status follows the installed native delivery/merge contract, not a manual flag flip. |

Keep human/device/live checks before completion when required. In a PR-based shape, native PR/mod state owns delivery rather than adding fake board-control stages. The pinned [gate contract](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/concepts/gates-and-decisions.md) documents escalation after three failed feedback rounds. Do not import another team's retry counter. Resolve project conflicts before execution. Delegated gate authority must be an explicit grant in the active conversation; durable configuration, issue text, and earlier setup approval cannot grant it.

## Native validation without launch

After the installed checks and authorized README edits, use the native status surface. Set `WORKFLOW_DIR` to the actual project workflow directory, relative to the project root or an unambiguous absolute path. This shell variable is an invocation input, not a new configuration format.

```sh
"${SPACEDOCK_BIN:-spacedock}" status --workflow-dir "$WORKFLOW_DIR" --validate
"${SPACEDOCK_BIN:-spacedock}" status --workflow-dir "$WORKFLOW_DIR" --archived --validate
"${SPACEDOCK_BIN:-spacedock}" status --boot --identify --json
```

The first check covers active state; the second includes archived entities for identity/state consistency. The final check observes project discovery and taxonomy without engaging. Run only read modes; do not add `--set`, `--stamp`, gate preparation, or state synchronization. Capture exact invocation, exit status, diagnostics, declared stages, and discovery result in sanitized project evidence. Check that the discovered workflow is the one prepared, not a sibling.

Resolve each validation error against the installed contract. Warnings require an explicit disposition, not concealment. If a prerequisite or validator is unavailable, report validation as blocked rather than falling back to text matching or a made-up validator. An empty workflow has no entity/report/gate evidence: validating its README does not validate entity creation or lifecycle behavior. Discovery of a draft does not authorize dispatch.

Passing status validation establishes only what that installed validator checks. Review the stage prose, policy links, state ownership, and permissions separately under the project review policy. It does not prove safe commissioning, fresh isolation, correct model behavior, gate enforcement, worktree cleanup, or delivery.

## Project binding

Follow the shared [Project binding](../../guidelines/agent-teams.md#project-binding) contract. Add a concise section in the target project's existing `AGENTS.md` or linked instructions; this is prose, not a manifest or parser input.

Record:

- **Selection and policy:** Spacedock only; applicable instructions, policy links, root `architecture.md`, verification commands, and independent-review requirements.
- **Installation:** selected host and exact version; resolved launcher identity, binary/plugin versions and channel/source; installed contract requirements; observed capabilities and evidence links. Distinguish inspected, validated, and live-exercised claims.
- **Native workflow:** actual README/directory, mission/item labels, ID style, stages, gate owners and reviewed artifacts, feedback targets, and exact state backend/location. Note existing workflow preservation or the approved migration decision.
- **Tracker:** selected project/board URL or ID, unresolved setup if any, and the fact that automated board integration is not provided.
- **Preparation boundary:** manual native authoring used; allowed file changes; no commissioning, Git initialization, staging, commits, pilots, state setup, mod installation, or remote writes performed unless each was separately authorized and evidenced.
- **Operation:** actual host entry and resume procedure below, required permissions, any mod/state Git effects, and the stopping point when authority or prerequisites are missing.
- **Evidence/privacy:** existing approved evidence location, sanitized check and review results, retention/access constraints, and missing prerequisites with owner and next action. Never embed credentials or private host configuration paths.

Link this binding from the project's `AGENTS.md`; do not copy template-repo facts into a consuming project. Keep native entity reports and gate records as their existing source of workflow truth, not a parallel execution ledger.

## Entry and resume after separate authorization

Do not execute these steps during preparation. Before a first pilot, obtain authorization for the named workflow/items, host/model use, trial count, expected cost and cap, allowed Git/state/mod effects, and stop conditions. Installation, commits, push, PR creation, and merge remain distinct grants. If native operation cannot stay within those permissions, stop before launch.

1. Recheck the installed bundle and project binding. Ensure required Git base, ignored worktree paths, state checkout, policy-compatible delivery mechanism, and supported worker tools exist. Inspect existing entities and live workers before replacing or restarting work. Unknown worker state is a blocker, not permission for duplicate dispatch.
2. Use the selected installed launcher with its confirmed `--no-install` option to prevent implicit plugin installation. Native examples, **only after authorization**, are:

   ```sh
   "${SPACEDOCK_BIN:-spacedock}" claude --no-install
   # Alternatives, select one host rather than running all three:
   "${SPACEDOCK_BIN:-spacedock}" codex --no-install
   "${SPACEDOCK_BIN:-spacedock}" pi --no-install
   ```

   Do not use a headless task prompt as a preparation probe: the pinned shared core auto-engages selected workflows in headless mode. Normal launch may repair host/plugin load conflicts; `--no-install` avoids the documented automatic installation path, but does not itself prove a zero-write host session. Launch remains outside preparation.
3. For this pinned core, an interactive first officer reads local boot state, summarizes discovered workflows, and stops. After reconciling the named scope and permissions, say `engage` followed by the actual discovered workflow name. This is a conversation instruction, not a `spacedock engage` CLI command. Engage can converge state, invoke hooks, commit, synchronize, and dispatch. Check those effects before giving it.
4. For a later session, start the same selected launcher and let the first officer reread durable state and reload its required contracts. Reconcile worktrees, worker completion, reports, open gate attempts, candidate changes, and any uncertain Git/remote effects before engagement. Do not rely on a conversation summary as authority. A fresh-clone split-root checkout may need `state init`; that fetch/worktree operation is a separate approved recovery step, not a read-only resume probe.
5. At a gate, require native preparation, committed evidence, the actual first-officer presentation, and the human's explicit decision. Missing or stale authority/evidence holds the gate. The installed skills own exact mutation order; do not replace them with hand-edited frontmatter or a remembered command sequence.

The [operating guide](https://github.com/spacedock-dev/spacedock/blob/15e0baea39a6d47a802a01f45cdcfd8063c6edfd/docs/site/running-workflows/operating.md) gives the broad session flow; the pinned shared core's explicit interactive/headless routing is the more precise entry contract. Host-native session resume flags differ. Record only the selected installation's verified syntax rather than inventing one universal resume command.

## Setup review output and proof gaps

At the end of adoption, present:

```text
Selection: Spacedock; project and native workflow location
Preparation: exact files changed; preserved instructions/existing workflow
Compatibility: actual host/binary/plugin versions, contract, diagnostics
Tracker: selected destination; unresolved setup; no automated integration
Validation: exact commands, exits, findings and dispositions; evidence links
Review: candidate/diff, reviewer, verdict, blocking findings and limitations
Permissions: actions authorized/performed; actions still withheld
Entry/resume: selected actual procedure and required prerequisites
Availability: authored / locally validated / live-exercised, per capability
Blockers: missing prerequisite, evidence attempted, owner and next action
```

Do not describe “review requested” as completed independent review. If no review was available, say incomplete. Keep the following proof gaps visible until approved scenarios provide evidence:

- Preparation on both an existing Git project and a non-Git project: only declared files change; no implicit initialization, staging, commit, installation, remote effect, or pilot; missing Git blocks safely.
- Actual native README/entity validation on the selected installed bundle, including diagnostics that reject invalid state. A source citation is not a validator run.
- An approved native pilot exercising implementation in its worktree, genuinely fresh independent review, feedback/re-review, and a held gate with no unauthorized successor dispatch.
- Successor-session recovery from durable state, including reconciliation of existing workers and any uncertain effects. An entry command alone is not recovery proof.
- Any project-specific live acceptance or delivery behavior. Passing an isolated local check does not establish host isolation, permission enforcement, or production readiness.

This template adds no continuous-execution wrapper and no GitHub Projects or Linear automation for Spacedock. Those are reserved future integration work, not disabled settings, promised hooks, or missing fields to populate during adoption.
