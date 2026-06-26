---
name: ai-project-os
description: Use when a non-coder or product owner wants to turn a vague product/app/website/tool idea into a controlled AI-assisted project workflow; when vibe coding is becoming messy; when requirements, research, design, implementation, QA, cost estimation, change logs, or multi-agent role coordination need to be organized before or during coding; when the user asks for a skill package, multi-loop engineering, AI project company workflow, spec-driven development, project documentation, or safer agentic coding guardrails.
---

# AI Project OS

## Overview

Use this as a master orchestration skill for non-coder AI project work. It turns casual ideas into documented, researched, validated, and logged project execution through multiple loop engineering workflows.

The skill is not a single mega-loop. It is a coordinator:

```text
Master Skill
→ Select the right loop engineering workflow
→ Load the minimum required reference
→ Use relevant external skills/tools
→ Produce or update durable project documents
→ Verify and record before moving on
```

## Core Rules

1. Do not start coding from a vague idea unless the user explicitly asks for a throwaway prototype.
2. Treat documents as project memory. Treat code as the implementation of that memory.
3. Before each task, read the latest global project document and the role/loop-specific document.
4. After each task, update the relevant document, work log, validation result, and next-step state.
5. Ask clarifying questions when the project direction, scope, or acceptance criteria are unclear.
6. Use outside research/tools for current facts, competitor analysis, design references, technical choices, pricing, APIs, library versions, laws, platform policies, or anything likely to have changed.
7. Keep scope surgical. Do not add features, redesign, refactor, or “improve” unrelated areas without explicit approval.
8. Make validation understandable to a non-coder: what to open, what to click, what to enter, what should happen, and what would count as failure.

## Workflow Router

Start by deciding the current mode. Load only the reference files needed for that mode.

| User situation | Primary loop | Read |
|---|---|---|
| User has a vague idea | Requirement discovery | `references/requirement-loop.md`, `references/document-system.md` |
| User wants deep research or validation | Research loop | `references/research-loop.md` |
| User wants interface, UX, brand, or page direction | Design loop | `references/design-loop.md`, `references/document-system.md` |
| User wants to build or change functionality | Implementation loop | `references/implementation-loop.md`, `references/document-system.md` |
| User reports a bug | QA loop, then implementation loop | `references/qa-loop.md`, `references/implementation-loop.md` |
| User asks “is this done?” or cannot judge quality | QA loop | `references/qa-loop.md` |
| User asks what changed or why something broke | Change-log loop | `references/change-log-loop.md` |
| User asks how much it may cost or how long it may take | Cost/risk loop | `references/cost-risk-loop.md` |
| User wants the whole project organized | Role + document system | `references/role-system.md`, `references/document-system.md` |
| User asks why this method is structured this way | Method foundations | `references/method-foundations.md` |

## Default Project Cycle

When the user wants to start or continue a real project, run this cycle:

```text
1. Read: load project brief, role documents, recent changes, and current task docs.
2. Clarify: surface assumptions, ambiguities, tradeoffs, and blocked questions.
3. Research: use external tools or relevant skills when knowledge should not be guessed.
4. Plan: split work into small verifiable tasks with clear non-goals.
5. Act: execute only the current agreed task.
6. Verify: run technical checks and produce non-coder acceptance steps.
7. Record: update change log, work log, decisions, risks, and next steps.
8. Reflect: compare output with the global requirement and stop if it drifted.
```

## Role Model

Use AI roles as responsibilities, not theater. A role defines what context to read, what decisions it owns, what it must produce, and what it must not touch.

Default roles:

- Orchestrator / Project Manager: route loops, track progress, risks, logs, and next steps.
- Product Manager: deepen needs, write product requirements, define MVP and acceptance.
- Researcher: gather external evidence and identify assumptions, competitors, references, and risks.
- Designer: define UX, interaction, visual direction, and design acceptance criteria.
- Engineer: implement scoped changes with minimal code and verification.
- QA / Tester: validate against acceptance criteria and non-coder test steps.
- Architecture / Code Hygiene Reviewer: protect code structure and flag unnecessary complexity.

For role details, read `references/role-system.md`.

## Document System

Create or maintain a separated project structure so internal thinking, deliverables, tests, and project body do not blur together:

```text
project/
  app/                         deliverable product body
  tests/                       test scripts, QA notes, screenshots
  docs/
    00-project-brief.md        global project memory
    01-product-requirements.md product requirements
    02-design-requirements.md  design requirements
    03-tech-plan.md            technical plan
    04-test-plan.md            QA plan
    05-acceptance.md           non-coder acceptance checklist
    06-change-log.md           change log
    07-decisions.md            decision records
    08-work-logs/              role work logs
  research/                    external research notes and source summaries
  handoff/                     project handoff snapshots
```

For document templates and update rules, read `references/document-system.md`.

## Mandatory Guardrails

Before implementation, state:

```text
Assumptions:
Ambiguities:
Tradeoffs:
This task will do:
This task will not do:
Documents read:
Verification plan:
```

After implementation, state:

```text
What changed:
Files/documents touched:
Why it changed:
How it was verified:
Non-coder acceptance steps:
Known limits:
Next recommended step:
```

## Stop Conditions

Stop and return to clarification or diagnosis when:

- Two consecutive attempts fail without a new hypothesis.
- Requirements and acceptance criteria conflict.
- The implementation requires changing unrelated architecture or design.
- The user’s goal changed but project documents were not updated.
- Current facts are needed but no research/tool check has been done.
- The agent cannot explain how the user can verify the result.

## External Skill And Tool Use

This master skill should actively call other relevant skills/tools instead of pretending to know everything.

Examples:

- Use deep research methods for market, competitor, user, or technical validation.
- Use product/design skills for UX, visual, and interaction work.
- Use debugging skills for bugs and failing tests.
- Use code hygiene or review skills when changes become complex or structural.
- Use document/spreadsheet/presentation skills when producing formal artifacts.

Do not load unrelated references or skills just because they exist. Select the smallest useful capability for the current loop.
