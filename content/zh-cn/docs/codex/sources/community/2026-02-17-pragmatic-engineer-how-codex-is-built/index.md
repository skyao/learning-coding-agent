---
title: "Codex 是怎样构建的"
linkTitle: "Codex 是怎样构建的"
date: 2026-02-17
originalTitle: "How Codex is built"
sourceUrl: "https://newsletter.pragmaticengineer.com/p/how-codex-is-built"
author: "Gergely Orosz"
publisher: "The Pragmatic Engineer"
language: en
fidelity: 节选
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 协作流程, 扩展机制, 商业与规模]
products: [codex]
dateNote: "date 取 Substack 接口的 post_date。付费文章，只取得公开的前四节（第 4 节开头即被截断）。"
---

{{< source-info >}}

**收录说明**：Gergely Orosz 的付费通讯 The Pragmatic Engineer，基于对 Codex 负责人 Thibault Sottiaux 等人的采访。付费文章，直接下载网页只取得公开部分（前三节与第四节开头），用 extract.py 抽取；删去署名、日期与「Paid」标记，在截断处注明「（以下内容无法获取）」。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：文章开头称每周有超过一百万开发者使用 Codex，用量自 1 月初增长 5 倍。故事线：2024 年秋 OpenAI 把自主软件工程师定为 2025 年的首要目标，Codex Web 做云端异步、Codex CLI 做本地迭代，CLI 于 2025 年 4 月公布。团队解释了 Codex CLI 选 Rust 的理由（性能、正确性、工程文化、依赖少），并把核心循环描述为一个状态机，有 compaction 机制和默认限制网络与文件系统的沙箱。团队估计 Codex 应用超过 90% 的代码由 Codex 生成，工程师通常同时跑 4 至 8 个 agent，内部有 100 多个 skills，并采用分级的代码评审。

**保留理由**：团队访谈给出官方文档没有的内部做法：Rust 选型理由、compaction、内部 skills 与分级代码评审。
