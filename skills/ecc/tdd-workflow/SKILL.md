---
name: tdd-workflow
description: Use this skill when writing new features, fixing bugs, or refactoring code. Enforces test-driven development with 80%+ coverage including unit, integration, and E2E tests.
argument-hint: <path/to/*.plan.md>
metadata:
  origin: ECC
---

# Test-Driven Development Workflow

This skill is the plan-driven wrapper around the red-green loop. It deliberately does not restate the loop or the policy:

- **How to run the loop** — what a good test is, where tests go, the anti-patterns: `tdd` skill.
- **Coverage threshold, required test types, AAA structure, naming**: `rules/common/testing.md`.

Read those two, then use this file for sequencing.

## Sequence

1. **Read the plan** named in `argument-hint`. If it does not exist, stop and ask for it — do not invent scope.
2. **Split the plan into cycles.** One cycle = one behaviour. A cycle that needs more than one test to describe is two cycles.
3. **For each cycle, run red-green-refactor** per the `tdd` skill:
   - RED — write the failing test, run it, confirm it fails *for the expected reason*.
   - GREEN — smallest change that passes, run the suite.
   - REFACTOR — clean up with the suite green.
4. **After the last cycle**, verify the coverage threshold from `rules/common/testing.md` and fill any gap that the plan required.

## Exit criteria

Before reporting the work done:

- [ ] Every behaviour in the plan has a test that would fail without the implementation
- [ ] The full suite passes, not just the new tests
- [ ] Coverage meets the threshold in `rules/common/testing.md`
- [ ] No test asserts on implementation details it does not own
- [ ] The plan is updated with anything discovered mid-cycle

## When the plan and reality disagree

Reality wins. Stop, report the divergence, and amend the plan before continuing. Do not silently narrow scope to make the suite green.
