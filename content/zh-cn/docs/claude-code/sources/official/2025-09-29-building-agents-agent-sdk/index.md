---
title: "用 Claude Agent SDK 构建智能体"
linkTitle: "用 Agent SDK 构建智能体"
date: 2025-09-29
originalTitle: "Building agents with the Claude Agent SDK"
sourceUrl: "https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk"
altUrls: ["https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk"]
author: "Thariq Shihipar"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 扩展机制, 多智能体]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。工程博客原地址现重定向到 claude.com 文章页，按同一篇处理。原文存为 original.md。已翻译。

**内容摘要**：文章宣布将 Claude Code SDK 更名为 Claude Agent SDK，称 Claude Code 已驱动 Anthropic 几乎所有主要的 agent 循环。核心设计原则是给智能体一台计算机，让它像程序员一样使用终端、文件和 bash。文章按 gather context、take action、verify work 的反馈循环组织：上下文方面讲 agentic search 与文件系统、语义搜索（建议先用前者）、默认支持的 subagent（用于并行与隔离上下文）、接近上下文上限时自动压缩；行动方面讲工具、bash、代码生成、MCP；验证方面讲规则（如 lint）、截图视觉反馈和 LLM 作为评判者（不够稳健且延迟高）。最后给出测试与改进智能体的检查问题。

**保留理由**：系统阐述 Claude Code 的 agent harness 抽象出的各个组件（上下文获取、subagent、压缩、工具、验证循环）及其取舍，是研究 agent 循环与上下文管理的一手官方材料。

---

用 Claude Agent SDK 构建智能体

