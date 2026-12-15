---
title: "Codex 文档：移除 Codex MCP 服务器"
linkTitle: "MCP 服务器移除"
date: 2026-12-15
originalTitle: "Codex MCP server removal"
sourceUrl: "https://learn.chatgpt.com/docs/mcp-server"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制已被移除，启动任一命令的集成必须在升级 Codex 前迁移，旧页面的 MCP 工具参考和 Agents SDK 示例不再受支持。需要认证、对话历史、审批和流式 agent 事件的集成应改用 Codex app server；app server 使用自己的 JSON-RPC 协议，不是 MCP 服务器，也不是 MCP 客户端的直接替代，且该命令为实验性，不支持生产工作负载。Codex 仍支持外部 MCP 服务器，可用 `codex mcp` 管理，此次移除只影响把 Codex 作为 MCP 服务器托管。

**保留理由**：记录了 Codex 不再作为 MCP 服务器托管的官方迁移通知及 app server 替代路径，是 Codex MCP 页面历史变更的时间线证据。

---

Codex MCP 服务器移除

`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制文件已被移除。启动任一命令的集成必须在升级 Codex 之前完成迁移。本页之前的 MCP 工具参考和 Agents SDK 示例不再受支持。

## 使用 Codex app server

对于需要认证、对话历史、审批和流式智能体事件的集成，请使用 [Codex app server](https://learn.chatgpt.com/docs/app-server)。

app server 使用它自己的 [JSON-RPC 协议](https://learn.chatgpt.com/docs/app-server#protocol)。它不是 MCP 服务器，也不是 MCP 客户端的直接替代品：请更新你的集成，使用 app-server 协议而不是 MCP 工具调用。app-server 命令是实验性的，不支持生产工作负载。

## 将 Codex 连接到 MCP 工具

Codex 继续支持[外部 MCP 服务器](https://learn.chatgpt.com/docs/extend/mcp)。使用 `codex mcp` 管理这些连接。此次移除影响的是把 Codex 作为 MCP 服务器托管。
