---
title: "Failure Modes & Recovery"
description: "常见失败模式、检测信号、用户提示与自动恢复策略清单。"
---

# 失败模式与恢复策略

> 本页列出关键链路的失败模式、检测信号、用户可见反馈与自动恢复策略，并指向相关日志位置。

## 1. SSE 超时 / 断开
- 检测：`timeout_stream_wrapper` 长时间无数据 → SSE `error(timeout)`
- 用户提示：提示“连接超时/已断开”，建议重试或查看日志
- 自动恢复：清理 task_lock；前端可重连或允许用户继续 Improve
- 日志：backend `chat_controller` 警告 + Electron 主进程日志

## 2. 用户停止 Stop
- 检测：`DELETE /chat/{id}` → 入队 `ActionStopData`
- 用户提示：显示“已停止”，任务进入 `done`
- 自动恢复：`stop_gracefully()` 停止 workforce 并清理资源
- 日志：backend stop 按钮打点 + workforce 停止日志

## 3. 后端异常退出 / 崩溃
- 检测：Electron 主进程拉起进程失联；端口探测失败
- 用户提示：弹出“后端不可用”，提供重启选项
- 自动恢复：`restartBackend()`；必要时重新安装依赖
- 日志：Electron 主进程 error + `backend/runtime/run.pid`

## 4. 端口占用（CDP/Backend）
- 检测：`findAvailablePort()`/HTTP 探活失败
- 用户提示：显示占用端口号，提示切换端口
- 自动恢复：切换到空闲端口并重试拉起
- 日志：Electron 主进程 info/ warn

## 5. 依赖安装失败（uv/bun/venv/npm）
- 检测：`install-deps` 非零码或标记文件缺失
- 用户提示：展示安装日志与错误摘要
- 自动恢复：清理 lock/缓存并重试；降级到镜像源
- 日志：`install-deps` 结构化 stdout/stderr

## 6. MCP 工具安装/执行失败
- 检测：MCP 进程退出码非零或协议超时
- 用户提示：展示失败原因与命令行建议
- 自动恢复：回退到上一个可用配置；忽略该工具继续
- 日志：Electron 主进程 MCP 模块日志 + `~/.eigent/mcp.json`

## 7. 提供商错误（鉴权/限流/配额）
- 检测：HTTP 401/429/5xx；模型响应含错误码
- 用户提示：指明提供商与错误码，建议更换 key 或等待
- 自动恢复：指数退避重试（有限次）；切换备用提供商（如配置）
- 日志：backend service 层与代理层 httpx 日志

## 8. 文件系统/权限错误
- 检测：保存路径不可写、权限拒绝
- 用户提示：提示目标路径与修复建议
- 自动恢复：回退到默认 `~/eigent/<user>/project_x/task_y`
- 日志：Electron/Backend 具体错误栈

## 9. 浏览器池失活
- 检测：`/json/version` 心跳失败；WebSocket 关闭
- 用户提示：显示失活端口并自动移除
- 自动恢复：移除无效实例，允许重新添加/自启动
- 日志：Electron `CDP POOL` 相关日志

---

> 建议：问题复现时导出日志（Electron 菜单/设置）并附带任务 ID、时间戳与提供商信息。
