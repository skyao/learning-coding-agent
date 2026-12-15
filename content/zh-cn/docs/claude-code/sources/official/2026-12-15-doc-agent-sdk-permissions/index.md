---
title: "文档：配置权限（Agent SDK）"
linkTitle: "配置权限"
date: 2026-12-15
originalTitle: "Configure permissions"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/permissions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Agent SDK 用权限模式和规则控制 Claude 如何使用工具：工具请求依次经过钩子、拒绝规则、询问规则、权限模式、允许规则和 `canUseTool` 回调六个步骤。文档列出六种权限模式：`default`、`dontAsk`、`acceptEdits`、`bypassPermissions`、`plan`、`auto`；v2.1.302 及以后，除非显式设置或由 `permissions.defaultMode` 指定，应用从 `default` 模式开始。`allowed_tools` 和 `disallowed_tools`（TypeScript 为 `allowedTools`、`disallowedTools`）分别加入允许和拒绝规则列表，自动批准的工具不会到达 `canUseTool` 回调，`allowed_tools` 也不约束 `bypassPermissions` 模式。`plan` 模式下子代理即使设置 `permissionMode: "acceptEdits"` 仍按 plan 模式运行；若会话在 `auto` 模式切换到不支持的模型，会变为 `default` 模式，该行为需要 Claude Code v2.1.299 或更高。

**保留理由**：给出权限评估六步流程、各权限模式的工具行为与适用场景，以及允许/拒绝规则、路径模式、子代理继承和运行中切换模式的细节。
