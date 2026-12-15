---
title: "Google DeepMind 工程师删掉了 90% 的智能体 harness，推理成本减半"
linkTitle: "删掉 90% 的 harness"
date: 2026-12-09
originalTitle: "A Google DeepMind engineer deleted 90% of his AI agent harness — and cut inference costs in half"
sourceUrl: "https://thenewstack.io/bash-only-agent-harness/"
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测, 开放与价格]
products: [pi]
reprintUrl: "https://web.archive.org/web/20261213073917/https://thenewstack.io/bash-only-agent-harness/"
dateNote: "date 取页面 article:published_time（2026-12-09T18:43:12+00:00）；依据 Wayback 快照 20261213073917。"
---

{{< source-info >}}

**收录说明**：The New Stack 的报道，作者 Amanda Caswell，报道 Google DeepMind 工程师 Philipp Schmid 在 AI Engineer CODE 的演讲及其实验，并引用独立成本分析。原站对直接下载返回 Cloudflare 挑战，按用户长期授权改用 Wayback 快照（20261213073917）下载，用 extract.py 抽取 `.content-column-post-body`；删去栏目导航、标题、署名、头图及图注、页尾作者简介、roadmap.sh 推广、分享与推荐区。原文存为 original.md（无正文图片）。已翻译。

**内容摘要**：Google DeepMind 的 Philipp Schmid 把他的编程智能体从 16 个工具、12,400 tokens 的系统指令和工具定义精简为单个 Bash 工具和 574 tokens。他在 AI Engineer CODE 的演讲中公布了一项实验：用同一个 Gemini 4 Argon 模型在约 350 个编程、知识工作和终端任务上比较四种 harness，基准分数在 69.4% 到 74.9% 之间，其中配备 Bash 和媒体查看器的配置得 72.7%、平均每任务花费 $2.33，而一个使用专用文件系统工具的配置为 $4.68。仅使用 Bash 的配置得分最高（74.9%），平均每任务成本也最高（$5.33）；加入媒体查看器后平均每任务 token 消耗从 5.3 million 降至 3.82 million，缓存命中率达到 89%。Schmid 提醒每个任务对每种 harness 只运行了一次，并说“Models will keep eating the harness.”和“If your harness is more complex to use, the model will work around it.”，还预计 2027 年 token 效率会成为模型评估更受关注的重点，并计划在六个月后重复这项实验。

**保留理由**：这篇资料记录了一项同一模型、约 350 个任务、四种 harness 的对比实验，给出基准分数、单任务成本、token 消耗和缓存命中率等具体数字，并附有 Schmid 的多段直接引语和实验局限说明。

---

Google DeepMind 的 Philipp Schmid 将他的编程智能体精简到单个 Bash 工具和 574 tokens，在基准分数几乎不变的情况下降低了单任务成本。

