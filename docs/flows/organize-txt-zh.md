---
title: 指令到完成的全流程示例（整理 TXT 文件）
description: 从输入“整理 /home/hht/文档 下所有 txt 文件”到完成的端到端过程（图文并茂）
---

# 指令到完成的全流程示例（整理 TXT 文件）

示例指令：
> 整理 /home/hht/文档 里面的所有 txt 文件

本文演示从用户输入到任务完成的全链路：界面 → SSE → 后端 → 多智能体 → 主进程 → 文件系统 → 产物与总结。

## 1. 序列图（端到端交互）

![序列图-整理TXT](../diagrams/seq_example_organize_txt.svg)

要点：
- 若涉及本地文件操作，系统会请求“允许本地系统操作”的确认（安全闸门）。
- 文件操作在主进程侧执行（具有本地能力），默认写入“安全工作区”：
  `~/eigent/<user>/project_<id>/task_<id>/organized/`。
- SSE 持续推送 message/progress/file 等事件，前端实时展示。

## 2. 活动图（高层步骤）

![活动图-整理TXT](../diagrams/activity_example_organize_txt.svg)

步骤分解：
1) 解析意图 → 提取目录与匹配模式（`*.txt`）。
2) 检查是否需要本地系统权限 → 请求确认（未确认则只给出计划草案）。
3) 生成计划（扫描→组织策略），并展示进度与预览。
4) 递归扫描目录，生成文件清单。
5) 在安全工作区创建 `organized/` 目录，执行复制/移动与可选重命名。
6) 产出清单与统计信息，返回总结与产物路径。

## 3. 事件与产出（SSE 示例）

```text
started: { taskId, projectId, ts }
progress: { stage: "scan", percent: 40 }
file: { path: "~/eigent/.../organized/a.txt", kind: "artifact" }
message: { agent: "developer", content: "已完成 35/87 个文件" }
progress: { stage: "organize", percent: 100 }
done: { summary: "<summary>...共 87 个 TXT，已整理至 organized/..." }
```

## 4. 安全与回退
- 默认采用“复制到安全工作区”，以避免对原目录造成不可逆修改。
- 若确需“移动/改名”，会再次提示二次确认；失败将回滚当前批次。
- 可在 UI 内点击“停止”，系统将优雅清理并保留已完成产物清单。

## 5. 如何在应用内复现
1) 打开应用，确保后端就绪（右上角状态或日志）。
2) 在输入框粘贴示例指令。
3) 首次涉及本地文件时，勾选“允许本地系统操作”并确认。
4) 观察进度与产物清单（文件面板/日志）。
5) 结束后点击“打开工作区”查看 `organized/` 目录中的结果。

> 相关实现参考：`electron/preload/index.ts`（IPC 能力暴露）、`electron/main/index.ts`（本地命令与文件操作）、`backend/app/controller/chat_controller.py`（SSE 管道与任务流转）。


## 6. 执行中补充与完善（Improve）

> 场景：任务进行中，你新增/调整规则，例如“排除以 tmp 开头、忽略小于 1KB 的 .txt”。

- 接口：`POST /chat/{id}`（Improve）
- 行为：若任务仍在进行（status=processing），后端将把补充入队（`ActionImproveData`），工作流应用新规则并继续；若任务已完成（status=done），会回到 `confirming`，保留上下文继续。
- 流程图：

![处理中 Improve](../diagrams/seq_example_organize_txt_improve.svg)

- SSE 例子：
```text
message: { content: "已收到补充，将应用新规则: exclude=tmp*, size>=1KB" }
progress: { stage: "re-scan", percent: 15 }
file: { path: "~/eigent/.../organized/big-note.txt" }
```

## 7. 任务完成后的补充（Supplement）

> 场景：任务已 done，你希望追加文件/信息，让系统继续整理或生成报告。

- 接口：`PUT /chat/{id}`（Supplement）
- 限制：仅在 `status=done` 时允许；否则会提示“请等待任务完成”。
- 行为：进入 `confirming`，保留既有对话与结果，再次执行新一轮整理/汇总。
```
PUT /chat/{id}
{ "question": "请按子目录分组生成汇总表", "attaches": [] }
```
