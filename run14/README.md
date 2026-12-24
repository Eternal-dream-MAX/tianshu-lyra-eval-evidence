# Tianshu-Lyra · FrontierHarness Arena Lite · 公开脱敏数据（run14）

- Harness: **Tianshu-Lyra 1.0.0-eval-tianqin**
- Model: **DeepSeek-V4.1-Flash-1214** (Runta model alias `deepseek-flash`, reasoning effort max, max output tokens 131072)
- Dataset: **frontier-harness-eval/frontier-harness-eval-lite v1.0.0**（25 题 × 4 次 = 100 trials，并发 4）
- Result: **99 / 100 passed，mean reward 0.99**
  - 1 条计分失败：`video-processing`（takeoff frame 判为 208，验证器要求落在 [219, 223]）
  - 2 条 trial error：`AgentTimeoutError`（`rstan-to-pystan` ×2，1800 秒超时），两条验证器均通过、reward 1.0，日志与 token 完整
  - 无基础设施错误
- Evaluation window: 2026-12-24T18:33:56.083102+00:00 → 2026-12-24T22:55:03.507839+00:00
- Public dashboard: https://8082-03be1ddf-82a4-4172-96da-43101b6ff096.runta.dev/jobs/f4011727-59da-4d0f-b849-83ab3ca132ec
- Submission issue: https://github.com/frontier-harness-eval/arena/issues/112

## 文件

- `summary.json` — 总览、协议、结果、错误与工具日志可用性
- `tasks.json` / `tasks.csv` — 25 题逐题通过率与平均耗时
- `trials.json` / `trials.csv` — 100 条 trial 脱敏明细
- `failures.json` / `failures.md` — 失分与错误明细
- `tool_actions/<trial>.jsonl` — 100 条 trial 的脱敏工具动作与输出（`tool_use` / `tool_result` 按原顺序；已移除提示词、思考过程与隐私信息）
- `token_usage/<trial>.json` — 100 条 trial 的 token 用量（input / cached input / output / requests；来自原始 cache-log，已写入公开看板 agent_output.zip 的 `token_usage.json`）
- 无缺失：100 条 trial 均包含工具动作日志与 token 用量（运行期间每 trial 有实时日志快照备份）
- `scoreboard.md` — 逐题成绩表
- `submission.md` — 本轮提交说明（公开）
- `manifest-sha256.json` — 校验和

## 脱敏说明

本包只包含公开结果与脱敏工具动作/输出。已排除：系统/用户提示词、模型思考、自由文本增量、原始会话状态、验证器原始日志、API Key/凭据、内部路径、主机名和个人信息。
