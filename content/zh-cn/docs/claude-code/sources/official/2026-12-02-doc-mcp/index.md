---
title: "通过 MCP 将 Claude Code 连接到工具"
linkTitle: "MCP 连接工具"
date: 2026-12-02
originalTitle: "Connect Claude Code to tools via MCP"
sourceUrl: "https://code.claude.com/docs/en/mcp"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Claude Code 通过开源标准 MCP 连接外部工具、数据库和 API，支持远程 HTTP、SSE、本地 stdio 和 WebSocket 四种服务器接入方式。服务器配置分 local、project、user 三个作用域，project 级的 `.mcp.json` 在交互会话中需先经用户批准，同名服务器按作用域优先级只取一份定义。工具搜索默认开启，会话启动时只加载工具名和服务器说明，服务器说明和上载工具的描述上限 4,096 字符，经工具搜索加载的工具描述上限 16,384 字符。MCP 输出默认上限 25,000 token，文本结果超过 50,000 字符会存为文件。页面还覆盖 v2 客户端运行时（v2.1.232 起在启用功能开关的会话中使用）、断线自动重连（最多 5 次指数退避）、channels 推送、elicitation、`claude mcp serve` 和托管 MCP 配置。

**保留理由**：说明 MCP 客户端的接入方式、作用域与优先级、延迟加载工具定义的工具搜索机制和输出上限，是研究扩展机制与上下文成本控制的一手参考。
