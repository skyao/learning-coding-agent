---
title: "文档：为组织控制 MCP 服务器访问"
linkTitle: "MCP 访问控制"
date: 2026-12-16
originalTitle: "Control MCP server access for your organization"
sourceUrl: "https://code.claude.com/docs/en/managed-mcp"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：管理员可以限制组织内用户能添加或连接的 MCP 服务器，手段包括部署 `managed-mcp.json` 固定服务器集或完全禁用 MCP、在托管设置中用 `managedMcpServers` 向所有用户提供远程服务器，以及用 `allowedMcpServers`/`deniedMcpServers` 允许和拒绝列表做策略过滤。`managed-mcp.json` 是独立文件，不能通过 server-managed settings 下发，需放在系统路径：macOS `/Library/Application Support/ClaudeCode/managed-mcp.json`、Linux 和 WSL `/etc/claude-code/managed-mcp.json`、Windows `C:\Program Files\ClaudeCode\managed-mcp.json`；写入空的 `mcpServers` 映射即可禁用 MCP。`managedMcpServers` 需 Claude Code v2.1.259 或更高，只接受 `http`（含别名 `streamable-http`）或 `sse` 的 `https://` 远程服务器，不支持 `command`、`args`、`env` 或 `headersHelper`，也不展开 `${VAR}`。`serverName` 条目不是安全控制，应使用 `serverUrl` 或 `serverCommand`；设置 `allowManagedMcpServersOnly: true` 可让托管允许列表成为唯一生效的列表。`allowAllClaudeAiMcps` 与 `allowClaudeInChromeWithManagedMcp`（需 v2.1.282 或更高）只从管理员控制的策略源读取，前者可在 `managed-mcp.json` 存在时加载 claude.ai 连接器。

**保留理由**：集中说明托管 MCP 的多种管控模式、配置文件路径与格式、托管服务器的字段校验和加载优先级、允许/拒绝列表的匹配与评估规则，以及面向用户的报错与 OpenTelemetry 用量监控方法。
