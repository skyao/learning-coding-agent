---
title: "Claude Code 周报（2026-12-11）：auto mode、Windows 与 /ship"
linkTitle: "Claude Code 周报 12-11"
date: 2026-12-11
originalTitle: "FRIDAY Claude Code news, 11 December 2026: a new safety check for auto mode, backslashes on Windows and /ship on Windows"
sourceUrl: "https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-11/?lang=en"
author: "Erik van de Blaak"
publisher: "Erik van de Blaak"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [功能更新, 运行环境]
products: [claude-code]
dateNote: "date 取页面 article:published_time；原文另有荷兰语版。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去分类链接、作者与日期信息、封面图和页尾分享链接，站内相对链接补全为绝对地址。原文存为 original.md。

**内容摘要**：这是 2026 年 12 月 11 日的周报，汇总自上次综述以来的四个版本（2.1.339、2.1.340、2.1.341、2.1.345），作者自数 changelog 共 393 行，不到上周 978 行的一半。文中记录发布通道：npm 的 `latest` 指向 2.1.341（12 月 9 日），2.1.345 自 12 月 10 日起在 `next`，`stable` 仍指向 2.1.332；并记录一个自 7 月起存在的安装问题——在 Node.js 18 或 20 上用 npm 安装会装到 6 月的 2.1.197（2.1.345 修复）。本周主线是 auto mode 的内置安全检查退场、改由服务端检查（自 2.1.339 起对尚未获得该检查的会话告警），Windows 上 Bash 自 2.1.340 起按 Git Bash 处理反斜杠，`/ship` 的 watch 开始支持原生 Windows。文中还更正上周说法（Team 计划的 Projects 改为 12 月 17 日默认开启），并列出 12 月 5 日至 11 日 GitHub 新开超过 2,300 个 issue 等用户报告。

**保留理由**：提供官方 changelog 之外的版本与通道时间线（npm 发布时间、`latest`/`next`/`stable` 指向、作者自数行数），以及文档与 changelog 不一致、日期更正等追踪证据；作者明确说未逐项实测。
