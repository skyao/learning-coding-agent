---
title: "文档：为 Claude 提供自定义工具"
linkTitle: "Agent SDK 自定义工具"
date: 2026-12-15
originalTitle: "Give Claude custom tools"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/custom-tools"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：自定义工具通过 Agent SDK 的进程内 MCP server 扩展智能体能力，让 Claude 在对话中调用开发者定义的函数，访问数据库、外部 API 或领域逻辑。工具由名称、描述、输入 schema 和 async handler 组成，TypeScript 用 Zod、Python 用类型字典或完整 JSON Schema，分别用 tool() 或 @tool 定义，并包装为 createSdkMcpServer 或 create_sdk_mcp_server，服务器运行在应用进程内。调用时通过 mcpServers 传入服务器，并在 allowedTools 中列出 mcp__{server_name}__{tool_name} 全名或 mcp__weather__* 通配符来预批准，tools、allowedTools、disallowedTools 分别控制工具在上下文中的可用性与调用权限。工具注解 readOnlyHint、destructiveHint、idempotentHint、openWorldHint 是可选元数据，readOnlyHint: true 可让 Claude 并行调用无副作用工具；TypeScript 可为工具设置 always_ask 或 always_deny 的 permission_policy，需 Agent SDK v0.3.301 或更高。handler 未捕获的异常不会停止 agent 循环，可用 isError: true 控制 Claude 看到的错误消息，content 支持 text、image、audio、resource、resource_link 块并可返回 structuredContent，但 Python 的 @tool 只转发 content 和 is_error，要返回 structuredContent 需改用独立 MCP 服务器。

**保留理由**：说明了用进程内 MCP server 定义、注册、授权和调试自定义工具的机制，包括注解、权限策略、错误处理与多种返回块类型的操作细节。
