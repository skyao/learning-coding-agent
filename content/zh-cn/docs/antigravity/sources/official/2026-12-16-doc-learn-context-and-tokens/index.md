---
title: "上下文窗口与 token"
linkTitle: "上下文窗口与 token"
date: 2026-12-16
originalTitle: "Context windows and tokens"
sourceUrl: "https://antigravity.google/docs/learn/context-and-tokens/"
altUrls: ["https://antigravity.google/docs/learn/context-and-tokens.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：该文档解释 token 与上下文窗口的基本规则：英文中 1 个 token 约为 4 个字符或四分之三个单词，100 行 TypeScript 文件通常占用 400 到 800 个 token，而系统指令、内置工具、MCP 工具 schema、规则、对话历史和推理 token 共用同一个窗口。Antigravity 默认对已连接的 MCP 工具延迟加载，常驻规则共享 20,000-token 预算，超出时自动把最大文件降级为按需指针。文档用表格梳理主动工作集、按需检索代码库和持久规则的分层管理方式，并分 App 与 CLI 列出压缩和上下文管理工具，例如 App 的 `/compact`（`v2.21.0+`）、`/btw`（`v2.32.0+`），CLI 的 `/context`、`/compact`（`v1.2.15+`）、`/btw`（`v1.5.0+`）、`/rewind`、`/fork` 和 `/clear`。

**保留理由**：把抽象上下文概念落到 Antigravity 的具体预算与命令：MCP 延迟加载、规则的 20,000-token 预算、App 与 CLI 各上下文命令的版本要求，以及症状到命令的对照表。
