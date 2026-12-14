---
title: "用 Responses API 中的 WebSocket 加速 agentic 工作流"
linkTitle: "Responses API WebSocket"
date: 2026-04-22
originalTitle: "Speeding up agentic workflows with WebSockets in the Responses API"
sourceUrl: "https://openai.com/index/speeding-up-agentic-workflows-with-websockets/"
author: "Brian Yu, Ashwin Nathan"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 运行环境, 模型]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：Codex 修一个 bug 时会产生几十次 Responses API 往返请求，OpenAI 说明如何把使用 API 的 agent 循环端到端提速 40%，使用户感受到推理速度从 65 提升到近 1,000 tokens/s。此前 GPT-5 和 GPT-5.2 约为 65 TPS，GPT-5.3-Codex-Spark 的目标是超过 1,000 TPS。2025 年 11 月前后的 API 性能冲刺（缓存渲染后的 token、去掉中间服务调用、改进安全栈）使首 token 时间改善约 45%，但仍不够，于是改为在 WebSocket 连接上保持连接级内存缓存，后续请求用 response.create 加 previous_response_id 继续。经过两个月冲刺后先向 alpha 用户开放，Codex 把大部分流量迁到 WebSocket 模式，Spark 达到 1,000 TPS，峰值可达 4,000 TPS；Vercel 延迟最多下降 40%，Cline 多文件工作流快 39%，Cursor 中的 OpenAI 模型最多快 30%。

**保留理由**：官方对 Codex agent 循环与 Responses API 之间延迟瓶颈及 WebSocket 解法的工程说明，补足 agent loop 在传输层的实现细节。

---

用 Responses API 中的 WebSocket 加速 agentic 工作流

作者：Brian Yu 与 Ashwin Nathan，技术团队成员

当你让 Codex 修一个 bug 时，它会扫描代码库找出相关文件，读取这些文件建立上下文，做出修改，然后运行测试验证修复是否生效。在底层，这意味着几十次来回的 Responses API 请求：确定模型的下一步动作，在你的电脑上运行工具，把工具输出发回 API，如此反复。

所有这些请求累积起来，可能让用户花上几分钟等待 Codex 完成复杂任务。从延迟的角度看，Codex 的 agent 循环大部分时间花在三个主要阶段：在 API 服务中工作（校验和处理请求）、模型推理，以及客户端侧的时间（运行工具和构建模型上下文）。推理是模型在 GPU 上运行、生成新 token 的阶段。过去，在 GPU 上运行 LLM 推理是 agent 循环中最慢的部分，所以 API 服务的开销很容易被掩盖。随着推理变快，一次 agentic 运行中累积的 API 开销就显眼得多。

本文中，我们将说明如何把使用 API 的 agent 循环端到端提速 40%，让用户感受到推理速度从 65 tokens/s 跃升到接近 1,000 tokens/s。我们通过缓存、消除不必要的网络跳转、改进安全栈以快速标记问题，以及最重要的——构建一种与 Responses API 建立持久连接、而不必发起一连串同步 API 调用的方式，来实现这一点。

![标题为「实践中的 Codex agent 循环」的示意图，展示 Codex 与 Responses API 之间的迭代流程，工具调用（rg、sed、apply_patch、pytest）及其结果不断交换，直到最后一条消息：「bug 已修复。」](images/img-01-09f1eb.webp)

## API 何时成了瓶颈

在 Responses API 中，此前的旗舰模型如 GPT-5 和 GPT-5.2 的运行速度约为 65 tokens/s（TPS）。为了发布 GPT-5.3-Codex-Spark 这个快速编码模型，我们的目标是一个数量级的提升：超过 1,000 TPS，由专为 LLM 推理优化的 Cerebras 硬件支撑。为了确保用户能体验到这款新模型的真实速度，我们必须降低 API 开销。

大约在 2025 年 11 月，我们针对 Responses API 发起了一次性能冲刺，为单个请求的关键路径延迟落地了许多优化：

- 在内存中缓存渲染后的 token 和模型配置，跳过多轮响应中昂贵的 token 化和网络调用
- 消除对中间服务的调用（例如图像处理分辨率），直接调用推理服务本身，从而降低网络跳转延迟
- 改进安全栈，使我们能更快地运行某些分类器来标记对话

有了这些改进，我们看到首 token 时间（TTFT）改善了接近 45%——这反映了 API 响应的灵敏程度——但这些改进对 GPT-5.3-Codex-Spark 来说仍然不够快。即便有这些改进，Responses API 的开销相对模型的速度仍然太大——也就是说，用户必须等待运行我们 API 的 CPU，才能用上服务模型的 GPU。

更深层的问题是结构性的：我们把每个 Codex 请求当作独立的请求，在每次后续请求中都处理对话状态和其他可复用的上下文。即便对话的大部分内容并未改变，我们仍然为与完整历史相关的工作付出代价。随着对话变长，这种重复处理变得越来越昂贵。

## 构建持久连接

为了收紧设计，我们重新思考了传输协议：能否保持一条持久连接并缓存状态，而不是为每个后续请求重新建立 HTTP 连接并发送完整的对话历史？思路是只发送需要校验和处理的新信息，并在连接的整个生命周期内把可复用的状态缓存在内存中。这样可以减少冗余工作带来的开销。

