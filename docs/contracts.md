# Proposed API and wire contracts

These signatures define behavior for implementation. The starter files are empty. There is no network listener.

| Interface | Caller supplies | Returns or rejects |
|---|---|---|
| plan_case(request, services) | Validated CaseRequest and injected scoped tools | CaseResult containing plan, trace reference and warnings, or typed case failure |
| load_evidence(case_id, campaign_id, as_of) | IDs already bound to request | Evidence with visible sources, maturity and provenance. Reject mismatched keys |
| inspect_asset(ad_id, interval, focus) | Authorized linked media and optional original time bounds | Observations with source, exact reference and modality limitations |
| infer(role, payload, schema) | Permitted versioned role and bounded context | Validated result, returned model identity and provider usage, or classified failure |
| evaluate_case(request, plan, trace, sources) | Serialized decision plus independent read-only access | Verdict, check codes, reasons, source and step references |
| run_batch(manifest) | Explicit sample or scored mode and run identity | Ordered candidate, complete trace set and accounting. Publish root CSV only in scored mode |

Validate the 13 request columns in [marketing_requests.csv](../dataset/marketing_requests.csv). Preserve the full question. Require unique case ID, campaign, valid ISO dates, nonnegative budget, supported objective, success event, secondary metric, operator and typed limit. Keep optional value and incentive fields nullable. Bind any extracted extra terms to exact text spans. Flag contradictions instead of guessing new values.

## CSV boundary

```text
case_id,allocations_json,unallocated_budget_usd,decision_metrics_json,creative_recommendations_json,comparisons_json,evidence_refs_json,rationale
```

Use a CSV library with UTF-8, LF, correct escaping and compact single-line JSON arrays of objects. Reject duplicate keys, NaN, infinity, invalid types, negative allocations, duplicate placements and dangling references. Use [] when empty, JSON null for unknowns and numeric 0 for measured zero. Do not coerce booleans into amounts. Assert exact coverage against parsed input IDs, never a numeric sequence.

- Allocation holds ad_variant_id, scope.scope_id and allocation_usd. Use integer cents internally. Sum across shared limits and require the balance plus rollout to equal the request budget.
- Each material option carries primary and secondary name, value, unit and status. Include operator, limit and tri-state meets_limit on secondary. Keep underlying spend, counts, assumptions, forecast ranges and uncertainty where applicable.
- Creative advice specifies element, proposed_change, variant or null for new work, and exact reference when material. Comparisons hold string arrays for arms, varied and held_fixed. Analyzed results need recorded IDs and findings. Proposed designs need a null ID, decision_rule and applicable feasibility fields.
- Evidence pairs source_id with detail. Validate each claim against its source and the trace. The rationale must explain trade-offs, holdbacks and what would change the action. Use the [field guide](../dataset/output_json.md) for nested names.

A source-grounded no-buy has reasons and a reconciled balance. An execution failure has an error record and cannot become a no-buy row.
