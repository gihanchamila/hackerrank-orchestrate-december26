# Model qualification and experiments

**No runtime profile is active.** Codex using GPT-6 is the development assistant for this planning session. The runtime agent has no verified account access, selected model, fallback, measurements or billing evidence. MCP authorization concerns HackerRank only. No common provider key names were present in the inspected process environment. That does not rule out another deployment or local service.

[Central configuration](../code/config/models.toml) separates role bindings from the [prompt catalog](../code/prompts/README.md). A single adapter should implement typed inference for qualified roles. Keep orchestration in Python. Native function calling is optional. No automatic routing to another vendor.

## Candidate evidence

The [OpenAI GPT-5.4 mini specification](https://developers.openai.com/api/docs/models/gpt-5.4-mini) documents a snapshot supporting structured outputs, text and image input. It is worth testing because one binding could serve text and timed image observations. It does not process native video or audio. A frame sample cannot establish spoken words or unseen intervals. If audio is material, require separately verified evidence or flag the gap. Published context and output maxima, effort choices and text rates are catalog facts only. See the configuration for values. No temperature parameter is assumed.

## Activation and selection

1. Confirm provider, consent to send the relevant data, eligible project or local endpoint, spending limits for pilot and run, and any rate restrictions. Never ask for secrets in chat. Confirm account access separately from published availability.
2. Check current official capabilities and pricing for the exact endpoint, tier and snapshot. Probe minimal synthetic text, strict schema, applicable images and usage fields with authorization. Test each requested parameter separately. Omit unsupported temperature, effort and seed settings. Record any alias resolution. Reject unsupported capabilities.
3. For each bound role record provider, model revision, credential variable name only, context and output budgets, supported effort or temperature settings if used, deadlines, call ceilings, modalities, data policy and dated prices. Refuse incomplete enabled profiles. Budget space for schema, media, output and any reasoning tokens. Limit input to relevant rows first. Split evidence by compatible groups if necessary. Never silently truncate a binding condition.
4. Run the same fixed pilot with the deterministic baseline and one qualified candidate. A second candidate earns a trial only if available and a measured gap or cost trade-off warrants it. Freeze sample tasks, admissible evidence, frame selection, prompts, schema, validation, retry policy and cache state. Cover inclusive floor, net value, pending evidence, comparison attribution, visual cue and priced trial. Keep public worked answers outside inference. Repeat variable cases if authorized.
5. Compare paired tasks on correct terms and supported actions, limit violations, first-pass parse rate, evidence precision and coverage, median and p95 latency with sample size, calls, tokens, estimated cost and actual charges if available. Track pre-validation errors even if blocked. Do not rank models on tiny differences without replication. Prefer the least costly candidate meeting must-have quality and timing. Disqualify any path that releases hard violations. If none qualifies, leave the binding disabled and report the gap.
6. Record data hashes, per-case failures, exclusions, choice and uncertainty in [progress](../PROGRESS.md) and amend ADR-005. Pilot usage stays separate from scored-run accounting. No experiment has been executed.

Use measured calls, token mix, media charges and retry rates by request type to forecast the full run. Check worst-case authorized spend before dispatch. A provider outage is never permission to spend through a different provider.
