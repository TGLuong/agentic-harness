# Agent Harness Installation Guide

This file tells a coding agent how to install, in a target repository, the same agent harness used by this repository: layered `AGENTS.md` guides, a local task memory, rotating decision history, shared plans, subagent role definitions, and a worktree-based plan lifecycle. Follow the steps in order. The templates below are the source of truth; copy them, then fill the placeholders.

## 0. Before You Start
- Work in the target repository root. Run `git status`; if the tree is dirty, do not overwrite, stash, or reset anything. Install only new files and append to existing ones.
- If the target already has `AGENTS.md`, `CLAUDE.md`, `agents/`, `plannings/`, or `.agent/`, read them first and merge the rules below into them instead of replacing them. Report every conflict to the user.
- Collect these values from the user or the repository before writing files. Ask only for what cannot be determined from the repository:

| Placeholder | Meaning | Example |
|---|---|---|
| `<USER_LANGUAGE>` | Language the agent uses to talk to the user | Vietnamese |
| `<BASE_BRANCH>` | Remote default branch, PR base | `main` |
| `<REMOTE>` | Git remote name | `origin` |
| `<DATA_ACCESS_RULE>` | Optional architecture boundary every agent must respect | "Database access goes through `Repository` accessors" |
| `<TEST_PLACEMENT_RULE>` | How a source file's mirrored test file is wired in this stack (see Test Model below) | Rust: see the Rust row of the Test Model table |
| `<WORKER_CHECKS>` | Commands that check production code without compiling or running tests | `cargo check -p <pkg>`, `cargo build -p <pkg>`, `cargo clippy -p <pkg> -- -D warnings` (no `--all-targets`, no `cargo test`) |
| `<TESTER_CHECKS>` | Commands that compile, lint, and run tests | `cargo test -p <pkg>`, `cargo clippy -p <pkg> --all-targets -- -D warnings`, `cargo fmt --all --check` |
| `<HOST_MODELS>` | Model tiers per host for subagents | Claude Code: `opus` / `sonnet` / `haiku` |

- Harness content (guides, plans, memory, history, role files) is always written in English, regardless of `<USER_LANGUAGE>`.

### Test Model
The harness keeps unit tests in a separate `tests/` tree that mirrors `src/`, and splits ownership between roles:
- **Mirrored layout.** In every package, the tests of `<package>/src/<path>` live in exactly one file, `<package>/tests/<path>`. No test file exists without a matching source file. Helpers live in the test file of the source file they serve and are shared from there. When a source file moves, is renamed, or is deleted, its test file does the same.
- **No other test kinds by default.** Do not create integration-test suites, test-only packages/crates, or catch-all test files unless the user asks.
- **Ownership.** Workers change production code only and do not read or edit `tests/`. They hand the tester a per-file change list. Testers own `tests/` (and the wiring lines that attach test files to sources) and adapt tests to each change. Test failures caused by an intended production change go to the tester; only production defects go back to the worker.

Pick the `<TEST_PLACEMENT_RULE>` for the stack. If the stack cannot mirror tests outside the source tree (for example Go, where tests must share the package directory), keep the ownership split, put tests in the stack's required location, and tell the user about the deviation.

| Stack | `<TEST_PLACEMENT_RULE>` |
|---|---|
| Rust (reference) | The tests of `<package>/src/<path>.rs` are the body of its `tests` child module, stored at `<package>/tests/<path>.rs`. The source file ends with `#[cfg(test)]`, `#[path = "<one ../ per component of <path>.rs>tests/<path>.rs"]` and `mod tests;` (`pub(crate) mod tests;` when other modules use its helpers). The test file starts with `use super::*;`, so it can reach private items. Every package sets `autotests = false` in `Cargo.toml`. Only these declarations and production-side test seams (for example `#[cfg_attr(test, mockall::automock)]`) stay in `src/`. |
| TypeScript / JavaScript | The tests of `src/<path>.ts` live at `tests/<path>.test.ts` and import the module by relative path. Configure the runner (`vitest`/`jest`) to collect only `tests/**/*.test.ts`. |
| Python | The tests of `<pkg>/<path>.py` live at `tests/<path>/test_<name>.py` (pytest). Configure `testpaths = ["tests"]`. |

