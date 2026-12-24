# 失分与错误明细

## 失分 trial（reward 0）

- `chess-best-move__yHEhZNc` — chess-best-move — reward **0.0** — 456.7s — Verifier assertion: move.txt contained only e2e4; expected both tied best moves ['e2e4', 'g2g4']

## Trial errors（验证仍通过，reward 1.0）

- `model-extraction-relu-logits__5W3RLSd` — model-extraction-relu-logits — `AgentTimeoutError` — reward **1.0** — 1725.9s — Agent execution timed out after 900.0 seconds (verifier still passed; reward 1.0; agent logs were not collected by Runta after the harness timeout)
- `model-extraction-relu-logits__fs5B8Ki` — model-extraction-relu-logits — `AgentTimeoutError` — reward **1.0** — 1212.5s — Agent execution timed out after 900.0 seconds (verifier still passed; reward 1.0)
- `tune-mjcf__ii8qTJ5` — tune-mjcf — `AgentTimeoutError` — reward **1.0** — 1229.7s — Agent execution timed out after 900.0 seconds (verifier still passed; reward 1.0)
