# Campaign agent progress

13 December 2026 · Planning review · [Roadmap](IMPLEMENTATION_PLAN.md) · [Decision register](decisions/README.md)

## Current state

| Phase | Status | Evidence or next step |
|---|---|---|
| 0. Planning | Design recorded for review | 13 proposed decisions, prompt contracts, disabled model profile, operating and evaluation plans |
| 1. First complete sample | Pending implementation approval | Start with one settled case and one delayed report, including independent evidence checks |
| 2. Decision engine | Pending | Exercise three objectives, both threshold directions and non-divisible purchases |
| 3. Semantic tools | Pending model qualification | Provider, permission to transmit relevant inputs, accessible models and spending limits unconfirmed |
| 4. QA and resilience | Pending | Run all 37 worked samples, negative controls and interrupted replay |
| 5. Scored execution | Pending | No generated rows, scored traces, verdicts or usage report |
| 6. Reproduction and submission | Pending separate authorization | No packaging, trace collection, transfer or final submission |

## Evidence from planning

- Rechecked the five governing repository documents and JSON guide. Local Git HEAD 44cc3a7. The statement and template use the newer header. Reviewed the official general scoring page and December schedule. MCP reported submission open with no uploads. See [requirements](docs/requirements.md).
- Parsed 500 unique scored IDs from 30 campaigns and 37 worked samples. Scored objectives comprise 418 cost per outcome, 52 net value and 30 confirmed-count cases. Ten require an inclusive lower bound. The remainder use an inclusive upper bound.
- Read the eight SQLite databases in read-only mode. Found repeated observation keys, multi-delivery comparison arms, incomplete counts and scope caps that can be null. Free text includes fixed bookings, mutually exclusive bundles and launch restrictions tied to an asset. See [data notes](docs/data.md).
- The public [model specification](docs/models.md) supports evaluating a text and frame candidate. No provider call, credential test, model comparison, speed estimate or cost measurement has occurred. Prompt versions are drafts.
- Document checks cover Markdown targets and fenced blocks, ADR and prompt fields, TOML role mapping, the CSV header and unchanged starter files. The initial pass flagged links to this pending progress file. Check all links again after each planning edit. Mermaid rendering is outside these structural checks.
- Started the append-only development log for this authorized planning turn. The earlier read-only inspection had no contemporaneous log by explicit instruction. Preserve its original session export when available and disclose the omission. No transcript was reconstructed.

## Known issues and operating limits

The earlier 15-hour schedule no longer fits the live window. Prioritize complete sample execution, measure run throughput early, and keep time for verification and the required interview. No deadline extension is assumed. No solution tests have run. The live API contract does not establish an HTTP requirement. No participant model account was inferred from Codex access.

### Regression finding from the supplied examples

In [case_03](dataset/sample_output.csv) the prose uses 4 late orders out of 23 for ad_08 in scope_115. The source row secondary-report_28 for delivery_25 has 4 out of 21, reported on 6 December before the 11 December cutoff. The sample metric 19.05% agrees with 4/21. At 6%, the maximum permitted late count for that cohort is one. Test that the evaluator catches the wrong denominator even when the final funding decision would be unchanged. Do not edit the release.

## How to update

Append a dated entry after each phase with the decision IDs, changed scope, commands and environment, case set and run identifier, checks passed and failed, observed costs and latency where applicable, fixes and retest evidence, remaining limitations and next action. Keep development history in log.txt and scored results in their required reports.

## 2026-12-13 planning checks

Read-only Python 3.13.2 checks passed for 90 local links across 33 Markdown files, six diagram fences, all 13 ADRs, five prompt records and their TOML mappings, the release CSV header and the empty starter files. Git confirmed root artifacts and log.txt are ignored by project rules despite a warning about the inaccessible global ignore file. No application or inference tests ran.
