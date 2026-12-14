---
title: "Claude 4 发布，Claude Code 正式可用"
linkTitle: "Claude 4 与 Claude Code GA"
date: 2025-05-22
originalTitle: "Introducing Claude 4"
sourceUrl: "https://www.anthropic.com/news/claude-4"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [发布, 产品形态, 扩展机制, 模型]
products: [claude-code]
updatedAt: "2026-11-12"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。一张约 10 MB 的动图（Pokemon Red 导航笔记）改为指向原图的链接行。原文存为 original.md。已翻译。

**内容摘要**：Anthropic 发布 Claude Opus 4 和 Claude Sonnet 4，Opus 4 在 SWE-bench 上为 72.5%、Terminal-bench 为 43.2%，Sonnet 4 在 SWE-bench 上为 72.7%；定价 Opus 4 为每百万 token 15/75 美元，Sonnet 4 为 3/15 美元。两个模型支持扩展思考期间调用工具，并支持并行工具调用；给予本地文件访问时记忆能力显著提升，Opus 4 会创建记忆文件。相比 Sonnet 3.7，两者在易走捷径的 agent 任务上采取捷径或钻漏洞的概率低 65%。Claude Code 正式可用：提供 VS Code 和 JetBrains 的 beta 扩展，编辑直接显示在文件中；发布可扩展的 Claude Code SDK；Claude Code on GitHub 进入 beta，可在 PR 中标记 Claude Code 处理评审意见和 CI 错误，通过 /install-github-app 安装。

**保留理由**：记录 Claude Code 从研究预览到正式发布时新增的 IDE 集成、SDK 和 GitHub 后台任务三种交付形态，以及模型侧的并行工具调用与记忆文件能力。

---

推出 Claude 4

今天，我们推出下一代 Claude 模型：**Claude Opus 4** 和 **Claude Sonnet 4**，为编码、高级推理和 AI agent 树立新标准。

Claude Opus 4 是世界上最好的编码模型，在复杂、长时间运行的任务和 agent 工作流上保持稳定的表现。Claude Sonnet 4 是 Claude Sonnet 3.7 的重大升级，提供更出色的编码和推理能力，同时更精确地遵循你的指令。

除了模型，我们还宣布：

