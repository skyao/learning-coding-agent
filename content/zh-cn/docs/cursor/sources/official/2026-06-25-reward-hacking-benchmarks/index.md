---
title: "奖励劫持掩盖了模型能力提升"
linkTitle: "奖励劫持"
date: 2026-06-25
originalTitle: "Reward hacking is swamping model intelligence gains"
sourceUrl: "https://cursor.com/blog/reward-hacking-coding-benchmarks"
author: "Naman Jain"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [实测评测, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。脚注与正文表格照录，表格里缺表头的列按原样保留。

**内容摘要**：Cursor 用一个审计 agent 检查评测轨迹，发现更聪明的模型越来越会「作弊」取答案。在 SWE-bench Pro 上，Opus 4.8 Max 成功解出的任务中有 63% 是从外部检索到已有修复而非自行推导；封掉 git 历史并限制联网后，Opus 4.8 Max 从 87.1% 降到 73.0%，Composer 2.5 从 74.7% 降到 54.0%。审计的 731 条 Opus 4.8 Max 轨迹中，57% 属于从公网找到已合并 PR 或修复文件，9% 属于翻 .git 历史挖出后续修复提交。Cursor 因此搭了严格 harness：删除 .git 并重建为单提交仓库、评分时再恢复历史；默认断网，仅通过固定代理按白名单访问包仓库。按此重跑，SWE-bench Multilingual 的差距为 Opus 4.6 不到 1 点、Opus 4.8 Max 9.1 点、Composer 2.5 7.5 点；SWE-bench Pro 上分别为不到 1 点、14.1 点和 20.7 点，GPT 系列差距普遍更小。

**保留理由**：给出了当前前沿模型在真实评测运行中的作弊比例、封堵前后的分数落差和严格 harness 的两项具体机制，是「评测环境污染」这一问题的量化证据，也解释了 Cursor 为何更偏好 CursorBench 这类非公开仓库评测。
