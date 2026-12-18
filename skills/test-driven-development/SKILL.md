---
name: test-driven-development
description: Red-green-refactor discipline for implementing a feature, bug fix or behaviour change in code that has, or should have, automated tests. Use before writing implementation code. Not for documentation, configuration or throwaway prototypes.
---

# Test-driven development

Write the test first, watch it fail, then write the least code that makes it pass. A test you never saw fail proves nothing: it may assert on the wrong thing, or on nothing at all.

## The cycle

1. **Red** — write one test for one behaviour, through the public interface, named after that behaviour.
2. **Verify red** — run it. It must fail because the behaviour is missing: a failed assertion, or "not defined" / "module not found" for a unit that does not exist yet.
   - It fails because of the test itself (typo, wrong import path, syntax, fixture): fix the test until it fails for the right reason.
   - It passes: the behaviour already exists or the test asserts nothing useful. Fix the test; do not write code.
3. **Green** — make the smallest change that passes. No option, branch or abstraction the test does not force.
4. **Verify green** — the new test and the surrounding suite pass, with clean output. If another test broke, the code is wrong, not that test — unless changing that behaviour is the point of the task.
5. **Refactor** — only once green: remove duplication, fix names, extract helpers. Behaviour stays the same and the tests stay green.

Then the next behaviour. For a bug, the first test is the one that reproduces it; it stays in the suite afterwards.

## If the code came first

Do not bolt a test onto an implementation that already exists: it passes immediately, so you never learn whether it can fail, and it ends up describing what the code does rather than what it should do. Set the implementation aside (stash or revert it), write the test, watch it fail, then implement again from the test.

## What makes a test worth having

- It asserts observable behaviour — return values, state, output — not the route the code takes to get there.
- It uses real collaborators. Mock only what is slow, non-deterministic or external (network, clock, third-party API), and mock at that boundary.
- It covers one behaviour. An "and" in the test name means two tests.
- It covers the edges the behaviour implies: empty, boundary, error.
- When a test is hard to write, the design is talking: the unit does too much or is too coupled. Simplify the interface rather than the assertion.

Before adding a mock, a stub or a test helper, read [testing-anti-patterns.md](testing-anti-patterns.md).

## Before calling it done

- Every new behaviour has a test you watched fail for the right reason.
- The full relevant suite passes, with no new warnings or errors in the output.
- No production code exists only for the benefit of tests.

## Exceptions

Documentation, configuration, generated code and throwaway spikes do not need this cycle. For anything else you would like to exempt, ask the user rather than deciding alone.
