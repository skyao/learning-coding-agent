---
title: "MCP"
linkTitle: "MCP"
date: 2026-12-13
originalTitle: "Model context protocol (MCP)"
sourceUrl: "https://docs.grok.com/build/agents-window/mcp"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：MCP 让 Grok Build 连接外部工具与数据源，服务器可从 Customize 安装或写进 `mcp.json`；支持 `stdio`、`SSE`、`Streamable HTTP` 三种传输，stdio 由 Grok Build 托管、单用户，HTTP 形态部署成服务、支持多用户与 OAuth。能力上支持 Tools、Prompts、Resources、Roots、Elicitation，以及让工具返回交互 UI 的 MCP Apps 扩展。配置位于 `.cursor/mcp.json` 与 `~/.cursor/mcp.json`，支持 `${env:NAME}`、`${workspaceFolder}` 等插值。MCP 工具默认需要批准并沿用 Run Modes；企业管理员可用 allowlist 限定工具，并为本地 MCP 服务器选择 Allow all、Allowlist、Deny all、No sandbox 四种网络模式。

**保留理由**：同时交代了工具接入的传输层、鉴权与配置合并方式，以及「默认审批 + 企业 allowlist + 网络模式」这套权限模型，是观察外部工具如何被纳入 harness 边界的样本。
