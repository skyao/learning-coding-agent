---
title: "什么是智能体 harness？同一模型、两个 harness 的实测"
linkTitle: "什么是 Agent Harness"
date: 2026-12-01
originalTitle: "What Is an Agent Harness? Same Model, Two Harnesses, Tested"
sourceUrl: "https://spectrumailab.com/blog/what-is-an-agent-harness-2026"
author: "Paras Tiwari"
publisher: "Spectrum AI Labs（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 实测评测, 上下文工程]
products: [deepseek-harness, claude-code]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-12-01）。"
---

{{< source-info >}}

**收录说明**：同一作者在 12 次对比测试的运行日志基础上解释 agent harness 的组成与工作方式，并比较 dsh 与 Claude Code 发给模型的首次请求（token、工具数量、提示词大小）。直接下载网页，用 extract.py 抽取；删去页尾作者卡片与订阅推广；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：文章解释 agent harness 是模型外围负责循环、工具、上下文、权限与安全控制的运行时，并引用 2026 年 arXiv 论文的表述“An agent is a model plus a harness”。作者用同一 deepseek-flash（max effort）分别在 DSH 0.2.2-rc.5 与 Claude Code 2.1.310（均为 headless）中运行并读取日志，任务一首个请求 DSH 约 6,100 token、24 个工具，Claude Code 约 11,100 token、12 个工具条目。文中表格对比了两者首个请求的 token、工具定义大小与系统提示词大小，并称 12 次运行中两边均通过 33/33 个隐藏检查。文章还把 harness 拆为循环、工具、上下文、权限、沙箱、会话与记忆、成本追踪、扩展和模型选择九个部分，并区分 harness 与 Agent loop、框架、运行时、MCP 等概念。

**保留理由**：提供了跨产品的 harness 概念分类框架，以及同一模型下 DSH 与 Claude Code 首个请求结构与 token 日志的对比，适合作为行业主题分析与术语对照资料。

---

什么是智能体 harness？同一模型、两个 harness，实测

作者：Paras Tiwari，Spectrum AI Labs — 2026 年 12 月 1 日

要点速览

智能体 harness 是包裹在 AI 模型周围、运行其循环、给它工具并决定它看到什么的代码。一篇 2026 年的 arXiv 论文将其表述为「智能体就是模型加 harness」。我在两个 harness 中对同一个模型 deepseek-flash 运行相同的任务并阅读日志。在任务 1 中，Claude Code 的首次请求约为 11,100 token，包含 12 个工具条目。DeepSeek Harness 的首次请求约为 6,100 token，包含 24 个工具。两者都通过了全部 33 项隐藏检查。

