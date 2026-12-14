---
title: "Codex 是怎样构建的"
linkTitle: "Codex 是怎样构建的"
date: 2026-02-17
originalTitle: "How Codex is built"
sourceUrl: "https://newsletter.pragmaticengineer.com/p/how-codex-is-built"
author: "Gergely Orosz"
publisher: "The Pragmatic Engineer"
language: en
fidelity: 节选
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 协作流程, 扩展机制, 商业与规模]
products: [codex]
dateNote: "date 取 Substack 接口的 post_date。付费文章，只取得公开的前四节（第 4 节开头即被截断）。"
---

{{< source-info >}}

**收录说明**：Gergely Orosz 的付费通讯 The Pragmatic Engineer，基于对 Codex 负责人 Thibault Sottiaux 等人的采访。付费文章，直接下载网页只取得公开部分（前三节与第四节开头），用 extract.py 抽取；删去署名、日期与「Paid」标记，在截断处注明「（以下内容无法获取）」。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：文章开头称每周有超过一百万开发者使用 Codex，用量自 1 月初增长 5 倍。故事线：2024 年秋 OpenAI 把自主软件工程师定为 2025 年的首要目标，Codex Web 做云端异步、Codex CLI 做本地迭代，CLI 于 2025 年 4 月公布。团队解释了 Codex CLI 选 Rust 的理由（性能、正确性、工程文化、依赖少），并把核心循环描述为一个状态机，有 compaction 机制和默认限制网络与文件系统的沙箱。团队估计 Codex 应用超过 90% 的代码由 Codex 生成，工程师通常同时跑 4 至 8 个 agent，内部有 100 多个 skills，并采用分级的代码评审。

**保留理由**：团队访谈给出官方文档没有的内部做法：Rust 选型理由、compaction、内部 skills 与分级代码评审。

---

### 深入探讨 OpenAI 的 Codex 团队如何构建其编程 agent、工程师如何使用它，以及这对软件工程的未来可能意味着什么。独家

