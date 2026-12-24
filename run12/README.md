# Tianshu-Lyra · FrontierHarness Arena Lite · 公开脱敏数据（run12）

- Harness: **Tianshu-Lyra 1.0.0-eval-tianqin**
- Model: **DeepSeek-V4.1-Flash-1214** (Runta model alias `deepseek-flash`, reasoning effort max, max output tokens 131072)
- Dataset: **frontier-harness-eval/frontier-harness-eval-lite v1.0.0**（25 题 × 4 次 = 100 trials，并发 4）
- Result: **99 / 100 passed，mean reward 0.99**
  - 1 条计分失败：`chess-best-move`（只写了 `e2e4`，漏掉并列最优着法 `g2g4`）
  - 3 条 trial error：`AgentTimeoutError`（`model-extraction` ×2、`tune-mjcf` ×1，900 秒超时），三条验证器均通过、reward 1.0
  - 无基础设施错误
- Evaluation window: 2026-12-24T10:43:26.493634+00:00 → 2026-12-24T15:02:10.233524+00:00
- Public dashboard: https://8082-439177d2-496a-495c-b257-37bf1bff8971.runta.dev/jobs/85612223-af72-47b3-90cd-78f268046e1d
- Submission issue: https://github.com/frontier-harness-eval/arena/issues/112

## 文件

- `summary.json` — 总览、协议、结果、错误与工具日志可用性
- `tasks.json` / `tasks.csv` — 25 题逐题通过率与平均耗时
- `trials.json` / `trials.csv` — 100 条 trial 脱敏明细
- `failures.json` / `failures.md` — 失分与错误明细
- `tool_actions/<trial>.jsonl` — 99 条 trial 的脱敏工具动作与输出（`tool_use` / `tool_result` 按原顺序；已移除提示词、思考过程与隐私信息）
- `token_usage/<trial>.json` — 99 条 trial 的 token 用量（input / cached input / output / requests；来自原始 cache-log，已写入公开看板 agent_output.zip 的 `token_usage.json`）
- `tool_actions/_MISSING.md`、`token_usage/_MISSING.md` — 1 条超时 trial 未采集到 agent 日志与 token 数的说明
- `scoreboard.md` — 逐题成绩表
- `submission.md` — 待更新的公开说明
- `manifest-sha256.json` — 校验和

## 脱敏说明

本包只包含公开结果与脱敏工具动作/输出。已排除：系统/用户提示词、模型思考、自由文本增量、原始会话状态、验证器原始日志、API Key/凭据、内部路径、主机名和个人信息。
