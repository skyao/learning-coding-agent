---
title: "概览"
linkTitle: "Claude Code 概览"
date: 2026-12-02
originalTitle: "Overview"
sourceUrl: "https://code.claude.com/docs/en/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [产品形态, 扩展机制, 多智能体]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Claude Code 是读取代码库、编辑文件、运行命令并接入开发工具的智能体式编程工具，可在终端、IDE、桌面应用和浏览器中使用。页面列出典型用途：写测试、修 lint、处理合并冲突、创建提交和 PR、通过 MCP 连接外部工具、用 CLAUDE.md、skills 和 hooks 定制、并行运行多个智能体，以及 `claude -p` 管道脚本化和 CI 自动化。定时任务分云端定时任务（原 routines）、桌面定时任务和 `/loop` 三种。各交付形态连接同一个底层引擎，因此仓库的 CLAUDE.md、设置和 MCP 服务器在各处通用，会话可通过 Remote Control、`--teleport`、`/desktop` 等在不同形态间迁移。

**保留理由**：给出 Claude Code 在终端、IDE、桌面、网页和 SDK 之间共用同一引擎的交付形态，以及定时任务、Remote Control、Slack 等协作入口的清单，是梳理产品形态的总览。
