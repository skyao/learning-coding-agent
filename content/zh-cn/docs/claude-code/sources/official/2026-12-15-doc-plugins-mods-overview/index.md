---
title: "文档：Mods 概览"
linkTitle: "Mods 概览"
date: 2026-12-15
originalTitle: "Mods overview"
sourceUrl: "https://code.claude.com/docs/en/plugins/mods/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：mod 是在 Claude Code 进程内运行的插件，由 JavaScript 或 TypeScript 事件处理器（hooks）组成，可在工具调用、提交提示词或界面绘制等事件发生时观察、改写或接管事件。mod 能绘制界面面板、介入工具调用或请求、添加无需 Claude 轮次即刻执行的 /command，并让同一文件中的 hooks 共享数据。Mods 默认开启，终端需 Claude Code v2.1.287 或更高版本，Desktop app 从 v2.1.286 起可用，但不适用于 Desktop 的 WSL 或 SSH 会话。安装命令为 /plugin install token-chart@your-org 或 claude plugin install token-chart@your-org，可在安装前用 claude plugin validate 列出 hooks 和 calls；mod 以用户权限运行且不受沙箱隔离，官方建议只安装信任来源的 mod。

**保留理由**：说明 mod 的定位与可做的事、安装和信任检查、启用/关闭方式、运行平台与版本要求，并列出内置 mod 以及与 settings hooks、skills、MCP server 的对比。
