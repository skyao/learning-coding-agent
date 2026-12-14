---
title: "推出 GPT-5.3-Codex"
linkTitle: "GPT-5.3-Codex"
date: 2026-02-05
originalTitle: "Introducing GPT‑5.3‑Codex"
sourceUrl: "https://openai.com/index/introducing-gpt-5-3-codex/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 模型, 实测评测, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 3 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。页面内嵌的交互示例（iframe）补为链接行。已翻译。

**内容摘要**：GPT-5.3-Codex 将 GPT-5.2-Codex 的编码性能与 GPT-5.2 的推理和专业知识结合在同一模型中，速度快 25%，称其为首个在自身创建中发挥作用的模型，Codex 团队用早期版本调试训练、管理部署和诊断评测。xhigh 下 Terminal-Bench 2.0 为 77.3%（GPT-5.2-Codex 为 64.0%），OSWorld-Verified 为 64.7%，SWE-Bench Pro（Public）为 56.8%。它是首个按 Preparedness Framework 归类为 High 网络安全能力的模型，同时启动 Trusted Access for Cyber 试点，并承诺 1000 万美元 API 额度。可在应用、CLI、IDE 扩展和网页中使用，API 访问待安全开放；模型在 NVIDIA GB200 NVL72 系统上共同设计、训练与部署。

**保留理由**：记录 Codex 由编码 agent 扩展到更广泛计算机工作的节点，提供基准数据表、用 Codex 训练和部署自身的案例以及首次 High 网络安全分级。

---

推出 GPT‑5.3‑Codex

把 Codex 扩展到专业人员在计算机上所做的全部工作。

我们推出一款新模型，进一步释放 Codex 的能力：GPT‑5.3‑Codex，这是迄今能力最强的智能体型编码模型（agentic coding model）。该模型把 GPT‑5.2‑Codex 的前沿编码性能与 GPT‑5.2 的推理和专业能力结合在同一个模型中，速度还快 25%。这使它能够承担涉及调研、工具使用和复杂执行的长时任务。就像与一位同事共事，你可以在 GPT‑5.3‑Codex 工作时对它进行引导和交互，而不会丢失上下文。

GPT‑5.3‑Codex 是我们首个在自身创建过程中发挥关键作用的模型。Codex 团队用早期版本调试它自己的训练、管理它自己的部署，并诊断测试结果和评测——团队对 Codex 能如此加速自身开发感到震惊。

借助 GPT‑5.3‑Codex，Codex 从能编写和审查代码的智能体，变成几乎能完成开发者和专业人员在计算机上所做一切的智能体。

## 前沿的智能体能力

GPT‑5.3‑Codex 在 SWE-Bench Pro 和 Terminal-Bench 上创下行业新高，并在 OSWorld 和 GDPval 上表现强劲——这四个基准用于衡量编码、智能体和真实世界能力。

### 编码

GPT‑5.3‑Codex 在 SWE-Bench Pro 上达到最先进水平，这是一项对真实世界软件工程的严格评测。SWE‑bench Verified 只测试 Python，而 SWE‑Bench Pro 覆盖四种语言，抗污染性更强、更有挑战性、更多样，也更贴近行业实际。它还大幅超越 Terminal-Bench 2.0 此前的最优水平，该基准衡量 Codex 这类编码智能体所需的终端技能。值得注意的是，GPT‑5.3‑Codex 用的 token 比以往任何模型都少，让用户能构建更多东西。

### 网页开发

前沿编码能力、美学上的改进以及压缩（compaction）结合在一起，使这个模型能做出亮眼的成果——在数天内从零构建功能丰富的复杂游戏和应用。为了测试该模型的网页开发与长时运行智能体能力，我们让 GPT‑5.3‑Codex 为我们构建两个游戏：Codex 应用发布时的赛车游戏的第二版，以及一个潜水游戏。使用 develop web game 技能和预先选定的通用后续提示，如「fix the bug」或「improve the game」，GPT‑5.3‑Codex 在数百万 token 的过程中自主迭代这些游戏。观看预告片并亲自试玩，看看 Codex 能做什么。

