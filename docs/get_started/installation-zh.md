---
title: 安装与本地运行（中文）
description: 本地开发/运行环境准备与启动
---

# 安装与本地运行（中文）

## 前置依赖
- Node.js 18–22（推荐 20.x）
- npm（或 pnpm/yarn；本文以 npm 为例）
- Python 3.11（本地后端）
- 可选：Java 8+（如需本地渲染 PlantUML 图）

## 安装依赖并启动
```bash
# 前端依赖（根目录）
npm install

# （可选）后端依赖
cd backend
uv sync
cd -

# 启动开发（Vite + Electron）
npm run dev
```

启动后 Electron 主进程会：
- 检查/安装 uv、bun、Python venv 等依赖
- 拉起 FastAPI 后端；渲染进程收到 `backend-ready` 后开始请求

## 常见问题
- 依赖安装缓慢：主进程支持镜像源，查看日志并按提示切换
- 端口占用：主进程会自动探测空闲端口；必要时重启应用
- SSE 超时：默认 60 分钟无数据自动断开；可在 UI 端重试或使用 Improve 继续

更多信息：`/complete-overview`（含流程图、事件契约、失败模式与日志样例）。
