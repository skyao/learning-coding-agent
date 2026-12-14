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
translation: 已翻译
collectedAt: 2026-12-13
tags: [模型, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Sasha Rush 介绍发到 arXiv 的 Composer 2 技术报告（编号 2603.24477），内容覆盖从开源基座 Kimi K2.5 继续预训练、再作大规模强化学习的完整训练过程，重点是尽量复刻真实的 Cursor 环境。文章称降低预训练损失能提升下游 RL 表现，RL 同时改善平均与 best-of-K 表现，说明模型在学新的解法而非只集中于已知路径。评测上，Composer 2 在 CursorBench 得 61.3，比 Composer 1.5 提升 37%，与最强前沿模型相当；公开基准上 SWE-bench Multilingual 73.7、Terminal-Bench 61.7，推理成本显著更低，在准确率与成本之间形成帕累托最优。基础设施部分提到 Blackwell GPU 上的低精度 MoE 训练 kernel、跨多个区域的完全异步 RL 流水线，以及内部计算平台 Anyrun（用于运行数十万个沙箱编码环境）。

**保留理由**：官方对 Composer 2 训练全流程与基础设施的索引性说明，给出 CursorBench 61.3、37% 提升等可引用数字，并指向完整 PDF 报告。

---

Composer 2 技术报告

Sasha Rush

![Composer 2 技术报告](images/img-01-4bb642.png)

我们把一份关于 Composer 2 训练的技术报告[发布到了 arXiv](https://arxiv.org/abs/2603.24477)，Composer 2 是我们用于 agentic 软件工程的编码模型。该报告覆盖完整的训练过程，从在开源基座模型 Kimi K2.5 上继续预训练，到大规模强化学习，重点是尽量复刻真实的 Cursor 环境。

## 继续预训练与 RL

Composer 2 分两阶段训练：先在偏重代码的数据混合上继续预训练，以加深基座模型的编码知识；随后进行大规模强化学习，以提升端到端的 agent 表现。我们发现降低预训练损失能提升下游 RL 表现，更好的基础知识能可靠地转化为更好的 agent。

Composer 2 的 RL 训练在真实的 Cursor 会话中进行，使用的工具和 harness 与部署的模型相同，所针对的问题分布反映了开发者要求 Composer 做的全部工作范围。我们发现 RL 训练同时提升了平均表现和 best-of-K 表现，这表明模型在学习新的解题路径，而不只是集中于已知路径。

## 用 CursorBench 做真实场景评估

构建编码模型的一个核心挑战是，公开基准往往不能反映开发者实际做的工作。任务被过度指定，解法狭窄，代码库很小。

我们根据工程团队的真实编码会话构建了 [CursorBench](/blog/cursorbench)。它包含提示词简短、含义模糊的任务，其解法需要跨许多文件、数百行的改动。我们在整个训练和评估中使用 CursorBench，让模型与真实问题保持一致。

## 性能

在 CursorBench 上，Composer 2 得分 61.3，比 Composer 1.5 提升 37%，与最强的前沿模型相比具有竞争力。在公开基准上，Composer 2 在 SWE-bench Multilingual 上得 73.7，在 Terminal-Bench 上得 61.7。它以显著低于同类模型的推理成本达到这一水平，在交互式开发者工作流的准确率与成本之间形成帕累托最优的权衡。

![Composer 2 在 CursorBench 上的效率与质量](images/img-02-ecb1fc.png)![Composer 2 在 CursorBench 上的效率与质量](images/img-03-be14d1.png)

![Composer 2 快速变体与其他模型的速度和成本对比](images/img-04-ba9bd6.png)![Composer 2 快速变体与其他模型的速度和成本对比](images/img-05-e918e7.png)

## 基础设施

训练 Composer 2 需要大量基础设施开发，包括为在 Blackwell GPU 上高效训练 MoE 而写的自定义低精度 kernel、横跨多个区域的完全异步 RL 流水线，以及我们用于运行数十万个沙箱编码环境的内部计算平台 Anyrun。报告覆盖了整个全栈，包括我们的权重同步方法、容错和环境保真度。

报告对这一切有更多细节，包括训练配方的消融实验、我们塑造 agent 行为的方法，以及评估套件的设计。

感谢 Kimi K2.5、Ray、ThunderKittens、PyTorch 背后的团队，以及更广泛的开源社区。我们还要感谢 Fireworks 和 Colfax 的合作与伙伴关系。

在[这里](https://cursor.com/resources/Composer2.pdf)阅读完整技术报告。
