---
title: "MCP Apps 开发命令（/mcp-app-development）"
linkTitle: "MCP Apps 开发命令"
date: 2026-12-16
originalTitle: "MCP Apps development command (/mcp-app-development)"
sourceUrl: "https://antigravity.google/docs/commands/mcp-app-development/"
altUrls: ["https://antigravity.google/docs/commands/mcp-app-development.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/mcp-app-development 是 Antigravity App 中运行的内置 skill，运行后在本次对话剩余时间内向 agent 提供完整的 Antigravity MCP Apps 参考，以便按确切的宿主要求构建、设置主题、打包和调试交互式 MCP App 插件。指南内容包括单文件 ui:// HTML 资源（text/html;profile=mcp-app）、默认拒绝的 CSP 白名单和 @modelcontextprotocol/ext-apps 桥接，以及 _meta["com.google.antigravity/ui"] 下的内联聊天卡片、侧栏 aux_pane 和整页 global 入口。还涵盖宿主 CSS 变量、tools/call、ui/message、ui/update-model-context、com.google.antigravity/toggle-aux-pane 等宿主操作，以及 mcp_config.json 中的 ${PLUGIN_ROOT}、${PLUGIN_DATA}、plugin.json 和空白 frame 或 CSP 拦截的排查。Antigravity CLI 和 Antigravity IDE 不渲染交互式 ui:// MCP App 视图，该命令仅在 App 中可用；agent 在构建或调试 MCP App 时也可自动加载此 skill，在提示词前加 /mcp-app-development 可确保第一轮就加载。

**保留理由**：列出 Antigravity 对 MCP App 的具体宿主要求、入口类型、宿主动作、插件打包变量与常见排错点，以及该命令仅在 Antigravity App 可用的限制。
