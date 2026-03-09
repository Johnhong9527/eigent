# REST 契约（核心）

## POST /chat  开始任务（SSE）
请求体（简化）：
```json
{
  "task_id": "t-...",
  "project_id": "p-...",
  "question": "...",
  "email": "user@example.com",
  "model_platform": {"id":"openai", "apiHost":"..."},
  "model_type": "gpt-4o-mini",
  "api_key": "sk-...",
  "env_path": "~/.env",
  "browser_port": 9222
}
```
响应：`text/event-stream`（见 SSE 契约）。

## POST /chat/{id}  Improve 继续对话
请求体：
```json
{ "question": "...", "task_id": "(可选 new id)", "attaches": [] }
```
语义：若原任务 `done`，会回到 `confirming` 并保留上下文。

## PUT /chat/{id}  Supplement 补充任务
请求体与 Improve 结构相同，用于在 `done` 后追加资源/信息。

## DELETE /chat/{id}  停止任务
语义：入队 `ActionStopData(Action.stop)`，触发 `stop_gracefully()` 并结束流。
