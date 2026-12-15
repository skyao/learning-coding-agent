---
title: "Copilot Fusion：编程智能体排名第一，成本只有三分之一"
linkTitle: "Copilot Fusion 登顶"
date: 2026-12-07
originalTitle: "Copilot Fusion: #1 among coding agents, at one-third the cost"
sourceUrl: "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/"
author: "GitHub Staff"
publisher: "GitHub"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, Agent循环, 实测评测, 开放与价格]
products: [claude-code, antigravity]
dateNote: "date 取页面 article:published_time（2026-12-07T16:54:29Z）。"
---

{{< source-info >}}

**收录说明**：GitHub 官方博客（GitHub Staff），介绍 Copilot Fusion 的多模型路由与基准结果。直接下载网页，用 extract.py 抽取 `main`；删去页首标题、作者行、头图、分享按钮、文末「Meet the team」团队头像与简介以及社区引导句；保留正文内 3 张图表并下载到 images/，其中 1 张超过 600 KB 已压缩。原文存为 original.md。文中的 GitHub Copilot、Devin 等不在跟踪清单中，按 industry 收录（正文实际讨论 Claude Code、Antigravity CLI）。已翻译。

**内容摘要**：GitHub Copilot Fusion 脱胎于研究预览项目 Project HydraFusion，现已在所有 Copilot 套餐中正式可用，用户可选择 Standard、High 或 Max 三档投入级别，系统在每一轮决定使用哪些模型、如何协作以及各模型的推理投入程度。它为每轮选择一种计划（工作流模式加每个角色的模型与推理强度），工作流模式包括 Single、Cascade（由只读评判模型按 1 到 5 分打分，3 分及以上接受草稿）和 Critique（最多由来自不同模型家族的三个评审模型审阅）。在 Artificial Analysis Coding Agent Index v2.1 上，Copilot Fusion Max 在 17 个智能体中排名第一，得分 60，每任务成本 $4.13（原文称约为 Claude Code 搭配 Claude Opus 5.5 (max) 每任务成本的三分之一）；在 Terminal-Bench 4.1 上以 71.2% 的解决率排名第一，比 Claude Opus 5.5 (max) 和 Claude Fable 5.2 (max) 高 5.4 个百分点，总评测成本 $2.0k，对比 $4.7k 和 $16.5k。原文还介绍了提示缓存成本（早期遥测中仅约十分之一同模型轮次有完整缓存命中，默认保留根模型使根模型切换率从 52% 降到 37% 的轮次）、线上实验（基于近期消息的会话中重新路由使流失降低 10.5%、成本高 7%）、策略即版本化数据、健康感知计划等生产设计，以及 AT&T 首席软件工程师 Hari Pokhrel 的引语。Copilot Fusion 按所用各模型的标准费率计费，至 2026 年 12 月 31 日付费套餐可享这些模型成本 30% 折扣。

**保留理由**：这是 GitHub 官方对 Copilot Fusion 多模型编排机制的详细说明，包含逐轮路由、Single/Cascade/Critique 工作流、缓存与切换成本、线上实验数据等一手细节。文章同时给出 Artificial Analysis Coding Agent Index v2.1 和 Terminal-Bench 4.1 的官方及独立评测数字（截至 2026 年 12 月 4 日）和定价优惠说明。

---

Copilot Fusion 为智能体编程任务的每一回合选择模型、工作流和推理强度。以下是我们如何构建它，以及它如何在 Artificial Analysis Coding Agent Index 上排名第一。

一个长达一小时的编程任务可能需要数百次模型调用。其中大多数是例行公事：读一个文件、运行一个测试、修一个 import。少数调用决定了任务是否成功。把每次调用都发给能力最强的模型，你会为例行调用付出过高代价。把每次调用都发给高效模型，困难的部分可能会失败。工程难题在于逐个回合区分它们，同时让这个决策的成本不超过它节省的开销。

这正是 GitHub Copilot Fusion 旨在解决的问题。在独立的 Artificial Analysis Coding Agent Index 上，**Copilot Fusion Max 排名第一，其每任务成本约为 Claude Code 搭配 Claude Opus 5.5 (max) 的三分之一**。在 Terminal-Bench 4.1 上，Copilot Fusion Max 取得 71.2% 的解决率，领先前沿模型 Opus 5.5 和 Fable 5.2 达 5.4 个百分点，同时成本比 Fable 5.2 低 88%，比 Opus 5.5 低 57%。

