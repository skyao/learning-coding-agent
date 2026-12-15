---
title: "“主流 harness 越来越重”：微软开源仅用 Bash 的智能体，得分超过 Claude Code 和 Codex"
linkTitle: "微软开源 Freehand"
date: 2026-12-14
originalTitle: "\"Mainstream harnesses have grown heavy\": Microsoft open-sourced a Bash-only agent that outscores Claude Code and Codex"
sourceUrl: "https://thenewstack.io/microsoft-freehand-agent-harness/"
author: "Paul Sawers"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, Agent循环, 实测评测, 安全]
products: [claude-code, codex, antigravity, opencode, pi, deepseek-harness]
reprintUrl: "https://web.archive.org/web/20261214164626/https://thenewstack.io/microsoft-freehand-agent-harness/"
dateNote: "date 取页面 article:published_time（2026-12-14T16:02:30+00:00）；依据 Wayback 快照 20261214164626。"
---

{{< source-info >}}

**收录说明**：The New Stack 的报道，作者 Paul Sawers，报道微软研究院与三所中国高校开源 Freehand 及论文要点，包含仓库采用数据、桌面应用、安全限制与 Microsoft Agent Framework 复现实验。原站对直接下载返回 Cloudflare 挑战，按用户长期授权改用 Wayback 快照（20261214164626）下载，用 extract.py 抽取 `.content-column-post-body`；删去栏目导航、标题、署名、头图与图注、页尾作者简介、roadmap.sh 推广、分享与推荐区；保留文中 2 张图片（含动图）并下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：微软与三所中国高校的研究人员推出实验性开源智能体 harness Freehand，代码于 12 月 1 日低调发布，发布后已获得超过 11,000 GitHub stars 和 900 forks，在截至 12 月 13 日的一周是 GitHub 上增长第八快的仓库，并跻身过去一个月新创建仓库 stars 前五。其论文《Freehand: The Bitter Lesson Comes to Agent Harnesses》于 12 月初发表，主张主流 harness 已变得沉重；Freehand 默认系统提示约 200 词，只给模型 Bash、自行管理工作记忆的能力和资源消耗信息，并在 MIT 许可下发布。在覆盖五个基准、使用 GPT-6-astra 与 Claude Opus 5.5 的测试中，Freehand 平均得分 63.2%，对比第一方 harness Codex 与 Claude Code 的 58.4%，单任务平均成本 3.41 美元对 6.48 美元、降低约 47%，平均耗时 31.7 分钟对 33 分钟；但在使用 Claude Sonnet 5.5、GPT-6 Sol 等能力较弱模型的另一组测试中，这些模型在第一方 harness 上表现更好。项目被定为 alpha 阶段，没有内置沙箱或命令审批机制，README 警告模型命令以用户权限运行且不会先询问；微软高级软件工程师 Eduard van Valkenburg 还在博客中演示用 Microsoft Agent Framework 现有组件复刻 Freehand 核心设计，并用 Docker 隔离命令执行，其序列化 bug 实验中 GitHub Copilot CLI 与受 Freehand 启发的智能体使用四个模型的五次尝试均得到相同修复并通过 48 项独立检查，四个模型成本从 GPT-6-astra 的 0.79 美元到 Claude Haiku 5.5 的半美分不等。

**保留理由**：这篇资料提供 Freehand 从 12 月 1 日发布到 12 月 13 日当周的采用数据、约 200 词默认提示词与模型自助管理上下文等设计细节、与第一方 harness 的基准和成本对比及弱模型例外，以及 alpha 阶段无沙箱的安全警示和用 Microsoft Agent Framework 复刻设计的实验记录。

---

微软研究人员表示，沉重的 harness 如今正在阻碍前沿模型。把控制权交给模型几乎将成本减半，但较弱的模型仍然受益于更具规定性的 harness。

应该由谁来决定 AI 智能体如何处理任务：构建 harness 的人，还是模型本身？

