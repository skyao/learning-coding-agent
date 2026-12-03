---
title: "插件概览"
linkTitle: "插件概览"
date: 2026-12-02
originalTitle: "Plugins overview"
sourceUrl: "https://code.claude.com/docs/en/plugins/overview"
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

**内容摘要**：插件是一个目录，把 skills、agents、hooks、MCP 服务器等组件打包成一个单元，由 Claude Code 一次安装、加载；清单文件位于 `.claude-plugin/plugin.json`。插件通常来自 marketplace，即带 `.claude-plugin/marketplace.json` 的目录或仓库，只是目录而非托管商店；首次启动交互式终端会话时自动添加 Anthropic 官方 marketplace。marketplace 名称分官方、社区、第三方三层，任何一层的插件都能以用户权限运行代码。安装时可选用户、项目、本地三种作用域，启用的插件在每个会话中都会把可自动调用的 skill、agent 的名称和描述放入上下文，占用 token 和上下文窗口。云端会话不加载本地设置中的插件。

**保留理由**：说明插件作为扩展机制的打包单位、marketplace 的分层与安装作用域，以及插件对上下文和权限的成本，可用于研究扩展生态的分发方式。
