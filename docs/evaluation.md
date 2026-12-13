# Independent evaluation and QA

Evaluate the run that produced the serialized CSV. Reopen the sources and independently select admissible records. Do not call the planner's ranking, filtering or metric implementations to decide whether they were correct. A passing schema alone cannot establish recommendation quality.

## Verdict design

For every scored ID, record pass, review or fail, reason codes, relevant step numbers and source IDs. Include checks performed, discrepancies and remediation in evaluation/evaluation.md. Fail proven violations. Use review for unresolved semantic judgments and disclose residual ambiguity. Never infer that every case passed from process exit status. A missing record prevents a complete run.

| Dimension | Independent test |
|---|---|
| Retrieval | Reconstruct the eligible scope set and available alternatives, compare against tool results and inclusion or exclusion reasons |
| Time | Reject invisible records, incorrect revisions and premature settlement. Verify adding a post-cutoff report leaves the decision unchanged |
| Evidence | Resolve every citation to the correct case, delivery and claim. Check required assertions also have citations. Test foreign but real IDs |
| Primary and secondary metrics | Recalculate from raw counts using rational arithmetic, compare against unrounded thresholds and declared display rounding. Reconcile units, windows, value adjustments and status |
| Allocation | Sum cents, enforce exclusivity, capacity and pooled limits. For small discrete sets enumerate feasible alternatives independently and flag dominated plans or unexplained abstention |
| Comparison and creative quality | Check arms, controls, attribution, test prices, result dates and switch conditions. Verify exact copy and frame references. Review visual or semantic claims whose truth cannot be established mechanically |
| Model output | Count first-pass schema success, unsupported facts, unnecessary calls, missing tasks, refusals and repair success. A second language model is unnecessary for arithmetic or structural checks |
| Run economics | Reconcile provider events and report, including retries, latency distribution and unresolved usage |

## Test program

1. **Unit and edge cases** — zero denominators, zero confirmed outcomes, null counts, threshold equality in both directions, differing windows, multiple report revisions, missing caps, fee once, overlapping options, partial inventory, net contribution already adjusted.
2. **Contract tests** — parse valid JSON arrays and reject duplicate fields, invalid enums, nonfinite values and unknown references. Round trip quotes, commas, Unicode, LF and exact headers. Assert prompt input keys match schemas.
3. **Integration** — read real sample brief through scope, ad, reports and media. Verify pooled arms use combined counts. Test an ineligible peer and an ad whose asset blocks rollout.
4. **Regression** — use all 37 worked plans as developmental references. Freeze a stratified subset before tuning and record which examples were inspected. They are public examples and cannot support a blind performance claim. Evaluate equivalent supported plans by invariants rather than matching prose. Investigate source/sample conflicts and document findings.
5. **Failure injection** — feed an instruction in ad copy, forged IDs, missing assets, malformed model responses, throttling, interrupted commits and stale checkpoints. Deliberately alter temporary test plans to show the evaluator catches errors.
6. **End to end** — run sample mode into an isolated directory, replay with frozen observations, then run the full release with manifests. Verify exact case IDs across parsed output, traces and verdicts. Report cold versus resumed timings. Never mutate release files or the scored output in tests.

Sample anchors include case_01 (two markets and a pending arm), case_12 (value per dollar), case_24 (blank versus zero), case_25 (inclusive floor), case_32 (attribution), case_34 (video) and case_636/637 (test feasibility). The 37 IDs are non-contiguous. Keep worked plans outside runtime retrieval, prompts, caches and scoring logic. Record sample disagreements instead of overriding evidence.
