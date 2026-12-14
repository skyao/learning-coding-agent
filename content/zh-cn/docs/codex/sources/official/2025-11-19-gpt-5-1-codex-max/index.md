---
title: "用 GPT-5.1-Codex-Max 构建更多"
linkTitle: "GPT-5.1-Codex-Max"
date: 2025-11-19
originalTitle: "Building more with GPT‑5.1‑Codex‑Max"
sourceUrl: "https://openai.com/index/gpt-5-1-codex-max/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 上下文工程, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。页面内嵌的交互示例（iframe）补为链接行。已翻译。

**内容摘要**：GPT-5.1-Codex-Max 是 Codex 中新的前沿 agentic coding 模型，也是首个原生训练为通过 compaction 跨多个上下文窗口工作的模型，可在单个任务中处理数百万 token。接近上下文窗口上限时会自动压缩会话并重复直至任务完成，内部评测中观察到其连续工作超过 24 小时。在 medium 推理强度下，SWE-bench Verified 表现优于 GPT-5.1-Codex 且少用 30% 思考 token，并新增 xhigh 推理强度；xhigh 下 SWE-bench Verified 为 77.9%（GPT-5.1-Codex high 为 73.7%）。它是首个训练用于 Windows 环境的模型，在 Codex 中取代 GPT-5.1-Codex 成为默认模型；网络安全能力未达 High，但为迄今部署的最强者。

**保留理由**：官方对 compaction 原生训练、长时程任务与 xhigh 推理强度的一手说明，并给出安全沙箱默认设置、网络安全准备度判断及基准数据表。

---

用 GPT‑5.1‑Codex‑Max 构建更多

