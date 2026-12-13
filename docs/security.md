# Security and trust boundaries

| Risk | Control | Evidence to test |
|---|---|---|
| Prompt injection from copy, images, questions or reports | Mark input values as data. Accept business constraints only within the typed task. No instruction may change permissions, cutoff, tools or destination. Route tool requests through an allowlist | A malicious CTA cannot trigger a command or change spend |
| Cross-case or future disclosure | Bind IDs in the controller. Build the admissible view before model access. Restrict observations to validated assets | Foreign valid ID and later report rejected |
| SQL or path manipulation | Read-only connections, fixed statements and bound parameters. Resolve links, enforce containment under media and reject remote URLs, unexpected types and excessive input sizes | Traversal and disguised media fail closed |
| Secret disclosure | Obtain approved provider secrets from process environment only. Use separate provider project with limited access and spending controls where available. Never echo values, headers or signed URLs | Inject canary secrets in errors and check traces, reports and logs |
| Credential confusion | Leave MCP OAuth and account management with the coding client. No submission tool, token or MCP dependency in the runtime | Model cannot reach upload or finalize operations |
| Untrusted output | Strict types, size limits, finite numbers, source membership and claim validation. Reject active spreadsheet formulas in generated free text at generation time. Preserve valid evidence and never patch published CSV | Invalid payload cannot publish |
| Supply chain | Prefer the standard library. Pin required packages and recording tools, review advisories and test clean installation. Use local decoders with explicit arguments, no shell or network fetches | Record decoder version and test invalid media |

One operator runs a local command. An application login, JWT, public API gateway and roles inside the agent would add no protection here. Rely on host file permissions, a minimal process environment and a scoped provider credential. Confirm data-sharing terms before sending any media externally. Keep source IDs and facts needed for audit, redact unnecessary personal data, and exclude secrets even from diagnostic payloads.

Review genuine coding exports only during explicitly requested preparation. Redact staged copies and describe omissions. Do not collect unrelated sessions. Keep production of artifacts, transfer, and final confirmation separately authorized.
