# Document System

Use this document system to keep project memory durable and separable from deliverable code.

## Recommended Structure

```text
project/
  app/
  tests/
  docs/
    00-project-brief.md
    01-product-requirements.md
    02-design-requirements.md
    03-tech-plan.md
    04-test-plan.md
    05-acceptance.md
    06-change-log.md
    07-decisions.md
    08-work-logs/
  research/
  handoff/
```

## Asset Boundaries

- `app/`: deliverable product body. This is what may be shared with clients/users.
- `tests/`: verification artifacts that may optionally be shared.
- `docs/`: internal project memory and process documents.
- `research/`: evidence, source summaries, and references.
- `handoff/`: compact state summaries for new agents or new sessions.

## Global Project Brief

`docs/00-project-brief.md`:

```text
Project name:
One-paragraph summary:
Target users:
User problems:
Core scenarios:
MVP scope:
Out of scope:
Design direction:
Technical constraints:
Current stage:
Important decisions:
Current risks:
Next step:
```

## Product Requirements

`docs/01-product-requirements.md`:

```text
Goals:
User stories:
Functional requirements:
Non-functional requirements:
Acceptance criteria:
Open questions:
Priority:
MVP vs later:
```

## Work Log

`docs/08-work-logs/YYYY-MM-DD-role-task.md`:

```text
Role:
Task:
Inputs read:
Actions taken:
Outputs:
Verification:
Risks:
Next:
```

## Update Rules

- Read before doing work.
- Update after doing work.
- Keep brief documents concise.
- Put detailed evidence in `research/`, not in the global brief.
- Preserve history in change logs and decision records instead of silently rewriting context.

