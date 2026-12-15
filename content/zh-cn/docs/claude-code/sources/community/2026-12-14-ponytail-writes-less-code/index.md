---
title: "Ponytail 让 Claude Code 少写多少代码：480 次会话复现"
linkTitle: "Ponytail 480 次会话复现"
date: 2026-12-14
originalTitle: "Does Ponytail Make Claude Code Write Less Code? We Ran 480 Sessions to Find Out"
sourceUrl: "https://upstash.com/blog/ponytail-claude-code-benchmark"
author: "Ali Tarık Şahin"
publisher: "Upstash"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 实测评测, 开放与价格]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished；作者为 Upstash 软件工程师。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去日期、作者头像与链接、目录、页尾标签和「Previous post」，一级标题降为普通文本，站内相对链接补全为绝对地址，文中配图下载到 images/。原文存为 original.md。

**内容摘要**：Upstash 用 Claude Code 2.1.346（Claude Opus 5.5 默认 effort，启用 Bash）对 Ponytail 5.4.0 做了 480 次会话的独立复现，每个任务有/无技能各跑 5 次。在作者原有的 39 个任务上，开启 Ponytail 后代码量减少 56%、时间减少 42%、成本降低 31%，有自动检查的任务通过率为 133/135 对 134/135，总费用从 34.95 美元降到 18.11 美元（减少 48%）。按任务类型看，18 个可检查任务代码量减少 32%，21 个开放任务减少 69%；“添加日期选择器”的中位代码行数从 343 行降到 10 行，使用技能的 5 组运行均报告未做类型检查。三个失败的会话都来自同一任务（无技能失败 1/5，有技能失败 2/5），作者也指出结论只覆盖 Claude Code 与 Opus 5.5。

**保留理由**：提供了带 shell、独立云端箱体且包含 9 个未见任务的复现实验，量化了 Ponytail 在不同任务类型上的代码量、时间、成本与正确性差异，并记录了作者原基准未测的工具检查和失败案例。

---
