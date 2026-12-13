# Run monitoring

Emit small structured events to the run directory and a progress line to the terminal. Every event carries run ID, mode, case ID when applicable, step and attempt, UTC timestamp, elapsed milliseconds, component, status and typed error code. Measure durations with a monotonic clock. Include source IDs, exclusions, checked constraints and observable outcomes. No hidden reasoning, credentials or raw image data.

## Operational signals

| Signal | How to act |
|---|---|
| Processed, committed, failed and reviewed cases by objective | Unique IDs, not attempt counts. Investigate stalled progress and missing groups |
| Cases per minute and p50/p95 tool, model and case latency | Estimate finish time using remaining work and measured throughput. Reserve audit and reproduction time |
| Rate limits, timeouts, schema errors, repairs and cache hits | Slow down on throttling. Pause affected model path on systemic errors. Compare cold and cached costs |
| Missing joins, null metrics, conflicts, pending windows, unsupported claims, holdback rate | Separate expected data gaps from failed retrieval. Investigate sudden changes by campaign |
| Audit failures by check, count and fraction of evaluated cases | Surface first examples with source references. Do not suppress failures by retrying the auditor |
| Provider usage and remaining authorized spend | Stop new calls before the approved ceiling. Treat unknown charges as unresolved |

## Cost ledger

Assign one unique attempt ID before every outbound call, including probes and repairs. Record role, provider, requested and returned model, prompt/schema hash, duration, completion state, usage categories, optional provider request ID and charge evidence. Keep experiment and full-run ledgers separate. Deduplicate resumed records by attempt ID. A locally reused observation has zero new calls. Disclose precomputation and its original cost, and include all model work attributable to the final run.

For each provider and model sum input and output tokens once. Separate provider-cached input from uncached input and avoid double-counting included reasoning tokens. Price each billable category at the documented tier and date. Include applicable media and other charges. Mark calculated dollars as estimates and compare to actual billing where available. Missing usage is unknown, never silently zero. Reconcile ambiguous calls before reporting totals.

The usage report includes provider, model, call count, input, output, total, tokens per request, estimated total USD and USD per request, with per-model and overall totals. Use 500 as the divisor only for the complete 500-request run. Keep any actual billing reconciliation distinct. On repeated deployments compare run summaries for regressions in quality, missing evidence, latency and unit cost before accepting a changed version.