这是来自微软和三所中国高校的一组研究人员试图用 [Freehand](https://microsoft.github.io/FreeHand/) 回答的问题。Freehand 是一个实验性的开源智能体 harness，赋予 AI 模型对其运作方式大得多的自主权。

而且可以说，开发者已经注意到了它。自微软在 12 月 1 日低调发布代码以来，[Freehand 仓库](https://github.com/microsoft/FreeHand/)已获得超过 11,000 个 GitHub stars 和 900 个 forks。据 star 追踪网站 [MostStarred](https://moststarred.com/trending/week) 称，在截至 12 月 13 日的一周里，它是整个 GitHub 上增长第八快的仓库；同时据 [GitHub 的仓库搜索](https://github.com/search?q=created%3A%3E2026-11-13&type=repositories&s=stars&o=desc)显示，它也跻身过去一个月创建的新仓库中 stars 最多的前五名。

## 苦涩的教训

在 12 月初发表的一篇题为《*Freehand: The Bitter Lesson Comes to Agent Harnesses*》的[论文](https://arxiv.org/pdf/2612.02442)中，作者们主张，Claude Code 和 Codex 等流行智能体 harness 内置的许多机制，越来越不利于它们本应支持的模型发挥性能。

事实上，这个标题是在向强化学习先驱、图灵奖得主 [Rich Sutton](https://www.researchgate.net/profile/Richard-Sutton-6) 一篇[有影响力的 2019 年文章](https://bitterlesson.org/)致意。Sutton 借鉴七十年的 AI 研究，认为利用不断增长的计算能力的通用方法，最终会胜过那些依赖明确编码进系统的人类专业知识的方法——「苦涩的教训」（bitter lesson）在于，研究人员为将知识建构进 AI 系统而付出的许多艰辛工作，最终都变得多余。

Freehand 的研究人员认为，类似的模式正在智能体 harness 设计中上演。在最基本的层面上，harness 运行一个循环：向模型提供上下文，执行模型请求的动作，再把结果反馈回去，以便模型决定下一步做什么。

> 「主流 harness 已经变得笨重。」

围绕这个循环，作者指出「主流 harness 已经变得笨重」。例如，Codex 提供了数千词的行为指令和 20 多个可调用工具；Claude Code 拥有同样庞大的工具集，并在执行过程中发出提醒；Gemini CLI 则规定了一套研究、规划和执行的流程。

这些机制是为了弥补早期几代 AI 模型的局限而引入的。研究人员认为，随着这些模型能力增强，正是那些为支持它们而设计的机制，有可能反过来妨碍它们。

研究人员指出：「对较弱的模型来说，这些预设是拐杖；对前沿模型来说，它们变成了牢笼。」

已经有一些精简智能体 harness 的先例。[DeepSeek 的开源智能体 harness](https://thenewstack.io/deepseek-harness-open-source-plugins/)于 8 月首次亮相，其中包含一个极简模式，只向模型暴露两个工具：Bash shell 和文本编辑器。

还有 [Pi](https://thenewstack.io/pi-agent-mcp-codemode/)，这是一个轻量、可扩展的编程智能体，它通过让模型按需发现 Model Context Protocol（MCP）工具而非预先加载其定义，来节省上下文空间。

事实上，Freehand 的作者也特别提到 Pi 对他们自己项目的影响。

他们写道：「在实践者系统中，Pi 是一个关键的概念先驱，启发了极简主义方向，它主张前沿模型已经知道如何在没有繁重提示词的情况下充当编程智能体，并倡导轻量的 shell 工具。」

借助 Freehand，研究人员本质上是要测试：当模型得到的仅是一个 Bash shell、管理自己工作记忆的能力以及有关资源消耗的信息时，会发生什么。

研究人员总结道：「随着模型变得更强，最好的 harness 是做出最少决定的那一个。」

> 「随着模型变得更强，最好的 harness 是做出最少决定的那一个。」

## 让 Freehand 投入工作

微软已根据宽松的 MIT 许可证发布 Freehand，开发者可以通过终端、浏览器或桌面应用将其用作独立的编程智能体。

Freehand 属于 Microsoft Research 更大范围的 [AgentOpt 系列](https://github.com/microsoft/FreeHand/#agentopt-series)，该系列是一组研究项目，探索如何改进 AI 智能体系统的不同组件，包括技能、训练环境和评估器。

目前处于 beta 阶段的桌面应用具有熟悉的聊天界面，旁边还有文件浏览器、Git 控件和终端。在一个演示中，研究人员让 OpenAI 的 GPT-6-astra 模型为名为 `textkit.py` 的 Python 文件添加一个 `word_count` 函数，并连同测试一起完成。模型检查现有代码，实现该函数，编写七个新测试，并运行完整测试套件，全部 12 个测试在 22 秒内通过。

开发者可以在桌面和终端界面之间切换而不丢失会话，也可以通过 [Agent Client Protocol](https://agentclientprotocol.com/) 在兼容的代码编辑器中访问 Freehand。

![Freehand 桌面编程智能体运行中的画面。](images/img-01-011332.gif)

*Freehand 的桌面编程智能体正在运行。*

然而，后台发生的事情与大多数编程智能体大不相同。Freehand 的默认系统提示词大约 200 词，主要用于解释模型所处的运行环境。借助 Bash，模型可以自行设计工具和脚本、决定命令应运行多久，并直接编辑自己的对话历史以丢弃不再需要的信息。

如果开发者愿意，可以启用自动上下文压缩，但它默认处于禁用状态。Freehand 还保留了一种回退机制：当对话无法再容纳于模型上下文窗口时，会对其进行总结。

研究人员发现，这种方法可能对成本产生特别显著的影响。在使用 OpenAI 的 GPT-6-astra 和 Anthropic 的 Claude Opus 5.5 的五个基准上，Freehand 平均得分为 63.2%，而这两个模型各自的第一方 harness——Codex 和 Claude Code——为 58.4%。每任务平均成本为 $3.41，对比 $6.48，降低了约 47%。

Freehand 在这两项指标上也领先于 OpenCode、Pi 和 DeepSeek Harness。执行时间差异不那么明显，Freehand 平均每任务 31.7 分钟，第一方 harness 为 33 分钟。

![Freehand 与竞争智能体 harness 的基准结果对比。](images/img-02-df2c29.png)

*Freehand 与竞争智能体 harness 的基准结果对比。*

不过，这些结果有一个重要的限定条件。当研究人员使用能力较弱的模型（包括 Claude Sonnet 5.5 和 GPT-6 Sol）另行进行一组测试时，这些模型在各自的第一方 harness 上表现更好。这表明考虑采用 Freehand 的开发者需要特别留意搭配使用的模型。

## 给模型自由发挥的空间

Freehand 可以通过 `pip install freehand-ai` 从 [Python Package Index（PyPI）](https://pypi.org/project/freehand-ai/) 安装，之后开发者可以用其首选的模型提供方进行身份验证，并从项目目录启动智能体。

Freehand 直接支持 OpenAI 和 Anthropic，也支持通过 Amazon Bedrock、Microsoft Foundry、Google Vertex AI 和 OpenAI 兼容 API 提供的模型。ChatGPT Plus 和 Pro 订阅者还可以使用现有账户登录，开发者可以在会话中途切换模型和提供方。

Freehand 支持 macOS 和 Linux，其终端和浏览器界面也可通过 Windows Subsystem for Linux（WSL2）在 Windows 上访问。开发者可以直接从项目的 [GitHub Releases 页面](https://github.com/microsoft/FreeHand/releases)下载桌面应用，预览版安装程序适用于 Apple Silicon Mac 和 Linux。这些安装程序目前未签名，不过开发者也可以从源码构建应用。原生 Windows 支持正在开发中。

然而，Freehand 设计中影响较大的一个方面涉及安全。该项目被微软定为 alpha 阶段软件，没有内置的沙箱或命令审批机制。

开发者在项目的 [README](https://github.com/microsoft/FreeHand/blob/main/README.md) 中警告说：「Alpha。Freehand 没有沙箱：模型的命令以你的权限运行，而且没有任何东西会先询问。」

这意味着智能体可以访问用户的文件、网络、凭据和环境变量。微软建议在处理不受信任的代码时在容器或虚拟机中运行 Freehand。该项目还表示不收集任何遥测数据，并且项目特定的指令和技能只会从用户明确信任的目录加载。

这项研究还可能对开发者如何构建自己的智能体产生影响。在上周四的一篇[博客文章](https://devblogs.microsoft.com/agent-framework/freehand-with-maf/)中，微软资深软件工程师 [Eduard van Valkenburg](https://www.linkedin.com/in/eavanvalkenburg/)演示了开发者如何使用 [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) 的现有组件复刻 Freehand 的核心设计，而无需对框架本身做任何改动。他的 Python 示例也使用 Docker 隔离命令执行。

为了检验这种方法，van Valkenburg 让 GitHub Copilot CLI 和他受 Freehand 启发的智能体（运行四个不同的模型）修复 Agent Framework 代码库中的一个序列化 bug。全部五次尝试都产生了相同的修复，并通过了 48 项独立检查，不过在实验性 harness 中运行这四个模型的估计成本从 GPT-6-astra 的 $0.79 到 Claude Haiku 5.5 的半美分不等。

> 「引人注目的是，一小批现有 Agent Framework 组件的组合得出了相同的修复，而且模型选择变成了一项你可以直接在计量表上看到的成本杠杆。」

van Valkenburg 承认这个 bug 相对简单，更复杂的任务可能需要能力更强的模型。但这个实验说明了开发者如何构建自己的轻量智能体，并根据单个任务的需求调整模型选择。

van Valkenburg 写道：「引人注目的是，一小批现有 Agent Framework 组件的组合得出了相同的修复，而且模型选择变成了一项你可以直接在计量表上看到的成本杠杆。」
