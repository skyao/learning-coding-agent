---
title: "Agent SDK 概览"
linkTitle: "Agent SDK 概览"
date: 2026-12-02
originalTitle: "Agent SDK overview"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [产品形态, 扩展机制, 开放与价格]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Agent SDK 把 Claude Code 的工具、agent 循环和上下文管理作为 Python 和 TypeScript 库提供，用于在自己运营的进程中嵌入 agent。页面对比了 Agent SDK、Claude Code CLI、Client SDK 和 Managed Agents（Anthropic 托管的 agent harness）四种用法；其他语言可用 CLI 的 -p 与 --output-format json 以子进程方式驱动。SDK 提供内置工具、hooks、subagents、MCP、权限、会话、skills/commands/memory 和插件。未经批准，第三方开发者不得为其产品提供 claude.ai 登录或其速率限制，须使用 API key；合作伙伴品牌规范不允许使用「Claude Code」名称；使用受 Anthropic 商业条款约束。

**保留理由**：说明 SDK 与 CLI、Client SDK、Managed Agents 的分工，以及 Claude Code 能力以库形式对外暴露的范围，另有第三方认证与品牌限制。
