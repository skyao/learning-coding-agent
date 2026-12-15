---
title: "模型上下文协议（MCP）"
linkTitle: "MCP"
date: 2026-12-14
originalTitle: "Model Context Protocol (MCP)"
sourceUrl: "https://antigravity.google/docs/mcp/"
altUrls: ["https://antigravity.google/docs/mcp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 支持 Model Context Protocol，可连接本地工具、数据库与远程 API，提供实时上下文、自定义工具以及通过 `ui://` HTML 资源渲染的 MCP Apps 交互界面。CLI 支持本地 `stdio` 与远程 Streamable HTTP 服务器，可通过 `/mcp`、`agy mcp` 子命令或全局 `~/.gemini/config/mcp_config.json`、工作区 `.agents/mcp_config.json` 配置，旧版 HTTP+SSE 与 `httpUrl`、`sseUrl` 字段不受支持。默认所有启用的 MCP 工具按 lazy 方式加载，把工具 schema 缓存在磁盘并经由 `call_mcp_tool` 调用，配置 `"eager": true` 才会提前注册为 `mcp_<serverName>_<toolName>`。默认连接与列出工具超时 5 分钟、每次工具调用超时 3 分钟，`timeoutSeconds` 可覆盖或设为负值关闭；此外支持 Google ADC、OAuth 2.0 PKCE（CIMD/DCR）和自定义请求头，默认未配置的 MCP 工具处于 Ask 模式。

**保留理由**：给出 `mcp_config.json` 字段、lazy/eager 加载与磁盘缓存机制、超时默认值与负值关闭规则、OAuth/CIMD/DCR 解析顺序以及各表面重定向 URI 差异。

---
