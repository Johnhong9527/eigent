---
title: "Build Your App on Eigent"
description: "基于 Eigent 派生你的桌面应用：改名、换肤、扩展、打包与发布"
---

# Build Your App on Eigent

本文帮你在 Eigent 基础上派生你自己的应用（branding + 功能）。

## 1. 改名与品牌化
- 应用名与包：
  - `package.json:name`、`description`
  - `electron-builder.json:productName`、`appId`
- 图标与安装包：
  - Windows `build/icon.ico`，macOS `build/icon.icns`，Linux `build/icon.png`
- 协议与链接：
  - 自定义 protocol（`electron-builder.json:protocols`）

## 2. UI 与主题
- 入口：`src/main.tsx` / `src/App.tsx`
- 状态：Zustand stores（如 `src/store/chatStore.ts`、`projectStore.ts`）
- 主题：Tailwind + `src/style/*` 与组件库（Radix UI + 自有组件）

## 3. 模型与提供商
- 预置配置：`src/lib/llm.ts`（`INIT_PROVODERS`），按需添加自家平台/默认选项
- 运行时：设置 `OPENAI_API_KEY`/`api_url` 等（云/本地）

## 4. Agent/工具扩展（后端）
- 自定义 Agent：在 `backend/app/agent/` 下添加实现，并在 workflow（service 层）挂接
- 路由：在 `backend/app/controller/` 新增控制器，并在 `backend/app/router.py` 注册
- SSE 事件：统一用 `sse_json(step, data)` 结构，前端收敛解析

## 5. MCP 工具与外部能力
- 持久化路径：`~/.eigent/mcp.json`（用主进程 `electronAPI.mcp*` 方法控制）
- 建议：为每个工具定义“安装/更新/移除”与“健康检查”，并在 UI 上暴露状态

## 6. 本地技能与模板
- 示例：`resources/example-skills/*`
- 生产化：将公共资产与脚手架打包为 zip，在应用内导入（已有 `skillImportZip` IPC）

## 7. 浏览器自动化（CDP 池）
- 主进程管理端口与心跳（`electron/main/index.ts`）
- 渲染进程通过 IPC 订阅池变化（`onCdpPoolChanged`）

## 8. 打包与发布
- 单平台打包：`npm run build:mac|build:win|build:linux`
- 全平台构建：`npm run build:all`
- 签名与公证：`config/before-sign.cjs`、`config/notarize.cjs`（按需启用/配置证书）
- 产物：`release/` 目录

## 9. 许可与合规
- 当前仓库存在 `LICENSE`（Apache-2.0）与 `package.json:license`（MIT）不一致，派生时请统一：
  - 若保留 Apache-2.0：更新 `package.json:license="Apache-2.0"`
  - 若改为 MIT：替换根目录 `LICENSE`

## 10. 清单（最少改动即可启动你的分发）
- [ ] 修改 `productName/appId` 与图标
- [ ] 更新 `INIT_PROVODERS` 与默认模型
- [ ] 新增/删减菜单项与设置项（主进程 + 渲染）
- [ ] 定制“首次启动向导”（可选）
- [ ] 打包并用真实证书做一次签名验证

---

如需模板脚手架或示例 PR，我可以继续补 `apps/boilerplate/` 与脚本，帮助你一键复制派生。
