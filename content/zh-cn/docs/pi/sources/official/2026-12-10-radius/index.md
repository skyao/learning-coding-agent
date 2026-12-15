---
title: "Radius"
linkTitle: "Radius"
date: 2026-12-10
originalTitle: "Radius"
sourceUrl: "https://earendil.com/posts/radius/"
author: "Earendil"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 商业与规模, 模型]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名 Earendil）。直接下载网页，用 extract.py 抽取 article；删去标题和 Date、From、To、Subject 信头行以及网页导航。原文存为 original.md。已翻译。

**内容摘要**：Earendil 宣布 Radius 结束 alpha 并推出 Radius 会员：Pi 用户可按每月 15 至 195 美元成为会员，在 Pi 内使用精选的前沿与开源语言、图像和决策模型，会员每消费 5 美元获得 1 美元免费用量。Earendil 称 Radius 是在开源 Pi 之外提供可选的付费产品与服务，首个产品 Radius Inference 原生说 Pi 的语言，选择它作为推理提供商可获得 Earendil 工程团队挑选的模型，并自带接入 Radius API 的 MCP 服务器，提供网络搜索（由 Parallel 驱动）、artifact 管理和行政控制。Radius Inference 已测试数月并正式可用，借助 OpenRouter 提供；除会员外保留按量付费（PAYG），PAYG 每消费 1000 美元获 100 美元免费用量，Radius 提供服务账号与 API key，会员和 PAYG 可混用并可在额度用尽后充值。文章举例说明团队用默认虚拟模型统一切换后端模型（如 Opus 5.5、Gemini 4 Neon、GPT 5.6 Sol）并用自定义规则裁剪上下文，以及 Earendil 内部基于 Pi Durable 的 Triagent 用 Radius 服务账号和每日预算分诊 GitHub issue。文中提到前一天刚发布在 Pi 中使用 Google AI Ultra 订阅的集成，路线图下一阶段是让 Pi 更持久、远程和多人的基础设施。

**保留理由**：Earendil 官方对 Radius 定位、会员与 PAYG 计费、Radius Inference 及其随附 MCP 服务器的集中说明，也是 Pi 1.9.1 发布 Radius 会员的背景材料。

---

