---
title: "Composer 2 技术报告"
linkTitle: "Composer 2 报告"
date: 2026-03-27
originalTitle: "A technical report on Composer 2"
sourceUrl: "https://cursor.com/blog/composer-2-technical-report"
author: "Sasha Rush"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [模型, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Sasha Rush 介绍发到 arXiv 的 Composer 2 技术报告（编号 2603.24477），内容覆盖从开源基座 Kimi K2.5 继续预训练、再作大规模强化学习的完整训练过程，重点是尽量复刻真实的 Cursor 环境。文章称降低预训练损失能提升下游 RL 表现，RL 同时改善平均与 best-of-K 表现，说明模型在学新的解法而非只集中于已知路径。评测上，Composer 2 在 CursorBench 得 61.3，比 Composer 1.5 提升 37%，与最强前沿模型相当；公开基准上 SWE-bench Multilingual 73.7、Terminal-Bench 61.7，推理成本显著更低，在准确率与成本之间形成帕累托最优。基础设施部分提到 Blackwell GPU 上的低精度 MoE 训练 kernel、跨多个区域的完全异步 RL 流水线，以及内部计算平台 Anyrun（用于运行数十万个沙箱编码环境）。

**保留理由**：官方对 Composer 2 训练全流程与基础设施的索引性说明，给出 CursorBench 61.3、37% 提升等可引用数字，并指向完整 PDF 报告。
