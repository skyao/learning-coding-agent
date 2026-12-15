---
title: "选对 Claude Code 模型与 effort 的两条规则和两个习惯"
linkTitle: "选模型与 effort 的规则"
date: 2026-12-08
originalTitle: "2 Rules + 2 Habits to pick the right model"
sourceUrl: "https://jakobchristensen.com/case-files/the-talented-mr-sonnet/"
author: "Jakob Christensen"
publisher: "Jakob Christensen"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 实测评测, 开放与价格]
products: [claude-code]
updatedAt: "2026-12-11"
dateNote: "date 取页面 JSON-LD 的 datePublished；页面 2026-12-11 更新。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去系列编号、作者日期行、页内目录与「Relevant skills」链接，保留正文与文末测量说明，一级标题降为普通文本。原文页面的成本柱状图为 CSS 绘制，不是图片；抽取时句子标签粘连处按原文补上空格和换行。原文存为 original.md。

**内容摘要**：作者在 2026 年 12 月 5 日至 11 日于 Windows 10 上用 Claude Code 对 Claude Haiku 5.5、Sonnet 5.5、Opus 5.5 的 22 个有隐藏测试的编码任务共跑了 320 次。全部运行中 Opus 与 high effort 的 Sonnet 均未失败，Sonnet 解决 76/80、Haiku 解决 73/80；high effort 的 Sonnet 在完成任务的成本约为 Opus 的一半或更少（前 18 个任务 0.59 美元对 1.14 美元，四个更大任务 1.42 美元对 3.21 美元），且中位耗时更短（123 秒对 149 秒；296 秒对 417 秒）。与一个常见看法相反，Opus 每次运行的中位输出 token 为 11,316，高于 Sonnet 的 8,222。作者提出两条规则：有测试可验证的编码任务从 high effort 的 Sonnet 开始、测试失败再换 Opus，并计算先跑 Sonnet 失败再重跑 Opus 在 Sonnet 失败率超过约 42% 前更便宜；开放提问、规划和设计未纳入测量，作者仍用 Opus。

**保留理由**：基于 320 次带隐藏测试的实测给出了按完成任务成本和失败率选择 Haiku、Sonnet、high effort Sonnet 与 Opus 的具体规则、盈亏平衡点及可复现测试工具，而非只比较单 token 价格。

---
