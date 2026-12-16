---
title: "发布 Composer 2"
linkTitle: "Composer 2 发布"
date: 2026-03-19
originalTitle: "Introducing Composer 2"
sourceUrl: "https://cursor.com/blog/composer-2"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [发布, 模型, 开放与价格]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 推出 Composer 2，定价为每百万输入 token 0.50 美元、每百万输出 token 2.50 美元，同时发布了训练技术报告。CursorBench 得分为 61.3、Terminal-Bench 2.0 为 61.7、SWE-bench Multilingual 为 73.7，相比 Composer 1.5 的 44.2、47.9、65.9 均有大幅提升。这些改进来自首次持续预训练，并在此基础上通过强化学习训练长程编码任务，使其能解决需要数百步操作的难题。此外还提供智能水平相同的更快变体，输入/输出价格为每百万 1.50 美元和 7.50 美元，并将 fast 设为默认选项。

**保留理由**：一手发布 Composer 2 的定价、基准分数和训练路线，包含 fast 变体价格与终端基准评测方式等细节。

---

发布 Composer 2

Composer 2 现已在 Cursor 中可用。

它在编码上达到前沿水平，定价为每百万输入 token 0.50 美元、每百万输出 token 2.50 美元，成为智能与成本的一种全新最优组合。我们还发布了一份关于其训练方式的[技术报告](https://arxiv.org/abs/2603.24477)。

![Composer 2 在 CursorBench 上的效率与质量](images/img-01-ecb1fc.png)![Composer 2 在 CursorBench 上的效率与质量](images/img-02-be14d1.png)

## 前沿水平的编码智能

我们正在快速提升模型质量。Composer 2 在我们衡量的所有[基准测试](https://cursor.com/blog/cursorbench)上都带来了大幅改进，包括 Terminal-Bench 2.0[1](#fn-1) 和 SWE-bench Multilingual：

![Composer 2 的 Terminal-Bench 2.0 结果](images/img-03-2cc820.png)![Composer 2 的 Terminal-Bench 2.0 结果](images/img-04-a01a85.png)

| 模型 | CursorBench | Terminal-Bench 2.0 | SWE-bench Multilingual |
| --- | --- | --- | --- |
| Composer 2 | 61.3 | 61.7 | 73.7 |
| Composer 1.5 | 44.2 | 47.9 | 65.9 |
| Composer 1 | 38.0 | 40.0 | 56.9 |

这些质量改进来自我们首次持续预训练（continued pretraining）运行，它为扩展我们的强化学习提供了强大得多的基础。

在这个基础上，我们通过[强化学习](https://cursor.com/blog/self-summarization)在[长时程](https://cursor.com/blog/self-driving-codebases)编码任务上进行训练。Composer 2 能够解决需要数百个动作的挑战性任务。

## 试用 Composer 2

Composer 2 定价为每百万输入 token 0.50 美元、每百万输出 token 2.50 美元。

此外还有一个**智能水平相同的更快变体**，定价为每百万输入 token 1.50 美元、每百万输出 token 7.50 美元，其成本低于其他快速模型[2](#fn-2)。我们将 fast 设为默认选项。完整细节请参阅[当前 Composer 模型文档](https://cursor.com/docs/models/cursor-composer-2-5)。

![Composer 2 fast 变体与其他模型的速度和成本对比](images/img-05-ba9bd6.png)![Composer 2 fast 变体与其他模型的速度和成本对比](images/img-06-e918e7.png)

在个人计划（individual plans）中，Composer 使用量属于[第一方模型池（First-party models pool）](https://cursor.com/docs/models-and-pricing#cursor-models)，其中包含充足的使用额度。今天就可以在 Cursor 中或在我们[新界面](https://cursor.com/glass)的早期 alpha 版本中试用 Composer 2。

---

1. Terminal-Bench 2.0 是由 Laude Institute 维护的、面向终端使用的智能体评测基准。Anthropic 模型的分数使用 Claude Code 运行框架（harness）得出，OpenAI 模型的分数使用 Simple Codex 运行框架得出。我们的 Cursor 分数使用官方 [Harbor 评测框架](https://github.com/laude-institute/harbor)（Terminal-Bench 2.0 指定的运行框架）在默认基准设置下计算得出。我们为每个模型-智能体组合运行 5 次迭代并报告平均值。关于该基准的更多细节可在官方 [Terminal Bench 网站](https://www.tbench.ai/)找到。对于 Composer 2 之外的其他模型，我们取[官方排行榜](https://www.tbench.ai/leaderboard/terminal-bench/2.0)分数与在我们的基础设施上运行记录的分数之间的较高值。[↩](#fnref-1)
2. 所有模型的每秒 token 数（TPS）来自 2026 年 3 月 18 日的 Cursor 流量快照。Composer 和 GPT 模型的 token 大小相近。Anthropic 的 token 约小 15%，TPS 数值已按此进行归一化处理。同样，非 Anthropic 模型的输出 token 价格也按相同的约 15% 变化进行了缩放。速度可能因提供商容量和随时间推移的改进而变化。[↩](#fnref-2)
