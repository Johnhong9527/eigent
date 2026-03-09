---
title: 核心概念（中文）
description: 多智能体、SSE、任务锁、CDP、MCP 等核心概念速览
---

# 核心概念（中文）

## 多智能体工作流（Workforce）
- 基于 camel-ai[eigent]；将复杂任务拆解为多 Agent 并行/协作执行
- 支持改进（Improve）与人类在环（确认/补充）

## SSE 流式交互
- 前端以 `POST /chat` 建立 SSE 流；后端按 `sse_json(step,data)` 推送事件
- 常见 `step`：`started|message|progress|file|error|done`

## 任务锁（TaskLock）与状态机
- confirming → confirmed → processing → done
- Improve 会在 `done` 后回到 `confirming`，保留上下文继续

## 浏览器自动化（CDP 池）
- 主进程管理多个 CDP 端口；定时健康检查并自动回收失活实例

## MCP 工具
- 统一在 `~/.eigent/mcp.json` 管理；支持安装/更新/移除；可扩展企业内工具

## 进一步阅读
- `/complete-overview`：序列图/状态机/部署图、事件契约、失败模式、日志样例
- `/dev/extension-points`：前端/主进程/后端/MCP 的扩展点
