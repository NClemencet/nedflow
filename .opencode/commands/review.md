---
description: Phase 4 - parallel multi-angle review (security, refactor, bugs) of the diff vs a base, aggregated report with severity
agent: build
---

# Review

**Announce first:** start your response with the literal line `**[nedflow:review] Phase 4: Review**` so the user sees the command fired.

Spawn three review subagents in parallel. Aggregate findings by severity into `.claude/reviews/<date>-<slug>.md`, named after the task under review.

## Input

`$ARGUMENTS` - base (required): a branch, for example `main` or `origin/develop`, or the commit just before the work. Optionally followed by the task slug. No default for the base - user must specify.

If missing: ask the user once, then abort if still missing. Do not assume.

## Protocol

1. **Resolve scope**:
   - Current branch: `git rev-parse --abbrev-ref HEAD`
   - Diff range: `<base>...HEAD`, except:
     - `<base>..HEAD` when the repository's instructions (`AGENTS.md`, `CLAUDE.md`) ask for a two-dot comparison with this base (squash merges). Changes made only on the base then look like removals: list them with `git log HEAD..<base> --oneline`.
     - when the range is empty because the work was committed on the base branch itself: use the parent of the plan's earliest commit as the base, or ask which commit comes just before the work.
   - Verify base exists: `git rev-parse --verify <base>` - abort with message if it fails.
   - Task slug: the one given in `$ARGUMENTS`; otherwise the slug of the most recent plan in `.claude/plans/` whose `**Commit:**` subjects appear in `git log <base>..HEAD --oneline`; otherwise 3-5 words from the commits, lowercase kebab-case.
2. **Track progress:** call `todowrite` with three entries: `security review`, `refactor review`, `bug hunt`. All start `status: pending`.
3. **Mark all three `in_progress`** before dispatch.
4. **Spawn 3 subagents IN PARALLEL** via the `task` tool:
   - `security-reviewer`
   - `refactor-reviewer`
   - `bug-hunter`
   As each returns, update the matching todo entry -> `completed`.
5. **Each subagent receives this prompt shape**:
   ```
   Review the diff of the current branch vs base `<base>`.

   Commands to run:
   - git diff <range>
   - git diff <range> --stat
   - git log <base>..HEAD --oneline

   Commits only on the base (skip the removals they cause): <list, or "none">

   Focus: <security | refactor | bugs> only. Do NOT comment on other categories.

   For each finding, output exactly:
   - [<CRITICAL|HIGH|MEDIUM|LOW>] <path>:<line> - <one-line problem> -> <concrete fix>

   If none: output exactly `NO FINDINGS`.

   Return the raw finding list. No preamble.
   ```
6. **Collect results**. Merge into a single report, grouped by severity (CRITICAL -> HIGH -> MEDIUM -> LOW). Within each group, group by category (security / refactor / bugs).
7. **Write** `.claude/reviews/YYYY-MM-DD-<slug>.md` (today's date and the task slug, e.g. `2026-01-31-login-rate-limit.md`). Never overwrite an existing report: if the name is taken, append `-2`, `-3`, ... Create `.claude/reviews/` if absent.

## Report format

```markdown
# Review: <branch> vs <base>

**Date:** YYYY-MM-DD
**Task:** <slug>
**Commits:** <N> (`git log <base>..HEAD --oneline` output)
**Files changed:** <N>

## Summary

- CRITICAL: <count>
- HIGH: <count>
- MEDIUM: <count>
- LOW: <count>

## CRITICAL

### Security
- <path>:<line> - <problem> -> <fix>

### Bugs
- ...

## HIGH

...

## MEDIUM

...

## LOW

...

## No findings

- <category>: clean
```

## Exit

Print the report path. If any CRITICAL or HIGH, recommend user address before merge. If clean, recommend merge.
