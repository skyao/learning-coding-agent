---
title: "会话管理（Terminal UI）"
linkTitle: "会话管理"
date: 2026-12-15
originalTitle: "Sessions"
sourceUrl: "https://docs.grok.com/build/features/sessions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 上下文工程, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok 会自动把每次对话（提示、回复和工具调用）保存到磁盘，TUI、无头模式和 ACP 中的会话行为一致。可用 `/resume`、`grok --resume <session-id>`、`grok --resume` 或 `grok -c` 恢复会话，`--fork-session` 在恢复时分支，`/fork [directive]` 从副本创建同级会话，`/rewind` 按提示回退并截断对话但不还原磁盘文件。`/compact [context]` 压缩历史并可选说明保留内容，上下文填满时也会自动压缩，`/context` 或 `/session-info` 查看用量。多步工作由智能体维护 pending、in progress、completed、cancelled 状态的 todo 列表，在智能体界面按 `Ctrl+T` 查看并随会话保存。会话管理命令包括 `/sessions`、`/rename`、`grok sessions list/search/delete` 与 `grok export <id> [file]`（支持 `--clipboard`）。

**保留理由**：覆盖会话的自动保存、恢复与分叉、回退与压缩、todo 列表和管理/导出命令的完整用法。

---
