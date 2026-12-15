---
title: "MiniMax Code：MiniMax 刚开源的编程智能体 harness"
linkTitle: "MiniMax Code 实测"
date: 2026-12-09
originalTitle: "MiniMax Code, the agent harness MiniMax open-sourced"
sourceUrl: "https://news.sulat.com/2026/12/09/minimax-code/"
author: "JP Caparas"
publisher: "Sulat"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测, 开放与价格]
products: [claude-code, codex, opencode, pi, deepseek-harness]
dateNote: "date 取页面 article:published_time（2026-12-09T05:45:00+00:00）。"
---

{{< source-info >}}

**收录说明**：Sulat AI & Tech 的独立实测文章，作者 JP Caparas。文章评介 MiniMax 开源的 MiniMax Code（MIT 许可）及其技术报告，并在云 VM 上用同一 M4 模型对比 MiniMax Code、Claude Code、opencode，另在 MiniMax Code 中试跑五个其他模型；文末披露作者是 OpenAI、Firecrawl、Devin 大使。直接下载网页，用 extract.py 抽取 `.entry-content`；删去文首目录、内嵌订阅框、文末标签与订阅表单；保留文中 8 张图片（其中 2 张图片链接到演示 mp4）并下载到 images/，超过 600 KB 的图片已压缩。原文存为 original.md。已翻译。

**内容摘要**：MiniMax 以 MIT 许可开源 MiniMax Code 及其技术报告《MiniMax Code: Harness Engineering for Agent Efficiency》，作者安装 0.8.5 版本并运行了测试。技术报告用 230 个任务在八个 harness 上运行同一个 M4 checkpoint，宣称 MiniMax Code 比 Claude Code 少用 57% tokens；作者指出 Claude Code 为每任务 48.23 million tokens，对 Codex 的节省是 3.0%（缓存加权后 0.4%），且报告对得分差异的置信区间在所有顶级对手上跨零。作者在 4 核、16 GB RAM、Ubuntu 24 云 VM 上用三个任务对比 MiniMax Code、Claude Code 和 opencode，并测试 programmatic tool calls 开关，未复现 230 任务基准，也未发现明确的 token 赢家。作者还在 MiniMax Code 中让 Kimi K3.1 Pro、DeepSeek V4.1 Flash、Claude Opus 5.5、GPT-6.2 Sol 和 Gemini 4 Neon 各跑一次同样三个任务，五个模型均修复 bug 并正确回答仓库问题。文章还记录 setup notes，并把报告的单次默认运行、自建 benchmark 等列为局限，将其结论读作“as good as the leaders, and lean”而非“best”。

**保留理由**：提供了作者独立实测的一手记录：三任务下三个 harness 的 token 与耗时中位数、programmatic tool calls 开关对比、五个其他模型在同一 harness 中的运行结果及 setup notes，并明确拆解了 57% 宣称所对比的对象、置信区间跨零和未复现 230 任务基准等 caveat。

---

MiniMax 已在 MIT 许可下将 MiniMax Code 的源代码放到 GitHub 上，并附上一份关于它如何构建的技术报告。它是与该公司 M4 模型一同提供的编程智能体，而报告的论点是：评判一个 harness 应看它在 tokens 和你的注意力上花费了多少，而不只是任务是否通过。我安装了它，让 M4 通过它以及另外两个 harness 运行，然后让另外五个模型通过它运行。