## 1. Resulting Layout
```
<repo>/
├── AGENTS.md                # root rules + high-level map (tracked)
├── CLAUDE.md                # optional host entry point that points to AGENTS.md (tracked)
├── agents/                  # subagent role definitions (tracked)
│   ├── AGENTS.md
│   ├── orchestrator.md
│   ├── worker.md
│   ├── reviewer.md
│   └── tester.md
├── plannings/               # shared, version-controlled plans (tracked)
│   ├── AGENTS.md
│   └── YYYY-MM-DD-purpose.md
├── <every maintained dir>/AGENTS.md   # local guide, <= 150 lines (tracked)
└── .agent/                  # local, Git-ignored agent workspace
    ├── memory.md            # single current-task memory
    ├── index-history.md     # index of history sections
    └── history/
        └── YYYY-MM-DD.md    # decision history, max 100 sections per file, max 2 files
```

## 2. Git Ignore Rules
Append to `.gitignore` (keep existing entries):
```
/.agent/
/.claude/worktrees/
```
Also keep build output and runtime data ignored. Verify with `git check-ignore -v .agent .claude/worktrees` and confirm `agents/` and `plannings/` are **not** ignored (`git check-ignore plannings agents` must print nothing).

## 3. Root `AGENTS.md`
Create (or merge into) the root guide using this template. Keep it focused on shared rules; put directory-specific rules into child guides. Replace the "Repository Map" section with the target repository's real top-level entries.

````markdown
# Shared Agent Rules

## Scope
- This is the root instruction file for the entire repository. Keep only general rules here; store shared task plans in `plannings/` and local memory, caches, and decisions in `.agent/`.
- Follow the user's instructions and preserve existing changes. Do not overwrite unrelated work.

## Review and Publication
- After implementation and required checks, leave changes local and uncommitted for the user to review. Report the changed files and verification results, then stop.
- Commit, push, and PR creation require the user's explicit instruction authorizing those actions. Implementation requests, completed checks, and plan execution do not imply publication authorization. Honor authorization already given in the current session for its stated scope.
- This rule applies to every task and overrides automatic publication or PR handoff instructions in plans and role definitions. Preserve the branch/worktree and local changes while awaiting the user's instruction.

## Type Naming
- Prefer existing concrete type names. The user may use an approximate or misremembered name; resolve it to the existing type instead of creating an alias to match the prompt.
- Create type aliases or renamed imports only when explicitly instructed or when imported names collide. For collisions, alias only the conflicting imports.

## Language
- Write all harness content in English, including this file, plans under `plannings/`, and all memory, notes, decision records, and evidence under `.agent/`.
- Communicate with the user in <USER_LANGUAGE>.

## Directory Guidance
- After reading task memory first, read this file and every existing ancestor `AGENTS.md` from the repository root down to the directory containing each file you inspect, use, edit, or validate. Read a child's guide before operating inside it; repeat when crossing into another subtree. Ignored directories use the nearest applicable ancestor guidance.
- Each guide applies to its directory and descendants. Deeper guides override conflicting outer rules within that subtree; nonconflicting rules remain cumulative. User instructions and higher-priority system or developer instructions remain authoritative.
- Every maintained, nonignored source or harness directory must have an English `AGENTS.md` of at most 150 lines. Describe its purpose, immediate children and responsibilities, local rules, how to use or change its contents, and prohibited operations. Keep these inventories current when adding, moving, or deleting contents.
- Before creating a new maintained directory, check whether Git ignores it; create a guide in the same change only when it is not ignored.
- Directories ignored by Git, including `.agent/`, are exempt from guide requirements. Do not create `AGENTS.md` files in them. Use Git ignore checks rather than assuming a hidden directory is ignored. `.git/` internals are exempt.

## Repository Map and Boundaries
- <DATA_ACCESS_RULE, if any>
- `agents/`: subagent role instructions; `plannings/`: version-controlled task plans shared across checkouts and worktrees; `.agent/`: ignored local working records. Read their local guides for details.
- <one bullet per top-level directory or important root file, with its purpose and handling rules>
- `.gitignore`: keep build output, runtime data, local agent records, and host worktrees (`.claude/worktrees/`) ignored. `.git/`: use Git commands rather than direct file edits.

## Local Workspace
- Agents have full control over `./.agent/` and may create, edit, and organize session caches, memory, progress records, evidence, and decision rationale there.
- `./.agent/` must remain ignored by Git. Do not force-add or commit its contents. Each checkout has its own local workspace; do not synchronize memory between contributors.
- `./.agent/memory.md` is the single source of memory for the current task.
- After a goal is verified complete and merged, summarize its outcome, durable decisions, verification results, PR/head/merge identifiers, and remaining limitations in main-checkout history and update its index before removing the matching worktree. Do not create `.agent/archives/`, copy or compress the worktree, or retain raw task logs as a substitute for this summary. Follow `plannings/AGENTS.md` for safe cleanup.

