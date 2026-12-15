---
title: "Gemini 4 Hydrogen 与 Orchestrator"
linkTitle: "Hydrogen 与编排器"
date: 2026-11-12
originalTitle: "Gemini 4 Hydrogen and Orchestrator"
sourceUrl: "https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [模型, Agent 循环, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 推出 Gemini 4 Hydrogen，并在模型下拉中新增 Orchestrator 选项，将 Hydrogen 与 Gemini 4 Carbon 等模型组合，以平衡质量、效率与延迟。Orchestrator 在单个任务轨迹中让 Carbon 与 Hydrogen 动态双向交接：Carbon 可先以只读方式探索依赖、解决歧义并制定计划，Hydrogen 负责写代码、更新包和跑测试，遇阻再交回 Carbon。原文称在 Terminal-Bench 4.1 上 Orchestrator 达到接近 Carbon 的任务成功率，同时平均少消耗 24% 配额、快 19%。Hydrogen 单独使用在 Artificial Analysis Intelligence Index 得 51（Argon 为 50，最高设置 54），Terminal-Bench 4.1 得 57%（3.8 Flash 为 18.2%），并新增 xhigh 思考档位；Gemini 4 Hydrogen 向付费 Google AI Pro 与 Ultra 订阅者推出，Orchestrator 向这两类订阅者开放。

**保留理由**：给出 Orchestrator 的动态双向模型交接机制、Terminal-Bench 4.1 上的 24% 配额与 19% 速度数据，以及 Hydrogen 的基准分数和 xhigh 档位。

---
