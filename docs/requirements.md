# Requirements and acceptance boundaries

The [problem](../problem_statement.md), [starter README](../README.md), [field definitions](../dataset/output_json.md), [agent instructions](../AGENTS.md), [submission contract](../SUBMISSION.md) and [trace instructions](../agent_trace_instructions.md) govern the checkout. At commit 44cc3a7 the current statement, worked answers and [template](../dataset/output.csv) agree. The MCP overview references ancestor 46c4f75 with four obsolete headers. Check against the current template byte-for-byte after normalizing the line ending. Recheck if the release changes.

## Functional requirements

| ID | Observable result | Verification |
|---|---|---|
| F1 | Every request has its own budget, campaign, audience, placement, success event and cutoff | Reject duplicate IDs, cross-case records, future publications and wrong measurement definitions |
| F2 | Explain primary outcome, protected metric, denominator, maturity and limit for material alternatives | Independently recompute from cited deliveries and reports, including rejected options |
| F3 | Spend only on eligible client placements under scope, ad, fulfillment and request terms | Check exact cents, applicable shared limits, overlaps and balance. State why any remainder is held |
| F4 | Ground creative advice and any launch requirement in linked media or copy | Verify exact text, location or original timestamp and relevant playback bounds. Verify audience and copy language separately |
| F5 | Analyze available comparisons and propose future tests where relevant | Both arms, controls, metric outcomes, attribution limits, switch rule, price and timing if supplied |
| F6 | Generate and evaluate the complete batch | 500 unique output records, one trace and reasoned verdict per case, one usage report from the same run |

## Non-functional requirements

- Integrity and safety. No writes under dataset, input-driven commands or secrets in artifacts. Unexpected tool failures cannot produce successful empty results.
- Explainability. Trace the origin of every decision-bearing claim from CSV to selected source and tool event. Preserve exclusions and uncertainty.
- Reproducibility. Stable ordering, exact arithmetic, pinned inputs and prompt versions. Distinguish replay from fresh inference and disclose variation.
- Efficiency. Measure latency, cost and throughput on the pilot. No competition token cap or numerical latency target was found in the reviewed requirements.
- Maintainability. Keep I/O at the boundaries and calculations independently testable. Prefer small functions and explicit types.

## Competition

The [December event](https://www.hackerrank.com/hackerrank-orchestrate-december26) and live MCP status agree on 13 Dec 2026, **12:30 UTC / 18:00 Colombo** for submission and **13:30 UTC / 19:00 Colombo** for the mandatory interview deadline. Allow time for the 30-minute interview after finalizing. The [challenge page](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working) and MCP govern live state.

The [general scoring guide](https://help.hackerrank.com/articles/3728112689-hackerrank-orchestrate?lang=en) gives 30% each for code, output and interview, plus 10% for development transcript. Edition-specific weights can vary. No separate December weights appeared in the live response. Work independently, use approved tools of your choice and retain genuine evidence of iteration. Prepare to explain one decision, one failure and one design trade-off from real runs.
