---
title: "Pi：极简而高效"
linkTitle: "极简而高效"
date: 2026-08-03
originalTitle: "Pi, Minimal and Performant"
sourceUrl: "https://earendil.com/posts/pi-autoresearch-and-databricks/"
author: "Earendil"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, Agent 循环]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。已翻译。Shopify pi-autoresearch 截图在首次收集时没下载到，2026-12-02 原站仍拒绝连接，改从 Wayback 快照（20260930095643）补下载。

**内容摘要**：Earendil 称 Pi 默认只有 4 个工具，系统提示词与工具定义合计不到 1,000 tokens。文章引用 Databricks 基准：同一模型、同样思考强度，换不同 harness 每任务成本可差 2 倍以上而质量相同；Pi 每轮发送的上下文约少 3 倍；Opus 4.8 xhigh 搭配 Pi 通过率最高且成本显著低于 Claude Code 与 Codex。另引用 Shopify 工程师 David Cortés 让 Pi 自己写出 `pi-autoresearch` 扩展，报告单元测试快 300 倍、React 组件挂载快 20%。文章还提到 Anthropic 把 Claude Code 系统提示词缩减 80%，并称 Pi 稳定前缀的"上下文纪律"适合本地模型。

**保留理由**：Earendil 官方用外部案例（Databricks、Shopify）为"极简"立论，并提供 4 个工具、1,000 tokens 这类官方口径，可与 Databricks 原文对照。

---

AI 让代码变得便宜，结果许多公司为了追求更好的性能而构建更大的工具。更大的提示词、更多的编排、更多的层、更多的复杂度。这也让这些工具本质上用起来更贵。Pi 走的是相反的路。