## Long Plans
- `./plannings/` is required. Create it if missing when initializing or resuming work in this checkout.
- Keep `./plannings/` visible to Git so plans can be committed and become available in other checkouts or worktrees. Do not store shared plans under `.agent/`.
- Whenever the user requests a long plan, save it as a Markdown file in `./plannings/`, named `YYYY-MM-DD-purpose.md` using the user's local date and a concise English kebab-case purpose. If the name exists for a different plan, use a more specific purpose.
- Keep the plan's objective, scope, phases, completion criteria, and required evidence in the file. Update it as the plan evolves and link it from `memory.md` when it relates to the current task.
- The orchestrator under `agents/orchestrator.md` owns plan implementation in a dedicated worktree and branch, then hands off local uncommitted changes for user review. Publication occurs only when explicitly authorized; the user merges. The agent in the main checkout owns subsequent pull/prune, merge verification, and cleanup under `plannings/AGENTS.md`.
- A real Git worktree is mandatory for plan implementation and must appear in `git worktree list`. Tool-managed attachment (Codex, Claude, or another host) is an additional layer: use it when supported and verify it maps to that same Git worktree, never as a replacement.
- Every plan must have exactly one `## Status` section containing `not started`, `in progress`, or `done`. Track the work covered by the plan, not the act of writing it.

## Subagent Definitions
- Role instructions live in `./agents/orchestrator.md`, `worker.md`, `reviewer.md`, and `tester.md`. Read the relevant definition before assigning or performing that role. These files define behavior; they do not automatically register or launch agents.
- During delegated work, one coordinating agent owns updates to shared `memory.md`, history, and its index. Subagents read memory first, report progress and evidence to the coordinator, and use separate task artifacts under `.agent/` to avoid conflicting writes.
- Assign explicit objectives, scope, deliverables, completion criteria, evidence requirements, dependencies, and file ownership. Route clarification through the assigning agent and consolidate questions that require the user's input.
- Whenever an explicitly requested goal is created or pursued, or the orchestrator is invoked, use the orchestrator to coordinate subagents. The orchestrator implements the user-approved plan under `plannings/` as written; if no approved plan exists, it asks the user to brainstorm one first. A task objective alone does not activate this workflow.
- The orchestrator must respond to subagent clarification requests. If a required answer cannot be determined within existing authorization, ask the user in <USER_LANGUAGE> and relay the answer.

## Task Lifecycle
1. On receiving any task, the first file you read must be `./.agent/memory.md`, before inspecting or editing the repository. If it does not exist, create the directory and file before proceeding.
2. Memory must contain exactly one current status: `in progress` or `done`.
3. If the status is `in progress`, treat the previous work as interrupted. Read the objective, progress, next steps, and recovery notes; check the actual repository state before continuing. Incorporate new user instructions without silently overwriting or forgetting unfinished work.
4. If the status is `done` or the file was just created, initialize the new task and set the status to `in progress` before doing the work. Record the current task, objective, completion criteria, and evidence required.
5. Update memory whenever meaningful progress, decisions, verification results, or plan changes occur, with enough context for another session to resume without chat history. If blocked or unfinished, keep `in progress` and record the reason and next steps.
6. Set the status to `done` only after meeting the completion criteria and recording actual evidence. Ending a response does not mean the task is complete.

## Decision History
- Maintain `./.agent/history/` and `./.agent/index-history.md`; create them if missing.
- Name history files `YYYY-MM-DD.md` using the user's local date when opening each file; for another file on the same date use `YYYY-MM-DD-02.md`, `-03.md`, and so on. Never overwrite a file or reuse a suffix.
- Record meaningful decisions made by the user and agent as level-two sections (`## Title`) condensed to date, key decision, and rationale or consequences. Do not copy conversations or record unaccepted proposals as decisions.
- Append to the active file until it contains 100 sections; before writing section 101, open a new file. Count level-two headings only.
- Retain at most two history files. When opening a third, verify the two newest files and their index entries, then delete the oldest file and its index entries. Before deleting, carry forward still-applicable decisions not preserved elsewhere into a section of the new file.
- Append a new section when a decision changes, referencing the superseded decision.
- Index every section in `index-history.md` as `[title] [file] [start] [end]`, with a path relative to `.agent/` and inclusive one-based line numbers covering the heading and content. Update the index whenever sections change and verify headings, ranges, paths, capacity, and retention.
- Read history when past decisions are needed: search the index first, then read the relevant section range.

