# Evidence and storage

## Logical relationships

The links span separate files. Validate them explicitly. The ad limit joins the pair of scope and ad. A comparison arm can span multiple deliveries.

```mermaid
erDiagram
    BRIEF ||--o{ REQUEST : campaign_id
    REQUEST ||--o{ CASE_SCOPES : case_id
    CASE_SCOPES ||--o{ DELIVERY_REPORT : scope_id
    ADS ||--o{ DELIVERY_REPORT : ad_id
    CASE_SCOPES ||--o{ AD_LIMITS : scope_id
    ADS ||--o{ AD_LIMITS : ad_id
    DELIVERY_REPORT ||--o{ OUTCOME_REPORTS : delivery_id
    DELIVERY_REPORT ||--o{ SECONDARY_REPORTS : delivery_id
    DELIVERY_REPORT ||--o{ AB_TESTS : delivery_id
    DELIVERY_REPORT ||--o{ VIDEO_SEGMENT_METRICS : delivery_id
```

At 44cc3a7 the eight tables have 1,239 scopes, 221 ads (14 peer), 2,155 deliveries, 792 limits, 4,571 outcome rows, 2,193 secondary rows, 210 comparison memberships and 594 segment rows. There are 62 null outcome counts and 77 null secondary numerators. Eighty eligible scopes lack a numeric scope cap. Missing cap, zero room and unknown eligibility require distinct handling.

## Retrieval policy

1. Verify file, column, date, ID and reference integrity before inference. Resolve brief by its campaign identifier, never by marketing name. Use explicit column lists, fixed tables, SQLite URI mode=ro and query_only. Bind all values. Avoid attaching arbitrary paths. Group modest result sets by typed keys in memory, never expose unfiltered maps to prompts.
2. Start with the request's case scopes. Keep client and peer roles separate by ad_source. Filter delivery_date and each reported_on against the inclusive as_of date before joining facts, ranking revisions, caching scoped evidence or invoking a model. Test effective_on separately for the rollout under consideration. A future deadline does not authorize future evidence.
3. For each delivery, distinguish funnel from outcome and require the requested event, unit and measurement definition. For secondary reports match metric, cohort and window. Choose the latest compatible visible revision per logical observation. Preserve conflicts for review if equally dated rows disagree. Never sum revisions or join multiple one-to-many tables into an inflated spend total.
4. Determine maturity separately from visibility. Pending, partial_window, unavailable, projected and confirmed have different meanings. In the release, 2,116 of 2,193 secondary rows and 4,509 of 4,571 outcome-table rows have no settles_on date. A missing settlement date alone does not establish a pending value. Inspect the visible report, count and applicable window together. A later known settlement date may describe waiting time, never a future count. Zero denominators yield an undefined ratio. A confirmed zero count remains zero. Pool only compatible cohorts by adding numerators and denominators.
5. Check both arms by comparison_id, arm_id and delivery membership. Limit media observations to the linked asset and served interval. Keep original timestamps. Compare a peer only with compatible goal, audience and window. Do not let a peer enter the funded set.

## Storage lifecycle

| Location | Contents and handling |
|---|---|
| dataset/ | Read-only CSV, SQLite, briefs and media. Hash inputs into the run manifest |
| Memory | Per-case typed evidence, eligible options, calculations and unresolved issues |
| .runs/<run>/ | Manifest, atomically committed case results, normalized tool events, usage ledger, validated observation cache and temporary CSV. Separate sample and scored namespaces |
| output.csv | Published root file in scored input order. Regenerate from API after a fix |
| code/evaluation/ | Real evaluation and usage reports from the frozen run. Stage only the required scrubbed scored traces alongside the solution later |
| log.txt and development exports | Separate challenge history under operator control. Exclude from code distribution |

No additional database. Hash the release, source, settings, schemas, prompts and model identities for resume compatibility. A cached asset description is reusable only for the same bytes, time range, extraction method, prompt, schema and model settings. Join fresh case facts afterward. Never retrieve a prior case's conclusion as evidence.