Pi 是那个有意选择极简主义的编码 harness。它开箱只有 4 个工具，它的[系统提示词](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/system-prompt.ts#L121-L159)和工具定义合计不到 1,000 tokens。理念是大多数工作用基础的东西就能完成，如果你想要更多，就去构建。

越来越多的证据表明，Pi 的设计不只是更干净，它还更便宜、更高效。用户发现，原版 Pi 就能产生业界领先的结果，甚至不必先添加扩展来贴合用户特定的工作流和需求。正如我们将在 Databricks 和 Shopify 的案例研究中看到的，Pi 为两者都带来了理想的结果。

## 案例研究
### **Databricks 研究：每任务成本**
Databricks 最近分享了他们的发现「[*Benchmarking Coding Agents on Databricks' Multi-Million Line Codebase*](https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase)」。他们研究的目标是了解哪些编码智能体在真实世界的编码任务上提供最好的性能，以及任务性能如何随价格变化。

为了避免[已经变得过度饱和的外部基准](https://arxiv.org/html/2602.16763v3)带来的偏差，他们基于自己的工程师团队经常执行的任务创建了自己的基准。结果与我们的预期相符，但可能让业内许多人感到意外。用他们的话说，「……模型被调用时所处的 harness 会显著影响成本和质量」，并且「在很多情况下，像 Pi 这样的简单 harness 在我们的工作负载上表现最好」。

![Databricks 基准图表，比较编码智能体的通过率和每任务成本。](images/img-01-75ee7b.png)

图表由 Databricks 制作。

与 Opus 4.8、xhigh 组合时，Pi 拥有最高的总体通过率，成本显著低于 Claude Code 和 Codex。

#### 极简 harness，可测量的效果
Pi 之所以出色，是因为它不试图用一堆默认值和指令把模型包裹起来，那些东西会在[指令层级](https://openai.com/index/the-instruction-hierarchy/)中迷失。相反，Pi 不挡模型的路，团队能够添加他们工作流实际需要的东西。

Databricks 的研究很有洞察力，因为它把模型与 harness 分离开来。

他们报告说，当他们让同一个模型以同样的思考强度跑过不同的 harness 时，「每任务成本差异显著（某些情况下超过 2 倍），而质量保持不变」。我们把这称为 Pi 的「上下文纪律」。「Pi 每轮发送的上下文大约少 3 倍。它更好地管理上下文，保持更紧的工作集，并在更少的运行中完成任务。」

我们同意，必须把端到端的工程经济学考虑在内，而不只是每 token 的价格。这在模型层面也是如此；例如我们观察到，在 Haiku 4.5 上运行复杂工作流往往比 Sonnet 4.6 更贵，尤其是在涉及代码执行时，原因很简单：智能体需要更多回合才能成功完成任务。

现在我们也在 harness 层面看到了这一点；更强、更贵的模型搭配高效的 harness，可能比反过来更便宜。

### **Shopify 构建 Pi Autoresearch：可扩展胜过臃肿**
极简主义是 Pi 核心理念的一部分。让它成立的是，极简并不意味着不灵活。事实上，它是第一个被广泛使用的、为可扩展性和自我可编辑性而创建的智能体基础设施。

对 Pi 设计的另一个有洞察力的外部验证来自 Shopify。在 [Shopify Engineering](https://shopify.engineering/autoresearch) 的这篇文章中，David Cortés 描述了如何直接把 `pi-autoresearch` 构建成一个 Pi 扩展，只是问了一句「Pi, [to] create an extension for Autoresearch...」。Pi 阅读自己的扩展文档，并从那里开始构建一个新的工作流。

Autoresearch 是一个用编码智能体进行优化的自主循环。当你请求一项改动时，它会运行实验，找出什么有效、什么导致回归。只要目标可测量，它就能丢弃这些回归并持续自我改进。

对 Shopify [和其他人](https://x.com/pidotdev/status/2080616483072225778?s=20)来说，Autoresearch 扩展迅速成为一个严肃的内部生产力工具。Shopify 报告了包括单元测试运行「快 300 倍」、React 组件挂载「快 20%」、多个项目构建时间缩短，甚至 pnpm 性能改进在内的案例。

![Shopify 的 pi-autoresearch GitHub 仓库截图。](images/img-02-shopify-autoresearch.png)

图片来自 Shopify 的 [pi-autoresearch GitHub 仓库](https://github.com/davebcn87/pi-autoresearch)。

这里的重点在于，Pi 并不开箱提供这些工具中的任何一个。相反，它让你构建它们变得简单得离谱。Pi 不假设厂商了解你的工作流并试图发布太阳底下所有工具，而是假设你最了解，并赋予你可扩展性，让你运用和打造自己的工作流。

## 为什么极简现在胜出
大约一年前，还可以论证原生 harness 相对于其他所有 harness 具有结构性优势，因为模型是围绕它们构建的。然而，这个论点已经变弱了。

前沿模型现在普遍非常擅长理解终端（或终端风格）的编码环境，并在其中行动。[Anthropic 最近把 Claude Code 的系统提示词缩减了 80%](https://x.com/petergyang/status/2078895219534438556?s=20)就是一个明确的信号。所以问题正越来越少地关乎 harness 有多原生，而更多关乎它如何处理上下文以避免冗余，并用干净的原语行动。模型需要一个干净的环境接口，以及一个不浪费上下文的 harness。

Pi 提供了这一点：更少的提示词开销和重复上下文、更便宜的运行、更少不必要的抽象。因为它是可扩展的，你不会失去能力，而是获得选择性。只有当复杂度「挣回自己的开销」时，你才添加它。

我们还看到本地模型发展得很快，在 [Earendil](https://earendil.com)，我们觉得它们非常有前景。Pi 的上下文纪律在这里尤其是一项资产。本地模型通常上下文窗口更小，而[预填充](https://earendil.com/posts/prompt-caching/)可能耗时很长，所以保住稳定的提示词前缀很重要。上下文纪律意味着，我们不会在用户没有明确要求的情况下改变上下文，从而避免长达一分钟的重新预填充。结合极简的默认系统提示词和工具集，这使 Pi 成为本地模型的理想 harness。

Pi 正在证明它能处理好这一切。更便宜、极简，而且更高效。