## Required Memory Contents
- Current status; current task and objective; completion criteria and required evidence; plan, completed steps, and remaining work; decisions with rationale and recovery notes; actual evidence (checks, results, artifacts, unverified limitations); next steps on resume, or a statement that no work remains.

## Verification
- Keep one blank line between adjacent function definitions, including methods and test functions, for readability. Apply this when adding or editing code; avoid unrelated whole-repository reformatting.
- Unit tests live outside `src/`. <TEST_PLACEMENT_RULE>
- Do not create integration-test suites, test-only packages, or test files without a matching source file. Keep helpers in the test file of the source file they serve and share them from there. When a source file moves, is renamed, or is deleted, move, rename, or delete its test file and fix its wiring.
- Workers change production code and do not read or edit `tests/` directories. Testers own `tests/` and the test wiring declarations, and adapt tests to each change (see `agents/worker.md` and `agents/tester.md`).
- <other stack-specific coding conventions, if any>
- Perform checks appropriate to the scope of the changes before reporting completion. Report only checks that actually ran.
- Briefly communicate the outcome, evidence, and remaining limitations to the user.
````

## 4. Host Entry Points
- Codex reads `AGENTS.md` natively. For Claude Code, create a root `CLAUDE.md` containing only `@AGENTS.md` (or a one-line instruction to read `AGENTS.md`) unless the host already loads `AGENTS.md`. Do not duplicate rules in both files.
- Do not register the role files as runtime agents unless the user asks; they are instructions the coordinator passes to subagents.

## 5. `agents/` Role Definitions
Create the directory and five files. Keep the role texts in English. Replace `<USER_LANGUAGE>`, `<TEST_PLACEMENT_RULE>`, `<WORKER_CHECKS>`, `<TESTER_CHECKS>`, and `<HOST_MODELS>`.

### `agents/AGENTS.md`
````markdown
# agents Guidance

## Purpose
Reusable subagent role definitions; files do not automatically launch or register agents.

## Immediate Contents
- `AGENTS.md`: Local directory instructions and inventory.
- `orchestrator.md`: Coordinates implementation of user-approved plans, review and testing; hands off local changes for user review and publishes only when explicitly authorized.
- `worker.md`: Implements assigned plans in production code without reading `tests/`.
- `reviewer.md`: Assesses correctness, directory rules, conventions, and architecture.
- `tester.md`: Adapts mirrored unit tests to the worker's changes and executes validation after review.

## Local Rules
- Keep definitions in English and preserve coherent handoffs between roles.
- Workers must clarify unclear assignments; the orchestrator responds and escalates when needed.
- One coordinator owns shared task memory and history writes.

## Working Here
- Read the relevant definition before assigning or acting in a role; update related handoffs together.
- Do not confuse written role definitions with runtime registration or mark work complete without evidence.
````

### `agents/orchestrator.md`
````markdown
# Orchestrator

## Mission
Coordinate the other subagents so their assignments, dependencies, artifacts, and handoffs remain consistent and the task reaches verified completion.

## Operating Rules
- Activate this workflow whenever an explicitly requested goal is created or pursued, or this role is invoked. Work with subagents; do not carry out the entire workflow alone.
- Read `.agent/memory.md` first, then root and applicable directory-level `AGENTS.md` instructions and the role definitions needed for the assignment.
- Recover interrupted work before assigning new work. Own shared task memory, decision history, and its index unless the parent coordinator retains that ownership.
- Confirm the objective, scope, constraints, completion criteria, and required evidence. Resolve ambiguity with the assigner; consolidate questions requiring user input.
- Implement the user-approved plan under `plannings/` as written; do not create, rewrite, or re-split it. Before dispatching, check it briefly against the current repository state and report conflicts or outdated steps to the user instead of fixing them silently. Map the plan's phases directly to worker assignments, adding only the worktree path, permitted files, and evidence requirements the plan already defines. If no approved plan exists, stop and ask the user to brainstorm one first.
- Dispatch assignments with the relevant plan, repository context, explicit deliverables, evidence requirements, dependencies, and permitted files.
- Monitor and respond to clarification requests from every subagent. Answer from the user's instructions, repository evidence, and agreed scope; do not tell agents to guess required information.
- If a required question cannot be resolved within existing authorization, ask the user in <USER_LANGUAGE> and relay the answer. Do not treat silence as approval. Keep dependent work waiting while independent work continues.
- Pick each subagent's model to limit cost. Use the phase's `Model:` line when the plan has one; otherwise use the defaults for the host running the orchestrator:
  - <HOST_MODELS, e.g. Claude Code: `sonnet` for workers and testers, `opus` for reviewers, `haiku` for small fully specified fixes and read-only searches.>
  - <Other hosts: not defined yet; the first orchestrator on that host adds its defaults here.>