去年，我们与客户一起分享了[构建有效智能体](https://www.anthropic.com/engineering/building-effective-agents)的经验。在那之后，我们发布了 [Claude Code](https://claude.com/product/claude-code)，这是一个智能体式编程方案，最初是为了提升 Anthropic 内部开发者的生产效率而构建的。

在过去的几个月里，Claude Code 早已不只是一个编程工具。在 Anthropic，我们把它[用于](https://www.anthropic.com/news/how-anthropic-teams-use-claude-code)深度研究、视频创作和记笔记，以及其他数不清的非编程用途。事实上，它已经开始驱动我们几乎所有主要的智能体循环。

换句话说，[驱动 Claude Code 的智能体外壳](https://claude.com/resources/articles/harnessing-claudes-intelligence)（Claude Code SDK）也能驱动许多其他类型的智能体。为了反映这一更广阔的愿景，我们把 Claude Code SDK 更名为 Claude Agent SDK。

在这篇文章中，我们将重点说明为什么构建 Claude Agent SDK、如何用它构建你自己的智能体，并分享我们团队自己的部署中总结出的最佳实践。

## 给 Claude 一台计算机

Claude Code 背后的[关键设计原则](https://www.youtube.com/watch?v=vLIDHi-1PVU)是：Claude 需要程序员每天都在用的那些工具。它需要能在代码库中找到合适的文件、编写和编辑文件、lint 代码、运行代码、调试、编辑，有时还要反复执行这些操作，直到代码成功。

我们发现，让 Claude 访问用户的计算机（通过终端），它就具备了像程序员那样写代码所需的一切。

但这也让 Claude Code 中的 Claude 在*非*编程任务上变得有效。通过给它运行 bash 命令、编辑文件、创建文件和搜索文件的工具，Claude 可以读取 CSV 文件、搜索网页、构建可视化、解读指标，以及做各种其他数字工作——简而言之，就是创建拥有计算机的通用智能体。Claude Agent SDK 背后的关键设计原则就是给你的智能体一台计算机，让它们像人一样工作。

## 创建新类型的智能体

我们相信，给 Claude 一台计算机，能解锁构建比以前更有效的智能体的能力。例如，用我们的 SDK，开发者可以构建：

- **金融智能体**：构建能理解你的投资组合和目标，并通过访问外部 API、存储数据和运行代码进行计算来帮你评估投资的智能体。
- **个人助理智能体**。构建能帮你预订旅行、管理日历，还能通过连接你的内部数据源、跨应用跟踪上下文来安排约会、整理简报等的智能体。
- **客户支持智能体：** 构建能处理高度含糊的用户请求（比如客服工单）的智能体，方式是收集和查看用户数据、连接外部 API、回复用户消息，并在需要时升级给人工。
- **深度研究智能体**：构建能在大量文档集合中做全面研究的智能体，方式是搜索文件系统、分析和综合多个来源的信息、跨文件交叉引用数据，并生成详细报告。

还有更多。归根结底，SDK 给你的是构件（primitives），让你为任何想自动化的工作流构建智能体。

## 构建你的智能体循环

在 Claude Code 中，Claude 常常在一个特定的反馈循环中运行：获取上下文 -> 采取行动 -> [验证工作](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills) -> 重复。

![智能体反馈循环](images/img-01-bca6b7.png)

智能体常常在一个特定的反馈循环中运行：获取上下文 -> 采取行动 -> 验证工作 -> 重复。

这提供了一个有用的思路，用来思考其他智能体以及应该赋予它们哪些能力。为了说明这一点，我们会走一遍如何在 Claude Agent SDK 中构建一个邮件智能体的例子。

## 获取上下文

开发智能体时，你想给它的不只是一个提示词：它需要能获取并更新自己的上下文。以下是 SDK 中的功能可以如何帮上忙。

### **智能体式搜索与文件系统**

文件系统代表的是*可能*被拉进模型上下文的信息。

当 Claude 遇到大型文件（比如日志或用户上传的文件）时，它会决定用 `grep` 和 `tail` 之类的 bash 脚本以何种方式把它们加载进上下文。本质上，智能体的文件夹和文件结构变成了[上下文工程](http://anthropic.com/news/context-management)的一种形式。

我们的邮件智能体可能会把之前的对话存放在一个叫「Conversations」的文件夹里。这样当被问及这些对话时，它就能在其中搜索作为自己的上下文。

![](images/img-02-523297.jpg)

### **语义搜索**

[语义搜索](https://www.anthropic.com/news/contextual-retrieval)通常比智能体式搜索更快，但不够准确、更难维护，也不够透明。它把相关的上下文「分块」，把这些块嵌入为向量，然后通过查询这些向量来搜索概念。鉴于它的局限，我们建议从智能体式搜索开始，只有在你需要更快的结果或更多变体时才加入语义搜索。

### **子智能体**

Claude Agent SDK 默认支持子智能体（subagents）。[子智能体](https://docs.claude.com/en/api/agent-sdk/subagents)有用的主要原因有两个。第一，它们实现并行化：你可以启动多个子智能体同时处理不同任务。第二，它们有助于管理上下文：子智能体使用自己[隔离的上下文窗口](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)，只把相关信息送回编排者（orchestrator），而不是它们的完整上下文。这让它们非常适合需要筛选大量信息、而其中大部分都不会有用的任务。

在设计我们的邮件智能体时，我们可能会给它一个「搜索子智能体」能力。邮件智能体随后可以并行启动多个搜索子智能体——每个针对你的邮件历史运行不同的查询——让它们只返回相关的摘录，而不是完整的邮件串。

### **压缩**

当智能体长时间运行时，上下文维护变得至关重要。Claude Agent SDK 的压缩（compact）功能会在上下文接近上限时自动总结之前的消息，这样你的智能体就不会耗尽上下文。它建立在 Claude Code 的[compact 斜杠命令](https://docs.claude.com/en/docs/claude-code/sdk/sdk-slash-commands#%2Fcompact-compact-conversation-history)之上。

## 采取行动

一旦你获取了上下文，就会想给智能体灵活的行动方式。

### **工具**

[工具](https://www.anthropic.com/engineering/writing-tools-for-agents)是智能体执行任务的主要构件。工具在 Claude 的上下文窗口中很醒目，使它们成为 Claude 决定如何完成一项任务时会考虑的主要操作。这意味着你应该有意识地设计工具，以最大化上下文效率。你可以在我们的博文[为智能体编写有效的工具——与智能体一起](https://www.anthropic.com/engineering/writing-tools-for-agents)中看到更多最佳实践。

因此，你的工具应该就是你希望智能体执行的主要操作。了解如何在 Claude Agent SDK 中制作[自定义工具](https://docs.claude.com/en/api/agent-sdk/custom-tools)。

对我们的邮件智能体来说，我们可能会定义「`fetchInbox`」或「`searchEmails`」这类工具，作为智能体主要的、最频繁的操作。

### **Bash 与脚本**

Bash 作为一个通用工具很有用，能让智能体利用计算机做灵活的工作。

在我们的邮件智能体中，用户可能在附件里存有重要信息。Claude 可以写代码下载 PDF、把它转成文本，并在其中搜索以找到有用的信息，如下所示：

![](images/img-03-f4ac4d.jpg)

### **代码生成**

Claude Agent SDK 擅长代码生成——而且理由充分。代码精确、可组合、可无限复用，是让智能体可靠执行复杂操作的理想输出。

构建智能体时，考虑一下：哪些任务适合用代码来表达？通常，答案会解锁显著的能力。

例如，我们最近在 [Claude.AI](http://claude.ai/redirect/website.v1.bdb29daa-1a07-41ec-87f6-579dc33634bd) 上推出的[文件创建](https://www.anthropic.com/news/create-files)完全依赖代码生成。Claude 编写 Python 脚本以创建 Excel 表格、PowerPoint 演示文稿和 Word 文档，确保格式一致，以及实现很难用其他方式达成的复杂功能。

在我们的邮件智能体中，我们可能想让用户为收到的邮件创建规则。为此，我们可以编写在该事件上运行的代码：

![](images/img-04-ca9543.jpg)

### **MCP**

[Model Context Protocol](https://modelcontextprotocol.io/)（MCP）提供到外部服务的标准化集成，自动处理认证和 API 调用。这意味着你可以把智能体连接到 Slack、GitHub、Google Drive 或 Asana 等工具，而无需自己编写自定义集成代码或管理 OAuth 流程。

对我们的邮件智能体来说，我们可能想 `search Slack messages` 以了解团队的上下文，或者 `check Asana tasks` 看是否已经有人被分配去处理某个客户请求。有了 MCP 服务器，这些集成开箱即用——你的智能体只需调用 `search\_slack\_messages` 或 `get\_asana\_tasks` 之类的工具，剩下的由 MCP 处理。

不断壮大的 [MCP 生态](https://github.com/modelcontextprotocol/servers)意味着，随着预置集成陆续出现，你可以快速给智能体添加新能力，把精力集中在智能体行为上。

## 验证你的工作

Claude Agent SDK 通过评估自己的工作来闭合智能体循环。能检查和改进自己输出的智能体从根本上更可靠——它们在错误累积之前就抓住错误，在偏离时自我纠正，并在迭代中变得更好。

关键是给 Claude 具体的方式来评估它的工作。以下是我们发现有效的三种做法：

### **定义规则**

最好的反馈形式是为输出提供清晰定义的规则，然后说明哪些规则没通过、为什么。

[代码 lint](https://stackoverflow.com/questions/8503559/what-is-linting)是一种极好的基于规则的反馈形式。反馈越深入越好。例如，生成 TypeScript 并对它做 lint，通常比生成纯 JavaScript 更好，因为它为你提供了多个额外的反馈层。

在生成一封邮件时，你可能想让 Claude 检查邮件地址是否有效（如果无效就抛出错误），以及用户之前是否给他们发过邮件（如果发过就抛出警告）。

### **视觉反馈**

用智能体完成视觉任务时，比如 UI 生成或测试，视觉反馈（以截图或渲染图的形式）会很有帮助。例如，如果发送一封带 HTML 格式的邮件，你可以对生成的邮件截图，并把它交回模型做视觉验证和迭代改进。模型随后会检查视觉输出是否符合要求。

例如：

- **布局** - 元素位置是否正确？间距是否合适？
- **样式** - 颜色、字体和格式是否与预期一致？
- **内容层次** - 信息是否以正确的顺序呈现，并有恰当的强调？
- **响应式** - 看起来是否破损或拥挤？（不过单张截图能提供的视口信息有限）

使用 Playwright 之类的 MCP 服务器，你可以自动化这个视觉反馈循环——对渲染后的 HTML 截图、截取不同的视口尺寸，甚至测试交互元素——全都在你的智能体工作流内完成。

![Claude 对由智能体生成的一封邮件正文给出视觉反馈。](images/img-05-ae7ab5.jpg)

来自大语言模型（LLM）的视觉反馈可以为你的智能体提供有用的指引。

### **LLM 作为评判者**

你也可以让另一个语言模型基于模糊的规则「评判」你的智能体的输出。这通常不是一种很稳健的方法，并且可能有严重的延迟代价，但对于任何性能提升都值得付出代价的应用来说，它会有帮助。

我们的邮件智能体可能会让一个单独的子智能体评判其草稿的语气，看它们是否与用户之前的消息相符。

## 测试和改进你的智能体

在走过几遍智能体循环之后，我们建议测试你的智能体，确保它装备良好、能胜任任务。改进智能体的最好方式是仔细看它的输出，尤其是它失败的案例，并站在它的立场上想：它是否有完成工作所需的[正确工具](https://www.anthropic.com/engineering/writing-tools-for-agents)？

在评估你的智能体是否装备良好、能否胜任工作时，还可以问以下这些问题：

- 如果你的智能体误解了任务，它可能缺少关键信息。你能否调整搜索 API 的结构，让它更容易找到需要知道的东西？
- 如果你的智能体反复在某个任务上失败，你能否在工具调用中加入一条正式的规则来识别并修复这个失败？
- 如果你的智能体无法修复自己的错误，你能否给它更有用或更有创意的工具，让它以不同方式处理问题？
- 如果你的智能体在你添加功能时表现波动，就基于客户使用情况构建一个有代表性的测试集，用于程序化评估（eval）。

## 开始使用

Claude Agent SDK 让构建自主智能体变得更容易：它让 Claude 访问一台计算机，在那里它可以写文件、运行命令，并迭代自己的工作。

把智能体循环放在心上（获取上下文、采取行动，以及验证工作），你就能构建出可靠、易于部署和迭代的智能体。

你今天就可以[开始使用](https://docs.claude.com/en/api/agent-sdk/overview) Claude Agent SDK。对于已经在 SDK 上构建的开发者，我们建议按照[这份指南](https://docs.claude.com/en/docs/claude-code/sdk/migration-guide)迁移到最新版本。

## 致谢

作者 Thariq Shihipar，Molly Vorwerck、Suzanne Wang、Alex Isken、Cat Wu、Keir Bradwell、Alexander Bricken 和 Ashwin Bhat 提供了意见和编辑。
