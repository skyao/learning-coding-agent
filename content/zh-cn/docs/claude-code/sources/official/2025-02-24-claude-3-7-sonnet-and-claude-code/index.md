---
title: "Claude 3.7 Sonnet 与 Claude Code"
linkTitle: "3.7 Sonnet 与 Claude Code"
date: 2025-02-24
originalTitle: "Claude 3.7 Sonnet and Claude Code"
sourceUrl: "https://www.anthropic.com/news/claude-3-7-sonnet"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [发布, 模型, 产品形态, 实测评测]
products: [claude-code]
updatedAt: "2026-10-15"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：Anthropic 发布 Claude 3.7 Sonnet，称其为首个混合推理模型：既能近乎即时作答，也能进行可见的逐步扩展思考，API 用户可设定思考 token 预算，上限为 128K 输出 token。定价与前代相同，每百万输入 token 3 美元、输出 token 15 美元（含思考 token）。同时推出 Claude Code 的限量研究预览，这是一个命令行智能体编码工具，可搜索读取代码、编辑文件、编写并运行测试、向 GitHub 提交推送代码、使用命令行工具。内部早期测试中，Claude Code 一次完成了通常需要 45 分钟以上手工完成的任务。附录说明 SWE-bench Verified 使用最小脚手架，只给模型 bash 工具和基于字符串替换的文件编辑工具，加上 planning 工具；不加高算力脚手架得分 63.7%，加后为 70.3%（489 题子集）。

**保留理由**：这是 Claude Code 的首次公开亮相，给出其初始能力范围与定位（终端、研究预览），并披露了评测所用的最小工具集（bash 加字符串替换编辑）。

---

Claude 3.7 Sonnet 与 Claude Code

