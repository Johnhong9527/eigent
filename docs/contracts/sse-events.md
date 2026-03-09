# SSE 事件契约

所有 SSE 消息以 `data: { step, data }\n\n` 发送：

```json
{"step": "message|progress|error|done", "data": {"...": "..."}}
```

## 常见事件
- `started`：任务开始，包含 taskId、startTime
- `message`：模型/agent 输出片段 `{ role, content, agent?, ts }`
- `progress`：进度/阶段 `{ stage, percent, ts }`
- `file`：文件生成/更新 `{ path, size, kind }`
- `error`：错误 `{ code, message, recoverable }`
- `done`：流结束 `{ summary?, tokens?, durationMs }`

## 错误与终止原因
- `timeout`：长时间无数据（由 `timeout_stream_wrapper` 触发清理）
- `cancelled`：客户端关闭或页面切换
- `stopped`：用户主动 `DELETE /chat/{id}`
