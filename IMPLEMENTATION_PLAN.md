# Campaign agent implementation plan

13 December 2026 · Design for review · [Progress and open questions](PROGRESS.md)

Deliver one independently checked plan for each of 500 separate requests across 30 campaigns. For each, tell the buyer what to fund today, what to leave unspent, why, and what evidence could change that decision. No ad buying or external submission capability belongs in the program.

## Review of the earlier plan

- Keep one Python agent, typed tools, explicit provenance, deterministic accounting and a separate evaluator. Start with a complete sample through both entry points. Building the evaluator only after the generator would leave shared mistakes undiscovered.
- Inspect placement-critical creative **before** authorizing a booking. A locked image with the wrong address can disqualify otherwise strong performance. Inspect optional follow-up ideas separately.
- Recognize the purchase terms before optimizing. A fixed reservation, a mutually exclusive bundle and divisible media have different feasible plans. Keep the request text alongside the structured fields.
- Drop the proposed always-on API server and default numerical/dataframe dependencies. The published API requirement can be served by a documented callable Python interface. No HTTP contract appears in the checkout.
- The previous 15-hour estimate exceeds today's remaining window. At 07:40 Colombo time the live deadline was about 10h20 away. Use evidence from an early pilot to budget the remaining work. Preserve time for rerun, review, file transfer and the interview.

## Priorities

| Class | Practices | Why |
|---|---|---|
| Essential | Read-only scoped retrieval, cutoff before prompting, exact math, conditional media inspection, citations, tool trace, independent evaluation, per-call accounting, reproducible output, safe recovery and authentic logs | Direct contract obligations or controls against consequential errors |
| Beneficial if measured | Validated observation reuse, a second candidate model, limited I/O parallelism, richer video sampling, deeper scenario search | Adopt only when coverage, measured accuracy, cost or deadline warrants it |
| Outside this build | Web service, accounts, vector search, RAG framework, multi-agent delegation, external database, queues, containers, dashboard infrastructure, auto-submission | One trusted local operator, keyed records and a finite batch |

## Layout and ownership

Existing starter paths are retained. The tree describes the intended implementation. Only planning material, prompt specifications, configuration policy and log hygiene are in scope today.

```text
IMPLEMENTATION_PLAN.md     PROGRESS.md    decisions/    docs/
dataset/                   supplied, immutable
code/
  main.py                  CLI and dependency wiring
  README.md                future clean-run instructions and limitations
  requirements.txt         future pinned dependencies if used
  config/models.toml       runtime role bindings and capability policy
  prompts/                 versioned semantic task specifications
  agent/
    contracts.py           request, evidence, trace, plan and validation types
    service.py             single-case API and tool orchestration
    evidence.py            briefs, read-only SQLite and cutoff views
    media.py               asset checks and time-bounded observations
    model.py               one provider adapter and usage capture
    metrics.py             outcomes, windows and exact rates
    allocation.py          eligibility, objective and purchase strategies
    comparisons.py         completed arms and future feasibility
    run.py                 checkpoints, trace events and CSV publication
  evaluation/
    main.py                independent checker entry point
    checks.py              source reconstruction and plan audit
    evaluation.md          final verdicts
    usage_report.md        final run accounting
  tests/                   synthetic edge cases and sample checks
.runs/                     ignored local state, selected traces staged later
output.csv                 generated only by a complete API run
```

## Execution roadmap

Apply the same loop to every phase. Read the relevant acceptance rules, review ADRs, define testable examples, design the smallest change, implement, run automated checks, inspect real results, fix and retest, then record commands, evidence, residual risk and status in [PROGRESS.md](PROGRESS.md). No phase passes on a design assertion.

| Phase | Work and decisions | Acceptance evidence |
|---|---|---|
| 0. Planning | Reconcile instructions and inventory. Record ADRs 001–013 | Local document checks and explicit unresolved decisions |
| 1. First complete sample | Contracts, read-only views, one ordinary case and one pending case. Implement API, trace, writer and independent check together. ADRs 001–004, 008, 012 | Temporary sample CSV round trips. A future-row mutation has no effect. A corrupted citation fails |
| 2. Decision engine | Three objectives, both limit directions, caps, blocks, bundles, projections, test costs and timing. ADRs 006–007 | Boundary tests, tiny exhaustive allocation oracle, reconciled sample decisions and documented deviations |
| 3. Semantic tools | Confirm model access and spending authority before inference. Bind tested roles, inspect images and timed frames, interpret terms, produce grounded recommendations. ADRs 002, 005, 009–010 | Capability probes, injection and malformed-response tests, timestamp evidence and measured pilot. Feed time and cost estimates back into scheduling |
| 4. Evaluation and resilience | Exercise 37 examples, adversarial mutations, interruption and retry behavior. ADRs 008, 011–012 | Per-check results, no silent failure, resumed output equals uninterrupted output under fixed observations, usage reconciles |
| 5. Scored execution | Freeze versions, execute 500 requests, independently audit serialized output and traces | Exact IDs, complete citations and budget checks, 500 reasoned verdicts, full-run usage report. Fix source and rerun on defects |
| 6. Reproduction and handoff | Verify clean setup and explain trade-offs. ADR 013 | Reproduction evidence, interview notes, remaining risks. Only prepare artifacts when requested. Upload and final confirmation remain separate |

Before extending any feature, estimate remaining batch time from observed throughput including retries. If projected completion threatens review time, cut optional comparisons between models and tuning first. Never skip cases, evidence checks or required reports to gain time.

## Reading map

- [Requirements and scoring](docs/requirements.md) · [Architecture](docs/architecture.md) · [Decision register](decisions/README.md)
- [Data architecture](docs/data.md) · [API contracts](docs/contracts.md) · [Agent workflow](docs/workflow.md)
- [Model qualification](docs/models.md) · [Prompt catalog](code/prompts/README.md) · [Evaluation](docs/evaluation.md)
- [Security](docs/security.md) · [Monitoring](docs/monitoring.md) · [Recovery](docs/recovery.md) · [Deployment](docs/deployment.md)
