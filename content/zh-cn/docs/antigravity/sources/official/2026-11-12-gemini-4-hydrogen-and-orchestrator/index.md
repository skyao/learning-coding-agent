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
translation: 已翻译
collectedAt: 2026-12-14
tags: [模型, Agent 循环, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 推出 Gemini 4 Hydrogen，并在模型下拉中新增 Orchestrator 选项，将 Hydrogen 与 Gemini 4 Carbon 等模型组合，以平衡质量、效率与延迟。Orchestrator 在单个任务轨迹中让 Carbon 与 Hydrogen 动态双向交接：Carbon 可先以只读方式探索依赖、解决歧义并制定计划，Hydrogen 负责写代码、更新包和跑测试，遇阻再交回 Carbon。原文称在 Terminal-Bench 4.1 上 Orchestrator 达到接近 Carbon 的任务成功率，同时平均少消耗 24% 配额、快 19%。Hydrogen 单独使用在 Artificial Analysis Intelligence Index 得 51（Argon 为 50，最高设置 54），Terminal-Bench 4.1 得 57%（3.8 Flash 为 18.2%），并新增 xhigh 思考档位；Gemini 4 Hydrogen 向付费 Google AI Pro 与 Ultra 订阅者推出，Orchestrator 向这两类订阅者开放。

**保留理由**：给出 Orchestrator 的动态双向模型交接机制、Terminal-Bench 4.1 上的 24% 配额与 19% 速度数据，以及 Hydrogen 的基准分数和 xhigh 档位。

---

Gemini 4 Hydrogen 与 Orchestrator

今天，我们在 Google Antigravity 中推出 [Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)，并同时推出一个新的模型下拉选项 Orchestrator，它将 Hydrogen 与我们最强的模型（包括 Gemini 4 Carbon）配对用于长周期任务，在质量、效率和延迟之间实现优化平衡。

![](images/img-01-8d385c.png)

在 Google Antigravity 的模型选择器中选择 Orchestrator。

## 用 Orchestrator 让 Gemini 4 Carbon 与 Gemini 4 Hydrogen 协同工作

本周早些时候，我们推出了 [Gemini 4 Carbon](https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity) 以及 [`/swarm`](https://antigravity.google/docs/swarm)，用于以并行智能体团队处理大规模、多 worktree 的工程任务。短短几天内，Antigravity 上已经启动了数万个 swarm，在最困难的问题上推动前沿智能。

对于单次会话中的日常功能开发和调试，在每个常规任务的每一步都运行前沿推理模型和多个并行智能体会减速你的循环，并消耗前沿配额。业界常见的方法是使用静态的「模型路由器（model router）」，根据你的第一个提示词猜测任务难度，并将整个任务路由到足够完成任务的最便宜模型。不幸的是，随着智能体运行时间变长，这些方法开始失效，因为任务在不同阶段需要不同的复杂度，而这些往往是在任务演进中才发现的。

Orchestrator 在单个轨迹的演进过程中，在 Carbon 与 Gemini 4 Hydrogen 之间采取动态、双向的方法。例如，Carbon 可以从只读阶段开始，探索依赖关系、消除歧义，并制定带有明确重新规划触发条件的具体计划。随后 Hydrogen 可以接手编写编辑、更新包并运行测试。如果 Hydrogen 遇到阻力，它会交回给 Carbon 检查状态、修复计划并恢复执行。这让 Orchestrator 能够达到接近 Carbon 的任务成功率，同时更快、更节省配额。在 Terminal-Bench 4.1 上，Orchestrator 达到接近 Carbon 的任务成功率，同时平均少消耗 24% 配额、完成速度快 19%。

- **使用 Antigravity SDK 的显式多模型流水线：** 当你想要以编程方式控制哪个模型处理哪个角色时，可以直接用 Antigravity SDK 将 Hydrogen 和 Carbon 连接起来。在下面的演示中，一个用 Antigravity SDK 构建的开源 issue 分诊系统将多个智能体配对。Hydrogen 智能体负责分诊和编码，以跟上传入的 issue 数量，包括搜索代码库、提出澄清问题，以及根据 PR 评论快速迭代 UI；而 Carbon 智能体则被分配处理更大的重构、新功能和安全检查。

![](images/img-02-637b70.png)

使用 Antigravity SDK 将 Gemini 4 Hydrogen 和 Gemini 4 Carbon 配对，实现自动化开源 issue 分诊和代码生成。

- **使用 Gemini 4 Hydrogen 实现快速、可靠的执行：** Hydrogen 也可以作为独立模型用于日常编码和智能体工作，在 [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/) 上得分 51（超过 Argon 的 50，在最高设置下达到 54），在 Terminal-Bench 4.1 上达到 57%（是 3.8 Flash 的 18.2% 的三倍多）。直接选择 Hydrogen 时，你可以在 low、medium（默认）、high 以及新的 `xhigh` 档位这四个思考层级之间调节推理深度。

![](images/img-03-90273c.png)

在 Google Antigravity 中使用 Gemini 4 Hydrogen 升级依赖、重构共享工具并生成无障碍图片 alt 文本。

## 开始使用

Gemini 4 Hydrogen 为日常编码和智能体工作流带来前沿智能。当你想要前沿规划与速度兼得、又不想手动管理模型切换时，Orchestrator 将 Gemini 4 Carbon 和 Gemini 4 Hydrogen 都放在一个提示词之后。从今天起，Gemini 4 Hydrogen 正面向付费 Google AI Pro 和 Ultra 订阅者推出。Orchestrator 在模型选择器中面向 Google AI Ultra 和 Google AI Pro 订阅者提供，让你将 Gemini 4 Hydrogen 的执行与前沿规划模型配对。企业可以在 [Gemini for business](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview) 中访问两者。
