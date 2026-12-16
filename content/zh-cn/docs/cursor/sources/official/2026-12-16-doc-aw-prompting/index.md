---
title: "向 Agent 提问与上下文管理"
linkTitle: "提示与上下文"
date: 2026-12-16
originalTitle: "Prompting agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/prompting"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 模型, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在聊天输入框中使用文本提示引导 Agent，可附加文件、文件夹、终端输出、历史聊天、Git diff、浏览器上下文、图片和语音，并随时切换模型。输入 `@` 可引用具体文件或文件夹、`@Terminals`、`@Chats`、Git diff 或 `@Browser`；输入 `/` 可调用 skill，按 `Enter` 仅附加到一条消息，按 `Option+Enter` / `Alt+Enter` 或选择 **Use as Mode** 可把 skill 作为 Custom Mode 持续保留在上下文中。图片可通过拖放或 `Cmd+V` / `Ctrl+V` 粘贴附加；语音可通过麦克风图标或 `Cmd Shift Space` / `Ctrl Shift Space` 转写，在 Agents Window 中按住 `Ctrl M` 说话。上下文用量环显示窗口占用，点击可按 System prompt、Tools、Rules、Skills、MCP、Subagents、Summarized conversation 和 Conversation 分类查看；窗口接近满时 Grok Build 会把较早的对话压缩成摘要。可用输入框顶部的模型选择器或 `Cmd /` / `Ctrl /` 切换模型，并在 **Settings > Models** 设置默认模型。

**保留理由**：记录了提示输入中的 @ 引用与 skill 作为模式、图片/语音输入、上下文窗口分类与压缩机制，以及模型切换方式。
