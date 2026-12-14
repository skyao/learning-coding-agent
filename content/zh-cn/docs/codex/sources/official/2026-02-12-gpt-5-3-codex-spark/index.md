---
title: "推出 GPT-5.3-Codex-Spark"
linkTitle: "GPT-5.3-Codex-Spark"
date: 2026-02-12
originalTitle: "Introducing GPT‑5.3‑Codex‑Spark"
sourceUrl: "https://openai.com/index/introducing-gpt-5-3-codex-spark/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 3 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：OpenAI 发布 GPT-5.3-Codex-Spark 研究预览，它是 GPT-5.3-Codex 的较小版本，也是首个面向实时编码设计的模型，是与 Cerebras 合作的首个里程碑，运行在 Cerebras Wafer Scale Engine 3 上，速度超过 1000 tokens/s。发布时上下文窗口为 128k、仅支持文本，有独立的速率限制，向 ChatGPT Pro 用户在 Codex app、CLI 和 VS Code 扩展中开放，API 仅对少量设计合作伙伴开放。OpenAI 同时优化了整条请求链路，引入持久 WebSocket 连接后，每次客户端/服务端往返开销降低 80%，每 token 开销降低 30%，首 token 时间降低 50%。文中在 SWE-Bench Pro 和 Terminal-Bench 2.0 上与 GPT-5.3-Codex 比较了完成任务的耗时，并提出 Codex 未来将融合长时程推理与实时协作两种模式。

**保留理由**：提供 Spark 模型的官方发布信息、Cerebras 合作以及 WebSocket 延迟优化的首次公开数字，可与 WebSockets 工程博客互相印证。

---

推出 GPT‑5.3‑Codex‑Spark

一款用于 Codex 实时编码的超快模型。

