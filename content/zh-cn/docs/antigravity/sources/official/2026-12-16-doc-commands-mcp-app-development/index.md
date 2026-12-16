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
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/mcp-app-development 是 Antigravity App 中运行的内置 skill，运行后在本次对话剩余时间内向 agent 提供完整的 Antigravity MCP Apps 参考，以便按确切的宿主要求构建、设置主题、打包和调试交互式 MCP App 插件。指南内容包括单文件 ui:// HTML 资源（text/html;profile=mcp-app）、默认拒绝的 CSP 白名单和 @modelcontextprotocol/ext-apps 桥接，以及 _meta["com.google.antigravity/ui"] 下的内联聊天卡片、侧栏 aux_pane 和整页 global 入口。还涵盖宿主 CSS 变量、tools/call、ui/message、ui/update-model-context、com.google.antigravity/toggle-aux-pane 等宿主操作，以及 mcp_config.json 中的 ${PLUGIN_ROOT}、${PLUGIN_DATA}、plugin.json 和空白 frame 或 CSP 拦截的排查。Antigravity CLI 和 Antigravity IDE 不渲染交互式 ui:// MCP App 视图，该命令仅在 App 中可用；agent 在构建或调试 MCP App 时也可自动加载此 skill，在提示词前加 /mcp-app-development 可确保第一轮就加载。

**保留理由**：列出 Antigravity 对 MCP App 的具体宿主要求、入口类型、宿主动作、插件打包变量与常见排错点，以及该命令仅在 Antigravity App 可用的限制。

---

MCP Apps 开发命令（/mcp-app-development）

适用平台：Antigravity App

在你要求 agent 构建、设置主题、打包或调试交互式 [MCP App](https://antigravity.google/docs/mcp-apps)插件之前，将内置的 MCP Apps 开发指南加载到 agent 的上下文中。

注意

`/mcp-app-development` 在 Antigravity App 中可用。Antigravity CLI 和 Antigravity IDE 不渲染交互式 `ui://` MCP App 视图。

## 概述

`/mcp-app-development` 会在 Antigravity App 中运行一个内置[技能（skill）](https://antigravity.google/docs/skills)。运行该命令会在本次对话的剩余时间内向 agent 提供完整的 Antigravity MCP Apps 参考，使其按照确切的宿主要求进行搭建和调试：

*   **UI 资源与打包（UI resources and bundling）**：单文件 `ui://` HTML 资源（`text/html;profile=mcp-app`）、默认拒绝（default-deny）的 CSP 白名单，以及 `@modelcontextprotocol/ext-apps` 桥接配置。
*   **Antigravity 入口点**：`_meta["com.google.antigravity/ui"]` 下的内联聊天卡片、侧边面板（`aux_pane`）和整页（`global`）入口。
*   **主题与宿主动作**：宿主 CSS 变量、`tools/call`、`ui/message`、`ui/update-model-context` 和 `com.google.antigravity/toggle-aux-pane`。
*   **插件打包与调试**：带 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}` 的 `mcp_config.json`、`plugin.json`，以及空白 frame 或 CSP 拦截的故障排查。

当你要求它构建或调试 MCP App 时，agent 也可以自动加载此技能。在提示词前加上 `/mcp-app-development` 可确保该技能在第一轮就加载。

## 运行 `/mcp-app-development`

在消息框中输入 `/mcp-app-development`，后接你的请求，或输入 `/` 并从菜单中选择 **mcp-app-development**：

```prompt
/mcp-app-development Build an MCP App plugin for Antigravity that tracks release checklist items inline in chat and in a side panel board using @modelcontextprotocol/ext-apps.
```

```prompt
/mcp-app-development Add a full-page global entrypoint and host theme CSS variables to my existing MCP App plugin.
```

```prompt
/mcp-app-development Debug why my inline MCP App step renders blank and check my CSP resourceDomains and resources/read MIME type.
```

## 后续步骤

探索相关文档：

*   **[MCP Apps](https://antigravity.google/docs/mcp-apps)**：MCP App 界面、Antigravity 扩展和宿主机限制的概览。
*   **[MCP Apps 概览](https://modelcontextprotocol.io/extensions/apps/overview)**：`modelcontextprotocol.io` 上的概念与架构。
*   **[`@modelcontextprotocol/ext-apps` API 参考](https://apps.extensions.modelcontextprotocol.io/api/)**：客户端和服务器 SDK 文档。
*   **[构建插件](https://antigravity.google/docs/build-plugins)**：打包 `plugin.json`、`mcp_config.json` 和技能，并发布到 Marketplace。
*   **[自定义命令（`/agy-customizations`）](https://antigravity.google/docs/commands/agy-customizations)**：加载规则、技能、插件、钩子和 MCP 服务器的通用自定义参考。
*   **[斜杠命令概览](https://antigravity.google/docs/slash-commands)**：浏览所有可用的斜杠命令。
