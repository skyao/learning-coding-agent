---
title: "文档：跟踪待办事项"
linkTitle: "待办事项跟踪"
date: 2026-12-16
originalTitle: "Track todos"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/todo-tracking"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 默认只在 Claude Opus 4.7、Claude Sonnet 4.6、Claude Haiku 4.5 及更早模型上提供任务跟踪工具 `TodoWrite`、`TaskCreate`、`TaskGet`、`TaskUpdate`、`TaskList`，其他模型需通过 `allowedTools`/`allowed_tools`、`tools` 选项或设置 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` 才会启用；该默认集合适用于 Claude Code v2.1.268 及以后，TypeScript Agent SDK 自 v0.3.268 起内置。设置 `CLAUDE_CODE_ENABLE_TASKS=0` 时 Claude Code 提供 `TodoWrite` 而非四个 Task 工具。待办状态从 `pending` 到 `in_progress` 再到完成，可通过 `TaskUpdate` 设置 `status: "deleted"` 删除；Claude 通常为需要三步及以上不同动作的复杂多步任务创建待办，短小或单步请求可能跳过。应用读取助手消息中的 `tool_use` 块即可跟踪待办，`TaskCreate` 分配的任务 ID 需从携带 `tool_result` 的用户消息的 `tool_use_result` 字段读取。文档给出 TypeScript 和 Python 示例，分别演示监控任务变化（`maxTurns: 15`）和用 `TaskTracker` 类实时渲染进度（`maxTurns: 20`）。

**保留理由**：说明任务跟踪工具只在特定模型默认可用及如何按会话启用，列出待办生命周期与创建条件，并给出从 SDK 消息流读取 `TaskCreate`/`TaskUpdate` 及配对 `tool_use_result` 的示例。
