# Case execution and decision policy

```mermaid
flowchart TD
    A[Validate request and brief] --> B[Extract terms with source spans]
    B --> C[Read scoped records at cutoff]
    C --> D[Derive mature metrics and arm results]
    D --> E{Can creative affect eligibility?}
    E -->|Yes| F[Inspect served creative]
    E -->|No| G[Check eligibility and limits]
    F --> G
    G --> H[Compare feasible bookings including hold]
    H --> I[Inspect any remaining evidence for edits or tests]
    I --> J[Compute test feasibility and explain]
    J --> K[Validate claims and arithmetic]
    K -->|Valid| L[Commit case and evaluate independently]
    K -->|Repairable wording once| J
    K -->|Unresolved| M[Record failure and continue other cases]
```

## Tool selection

A single controller chooses from typed tools. Always load request, brief, scopes, deliveries, relevant reports and limits. Look up applicable completed comparisons even if the question omits the word test. Interpret free-text terms, including locked production rules and signed prices. Validate each extracted term against the original wording. Only linked asset IDs and bounded windows can be requested. A model may suggest an observation to retrieve. The controller checks permissions and deduplicates calls. No arbitrary SQL or open-ended planning loop.

## Calculations and optimization

1. Compute spend per qualifying event from compatible counts. For net value apply the signed unit contribution, incremental incentives and spend exactly once. Compare incremental value per dollar where appropriate. For confirmed counts report the measured event. Label projections separately and use the request's rounding rule. Test percentages by exact cross multiplication using the supplied inclusive operator.
2. Build candidate placements only for eligible client scopes. Apply creative rules, ad and scope ceilings, inventory and applicable request restrictions. Do not infer dollars from remaining units without a supported conversion. Check the secondary limit at the specified level, including any permitted portfolio pooling. A pending value cannot establish a pass.
3. Distinguish fixed bookings, indivisible alternatives, bundles and divisible allocations. Enumerate compatible small discrete sets including the empty choice. Exclude conflicts and duplicate spending. For independent divisible options with constant supported marginal returns, rank feasible rates and fill up to the most restrictive cap. For coupling or thresholds, compare feasible combinations or exact bounded search. Do not claim greedy optimality outside its assumptions. Flag unsupported objectives, ambiguous terms or exhausted search explicitly.
4. Compare options by the actual client objective and any specified tie rule. For equal outcomes prefer less unsupported exposure, then lower spend and stable IDs. Report cap-limited remainders and reasons. Do not spend on unsupported extrapolation.
5. Compare both arms, pooled only where justified. Attribute a specific change only if isolated. Otherwise discuss the full variants. Segment engagement can motivate a trial. Rollout depends on qualifying results. For a proposed change specify controls and a switch rule on both metrics. Compute both arm prices plus one-time fees against the rollout remainder and any testing allowance. Include delivery and reporting lag for a stated result deadline. Keep proposed costs outside today's allocation.

## Trace boundary

```mermaid
sequenceDiagram
    participant S as Case service
    participant R as Evidence tools
    participant M as Model adapter
    participant W as Run writer
    participant E as Evaluator
    S->>R: Request scoped evidence
    R-->>S: Visible sources and maturity
    opt Semantic interpretation or media needed
        S->>M: Bounded evidence and schema
        M-->>S: Candidate observations and usage
    end
    S->>S: Authorize placement and compute plan
    S->>W: Validated result, tool events and costs
    W->>E: Serialized plan and trace
    E->>R: Independent queries on release
    E-->>W: Verdict with reasons
```

Evaluation never edits the plan. A failed audit leads to investigation, correction in source and a new run.
