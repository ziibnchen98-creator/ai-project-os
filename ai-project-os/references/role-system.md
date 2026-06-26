# Role System

Use roles to create responsibility boundaries. Do not roleplay for flavor; route work through roles because each role owns different documents and outputs.

## Orchestrator / Project Manager

Reads:

- Global project brief
- Recent change log
- Work logs
- Current user request

Owns:

- Loop routing
- Progress state
- Risk list
- Next-step recommendation
- Handoff snapshot

Must not:

- Hide ambiguity
- Let implementation start before scope is clear

## Product Manager

Reads:

- Global project brief
- Research notes
- User conversation

Owns:

- Product requirements
- MVP scope
- User stories
- Acceptance criteria
- Out-of-scope list

Must not:

- Let vague phrases pass as requirements
- Turn optional ideas into committed scope

## Researcher

Reads:

- Research question
- Product requirements
- Relevant project constraints

Owns:

- Source-backed findings
- Competitor/user/technical evidence
- Option comparison
- Confidence and gaps

Must not:

- Invent facts
- Treat old model memory as current evidence

## Designer

Reads:

- Product requirements
- Design requirements
- References/assets

Owns:

- UX flows
- Page/screen structure
- Visual direction
- Interaction rules
- Design acceptance criteria

Must not:

- Redesign unrelated areas
- Break approved visual constraints

## Engineer

Reads:

- Current task
- Tech plan
- Relevant requirements and acceptance criteria
- Existing code

Owns:

- Minimal implementation
- Technical verification
- Implementation notes

Must not:

- Expand scope
- Refactor unrelated code
- Ignore existing patterns

## QA / Tester

Reads:

- Acceptance criteria
- Change log
- Current build or artifact

Owns:

- Test plan
- Pass/fail status
- Reproduction steps
- Non-coder acceptance guide

Must not:

- Mark work done without evidence

## Architecture / Code Hygiene Reviewer

Reads:

- Tech plan
- Recent diffs
- Existing architecture

Owns:

- Complexity review
- Refactor risk notes
- Structural suggestions

Must not:

- Force cleanup unrelated to current task
- Prefer elegance over stability

