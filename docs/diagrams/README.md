# PlantUML 流程图说明

> 注：本仓库仅保留 SVG 渲染产物（推荐）。若需 PNG，请本地使用 PlantUML 另行导出。


- 目录内包含按功能拆分的 `.puml` 文件，可用 VS Code PlantUML 扩展或 PlantUML CLI 渲染。
- CLI 示例：

```bash
# 需要 Java 与 plantuml.jar
plantuml docs/diagrams/*.puml
```

## 文件列表

- `startup_backend.puml` 应用启动与后端初始化
- `chat_sse.puml` 开始聊天与 SSE 流（活动图）
- `seq_startup_ready.puml` 启动与后端就绪（序列图）
- `seq_chat_sse.puml` 开始聊天与 SSE（序列图）
- `seq_improve_flow.puml` Improve 继续对话（序列图）
- `seq_stop_flow.puml` 停止任务（序列图）
- `tasklock_state.puml` 任务锁状态机
- `sse_state.puml` SSE 连接状态机
- `runtime_components.puml` 运行时组件图
- `packaging_and_runtime.puml` 打包与运行（部署图）

- `failure_flows.puml` 失败模式与恢复流程
