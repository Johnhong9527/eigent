---
title: "Developer Guide"
description: "从克隆到调试的黄金路径，30 分钟内上手开发"
---

# Developer Guide（黄金路径）

本文面向工程师，帮助你在 30 分钟内本地跑通并进入开发迭代。

## 1. 环境准备
- Node.js 18–22（推荐 20.x，与 `volta` 一致）
- npm（或 pnpm/yarn，仓库默认 npm）
- Python 3.11（用于本地后端）
- Java 8+（可选，用于本地渲染 PlantUML 图）

## 2. 拉起开发环境
```bash
# 1) 克隆并安装前端依赖
npm install

# 2) （可选）后端依赖
cd backend
uv sync
cd -

# 3) 启动开发（Vite + Electron，首次会自动检查/安装依赖）
npm run dev
```

打开应用后，主进程会：
- 检查/安装 uv、bun、Python venv 等依赖
- 启动 FastAPI 后端，渲染进程等待 `backend-ready` 后再发起请求

## 3. 调试
- 渲染进程：VS Code 直接断点（React + Vite）
- 主进程：位于 `electron/main/`，同样可打断点
- 后端：设置 `ENABLE_PYTHON_DEBUG=true` 和 `DEBUG_PORT=5678`，附加调试器（见 `backend/main.py`）

## 4. 关键目录指引
- 前端：`src/`（Zustand 状态、页面与组件）、`electron/`（主进程/预加载）
- 后端：`backend/app/`（控制器、服务、模型、异常）、`backend/main.py`（入口）
- 文档：`docs/`（Mintlify 站点）`docs/diagrams/`（PlantUML 源与导出）

## 5. 端到端链路（最短路径）
1. 前端 `useChatStore.startTask()` 触发 `POST /chat`（SSE）
2. 后端创建/获取 TaskLock，设置环境与变量 → `step_solve()`
3. SSE 事件源持续回传消息/进度/文件 → React 实时渲染
4. 用户停止/超时/完成 → SSE 关闭并清理资源

更多细节：见《完整说明文档》《SSE/REST 契约》《失败模式与恢复》。

## 6. 常见问题
- 端口占用：CDP/后端端口由主进程自动探测，失败时可清理后重启
- 依赖安装缓慢：主进程支持镜像源（uv/bun），详见日志输出
- SSE 超时：默认 60min，无数据会自动关闭并清理，可重试或 Improve

---

现在你已经处于“可改可跑”的状态，可以继续阅读《Build Your App》。