**Google DeepMind 的资深工程师 [Philipp Schmid](https://www.philschmid.de/) 将其编程智能体从 16 个工具和 12,400** tokens 的系统指令与工具定义精简为单个 Bash 工具和 574 tokens，发现他此前围绕模型构建的许多基础设施已不再必要。

在[周一发布的 AI Engineer CODE 演讲](https://ai.engineer/talks/AnUH-wLTizU-i-deleted-90-my-harness-it-got)中，Schmid 展示了一项实验的结果：使用同一个 Gemini 4 Argon 模型，在约 350 个编程、知识工作和终端任务上比较四种智能体 harness。

据[该演讲的一份独立成本分析](https://intelligentartifact.com/posts/measure-what-your-coding-agent-spends-to-pass/)，虽然基准分数在 69.4% 到 74.9% 之间，但一个配备 Bash 和媒体查看器的 harness 得分为 72.7%，平均每任务花费 $2.33，而其中一个使用专用文件系统工具的配置为 $4.68。

使用 Gemini 4 Carbon 和 Gemini 3.5 Flash 的独立实验表明，简化 harness 所能带来的节省取决于底层模型的能力。

> 「模型会不断吞掉 harness。」

Schmid 在[演讲](https://www.youtube.com/watch?v=AnUH-wLTizU&t=790s)中说：「模型会不断吞掉 harness。」

Schmid 没有立即回应 *The New Stack* 的置评请求。

## 当模型超越 harness

大约每六个月，Schmid 都会从头构建一个新的编程智能体 harness，以确定随着模型进步哪些组件仍然必要。

2025 年年中，他的编程智能体依赖专用工具和大量系统提示词，来引导模型完成它如今能够独立处理的任务。

## 一个 Bash 工具，574 tokens

Schmid 最新的实验性 harness 完全依赖 [Bash](https://thenewstack.io/deepseek-harness-open-source-plugins/)，将执行环境的直接控制权交给模型。一个作为 CLI 运行的智能体可以通过 Bash 调用自身的另一个实例，并在文件系统里跟踪进度，而无需依赖专用工具。

在一个例子中，Schmid 演示了使用专用文件系统工具修改代码仓库大约需要 10 个回合，并且[消耗 10 倍的 tokens](https://thenewstack.io/agent-harness-token-costs/)，而用内联 Bash 脚本只需两个回合即可完成同样的修改。

在另一个 DeepSWE 编程任务中，Gemini 4 Carbon 无论使用哪种配置都能成功完成任务，但根据[Schmid 结果的已发布拆解](https://intelligentartifact.com/posts/measure-what-your-coding-agent-spends-to-pass/)，结构化工具 harness 需要 47 次模型调用和 420 万 tokens，而仅使用 Bash 时只需 18 次调用和 170 万 tokens。

## 删除工具可能提高成本

仅使用 Bash 的配置既记录了最高的基准分数（74.9%），也记录了最高的平均成本（每任务 $5.33），而加入媒体查看器将每任务平均 token 消耗从 530 万降至 382 万，并将缓存命中率提高到 89%，是四种配置中最高的。

Schmid 提醒说，每个任务他对每种 harness 只运行了一次，因此很难判断基准分数的差异是否有意义。

## 更强的模型需要更少的工具

使用 Pi 编程智能体 harness，Schmid 演示了 Gemini 3.5 Flash 和 Gemini 4 Carbon 在获得 Pi 默认工具以及被限制为只能使用 Bash 时，对同一提示词的反应。

移除专用工具对 Gemini 3.5 Flash 影响相对较小，它通过 shell 命令执行的操作序列与之前通过单独文件工具执行的大致相同。模型调用、工具调用和 tokens 数量基本保持不变。

Gemini 4 Carbon 的表现则不同。它不是在每次文件编辑之间返回到模型，而是编写一个 Python 脚本，在一次执行中应用多项修改。

> 「当模型变得更强时，它们大致需要更少的工具。」

Schmid 说：「当模型变得更强时，它们大致需要更少的工具。」

在 Schmid 的对比中，Carbon 平均每次 Bash 调用执行 2.2 到 3.7 条命令，而 Flash 为 1.3 到 1.8 条。在一些演示中，Carbon 消耗的 tokens 大约是它使用专用工具时所需的三分之一。

在另一个例子中，Gemini 3.5 Flash 通过连续调用读取和修改文件，而 Carbon 使用 ripgrep 定位代码库的相关部分，然后通过单个 Python 脚本执行编辑。

## token 效率胜过准确率

Schmid 警告说，模型智能的提升可能使低效的 harness 更难通过传统的准确率基准识别出来。

> 「如果你的 harness 使用起来更复杂，模型就会绕过它。」

Schmid 说：「如果你的 harness 使用起来更复杂，模型就会绕过它」，并解释说模型需要额外的回合和 tokens 才能达到相同的结果。

他预计，到 2027 年，随着开发者考察模型完成任务需要多少推理量以及它是否能够成功完成任务，token 效率将成为模型评估更受关注的重点。

Schmid 预计人们对[代码模式（Code Mode）](https://www.philschmid.de/code-mode)的兴趣会重新升温，尤其是因为来自 MCP 服务器的结构化输出让模型能够在单个回合内协调多项操作。

与可能难以检查安全风险的 Bash 不同，Schmid 提出 TypeScript 抽象可以让开发者更好地监督智能体执行的命令。

他建议在每次模型发布时重新评估 harness 组件，并计划在六个月后重复这项实验。

他说：「在模型动手之前，先删掉你的代码。」
