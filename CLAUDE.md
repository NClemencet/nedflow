# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

nedflow is a Claude Code / OpenCode / Codex **workflow plugin** — no compiled code. All logic lives in Markdown prompt files (commands, agents, skills) plus one Bash hook script and one JavaScript OpenCode adapter. The only automated tests cover the commit guard (`tests/`) and plugin behaviour (`evals/`).

## Commands

There is no build step.

```sh
claude plugin validate .                                                     # manifests + components
bash tests/commit-check.sh                                                   # commit hook, table-driven
NEDFLOW_HOOK_RUNNER="node tests/opencode-hook.mjs" bash tests/commit-check.sh  # same table vs OpenCode guard
claude plugin eval . --case 05-neg-plain-question --runs 1 --ablation none --no-publish   # cheap eval pilot
```

- `validate --strict` fails only on the expected "CLAUDE.md at the plugin root is not loaded" warning.
- Full eval run: `claude plugin eval . --scaffold --allow-tools Bash Write --judge-model sonnet --no-publish`. Granting Bash requires the sandbox (`bubblewrap` + `socat`). Each case is a real Claude session — mind the cost.
- To test hook logic by hand, pipe a payload; a denial prints a `permissionDecision: "deny"` JSON object (exit 0):

```sh
echo '{"tool_input":{"command":"git commit -m \"feat: add thing\""}}' | bash bin/nedflow-commit-check.sh; echo "exit $?"
```

## Architecture

### Workflow pipeline

```
/brainstorm → /plan → /tdd → /review
                ↑
         /debugging (short-circuit for bug fixes)
```

Each phase is user-invoked. No automatic progression between phases, and no pauses inside one: `/tdd` runs the whole plan and stops only on a blocker.

### Prompt file locations

| Dir | Contents |
|---|---|
| `commands/` | One `.md` per user-only phase command (plan, tdd, review, debugging) |
| `agents/` | Sub-agent prompts: `tdd-executor`, `security-reviewer`, `refactor-reviewer`, `bug-hunter` |
| `skills/` | `brainstorm` (phase 1 — `/nedflow:brainstorm`, also model-invocable), `test-driven-development`; Codex-only skills `nedflow`, `security-reviewer`, `refactor-reviewer`, `bug-hunter` |
| `tests/` | `commit-check.sh` (table-driven hook tests) + `opencode-hook.mjs` shim |
| `evals/` | `claude plugin eval` cases (`prompt.md` + `graders/`, or `case.yaml`); `evals/results/` is gitignored |
| `.opencode/commands/` | OpenCode versions of the same commands |
| `.opencode/agents/` | OpenCode versions of the same sub-agents |

Claude Code auto-discovers `commands/`, `agents/`, `skills/`, `hooks/hooks.json` and `bin/` (added to the Bash PATH). OpenCode reads `.opencode/` via `.opencode/plugins/nedflow.js` (a runtime adapter that loads the same prompt files and maps the commit guard to `tool.execute.before`). Codex reads `skills/` via `.codex-plugin/plugin.json`.

### Claude Code conventions

- Plugin components are namespaced: dispatch agents with `subagent_type: "nedflow:<agent>"`, refer to skills as `nedflow:<skill>`.
- Codebase research uses the built-in `Explore` agent with `model: "haiku"` (it otherwise inherits the session model). OpenCode uses its built-in `explore`.
- Phase commands carry `disable-model-invocation: true` — they are user-invoked only. `brainstorm` is a skill instead (there is no `commands/brainstorm.md`): the user types `/nedflow:brainstorm`, and Claude may load it when asked to explore options before building.
- Prompts name the next phase in its namespaced form (`/nedflow:plan <slug>`): bare `/plan` and `/review` are Claude Code built-ins.
- Prompts target current models (Opus 5.5 orchestrating, Sonnet sub-agents): state the goal and the reason, skip emphatic caps and persuasion, and keep each rule in one place — dispatch prompts carry only the inputs, the agent file carries the protocol.
- Codex-only skills carry `disable-model-invocation: true` + `user-invocable: false`: Claude Code also scans `skills/` (a `skills` path in `plugin.json` adds to the scan, it does not replace it), while Codex ignores both keys.
- `` !`cmd` `` context injection aborts the whole command if `cmd` fails or Bash is denied. Use it only in commands that need git anyway (`/tdd`, `/debugging`), with commands that cannot fail inside a repo, and pre-approve the exact command in `allowed-tools`. Never interpolate `$ARGUMENTS` into it.
- No task tools: `TaskCreate` / `TaskUpdate` / `TodoWrite` are only provided by default up to Opus 4.7 / Sonnet 4.6, so no prompt may depend on them. In `/tdd` the commits are the progress record (one per task); the plan's checkboxes are ticked once, when the run ends, and a later run skips tasks that are ticked or whose commit subject is already in `git log`. (OpenCode still uses `todowrite`.)
- Writes under a project's `.claude/` are a protected path: Claude Code prompts for them in default and acceptEdits modes, and allow rules cannot pre-approve them. A phase therefore writes its artifact as its last action — never in the middle of unattended work.
- Sub-agents may run in the background: an orchestrating prompt must say to wait for the agent's report before the next step.
- The user owns the branch: `/tdd`, `/debugging` and `tdd-executor` commit on the current branch and never create or switch one. They say so explicitly, because Claude Code's default is to branch first when on the default branch. The consumer repository's own rules come first: if they forbid commits on the current branch, the command stops.
- The explorer locates, the main thread judges: phase prompts tell it to read the code its decision depends on, without a cap on the number of reads.
- `/review` alone resolves the diff range (three dots, two dots for squash-merged bases, the parent of the first task commit for work committed on the base itself) and passes it to the reviewers, which never build their own.

