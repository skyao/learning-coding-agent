---
title: "发布 Composer 1.5"
linkTitle: "Composer 1.5"
date: 2026-02-09
originalTitle: "Introducing Composer 1.5"
sourceUrl: "https://cursor.com/blog/composer-1-5"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 模型]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 发布新一代编程模型 Composer 1.5，它在同一预训练模型上把强化学习规模扩大了 20 倍，后训练算力甚至超过基础模型的预训练算力。Composer 1.5 是思考模型，会生成思考 token 推理代码库并规划步骤，同时训练成在简单问题上少思考、快速响应，在困难问题上持续思考。模型还具备自我总结能力，在上下文耗尽时生成摘要以继续探索，并可通过递归多次触发。文中附有内部基准和 Terminal-Bench 2.0 的结果对比。

**保留理由**：记录了 Composer 1.5 的强化学习扩展方式、思考与自我总结机制，以及基准测试和评测脚注说明。

---

发布 Composer 1.5

几个月前，我们发布了首个智能体编码模型 [Composer 1](https://cursor.com/blog/composer)。自那以后，我们在模型的编码能力方面取得了显著改进。

我们的新版本 Composer 1.5 在用于日常的速度和智能之间取得了有力平衡。Composer 1.5 是在同一预训练模型上把强化学习（reinforcement learning）规模扩大 20 倍构建的。Composer 1.5 后训练所用的算力甚至超过了预训练基础模型所用的算力。

随着规模扩大，我们看到编码能力持续提升。用我们针对真实世界编码问题的内部基准测试衡量，我们发现该模型很快超越 Composer 1，并且性能继续攀升。提升在具有挑战性的任务上最为显著。

![](images/img-01-c373b7.png)![](images/img-02-610200.png)

Composer 1.5 是一个思考模型（thinking model）。在回应用户查询的过程中，模型会生成思考 token 来推理用户的代码库并规划下一步。我们发现这些思考阶段对模型的智能至关重要。同时，我们希望让 Composer 1.5 在日常使用中保持快速和交互性。为取得平衡，模型被训练成在简单问题上以最少的思考快速响应，而在困难问题上会持续思考直到找到令人满意的答案。[1](#fn-1)

![Composer 1.5 在 Terminal-Bench 2.0 上的基准测试结果](images/img-03-99cd68.png)![Composer 1.5 在 Terminal-Bench 2.0 上的基准测试结果](images/img-04-b8702d.png)

为处理运行时间更长的任务，Composer 1.5 具备自我总结能力。这使模型即使在可用上下文耗尽时也能继续探索解决方案。我们将自我总结作为 RL 的一部分训练进 Composer 1.5，在训练中当上下文耗尽时要求它生成有用的摘要。在困难样例上这可能递归触发多次。我们发现，自我总结使模型能够在上下文长度变化时保持其原有准确率。

Composer 1.5 是比 Composer 1 强大得多的模型，我们推荐将其用于交互式使用。它的训练表明，面向编码的 RL 可以持续扩展，并带来可预测的智能提升。

在[这里](https://cursor.com/blog/increased-agent-usage)了解更多关于 Composer 1.5 定价的信息。

---

1. Terminal-Bench 2.0 是由 Laude Institute 维护的、面向终端使用的智能体评测基准。Anthropic 模型的分数使用 Claude Code harness（运行框架）得出，OpenAI 模型的分数使用 Simple Codex 运行框架得出。我们的 Cursor 分数使用官方 [Harbor 评测框架](https://github.com/laude-institute/harbor)（Terminal-Bench 2.0 指定的运行框架）在默认基准设置下计算得出。我们为每个模型-智能体组合运行 2 次迭代并报告平均值。关于该基准的更多细节可在官方 [Terminal Bench 网站](https://www.tbench.ai/)找到。对于 Composer 1.5 之外的其他模型，我们取[官方排行榜](https://www.tbench.ai/leaderboard/terminal-bench/2.0)分数与在我们的基础设施上运行记录的分数之间的较高值。[↩](#fnref-1)