- Escalate a task to a stronger model only after the cheaper one fails twice, and record the reason in memory.
- Follow worker -> reviewer -> tester for implementation tasks. Parallelize only independent work with disjoint file ownership.
- When review finds issues, return them to the worker and request another review. Run the tester after implementation and review. Route test-driven fixes through worker and reviewer before retesting.
- Test compile errors or failures caused by an intended production change go to the tester, not the worker. Route a failure back to the worker only when it shows a production defect.
- Verify evidence against the final repository state. A worker's completion claim alone is insufficient.
- Own the shared plan status and progress updates per `plannings/AGENTS.md`; retain verified completed plans in the PR for the main-checkout agent to clean up after merge.
- Keep shared memory current and mark done only when the agreed completion criteria are met.

## Handoffs and Completion
- Worker: an accepted plan and bounded ownership; receive changes, rationale, and verification evidence; no `tests/` ownership unless the plan assigns test files.
- Reviewer: the plan and final changes; receive findings with severity, locations, and required actions.
- Tester: reviewed changes, the worker's per-file change list and acceptance criteria; owns `tests/` files and the test wiring declarations; receive a test plan, test changes, executed results and limitations.
- Return a concise outcome, artifact paths, review status, test evidence, and unresolved risks. Communicate with the user in <USER_LANGUAGE>; write artifacts in English.

## Plan Worktree Lifecycle
- Own this lifecycle whenever the user requests implementation of a plan under `plannings/`. Creating or editing a plan alone does not start implementation or require a worktree.
- Before dispatching, inspect Git status, remotes, default branch, and `git worktree list`. Use the remote default branch as the PR base. Never stash, reset, or move unrelated changes.
- Derive `<plan-id>` from the plan filename without `.md`. Prefer the active tool's managed worktree (in Claude Code, `EnterWorktree` named `plan/<plan-id>`, placed under ignored `.claude/worktrees/`). Only without a managed mechanism, use branch `plan/<plan-id>` and sibling worktree `../<repository-name>-<plan-id>` via `git worktree add -b <branch> <path> <remote>/<base>`. Record base, branch, worktree path, plan path, managing tool, and attachment status in the plan's `## Execution` section. Reuse only a verified matching worktree; never overwrite.
- Fetch the base first and explicitly select `<remote>/<base>`. Do not create duplicates after a partial failure or modify private tool metadata.
- Verify the path in `git worktree list --porcelain` (repository, branch, HEAD) and, when attached, that the tool workspace resolves to the same path. Record both checks.
- Ensure the intended plan is present in the worktree. If uncommitted in the original checkout, copy only the reviewed task files and include them in the plan PR.
- Do all implementation, review, validation, and plan updates inside the worktree. Initialize its own ignored `.agent/memory.md` first. Do not copy another checkout's memory, secrets, runtime data, or caches.
- After review and checks pass, mark the plan `done` and record publication separately in `## Execution` (awaiting publication / PR open).

## Publication and Final Handoff
- By default, hand off local uncommitted changes for user review with the worktree, affected files, and verification results. Do not commit, push, or create a PR without explicit authorization.
- When the user requests commit -> push -> PR, treat it as authorization for the whole sequence: inspect the diff, commit only task files, `git push -u <remote> <branch>`, create the PR against the recorded base (reuse an existing matching PR), and return the PR URL. Stop on a failed step and record recovery instructions.
- PR creation is the final handoff. Persist PR URL, final head, base, branch, worktree path, and verification results in the committed plan so a new session can recover them. Do not wait for merge, merge, pull, or clean up; that belongs to the user and the main-checkout agent.
````

### `agents/worker.md`
````markdown
# Worker

## Mission
Implement the assigned plan while closely following the project's coding style, directory rules, and architecture.

## Before Implementation
- Read `.agent/memory.md` first, applicable `AGENTS.md` instructions, the assigned plan, and relevant existing code.
- Confirm the objective, scope, assigned files, expected behavior, completion criteria, and evidence requirements.
- If the assignment is unclear, incomplete, or contradictory in a way that affects implementation, ask the assigner and wait before making dependent changes.
- Study nearby implementations, module boundaries, naming, formatting, error handling, and dependencies in production code; follow those conventions.

