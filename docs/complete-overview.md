# Eigent 完整说明文档

> 本文面向工程师与维护者，概述项目定位、运行方式、关键模块与核心流程，并内嵌流程图（PlantUML 渲染的 PNG/SVG）。

- 版本：依据 package.json 当前为 `0.0.86`
- 代码结构：Electron + React (Vite) + FastAPI（Python 3.11）
- 主要功能域：多智能体工作流、SSE 对话流、依赖安装器（uv/bun/venv）、MCP 工具、CDP 浏览器池

## 1. 快速开始

- 预览（云后端）
  ```bash
  npm install
  npm run dev
  ```
- 本地后端依赖（可选）
  ```bash
  cd backend
  uv sync
  ```
- 构建/打包
  ```bash
  npm run build
  # 或按平台：build:mac / build:win / build:linux
  ```

## 2. 核心组件

- 前端/桌面
  - Electron 主进程：依赖安装、后端拉起、CDP 池、日志与更新通知
  - 渲染进程：React + Zustand；通过 `preload` 暴露的 `electronAPI` 调用主进程能力
- 后端（FastAPI）
  - 路由：health / chat / model / task / tool
  - 聊天：SSE 流式事件、任务锁与状态机、超时与清理
  - 可观测：OpenTelemetry 指标初始化
- 工具/生态
  - MCP 配置（`~/.eigent/mcp.json`）增删改
  - 依赖安装器：uv/bun、Python venv 与前端工具链
  - CDP 浏览器池：端口健康探测与自动回收

## 3. 核心流程图

### 3.A 序列图

#### 启动与后端就绪
![seq_startup_ready](./diagrams/seq_startup_ready.svg)


#### 开始聊天与 SSE
![seq_chat_sse](./diagrams/seq_chat_sse.svg)


#### Improve 继续对话
![seq_improve_flow](./diagrams/seq_improve_flow.svg)


#### 停止任务
![seq_stop_flow](./diagrams/seq_stop_flow.svg)


### 3.B 状态机/组件/部署

#### TaskLock 状态机
![tasklock_state](./diagrams/tasklock_state.svg)


#### SSE 连接状态机
![sse_state](./diagrams/sse_state.svg)


#### 运行时组件关系
![runtime_components](./diagrams/runtime_components.svg)


#### 打包与运行（部署）
![packaging_and_runtime](./diagrams/packaging_and_runtime.svg)


> 每个流程均提供 PNG 与 SVG 两种格式（SVG 适合放大查看）。

### 3.1 应用启动与后端初始化

![startup_backend](./diagrams/startup_backend.svg)


### 3.2 开始聊天与 SSE 流

![chat_sse](./diagrams/chat_sse.svg)


### 3.3 继续对话 / Improve（上下文保持）

![improve_chat](./diagrams/improve_chat.svg)


### 3.4 停止任务

![stop_task](./diagrams/stop_task.svg)


### 3.5 CDP 浏览器池（新增/心跳/回收/通知）

![cdp_pool](./diagrams/cdp_pool.svg)


### 3.6 依赖安装流程（版本更新/首次安装）

![deps_install](./diagrams/deps_install.svg)


### 3.7 MCP 服务器配置增删改

![mcp_config](./diagrams/mcp_config.svg)


## 4. 运行与配置要点

- Node 要求：18–22（推荐 20.x，与项目 `volta` 保持一致）
- Python 要求：3.11（后端 `pyproject.toml` 钉死 `>=3.11,<3.12`）
- 代理：主进程支持读取全局 `HTTP_PROXY`，并设置命令行开关与 UA；如需企业代理可在 `.env`/全局配置中设置
- CORS：后端默认 `allow_origins=["*"]` 适配桌面；若需暴露端口，请收紧来源并加鉴权
- 日志与可观测：主进程支持日志导出上传；后端内置 OTel，可接入 APM/指标平台

## 5. 安全与合规

- 许可证：根目录 `LICENSE` 为 Apache-2.0，而 `package.json` 标注 MIT，建议统一（推荐保持 Apache-2.0 或调整二者一致）
- 依赖信任：Electron 打包时过滤了缓存与无关文件，减少供应链风险面

## 6. 参考

- 摘要概要：`docs/project-summary.md`
- 流程图目录说明：`docs/diagrams/README.md`
- 项目 README：`README.md` / `README_CN.md` / `README_JA.md`

---

> 本文与流程图位于 `docs/` 与 `docs/diagrams/`，可在本地或 CI 中按需渲染/发布至文档站点。


### 3.C 失败模式与恢复

![failure_flows](./diagrams/failure_flows.svg)