[$ npm i -g @openai/codex](#)

## 引言

我们推出 GPT‑5.1‑Codex‑Max，这是我们新的前沿 agentic coding 模型，今天起在 Codex 中可用。GPT‑5.1‑Codex‑Max 建立在我们基础推理模型的一次更新之上，该模型在软件工程、数学、研究等领域的智能体任务上接受训练。GPT‑5.1‑Codex‑Max 在开发周期的每个阶段都更快、更聪明、更省 token，也是朝着成为可靠编程伙伴迈出的新一步。

GPT‑5.1‑Codex‑Max 是为长时间、细致的工作而构建的。它是我们第一个原生训练为通过一种名为*compaction*（压缩）的过程跨多个上下文窗口工作的模型，能在单个任务中连贯地处理数百万 token。这解锁了项目规模的重构、深入调试会话和多小时的智能体循环。

GPT‑5.1‑Codex‑Max 今天起可在 Codex 的 CLI、IDE 扩展、云端和代码评审中使用，API 访问即将推出。

## 前沿编程能力

GPT‑5.1‑Codex‑Max 在真实世界的软件工程任务上接受训练，例如创建 PR、代码评审、前端编程和问答，在许多前沿编程评测上优于我们之前的模型。模型在基准上的提升也伴随着实际使用的改进：GPT‑5.1‑Codex‑Max 是我们第一个训练用于在 Windows 环境中运行的模型，模型的训练现在也包含旨在让它成为 Codex CLI 中更好协作者的任务。

\* 所有评测均在开启 compaction、Extra High 推理强度下运行
\* Terminal-Bench2.0 在 [Laude Institute Harbor harness](https://github.com/laude-institute/terminal-bench) 中用 Codex CLI 运行

## 速度与成本

由于推理更有效，GPT‑5.1‑Codex‑Max 在 token 效率上有显著提升。在 SWE-bench Verified 上，采用「medium」推理强度的 GPT‑5.1‑Codex‑Max 表现优于相同推理强度的 GPT‑5.1‑Codex，同时少用 30% 的思考 token。对于对延迟不敏感的任务，我们还引入了新的 Extra High（「xhigh」）推理强度，它会思考更长时间以给出更好的答案。我们仍然推荐把 medium 作为大多数任务的日常选择。

我们预期 token 效率的提升会转化为开发者的实际节省。

例如，GPT‑5.1‑Codex‑Max 能够产出功能和美感相近的高质量前端设计，但成本远低于 GPT‑5.1‑Codex。

## 长时运行任务

Compaction 让 GPT‑5.1‑Codex‑Max 能够完成过去会因上下文窗口限制而失败的任务，例如复杂重构和长时间运行的智能体循环，办法是修剪其历史、在长时间跨度上保留最重要的上下文。在 Codex 应用中，GPT‑5.1‑Codex‑Max 在接近上下文窗口上限时会自动压缩会话，给自己一个全新的上下文窗口。它会重复这一过程，直到任务完成。

在长时间跨度上维持连贯工作的能力，是通往更通用、更可靠的 AI 系统道路上的基础能力。GPT‑5.1‑Codex‑Max 可以一次独立工作数小时。在我们的内部评测中，我们观察到 GPT‑5.1‑Codex‑Max 在任务上工作超过 24 小时。它会持续迭代其实现、修复测试失败，最终交付成功的结果。

[视频：GPT-5.1-Codex-Max 处理一个艰难任务（例如棘手的性能优化问题）的加速视频](https://vimeo.com/1138315031)

*在这个例子中，GPT‑5.1‑Codex‑Max 正在独立重构 Codex CLI 开源仓库。*

*当会话长度接近模型的上下文窗口时，它会自动压缩会话以腾出空间继续任务，而不丢失进度。*

*为清晰起见，视频已被剪裁并加速。*

## 构建安全可信的 AI 智能体

GPT‑5.1‑Codex‑Max 在需要持续、长时程推理的评测上表现明显更好。由于它能通过 compaction 跨多个上下文窗口连贯工作，该模型在长时程编程和网络安全等领域的挑战上给出了更好的结果。我们在 GPT‑5.1‑Codex‑Max 的[系统卡](https://openai.com/index/gpt-5-1-codex-max-system-card/)中分析了该模型在第一方和第三方评测上的表现结果。

按照我们的[准备框架](https://openai.com/index/updating-our-preparedness-framework/)，GPT‑5.1‑Codex‑Max 在网络安全方面未达到 High 能力，但它是我们迄今部署过的最有能力的网络安全模型，而智能体网络安全能力正在快速演进。因此，我们正在采取措施为网络安全方面的 High 能力做准备，加强我们在网络领域的防护措施，并努力确保防御方能够通过 [Aardvark](https://openai.com/index/introducing-aardvark/) 等项目受益于这些提升后的能力。

我们在发布 GPT‑5‑Codex 时，实施了专门的网络安全监控，以检测和阻断恶意活动。虽然我们尚未观察到规模化滥用有实质性增加，但我们正在为高级能力准备额外的缓解措施。我们的团队已经[阻断了网络行动](https://openai.com/global-affairs/disrupting-malicious-uses-of-ai-october-2025/)，这些行动试图滥用我们的模型，可疑活动会通过我们的策略监控系统转交审查。

Codex 被设计为默认在安全沙箱中运行：文件写入限在其工作区内，除非开发者开启，网络访问被禁用。我们建议让 Codex 保持这种受限访问模式，因为启用互联网或网页搜索会引入来自不可信内容的[提示注入](https://openai.com/safety/prompt-injections/)风险。

随着 Codex 越来越能胜任长时间运行的任务，开发者在做出改动或部署到生产之前先审阅智能体的工作就愈发重要。为协助这一点，Codex 会生成终端日志，并引用其工具调用和测试结果。虽然它的代码评审降低了把模型*或*人引入的缺陷部署到生产的风险，但 Codex 应被视为额外的评审者，而不是人类评审的替代品。

网络安全能力既可用于防御也可用于攻击，因此我们采取迭代部署的方式：从实际使用中学习、更新防护措施，并保留重要的防御工具，例如自动漏洞扫描和修复协助。

## 可用性

GPT‑5.1‑Codex‑Max 在 Codex 中面向 ChatGPT Plus、Pro、Business、Edu 和 Enterprise 套餐提供。关于你的套餐中用量限制如何运作，请参阅我们的[文档](https://developers.openai.com/codex/models)。

对于通过 API key 使用 Codex CLI 的开发者，我们计划很快在 API 中提供 GPT‑5.1‑Codex‑Max。

从今天起，GPT‑5.1‑Codex‑Max 将取代 GPT‑5.1‑Codex 成为 Codex 各入口的默认模型。与通用模型 GPT‑5.1 不同，我们建议仅在 Codex 或类似 Codex 的环境中，把 GPT‑5.1‑Codex‑Max 和 Codex 系列模型用于 agentic coding 任务。

## 结论

GPT‑5.1‑Codex‑Max 展示了模型在维持长时程编程任务、管理复杂工作流以及用少得多的 token 产出高质量实现方面已经走了多远。我们看到，该模型与我们 CLI、IDE 扩展、云端集成和代码评审工具的持续升级相结合，带来了大幅提升的工程生产力：在内部，95% 的 OpenAI 工程师每周使用 Codex，这些工程师自采用 Codex 以来交付的拉取请求大约多了 70%。随着我们不断推进智能体能力的边界，我们很期待看到你们用它们构建什么。

## 附录：模型评测

|  |  |  |
| --- | --- | --- |
|  | **GPT‑5.1‑Codex (high)** | **GPT‑5.1‑Codex‑Max (xhigh)** |
| **SWE-bench Verified (n=500)** | 73.7% | 77.9% |
| **SWE-Lancer IC SWE** | 66.3% | 79.9% |
| **Terminal-Bench 2.0** | 52.8% | 58.1% |

[交互示例：cartpole-5.1-codex-turbo.html](https://cdn.openai.com/gpt-examples/10810c35-3f34-4ce4-a09f-efa08389eee6/cartpole-5.1-codex-turbo.html)

## 作者

OpenAI
