# Change Log And Retrospective Loop

Use this loop after each task, when diagnosing drift, or when handing a project to another agent.

## Goal

Preserve project memory: what changed, why, who/which role did it, what was verified, what remains risky, and what should happen next.

## Loop

```text
Collect changes → Summarize reason → Link to requirement → Record verification → Note risks → Update next steps
```

## Change Log Entry

```text
Date:
Role:
Task:
Documents read:
Files/documents changed:
Why changed:
Requirement link:
Verification:
User acceptance steps:
Known risks:
Unresolved questions:
Next step:
```

## Decision Record Entry

Use for important product, design, technical, or scope decisions.

```text
Decision:
Status: Proposed / Accepted / Superseded
Context:
Options considered:
Chosen option:
Why:
Consequences:
Supersedes / superseded by:
```

Do not rewrite accepted historical decisions. If the decision changes, create a new entry that supersedes the old one.

## Handoff Snapshot

```text
Current project state:
Recently completed:
Currently broken or risky:
Current docs:
Next recommended action:
Do not touch:
Key decisions:
How to verify current build:
```

## Completion Criteria

The loop is done when:

- A future agent can understand the project state without relying on chat history.
- Changes are traceable to requirements.
- Open risks and next steps are explicit.

