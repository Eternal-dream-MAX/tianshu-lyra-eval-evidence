# Tianshu-Lyra · FrontierHarness evidence (sanitized)

Sanitized evaluation evidence for **Tianshu-Lyra 1.0.0-eval-tianqin** on **DeepSeek-V4.1-Flash-1214** over the public **FrontierHarness Lite** dataset.

This repository is private for now and will be made public later. It contains only sanitized results, tool actions/outputs and token usage. Prompts, model thinking, credentials and personal details are excluded.

## Contents

| Path | Run | Status | Result |
|---|---|---|---|
| [`run12/`](run12/) | 2026-12-24, 25 tasks × 4 attempts = 100 trials, concurrency 4 | complete | 99/100 passed, mean reward **0.99** |

### run12 at a glance

- Harness: `Tianshu-Lyra 1.0.0-eval-tianqin` (reasoning effort `max`, max output tokens 131072, no web tools)
- Model: `DeepSeek-V4.1-Flash-1214` (Runta provider alias `deepseek-flash`)
- Dataset: `frontier-harness-eval/frontier-harness-eval-lite` v1.0.0, 25 tasks × 4 attempts
- Result: 100/100 trials completed and scored, 99/100 passed, mean reward 0.99, 0 infrastructure errors
- Graded failure: `chess-best-move__yHEhZNc` — verifier requires both tied best moves (`e2e4`, `g2g4`); only `e2e4` was written
- Trial errors: 3 × `AgentTimeoutError` at 900 s (`model-extraction-relu-logits` ×2, `tune-mjcf` ×1); verifier still graded them and all three passed with reward 1.0
- Token usage (99 trials with collected logs): 111,035,158 input tokens (108,609,780 cached), 3,010,788 output tokens, 2,544 requests
- Window: 2026-12-24T10:43:26Z → 2026-12-24T15:02:10Z
- Public dashboard: https://8082-439177d2-496a-495c-b257-37bf1bff8971.runta.dev/jobs/85612223-af72-47b3-90cd-78f268046e1d
- Submission issue: https://github.com/frontier-harness-eval/arena/issues/112

## What is in each run folder

- `summary.json` — protocol, result summary, errors, token totals, evidence availability
- `trials.json` / `trials.csv` — per-trial results (100 rows): reward, duration, token counts, cache hit rate
- `tasks.json` / `tasks.csv` — per-task pass counts and mean duration (25 rows)
- `failures.json` / `failures.md` — graded failures and trial-error details
- `scoreboard.md` — per-task scoreboard
- `tool_actions/<trial>.jsonl` — sanitized `tool_use` actions and `tool_result` outputs in original order
- `token_usage/<trial>.json` — per-trial input/cached/output tokens and request count
- `manifest-sha256.json` — SHA-256 for every file in the folder
- `README.md` / `submission.md` — run-level notes and submission text

## Sanitization

Kept:

- Per-trial verdicts, rewards, timings, error types and token counts
- Tool call names and inputs; tool outputs (with secrets and personal details removed)
- Task names, dataset version and run configuration values

Removed:

- System/user prompts, instruction addenda and model thinking/reasoning text
- Raw session state, free-form assistant text, verifier internals
- API keys, bearer tokens, passwords, emails, usernames and host/IP addresses
- Internal filesystem paths and runtime-only storage locations

Known limitation for run12: one `AgentTimeoutError` trial (`model-extraction-relu-logits__5W3RLSd`) had no agent archive written by the platform after the hard timeout. Its `result.json` and verifier output are present and it scored 1.0; its `tool_actions` and `token_usage` files are intentionally absent and documented in `tool_actions/_MISSING.md` and `token_usage/_MISSING.md`. Nothing was fabricated or back-filled.

## Verify

```bash
cd run12
python - <<'PY'
import hashlib, json, pathlib
m = json.loads(pathlib.Path('manifest-sha256.json').read_text())
bad = [x['path'] for x in m if hashlib.sha256(pathlib.Path(x['path']).read_bytes()).hexdigest() != x['sha256']]
print('files:', len(m), 'mismatches:', len(bad), bad[:5])
PY
```
