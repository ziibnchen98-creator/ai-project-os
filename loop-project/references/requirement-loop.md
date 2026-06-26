# Requirement Discovery Loop

Use this loop when the user has an idea but not a stable requirement.

## Goal

Turn vague intent into a project brief, product requirements, MVP boundary, open questions, and acceptance criteria.

## Loop

```text
Listen → Reflect → Ask → Expand → Research if needed → Draft → Confirm → Update docs
```

## Required Inputs

- User's raw idea
- Existing `docs/00-project-brief.md` if present
- Existing `docs/01-product-requirements.md` if present
- Recent decisions and change log if this is not a new project

## Questions To Ask

Ask only the most important questions first. Prefer 3-7 focused questions over a long questionnaire.

- What problem are we solving?
- Who is the target user?
- What does the user do before, during, and after using this?
- What is the first version that would already be useful?
- What should this explicitly not do?
- What similar products, pages, workflows, or references should we learn from?
- What would make the user say “this works”?
- What would count as a failure?
- Is this for personal use, internal use, client delivery, or public launch?

## Product Requirement Output

Write requirements in plain language:

```text
Project goal:
Target users:
Main scenarios:
User stories:
MVP scope:
Out of scope:
Functional requirements:
Non-functional requirements:
Acceptance criteria:
Open questions:
Risks:
Next recommended loop:
```

## User Story Format

Use:

```text
As a [user type],
I want to [do something],
so that [value/result].
```

## Acceptance Criteria Rules

Each criterion must be observable and testable. Avoid vague phrases like “looks good” or “works well”.

Use:

```text
Given [starting condition],
When [user action],
Then [observable result].
```

Also include failure cases:

```text
If [bad input/state],
Then [expected error or fallback].
```

## Completion Criteria

The loop is done when:

- The project goal can be explained in one paragraph.
- MVP and non-goals are explicit.
- The user can confirm or correct the requirement.
- Acceptance criteria are concrete enough for QA.
- Open questions are documented instead of guessed.

