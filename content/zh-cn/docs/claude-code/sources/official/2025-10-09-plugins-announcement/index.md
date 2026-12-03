---
title: "用插件定制 Claude Code"
linkTitle: "Claude Code 插件"
date: 2025-10-09
originalTitle: "Customize Claude Code with plugins"
sourceUrl: "https://claude.com/resources/articles/claude-code-plugins"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 功能更新, 发布]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：插件是打包和分享 Claude Code 定制的轻量方式，可包含 slash commands、subagents、MCP servers 和 hooks 的任意组合。通过 /plugin 命令在 Claude Code 内安装，进入公开 beta，可按需开关，关闭不用的插件以减少系统提示词上下文和复杂度。任何人都可以创建并托管插件市场（marketplace）：只需一个带有 .claude-plugin/marketplace.json 的 git 仓库、GitHub 仓库或 URL，用 /plugin marketplace add 添加。文中列出的用例包括统一团队规范、支持开源用户、共享工作流、通过 MCP 连接内部工具；社区例子有一位工程师维护的 80 多个专门 sub-agent。插件在终端和 VS Code 中均可使用。

**保留理由**：说明插件作为 Claude Code 统一扩展打包格式的组成、分发方式（marketplace.json）和设计动机，是研究扩展机制的官方入口资料。