这些运行来自我的 [12 次运行测试](https://spectrumailab.com/blog/deepseek-harness-vs-claude-code-2026)，在那里我第一次在隐藏检查和成本上比较这两个工具。

## 什么是智能体 harness？

智能体 harness 是位于你、模型和你的计算机之间的程序。模型读取文本并写出文本。工具、循环、权限规则、沙箱、日志和成本统计都属于 harness。arXiv 论文「Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents」开篇写道「智能体就是模型加 harness」，并将 harness 描述为「通过循环、工具、上下文管理和安全控制等把 LLM 与世界耦合起来的运行时」以及更多内容。

对于第一个任务，两个 harness 都必须构建一个小型 CSV 统计工具并编写其测试。

- **上下文（Context）。** 每个 harness 发送我的任务，以及它自己的指令和模型可以请求的工具列表。DeepSeek Harness 列出了 24 个工具。Claude Code 列出了 12 个条目。
- **工具与循环。** deepseek-flash 不能创建文件。在一次 Claude Code 运行中，它请求写入两个文件：csvstats.py 及其测试文件。Claude Code 写入它们，为每个文件返回一条简短的「文件创建成功」提示，然后再次询问模型。如此持续直到模型给出最终回答。
- **权限。** 我让两个工具都不经询问就编辑和运行文件。两者也都有先询问的模式。
- **沙箱。** DeepSeek Harness 在 Landlock 下运行 shell 命令，这是 Linux 的一项功能，用于围住命令可以触及的范围。Claude Code 也有沙箱，但默认关闭。
- **日志与成本。** 两者都保留了每次请求的记录。在我检查的那一次运行中，DeepSeek Harness 显示的成本估算与我的计算相符。在 DeepSeek 上，Claude Code 的估算值高了 42 至 48 倍。

![智能体 harness 示意图：你给 harness 一个任务，harness 将任务连同指令和工具列表发给模型，模型回答或请求工具调用，harness 检查权限并在你的计算机上运行工具，然后把结果发回。图中展示的 harness 部分：上下文、工具、权限、沙箱、会话与记忆、成本追踪](images/img-01-5d1c13.avif)

我绘制的示意图，展示 harness 所处的位置及其运行的循环。示例任务和模型来自我的测试。

## 我的日志显示了什么：同一模型，两个 harness

在相同模型和相同任务文本下，两个 harness 发送的首次请求差异很大。Claude Code 约为 11,100 token。DeepSeek Harness 约为 6,100。

两者都在 max effort 下运行 `deepseek-flash`，每次运行都从新文件夹开始。我使用了 DeepSeek Harness 0.2.2-rc.5 和 Claude Code 2.1.310，均为无头模式。harness 在会话日志中记录每次请求头、其工具和 token 使用。Claude Code 在会话记录中记录请求结构和每次请求的使用量。下面的数字是我对这些日志的解读。

#### 各 harness 发送给 deepseek-flash 的首次请求

|  | DeepSeek Harness | Claude Code |
| --- | --- | --- |
| 首次请求中的 token，任务 1 | 6,138 至 6,142。运行 1 全部为新 token，运行 2 和 3：382 新 token + 5,760 缓存命中 | 11,070 至 11,074，全部为新 token，任何运行均无缓存命中 |
| 首次请求中的 token，任务 2 | 6,005 至 6,007，大部分为缓存命中（5,504 至 5,632） | 10,937 至 10,939，全部为新 token，任何运行均无缓存命中 |
| 提供给模型的工具 | 24 | 12 个条目：11 个具名工具加 1 个占位条目 |
| 工具定义的大小（JSON 字符数） | 约 20,800 | 约 29,700 |
| 主系统提示的大小（字符数） | 约 3,200（日志记录大小） | 约 5,650，另有单独的环境部分 |

来源：我 2026 年 11 月 30 日运行的日志，deepseek-flash 使用 max effort。两个工具的任务文本相同。

![任务 1 和任务 2 首次请求中 token 数的柱状图：DeepSeek Harness 约 6,100 和 6,000，Claude Code 约 11,100 和 10,900](images/img-02-51e687.avif)

我根据自己运行日志绘制的图表：每个工具在任务 1 和任务 2 上首次请求的 token 数。

任务文本完全相同，因此按我的解读，约 5,000 token 的差距主要来自 harness 自身的文本：指令、工具描述，以及 Claude Code 中单独的环境部分。系统提示是 harness 随每次请求发送的固定指令文本，而工具描述告诉模型每个工具的作用。

工具列表也不同。harness 提供了 24 个工具。Claude Code 的请求列出了 11 个具名工具和一个占位条目。在任务 1 的 Claude Code 运行中，模型主要使用 Bash 和 Write。因此在这些小任务里，Claude Code 提供的大多数工具都未被使用。

在我的运行中，更大的首次请求并没有决定成本。两个工具的任务成本有重叠，如下方数字所示。DeepSeek 对已经见过的输入（称为缓存命中（cache hit））收费低得多：非高峰时每百万 token $0.003，而新输入为 $0.15。Claude Code 的首次请求在任何运行中都没有缓存命中，但其后续请求大多是缓存命中。在任务 1 运行 2 的第 2 次请求中，它发送了 237 个新 token 和 11,776 个缓存命中 token。harness 的首次请求在其第一次运行中没有缓存命中，之后大多是缓存命中，我将其解读为相同的 harness 文本之前已经发送过。

12 次运行测试中的每次运行都通过了全部隐藏检查，每个工具 33/33。成本重叠：按我的计算，harness 每个任务 $0.0054 至 $0.0123，Claude Code 为 $0.0057 至 $0.0111。

## harness 的组成部分

我把 harness 分成九个部分：循环、工具、上下文、权限、沙箱、会话与记忆、成本追踪、扩展和模型选择。下表显示我运行的两个 harness 中的各个部分。

#### 我运行的两个 harness 中的各部分

| 部分 | 作用 | DeepSeek Harness | Claude Code |
| --- | --- | --- | --- |
| 循环 | 调用模型，运行它请求的工具，返回结果，重复 | 模型调用、工具调用、结果、重复。Trajectory 标签页列出每次工具调用 | 相同的循环 |
| 工具 | 让模型对文件和命令执行操作 | 首次请求中有 24 个工具 | 首次请求中有 12 个条目 |
| 上下文 | 决定模型看到什么 | 约 3,200 字符的系统提示和约 20,800 字符的工具定义 | 约 5,650 字符的系统提示外加一个环境部分，以及约 29,700 字符的工具定义。存在一个压缩窗口设置，我没有测试 |
| 权限 | 在风险操作前询问 | Read Only、Workspace Write、Full access | default、acceptEdits、plan、auto、dontAsk、bypassPermissions |
| 沙箱 | 围住 shell 命令 | shell 命令在 Landlock 下运行，在我使用的内核上只得到部分执行 | 在 Linux 上使用 bubblewrap 的沙箱，默认关闭，仅覆盖 shell 命令 |
| 会话与记忆 | 保留工作记录 | 会话日志，包含每次请求及其 token 使用 | 会话记录，包含请求结构和使用量 |
| 成本追踪 | 统计 token 并计价 | 每个回答一个估算值，在我检查的一次运行中约为 $0.0072，与我的计算相符 | 按列表价对未知模型计价，因此在我添加 modelPricing 行之前，读数高出 42 至 48 倍 |
| 扩展 | 添加新能力 | 一切都是插件：内置 Subagent、Web search and fetch、Agent loop 和 Shell | 子智能体、插件、hooks 和 MCP |
| 模型选择 | 选择与哪个模型对话 | 42 个内置提供商外加自定义 API | DeepSeek 提供了配置方法。Anthropic 的网关页面称不支持非 Claude 模型 |

来源：我 2026 年 11 月 30 日的日志与运行、DeepSeek Harness README 以及 Anthropic 的 Claude Code 文档。我没有测试压缩或 Claude Code 的沙箱。

在 DeepSeek Harness 中，你可以在 Trajectory 标签页中看到循环的发生。

![ledger 任务的 DeepSeek Harness Trajectory 标签页，列出 read、bash、write 和 edit 工具调用及其参数、一行 landlock-run，以及智能体提到隐藏测试可能期望某种金额行为](images/img-03-b866da.avif)

我服务器上 ledger 任务期间的 Trajectory 标签页，来自我的第一次测试。我把服务器文件夹路径做了模糊处理。

关于成本这一行，我的 [Claude Code 配置文章](https://spectrumailab.com/blog/claude-code-deepseek-setup-cost-2026) 展示了读数问题及修复方法。关于安装方面，请参阅 [DeepSeek Harness 配置指南](https://spectrumailab.com/blog/deepseek-harness-setup-guide-2026)。

## 智能体 harness vs 智能体循环 vs 框架 vs 运行时 vs MCP

按照我的理解，智能体循环（agent loop）是 harness 的一部分，框架是你用来构建智能体的工具包，运行时是能够为框架提供支持的下层，而 MCP 是把工具和数据接入 harness 的标准。这些术语尚未固定。LangChain 的 Harrison Chase 写道「界限模糊」。在 Turing Post 的一次访谈中，OpenAI 的 Michael Bolin 说 harness 是「我们有时称为智能体循环的东西」。arXiv 论文使用上面较宽的定义。

正在真实工作中运行编程智能体？获取一个实用配置，少浪费一些你的额度。

[获取 Claude Code 配置](https://spectrumailab.com/guides/claude-code-rules?cta_source=what-is-an-agent-harness-2026&cta_position=mid_article&cta_offer=claude-code-rules)

#### 常见术语的用法

| 术语 | 在来源中的含义 | 来源 |
| --- | --- | --- |
| 智能体 harness（Agent harness） | 模型周围的运行时：循环、工具、上下文管理和安全控制。LangChain 将 DeepAgents 列为一种 harness，开箱即用 | arXiv 论文；LangChain |
| 智能体循环（Agent loop） | 模型要么回答要么请求工具调用、反复循环直到停止请求工具的周期。Bolin 也用 harness 指这个循环 | OpenAI，Unrolling the Codex agent loop；Turing Post 对 Bolin 的访谈 |
| 智能体框架（Agent framework） | LangChain 给出的例子：LangChain、Vercel 的 AI SDK、CrewAI、OpenAI Agents SDK、Google ADK、LlamaIndex。LangChain 没有给出统一定义，并称界限模糊 | LangChain |
| 智能体运行时（Agent runtime） | 比框架更低层，能够为框架提供支持。LangChain 的例子是 LangGraph，它称 LangGraph 或许最好被描述为既是运行时又是框架 | LangChain |
| MCP | 将 AI 应用连接到外部系统的开源标准 | modelcontextprotocol.io |

来源：LangChain、OpenAI、arXiv 论文和 MCP 文档，核对日期 2026 年 11 月 30 日。这些术语尚未固定，不同来源用法不同。

智能体 harness 对比智能体循环：循环是 harness 内部的一部分，除非你认同 Bolin，他把这两个词用于同一件事。智能体 harness 对比智能体框架：按我的理解，框架是你用来构建的东西，而 harness 是已经能运行的东西，但 LangChain 自己也说界限模糊。关于 DeepAgents，LangChain 写道它「自带电池」（batteries included）。它还承认 LangGraph「或许最好被描述为既是运行时又是框架」。arXiv 论文对十一个系统的源代码研究发现「没有任何智能体运行时导入通用智能体框架」。

MCP 不是 harness。它是一种将工具和数据接入 AI 应用的标准方式，它不运行循环。harness 可以把 MCP 服务器作为工具的一个来源。我的 [MCP 解释文章](https://spectrumailab.com/blog/mcp-explained-what-it-is-how-to-use-it-guide-2026) 完整介绍了它。

## Harness 工程

arXiv 摘要给出了定义：「harness 工程（Harness engineering）于 2026 年初被命名，是关于这种运行时的设计与演化。」

OpenAI 由 Ryan Lopopolo 撰写的文章《harness 工程：在智能体优先的世界中利用 Codex》发表于 2026 年 2 月 11 日。它没有定义 harness。Martin Fowler 的网站上有一篇 Birgitta Böckeler 的备忘录，指出该文章正文中只提到这个词一次。文章的观点是工程师的工作是「设计环境、明确意图并构建反馈循环」。它的数字：一个用五个月构建的产品，「0 行手写代码」，代码量在百万行量级，提出并合并了约 1,500 个 pull request。

Anthropic 的工程文章《面向长时运行智能体的有效 harness》描述了一个只改变 harness 的案例。它称 Claude Agent SDK 是「一个强大的、通用的智能体 harness，擅长编程」。在没有帮助的情况下，智能体试图「一次性造出整个应用」，而后续会话会过早地「宣布任务完成」。Anthropic 的修复在 harness 中，而非模型中。第一个会话用特殊提示设置环境，一个 `claude-progress.txt` 文件「记录智能体已经做了什么」以传递状态，后续会话则「一次只做一个功能」。

## 智能体 harness 示例

Claude Code、Codex CLI、DeepSeek Harness 和 Pi 是四个编程 harness。另外两个是 Claude Agent SDK 和 LangChain 的 DeepAgents，Anthropic 和 LangChain 的文章称它们为 harness。

#### 智能体 harness 示例

| 名称 | 出品方 | 许可证或状态 | 来源 |
| --- | --- | --- | --- |
| Claude Code | Anthropic | 非开源。仓库写明保留所有权利 | github.com/anthropics/claude-code |
| Codex CLI | OpenAI | Apache 2.0。被描述为在你计算机上本地运行的编程智能体 | github.com/openai/codex |
| DeepSeek Harness (dsh) | DeepSeek AI | MIT。被描述为开源智能体 harness | github.com/deepseek-ai/deepseek-harness |
| Pi | earendil-works GitHub 组织 | MIT。被描述为极简、可扩展的智能体 harness | github.com/earendil-works/pi |
| Claude Agent SDK | Anthropic | 2025 年由 Claude Code SDK 更名而来。Anthropic 称它是驱动 Claude Code 的 harness | Anthropic 博客，2025 年 9 月 29 日 |
| DeepAgents | LangChain | 被 LangChain 列为一种 harness | LangChain 博客，2025 年 10 月 25 日 |

来源：各项目自己的页面、Anthropic 和 LangChain 的文章以及 arXiv 论文，核对日期 2026 年 11 月 30 日。

arXiv 论文的十一个系统列表还包括 Gemini CLI、Mistral Vibe、OpenHands、Aider、Mini-SWE-Agent、Hermes、OpenCode 和 OpenClaw。我对这些不作任何论断。该论文的摘要末尾还提到了「一个 90 行的最小可行 harness 脚手架」。

## 你应该使用哪个 harness？

我测试的两个都通过了全部 33 项检查，因此检查并没有帮我做选择。我实际遇到的问题的是沙箱和成本读数，而 Claude Code 的读数在我修复前偏差了 42 倍。

对于我自己服务器上的 DeepSeek 任务，我使用 DeepSeek Harness，它的成本估算在我检查的那次运行中与我的计算相符。如果你在 DeepSeek 上运行 Claude Code，我 [配置文章](https://spectrumailab.com/blog/claude-code-deepseek-setup-cost-2026) 中的定价行可修复其成本读数。Anthropic 不支持这种配置。

## 阅读本系列

本系列的其他文章，以及我的 MCP 解释文章：

- [DeepSeek Harness vs Claude Code：12 次运行，花费不到 10 美分](https://spectrumailab.com/blog/deepseek-harness-vs-claude-code-2026)：12 次运行测试，包含隐藏检查和成本。
- [配合 DeepSeek 使用 Claude Code：配置与真实成本](https://spectrumailab.com/blog/claude-code-deepseek-setup-cost-2026)：9 项设置、高出 42 倍的读数以及 modelPricing 修复方法。
- [DeepSeek Harness 配置：安装、登录、24/7 服务器](https://spectrumailab.com/blog/deepseek-harness-setup-guide-2026)：在 Windows 上的全新安装，然后如何在服务器上作为 24/7 服务运行。
- [MCP 解释](https://spectrumailab.com/blog/mcp-explained-what-it-is-how-to-use-it-guide-2026)：MCP 是什么以及它如何把工具接入智能体。

## 我没有测试的内容

我的数字来自两个小任务、一个模型和一台机器。这不是基准测试，也不是排名。

- 其他模型。两个 harness 都运行 `deepseek-flash`。
- Gemini CLI、OpenHands、Aider 以及 arXiv 列表中的其他系统。
- Codex CLI、Pi、Claude Agent SDK 和 DeepAgents。我是根据它们自己的页面列出的，没有运行它们。
- 压缩（compaction），即 harness 如何缩短长历史记录，在两个工具上都没有测试。
- Claude Code 首次请求中多出的约 5,000 token 是否会改变模型的行为。我只测量了大小。
- DeepSeek Harness 为会话命名而发送的单独小请求。我只在 harness 日志中看到它，对 Claude Code 是否也这样做不作论断。

## 来源

- [arXiv：Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents](https://arxiv.org/abs/2609.00006)
- [OpenAI：Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
- [Turing Post：对 Michael Bolin 的访谈](https://www.turingpost.com/p/bolincodex)
- [OpenAI：Harness engineering, leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [Martin Fowler：harness engineering 备忘录](https://www.martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html)
- [Anthropic：Building agents with the Claude Agent SDK](https://claude.com/blog/building-agents-with-the-claude-agent-sdk)
- [Anthropic：Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [LangChain：Agent Frameworks, Runtimes, and Harnesses](https://www.langchain.com/blog/agent-frameworks-runtimes-and-harnesses-oh-my)
- [GitHub 上的 DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [GitHub 上的 Pi](https://github.com/earendil-works/pi)
- [GitHub 上的 Claude Code](https://github.com/anthropics/claude-code)
- [GitHub 上的 Codex CLI](https://github.com/openai/codex)
- [DeepSeek：API 定价](https://api-docs.deepseek.com/quick_start/pricing)
- [Model Context Protocol：介绍](https://modelcontextprotocol.io/docs/getting-started/intro)

所有页面均于 2026 年 11 月 30 日核对。测试运行来自我，所有标注为我的计算的数字都是按 DeepSeek 列表价对 token 数计价的结果，不是账单。

## 常见问题

### 用简单的话说，什么是智能体 harness？

它是围绕 AI 模型、让模型能够行动的程序。它把任务和工具列表发送给模型，运行模型请求的工具并返回结果。

### 智能体 harness 和智能体框架有什么区别？

按我的理解，框架是你用来构建自己的智能体的工具包，而 harness 是一个已经带有循环、工具和安全控制的运行时。LangChain 自己的文章也承认界限模糊，所以人们用不同的方式使用这两个词。

### 智能体 harness 和智能体循环有什么区别？

循环是 harness 的一部分：调用模型、运行它请求的工具、返回结果、重复。OpenAI 的 Michael Bolin 说 harness 就是他们有时称为智能体循环的东西。arXiv 论文使用更宽的含义，也涵盖工具、上下文和安全控制。

### MCP 是智能体 harness 吗？

不是。MCP 是将 AI 应用连接到外部系统的开源标准。它是把工具和数据接入 harness 的一种方式，本身不运行循环。

### 什么是 harness 工程？

arXiv 论文称它是对模型周围运行时的设计与演化，是 2026 年初命名的一门学科。OpenAI 在 2026 年 2 月一篇关于用 Codex 构建的文章中使用了这个术语。Anthropic 把 harness 变更而非模型变更描述为其对长时编程任务的修复。

### 哪些智能体 harness 是开源的？

DeepSeek Harness 和 Pi 采用 MIT 许可证，OpenAI 的 Codex CLI 采用 Apache 2.0。Claude Code 不是开源软件，其仓库写明保留所有权利。
