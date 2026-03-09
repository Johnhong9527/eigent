---
title: "Extension Points"
description: "可扩展点一览：前端、主进程、后端、MCP、技能、SSE 事件"
---

# Extension Points

## 前端（Renderer）
- 状态：`src/store/*`（Zustand）
- 网络：`src/api/http.ts`（fetch 封装）
- 页面：`src/pages/*`，新增路由在 `src/routers/index.tsx`
- 事件：SSE 管道解析统一在 chatStore 内部（可自定义解析器）

## 预加载（Preload）
- `electron/preload/index.ts` 暴露 `electronAPI`/`ipcRenderer`
- 新增 IPC：在此处安全地暴露给渲染进程

## 主进程（Main）
- 依赖安装：`electron/main/install-deps.ts`
- 后端拉起：`electron/main/init.ts`/`index.ts`
- CDP 池：`electron/main/index.ts`（add/remove/health）
- 日志：`electron-log`，导出/上传接口已提供

## 后端（FastAPI）
- 路由：`backend/app/controller/*` + `backend/app/router.py`
- 服务：`backend/app/service/*`
- 模型：`backend/app/model/*`
- 统一异常/错误格式：`backend/app/exception/*`

## MCP 工具
- 配置文件：`~/.eigent/mcp.json`（见 `electron/main/utils/mcpConfig.ts`）
- UI 操作：`electronAPI.mcpInstall|Update|Remove|List`

## 技能系统（示例）
- 资源包：`resources/example-skills/*`，配合导入 API 快速落地

## SSE/事件模型
- 结构：`sse_json(step, data)`；前端按 step 进行分发处理
- 事件字典：见《SSE 事件契约》

---

> 建议新增功能时：先补“序列图 + 契约”，再落代码；合并前附上端到端日志样例与失败策略说明。
