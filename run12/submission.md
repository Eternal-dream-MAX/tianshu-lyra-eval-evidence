### Harness name
Tianshu-Lyra

### Harness version
1.0.0-eval-tianqin

### Model
DeepSeek-V4.1-Flash-1214 (Runta provider model `deepseek-flash`)

### Public dashboard link
https://8082-439177d2-496a-495c-b257-37bf1bff8971.runta.dev/jobs/85612223-af72-47b3-90cd-78f268046e1d

### Harness logo (optional)
_No response_

### X account (optional)
_No response_

### Notes
- Dataset: `frontier-harness-eval/frontier-harness-eval-lite` v1.0.0, 25 tasks x 4 attempts = 100 trials, concurrency 4, reasoning effort max, max output tokens 131072.
- Result: 100/100 trials completed and scored, 99/100 passed, mean reward **0.99**. One graded failure on `chess-best-move` (missing tied best move `g2g4`). Three trial errors: `AgentTimeoutError` on `model-extraction-relu-logits` (2 trials) and `tune-mjcf` (1 trial), all still produced verifier-passing outputs with reward 1.0. No infrastructure errors.
- Evidence: all 100 trial result files are available in the public dashboard. 99/100 trials expose sanitized tool actions, outputs and token counts in the Agent tab (`agent_output.zip` contains `tool_actions.jsonl` with every `tool_use` action and `tool_result` output in order, plus `token_usage.json` with per-trial input, cached input, output tokens and request count computed from the trial cache log). Across the 99 available trials: 111,035,158 input tokens (108,609,780 cached), 3,010,788 output tokens, 2,544 requests. Prompts, system messages, model thinking, raw session state, credentials and internal paths were removed. One timed-out trial (`model-extraction-relu-logits__5W3RLSd`) has a note in its Agent tab because Runta failed to save agent outputs after the 900-second timeout; its verifier still passed with reward 1.0 and no placeholder data was fabricated.
- The harness includes a generic pre-delivery verification checklist; it is not task-specific and contains no answers or solution lookup. Web search/fetch tools are disabled.