[视频：演示用 GPT-5.3-Codex 构建的赛车游戏](https://vimeo.com/1162012543)

一款赛车游戏，有不同的赛车手、八张地图，甚至还有可用空格键使用的道具。[点击这里亲自试玩](https://cdn.openai.com/gpt-examples/7fc9a6cb-887c-4db6-98ff-df3fd1612c78/racing_v2.html)！

[视频：演示用 GPT-5.3-Codex 构建的赛车游戏](https://vimeo.com/1162047008)

一款潜水游戏，你探索各种珊瑚礁，把它们全部收集起来以完成你的鱼类图鉴，同时还要管理氧气、压力和危险。[点击这里亲自试玩](https://cdn.openai.com/gpt-examples/7fc9a6cb-887c-4db6-98ff-df3fd1612c78/diving_game.html)！

与 GPT‑5.2‑Codex 相比，当你要求它制作日常网站时，GPT‑5.3‑Codex 也更能理解你的意图。简单或描述不充分的提示现在默认生成功能更多、默认设置更合理的站点，给你一个更强的起点画布，让想法落地。

例如，我们让 GPT‑5.3‑Codex 和 GPT‑5.2‑Codex 构建下面两个落地页。GPT‑5.3‑Codex 自动把年度方案显示为打折后的月付价格，让折扣显得清晰且有意为之，而不是把年度总额乘出来。它还做了一个自动轮播的用户评价栏，包含三条不同的用户引语而不是一条，使页面默认就更完整、更接近可直接上线。

[交互示例：gpt53-codex-landing-page.html](https://cdn.openai.com/gpt-examples/7fc9a6cb-887c-4db6-98ff-df3fd1612c78/gpt53-codex-landing-page.html)

### 编码之外

软件工程师、设计师、产品经理和数据科学家做的工作远不止生成代码。GPT‑5.3‑Codex 被设计为支持软件生命周期中的所有工作——调试、部署、监控、撰写 PRD、编辑文案、用户研究、测试、指标等等。它的智能体能力超出软件范畴，帮你构建任何你想构建的东西——无论是演示文稿还是在表格中分析数据。

借助与我们此前 GDPval 结果所用类似的自定义技能，GPT‑5.3‑Codex 在被 [GDPval](https://openai.com/index/gdpval/) 衡量的专业知识工作上同样表现强劲，与 GPT‑5.2 持平。GDPval 是 OpenAI 在 2025 年发布的评测，衡量模型在 44 种职业中定义明确的知识工作任务上的表现。这些任务包括制作演示文稿、电子表格和其他工作产出。

以下是该智能体产出的一些示例。

OSWorld 是一个智能体计算机使用基准，智能体需要在可视化桌面计算机环境中完成生产力任务。GPT‑5.3‑Codex 展现出远强于以往 GPT 模型的计算机使用能力。

在 OSWorld-Verified 中，模型使用视觉完成多样的计算机任务。人类得分约为 72%。

这些在编码、前端、计算机使用和真实世界任务上的结果合在一起表明，GPT‑5.3‑Codex 不只是单个任务上更强，而是向着一个能在真实世界技术工作的全谱系上推理、构建和执行的单一通用智能体迈出了一步。

## 可交互的协作者

随着模型能力越来越强，差距的所在从智能体能做什么，转向人类能多容易地与许多并行工作的智能体交互、指挥和监督。Codex 应用让管理和指挥智能体容易得多，现在有了 GPT‑5.3‑Codex，它更具交互性。使用新模型时，Codex 会频繁提供更新，让你随时了解它工作中的关键决策和进展。你不必等待最终输出，而可以实时交互——提问、讨论方法、把方向引向解决方案。GPT‑5.3‑Codex 会说明自己在做什么，回应反馈，并从头到尾让你保持知情。

[视频](https://vimeo.com/1162047118)

在应用中启用模型工作时的引导功能：Settings > General > Follow-up behavior。

## 我们如何用 Codex 训练和部署 GPT‑5.3‑Codex

Codex 近期的快速进步，建立在 OpenAI 全公司历时数月乃至数年的研究项目成果之上。这些研究项目正被 Codex 加速，OpenAI 的许多研究员和工程师形容自己今天的工作与两个月前已根本不同。即便是 GPT‑5.3‑Codex 的早期版本也展现出非凡能力，让我们的团队得以借助这些早期版本改进训练，并支持后续版本的部署。

Codex 对非常广泛的任务都有用，很难完整列举它帮助团队的方式。举例来说，研究团队用 Codex 监控和调试本次发布的训练运行。它加速的不只是调试基础设施问题：它帮助追踪整个训练过程中的模式，对交互质量做深入分析，提出修复方案，并为人类研究员构建丰富的应用，以便精确理解模型行为与以往模型的差异。

工程团队用 Codex 优化和调整 GPT‑5.3‑Codex 的 harness（运行框架）。当我们开始看到影响用户的奇怪边缘情况时，团队成员用 Codex 找出上下文渲染的 bug，并定位缓存命中率低的根因。整个发布期间，GPT‑5.3‑Codex 继续帮助团队动态扩缩 GPU 集群以应对流量高峰，并保持延迟稳定。

在 alpha 测试期间，一位研究员想了解 GPT‑5.3‑Codex 每轮多完成了多少工作，以及相应的生产力差异。GPT‑5.3‑Codex 自己想出几个简单的正则分类器，用来估计澄清提问的频率、用户的正面和负面回应、任务进展，然后以可扩展的方式在所有会话日志上运行，并产出一份带有结论的报告。使用 Codex 的人更满意了，因为智能体更能理解他们的意图，每轮取得更多进展，澄清问题更少。

由于 GPT‑5.3‑Codex 与它的前代差异如此之大，alpha 测试的数据呈现出许多不寻常、反直觉的结果。团队的一位数据科学家与 GPT‑5.3‑Codex 合作搭建新的数据管道，并以比我们标准仪表盘工具丰富得多的方式可视化结果。结果与 Codex 共同分析，它在三分钟内简洁地概括了数千个数据点中的关键洞察。

单独来看，这些任务都是 Codex 如何帮助研究员和产品构建者的有趣示例。综合来看，我们发现这些新能力为我们的研究、工程和产品团队带来了强劲的加速。

## 守护网络前沿

近几个月，我们看到模型在网络安全任务上的表现有显著提升，开发者与安全专业人员都从中受益。与此同时，我们一直在[准备强化的网络安全防护措施](https://openai.com/index/strengthening-cyber-resilience/)，以支持防御性用途和更广泛的生态韧性。

GPT‑5.3‑Codex 是我们在 [Preparedness Framework](https://openai.com/index/updating-our-preparedness-framework/) 下首个被归类为网络安全相关任务 [High capability](https://openai.com/index/gpt-5-3-codex-system-card/) 的模型，也是我们首个直接训练来识别软件漏洞的模型。虽然我们没有确凿证据表明它能把网络攻击端到端自动化，但我们采取预防性做法，部署迄今最全面的网络安全防护栈。我们的缓解措施包括安全训练、自动监控、对高级能力的可信访问，以及包含威胁情报的执行管线。

由于网络安全本质上具有双重用途，我们采取基于证据、迭代的方式，既加速防御者发现和修复漏洞的能力，又减缓滥用。作为其中一部分，我们启动 [Trusted Access for Cyber](https://openai.com/index/trusted-access-for-cyber/)，这是一个加速网络防御研究的试点项目。

为帮助防止滥用，我们的系统检测到具有较高网络风险的部分请求可能会被自动从 GPT‑5.3‑Codex 转给 GPT‑5.2。我们会继续完善这些防护措施。从事安全研究、或认为自己的请求被误判的开发者，可以通过 Trusted Access for Cyber 项目申请完整访问权限，或用 /feedback 命令报告问题。

我们投资于生态防护，例如扩大我们的安全研究智能体 [Aardvark](https://openai.com/index/introducing-aardvark/) 的私测，作为 Codex Security 产品与工具套件中的首个产品；并与开源维护者合作，为 Next.js 等广泛使用的项目提供免费代码库扫描——一位安全研究员用 Codex 找到了[上周披露](https://vercel.com/changelog/summaries-of-cve-2025-59471-and-cve-2025-59472)的漏洞。

在 2023 年启动的 100 万美元网络安全资助计划的基础上，我们还将投入 1000 万美元 API 额度，用我们能力最强的模型加速网络防御，尤其是针对开源软件和关键基础设施系统。从事善意安全研究的组织可以通过我们的[网络安全资助计划](https://openai.com/index/openai-cybersecurity-grant-program/)申请 API 额度与支持。

## 可用性与细节

GPT‑5.3‑Codex 可在付费 ChatGPT 方案中使用，覆盖所有能使用 Codex 的地方：应用、CLI、IDE 扩展和网页。我们正在努力尽快安全地开放 API 访问。

通过这次更新，得益于基础设施和推理栈的改进，我们现在为 Codex 用户运行 GPT‑5.3‑Codex 的速度也快了 25%，带来更快的交互和结果。

GPT‑5.3‑Codex 是为 NVIDIA GB200 NVL72 系统共同设计、在该系统上训练并提供服务的。我们感谢 NVIDIA 的合作。

## 下一步

有了 GPT‑5.3‑Codex，Codex 正从编写代码走向把代码作为工具来操作计算机、端到端完成工作。通过推进编码智能体能达到的前沿，我们也解锁了更广泛的知识工作——从构建和部署软件到调研、分析和执行复杂任务。最初专注于成为最好的编码智能体，如今已成为计算机上更通用协作者的基础，扩展了谁能构建以及用 Codex 能做什么。

## 附录

|  |  |  |  |
| --- | --- | --- | --- |
|  | **GPT‑5.3‑Codex (xhigh)** | **GPT‑5.2‑Codex (xhigh)** | **GPT‑5.2 (xhigh)** |
| **SWE-Bench Pro (Public)** | 56.8% | 56.4% | 55.6% |
| **Terminal-Bench 2.0** | 77.3% | 64.0% | 62.2% |
| **OSWorld-Verified** | 64.7% | 38.2% | 37.9% |
| **GDPval (wins or ties)** | 70.9% | - | 70.9% (high) |
| **Cybersecurity Capture The Flag Challenges** | 77.6% | 67.4% | 67.7% |
| **SWE-Lancer IC Diamond** | 81.4% | 76.0% | 74.6% |

## 作者

OpenAI

## 脚注

博客中的所有评测都在 xhigh 推理强度下的 GPT-5.3-Codex 上运行。
