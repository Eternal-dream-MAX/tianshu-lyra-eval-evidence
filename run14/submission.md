### New run (run14) — complete logs for all 100 trials

- Public dashboard (new 100-trial job): https://8082-03be1ddf-82a4-4172-96da-43101b6ff096.runta.dev/jobs/f4011727-59da-4d0f-b849-83ab3ca132ec
- Harness / model / settings unchanged from the previous comment: Tianshu-Lyra 1.0.0-eval-tianqin, deepseek-flash = DeepSeek-V4.1-Flash-1214, defaultEffort `max`, thinking enabled, 25 tasks x 4 attempts = 100, concurrency 4, per-task agent timeouts (900 s where the task declares 900 s, 1800 s for rstan-to-pystan).
- Result: **100/100 completed and scored, 99/100 passed, mean reward 0.99**; 2 trial errors (`AgentTimeoutError` on `rstan-to-pystan__qS8Jpd2` and `rstan-to-pystan__rZZ43W7` at the task's 1800 s limit; verifier still graded both and both scored 1.0); no infrastructure errors.
- Graded failure: `video-processing__WVbbThu` — verifier failed `test_jump_analyzer_test_video`: takeoff frame 208 is not within the required inclusive range [219, 223]; reward 0.0.
- Evidence availability: all 100 `result.json` files and all 100 sanitized `agent/agent_output.zip` files return HTTP 200 (no missing logs this time).
  - Each `agent_output.zip` contains `tool_actions.jsonl` (every `tool_use` action and `tool_result` output in original order) and `token_usage.json` (input tokens, cached input tokens, output tokens, requests, cache hit rate) plus metadata. Prompts, model thinking, raw session state, credentials, internal paths and personal details are removed.
  - Token totals across all 100 trials: 105,326,272 input tokens (102,966,388 cached, 97.8%), 2,932,692 output tokens, 2,511 requests.
- Log saving on timeouts: in addition to the task harness, every trial's `/logs/tianshu` directory was snapshotted live from its task container about every 15-30 s while the trial ran, so partial logs are preserved even if the platform hard-timeouts. Both `AgentTimeoutError` trials have their full `agent_output.zip` available in the dashboard and their tool actions/token counts below.
