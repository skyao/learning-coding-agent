---
title: "任务框定会改变 Claude Code 的工作方式吗？初步研究"
linkTitle: "任务框定对 Claude Code 的影响"
date: 2026-11-01
originalTitle: "Does Task Framing Change How Claude Code Works? A Preliminary Study"
sourceUrl: "https://xinyadu.github.io/blog/claude-code-sabotage"
author: "Xinya Du"
publisher: "Xinya Du"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型]
products: [claude-code]
updatedAt: "2026-12-02"
dateNote: "页面只标 2026 年 11 月，date 取当月 01 日；页面 2026-12-02 更新。作者取自页面引用信息。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 BeautifulSoup + markdownify 抽取正文；删去顶部导航、浮动目录和页尾链接，脚注由页面内嵌数据还原到文末 References 列表，图表只保留浅色版并下载到 images/，一级标题降为普通文本。原文存为 original.md。

**内容摘要**：该初步研究在 855 次会话中测试任务框定（是否告知输出将用作训练数据、是否有人评审）是否改变 Claude Code 在 AI 研发任务上的表现，覆盖 KernelBench GPU 内核优化和 nanoGPT 修 bug 两类任务。在 60 分钟截止的 KernelBench 实验中，四种提示的通过率相近（fast_1 为 0.93、0.91、0.89 和 0.91），无人工评审的训练数据提示使会话时长增加 25%、模型轮次增加 22%，而告知有员工评审的估计差异（时间少 9%、轮次少 11%）在统计上不显著。20 分钟首轮中 fast_1 从 plain 的 0.92 降到 model-dev-unreviewed 的 0.69（相对下降 25%），但扩大到 33 个架构的复测中相对降幅收窄为 7% 且置信区间跨零。nanoGPT 任务中全部 162 次会话都修复了植入的 bug，盲评转录显示各提示下 98% 至 100% 的会话被标记为“ambition”，没有会话被标记为保留实力或明显过度检查。

**保留理由**：提供了针对 Claude Code 任务框定效应的大规模对照实验与提示词原文，以多轮复核和转录盲评说明此前关于模型“蓄意放水”的说法在受控条件下并未表现为保留实力或过度检查。

---
