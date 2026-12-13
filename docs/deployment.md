# Local execution and reproduction

This is the intended launch contract. The starter entry points have no implementation yet.

1. Keep the kickoff data in dataset/ beside code/. A clean extraction of code.zip goes into an empty code/ directory with the same relative layout. Resolve inputs from the entry point. Document the tested Python and decoder versions, dependency installation and environment variable names in the future solution README. The inspected interpreter was Python 3.13.2.
2. Test in a fresh virtual environment, pin only runtime and test dependencies that are actually used, and verify the selected provider's capability and spend controls. Include prompts and config with the solution. No service startup, database migration or Docker requirement.
3. Preserve the starter command `python3 code/main.py` (Windows equivalent `python code/main.py`) for a full run through the Python API. Document a separate sample mode and the evaluator command `python code/evaluation/main.py`. Keep sample artifacts isolated. Ensure the final documented workflow regenerates the CSV and both reports from the same run.
4. Record release hash, code revision plus uncommitted source digest, prompt versions, dependency and decoder versions, effective model settings, sorting and rounding policy. Compare file hashes on deterministic replay. For live inference measure changed decisions and disclose variability. Verify that a clean run is independent of local caches.
5. Check the candidate and only then publish root output.csv. If incorrect, change source or writer and repeat the run. Never patch or post-process to improve answers.

## Later submission boundary

The live [December challenge](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working) showed three required slots of 52,428,800 bytes each on 13 December. Refresh before transfer. Follow [SUBMISSION.md](../SUBMISSION.md).

| File | Review when preparation is requested |
|---|---|
| code.zip | Stage solution contents directly at root, including prompts, config templates, source, dependency declarations, solution README, scrubbed scored traces, evaluation/evaluation.md and evaluation/usage_report.md. Exclude release data, local state, credentials, caches, nested archives and installed dependencies. Extract and reproduce |
| output.csv | Match parsed IDs, template header, field rules and the run manifest |
| chat_transcript.zip | Two root files, log.txt and agent-trace.zip. Include genuine relevant finished sessions from planning onward. Record missing history and redactions. Preserve originals and review staged copies |

A participant can use the browser or request MCP-assisted upload. Do not package on a planning request. Upload requires explicit authorization. Review the exact selected files and warnings and obtain fresh confirmation before irreversible finalization. Then complete the required voice interview. There is no separate later trace upload.
