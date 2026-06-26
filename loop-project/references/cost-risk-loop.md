# Cost, Time, And Risk Loop

Use this loop when the user asks how expensive, difficult, or time-consuming a project or feature may be.

## Goal

Give a non-coder a useful estimate range without pretending early estimates are precise.

## Loop

```text
Clarify scope → Split features → Estimate relative complexity → Identify unknowns → Give ranges → Suggest scope cuts
```

## Estimate Inputs

- MVP scope
- Feature list
- Design complexity
- Integration/API needs
- Data and auth needs
- Admin/back-office needs
- Deployment and maintenance needs
- Quality/security/compliance requirements
- Existing codebase maturity

## Output Template

```text
Scope assumption:
Low-cost MVP:
Standard version:
Full version:
Feature complexity table:
Largest cost drivers:
Largest unknowns:
Suggested cuts:
AI-assisted build effort:
Human outsourcing estimate range:
Confidence level:
What research would narrow the estimate:
```

## Complexity Table

Use simple buckets:

| Feature | Complexity | Risk | Notes |
|---|---|---|---|
| Feature name | Low / Medium / High | Low / Medium / High | Why |

## Estimation Rules

- Give ranges, not exact numbers.
- State assumptions plainly.
- Mention that early software estimates have high uncertainty.
- Separate product scope uncertainty from engineering uncertainty.
- Suggest a smaller MVP when the estimate is too wide.

## Completion Criteria

The loop is done when:

- The user understands the likely cost drivers.
- The MVP boundary is clearer.
- The estimate includes uncertainty and ways to reduce it.