每周有超过一百万开发者[使用](https://x.com/sama/status/2019219967250669741?s=20) OpenAI 的多 agent 编程助手。它名为 Codex，团队告诉我，自 1 月初以来用量增长了 5 倍。2 月的第一周，OpenAI [发布](https://openai.com/index/introducing-the-codex-app/)了 Codex 桌面应用，这是一款 macOS 应用，CEO Sam Altman 称其为「我们有过的最受喜爱的内部产品」。几天后，OpenAI [推出](https://openai.com/index/introducing-gpt-5-3-codex/)了 GPT-5.3-Codex，他们称这是第一个帮助创造了自己的模型。

就我个人而言，自从为 The Pragmatic Engineer 播客[采访](https://newsletter.pragmaticengineer.com/p/the-creator-of-clawd-i-ship-code) OpenClaw 的创造者 Peter Steinberger 之后，我一直在对 Codex 产生好感。他在那次采访中[透露](https://newsletter.pragmaticengineer.com/i/185922983/interesting-learnings-from-thow-peter-builds-software)，他用 Codex 写出了整个 OpenClaw，偏好运行时间更长的 agent 循环。*更新：周一 Peter [宣布](https://steipete.me/posts/2026/openclaw)他将加入 OpenAI，参与构建下一代 agent。这对 OpenAI 和 Codex 团队是一次重大胜利，而 OpenClaw 仍保持独立和开源。可以看看[我与 Peter 的播客](https://newsletter.pragmaticengineer.com/p/the-creator-of-clawd-i-ship-code)，那是他第一次深度采访，当时 OpenClaw（那时叫 Clawd）正获得巨大势头。*

为了解 Codex 是如何构建的、OpenAI 内部团队如何使用它，以及它对这家 ChatGPT 制造商的软件工程实践产生了什么影响，我采访了 OpenAI 的三位人士：

- [Thibault Sottiaux](https://www.linkedin.com/in/thibault-sottiaux-27195366/)（Tibo），Codex 负责人。
- [Shao-Qian (SQ) Mah](https://www.linkedin.com/in/sqmah/)，Codex 团队的研究员，训练驱动 Codex 的模型。
- [Emma Tang](https://www.linkedin.com/in/emmaytang/)，数据基础设施负责人，她不在 Codex 团队，但她的团队大量使用 Codex。

本次深度报道涵盖：

1. **它是如何开始的。** 从 2024 年底的一个内部实验，到一款被超过一百万开发者使用的产品。
2. **技术与架构选择。** 为什么选 Rust 和开源？深入介绍 agent 循环如何工作。
3. **Codex 如何构建自身。** 团队估计，Codex 应用超过 90% 的代码由 Codex 自己编写。还有：分级代码评审、Codex 自我测试、通过结对让新工程师入职等有趣的工程实践。
4. **研究。** 用当前 Codex 模型训练下一代 Codex 模型，与软件工程有相似之处。运行评测、A/B 测试和内部 dogfooding。
5. **OpenAI 内部的 Codex 使用情况。** Emma 的数据团队在两个月内构建了一个内部「data agent」——在此之前，这大概要花一年多。不过 PR 的数量如此之大，传统的 PR 流程开始承受不住。
6. **OpenAI 的软件工程正在如何变化。**「30/70 法则」，一些工程师回归 tab 补全，以及「品味」的重要性。
7. **下一步。** GPT-5.2 的阶跃变化、能力过剩（capability overhang），以及 Codex 接下来走向何方。

上周在旧金山首办的 Pragmatic Summit 上，有一场 Tibo、我和观众的对谈，其中包含关于 Codex 如何构建的新细节。付费订阅者[现在就可以观看这段录像](https://newsletter.pragmaticengineer.com/p/the-pragmatic-summit-recordings)。*免费订阅者将在几周内获得 Pragmatic Summit 的所有视频。*

![](images/img-01-tibo-summit.jpg)

*Tibo，OpenAI 的 Codex 负责人（左），以及 Vijaye Raji，OpenAI 应用 CTO（中），在旧金山首届 Pragmatic Summit 的台上。[在此查看完整对话](https://newsletter.pragmaticengineer.com/p/the-pragmatic-summit-recordings)*

长期读者可能还记得一篇题为[《Claude Code 是怎样构建的》](https://newsletter.pragmaticengineer.com/p/how-claude-code-is-built)的深度报道，它基于对 Claude Code 创始工程师的采访。与今天主题的一些比较显而易见：Codex 和 Claude Code 各自做出的赌注似乎都在得到回报。去年 10 月我与 Codex 团队交谈时起初持怀疑态度，因为云端优先、长时任务的做法并不能说服我。但现在我改变了想法。

## 1. 它是如何开始的

2024 年，OpenAI 在试验构建软件 agent 的各种方法。那年秋天，公司宣布构建 **aSWE**（Autonomous Software Engineer，自主软件工程师）将成为 2025 年的一项首要目标。这一愿景来自最高层：Greg Brockman 和 Sam Altman 认为，他们应该有一个与团队并肩工作的自主软件工程师。Tibo 这样描述当时的想法：

> 「Greg 和 Sam 有一个坚定的信念：『最终，我们应该有一个与我们并肩工作的自主软件工程师，而从 [o1](https://openai.com/o1/)-preview 展现的能力来看，现在就该有一个专门小组把这件事变成现实』」。

许多参与过早期原型的人被拉入这项工作，其中包括：

- [Michael Bolin](https://www.linkedin.com/in/michael-bolin-7632712/)：Codex [开源仓库](https://github.com/openai/codex)的技术负责人。
- [Gabriel Peal](https://www.linkedin.com/in/gpeal/)：随后基本独自构建了 VS Code 扩展，并奠定了 Codex 桌面应用的基础。
- [Fouad Matin](https://www.linkedin.com/in/fouadmatin/)：领导了 Codex CLI 的首次发布，负责 Codex 的安全与保障方案。

OpenAI 有两个团队分头处理这个问题空间的不同部分：Codex Web 专注于异步、基于云的解决方案，而 Codex CLI 瞄准迭代式的本地开发。两个产品都在春季发布，Codex CLI 于 2025 年 4 月[公布](https://openai.com/index/introducing-o3-and-o4-mini/)，ChatGPT 中的 Codex 于 5 月[推出](https://openai.com/index/introducing-codex/)。

## 2. 技术与架构选择

Codex 与 Claude Code 的一个明显区别是编程语言。Claude Code 用 TypeScript 编写，「[随发行版分发](https://newsletter.pragmaticengineer.com/i/174356873/2-tech-stack-and-architecture)」，这发挥了底层模型的优势。而 Codex CLI 用 Rust 编写。Tibo 解释了原因：

> 「我们讨论过 TypeScript、Go 和 Rust。这三者对于不同的时间尺度来说都像是可靠的候选者。最终，我们的理由归结为几个层面：
>
> - **性能**：我们最终希望以极大的规模运行这个 agent，每一毫秒都很重要。在沙箱环境中本地运行时，性能也很重要。
> - **正确性**：我们想选择一种能借助强类型和内存管理等特性帮助消除一类错误的语言。
> - **工程文化与工程质量：** 语言选择会产生一个有趣的效果：它让你思考自己所设定的工程标准。我们决定选 Rust，因为对我们的核心 agent 实现来说，极高的质量非常重要」。

还有一个关于依赖的实际顾虑。选择 TypeScript 意味着使用 npm 包管理器。使用 npm 往往意味着建立在可能没有被完全理解的包之上——这显然可能有问题。选择 Rust 之后，团队的依赖很少，可以彻底审查为数不多的依赖。

他们还希望最终能在各种环境中运行 Codex agent——不只是笔记本电脑和数据中心——甚至嵌入式系统之类的地方。从性能角度看，Rust 让这比 TypeScript 或 Go 更可行。

Tibo 告诉我，虽然 Codex 早期在 Rust 下的性能不如 TypeScript 那么突出，但他们预期模型会追上来。此外，选择 Rust 还给了他们多一个要应对的工程挑战。Codex 团队还聘请了 [Ratatui](https://ratatui.rs/) 的维护者——这是一个用于构建终端用户界面（TUI）的 Rust 库。他现在全职在 Codex 团队做开源工作。

核心 agent 和 CLI 在 GitHub 上[完全开源](https://github.com/openai/codex)。

### Codex 如何工作

核心循环是一个状态机，而 agent 循环是 Codex CLI 中的核心逻辑。这个循环编排用户、模型以及模型所用工具之间的交互。这个「agent 循环」是每个 AI agent 都会用到的，不只是 Codex，下面是 Codex 在高层面上的实现方式：

[![](images/img-02-c357e9.jpg)](https://substackcdn.com/image/fetch/$s_!tS11!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff87295a7-0941-47ed-928d-cb17d1567fe1_1640x1216.png)

Codex 在高层面上的工作方式

1. **prompt 组装**：agent 接收用户输入，并准备要传给模型的 prompt。在用户输入之上，prompt 还包括系统说明（编码标准、规则）、可用工具列表（包括 MCP 服务器），以及实际输入：文本、图像、文件、AGENTS.md 内容，以及本地环境信息。
2. **推理**：prompt 被转换成 token 并送入模型，模型流式返回输出事件：推理步骤、工具调用或一条回复。
3. **响应**：

    1. 把响应流式展示在终端上给用户看。
    2. 如果模型决定使用工具，就发起这次工具调用：例如读取文件、运行 bash 命令、写代码。如果命令失败，错误消息会回到模型，模型尝试诊断问题，并可能决定重试。
4. **工具响应**（可选）：如果调用了工具，把响应返回给模型。只要还需要更多工具调用，就重复第 3 步和第 4 步。
5. **assistant 消息**：面向用户的「最终消息」，它结束循环中的一步。随后循环以新的用户消息重新开始。

**压缩（Compaction）** 是高效运行 agent 的一项重要技术。随着对话变长，上下文窗口会被填满。Codex 采用一种压缩策略：一旦对话超过某个 token 数，它就调用一个特殊的 Responses API 端点，生成对话历史的*更小*表示。这个更小的版本替换旧的输入，避免二次方的推理成本。*我们在 [2024 年的 ChatGPT 深度报道](https://newsletter.pragmaticengineer.com/i/141865286/scalability-challenge-from-self-attention)中介绍过自注意力如何以二次方扩展。*

**安全** 是一项重要考量，因为 LLM 是非确定性的。Codex 运行在默认限制网络访问和文件系统访问的沙箱环境中。Tibo 回顾了这一选择：

> 「我们在沙箱化上的立场对整体采用率有所损害。不过，我们不想推广某种默认情况下可能不安全的东西。作为开发者，如果你愿意，随时可以进入配置并关闭这些设置。
>
> 我们之所以设定这个默认值，是因为我们的许多用户并不那么懂技术。我们不想给他们可能带来意外后果的东西」。

**每周有多个版本发布。** 在内部，团队每天最多发布三四次新版 Codex。对外，新版本每隔几天发布一次，通过包管理器、Homebrew 和 npm 分发。

Michael Bolin 最近的博客文章[《拆解 Codex agent 循环》（Unrolling the Codex Agent Loop）](https://openai.com/index/unrolling-the-codex-agent-loop/)阐述了 agent 循环的内部工作原理。

## 3. Codex 如何构建自身

**Codex 应用超过 90% 的代码由 Codex 自己生成，** 团队估计，这恰好与 Anthropic 报告的 Claude Code 情况大致相当，据其创造者 Boris Cherny [告诉我](https://newsletter.pragmaticengineer.com/i/174356873/2-tech-stack-and-architecture)的说法。两家 AI 实验室都共享这种用编程工具编写自身代码的元循环性（meta-circularity）。

Tibo 告诉我，Codex 团队的一位典型工程师会同时运行四到八个 agent，它们执行下列各种任务中的任意一种：

- 功能实现
- 代码评审
- 安全评审
- 理解代码库
- 过一遍计划并做总结
- 过一遍团队成员做过的事并总结改动
- 修复 bug
- ……以及更多。

**Codex 工程师现在成了「agent 管理者」，** 不再只是写代码。Tibo 说，一位工程师走进办公室时，笔记本电脑上开着好几个标签页是很常见的情形：一个在跑代码评审，一个在实现功能，第三个在做安全审计，还有一个标签页在生成代码库摘要。他说：

> 「Codex 确实是为多任务而构建的。这里有一种共识：大多数任务都会直接做到底。
>
> 我们团队的人已经弄清了 Codex 能做什么、不能做什么。不过，这一切中有一件棘手的事：每换一个模型，我们都得重新学习这些能力」。

### 常用的「skills」

「[Agent Skills](https://developers.openai.com/codex/skills/)」是以任务专属能力扩展 Codex 的方式，这与 [Claude Code 的 skills](https://code.claude.com/docs/en/skills) 基本是同一个概念。在内部，Codex 团队构建了 100 多个 Skills 供分享和选用。三个有趣的例子：

- **安全最佳实践 skill**：一份关于团队所采用的全部安全实践的综合文档。被调用时，Codex 会逐条过一遍实践、检查代码，并为任何缺失之处生成补丁。
- **「Yeet」skill：** 接收任何代码改动，根据最初的计划写出 PR 标题和描述，一步创建草稿 PR。
- **Datadog 集成 skill**：Codex 连接到 Datadog，审查告警和 issue，找出问题，并尝试为它们生成修复。

Tibo 对 skills 的看法是，它们有助于把模型引向更具体的行为，而且还可以组合使用。Skills 在内部持续发布，团队成员互相借鉴。

### 分级代码评审

团队搭建了 AI 代码评审，并且它一直在运行。团队训练了一个专门用于代码评审的模型，针对信噪比进行优化。Tibo 说，大约十分之九的评论指出了有效的问题，这与人工程序员持平或略好。每当 pull request 从「draft」状态转为「in-review」状态时，AI 评审会通过 GitHub webhook 自动运行。

在 AI 评审之后，有两种可能的下一步：

- **非关键代码：可以合并，无需进一步人工评审。** 对于速度比完美更重要的非关键代码部分，运行 agent 的工程师可以在认为就绪时，在 AI 评审之后决定合并代码。
- **代码库的关键部分：必须人工评审。** 对于核心 agent 和开源组件等关键代码部分，团队坚持进行仔细的人工代码评审。

### 团队的其他工程实践

以下是 Tibo 认为对 Codex 团队有帮助的更多做法：

- **AGENTS.md。** 存放在仓库内的说明。在 Codex 团队，这些文件告诉 agent 如何浏览代码库、测试时运行哪些命令，以及如何遵循项目标准。它们有点像 README 文件，但写给 AI agent 而不是人类。Agents.md 已成为各 agent 之间的事实标准，唯一不使用它的主要 agent 是 Claude Code。更多细节见 [agents.md](https://agents.md/)。
- **为 agent 组织代码：要有测试！** 团队有意这样组织代码库，「让模型的成功成为必然」。这种组织意味着要有现成的测试、清晰的模块边界，以及关于模型应如何运行验证（例如测试、lint 等）的说明。当模型实现有误时，测试会失败，agent 会注意到，并尝试弄清哪里出了问题。由于模型被训练得坚持不懈，它会不断尝试直到做对。任务可能运行 20 到 30 分钟，有时长达一小时。
- **Codex 运行测试套件来测试自身。** 一项有趣的元测试能力是，Codex 可以使用一个特定 skill 完整地测试自己。这个 skill 会运行 Codex 自身所有功能的测试。有趣的是，Codex 调用这个 skill 的频率似乎比预想的更高。
- **夜间，Codex 运行以生成建议的修复。** 团队设置了 Codex 的每晚运行，指示它寻找 Codex 各处的问题。每天早上，工程师审阅 Codex 在代码库中识别出的问题，修复已等待评审。
- **通过结对让新人加入 Codex 团队。** 新加入者被要求对 Codex 团队的开发方式保持开放心态，并被提醒：构建软件的「方式」与大多数地方不同。新加入者会与团队的一位工程师结对，在当天上半段跟随其工作，观察他们如何用 Codex 开发。然后在当天下午给他们分配一个任务，并要求他们在同一天把它发布到生产环境。
- **无限使用 Codex。** 为给本深度报道中的一切提供背景，OpenAI 员工——就像在 Anthropic 一样——对 LLM 的使用没有上限。考虑到他们在构建一款希望客户尽可能多使用的工具，这很合理。不过，这与非 AI 实验室形成对比。*在我们了解团队如何运作的过程中，请记住这一点。*

### 用 Codex 调试 Codex

Codex 团队会开会讨论 Codex，会上工程师经常会立刻在 Codex 里发起一个线程，看它能否带回一些信息。Tibo 告诉我，今年 1 月，一些有趣的事情开始发生：

> 「当我们问 Codex 为什么以某种方式运行时，Codex 决定调试它自己的系统。它连接日志、SSH 进入研究开发机，并分析 ML 的不稳定问题。
>
> 它弄清了很多有用的信息，并写了一份小报告，我们可以投在屏幕上。于是，我们在会上过了一遍这份文档」。

这感觉像是 Codex 调试自身——或者至少是驱动它的系统——的又一种元循环性！

## 4. 研究

Codex 由研究员和软件工程师共同构建，其中一位是 [SQ Mah](https://www.linkedin.com/in/sqmah/)。他通过参加 [Vesuvius Challenge](https://scrollprize.org/) 从软件工程转入研究，这项挑战是读取来自古罗马城镇庞贝的、被公元 79 年维苏威火山灾难性喷发掩埋的千年碳化卷轴。SQ 在 Google Cloud 上租用 GPU、训练模型，把研究想法转化为有用的算法，在竞赛中获得第二名。

那么，OpenAI 的「研究」是什么样的？SQ 的看法是：

（以下内容无法获取）
