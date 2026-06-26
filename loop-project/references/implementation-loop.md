# Implementation Loop

Use this loop for building or modifying code after requirements and acceptance criteria are clear enough.

## Goal

Make the smallest safe change that satisfies the current task, then verify and record it.

## Loop

```text
Read docs → Inspect code → State plan → Implement surgical change → Run checks → Fix → Record → Reflect against project brief
```

## Before Coding

State:

```text
Documents read:
Relevant files:
Assumptions:
Ambiguities:
Task scope:
Explicit non-goals:
Verification plan:
```

If requirements are unclear, return to the requirement loop.

## Engineering Guardrails

- Do not add unrequested features.
- Do not refactor unrelated code.
- Do not change style or design unless the task requires it.
- Do not delete code just because it looks unused.
- Match existing project patterns.
- Prefer existing helpers, components, and conventions.
- Keep changes small enough to review and explain.
- Every changed line should connect to the current task.

## Verification

Use the project's existing test/build/lint/dev workflow when discoverable.

If no tests exist, use the best available checks:

- Build or typecheck
- Lint
- Unit or integration tests
- Manual UI walkthrough
- Screenshot or browser verification when relevant
- Focused reproduction for bug fixes

## Completion Output

```text
What changed:
Why it changed:
Files touched:
Checks run:
Check results:
Non-coder acceptance steps:
Risks:
Docs updated:
Next step:
```

## Completion Criteria

The loop is done when:

- The scoped task is implemented.
- Verification was run or the reason it could not run is stated.
- The user has concrete acceptance steps.
- The change log/work log is updated.
- The output still matches the global project brief.

