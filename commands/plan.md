---
description: Phase 2 — turn a brainstorm into an executable TDD plan at .claude/plans/<date>-<slug>.md
argument-hint: <slug or feature name>
disable-model-invocation: true
---

# Plan

Start your reply with the line `**[nedflow:plan] Phase 2: Plan**`.

Write a plan that `/nedflow:tdd` can execute unattended: its tasks run back to back, each by a fresh sub-agent that has read nothing but the plan file. Whatever the plan leaves vague, that agent will guess.

This phase writes one file and commits nothing. The plan lives under `.claude/` (often gitignored); the commits come later, from `/nedflow:tdd`.

## Input

`$ARGUMENTS` — the slug of an existing brainstorm (preferred), or a feature name.

## Protocol

1. **Find the brainstorm** — the most recent `.claude/plans/*-<slug>.brainstorm.md`. Read it: its chosen direction, success criteria and out-of-scope list bound the plan. If there is none, work from the conversation and say that the brainstorm was skipped.
2. **Research.** Dispatch the built-in `Explore` agent (`subagent_type: "Explore"`, `model: "haiku"`) with specific questions: the exact file paths involved, the test framework and the command that runs tests here, import and naming conventions, whether a planned helper already exists. End its prompt with: "Do not modify files. Return ≤200 words: **Found** (`path:line` + one-line summary each), **Not found**, **Worth reading**." Then read the code the tasks build on yourself — the signatures your tests will call, the patterns to follow: the explorer locates, you judge, and the executors only know what you write. For anything broader, dispatch another focused `Explore` (independent questions in parallel, in one message).
3. **Close the gaps.** For decisions the plan needs and neither the brainstorm nor the code settles (error-handling style, file layout, breaking-change policy), ask with one `AskUserQuestion` call — options for discrete choices, free text for names and paths. Do not invent an answer, and do not ask what the code already answers.
4. **Write** `.claude/plans/YYYY-MM-DD-<slug>.md` from the template below — today's date, and the brainstorm's slug, which names the task through the rest of the pipeline (without a brainstorm: 3-5 words from the feature, lowercase kebab-case). If that file already exists, read it before writing: replace it only when it is an earlier draft of this same plan and none of its tasks has been executed. Otherwise keep it and write this plan under the slug `<slug>-2` — `.claude/` is rarely committed, so an overwritten file is lost.
5. **Re-read it as the executor would**, with nothing but the file: every path exists or is created by an earlier task, every command runs as written, every test can fail before its implementation, no "TODO" or "TBD" anywhere. Fix what does not hold; if you cannot fill a section, go back to step 3 rather than making something up.

## Task design

- One task = one behaviour, one failing test, one commit. The suite is green after every task, so the run can stop anywhere and the history stays bisectable.
- Order tasks by dependency. A task relies only on the tasks before it, and its Red test must not already pass because of them.
- Be exact: real paths, the test code itself (when long, every case with its inputs and expected result), the commands as they run in this repository, the commit subject.
- Tests assert observable behaviour through the public interface and use real collaborators; mock only slow or external boundaries (network, clock, third-party APIs).
- Documentation and configuration that belong to a behaviour go in that behaviour's task.
- Aim for 3-7 tasks. Past 10, the feature is too large for one branch — say so and propose a split.

## Plan template

````markdown
# Plan: <feature>

**Date:** YYYY-MM-DD
**Slug:** <slug>
**Brainstorm:** .claude/plans/<date>-<slug>.brainstorm.md
**Goal:** <one sentence>

## Files

- Create: `path/to/new.ext`
- Modify: `path/to/existing.ext`

## Out of scope

- <bullet>

## Tasks

### Task 1: <short title>

**Touches:** `path/a.ext`, `path/b.test.ext`

- [ ] **Red:** write failing test in `path/b.test.ext`:
  ```<lang>
  <test code>
  ```
  Run: `<exact command>` → expect fail with message containing `<substring>`.
- [ ] **Green:** implement minimum in `path/a.ext` to pass the test.
  Run: `<exact command>` → expect pass.
- [ ] **Verify:** run full relevant suite: `<command>` → all green.
- [ ] **Commit:** `<type>(<scope>): <imperative description>`

### Task 2: ...

(same structure)

## Done criteria

- All task checkboxes ticked
- Full test suite green
- No stray debug prints / commented code
- Work ready for `/nedflow:review <base> <slug>`
````

## Commit subjects

`type(scope): description` — imperative, lowercase start, no trailing period. Types: `feat|fix|docs|style|refactor|perf|test|chore|build|ci|revert`, the list the `nedflow-commit-check` hook enforces. Detail bullets, if any, go after a blank line. No `Co-Authored-By`.

## Exit

Print the plan path and the task list (one line each), then the next command: `/nedflow:tdd <slug>`. The user starts that phase; do not offer to run it.
