---
title: "介绍 Codex 应用"
linkTitle: "Willison 谈 Codex 应用"
date: 2026-02-02
originalTitle: "Introducing the Codex app"
sourceUrl: "https://simonwillison.net/2026/Feb/2/introducing-the-codex-app/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [产品形态, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客（链接评论），作者发布前有几天的预览权限，文中大段引用官方公告。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、日期行和页尾侧栏。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者评论 OpenAI 新发布的 macOS 版 Codex 应用：它是 Codex CLI 之上的界面，新增对 skills 的一等支持和用于定时任务的 Automations。应用用 Electron 和 Node.js 构建，Automations 的状态存在 SQLite 数据库里（作者列出了 automation_runs、automations、inbox_items 等表）；Automations 目前只在电脑开机时运行，云端版本「coming soon」。作者转述 OpenAI 的 Alexander Embiricos 在 Hacker News 上的说法：Windows 版需要时间，因为 Windows 的沙箱原语较少。作者认为 Codex 与 Claude Code 一样，本质上是披着编程工具外衣的通用 agent harness。

**保留理由**：给出官方公告之外的实现细节（Electron、SQLite 表结构）和 Windows 版延迟原因的出处。
