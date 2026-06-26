# AI Project OS

AI Project OS is a Codex skill package for non-coders and product owners who want to build software with AI agents without letting the project drift, bloat, or lose context.

It turns vague product ideas into a structured AI-assisted project workflow:

```text
Idea discussion
→ requirement discovery
→ external research
→ project brief
→ role-based documents
→ scoped implementation
→ QA and non-coder acceptance
→ change log and retrospective
→ next loop
```

The core idea is simple: do not treat AI coding as one prompt followed by one code dump. Treat it like a small AI project company with roles, documents, loops, verification, and memory.

## What This Is

AI Project OS is a master orchestration skill. It does not try to put every possible workflow into one giant prompt. Instead, it coordinates multiple Loop Engineering workflows and loads the smallest relevant reference for the current project stage.

```text
Master Skill
→ selects the current loop
→ reads the required project documents
→ calls relevant tools or external skills when needed
→ produces or updates durable documents
→ verifies the result
→ records what changed
```

It is designed for users who may not write code themselves but still need to control product direction, scope, quality, cost, and delivery.

## Why It Exists

Vibe coding is powerful, but it often fails in predictable ways:

- The AI starts coding before understanding the real requirement.
- Context disappears between conversations.
- Requirements change but documents do not.
- The AI overbuilds, redesigns, or refactors unrelated areas.
- The user cannot judge whether the result is actually correct.
- There is no clear record of what changed, why, or what to do next.
- Multiple AI agents act without shared project memory.

AI Project OS addresses these problems by making documents, roles, loops, and acceptance checks the center of the workflow.

## Who It Is For

Use this skill if you are:

- A non-technical founder building an MVP with AI.
- A product owner using Codex, Cursor, Claude Code, Kiro, or similar AI coding tools.
- A designer or operator who needs AI to build but wants stronger process control.
- A solo builder who wants to avoid messy, untraceable AI-generated code changes.
- Someone turning repeated AI project management habits into a reusable skill.

## Core Principles

### Documents Are Project Memory

The project should not depend only on chat history. Every important project state should be stored in documents:

- What the project is
- Who it serves
- What is in scope
- What is out of scope
- What decisions were made
- What changed
- What still needs to be verified

### Roles Are Responsibility Boundaries

AI roles are not decorative personas. Each role owns a different responsibility:

- Product Manager: requirements, MVP scope, user stories, acceptance criteria
- Researcher: external evidence, competitors, feasibility, risks
- Designer: UX, interaction, visual direction, design acceptance
- Engineer: scoped implementation and technical verification
- QA / Tester: pass/fail validation and reproduction steps
- Project Manager / Orchestrator: routing, progress, logs, risks, next steps
- Architecture / Code Hygiene Reviewer: structural sanity and complexity control

### Loop Engineering Beats One-Shot Coding

Each project phase is a loop:

```text
Read → Clarify → Research → Plan → Act → Verify → Record → Reflect → Next
```

The agent must read current documents before work and update documents after work.

### Non-Coder Acceptance Is Mandatory

Verification must be understandable to the user. It should answer:

- What page should I open?
- What should I click?
- What should I enter?
- What should happen?
- What would count as failure?
- Which old behavior should still work?

## Included Loop Engineering Workflows

The package includes one master skill and ten reference files.

### 1. Requirement Discovery Loop

Turns a vague idea into:

- Project goal
- Target users
- Core scenarios
- MVP scope
- Out-of-scope list
- User stories
- Acceptance criteria
- Open questions

File: `ai-project-os/references/requirement-loop.md`

### 2. Research Loop

Forces evidence-backed thinking when facts should not be guessed.

Use it for:

- Competitor research
- User research
- Technical feasibility
- API and library checks
- Pricing and cost research
- Design references
- Platform rules and policy checks

File: `ai-project-os/references/research-loop.md`

### 3. Design Loop

Keeps product experience and visual direction from drifting.

It records:

- Product personality
- UX flow
- Core screens
- Interaction rules
- Visual style
- Responsive behavior
- Do-not-change constraints
- Design acceptance criteria

File: `ai-project-os/references/design-loop.md`

### 4. Implementation Loop

Controls coding work through small, verifiable changes.

Before coding, the agent must state:

- Documents read
- Relevant files
- Assumptions
- Ambiguities
- Task scope
- Explicit non-goals
- Verification plan

File: `ai-project-os/references/implementation-loop.md`

### 5. QA And Non-Coder Acceptance Loop

Transforms technical verification into visible user checks.

It produces:

- Test scenarios
- Pass/fail status
- Reproduction steps
- Failure signs
- Manual acceptance instructions

File: `ai-project-os/references/qa-loop.md`

### 6. Change Log And Retrospective Loop

Preserves what happened and why.

It records:

- Role
- Task
- Documents read
- Files changed
- Reason for change
- Verification
- Known risks
- Next step

File: `ai-project-os/references/change-log-loop.md`

### 7. Cost, Time, And Risk Loop

Helps a non-coder understand likely project cost and uncertainty.

It estimates:

- Low-cost MVP
- Standard version
- Full version
- Feature complexity
- Cost drivers
- Unknowns
- Suggested scope cuts