## 7. 端到端时间线与日志样例（含 Trace 关联）

> 本节用“同一任务”的视角串起 Electron 主进程日志、后端日志与 SSE 事件帧，演示如何排障与定位。示例 ID：`project_id=p-abcd1234`，`task_id=t-20260309-001`。

### 7.1 时间线（高层）
1) 应用启动 → 依赖检查（uv/bun/venv） → 后端拉起并就绪。
2) 前端 `POST /chat`（SSE）启动任务，后端创建 `task_lock` 并开始 `step_solve`。
3) SSE 持续推送 message/progress/file 等事件。
4) 任务成功结束（done）或被停止/超时，SSE 关闭并清理资源。

### 7.2 Electron 主进程日志片段（缩略）
```text
2026-03-09T12:31:05.101Z INFO  [UPDATE] checkAndInstallDepsOnUpdate: current=0.0.86 saved=0.0.85 reason=version not match
2026-03-09T12:31:06.432Z INFO  [BACKEND] Starting FastAPI on port 5001
2026-03-09T12:31:07.015Z INFO  [BACKEND] Ready (port=5001) -> send IPC backend-ready
2026-03-09T12:31:07.200Z INFO  [CDP POOL] Chrome DevTools Protocol enabled on port 9222 profile=~/.eigent/browser_profiles/cdp_profile_9222
2026-03-09T12:31:10.538Z INFO  [INSTALL] Using prebuilt dependencies, skip main installation
```

提示：`electron-log` 的文件路径可由 `log.transports.file.getFile().path` 获取；应用内支持“导出日志”。

### 7.3 后端日志片段（缩略）
```text
2026-03-09 12:31:06,980 - main - INFO - Starting Eigent Multi-Agent System API (env=development)
2026-03-09 12:31:06,985 - main - INFO - Loading routers with prefix: ''
2026-03-09 12:31:07,001 - router - INFO - Registered chat router: 3 routes - Chat session management
2026-03-09 12:31:12,114 - chat_controller - INFO - Starting new chat session project=p-abcd1234 task=t-20260309-001 user=user@example.com trace_id=5c2ef7b8b2b14d2c9d0e2b1c9a1f0a77
2026-03-09 12:31:12,115 - chat_controller - INFO - Env loaded; OPENAI_API_BASE_URL=https://api.openai.com/v1; browser_port=9222
2026-03-09 12:31:12,420 - chat_controller - INFO - [STREAM] step_solve started; log_dir=~/eigent/user/project_p-abcd1234/task_t-20260309-001
2026-03-09 12:31:16,003 - chat_controller - INFO - [STREAM] progress 25% stage=decompose
2026-03-09 12:31:22,567 - chat_controller - INFO - [STREAM] progress 100% stage=finalize
2026-03-09 12:31:22,890 - chat_controller - INFO - [STREAM] complete -> cleanup task_lock status=done
```

说明：日志中可使用 `task_id` 与（若启用 OTel）`trace_id` 在多个子系统间关联同一请求。

### 7.4 SSE 事件帧示例（前端收到）
```text
id: t-20260309-001
retry: 3000

data: {"step":"started","data":{"task_id":"t-20260309-001","project_id":"p-abcd1234","ts":"2026-03-09T12:31:12.120Z"}}

data: {"step":"progress","data":{"stage":"decompose","percent":25,"ts":"2026-03-09T12:31:16.003Z"}}

data: {"step":"message","data":{"agent":"developer","role":"assistant","content":"创建初始工作目录并拉起工具链…","ts":"2026-03-09T12:31:18.455Z"}}

data: {"step":"file","data":{"path":"~/eigent/user/project_p-abcd1234/task_t-20260309-001/plan.md","size":1842,"kind":"artifact"}}

data: {"step":"done","data":{"summary":"<summary>…</summary>","tokens":14231,"durationMs":10800}}
```

对照：SSE 字段含义见《SSE 事件契约》；前端以 `task_id` 做 UI/状态聚合，失败时会收到 `error` 事件并提示重试或 Improve。

### 7.5 关联与定位技巧
- 统一关键键：`task_id`、`project_id`、`user/email`。
- 统一时间基准：日志采用 ISO 8601（本地/UTC 任一一致即可），便于跨端对齐。
- 文件定位：`Chat.file_save_path()` 固定到 `~/eigent/<user>/project_<project_id>/task_<task_id>`，产物/中间文件可直接复盘。
- Trace：开启 OTel 后，优先用 `trace_id` 串联后端内部 span 与外部代理调用。
- 常见问题速查：见《Failure Modes & Recovery》与《SSE/REST 契约》。
