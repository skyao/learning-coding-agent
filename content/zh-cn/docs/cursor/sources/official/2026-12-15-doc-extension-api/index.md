---
title: "Extension API 参考"
linkTitle: "Extension API 参考"
date: 2026-12-15
originalTitle: "Extension API reference"
sourceUrl: "https://docs.grok.com/build/agents-window/extension-api"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok Build 在 vscode.cursor 下暴露扩展 API，供 VS Code 扩展以编程方式注册 MCP 服务器和插件路径，而无需编辑配置文件。MCP 命名空间提供 registerServer(config) 与 unregisterServer(serverName)，支持 RemoteServerConfig（url 与可选 headers）和 StdioServerConfig（command、args、env）两类配置，用于企业环境、工具引导和自动化设置流程。插件命名空间提供 registerPath(path) 与 unregisterPath(path)，用于运行时注册插件目录；.cursor-plugin/plugin.json 清单可选，缺省时通过文件夹自动发现读取 rules/、skills/、agents/、commands/、mcp.json 和 hooks/hooks.json。页面给出类型定义 declare module 块以及 HTTP/SSE、stdio、Node.js MCP 服务器和捆绑插件目录、工作区相对路径等示例。

**保留理由**：提供 vscode.cursor 扩展 API 的 TypeScript 类型定义、函数签名、配置类型和各场景调用示例。

---
