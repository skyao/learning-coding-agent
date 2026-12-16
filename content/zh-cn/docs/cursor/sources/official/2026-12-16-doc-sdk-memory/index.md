---
title: "记忆（Memory）"
linkTitle: "记忆"
date: 2026-12-16
originalTitle: "Memory"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/memory"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：记忆 hook 每轮向日志追加一条记录，模型按 instructions 的指示用文件工具读取该日志，没有专门的回忆工具；`agent-sdk init` 默认生成 `bot/hooks/memory.ts`（`memoryHook()`）并在 `bot/instructions.md` 加上 `## Memory` 节，删除两者即可关闭记忆。每轮结束后向 `memory/journal.jsonl` 追加一行 JSON，字段包括 `at`、`sessionId`、`channelId`、`status`（`"completed"` 或 `"failed"`）、`title`、`userMessage`、`result`、`usage`，日志增长后旧记录移到 `journal-*.jsonl`。本地轮次在会话工作区的 `memory/` 读取日志，自托管服务器上的会话无法访问该日志，保留的 `memory/` 路径会拒绝 `workspaceFiles` 和 `sandbox/workspace/` 种子文件。所有会话和用户共享同一日志，关闭记忆保留已有记录；`maxTextLength` 默认 2000 字符，`backend` 可替换为自定义 `MemoryBackend`。

**保留理由**：记录记忆日志的默认开启方式、记录字段、存储位置与可见性限制、共享和清理注意事项以及可配置项。