### Sub-agent contracts

- **`tdd-executor`**: receives plan path + task number (from `/tdd`) or a self-contained fix brief (from `/debugging`, or `/tdd` repairing a bad commit); writes a failing test, implements minimally, runs full suite, commits atomically. Returns ≤150 words + commit SHA. Retries 2× on lint/test failure, then reports a blocker without committing. Never amends; never touches the plan file. Self-contained: it does not load the `test-driven-development` skill.
- **`security-reviewer` / `refactor-reviewer` / `bug-hunter`**: each receives a base and a diff range, scans the diff independently for its own category, returns `- [SEVERITY] path:line — problem → fix` or `NO FINDINGS`. Spawned in parallel by `/review`, which then checks every CRITICAL/HIGH finding against the code before writing the report.

### Artifacts (written into consumer repos, not here)

```
.claude/plans/YYYY-MM-DD-<slug>.brainstorm.md   ← /brainstorm output
.claude/plans/YYYY-MM-DD-<slug>.md               ← /plan output
.claude/plans/YYYY-MM-DD-<slug>.debugging.md     ← /debugging (non-reproducible bugs only)
.claude/reviews/YYYY-MM-DD-<slug>.md             ← /review aggregation
```

The slug is the task's identity, and every artifact carries it. `/brainstorm` creates it and checks that it is unused in `.claude/plans/`; `/plan` reuses it; `/tdd` hands it on (`/nedflow:review <base> <slug>`); `/review` takes it as an optional second argument and otherwise falls back to the plan whose commit subjects are in the diff. A branch name is not a task — a long-lived branch such as `dev` carries many — so no artifact is named after the branch.

No phase overwrites an existing artifact: `.claude/` is rarely committed, so a replaced file is lost. A taken name gets a more specific slug (brainstorm, debugging note) or a `-2`, `-3` suffix (review report). The one exception is `/plan` replacing its own earlier draft, after reading it, when none of its tasks has run.

### Commit hook

`bin/nedflow-commit-check.sh` is declared as a PreToolUse hook in `hooks/hooks.json` (`matcher: "Bash"`, `"if": "Bash(git *)"`, `timeout: 10`). It isolates the `git [global options] commit` segment of the command (quote-aware, so `-am`, `git -c k=v commit` and chained commands are covered) and:

- Blocks `--amend`, `--no-verify` / `-n`, and `Co-Authored-By` trailers (flags are matched outside quoted strings)
- Validates conventional commit format: `type(scope): description`
- Fails-open on `-F file`, heredoc and `$(...)`-built messages
- Denies by printing `hookSpecificOutput.permissionDecision: "deny"` JSON (exit 0)

`.opencode/plugins/nedflow.js` mirrors the same logic — change both together and run the test table against both.

Valid types: `feat|fix|docs|style|refactor|perf|test|chore|build|ci|revert`

### Extending

- **New review angle**: add an agent under `agents/` and mirror it in `.opencode/agents/`; register a 4th parallel dispatch (`subagent_type: "nedflow:<name>"`) in `commands/review.md` (and `.opencode/commands/review.md`).
- **New phase**: add a command under `commands/` (and `.opencode/commands/`); use `.claude/` for artifacts.
- **Language-specific TDD**: fork `tdd-executor` (e.g. `tdd-executor-rust`); select it in `/tdd` based on repo detection.

## Commit convention

Enforced by the hook — no exceptions:

```
type(scope): description
```

- Lowercase, imperative mood, no trailing period
- No `Co-Authored-By`, no `--amend`, no `--no-verify`
