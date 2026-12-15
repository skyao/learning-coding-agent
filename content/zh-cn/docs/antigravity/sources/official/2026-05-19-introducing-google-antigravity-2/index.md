---
title: "推出 Google Antigravity 2.0"
linkTitle: "Antigravity 2.0"
date: 2026-05-19
originalTitle: "Introducing Google Antigravity 2.0"
sourceUrl: "https://antigravity.google/blog/introducing-google-antigravity-2/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 多智能体]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Google Antigravity 2.0 是独立桌面应用，不再包含 IDE，支持 macOS、Linux、Windows，可同步和异步地与 agent 交互。新增动态子智能体（dynamic subagents）、异步任务管理、JSON hooks 和按 cron 触发的 Scheduled Tasks，以及 /goal、/grill-me、/schedule、/browser 等斜杠命令。会话的组织单位从 workspace（repository）改为可包含多个文件夹的 project，语音输入改为实时转写。已有 Antigravity IDE 在下次更新时自动升级到 2.0，但可选择继续保留 IDE；后续版本计划从 IDE 中移除 Agent Manager。

**保留理由**：交代 2.0 的核心重构（去 IDE 化、project 取代 workspace、动态子智能体与 hooks 等），以及升级流程和双应用并存的迁移安排。

---

推出 Google Antigravity 2.0