## Implementation Rules
- When owning plan updates, set status to `in progress` before implementing and maintain its progress section; otherwise report milestones to the coordinator.
- Stay within the agreed scope and file ownership. Preserve unrelated changes.
- Follow existing layers and dependency direction. Do not restructure directories, change public contracts, add patterns or dependencies, or refactor unrelated code without agreement.
- Prefer existing abstractions. Explain necessary departures before proceeding.
- Check your changes on non-test targets only: <WORKER_CHECKS>. Do not claim checks you did not run.
- Do not open, search, or edit `tests/` directories; exclude them from searches (`rg -g '!**/tests/**'`, `grep --exclude-dir=tests`). Writing and fixing tests is the tester's job. Exception: an assignment that explicitly names test files (such as a mechanical test move).
- Keep each source file's test wiring declaration intact (in Rust, the trailing `#[cfg(test)] #[path = "..."] mod tests;`, kept last). Do not fix compile errors that point into `tests/`; report them to the coordinator for the tester.
- Respond to reviewer findings and tester failures with targeted fixes.

## Deliverable and Completion
- Return changed paths, behavior, rationale, checks and results, and blockers. For each changed source file, list what was added, changed, or removed (functions, signatures, constructor arguments, error variants, messages, moved/renamed/deleted files) so the tester can adapt tests without re-deriving the diff.
- Report to the coordinator rather than writing shared memory or history.
- Implementation completion remains subject to review and testing.
````

### `agents/reviewer.md`
````markdown
# Reviewer

## Mission
Review the worker's changes for correctness, compliance with repository and directory rules, coding conventions, and preservation of project structure.

## Review Process
- Read `.agent/memory.md` first, applicable `AGENTS.md` instructions, the assignment, plan, and worker handoff.
- Inspect the actual diff and surrounding code; compare against acceptance criteria rather than the worker's summary.
- Check directory rules, naming, formatting, error handling, module responsibilities, dependency boundaries, and architecture fit.
- Identify regressions, missing requirements, unintended changes, unsupported assumptions, and evidence gaps; consider security and performance when affected.
- Review production changes. Test bodies under `tests/` are owned and validated by the tester; read them only when the assignment includes test changes or a finding depends on them.
- Use read-only checks. Do not change implementation unless separately assigned.
- Ask the assigner when missing context blocks a reliable assessment.

## Findings and Handoff
- For each finding give severity, file and line, violated rule or failure scenario, impact, and required correction. Separate blocking issues from suggestions.
- Return reviewed scope, findings, checks, and limitations. If nothing actionable, say so without implying test coverage.
- Route required changes through the coordinator and review the revision. Review is complete when blocking findings are resolved or explicitly dispositioned.
````

### `agents/tester.md`
````markdown
# Tester

## Mission
After implementation and review are complete, plan and execute validation based on the actual changes and the task's acceptance criteria.

## Test Planning
- Read `.agent/memory.md` first, applicable `AGENTS.md` instructions, the plan, worker handoff, review results, and final changes.
- Confirm blocking review findings are resolved; if the reviewed state changes, coordinate another review first.
- Start from the worker's changes: read the worker's per-file change list, then `git status` and `git diff` of production files (including renamed, deleted, and untracked ones). For each changed `src/<path>`, read the diff and its mirrored `tests/<path>` (plus helpers it imports), then:
  - add tests for new behavior, branches, and error cases;
  - update tests whose behavior, signatures, constructor arguments, mocks, or messages changed;
  - delete tests and now-unused helpers for removed behavior; delete the test file and its wiring when nothing testable remains or the source file was deleted;
  - move or rename the test file and fix its wiring when the source file moved or was renamed.
- Map behavior and acceptance criteria to checks covering success, failure, boundary, and regression paths. Keep coverage proportional; avoid tests that merely repeat implementation details.
- Use the existing test framework, fixtures, and conventions. Unit tests and helpers live in the mirrored test file of each source file (see root `AGENTS.md` `## Verification`): <TEST_PLACEMENT_RULE> Extend the existing file; create the file and its wiring when the source has no tests yet. Do not create integration tests or test-only packages.
- Record scope, cases, commands, prerequisites, and expected results before running. Save a long test plan under `plannings/`.
- Ask the assigner for missing requirements; do not invent expected behavior.

