# QA And Non-Coder Acceptance Loop

Use this loop when the user needs to know whether the result works, when a bug is reported, or before declaring a task complete.

## Goal

Convert technical correctness into visible, user-checkable evidence.

## Loop

```text
Read acceptance → Reproduce/check → Compare expected vs actual → Record result → Route fix or approve
```

## QA Inputs

- `docs/05-acceptance.md`
- Current task requirements
- Recent change log
- Bug report or user observation
- App URL, screenshots, logs, or files if available

## Non-Coder Acceptance Template

```text
Scenario:
Starting point:
Steps:
Expected result:
Failure signs:
Old behavior to re-check:
Mobile/responsive check:
Data persistence check:
Error/empty/loading state check:
Pass/fail:
Notes:
```

## Bug Report Template

```text
Observed behavior:
Expected behavior:
Steps to reproduce:
Environment:
Recent related changes:
Suspected area:
Evidence:
Severity:
Recommended next loop:
```

## Completion Criteria

The loop is done when:

- Each acceptance item has pass/fail status.
- Failures include reproduction steps.
- Passed work has user-understandable proof.
- Failed work is routed to implementation with a precise problem statement.