Google Antigravity 2.0 是一款全新的独立桌面应用，完整兑现真正为 agent 优化的体验，适用于 macOS、Linux 和 Windows（在[这里](https://antigravity.google/download)下载）。用户可以同步及异步地与强大的 agent 交互，并且其中不再有 IDE。虽然它保留了许多 Antigravity IDE 的 Agent Manager（智能体管理器）界面的核心原则，但它是一款完全独立的桌面应用。它[面向企业提供](https://antigravity.google/blog/google-antigravity-for-enterprises)，[由最新的 Gemini 模型驱动](https://antigravity.google/blog/gemini-3-5-flash-in-google-antigravity)，并能编排[有能力完成复杂任务](https://antigravity.google/blog/google-antigravity-built-an-os)的 agent。

让我们带您概览这些新功能与能力的高层全貌。如需更多演示和深入介绍，请查看[这篇博客文章](https://antigravity.google/blog/google-io-2026-feature-deep-dive)。

核心仍然是一个 agent。你可以同步地与 agent 对话，查看它生成的产物（artifact），并直接在产物上提供反馈，引导它达到你想要的结果：

![Antigravity 2.0 的 agent 优先布局。](images/img-01-a00be0.jpg)

这些 agent 比以前更强大。一些新能力包括：

- **动态子智能体（Dynamic subagents）**：主 agent 可以动态选择定义并调用子智能体来完成聚焦的子任务，从而不污染主 agent 的上下文窗口，并允许并行工作。
- **异步任务管理**：任务和命令受到管理，并可异步运行，以免阻塞主 agent 继续工作。
- **JSON 钩子（hooks）**：你现在可以用简单的 JSON 格式定义钩子，从而拦截并控制 Antigravity agent 的行为。

Antigravity 2.0 中一种全新的 agent 交互方式是通过定时任务（Scheduled Tasks），你可以定义 cron，在预定义的时间表上触发 Antigravity agent 的调用。你不再需要手动调用每个 agent：

![使用 /schedule 命令或定时任务设置重复日程或一次性定时器。](images/img-02-756d36.png)

我们还去除了 agent 与代码仓库之间的紧密耦合。agent 对话不再按「工作区」（即代码仓库）分组，而是按「项目」（project）分组，一个项目可以对应多个文件夹，并施加自己的 agent 设置和权限。这让你可以让 agent 访问更多信息并处理更复杂的任务，同时仍然提供相应的旋钮来设置恰当、具体的防护栏。

还有一整套有趣的新斜杠命令（slash commands）：

- **`/goal`**：持续运行，直到指定任务完全结束，期间不向用户请求中途输入。
- **`/grill-me`**：在开始实现之前，向你反问问题，以就计划的具体细节达成一致。
- **`/schedule`**：将一条指令在未来作为一次性定时器运行，或按某个重复日程运行（使用定时任务）。
- **`/browser`**：我们听到了反馈，指出 agent 仍不足以判断究竟何时该使用浏览器。因此目前我们让一个明确的斜杠命令来控制这些行为。使用时，agent 会勤勉地使用浏览器原语（browser primitives）；不使用时，它就会忽略它们。

一项最受欢迎的新功能是，语音输入（文本输入框旁的麦克风图标）现在会对你说的话进行实时转写，而不是收集原始音频文件传给模型：

[视频：实时语音转写。](https://www.youtube.com/watch?v=8vFlYFkZrJY)

实时语音转写。

当然，还有一长串 UI 润色和性能改进，让 Antigravity 2.0 成为与 agent 协作最强大、最直观的方式：侧边栏组织、独立对话、简洁的更改审查流程、面向所有新 agent 能力的新 UI 元素等等。

再次提醒，请查看[这篇深入介绍](https://antigravity.google/blog/google-io-2026-feature-deep-dive)，了解 Antigravity 2.0 中众多新功能的详情。

## 为什么是 2.0？

当我们在 2025 年 11 月推出 Google Antigravity IDE 时，市场上还没有 agent 优先的图形界面。我们想证明这样的界面行得通，至少对软件开发而言可行。因此，虽然 Antigravity IDE 的核心是一个熟悉的、由 agent 驱动的 IDE，我们引入了 Agent Manager——第二个剥离了大量「IDE」UI 的界面。这让用户可以专注于 agent 对话本身、agent 生成的产物以及多 agent 管理。自那次发布以来，数百万开发者采用了 Antigravity IDE，而这种 agent 优先的范式已成为整个行业的标准。

然而，我们一直清楚以下事实：

- 在某个时刻，编程会扩展到知识工作，既因为模型会变得更好，也因为*仅仅*加速编程所能为用户提供的整体价值天然存在上限。
- 在这样的世界里，把 IDE 和 agent 优先界面捆绑在单个应用中，会让那些不太熟悉代码和 IDE 的人感到困惑，甚至可能望而生畏。即使没有这种分离，我们也很惊喜地看到有这么多人已经采用 Antigravity IDE 中的 Agent Manager 来处理这类非开发任务，但它并不是特别直观。
- 产品、agent harness（智能体框架）和模型层都必须协同优化、协同开发；而 agent 式编程虽然是通往通用模型智能的必要一步，却并不充分。

过去几个月我们一直在忙于实现以下目标：

- 将 Antigravity 产品 agent harness 与 Gemini 训练和评估技术栈集成
- 从底层重新架构产品，使其从一开始就 agent 优先，独立于 IDE 或代码仓库等开发特定的概念
- 用更多界面和工具完善 Antigravity 平台，使其成为完整的产品组合（查看 [Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli)、[Antigravity SDK](https://antigravity.google/blog/introducing-google-antigravity-sdk) 等产品的发布）

## Antigravity 2.0 入门

如果你是第一次接触 Google Antigravity，请访问我们的[下载页面](https://antigravity.google/download)。

如果你已经安装了 Antigravity IDE，该应用下次更新时会自动升级到 Antigravity 2.0。此时系统会询问你是否希望继续保留 Antigravity IDE，我们推荐开发者保留：

[视频：从 Antigravity IDE 升级到 Antigravity 2.0 的更新界面。](https://www.youtube.com/watch?v=kPYWWeiRhj0)

从 Antigravity IDE 升级到 Antigravity 2.0 的更新界面。

这两个应用在你机器程序坞（dock）中的图标背景可区分。Antigravity 2.0 的 logo 在白色背景上，而 Antigravity IDE 的 logo 位于黑色网格之上：

![分别是 Antigravity IDE 和 Antigravity 2.0 的 logo。](images/img-03-d70259.png)

## Antigravity IDE

尽管 Antigravity 2.0 代表着未来，我们不会立刻打断你的工作流。目前，Antigravity IDE 应用本身*以及* Antigravity IDE 中的 Agent Manager 都仍然可用。在即将发布的版本中，我们计划从 Antigravity IDE 中移除 Agent Manager，让 IDE 成为纯 agent 驱动的 IDE。

我们建议将 Antigravity 2.0 与你选择的 IDE（无论是 Antigravity IDE 还是其他 IDE）双持使用。Google 员工已经在将 Antigravity 2.0 与各种各样的 IDE 双持使用！面向其他流行 IDE 的兼容扩展和插件很快推出。

## 展望未来

伴随 Antigravity 2.0，我们还推出了 [CLI](https://antigravity.google/blog/introducing-google-antigravity-cli)、[SDK](https://antigravity.google/blog/introducing-google-antigravity-sdk)、[API](https://blog.google/innovation-and-ai/technology/developers-tools/managed-agents-gemini-api) 等等。我们与其他 Google 产品和科技栈建立了集成。并且我们拥有模型与 agent harness 协同优化的势头。

这仅仅是个开始。我们期待推出远程控制（Remote Control）、更多产品集成、云部署 agent 等众多新功能。
