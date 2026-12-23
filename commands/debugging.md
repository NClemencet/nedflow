---
description: Bug fast path — find the root cause, capture it in a failing test when possible, fix it through the tdd-executor agent, one commit
argument-hint: <bug description>
disable-model-invocation: true
allowed-tools: Bash(git branch --show-current), Bash(git status --short), Bash(git log:*), Bash(git show:*)
---

# Debugging

Start your reply with the line `**[nedflow:debugging] Debug**`.

Fast path for one bug: investigate → root cause → failing test → fix → verify. No brainstorm, no plan file.

## Context

- Current branch: !`git branch --show-current`
- Working tree: !`git status --short`

## Input

`$ARGUMENTS` — the bug: symptoms, repro steps, expected vs actual behaviour, error output.

## Protocol

1. **Clarify only if you cannot start.** If the report lacks something essential (no repro, no error, no expected behaviour), ask once with `AskUserQuestion`: options for bounded axes (always / intermittent, which surface), free text for repro steps or logs. Otherwise go.
2. **Investigate.** Dispatch the built-in `Explore` agent (`subagent_type: "Explore"`, `model: "haiku"`) to locate the code:
   ```
   Locate the code behind this bug. Do not propose a fix and do not modify files.

   Bug: <description>
   Error strings / symbols: <list>

   - Grep for the error strings, function names and suspect symbols.
   - Run `git log --oneline -10 -- <suspect file>` and flag commits from the last 30 days.

   Return under 250 words: suspect locations (`path:line`), recent commits worth a look, files I should read in full.
   ```
   Then read the pinpointed code yourself — the explorer locates, you diagnose. For anything broader, dispatch another focused `Explore` rather than wandering the repo in the main thread.
3. **Root cause.** State it in one sentence before changing anything. If you cannot, keep investigating: a fix for a symptom is not a fix. If it looks like a regression, name the candidate commit; offer `git bisect`, but run it only if the user agrees.
4. **Reproduce.**
   - Reproducible in a test (wrong output, boundary, state): write the failing test, run it, and confirm it fails because of the bug.
   - Not reproducible in a test (UI-only, timing, environment): write the investigation and the manual repro steps to `.claude/plans/YYYY-MM-DD-<slug>.debugging.md` — slug: 3-5 words naming the bug, lowercase kebab-case; if that file already exists, choose a more specific slug rather than overwrite it. That note is local — never stage or commit it.
5. **Fix.** Dispatch `nedflow:tdd-executor` (`subagent_type: "nedflow:tdd-executor"`) with a self-contained fix brief — it sees none of this conversation:
   ```
   Fix brief — bug fix.

   Root cause: <one sentence, with path:line>
   Expected: <behaviour>
   Actual: <behaviour>
   Failing test: <path, test name and the command that runs it> | none — not reproducible in a test because <reason>
   Suite to run: <command>
   Commit message: fix(<scope>): <imperative description>
   Commit body: <only without a test: "no automated test: <reason>">
   ```
   Wait for its report.
6. **Verify.** `git log -1 --format=%H%n%s` and `git show --stat --format= HEAD` match the brief, then run the new test and the suite yourself. The executor's report says what it intended; this is what happened.
7. **Look for siblings.** If the root cause is a pattern likely repeated elsewhere, grep for it and list the locations. Report them — fixing them is a separate change.

## Output

Root cause in one sentence, commit SHA, the test added (or the `.debugging.md` path and why there is no test), and sibling locations if any.

## Rules

- One bug, one commit. No drive-by cleanup.
- Commit on the current branch as it is, even when it is the default branch — unless the repository's instructions (`CLAUDE.md`, `AGENTS.md`) forbid commits on it: then stop before step 5 and say so. Never create or switch branches: the user chooses where the work goes before running this command.
- Commits follow nedflow's contract, which the `nedflow-commit-check` hook enforces: conventional subject, no `Co-Authored-By` trailer, never `--amend`, never `--no-verify`. A commit without a trailer is the intended result — do not flag it or offer to add one. A rejected commit is fixed at its cause and committed again.
- The reproducing test stays in the suite once green.
