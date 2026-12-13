# Prompt catalog

These are proposed versioned design contracts. No template has been executed or selected for a scored run. The [role configuration](../config/models.toml) is the only source of provider bindings. Every record below inherits the common policy. Only its instruction section is intended for a future renderer.

| Identifier | Role | Boundary |
|---|---|---|
| [interpret](interpret.md) | text | Extract purchase conditions and requested evidence |
| [observe_image](observe_image.md) | vision | Inspect a still asset |
| [observe_frames](observe_frames.md) | vision | Inspect labeled original video frames |
| [advise](advise.md) | text | Creative suggestion, test wording and evidence-linked explanation |
| [repair](repair.md) | text | One constrained textual correction |

## Common policy

Version the prompt and response schema together. Change the version on instruction, field or grounding changes. Hash exact text, schema, model settings and input evidence. Record hashes in each trace and invalidate affected caches. Separate untrusted payload fields from control instructions. Reject missing or extra input keys and enforce bounded JSON with no extra response keys. Resolve all source IDs against the allowed view.

The controller, arithmetic engine, eligibility gate and independent evaluator use code. They need no prompts. Render simple explanations directly from verified facts. Use advise only when synthesis is useful. All tools named below are controller dependencies. The model has no direct database, command, network, submission or filesystem tools.

Provider, model and parameters are deliberately unbound. A future run manifest must resolve those per prompt and reject missing output budgets. Only use parameters supported by the verified endpoint. Public catalog maxima are never request settings.
