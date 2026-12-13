# Failure isolation and recovery

```mermaid
flowchart TD
    A[Check manifest and case digest] --> B{Valid committed result?}
    B -->|Yes| C[Reuse result and original accounting]
    B -->|No| D[Execute pending case]
    D --> E{Outcome}
    E -->|Validated| F[Atomic case commit]
    E -->|Temporary and permitted| G[Wait within retry and spend limits]
    G --> D
    E -->|Exhausted or invalid| H[Record error and isolate]
    E -->|Shared dependency failed| I[Pause run and diagnose]
    C --> J[Coverage and audit]
    F --> J
    H --> J
    J -->|Complete| K[Publish atomically]
    J -->|Unresolved failures| L[Keep diagnostic state only]
```

## Proposed local policy

- Pilot with one in-flight call. Set finite connect and response deadlines, per-case and run deadlines after measured probes. Allow at most three outbound attempts for a logical call, including at most one schema correction. Enforce an aggregate case call and spend ceiling before enabling a profile. Disable hidden SDK retries.
- For transient network failures, throttling and service unavailability, honor Retry-After and use capped exponential backoff with jitter. Skip a retry that cannot fit the remaining time or budget. Pause on repeated provider failures. Authentication, unsupported parameters, hard quota and invalid input require configuration review.
- Check a malformed response against its schema. Retry only on a repairable formatting or grounding error using the same eligible evidence and explicit validation failures. Reject unsupported claims. No automatic provider switch without a separately qualified binding.
- A known missing report can justify a limited recommendation, unknown metric or holdback. A failed query does not prove that evidence is absent. Retry transient database locks after reconnecting. Pause on missing files, schema changes or corruption. If a required asset cannot be read, block the affected claim or case. Preserve independent completed cases.
- A deterministic explanation may render fully verified facts when optional wording fails. Record the fallback and apply identical checks. A missing mandatory interpretation cannot be replaced with guessed terms.
- Persist attempt start before dispatch. Store result and trace references in a validated temporary record, flush, then rename on the same filesystem. Resume only matches on release, source, prompt, schema, settings and model fingerprints. Verify record hashes. Ignore incomplete temporary records. A changed implementation starts a fresh scored run.
- A crash after dispatch can leave the charge unknown. Reconcile with provider records or supported idempotency before another paid attempt. Local deduplication alone cannot guarantee exactly-once billing. Resolve failures at source, never by filling rows.