File: `ai-project-os/references/cost-risk-loop.md`

### 8. Role System

Defines the responsibilities, inputs, outputs, and boundaries of each AI role.

File: `ai-project-os/references/role-system.md`

### 9. Document System

Defines the recommended project structure:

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

File: `ai-project-os/references/document-system.md`

### 10. Method Foundations

Explains the research basis behind the skill:

- Spec-driven development
- Multi-agent software company workflows
- Multi-agent research
- Acceptance criteria
- Decision records
- Estimation uncertainty

File: `ai-project-os/references/method-foundations.md`

## Repository Structure

```text
.
├── README.md
├── ai-project-os/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── requirement-loop.md
│       ├── research-loop.md
│       ├── design-loop.md
│       ├── implementation-loop.md
│       ├── qa-loop.md
│       ├── change-log-loop.md
│       ├── cost-risk-loop.md
│       ├── role-system.md
│       ├── document-system.md
│       └── method-foundations.md
└── VALIDATION.md
```

## How To Use

### Use From A Local Checkout

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
git clone https://github.com/<your-account>/ai-project-os.git
cp -R ai-project-os/ai-project-os ~/.codex/skills/
```

Restart Codex if needed so the skill list refreshes.

### Use In A Project

Ask Codex:

```text
Use the ai-project-os skill.
I have an idea for a product, but I do not code.
Do not start coding yet.
First run the requirement discovery loop and help me create the project brief, product requirements, MVP scope, non-goals, and acceptance criteria.
```

For an existing project:

```text
Use ai-project-os to organize this project.
First inspect the current project state, create or update the document system, then tell me which loop we should enter next.
```

For implementation:

```text
Use ai-project-os implementation loop.
Read the latest project brief, product requirements, design requirements, and acceptance checklist before changing code.
Make the smallest safe change, verify it, and update the change log.
```

For QA:

```text
Use ai-project-os QA loop.
I do not know if this feature is done.
Give me non-coder acceptance steps and identify pass/fail results.
```

## Example Workflow

```text
User:
I want to build a small web app that helps creators plan Xiaohongshu posts.

AI Project OS:
1. Routes to requirement discovery loop.
2. Asks product-manager-style questions.
3. Drafts project brief and MVP scope.
4. Routes uncertain market/design assumptions to research loop.
5. Returns with options and tradeoffs.
6. Updates product requirements.
7. Routes UI work to design loop.
8. Routes scoped feature tasks to implementation loop.
9. Routes completion checks to QA loop.
10. Updates change log and next-step handoff.
```

## Guardrails

Before implementation, the agent must state:

```text
Assumptions:
Ambiguities:
Tradeoffs:
This task will do:
This task will not do:
Documents read:
Verification plan:
```

After implementation, the agent must state:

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

The agent should stop and return to clarification or diagnosis when:

- Two consecutive attempts fail without a new hypothesis.
- Requirements and acceptance criteria conflict.
- The implementation requires unrelated architecture or design changes.
- The user goal changed but project documents were not updated.
- Current facts are needed but no research/tool check has been done.
- The agent cannot explain how the user can verify the result.

## Validation Status

This package has been locally validated.

Checks performed:

```text
Codex skill validator: passed
Placeholder scan: passed
Reference routing check: passed
Zip/package integrity check: passed
```

Validator result:

```text
Skill is valid!
```

See `VALIDATION.md` for the packaging validation notes.

## Research Basis

AI Project OS is inspired by and aligned with several broader software and AI-agent patterns:

- Kiro-style spec-driven development: requirements, design, and task documents before implementation.
- MetaGPT-style multi-agent software company: specialized roles, SOPs, and intermediate artifacts.
- BMAD-style agent workflows: structured phases and specialized agents.
- Anthropic-style multi-agent research: external tool use, parallel exploration, and synthesis.
- Acceptance criteria practice: clear, testable, outcome-oriented completion standards.
- Architecture Decision Records: preserving why important decisions were made.
- Software estimation uncertainty: early estimates should be ranges with confidence, not fake precision.

Useful references:

- Kiro Specs: https://kiro.dev/docs/specs/
- MetaGPT paper: https://arxiv.org/html/2308.00352v7
- Anthropic multi-agent research system: https://www.anthropic.com/engineering/multi-agent-research-system
- BMAD Method documentation: https://mintlify.wiki/bmad-code-org/BMAD-METHOD
- Martin Fowler on spec-driven development: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- Atlassian on acceptance criteria: https://www.atlassian.com/work-management/project-management/acceptance-criteria
- AWS ADR process: https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html

## Current Status

Version: v0.1

This is a packaged and validated local skill draft. It is ready for real-project trial use, but it should continue evolving based on actual failures, unclear moments, and repeated project patterns.

## Roadmap

Possible next improvements:

- Add project bootstrap templates.
- Add automatic document creation scripts.
- Add example projects.
- Add checklist-based QA templates.
- Add cost-estimation examples.
- Add installation script.
- Forward-test the skill with independent agents on realistic projects.
- Add a Chinese-first version of all reference docs if needed.

## License

No license has been selected yet. Add a license before treating this as an open-source project for external reuse.
