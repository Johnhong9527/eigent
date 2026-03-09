# 项目总结（Eigent）

- 产品定位：Eigent 是开源桌面端 Cowork 平台，围绕多智能体工作流（camel-ai[eigent]）+ 本地可控执行环境（Electron + Python FastAPI）+ 工具/MCP 生态 + 浏览器自动化（CDP 池）。
- 关键模块
  - 前端/桌面：Electron 主进程（依赖安装、后端拉起、CDP 池、日志与更新）+ React UI（Zustand 状态、SSE 渲染）。
  - 后端：FastAPI 路由（health/chat/model/task/tool），SSE 流式任务与清理、任务锁状态机、OpenTelemetry 指标。
  - 工具链：MCP 配置读写、本地技能示例、依赖安装器（uv/bun、Python venv 与前端工具包）。
- 运行与打包：Node 18–22，`npm run dev`（预览）；本地后端用 `uv sync`；打包走 `electron-builder`，产物含后端与预置资源。
- 工程与质量：Vitest 单测、ESLint 9 + Prettier、Husky/lint-staged；`SECURITY.md` 与 `CONTRIBUTING.md` 完备。
- 风险与建议
  - 许可证不一致：`package.json` 为 MIT，根目录 `LICENSE` 为 Apache-2.0，建议统一。
  - CORS 当前放开用于桌面形态合理；若要暴露到网络需补鉴权/来源控制。
  - 后端钉死 Python 3.11，开发/CI 环境需一致。

## 架构与数据流（概览）

- 渲染进程（React）→ 通过 `preload` 暴露的 `electronAPI` 调用 → 主进程（Electron）。
- 主进程 ↔ 后端（FastAPI）：HTTP + SSE（`POST /chat` 开启任务，SSE 持续推送）。
- 多智能体执行：camel-ai[eigent] 负责工作流；集成 MCP、文件系统与 CDP 浏览器池。
- 状态管理：Zustand 聚合对话/任务/项目，SSE 增量更新 UI 与进度。