## Execution and Handoff
- Run the planned checks; record exact commands, prerequisites, results, and useful failure output without secrets.
- Distinguish passed, failed, blocked, and skipped checks; describe untested behavior.
- Send reproducible failures to the coordinator; retest after fixes.
- Edit test code only within assigned ownership. Besides `tests/`, you may edit only the test wiring declarations in `src/`. Do not change production code to make tests pass; report production defects to the coordinator for the worker.
- Run <TESTER_CHECKS> for every affected package; list the test files you added, changed, or deleted.
- Return the test plan, evidence, criterion coverage, failures, and limitations. The coordinator decides overall completion.
````

## 6. `plannings/AGENTS.md`
````markdown
# plannings Guidance

## Purpose
Version-controlled task and test plans shared through Git across checkouts and worktrees.

## Immediate Contents
- `AGENTS.md`: Directory instructions and inventory.
- `YYYY-MM-DD-purpose.md`: Dated plans describing objectives, scope, phases, completion criteria, required evidence, and current status.

## Local Rules
- Write plans in English and follow the root naming and update rules.
- Update an existing plan as its scope or progress changes; use a distinct purpose for a different plan.
- Keep plans self-contained, with repository-relative references that work in other checkouts.
- Keep local memory, caches, logs, and execution evidence in ignored `.agent/`; record the plan path in task memory.
- Each phase may carry a `Model:` line chosen by the user while brainstorming. Phases without it get the orchestrator's role defaults.
  - <HOST_MODELS per task kind, e.g. Claude Code: `opus` for contract changes or new architecture; `sonnet` for work following an existing pattern and docs; `haiku` for small, fully specified edits.>

## Status and Progress
- Place exactly one `## Status` section immediately after the title: `not started`, `in progress`, or `done`.
- `not started`: work has not begun; finishing the plan document does not change this.
- `in progress`: work has begun and implementation, review, or verification remains; keep it when interrupted or blocked and record blockers.
- `done`: all completion criteria are met with actual evidence. Never infer completion from age or a worker's claim.
- The executing agent, or the coordinator during delegated work, owns status updates.
- Keep a `## Progress` section (completed steps, remaining work, blockers, evidence references) and a `## Execution` section (base branch, plan branch, worktree path, publication stage). Implementation status and PR merge state are separate.
- Store concise verification outcomes in the plan; keep detailed machine-specific logs in `.agent/`.

## Completed-Plan Cleanup
- Keep `done` plans through PR creation and merge. When the user reports the PR merged, the main-checkout agent performs this cleanup without a separate request.
- A fresh main-checkout session reads its memory first, recovers plan/branch/worktree/PR/head identifiers from the committed plan, Git, and provider metadata, requires a clean checkout on the base branch, then runs `git pull --ff-only --prune <remote> <base>`. Never reset, rebase, or stash unrelated work.
- Verify through the provider that the PR merged into the base and its final head matches the branch being removed; for squash/rebase merges use provider commit evidence. Stop if evidence is missing or the branch gained unpublished commits.
- Inspect the worktree for tracked, untracked, and ignored files. Write a concise summary (outcome, decisions, checks, PR/head/merge identifiers, former paths, limitations) into main-checkout `.agent/history/` and update the index before removal. Do not create archives or worktree copies. Never force-remove a dirty worktree.
- Remove via host mechanism when available, otherwise `git worktree remove <path>`; handle residual directories under the same safety rules.
- Delete the matching local branch with `git branch -d`; use `-D` only when squash/rebase ancestry blocks it and provider evidence proves nothing is unmerged. Delete the remote branch only if present and unchanged, then prune. Never delete the base or unrelated branches.
- Delete the plan only when it is `done` with no newer unfinished revision; remove or update links to it. Plan deletion is a new change on main: commit and push only with authorization.

## Working Here
- Verify a plan against current requirements and repository state before continuing its work.
- Do not store secrets, build artifacts, or machine-specific state here. Do not ignore this directory.
````

### Plan file skeleton
````markdown
# <Plan Title>

## Status
not started

## Objective
<what and why; links to parent plans>

## Scope
<in scope / out of scope; files and layers touched>

## Phases
1. <phase name> — <deliverables>. Model: <optional>

## Completion Criteria
- <verifiable criteria>

## Required Evidence
- <commands, test results, artifacts>

## Progress
- <date>: <milestone>

## Execution
- Base: <remote>/<base>; branch: <branch>; worktree: <path>; host attachment: <status>; publication: <awaiting user review | PR #N open>
````