Copilot Fusion 诞生于我们的研究预览项目 [Project HydraFusion](https://github.blog/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/)，现在已在所有 Copilot 套餐中正式可用。你选择一个投入级别（Standard、High 或 Max）。在每一回合，Copilot Fusion 决定使用哪些模型、它们如何协作，以及每个模型应该思考多深。

你应该选择哪个级别？日常编辑、提问和快速修复使用 Fusion Standard。大多数功能开发和调试使用 Fusion High。把 Fusion Max 留给耗时的多步骤工作，例如大型重构、迁移或困难的终端任务，在这些场景中做对比成本更重要。无论选择哪个级别，Copilot Fusion 仍会逐回合调整，因此简单的步骤保持便宜。

## 每回合一个工作流
在智能体编程中，你问题的最佳答案可能涉及不止一个模型。Copilot Fusion 不是为每个提示词挑选单一模型，而是挑选一个计划：一种工作流模式，加上其中每个角色对应的模型和推理强度。

- **Single（单一）：** 一个模型处理该回合。大多数回合在这里结束。
- **Cascade（级联）：** 一个高效模型尝试完成任务，然后一个只读评判模型给结果打 1 到 5 分。3 分及以上接受草稿。更低的分数会把工作交给更强的模型来修复。
- **Critique（评审）：** 一个模型起草，最多三个来自不同模型家族的评审模型审阅草稿，然后原始模型进行修订。

把每个角色的模型和推理强度计算在内，有数万种可能的计划。投入级别让这个空间变得可控。每个级别是一个成本权重加上一组允许的计划：Fusion Standard 允许少量高效计划，Fusion High 是很好的折中，而 Fusion Max 开放了 150 多种计划，包括以最高推理强度运行的最强模型。在一个级别内，Copilot Fusion 会给该回合的需求评分，并沿着一张有序决策表选择计划。

![示意图：你的提示词在 Copilot Fusion 中如何从路由流经编排，再进入 single、cascade 或 critique，最后得到结果。](images/img-01-0bd3b5.png)

*图 1。Copilot Fusion 的工作方式：路由评估该回合需要什么，投入级别的决策表为每个角色选择工作流、模型和推理强度。*

## 切换模型是有代价的
提供方会缓存每个模型处理过的对话，并按新鲜价格的约十分之一为缓存读取计费。把一个长会话转移到不同的模型会重新计费其整个历史。

多模型系统中的隐藏成本是提示缓存。我们的早期遥测显示，对于某个模型家族，大约只有十分之一的同模型回合以完整缓存命中开始，而该模型单独运行时这一比例接近十分之九。原因是工作在不同角色之间转移时，对话前缀发生了变化。这让缓存稳定性成为一项设计约束：

- **一个根模型拥有对话。** 评判者和评审者阅读工作并返回反馈。它们不接管主上下文。
- **默认保持。** 对于后续回合，Copilot Fusion 优先选择最接近、保留当前根模型和工作流形态的计划。在一次线上实验中，默认保持根模型将根模型变更从 52% 的回合降到 37%。
- **只在划算时才切换。** 切换的成本随历史长度和当前模型缓存的预热程度而增长。当任务确实发生变化时，例如从快速修复变成横跨多个部分的这次重构，Copilot Fusion 会重新路由，否则保持不动。

基于对话而不仅仅是最后一条消息进行路由，会带来差别。在 Copilot CLI 的一次线上升路由实验中，结合用户近期消息在会话期间重新检查任务，与每会话只路由一次相比，用户流失降低了 10.5%，代价是成本高 7%。

Copilot Fusion Max 在 Artificial Analysis 指数上的 95% 缓存命中率在前五名智能体中并列最佳，尽管它会在模型之间转移工作。

## 为生产而构建
路由策略必须在真实工作中大规模经得起考验。一些选择让 Copilot Fusion 保持可靠：

- **策略即数据。** 每个投入级别的决策表都是一个有版本管理的文件，在启动时根据已知的能力维度、阈值、模式和模型进行校验。我们无需改动代码即可发布和回滚策略变更，而且每次路由决策都有标记，因此我们可以看出是哪条规则触发了。
- **健康感知计划。** 在计划发出之前，其中的每个模型都会对照用户的访问权限、端点可用性以及实时健康信号（如错误率和容量）进行检查。如果级联或评审计划中的某个模型不健康，请求会回退到一个由经过微调的排序器选出的健康单一模型（排序器会权衡任务需求与各模型的优势和成本），而不是失败。
- **管理员控制。** 管理员决定 Copilot Fusion 可以使用哪些模型，每个计划都遵守该列表。
- **可观测的回退。** 每个被跳过的模型和每次回退都会被记录和计数，因此即使使用者从未察觉，性能下降对我们也是可见的。

## 我们在构建 Copilot Fusion 中学到了什么
每个设计决策都以测量为依据。我们基于在不同计划下进行的数万次编程任务智能体运行来做出决策。每次运行都记录了任务是否解决以及花费多少。我们还回放了真实的 Copilot 流量，以了解大规模下的成本。每个投入级别都必须在质量和成本两方面优于之前的策略。有三点教训格外突出：

- **在任务长且可验证的场景中，工作流胜出。** 在耗时的多步骤终端任务上，我们测量的每一种成本-质量最优配置都是多模型工作流。在多回合对话任务上，没有工作流能胜过最好的单一模型。因此 Copilot Fusion 将大多数回合作为 Single 运行，把级联和评审留给检查能改变结果的工作。
- **学习在规则配置不足时帮助最大。** 学习型规划器胜过我们手写规则的地方，主要是在规则把任务派给了过弱模型的时候。这向我们显示了应该修正规则的地方，以及学习下一步会在哪里带来收益。
- **针对用户的体验进行优化。** 一个离线表现很强的学习型路由在线上反而失去了互动，因为它的奖励忽略了配额效应。现在每个候选策略都必须在真实流量上经得起考验。

## 独立数字
[Artificial Analysis](https://artificialanalysis.ai/agents/coding-agents?routers=true) 在其自有基础设施上评估完整的编程智能体（模型加 harness），使用每个智能体的公开客户端。其 Coding Agent Index v2.1 对 Terminal-Bench 4.1、FrontierCode-AA 2.0 和 SWE-Atlas-QnA-AA 赋予相同权重，并在得分旁报告每任务成本（按 API 标价，包括缓存）、tokens 和时间。这对编排器很重要：一个调用多个模型的系统很容易用额外支出来换取质量。

Copilot Fusion Max 在 17 个智能体中排名第一，得分为 60，在前五名中每任务成本最低。

| 智能体 | 指数 | 每任务成本 | 每任务 tokens | 每任务时间 |
| --- | --- | --- | --- | --- |
| GitHub Copilot Fusion Max | 60 | $4.13 | 7.7M | 30 min |
| Antigravity CLI, Gemini 4 Neon (xhigh) | 59 | $6.86 | 13.8M | 31 min |
| Claude Code, Claude Fable 5.2 (xhigh) | 58 | $15.47 | 9.8M | 53 min |
| Devin Fusion, Claude Opus 5.5 (max) + GPT-6 Luna (high) | 58 | $8.75 | 12.4M | 55 min |
| Claude Code, Claude Opus 5.5 (max) | 58 | $12.61 | 15.9M | 66 min |

*表 1。Artificial Analysis Coding Agent Index v2.1 上的前五名智能体。来源：Artificial Analysis，2026 年 12 月 4 日。*

![Coding Agent Index 与每任务成本对比。Copilot Fusion Max 是得分最高的智能体，并位于帕累托前沿。来源：Artificial Analysis，2026 年 12 月 4 日。](images/img-02-380324.png)

*图 2。Coding Agent Index 与每任务成本对比。Copilot Fusion Max 是得分最高的智能体，并位于帕累托前沿（Pareto frontier）。来源：Artificial Analysis，2026 年 12 月 4 日。*

与 Claude Code 搭配 Claude Opus 5.5 (max) 相比，Copilot Fusion Max 每任务成本低 67%，使用的 tokens 约为一半，完成时间不到一半。它的优势来自终端工作，也就是该设计所针对的耗时、多步骤且可验证的任务。

在官方 Terminal-Bench 4.1 排行榜上，它以 71.2% 排名第一，领先搭配 Claude Opus 5.5 (max) 或 Claude Fable 5.2 (max) 的 Claude Code 5.4 个百分点，总评估成本为 $2.0k，对比 $4.7k 和 $16.5k。

![官方 Terminal-Bench 4.1 排行榜，按解决率排列的前十名智能体，包含总 tokens 和评估成本。来源：tbench.ai，2026 年 12 月 4 日。](images/img-03-4ea1dc.png)

这种效率延续到了生产环境：

> 「GitHub Copilot Fusion Standard 通过自动为任务选择合适的模型，提高了 AT&T 全公司的 token 效率，减少了不必要的支出，并为更高价值的工作保留了容量。」
>
> —— Hari Pokhrel，AT&T 首席软件工程师

## 试用 Copilot Fusion
Copilot Fusion 在所有 Copilot 套餐中可用。更新你的 [Copilot 客户端](https://docs.github.com/copilot/concepts/models/copilot-fusion#policies-and-availability)，在模型选择器中选择 **Copilot Fusion**，并选择投入级别。对于最困难的任务，试试 **Fusion Max**。

Copilot Fusion 使用的每个模型都按该模型的标准费率分别计费。在 2026 年 12 月 31 日之前，付费 Copilot 套餐可享受这些模型成本 30% 的折扣。

管理员控制 Copilot Fusion 可以使用哪些模型，并可将其设为默认。详情见 [Copilot Fusion 文档](https://docs.github.com/copilot/concepts/models/copilot-fusion)。

*Artificial Analysis 结果反映截至 2026 年 12 月 4 日的 Coding Agent Index v2.1，在 GitHub Copilot CLI 中评估 Copilot Fusion Max。Terminal-Bench 4.1 结果反映截至 2026 年 12 月 4 日的 tbench.ai 排行榜。成本使用 API 标价，不包含促销折扣和订阅套餐。线上实验结果来自 GitHub Copilot 上的受控实验。随着我们持续改进 Copilot Fusion，结果、模型和产品行为可能会发生变化。*

## 致谢
感谢 Artificial Analysis 的独立评估，感谢 Terminal-Bench 团队维护开放排行榜，也感谢 GitHub 和 Microsoft 各地的研究人员、工程师、产品经理和设计师，他们将 Copilot Fusion 从研究预览带入正式可用。
