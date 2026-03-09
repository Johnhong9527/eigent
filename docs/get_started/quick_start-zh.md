---
title: 快速开始（云连接，中文）
description: 以云端后端快速体验 Eigent，随后可切换为本地运行
---

# 快速开始（云连接，中文）

> 目标：最少步骤体验 Eigent；如需离线/私有化，请改用“安装与本地运行”。

## 步骤
```bash
git clone https://github.com/eigent-ai/eigent.git
cd eigent
npm install
npm run dev
```

> 说明：该模式会连接云后端；你需要在设置中配置 API Key 或使用默认提供商。

## 更新依赖
```bash
# 前端依赖（根目录）
npm install

# 后端依赖（如切换到本地后端）
cd backend
uv sync
```

遇到问题？查看 `/contracts/failure-modes` 与 `/complete-overview`。