今天，Earendil 很高兴将 [Radius](https://radius.earendil.com) 从 alpha 推出，并推出 Radius [会员](https://radius.earendil.com/pricing)。

Radius 扩展 Pi，从推理开始。今天，Pi 用户可以以每月 15 到 195 美元之间成为 Radius 会员，在 Pi 内获得精选的前沿和开源语言、图像和决策模型的使用权。Radius 会员每消费 5 美元获得 1 美元免费用量。

## 什么是 Radius？

在回答这个问题之前，可能有助于稍微谈谈 Pi。在 Earendil，我们正在把 Pi 打造为一个人人都能自由定制的开放 harness。确保 Pi 用户的选择自由是其中的重要组成部分。Pi 用户可以自由选择和塑造他们的推理提供方、模型、工具、上下文和扩展。

然而，Earendil 越来越多地看到扩展 Pi 的一些对 Pi 用户双赢的方式。其中一些（例如 codemode 和 MCP）更适合直接嵌入开源 Pi 中。其他一些（例如 Pi 原生推理、artifact 存储或远程设备管理）需要花钱运行。为了使这类服务可持续提供，Earendil 将通过 Radius 销售它们。

Pi 以高性价比著称。总体而言，我们的目标是持续降低每个成功任务的成本。这方面的工程一部分在 Radius 中：选择正确的模型、提供方，并从它们获得高效性能。另一部分是规模：通过汇集不同产品中 Pi 用户的需求，我们可以获得更好的价格，并将这些节省传递给 Radius 会员。

所以这就是 Radius。Radius 用可选的付费产品和服务扩展 Pi，这些产品和服务旨在改善 Pi 体验并提高效率。

## Radius Inference

我们构建的第一个 Radius 产品是 Radius Inference。Radius 是一个独特的推理引擎，因为它原生说 Pi 的语言。它把 Pi 的超级可塑性带入推理层，允许用户直接从 Pi 界面创建虚拟模型、路由规则、分析和预算。

当你在 Pi 内选择 Radius 作为推理提供方时，你可以使用精选的语言、决策和图像模型列表，这些模型由 Earendil 工程团队手工挑选的一组提供方提供。Radius 还在 Pi 内自带一个接入 Radius API 的 MCP 服务器。Radius API 将网络搜索（由 Parallel 驱动）、artifact 管理和行政控制等功能直接添加到你的 Pi 会话中。

过去几个月我们一直在 alpha 中测试 Radius Inference，今天我们让它正式可用。感谢所有花时间与我们分享反馈的人。Radius Inference 在 OpenRouter 的帮助下运行，我们与他们密切合作，为 Pi 用户提供出色的体验。

## 为 Radius 付费

到目前为止，用户通过按量付费（PAYG）充值余额来支付 Radius。今天，我们推出 Radius 会员，每消费 5 美元附带 1 美元免费用量。Radius 会员价格从每月 15 美元到 195 美元不等。例如，15 美元会员每月附带 3 美元免费用量，合计 18 美元。免费用量的条款和数额可能会变化。

Radius 会员为日常生活在 Pi 中的人打造。其他一些人正在用 Pi 和 Pi Durable 构建 agentic 体验。对于这些用例，PAYG 可能更合适。Radius 提供服务账号和 API key 来改善这种体验。PAYG 会员也从免费用量中受益。PAYG 会员每在 Radius 上通过 PAYG 消费 1,000 美元，将获得 100 美元免费用量。

你可以自由地把订阅与 PAYG 混合使用，并在会员和免费额度用尽后充值余额。

我们知道许多用户从实验室本身和其他提供方提供的慷慨订阅中获得很大价值。我们努力确保这些订阅在 Pi 内很好地工作。就在昨天，我们发布了一个集成，允许在 Pi 中使用 Google AI Ultra 订阅用量。Radius 会员是为提供另一种订阅而打造的，它在前沿和开源栈之间提供最大选择，同时仍带来实质性的有效节省。

## 组织

Radius 旨在同时服务于个人和组织。个人可以创建个人组织，也可以把队友、家庭成员或朋友添加到共享的 Radius 组织中。许多 Radius 功能和 Radius API 在构建时就考虑了组织的日常管理。

## Radius 实践示例

### 团队通过 Radius 配置 Pi

每个团队成员获得适合其所需层级的 Radius 订阅。工程团队在上面共享一个预算，内部 agent 有自己的预算，因此管理员可以查看并限制他们的花费。团队还可以为所有人设置一个「默认」虚拟模型，并更换其背后运行的内容，比如 Opus 5.5、Gemini 4 Neon 或 GPT 5.6 Sol。没有人需要改动自己的 Pi 设置：他们继续选择「默认」，得到它背后的任何模型。Radius 规则还可以精简上下文。在一次大改动中，git diff 可能返回数千行模型不需要的内容。自定义规则在模型看到之前裁剪它，因此模型读得更少，他们付得也更少。

### 用 Radius 驱动的 Pi Durable 构建 agent

Triagent 是 Earendil 基于 Pi Durable 构建的内部 agent，用于帮助分诊 Pi 的 GitHub issue。它在 Radius 中有自己的服务账号，带有每日预算。这样我们始终知道它的成本，如果某人打开洪水般的 issue 让它忙碌，预算会在花费失控之前停止支出。

## 最后想法

我们才刚开始 Radius，推理只是第一层。我们正在努力构建更多让 Radius 扩展 Pi 的方式。路线图上的下一项是帮助 Pi 更持久、远程和多人的基础设施。敬请期待。

在[这里](https://radius.earendil.com/pricing)加入 Radius。

关于 Radius 的更多信息，访问 [radius.earendil.com](http://radius.earendil.com) 以及 Radius 文档 [docs.earendil.com/radius](http://docs.earendil.com/radius)。