今天，我们发布 Claude 3.7 Sonnet[1](#footnote-1)，这是我们迄今最智能的模型，也是市场上首个混合推理模型。Claude 3.7 Sonnet 可以几乎即时作答，也可以进行扩展的逐步思考，[思考过程对用户可见](https://youtu.be/t3nnDXa81Hs)。API 用户还可以细粒度地控制模型思考*多长时间*。

Claude 3.7 Sonnet 在编码和前端网页开发方面表现出尤其显著的提升。伴随这个模型，我们还推出了一款用于智能体编码（agentic coding）的命令行工具 Claude Code。Claude Code 以限量研究预览的形式提供，让开发者可以直接在终端里把大量工程任务委派给 Claude。

![显示 Claude Code 引导流程的屏幕](images/img-01-d00823.webp)

Claude 3.7 Sonnet 现已在所有 [Claude](https://claude.ai/new) 方案上提供——包括 Free、Pro、Team 和 Enterprise——也可通过 [Claude 开发者平台](https://docs.claude.com/en/docs/about-claude/models)、[Amazon Bedrock](https://aws.amazon.com/bedrock/claude/)和 [Google Cloud 的 Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/docs/partner-models/use-claude) 使用。扩展思考模式在除免费 Claude 层级之外的所有界面可用。

在标准模式和扩展思考模式下，Claude 3.7 Sonnet 的价格都与其前代相同：每百万输入 token 3 美元，每百万输出 token 15 美元——其中包含思考 token。

## Claude 3.7 Sonnet：让前沿推理变得实用

我们开发 Claude 3.7 Sonnet 的理念与市场上其他推理模型不同。正如人类用同一个大脑进行快速反应和深入反思，我们认为推理应当是前沿模型的一项集成能力，而不是一个完全独立的模型。这种统一的方式也为用户带来更无缝的体验。

Claude 3.7 Sonnet 在几个方面体现了这一理念。第一，Claude 3.7 Sonnet 既是普通 LLM，又是推理模型：你可以选择何时让模型正常作答，何时让它[在回答前思考更久](https://www.anthropic.com/research/visible-extended-thinking)。在标准模式下，Claude 3.7 Sonnet 相当于 Claude 3.5 Sonnet 的升级版。在[扩展思考模式](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking)下，它在回答前会自我反思，从而提升在数学、物理、指令遵循、编码和许多其他任务上的表现。我们总体发现，两种模式下的提示方式作用相似。

第二，通过 API 使用 Claude 3.7 Sonnet 时，用户还可以控制思考的*预算*：你可以告诉 Claude 思考不超过 N 个 token，N 可以是任何不超过其 128K token 输出上限的值。这让你可以在速度（和成本）与回答质量之间取舍。

第三，在开发推理模型时，我们为数学和计算机科学竞赛题的优化相对少一些，转而把重点放在更能反映企业实际如何使用 LLM 的真实世界任务上。

[早期测试](https://www.anthropic.com/claude/sonnet#customer-stories)显示 Claude 在各方面都具备领先的编码能力：Cursor 指出 Claude 在真实世界编码任务上再次成为同类最佳，从处理复杂代码库到高级工具使用，各领域都有显著提升。Cognition 发现它在规划代码改动和处理全栈更新上远胜其他任何模型。Vercel 强调 Claude 在复杂智能体工作流中具有非凡的精确度，而 Replit 已成功部署 Claude 从零构建复杂的网页应用和仪表盘，在其他模型卡住的地方也能完成。在 Canva 的评测中，Claude 始终产出具备出色设计品味、错误大幅减少的生产级代码。

![柱状图显示 Claude 3.7 Sonnet 在 SWE-bench Verified 上达到最先进水平](images/img-02-522bc1.webp)

Claude 3.7 Sonnet 在 SWE-bench Verified 上达到最先进水平，该基准评测 AI 模型解决真实世界软件问题的能力。关于脚手架的更多信息见附录。

![柱状图显示 Claude 3.7 Sonnet 在 TAU-bench 上达到最先进水平](images/img-03-ca3061.webp)

Claude 3.7 Sonnet 在 TAU-bench 上达到最先进水平，该框架通过用户和工具交互来测试 AI 智能体完成复杂真实世界任务的能力。关于脚手架的更多信息见附录。

![比较前沿推理模型的基准表](images/img-04-1ac58f.webp)

Claude 3.7 Sonnet 在指令遵循、通用推理、多模态能力和智能体编码方面都表现出色，扩展思考在数学和科学上带来明显提升。在传统基准之外，它甚至在我们的 [Pokémon 游玩测试](https://www.anthropic.com/research/visible-extended-thinking)中超越了此前所有模型。

## Claude Code

自 2024 年 6 月起，Sonnet 一直是全球开发者偏爱的模型。今天，我们进一步赋能开发者，推出 [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code)——我们的首个智能体编码工具——限量研究预览。

Claude Code 是一位活跃的协作者，可以搜索和阅读代码、编辑文件、编写并运行测试、向 GitHub 提交和推送代码，并使用命令行工具——在每一步都让你保持知情。

[视频：YouTube 视频](https://www.youtube.com/watch?v=AJpK3YTTKZ4)

Claude Code 还是早期产品，但对我们团队已经不可或缺，尤其是在测试驱动开发、调试复杂问题和大规模重构方面。在早期测试中，Claude Code 一次完成了通常需要 45 分钟以上手工工作的任务，减少了开发时间和开销。

在未来几周，我们计划根据自身的使用持续改进它：提升工具调用的可靠性、增加对长时间运行命令的支持、改进应用内渲染，并扩展 Claude 对自身能力的理解。

我们对 Claude Code 的目标，是更好地理解开发者如何用 Claude 编码，以指导未来的模型改进。[加入这个预览](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview#install-and-authenticate)，你就能用上我们构建和改进 Claude 时所用的同样强大的工具，你的反馈将直接塑造它的未来。

## 在 Claude.ai 上与 Claude 一起处理你的代码库

我们也改进了 Claude.ai 上的编码体验。我们的 GitHub 集成现已在所有 Claude 方案上提供——让开发者可以把代码仓库直接连接到 Claude。

Claude 3.7 Sonnet 是我们迄今最好的编码模型。凭借对你的个人、工作和开源项目的更深入理解，它成为在你最重要的 GitHub 项目上修复 bug、开发功能和编写文档的更强大伙伴。

## 负责任地构建

我们对 Claude 3.7 Sonnet 进行了大量测试和评估，并与外部专家合作，确保它达到我们对安全性、保障和可靠性的标准。Claude 3.7 Sonnet 还能对有害和良性请求做出更细致的区分，与前代相比[不必要的拒答减少了 45%](https://www.anthropic.com/claude-3-7-sonnet-system-card)。

本次发布的[系统卡](https://www.anthropic.com/claude-3-7-sonnet-system-card)涵盖多个类别的新安全结果，详细拆解了我们的 Responsible Scaling Policy 评估，其他 AI 实验室和研究人员可以将其应用到自己的工作中。系统卡还讨论了计算机使用带来的新兴风险，特别是提示注入攻击，并说明我们如何评估这些漏洞、训练 Claude 抵御和缓解它们。此外，它还考察了推理模型潜在的安全收益：理解模型如何做决策的能力，以及模型推理是否真正可信可靠。阅读完整的[系统卡](https://www.anthropic.com/claude-3-7-sonnet-system-card)了解更多。

## 展望

Claude 3.7 Sonnet 与 Claude Code 标志着向真正能增强人类能力的 AI 系统迈出了重要一步。凭借深入推理、自主工作和有效协作的能力，它们让我们更接近一个 AI 丰富和扩展[人类所能成就](https://darioamodei.com/machines-of-loving-grace)的未来。

![里程碑时间线显示 Claude 从助手走向先驱](images/img-06-6f6657.webp)

我们期待你探索这些新能力，看看你会用它们创造什么。一如既往，我们欢迎你的[反馈](mailto: feedback@anthropic.com)，帮助我们持续改进和演进模型。

### 评测数据来源

- [Grok](https://x.ai/blog/grok-3)
- [Gemini 2 Pro](https://developers.googleblog.com/en/gemini-2-family-expands/)
- [o1 和 o3-mini](https://openai.com/index/openai-o3-mini/)
- [o1 补充材料](https://cdn.openai.com/o1-system-card-20241205.pdf)
- [o1 TAU-bench](https://web.archive.org/web/20250203044057/https://openai.com/index/o1-and-new-tools-for-developers/)
- [o3-mini 补充材料](https://cdn.openai.com/o3-mini-system-card-feb10.pdf)
- [Deepseek R1](https://github.com/deepseek-ai/DeepSeek-R1/blob/main/DeepSeek_R1.pdf)

### TAU-bench

**关于脚手架的信息**

这些得分是在 Airline Agent Policy 上追加一段提示后取得的，提示指示 Claude 更好地利用「planning」工具：在多轮轨迹中，模型被鼓励在解决问题的同时写下与通常思考模式不同的想法，以最好地发挥其推理能力。为容纳 Claude 因使用更多思考而产生的额外步骤，最大步数（按模型完成次数计）从 30 提高到 100（大多数轨迹在 30 步以内完成，只有一条轨迹超过 50 步）。

此外，Claude 3.5 Sonnet（新版）的 TAU-bench 得分与我们在发布时最初报告的不同，因为此后数据集有小幅改进。我们在更新后的数据集上重新运行，以便与 Claude 3.7 Sonnet 更准确地比较。

### SWE-bench Verified

**关于脚手架的信息**

解决 SWE-bench 这类开放式智能体任务有许多方法。有些方法把决定调查或编辑哪些文件、运行哪些测试的大部分复杂性交给更传统的软件，让核心语言模型只在预定义位置生成代码，或从更有限的动作集中选择。Agentless（[Xia 等，2024](https://arxiv.org/abs/2407.01489)）是一个流行框架，用于评估 Deepseek 的 R1 及其他模型，它给智能体加上基于提示和嵌入的文件检索机制、补丁定位，以及针对回归测试的 best-of-40 拒绝采样。其他脚手架（例如 [Aide](https://aide.dev/blog/sota-bitter-lesson)）进一步以重试、best-of-N 或蒙特卡洛树搜索（MCTS）的形式，为模型补充额外的测试时算力。

对于 Claude 3.7 Sonnet 和 Claude 3.5 Sonnet（新版），我们采用一种简单得多的方法，脚手架极少，由模型在单个会话中决定运行哪些命令、编辑哪些文件。我们主要的「无扩展思考」pass@1 结果只是给模型配了[这里描述的两个工具](https://www.anthropic.com/research/swe-bench-sonnet)——一个 bash 工具和一个通过字符串替换操作的文件编辑工具——以及上文 TAU-bench 结果中提到的「planning 工具」。由于基础设施限制，在我们的内部基础设施上实际只有 489/500 道题可解（即黄金解法能通过测试）。为与[官方排行榜](https://www.swebench.com/#verified)保持一致，我们的基础 pass@1 得分把那 11 道不可解的题计为失败。为透明起见，我们单独发布了在我们的基础设施上无法运行的测试用例。

对于我们的「高算力」数字，我们采用额外的复杂度与并行测试时算力，具体如下：

- 用上述脚手架采样多个并行尝试
- 丢弃会破坏仓库中可见回归测试的补丁，类似于 Agentless 采用的拒绝采样方法；注意没有使用任何隐藏测试信息。
- 然后用一个评分模型对剩余尝试排序，类似我们在[研究文章](https://www.anthropic.com/news/visible-extended-thinking)中描述的 GPQA 和 AIME 结果所用的方法，并为提交选择最好的一个。

这使得在 n=489 个能在我们基础设施上运行的已验证任务子集上得分为 70.3%。不使用这套脚手架时，Claude 3.7 Sonnet 在同一子集的 SWE-bench Verified 上得分为 63.7%。被排除的 11 个与内部基础设施不兼容的测试用例如下：

- scikit-learn\_\_scikit-learn-14710
- django\_\_django-10097
- psf\_\_requests-2317
- sphinx-doc\_\_sphinx-10435
- sphinx-doc\_\_sphinx-7985
- sphinx-doc\_\_sphinx-8475
- matplotlib\_\_matplotlib-20488
- astropy\_\_astropy-8707
- astropy\_\_astropy-8872
- sphinx-doc\_\_sphinx-8595
- sphinx-doc\_\_sphinx-9711

## 脚注

01 关于[命名](https://www.anthropic.com/news/3-5-models-and-computer-use)的经验教训。
