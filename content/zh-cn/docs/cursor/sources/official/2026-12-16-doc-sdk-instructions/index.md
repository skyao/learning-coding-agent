---
title: "Instructions（常驻指令）"
linkTitle: "Instructions"
date: 2026-12-16
originalTitle: "Instructions"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/instructions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Instructions 是每一轮都生效的常驻提示词，根 agent 必须提供，子 agent 可在 `agent.ts` 中内联 `instructions`。编写形式包括 `bot/instructions.md`、默认导出 `defineInstructions({ markdown })` 或字符串的 `bot/instructions.ts`，以及按文件名顺序拼接的 `bot/instructions/` 目录。本地轮次会把 instructions 加上简短身份段作为 system prompt 发送，云端轮次把相同文本放进第一条用户消息；不会在工作区写入 `AGENTS.md`，但父目录的 `AGENTS.md` 仍可进入本地会话。原文建议把 instructions 保持在几行，覆盖身份、何时使用每个工具和输出格式，偶发的多步工作流放到按需加载的 skills。

**保留理由**：记录 instructions 的编写形式、本地与云端投递差异、AGENTS.md 的边界，以及它和 skills 的分工。