我们考虑了几种不同的方案，包括 WebSocket 和 gRPC 双向流。最终选择了 WebSocket，因为它是一种简单的消息传输协议，用户不必改变 Responses API 的输入和输出结构。它对开发者友好，也能以很小的改动融入我们现有的架构。

第一个 WebSocket 原型改变了我们对 Responses API 延迟可能性的认知。Codex 团队一位在 API 栈各层都有深厚经验的工程师，让一个 Codex agent 跑了一整夜，拼出了一个原型。

在那个原型中，agentic 运行被建模为单个长时间运行的 Response。借助 `asyncio` 的特性，采样出一个工具调用后，Responses API 会在采样循环中异步阻塞，并向客户端发回一个 `response.done` 事件。执行完工具调用后，客户端会发回一个 `response.append` 事件，附带工具结果，从而解除采样循环的阻塞，让模型继续。

这里可以做一个类比：把本地工具调用当作托管工具调用。当模型调用联网搜索时，推理循环会阻塞，调用一个联网搜索服务，再把服务的响应放入模型上下文。在我们的设计中，我们做了同样的事；只不过不是调用远程服务，而是通过 WebSocket 把模型的工具调用发回给客户端。客户端响应后，我们把客户端的工具调用响应放入上下文，继续采样。

这个设计非常有效，因为它消除了 agentic 运行中重复的 API 工作。我们可以把推理前的工作做一次，为工具执行暂停，最后把推理后的工作做一次。

遗憾的是，代价是 API 形态变得不那么熟悉，也更加复杂。我们希望开发者能够直接接入 WebSocket 支持，而不必围绕一种新的交互模式重写他们的 API 集成。

## 保持 API 熟悉，同时让整个栈增量化

在我们发布的版本中，我们回到了熟悉的形态：继续使用 `response.create`，请求体不变，并用 `previous_response_id` 从上一次响应的状态继续对话上下文。

在 WebSocket 连接上，服务器为之前的响应状态维护一份连接级的内存缓存。当后续的 `response.create` 包含 `previous_response_id` 时，我们从缓存中取出该状态，而不是从头重建整个对话。

缓存的状态包括：

- 之前的 `response` 对象
- 先前的输入项和输出项
- 工具定义与命名空间
- 可复用的采样产物，例如此前渲染过的 token

![标题为「从顺序请求到重叠执行」的示意图，对比顺序请求流水线与基于 WebSocket 的方式：在后一种方式中，多个请求在校验、推理前、采样和推理后各阶段重叠进行。](images/img-02-080226.webp)

通过复用内存中的上一次响应状态，我们得以落地几项重要优化：

- 让部分安全分类器和请求校验器只处理新增输入，而不是每次都处理完整历史
- 保留一份渲染后 token 的内存缓存并追加写入，从而跳过不必要的 token 化
- 在各个请求之间复用成功的模型解析/路由逻辑
- 让计费等非阻塞的推理后工作与后续请求重叠进行

目标是在开发者已经理解并已围绕其构建的 API 形态下，尽可能接近那个最小开销的原型。

## 设定新的速度标杆

在为期两个月构建 WebSocket 模式的冲刺之后，我们向一些关键编码 agent 创业公司发布了 alpha 版本，让他们将其集成到自己的基础设施中并安全地提升流量。alpha 用户很喜欢它，报告其 agentic 工作流延迟[最多改善 40%](https://x.com/aisdk/status/2026031263925039591)。鉴于 alpha 阶段的积极反馈，我们准备好发布了。

发布的效果立竿见影。Codex 迅速把大部分 Responses API 流量提升到 WebSocket 模式上，看到了显著的延迟改善。对于 GPT-5.3-Codex-Spark，我们达到了 1,000 TPS 的目标，并观察到最高 4,000 TPS 的突发，说明 Responses API 能够在真实的生产流量中跟上快得多的推理。影响也很快在开发者社区中显现：

- Codex 迅速把大部分流量提升到 WebSocket 上。运行 [GPT-5.3-Codex](https://developers.openai.com/api/docs/models/gpt-5.3-codex)、[GPT-5.4](https://developers.openai.com/api/docs/models/gpt-5.4) 等最新模型的 Codex 用户都能受益于 WebSocket 模式的提速。
- Vercel 把 WebSocket 模式集成进 AI SDK，延迟[最多下降 40%](https://x.com/aisdk/status/2026031263925039591)。
- Cline 的多文件工作流[快了 39%](https://x.com/cline/status/2026031848791630033)。
- Cursor 中的 OpenAI 模型[最多快了 30%](https://x.com/leerob/status/2026030244407468259)。

WebSocket 模式是 Responses API 自 2025 年 3 月发布以来最重要的新能力之一。借助 OpenAI API 团队与 Codex 团队的紧密协作，我们从想法到投入生产只用了短短几周。它不仅大幅改善了 agent 运行的延迟，也回应了构建者日益增长的需求：随着模型推理变快，围绕推理的服务和系统也需要提速，才能把这些收益传递给用户。

## 作者

Brian Yu、Ashwin Nathan

## 致谢

特别感谢 Responses API 团队和 Codex 团队，他们参与了 WebSocket 模式的创建。
