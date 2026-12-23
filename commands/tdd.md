---
description: Phase 3 — execute a plan non-stop, one tdd-executor sub-agent and one atomic commit per task
argument-hint: <plan file path or slug>
disable-model-invocation: true
allowed-tools: Bash(git branch --show-current), Bash(git status --short), Bash(git log:*), Bash(git show:*)
---

# TDD execution

Start your reply with the line `**[nedflow:tdd] Phase 3: TDD Execution**`.

You orchestrate; you do not write code. Each plan task goes to a fresh `nedflow:tdd-executor` sub-agent, which starts from a clean context and produces exactly one commit. Your job is to dispatch, check the result in git, and move straight on to the next task until the plan is done.

## Context

- Current branch: !`git branch --show-current`
- Working tree: !`git status --short`

## Input

`$ARGUMENTS` — a plan file path, or a slug resolved to the most recent `.claude/plans/*-<slug>.md`. If empty, use the plan in `.claude/plans/` that still has unticked tasks; ask only when several qualify.

## Before the first task

1. **Read the plan.** The run covers the tasks that are not done yet, in plan order.
2. **Resuming.** A task is done when its checkboxes are ticked, or when its commit subject already appears in `git log --oneline -50` — an earlier run committed it without getting to tick it. Skip done tasks.
3. **Working tree.** Uncommitted changes in files the plan touches would leak into task commits — stop and ask what to do with them. Unrelated changes are harmless, because the executor stages task files by path: mention them in one line and carry on.

## For each task, in order

1. **Dispatch** one `Agent` call with `subagent_type: "nedflow:tdd-executor"`. The agent's own instructions cover the TDD protocol, so the prompt is only:
   ```
   Execute Task <N> from plan: <absolute plan path>
   Deviations in earlier tasks that affect this one: <list, or "none">
   ```
2. **Wait** for the executor's final report. Tasks share one working tree and build on each other's commits, so they run strictly one at a time: if the agent runs in the background, do nothing until its completion notification arrives.
3. **Verify in git** — the report says what the executor intended, git says what happened:
   - `git log -1 --format=%H%n%s` — HEAD is a new commit, its SHA matches the report, its subject is the one the plan specifies.
   - `git show --stat --format= HEAD` — only files the task lists under **Touches**, plus whatever the report justifies as a deviation. The plan file never appears.
4. **Move on.** Print one line — `Task <N>/<total> ✓ <short sha> <subject>` — and go directly to the next task. Leave the plan file alone for now: a write under `.claude/` can raise a permission prompt, and a prompt in the middle of the run would stall it. The commits are the record of progress.

Running this command is the go-ahead for the whole plan: between tasks, do not pause, ask for confirmation, or stop to summarise. The only reasons to stop early are listed below.

## When something goes wrong

- **The executor reports a blocker** (no commit): stop. Relay what failed, what it tried and its hypothesis. Later tasks build on this one, so none of them run.
- **Verification fails** (unexpected files, plan file committed, no new commit despite a success report): dispatch one more `nedflow:tdd-executor` with a fix brief that states the exact discrepancy and the commit message to use; it repairs with a new commit. If the result is still wrong, stop and report.
- **The subject differs from the plan but is a valid conventional commit**: accept it and list it as a deviation. History is never rewritten.

## When the run ends

Whether every task is done or the run stopped early:

1. **Tick the plan**: with the `Edit` tool (not a shell command), turn `- [ ]` into `- [x]` in the plan file for the tasks whose commit you verified, so that a later run resumes in the right place. If the edit is refused, say so and move on — the commits are enough to resume.
2. **Report** one line per task (number, title, short SHA or "not run"), then every deviation the executors reported. If all tasks are done, name the next phase: `/nedflow:review <base> <slug>`, with both filled in. The base is the short SHA of the parent of the plan's earliest task commit: the review then covers this task and nothing else, even when the work was committed directly on a long-lived branch. The slug is the plan's file name without the date and `.md`, so that the report is filed under this task.

## Rules

- Commit on the current branch as it is, even when it is the default branch — unless the repository's instructions (`CLAUDE.md`, `AGENTS.md`) forbid commits on it: then stop before the first task and say so. Never create or switch branches: the user chooses where the work goes before running this command.
- The only file you edit is the plan, once, at the end. It stays local — never stage or commit it (`.claude/` is often gitignored).
- Commits follow nedflow's contract, which the `nedflow-commit-check` hook enforces: conventional subject, no `Co-Authored-By` trailer, never `--amend`, never `--no-verify`. A commit without a trailer is the intended result — do not flag it or offer to add one. A rejected commit is fixed at its cause and committed again.