今天，我们发布 GPT‑5.3‑Codex‑Spark 的研究预览，它是 GPT‑5.3‑Codex 的较小版本，也是我们首个为实时编码设计的模型。Codex-Spark 标志着我们与 Cerebras 合作的第一座里程碑，这一合作[我们在 1 月宣布过](https://openai.com/index/cerebras-partnership/)。Codex-Spark 经过优化，在超低延迟硬件上服务时感觉近乎即时——每秒可输出超过 1000 个 token，同时在真实编码任务上仍然能力很强。

我们以研究预览的形式向 ChatGPT Pro 用户分享运行在 Cerebras 上的 Codex-Spark，让开发者可以早一点开始试验，同时我们与 Cerebras 一起提升数据中心容量、加固端到端用户体验，并部署我们更大的前沿模型。

我们最新的前沿模型在长时间运行任务方面表现出特别的优势，可以在无人干预的情况下自主工作数小时、数天乃至数周。Codex-Spark 是我们首个专门为与 Codex 实时协作而设计的模型——做针对性编辑、重塑逻辑，或细化界面，并立即看到结果。有了 Codex-Spark，Codex 现在既支持长时间运行的宏大任务，也支持当下立即完成工作。我们希望了解开发者如何使用它，并在继续扩大访问的过程中吸收反馈。

发布时，Codex-Spark 的上下文窗口为 128k，且仅支持文本。在研究预览期间，Codex-Spark 有独立的速率限制，其使用量不计入标准速率限制。不过，当需求很高时，我们为在用户之间平衡可靠性，你可能会遇到访问受限或临时排队。

## 速度与智能

Codex-Spark 针对延迟与智能同等重要的交互式工作做了优化。你可以与模型实时协作，在它工作时打断或改变方向，并通过近乎即时的响应快速迭代。由于它是为速度调校的，Codex-Spark 保持默认工作方式轻量：做最少量的针对性编辑，并且除非你要求，不会自动运行测试。

[视频：展示 GPT-5.3-Codex 与 GPT-5.3-Codex-Spark 对比的视频](https://vimeo.com/1164182488)

[视频：展示 GPT-5.3-Codex 与 GPT-5.3-Codex-Spark 对比的视频](https://vimeo.com/1164182464)

## 编码

Codex-Spark 是一个能力很强、为快速推理优化的小模型。在 SWE-Bench Pro 和 Terminal-Bench 2.0 这两项评估智能体软件工程能力的基准上，GPT‑5.3‑Codex‑Spark 展示了强劲表现，同时完成任务的时间只是 GPT‑5.3‑Codex 的一小部分。

耗时按以下各项之和估算：（1）输出生成时间（输出 token ÷ 采样速度），（2）预填充时间（预填充 token ÷ 预填充速度），（3）工具执行总时间，（4）网络总开销。

## 所有模型的延迟改进

在训练 Codex-Spark 的过程中，我们清楚地认识到，模型速度只是实时协作等式的一部分——我们还需要降低整条请求-响应链路的延迟。我们在 harness 中实现了端到端延迟改进，所有模型都会受益。在底层，我们精简了响应从客户端到服务端再返回的流式传输方式，重写了推理栈的关键部分，并重构了会话的初始化方式，使第一个可见 token 出现得更早，且在你迭代时 Codex 保持响应。通过引入持久 WebSocket 连接以及 Responses API 内部的针对性优化，我们把每次客户端/服务端往返的开销降低了 80%，每 token 开销降低了 30%，首 token 时间降低了 50%。WebSocket 路径对 Codex-Spark 默认开启，并将很快成为所有模型的默认。

## 由 Cerebras 提供算力

Codex-Spark 运行在 Cerebras 的 [Wafer Scale Engine 3](https://www.cerebras.ai/chip) 上——这是一款专为高速推理打造、面向 AI 的加速器，为 Codex 提供了一个延迟优先的服务层级。我们与 Cerebras 合作，把这条低延迟路径接入与我们其余集群相同的生产服务栈，因此它在整个 Codex 中无缝工作，也让我们为支持未来的模型做好准备。

> 「GPT-5.3-Codex-Spark 最让我们兴奋的是，能与 OpenAI 和开发者社区一起探索快速推理能带来什么——新的交互模式、新的用例，以及根本不同的模型体验。这次预览只是开始。」

—— Sean Lie，Cerebras 首席技术官兼联合创始人

GPU 在我们的训练与推理流水线中仍然是基础，并为广泛使用提供最具成本效益的 token。Cerebras 则补足这一基础，它擅长需要极低延迟的工作流，收紧端到端循环，让 Codex 在你迭代时感觉更灵敏。对于单一工作负载，GPU 与 Cerebras 可以组合使用以达到最佳性能。

## 可用性与细节

Codex-Spark 今天开始以研究预览形式向 ChatGPT Pro 用户推出，可在最新版本的 Codex 应用、CLI 和 VS Code 扩展中使用。由于它运行在专门的超低延迟硬件上，其用量受单独的速率限制约束，该限制在研究预览期间可能根据需求调整。此外，我们把 Codex-Spark 在 API 中提供给一小批设计合作伙伴，以了解开发者希望如何把 Codex-Spark 集成进他们的产品。随着我们继续在真实工作负载下调优集成，未来几周我们会扩大访问。

Codex-Spark 目前仅支持文本，上下文窗口为 128k，它是一个超快模型系列中的第一个。随着我们与开发者社区一起更多了解快速模型在编码中的优势所在，我们会引入更多能力——包括更大的模型、更长的上下文长度和多模态输入。

Codex-Spark 包含与我们主线模型相同的安全训练，包括网络相关训练。我们在标准部署流程中评估了 Codex-Spark，其中包括针对网络和其他能力的基线评估，并判定它没有达到我们准备框架中网络安全或生物学高能力的可信可能性。

## 下一步

Codex-Spark 是迈向具备两种互补模式的 Codex 的第一步：更长时程的推理与执行，以及用于快速迭代的实时协作。随着时间推移，这些模式会融合——Codex 可以让你保持在紧密的交互循环中，同时把长时间运行的工作委派给后台的 sub-agent，或者在你需要广度和速度时把任务分发给多个模型并行处理，这样你就不必一开始就选定单一模式。

随着模型能力增强，交互速度成为明显的瓶颈。超快推理收紧了这一循环，让 Codex 用起来更自然，也扩展了任何把想法变成可运行软件的人所能做到的事情。

[视频：展示 GPT-5.3-Codex 与 GPT-5.3-Codex-Spark 对比的视频](https://vimeo.com/1164182524)

## 作者

OpenAI