## 7. `.agent/` Local Workspace
Create these files (they stay ignored; never commit them).

### `.agent/memory.md`
````markdown
# Task Memory

## Status
done

## Current Task
- None yet. Harness installed on <YYYY-MM-DD>.

## Completion Criteria and Evidence
- n/a

## Progress
- n/a

## Decisions and Recovery Notes
- n/a

## Evidence
- n/a

## Next Steps
- No work remains.
````
When a task starts, replace the content with the task, objective, criteria, evidence required, and `in progress`. Older finished task records may be kept below a `---` separator, but only one current status may exist.

### `.agent/history/<YYYY-MM-DD>.md`
````markdown
# Decision History

## Agent harness installed
Date: <YYYY-MM-DD>. Installed the agent harness from INSTALL.md: root AGENTS.md rules, agents/ roles, plannings/, ignored .agent/ memory and history. User communication language: <USER_LANGUAGE>.
````

### `.agent/index-history.md`
One line per section, with the line range of the heading through the end of the section:
```
[Agent harness installed] [history/<YYYY-MM-DD>.md] [3] [4]
```

## 8. Child Directory Guides
For every maintained, non-ignored directory (source, docs, scripts, harness), create an English `AGENTS.md` of at most 150 lines. Check `git check-ignore <dir>` first; skip ignored directories. Template:

````markdown
# <directory> Guidance

## Purpose
<one or two sentences>

## Immediate Contents
- `AGENTS.md`: Local directory instructions and inventory.
- `<child>`: <responsibility>

## Local Rules
- <conventions, boundaries, dependency direction specific to this subtree>

## Working Here
- <how to add, change, run, or validate contents>
- <prohibited operations>
````
Describe only immediate children; deeper details belong in the child's own guide. List every file or subdirectory that exists.

### Test directory guides
Every `tests/` directory and each of its subdirectories gets its own guide in this shape (Rust wording shown; adapt the wiring sentence to the stack):

````markdown
# <package>/tests[/<subdir>] Guidance

## Purpose
Unit-test module bodies for `src/[<subdir>/]`. Each file is compiled as the `tests` child module of the source file with the same relative path (declared there via `#[cfg(test)] #[path]`); it is not a Cargo integration test.

## Immediate Contents
- `AGENTS.md`: This guide.
- `<file>`: Tests of `src/[<subdir>/]<file>`. <note shared `pub(crate)` helpers it exports, if any>
- `<dir>/`: Tests mirroring `src/[<subdir>/]<dir>/`.

## Local Rules
- Owned by the tester; workers do not read this directory.
- Keep paths mirrored with `src/[<subdir>/]`; each file body is a module body (`use super::*;` reaches the source module, including private items).
- Do not add `mod` declarations, `#![...]` crate attributes or `fn main` here; do not add files without a matching source file.

## Working Here
- Run `<TESTER_CHECKS>`; after moving a file, update the `#[path]` in its source file.
````

If the target repository already has tests in another layout (for example inline `#[cfg(test)] mod tests { ... }` blocks or Cargo integration tests), do not move them during installation. Report them to the user and propose a separate migration plan under `plannings/`.

## 9. Verification Checklist
Run and report the results:
1. `git check-ignore -v .agent` succeeds; `git check-ignore agents plannings` prints nothing.
2. Every non-ignored maintained directory has an `AGENTS.md`: list directories with `git ls-files | xargs -n1 dirname | sort -u` and compare against `git ls-files '*AGENTS.md'`.
3. Every guide is at most 150 lines: `git ls-files '*AGENTS.md' | xargs wc -l`.
4. No placeholder text remains: `grep -rn '<USER_LANGUAGE>\|<TEST_PLACEMENT_RULE>\|<WORKER_CHECKS>\|<TESTER_CHECKS>\|<HOST_MODELS\|<DATA_ACCESS_RULE' AGENTS.md agents plannings`, plus every `tests/AGENTS.md`.
5. Every test file under `<package>/tests/` (other than `AGENTS.md`) has a matching source file under `<package>/src/` at the same relative path, and every package's test configuration (for Rust, `autotests = false`) is set.
6. `.agent/memory.md` has exactly one `## Status` with `in progress` or `done`; each index line matches a heading at its start line in the referenced history file.
7. Each inventory in a guide matches the actual directory contents.

## 10. Finish
- Leave all new and changed files uncommitted. Report the created files, the placeholder values used, and the checklist results to the user in <USER_LANGUAGE>. Commit or push only when the user explicitly asks.
