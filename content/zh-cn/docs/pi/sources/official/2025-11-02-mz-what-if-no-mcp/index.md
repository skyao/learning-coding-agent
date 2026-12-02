---
title: "如果根本不需要 MCP 呢？"
linkTitle: "作者：不用 MCP，用 Bash"
date: 2025-11-02
originalTitle: "What if you don't need MCP at all?"
sourceUrl: "https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/"
author: "Mario Zechner"
publisher: "mariozechner.at（Mario Zechner 个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [pi]
dateNote: "date 取文章页显示的日期。"
---

{{< source-info >}}

**收录说明**：Pi 作者 Mario Zechner 的个人博客；作者是 Pi 的维护者，按 tracking.md 归 official。文章写于 Pi 公开介绍（2025-11-30）之前，文中用的 agent 是 Claude Code，没有提到 Pi。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题、日期行、开头的「Table of contents」目录和页尾的隐私声明。Hacker News 抓取演示视频（原为带封面图的链接）改为视频占位行。原文存为 original.md。待翻译。

**内容摘要**：Mario Zechner 认为许多流行的 MCP 服务器为了覆盖所有场景，工具多、描述长，占用大量上下文，难以扩展，返回结果也必须经过 agent 的上下文才能落盘或组合。他以浏览器 DevTools 为例：Playwright MCP 有 21 个工具、占 13.7k tokens（Claude 上下文的 6.8%），Chrome DevTools MCP 有 26 个工具、占 18.0k tokens（9.0%）。他的替代做法是几个基于 Puppeteer Core 的 Node.js 脚本（start、nav、eval、screenshot），只用一份 225 tokens 的 README 告诉 agent 如何通过 Bash 调用，并演示新增 pick 和 cookies 两个工具。最后介绍跨项目复用的方式：把工具目录用 alias 加入 PATH，在 Claude Code 中用 `/add-dir` 加入该目录、按需 `@README.md` 引入，他称这比 skills 的自动发现更可靠，且适用于任何编程智能体。

**保留理由**：已收的「What I learned building an opinionated and minimal coding agent」只给出 Pi 不内置 MCP 的结论，这篇是背后的原始论证，有具体的工具数与 token 数和「CLI 脚本 + README」替代方案的完整实现，可与后来 Earendil 的「You Said No MCP」对照。
