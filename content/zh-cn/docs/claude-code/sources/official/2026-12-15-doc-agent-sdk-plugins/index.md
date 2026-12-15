---
title: "文档：SDK 中的插件"
linkTitle: "SDK 中的插件"
date: 2026-12-15
originalTitle: "Plugins in the SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/plugins"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：插件可为 Claude Code 和 SDK 会话扩展技能、代理、钩子和 MCP 服务器，SDK 通过 options 中的 `plugins` 字段加载本地目录插件，`type` 字段必须为 `"local"`。插件路径可为相对 `cwd` 的相对路径或绝对路径，应指向包含 `skills/`、`agents/`、`hooks/`、`commands/` 或 `.claude-plugin/` 的插件根目录；SDK 不展开波浪号路径，路径不存在时会跳过该插件。加载成功的插件会出现在系统初始化消息中，插件技能自动以插件名为命名空间，直接用 `/plugin-name:skill-name` 调用。TypeScript SDK 可在运行中的会话调用 `reloadPlugins()` 重载插件，并通过 `addPlugins` 添加新插件目录，需要 TypeScript Agent SDK v0.3.301 或更高；Python SDK 没有等价方法，可发送 `/reload-plugins`。

**保留理由**：说明 SDK 加载本地插件的写法、路径与目录结构要求、验证安装和命名空间调用方式，以及 TypeScript 会话中热重载与追加插件的接口。
