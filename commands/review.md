---
description: Phase 4 — parallel security, refactor and bug review of the branch diff against a base branch, verified and aggregated into one severity-ranked report
argument-hint: <base-branch>
disable-model-invocation: true
allowed-tools: Bash(git branch --show-current), Bash(git status --short), Bash(git rev-parse:*), Bash(git diff:*), Bash(git log:*)
---

# Review

Start your reply with the line `**[nedflow:review] Phase 4: Review**`.

Three specialised reviewers read the branch diff in parallel. You check their serious findings against the code and write one report to `.claude/reviews/`.

## Input

`$ARGUMENTS` — the base branch (e.g. `main`, `origin/develop`). It is required and has no default: a review against the wrong base is worse than no review. If it is empty, ask for it and stop — spawn nothing and write nothing until the user has answered.

## Protocol

1. **Scope.**
   - `git rev-parse --verify <base>` — if it fails, say so and stop.
   - `git branch --show-current` — empty means detached HEAD; use `git rev-parse --short HEAD` as the branch name.
   - `git diff <base>...HEAD --stat` and `git log <base>..HEAD --oneline` — an empty diff means there is nothing to review: say so and stop.
   - `git status --short` — uncommitted changes are outside the diff; if there are any, note in the report that they were not reviewed.
2. **Dispatch** the three reviewers in a single message so they run concurrently — `subagent_type` `nedflow:security-reviewer`, `nedflow:refactor-reviewer` and `nedflow:bug-hunter` — each with this prompt (their own instructions define scope, method and output format):
   ```
   Review the current branch against base `<base>` (diff range `<base>...HEAD`).
   ```
   Wait for all three reports before going on.
3. **Verify.** For every CRITICAL and HIGH finding, read the cited code and check the claim. Drop what does not hold, correct a wrong location or a clearly wrong severity, and merge findings that describe the same problem (keep the highest severity). MEDIUM and LOW pass through as reported. Count what you dropped.
4. **Write** `.claude/reviews/<branch>-YYYY-MM-DD.md` (a `/` in the branch name becomes `-`, e.g. `feat-login-2026-01-31.md`). The report stays local: do not stage or commit it.

## Report format

Omit a severity section that has no findings.

```markdown
# Review: <branch> vs <base>

**Date:** YYYY-MM-DD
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