简短版：MiniMax Code 运行良好，我尝试的每次运行都通过了，而在我这个规模上，它在 tokens 上既没有胜过另外两个，也没有输给它们。比 Claude Code 少 57% tokens 的头条说法是 MiniMax 在 230 个任务上得出的数字，我没有复现它。我早先的文章介绍了 [M4 能做到什么](https://news.sulat.com/2026/12/04/minimax-m4/)以及[它自己的技术报告](https://news.sulat.com/2026/12/06/minimax-m4-report/)。


## MiniMax Code 是什么

该产品是一个终端应用 `mcode`，带有用于脚本的无头模式（`mcode exec`）。同一个仓库还包含 TypeScript 和 Python SDK、面向编辑器的 ACP 实现，以及一个名为 Bunny、标记为 Preview 的协调器模式。它可通过 npm 以 `@minimax-ai/code` 安装，我运行的版本是 0.8.5。

你可以登录 MiniMax 自己的套餐，或为任何支持 OpenAI、OpenAI Responses、Anthropic 或 Google 格式的提供方自带密钥。这对本文很重要，因为它让我能在同一个 harness 中运行 Claude、GPT、Gemini、Kimi 和 DeepSeek 模型。

许可证方面，MiniMax 自己的代码采用 MIT。捆绑的沙箱运行时采用 Apache 2.0，报告将 pi 回合循环（MIT）列为基础。源代码快照于 9 月导入，题为《MiniMax Code: Harness Engineering for Agent Efficiency》的技术报告以 PDF 形式存放在仓库中。

![三张智能体成本示意图：tokens、注意力与杠杆，配有硬币、一只眼睛和上升的柱状图](images/img-01-dfc60d.png)

MiniMax 从 tokens、注意力和杠杆三方面衡量智能体 harness。

报告从三项成本衡量 harness：tokens、你花在观察它上的注意力，以及每个提示词带来的杠杆。每一项优化都必须通过质量门槛，也就是说任务质量不得下降，这样才算节省。

## 它如何尝试节省 tokens

- **工具搜索（Tool Search）。** 来自 MCP 服务器的工具定义不会全部预先加载。模型会搜索一个由其名称和描述构成的索引（用 BM25 排序），只有它选中的 schema 才会被加载。
- **程序化工具调用（Programmatic tool calls）。** `run_code` 工具让模型编写一段简短的程序，在 QuickJS 沙箱中发出许多工具调用，从而让循环一次完成，而不是每一步发一次请求。
- **上下文压缩（Compaction）。** 当上下文填满时，harness 会以保持对话开头不变的方式进行压缩，这样提供方的缓存可以继续生效。默认情况下，它在输出预留之后剩余上下文的 95% 处触发。
- **Bunny。** 协调器把工作交给更便宜的 worker 模型。报告称，worker 在委派工作中使用约 90% 的 tokens，而协调器约占 10%。

![前后对比：收集 25 条记录，逐步执行需要 69 次请求，而编写一个程序只需 3 次请求](images/img-02-a00b19.png)

报告中程序化工具调用的例子：一个程序替代了数十次往返。

请求更少之所以重要，是因为每次请求都会重新读取截至目前的对话。在报告自己的例子中，以旧方式收集 25 条记录需要 69 次单步请求（总计 93 次），而使用 `run_code` 只需 3 次程序请求（总计 14 次）。

## MiniMax 的数字

报告让八个 harness 使用同一个 M4 checkpoint 在 230 个任务上运行，每个都使用自己的默认设置。分数彼此相差在几分之内，而 token 用量相差近三倍。

![八个编程 harness 运行同一 M4 模型的每任务 tokens 柱状图，MiniMax Code 以 2070 万位列第二低](images/img-03-482bb9.png)

MiniMax 自己的数字：同一个 M4 模型在不同 harness 中的 token 数量非常不同。

| Harness | 分数 (%) | 每任务 tokens（百万） |
| --- | --- | --- |
| Claude Code | 58.18 | 48.23 |
| oh-my-pi | 57.64 | 23.82 |
| MiniMax Code | 57.59 | 20.68 |
| OpenCode | 56.96 | 25.70 |
| Codex | 56.90 | 21.31 |
| DeepSeek Harness | 56.87 | 24.01 |
| pi | 54.19 | 17.35 |
| Hermes | 53.89 | 23.62 |

MiniMax Code 技术报告的 Table 15。Tokens 为原始候选 tokens。

头条数字背后有两件事。MiniMax 的 57% 节省是相对于 Claude Code 而言的，而 Claude Code 的用量远超其他所有 harness。相对于 Codex，节省是 3.0%，在报告对缓存 tokens 加权后则是 0.4%。此外，报告自己对分数差异的置信区间对每个顶级对手都跨零，所以它显示的只是 MiniMax Code 与它们相当，而不是胜过它们。在 tokens 上，它在八个中位列第二低，落后于 pi，而 pi 也是得分最低的两个之一。

## 我运行了什么

我把所有内容都运行在一台 4 核、16 GB RAM、Ubuntu 24 的云 VM 上。为了比较 harness，我把同一个 M4 模型（通过 MiniMax 的 API）交给 MiniMax Code、Claude Code（指向 MiniMax 的 Anthropic 兼容端点）和 opencode。每个都在默认设置下运行三个任务。第一个是一个小型 Node 项目，预置了五个 bug，开始时有 10 个测试通过、7 个失败：

代码

```
npm test is failing in this project. Find and fix the bugs in src/ without editing anything under test/, then run npm test to confirm it passes.
```

第二个任务就 MiniMax Code 仓库本身提问，不允许修改：


代码

```
This is the minimax-code repository. Answer two questions without changing any files. (1) Which file implements the QuickJS worker used by the run_code tool? (2) By default, automatic context compaction triggers at what percentage of the context window left after the output reserve, and in which file is that constant defined? Give file paths relative to the repo root.
```

第三个任务构建一个应用，我通过在真实浏览器中打开它来评判：

代码

```
Create index.html in this directory: a single-file web app (no dependencies, no build step) for a focus timer. It has a 25 minute focus mode and a 5 minute break mode, a big countdown, start/pause and reset buttons, a counter of completed focus sessions, and a visual alert (no sound) when a session ends. Make it look polished and calm. Do not start a server; just write the file.
```

我对每个 harness 把前两个任务各运行三次，计时器任务运行一次，opencode 除外，它需要两次（见下文）。当 `npm test` 显示 17/17 通过，或仓库问题的答案正确时，一次运行算通过。每一次可以检查的运行都通过了。

[![](images/img-04-d9ba76.png)](https://news.sulat.com/wp-content/uploads/2026/12/minimax-code-ledger-fix-run.mp4)

MiniMax Code 在其终端界面中处理 bug 修复任务，直到测试通过。

![MiniMax Code 修复五个 bug 后的终端，显示 37 秒内完成，MiniMax-M4 思考模式开启](images/img-05-aaff3c.png)

该次运行的结尾：五处修复全在 src/ 中，测试全部通过。

![Claude Code、MiniMax Code 和 opencode 在 bug 修复任务与仓库问题任务上的中位数 tokens 柱状图](images/img-06-7ed000.png)

在我的两个小任务上，每个 harness 各赢一个，所以没有明确的 token 赢家。

| 任务 | Claude Code | MiniMax Code | opencode |
| --- | --- | --- | --- |
| 修复五个 bug，tokens | 111,424 | 158,971 | 260,218 |
| 修复五个 bug，秒 | 31 | 46 | 95 |
| 仓库问题，tokens | 119,940 | 160,290 | 38,368 |
| 仓库问题，秒 | 33 | 48 | 85 |

三次运行的中位数，将输入、缓存输入和输出 tokens 相加。这些 harness 并排运行，所以秒数只能粗略看待。

Claude Code 在 bug 修复上使用的 tokens 最少，opencode 在仓库问题上以较大优势使用最少，而 MiniMax Code 两次都居中。各三次运行既不能证实也不能推翻 MiniMax 的 230 任务结果，而这些任务太小，无法体现 Tool Search 或 Bunny 的作用。我还关闭程序化工具调用运行了这两个任务。bug 修复的中位数为 174,666 tokens，仓库问题为 141,310，而开启时分别为 158,971 和 160,290，所以没有明显差异。

计时器任务展示了对比的另一面。Claude Code 使用了 210,576 tokens，MiniMax Code 使用了 172,798。opencode 的第一次运行把默认的 32,000 token 输出上限耗在 M4 的思考上，没有写出文件。我把上限提高到 128,000，它便完成了，使用了 726,608 tokens，是三者中最多的。

## 在其中运行另外五个模型

由于 MiniMax Code 接受任何提供方，我用它和 Kimi K3.1 Pro、DeepSeek V4.1 Flash、Claude Opus 5.5、GPT-6.2 Sol 和 Gemini 4 Neon 各运行一次同样的三个任务。第一行是同一 harness 中的 M4，取两个重复任务的中位数。

| 模型 | 修复五个 bug | 仓库问题 | 专注计时器 |
| --- | --- | --- | --- |
| MiniMax M4 | 158,971 | 160,290 | 172,798 |
| Kimi K3.1 Pro | 151,932 | 169,812 | 100,591 |
| DeepSeek V4.1 Flash | 172,893 | 246,014 | 613,752 |
| Claude Opus 5.5 | 125,130 | 164,137 | 99,896 |
| GPT-6.2 Sol | 141,600 | 68,662 | 114,902 |
| Gemini 4 Neon | 104,278 | 213,732 | 55,237 |

MiniMax Code 中每次运行的 tokens。另外五个模型各运行一次。

五个模型都修复了 bug 并正确回答了仓库问题。Sol 在仓库问题上最便宜，Neon 在 bug 修复和计时器上最便宜。DeepSeek V4.1 Flash 在计时器上花了 613,752 tokens，是其他模型所用 token 的数倍。每个模型只运行一次是冒烟测试，不是排名。

![八个由 M4 在三个 harness 中以及由 Sol、Opus、Neon、Kimi 和 DeepSeek 构建的专注计时器 Web 应用截图](images/img-07-1a93f1.png)

每一次运行都生成了可用的计时器。截图是真实页面，在按下 Start 几秒后拍摄。

每个计时器都能用。我在真实浏览器中打开每一个，按下 Start，看着倒计时运行，而设计上的差异比 token 数量所显示的更大：Sol 围绕计时器构建了一个小型着陆页，Kimi 添加了一个平静的标题，而 M4 在三个 harness 中都保持极简。

[![](images/img-08-94d3e2.png)](https://news.sulat.com/wp-content/uploads/2026/12/minimax-code-focus-timer-demo.mp4)

M4 在 MiniMax Code 中构建的计时器，在浏览器中运行并切换到休息模式。

## 设置说明

- 提供方配置放在 `~/.minimax/config.yaml` 中，自定义提供方的模型 id 为 `custom_provider:name/model`。
- 在受限环境中运行时，需要把代理变量传递给 mcode，否则它会一直等待且没有输出。
- Opus 5.5 会拒绝 mcode 默认请求的思考模式，所以在配置中为它关闭思考。

## 它处在什么位置

MiniMax Code 加入了拥挤的终端智能体领域。Claude Code 和 Codex 是实验室制作的，opencode 和 pi 是开源的，而 Hermes 和 DeepSeek 自己的 harness 是报告表格中较新的成员。MiniMax Code 的特别之处在于它公布了自己的衡量方式：token 计数、质量门槛及其置信区间。报告的局限是合理的——每个 harness 在默认设置下只运行一次，以及一个 MiniMax 自己策划的基准——我会把它的结果读作「与领跑者一样好，而且更精简」，而不是「最好」。

如果你已经在使用 M4，它是显然值得尝试的 harness，而自带密钥（bring-your-own-key）也使它在尝试其他模型时是一个公平的选择。如果你不使用 M4，我的运行中没有发现任何说明你应该切换的理由。

## 我为本文运行了什么

我阅读了技术报告和仓库文档，在 VM 上安装了 MiniMax Code 0.8.5、Claude Code 和 opencode，并用 M4 运行了上面的三个任务，再加上五模型运行和程序化工具调用测试。我录制了终端和浏览器，并从那些运行中截了图。我没有复现 230 任务基准。

## 来源

- [GitHub 上的 MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)
- [MiniMax Code 技术报告（PDF）](https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf)
- [npm 上的 @minimax-ai/code](https://www.npmjs.com/package/@minimax-ai/code)

*披露：我是 OpenAI、Firecrawl 和 Devin 的大使。*
