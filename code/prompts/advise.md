# advise · Explain verified decisions and design relevant follow-ups

| Metadata | Value |
|---|---|
| Identifier | advise |
| Version | 0.1.0 draft |
| Purpose | Explain verified decisions and design relevant follow-ups |
| Input variables | question, approved_plan, fact_table, observations, comparison_facts, required_tasks |
| Expected output schema | `{claims:[{text, source_ids:[string]}], edits:[{element, change, reference, source_ids:[string]}], proposed_tests:[{arms:[string], varied:[string], held_fixed:[string], decision_rule}], uncertainties:[string]}` |
| Provider and model used | None. Requires a qualified [text binding](../config/models.toml) |
| Reasoning effort | Unset, omit until verified |
| Temperature | Unset, omit until verified |
| Output token limit | Unset, must be bounded before activation |
| Required tools | Validated case facts, comparison calculator and approved observations |
| Validation rules | Verify every claim, source and number. Reject changed allocations, unverified causal claims and absent requested tasks. Compute costs and timing in code. |
| Selection rationale | Structured synthesis can connect a client question to specific creative observations. |
| Known limitations | A well-formed response may still misattribute a result or omit an important qualification. |

## Instruction

Explain why the verified plan serves the goal and protects the secondary metric. Distinguish measured outcomes from projections. Attribute an isolated effect only when controls support it. If requested, suggest an actionable creative and test one change with both metric conditions. Return only supported claims and explicit uncertainty.

Apply the [common validation policy](README.md).
