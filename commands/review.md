---
description: Phase 4 — parallel security, refactor and bug review of the branch diff against a base, verified and aggregated into one severity-ranked report
argument-hint: <base branch or commit> [task-slug]
disable-model-invocation: true
allowed-tools: Bash(git branch --show-current), Bash(git status --short), Bash(git rev-parse:*), Bash(git diff:*), Bash(git log:*)
---

# Review

Start your reply with the line `**[nedflow:review] Phase 4: Review**`.

Three specialised reviewers read the branch diff in parallel. You check their serious findings against the code and write one report to `.claude/reviews/`, named after the task under review.

## Input

`$ARGUMENTS` — the base: a branch (e.g. `main`, `origin/develop`) or the commit just before the work, optionally followed by the slug of the task under review. The base is required and has no default: a review against the wrong base is worse than no review. If it is missing, ask for it and stop — spawn nothing and write nothing until the user has answered.

## Protocol

1. **Scope.**
   - `git rev-parse --verify <base>` — if it fails, say so and stop.
   - `git branch --show-current` — empty means detached HEAD; use `git rev-parse --short HEAD` as the branch name.
   - **Diff range** — `<base>...HEAD`: what the branch changed since it left the base. Two cases need something else:
     - The repository's instructions (`CLAUDE.md`, `AGENTS.md`) ask for a two-dot comparison with this base, usually because it receives squash merges: three dots would bring back work that was already delivered. Use `<base>..HEAD`. Changes made only on the base then look like removals, so list its own commits with `git log HEAD..<base> --oneline`.
     - The range is empty because the work was committed on the base branch itself. If a plan matches the task, take the parent of its earliest commit as the base and say so. Otherwise show `git log --oneline -15`, ask which commit comes just before the work, and stop.
   - `git diff <range> --stat` and `git log <base>..HEAD --oneline` — if there is still no diff, there is nothing to review: say so and stop.
   - `git status --short` — uncommitted changes are outside the diff; if there are any, note in the report that they were not reviewed.
   - **Task slug** — the report is filed under the task, not the branch: a branch such as `dev` carries one task after another, and a name made of branch and date lets the second review of the day replace the first. Take the slug from `$ARGUMENTS`. Without one, use the plan in `.claude/plans/` whose `**Commit:**` subjects appear in the `git log` output above (the most recent plan if several match): its slug is its file name without the date and `.md`. With no matching plan, make one up from the commits: 3-5 words, lowercase kebab-case.
2. **Dispatch** the three reviewers in a single message so they run concurrently — `subagent_type` `nedflow:security-reviewer`, `nedflow:refactor-reviewer` and `nedflow:bug-hunter` — each with this prompt (their own instructions define scope, method and output format):
   ```
   Review the current branch against base `<base>`. Diff range: `<range>`.
   Commits only on the base, whose changes look like removals: <list, or "none">
   ```
   Wait for all three reports before going on.
3. **Verify.** For every CRITICAL and HIGH finding, read the cited code and check the claim. Drop what does not hold, correct a wrong location or a clearly wrong severity, and merge findings that describe the same problem (keep the highest severity). MEDIUM and LOW pass through as reported. Count what you dropped.
4. **Write** `.claude/reviews/YYYY-MM-DD-<slug>.md` — today's date and the task slug, e.g. `2026-01-31-login-rate-limit.md`. An existing report is never replaced: `.claude/` is rarely committed, so an overwritten file is lost. Check with `Glob` before writing, and if the name is taken — a second review of the same task that day — append `-2`, `-3`, … to it. The report stays local: do not stage or commit it.

## Report format

Omit a severity section that has no findings.

```markdown
# Review: <branch> vs <base>

**Date:** YYYY-MM-DD
**Range:** `<range>`
**Task:** <slug>
**Plan:** <path of the matching plan — otherwise omit this line>
**Commits:** <N>
**Files changed:** <N>
**Not reviewed:** <uncommitted changes, if any — otherwise omit this line>

## Summary

- CRITICAL: <count>
- HIGH: <count>
- MEDIUM: <count>
- LOW: <count>
- Dropped after verification: <count>

## CRITICAL

### Security
- <path>:<line> — <problem> → <fix>

### Bugs
- ...

## HIGH

...

## No findings

- <category>: clean
```

## Exit

Print the report path and the severity counts. With any CRITICAL or HIGH finding, list them in one line each and recommend fixing them before merge. Otherwise say the branch is clear to merge.
