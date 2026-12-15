---
title: "文档：通过 MCP 连接外部工具"
linkTitle: "Agent SDK 接入 MCP"
date: 2026-12-15
originalTitle: "Connect to external tools with MCP"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/mcp"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：MCP 是连接 AI 智能体与外部工具和数据源的开放标准，Agent SDK 中的 MCP 服务器可作为本地进程、通过 HTTP 连接，或在 SDK 应用进程内运行。MCP 服务器可在调用 query() 时通过 mcpServers 配置，或通过 settingSources 加载项目根目录的 .mcp.json；传输类型分为 stdio、HTTP/SSE 和 SDK MCP 服务器，allowedTools 用 mcp__<server-name>__<tool-name> 全名或通配符授权工具，其中服务器名中的点号和空格会替换为下划线。会话开始时服务器并行连接，首轮等待受若干规则影响，MCP_TIMEOUT 默认 30 秒，可用 CLAUDE_CODE_MCP_STARTUP_WAIT_MS 调整首轮等待（需 Claude Code v2.1.274 或更高），或设置 MCP_CONNECTION_NONBLOCKING=0 让启动等待整批连接（默认上限 5 秒）。工具搜索默认启用，会把工具定义从上下文暂缓加载；认证可通过环境变量或远程服务器 HTTP 头传入凭据，OAuth 2.1 流程需在应用内完成并传入 access token，SDK 不自行打开浏览器。初始化消息中服务器状态为 pending、connected、failed、needs-auth 或 disabled，连续 5 次重连失败后报告 failed 或 needs-auth；默认连接超时 30 秒，无图片且超过 25,000 tokens 的成功工具结果会保存到文件并替换为错误消息，可用 MAX_MCP_OUTPUT_TOKENS 调整。

**保留理由**：说明了 Agent SDK 配置 MCP 服务器的方式、传输类型、首轮连接等待、工具授权、认证和错误处理的配置细节。