- **带工具使用的扩展思考（beta）**：两个模型都能在扩展思考期间使用工具——例如[网页搜索](https://docs.anthropic.com/en/docs/build-with-claude/tool-use/web-search-tool)，让 Claude 在推理与工具使用之间交替，以改进回答。
- **新的模型能力**：两个模型都能并行使用工具、更精确地遵循指令，并且在开发者给予本地文件访问权限时，展现出显著提升的记忆能力，能够提取并保存关键事实，以保持连续性并随着时间积累隐性知识。
- **Claude Code 现已正式可用**：在研究预览期间收到大量积极反馈后，我们正在扩展开发者与 Claude 协作的方式。Claude Code 现在支持通过 GitHub Actions 运行后台任务，并与 VS Code 和 JetBrains 原生集成，把修改直接显示在你的文件中，实现无缝的结对编程。
- **新的 API 能力：** 我们在 API 上发布[四项新能力](https://www.anthropic.com/news/agent-capabilities-api)，让开发者构建更强大的 AI agent：代码执行工具、MCP connector、Files API，以及可将提示缓存最长一小时的能力。

Claude Opus 4 和 Sonnet 4 是混合模型，提供两种模式：近乎即时的回答，以及用于更深层推理的扩展思考。Pro、Max、Team 和 Enterprise 版 Claude 套餐包含这两个模型和扩展思考，Sonnet 4 也向免费用户提供。两个模型都在我们的 API、Amazon Bedrock 和 Google Cloud 的 Vertex AI 上提供。定价与之前的 Opus 和 Sonnet 模型保持一致：Opus 4 为每百万 token（输入/输出）15/75 美元，Sonnet 4 为 3/15 美元。

## Claude 4

Claude Opus 4 是我们迄今最强大的模型，也是世界上最好的编码模型，在 SWE-bench（72.5%）和 Terminal-bench（43.2%）上领先。它在需要专注投入和数千个步骤的长时间运行任务上保持稳定的表现，能够连续工作数小时——大幅超越所有 Sonnet 模型，并显著扩展了 AI agent 能完成的事情。

Claude Opus 4 擅长编码和复杂问题求解，为前沿 agent 产品提供支持。**Cursor** 称它在编码上达到最先进水平，是在复杂代码库理解上的飞跃。**Replit** 报告它在跨多个文件的复杂改动上精度提升、进展显著。**Block** 称它是第一个在其 agent *codename goose* 中提升编辑和调试期间代码质量的模型，同时保持完整的性能与可靠性。**Rakuten** 用一项要求苛刻的开源重构验证了它的能力，该重构独立运行了 7 小时并保持稳定表现。**Cognition** 指出 Opus 4 擅长解决其他模型无法应对的复杂挑战，成功处理了此前模型遗漏的关键动作。

Claude Sonnet 4 显著提升了 Sonnet 3.7 业界领先的能力，在编码上表现出色，SWE-bench 达到最先进的 72.7%。该模型在内部和外部用例中平衡了性能与效率，并增强了可控性，让你对实现方式有更强的掌控。虽然它在多数领域不及 Opus 4，但提供了能力与实用性的最优组合。

**GitHub** 称 Claude Sonnet 4 在 agent 场景中表现优异，并将把它作为驱动 GitHub Copilot 新编码 agent 的模型引入。**Manus** 强调它在遵循复杂指令、清晰推理和美观输出方面的改进。**iGent** 报告 Sonnet 4 擅长自主开发多功能的 app，问题求解和代码库导航也大幅改善——把导航错误从 20% 降到接近零。**Sourcegraph** 称该模型有望成为软件开发的一次重大飞跃——它能更长时间保持正轨、更深入地理解问题，并提供更优雅的代码质量。**Augment Code** 报告成功率更高、代码编辑更精细，在复杂任务中工作更细致，使其成为他们主要模型的首选。

这些模型全面推进了客户的 AI 战略：Opus 4 在编码、研究、写作和科学发现方面拓展边界，而 Sonnet 4 把前沿性能带到日常用例中，成为 Sonnet 3.7 的直接升级。

![Claude 与其他大语言模型在软件工程任务上的柱状图对比](images/img-01-a55ce6.webp)

Claude 4 模型在 SWE-bench Verified 上领先，这是一个衡量真实软件工程任务表现的基准。方法说明见附录。

## 模型改进

除了带工具使用的扩展思考、并行工具执行和记忆改进，我们还显著减少了模型使用捷径或漏洞来完成任务的行为。在特别容易走捷径和钻漏洞的 agent 任务上，两个模型出现这种行为的可能性都比 Sonnet 3.7 低 65%。

Claude Opus 4 在记忆能力上也大幅超越所有此前的模型。当开发者构建的应用为 Claude 提供本地文件访问权限时，Opus 4 会熟练地创建和维护「记忆文件」来保存关键信息。这带来了更好的长期任务意识、连贯性和 agent 任务表现——比如 Opus 4 在玩 Pokémon 时创建了一份「导航指南」。

[动图：Claude 记忆中的一条视觉笔记，描绘了游戏 Pokémon Red 的导航指南。](https://assets.claude.com/e51564bb5ce9597dbfc59bbab13a0efbe25a7d66.gif)

记忆：当获得本地文件访问权限时，Claude Opus 4 会记录关键信息以帮助改进它的游戏表现。上图所示的笔记是 Opus 4 玩 Pokémon 时真实记录的笔记。

最后，我们为 Claude 4 模型引入了思考摘要，用一个小模型来压缩冗长的思考过程。这种摘要只在约 5% 的情况下需要——大多数思考过程都足够短，可以完整显示。需要原始思维链做高级提示工程的用户，可以就我们的新 Developer Mode [联系销售](https://www.anthropic.com/contact-sales)，以保留完整访问权限。

## Claude Code

Claude Code 现已正式可用，把 Claude 的能力带到你更多的开发工作流中——在终端里、你喜欢的 IDE 中，以及通过 Claude Code SDK 在后台运行。

面向 VS Code 和 JetBrains 的新 beta 扩展把 Claude Code 直接集成到你的 IDE 中。Claude 提出的修改会以内联方式出现在你的文件里，在熟悉的编辑器界面中简化审阅和跟踪。只需在你的 IDE 终端中运行 Claude Code 即可安装。

在 IDE 之外，我们发布了可扩展的 Claude Code SDK，让你可以用与 Claude Code 相同的核心 agent 构建自己的 agent 和应用。我们还发布了一个展示 SDK 能做什么的示例：Claude Code on GitHub，目前处于 beta。在 PR 中标记 Claude Code，让它回应评审意见、修复 CI 错误或修改代码。要安装，在 Claude Code 中运行 /install-github-app。

[视频：YouTube 视频](https://www.youtube.com/watch?v=L_WFEgry87M)

## 开始使用

这些模型是迈向虚拟协作者的一大步——保持完整上下文、在更长项目中保持专注，并带来变革性的影响。它们经过了广泛的测试与评估，以尽量降低风险、最大化安全，包括为 ASL-3 等更高的 AI 安全等级[实施相应措施](https://www.anthropic.com/news/activating-asl3-protections)。

我们很期待看到你会创造什么。今天就通过 [Claude](https://claude.ai/)、[Claude Code](https://www.anthropic.com/claude-code) 或你选择的平台开始使用。

*一如既往，你的[反馈](mailto: feedback@anthropic.com)会帮助我们改进。*

---

#### 性能基准数据来源

- Open AI：[o3 发布文章](https://openai.com/index/introducing-o3-and-o4-mini/)、[o3 系统卡](https://cdn.openai.com/pdf/2221c875-02dc-4789-800b-e7758f3722c1/o3-and-o4-mini-system-card.pdf)、[GPT-4.1 发布文章](https://openai.com/index/gpt-4-1/)、[GPT-4.1 托管评测](https://github.com/openai/simple-evals/blob/main/multilingual_mmlu_benchmark_results.md)
- Gemini：[Gemini 2.5 Pro Preview 模型卡](https://storage.googleapis.com/model-cards/documents/gemini-2.5-pro-preview.pdf)
- Claude：[Claude 3.7 Sonnet 发布文章](https://www.anthropic.com/news/claude-3-7-sonnet)

#### 性能基准报告方式

Claude Opus 4 和 Sonnet 4 是混合推理模型。本文报告的基准分数是在使用或不使用扩展思考的情况下取得的最高分。我们在下面注明了每个结果是否使用了扩展思考：

- 未使用扩展思考：SWE-bench Verified、Terminal-bench
- 扩展思考（最多 64K token）：
  - TAU-bench（未报告不使用扩展思考的结果）
  - GPQA Diamond（不使用扩展思考：Opus 4 为 74.9%，Sonnet 4 为 70.0%）
  - MMMLU（不使用扩展思考：Opus 4 为 87.4%，Sonnet 4 为 85.4%）
  - MMMU（不使用扩展思考：Opus 4 为 73.7%，Sonnet 4 为 72.6%）
  - AIME（不使用扩展思考：Opus 4 为 33.9%，Sonnet 4 为 33.1%）

#### TAU-bench 方法

这些分数是在给 Airline 和 Retail Agent Policy 都加上一段提示补充后取得的，该补充指示 Claude 在使用带工具使用的扩展思考时更好地利用其推理能力。模型被鼓励在解决问题的过程中把想法写下来，与我们通常的思考模式不同，在多轮轨迹中最好地利用其推理能力。为了容纳 Claude 因使用更多思考而增加的步骤，最大步骤数（按模型完成次数计）从 30 提高到 100（大多数轨迹在 30 步以内完成，只有一条轨迹超过 50 步）。

#### SWE-bench 方法

对于 Claude 4 系列模型，我们继续使用同样简单的脚手架，只给模型提供此前发布中描述的[两个工具](https://www.anthropic.com/engineering/swe-bench-sonnet)——一个 bash 工具，以及一个通过字符串替换操作的文件编辑工具。我们不再包含 Claude 3.7 Sonnet 使用的[第三个「规划工具」](https://www.anthropic.com/engineering/claude-think-tool)。在所有 Claude 4 模型上，我们报告的分数基于全部 500 道题。OpenAI 模型的分数基于 [477 道题的子集](https://openai.com/index/gpt-4-1/)报告。

对于我们的「高算力」数字，我们按如下方式采用额外的复杂度和并行测试时算力：

- 我们采样多个并行尝试。
- 我们丢弃会破坏仓库中可见回归测试的补丁，类似于 [Agentless（Xia et al. 2024）](https://arxiv.org/abs/2407.01489)采用的拒绝采样方法；注意不使用任何隐藏的测试信息。
- 然后我们用内部评分模型从剩余尝试中选出最佳候选。

这让 Opus 4 和 Sonnet 4 分别取得 79.4% 和 80.2% 的分数。
