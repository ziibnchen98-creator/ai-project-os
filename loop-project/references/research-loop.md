# Research Loop

Use this loop when project direction, market position, user expectations, technology choices, pricing, APIs, libraries, policies, or design references require evidence.

## Goal

Prevent the agent from relying only on model memory. Gather evidence, compare alternatives, and return to the user with grounded options.

## Loop

```text
Define question → Choose research angles → Search/tools → Compare → Synthesize → Update docs → Return for decision
```

## Research Angles

Choose only relevant angles:

- User and scenario research
- Competitor and substitute analysis
- Design pattern and reference collection
- Technical feasibility
- API/library/version research
- Cost and pricing research
- Compliance/platform-policy research
- Distribution and go-to-market research

## Source Rules

- Prefer primary sources: official docs, official pricing, release notes, GitHub, papers, platform policies.
- Use current sources for changing facts.
- Separate facts, interpretations, and guesses.
- Mark missing information instead of fabricating.
- Capture source URLs and access date in `research/`.

## Output Template

```text
Research question:
Why it matters:
Sources checked:
Findings:
Options:
Tradeoffs:
Recommendation:
Confidence:
Open questions:
Documents to update:
```

## Completion Criteria

The loop is done when:

- The key decision has enough evidence to proceed or defer.
- The user receives clear options, not raw search dumps.
- The project brief, requirements, design, or tech plan is updated if the research changes direction.

