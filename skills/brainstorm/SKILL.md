---
name: brainstorm
description: "Phase 1 of the nedflow pipeline — turn a feature idea into a design the user has chosen. Use when the user wants to brainstorm, explore options, compare approaches or think a design through before building a feature or behaviour change. Researches the codebase, proposes 2-3 approaches with trade-offs, lets the user pick, and records the outcome in .claude/plans/<date>-<slug>.brainstorm.md. Writes no code. Not for direct, already-specified implementation requests or bug fixes."
argument-hint: <feature idea>
---

# Brainstorm

Start your reply with the line `**[nedflow:brainstorm] Phase 1: Brainstorm**`.

Turn an idea into a design the user has explicitly chosen, and record it. This phase ends with a decision, not with code: do not write or scaffold implementation files, do not commit anything, and do not start planning in the same turn. Unexamined assumptions are cheapest to fix here, and the user starts the next phase themselves.

## Input

The idea: `$ARGUMENTS` — if that is empty, the user's latest request.

## Protocol

1. **Restate** the idea in one sentence, so a misunderstanding shows up before any work is done. Carry on without waiting for a confirmation; ask first only when the idea is too ambiguous to research.
2. **Research** whenever the idea touches existing code. Dispatch the built-in `Explore` agent (`subagent_type: "Explore"`, `model: "haiku"`) with specific questions — existing helpers, conventions, the files involved, possible conflicts — not "read the repo". End its prompt with: "Do not modify files. Return ≤200 words: **Found** (`path:line` + one-line summary each), **Not found** (what you searched for and did not find), **Worth reading** (related files you did not explore)." Work from its summary; in the main thread, at most 5 targeted reads to confirm a detail it points to. For anything broader, dispatch another focused `Explore` (independent questions in parallel, in one message).
3. **Propose 2-3 approaches** (up to 4 when they are truly distinct), your recommendation first. For each: a short name, how it works in 2-3 sentences, pros, cons, effort (S / M / L), risks.
4. **Let the user decide** in a single `AskUserQuestion` call. The first question picks the approach: single-select, one option per approach, label = approach name, description = one-line summary + effort. Add up to three more questions only for decisions that stay open whichever approach wins and that would change the design — scope (MVP / full / experiment), persistence, surface (CLI / web / both), priority (performance / DX / correctness). Skip what the code already answers. If `AskUserQuestion` is not available, ask in plain text and stop there.
5. **Write the brainstorm file** once the user has chosen. "Other" is a redirect, not a choice: rework the approaches and ask again.

## Design principles

- **YAGNI** — drop whatever the success criteria do not need.
- **Isolation** — units with one purpose and a clear interface, testable on their own.
- **Existing patterns first** — follow the structure the research found. Include cleanup only where it serves this goal.
- **Scope check** — an idea that spans several independent subsystems should be split first; say so and help decompose it before brainstorming one piece.

## Output file

- Slug: 3-5 words from the feature, lowercase kebab-case. It names the task for the rest of the pipeline — the plan and the review report are filed under it — so it has to be new: check with `Glob` (`.claude/plans/*-<slug>.*`), and if a file already uses it, choose a more specific slug. Nothing in `.claude/plans/` gets overwritten: the directory is rarely committed, so a replaced file is lost.
- Path: `.claude/plans/YYYY-MM-DD-<slug>.brainstorm.md`, with today's date.
- The file is local: never stage or commit it (`.claude/` is often gitignored).

```markdown
# Brainstorm: <feature>

**Date:** YYYY-MM-DD
**Slug:** <slug>

## Original idea

<the user's exact words>

## Research notes

- <finding, with path:line>

## Options considered

### Option A: <name>
- How: ...
- Pros: ...
- Cons: ...
- Effort: S|M|L
- Risks: ...

### Option B: <name>
...

## Chosen direction

**Option <X>** — <why, in 1-2 sentences>

## Decisions

- Q: ... → A: ...

## Success criteria

- <observable outcome that means the feature is done>

## Out of scope

- <bullet>
```

## Exit

Print the brainstorm file path and the next command: `/nedflow:plan <slug>`.
