---
title: "Composer：用 RL 构建快速前沿模型"
linkTitle: "Composer 模型"
date: 2025-10-29
originalTitle: "Composer: Building a fast frontier model with RL"
sourceUrl: "https://cursor.com/blog/composer"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 功能更新, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍新的软件工程 agent 模型 Composer：采用混合专家（MoE）架构，支持长上下文，通过强化学习在多种开发环境中训练，在自有基准上生成速度达到同类模型的 4 倍。训练时模型可使用生产级搜索和编辑工具，评测基准 Cursor Bench 由 Cursor 工程师与研究者的真实 agent 请求及人工整理的最优解组成。训练基础设施基于 PyTorch 和 Ray，结合 MXFP8 MoE 内核、专家并行与混合分片数据并行，可扩展到数千块 NVIDIA GPU，并在云端运行数十万个并发沙箱编码环境。脚注说明 Composer 仍被 GPT-5 和 Sonnet 4.5 超越，并列出基准中的模型分组。

**保留理由**：提供了 Composer 的模型架构、RL 训练方法、Cursor Bench 评测方式及训练基础设施的细节。

---

Composer：用 RL 构建快速前沿模型

Composer 是我们新的智能体（agent）模型，专为软件工程的智能与速度而设计。在我们的基准测试中，该模型达到前沿（frontier）编码水平，生成速度比同类模型快 4 倍。

我们通过训练模型在大型代码库中完成现实世界的软件工程挑战来取得这些结果。训练期间，Composer 可以访问一组生产级搜索和编辑工具，并被要求高效解决各种不同难题。最终成果是一个大规模模型，针对在 Cursor 中作为智能体高速使用进行了优化。

![](images/img-01-7f2d23.png)![](images/img-02-e5aae8.png)

我们的动机来自开发 Cursor Tab（我们的自定义补全模型）的经验。我们发现，开发者往往希望拥有能支持交互式使用的最聪明模型，让他们保持在编码心流中。在开发过程中，我们试验了一个代号为 Cheetah 的原型智能体模型，以更好地理解更快的智能体模型所产生的影响。Composer 是该模型更聪明的版本，它的速度足以支持交互体验，让编码保持愉快。

Composer 是混合专家（mixture-of-experts，MoE）语言模型，支持长上下文生成与理解。它通过在多种开发环境中进行强化学习（reinforcement learning，RL），专门面向软件工程。在训练的每次迭代中，模型会收到问题描述，并被指示给出最佳回复，无论是代码编辑、计划还是有信息量的答案。该模型可以使用简单工具（如读取和编辑文件），也可以使用更强大的工具（如终端命令和代码库范围的语义搜索）。

为了衡量进展，我们构建了一项评测，尽可能真实地衡量模型对软件开发者的有用程度。我们的基准测试 Cursor Bench 由 Cursor 工程师和研究者的真实智能体请求，以及为这些请求手工整理的最优解组成。由此得到的评测不仅衡量智能体的正确性，还衡量它是否遵循代码库现有的抽象和软件工程实践。

![](images/img-03-cc5b3f.png)![](images/img-04-c3e600.png)

强化学习使我们能够主动地针对有效的软件工程对模型进行专门化。由于响应速度是交互式开发的关键组成部分，我们激励模型在工具使用中做出高效选择，并尽可能最大化并行度。此外，我们通过尽量减少不必要的回复和没有证据的断言，将模型训练成有用的助手。我们还发现，在强化学习期间，模型会自行学到有用行为，例如执行复杂搜索、修复 linter 错误，以及编写和执行单元测试。

![](images/img-05-b03f29.png)![](images/img-06-76af0d.png)

高效训练大型 MoE 模型需要在构建基础设施和系统研究上进行大量投入。我们构建了利用 PyTorch 和 Ray 的自定义训练基础设施，以支持大规模的异步强化学习。我们通过将 [MXFP8 MoE 内核](https://cursor.com/blog/kernels)与专家并行（expert parallelism）和混合分片数据并行（hybrid sharded data parallelism）相结合，原生地以低精度训练模型，从而能够以极低的通信开销将训练扩展到数千块 NVIDIA GPU。此外，使用 MXFP8 训练使我们无需训练后量化（post-training quantization）即可提供更快的推理速度。

在强化学习期间，我们希望模型能够调用 Cursor Agent 执行框架（harness）中的任何工具。这些工具可用于编辑代码、使用语义搜索、用 grep 搜索字符串以及运行终端命令。在我们的规模下，教会模型有效调用这些工具需要在云端运行数十万个并发的沙箱化编码环境。为了支持这一负载，我们改造了先前为后台代理（Background Agents）构建的现有基础设施，重写了虚拟机调度器，以支持训练运行的突发特性和规模。这实现了强化学习环境与生产环境的无缝统一。

Cursor 为软件工程构建工具，而我们大量使用自己开发的工具。Composer 开发的一个动机是打造一个我们自己在工作中会使用的代理。最近几周，我们发现许多同事都在日常软件开发中使用 Composer。通过此次发布，我们希望你也发现它是一个有价值的工具。

—

*¹ 在 Cursor 工具执行框架中的内部基准上评测。我们按分数将模型分组，并报告每组中的最佳模型。「Fast Frontier」包括为高效推理而设计的模型，如 Haiku 4.5 和 Gemini Flash 2.5。「Best Open」包括近期发布的开源权重模型，如 Qwen Coder 和 GLM 4.6。「Frontier 7/2025」是今年 7 月可用的最佳模型。「Best Frontier」包括 GPT-5 和 Sonnet 4.5，两者都优于 Composer。在每秒 token 数（Tokens per Second）的计算中，各模型的 token 均按最新的 Anthropic 分词器进行标准化。*
