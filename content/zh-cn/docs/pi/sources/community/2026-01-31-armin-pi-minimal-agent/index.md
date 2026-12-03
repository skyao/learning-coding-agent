---
title: "Pi：OpenClaw 里的极简 agent"
linkTitle: "Armin：极简 agent"
date: 2026-01-31
originalTitle: "Pi: The Minimal Agent Within OpenClaw"
sourceUrl: "https://lucumr.pocoo.org/2026/1/31/pi/"
author: "Armin Ronacher"
publisher: "lucumr.pocoo.org（Armin Ronacher 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 扩展机制]
products: [pi]
dateNote: "date 取页面 article:published_time。"
---

{{< source-info >}}

**收录说明**：Armin Ronacher（Flask 作者）的个人博客，写他日常使用 Pi 的方式与自写的扩展。发表时 Pi 尚未归 Earendil（2026-04 收购），作者当时是用户而非维护方，归 community。下载博客提供的 Markdown 版本（地址加 .md）。原文存为 original.md。已翻译。

**内容摘要**：Armin Ronacher 在 OpenClaw 走红的那一周写下自己为何几乎只用 Pi：核心极小（据他所知系统提示最短，仅 Read、Write、Edit、Bash 四个工具），再靠能把状态持久化进会话的扩展系统补足。Pi 不支持 MCP，作者认为理念是让 agent 自己扩展自己；会话可以含多个提供方的消息，会话文件里保留自定义消息，支持热重载，会话是树，可分支处理“支线任务”后回退并生成摘要。他介绍了自己写的扩展：`/answer`、`/todos`、`/review`、`/control`、`/files`，以及用 CDP 的浏览器 skill，并提到把 `pip`、`python` 调用拦截并重定向到 `uv` 的扩展。文章说明 OpenClaw、他的 Telegram 机器人和 Mario 的 mom 都建在 Pi 的组件之上。

**保留理由**：已收资料里最早的第一人称使用报告，展示 Pi 扩展和 skill 的日常用法，也是记录作者在 Pi 归 Earendil 之前的角色的时间点证据。

---

Pi：OpenClaw 中的极简 agent

除非你一直与世隔绝，否则你本周肯定注意到，我朋友 Peter 的一个项目[在互联网上走红](https://en.wikipedia.org/wiki/OpenClaw)了。它用过很多名字。最近的名字是 [OpenClaw](https://openclaw.ai/)，但在新闻里，根据你读到的时间不同，你可能见过它叫 ClawdBot 或 MoltBot。它是一个连接到你所选通信渠道的 agent，[只管运行代码](https://lucumr.pocoo.org/2025/7/3/tools/)。

你可能不太熟悉的是，OpenClaw 的底层是一个叫 [Pi](https://github.com/badlogic/pi-mono/) 的小型编程 agent。而 Pi 恰好是我目前几乎只用的编程 agent。过去几周，我越来越像这个小 agent 的推销员。最近我做了一场相关演讲之后，意识到自己其实还没在这个博客上写过 Pi，所以我觉得也许该交代一下我为什么对它着迷，以及它与 OpenClaw 的关系。

Pi 由 [Mario Zechner](https://mariozechner.at/) 编写。与追求「带点疯狂的科幻感」的 Peter 不同，[^1] Mario 非常务实。尽管方法不同，OpenClaw 和 Pi 都遵循同一个理念：LLM 非常擅长编写和运行代码，所以拥抱这一点。在某些方面，我认为这不是偶然，因为去年正是 Peter 让我和 Mario 迷上了这个理念以及 agent。

## Pi 是什么？

所以 Pi 是一个编程 agent。而编程 agent 有很多。说真的，我觉得现在你随便挑一个现成的，都能体验什么叫 agent 式编程。在这个博客的评测里，我曾正面谈到 AMP，我与 AMP 产生这么大共鸣的原因之一是，它真的像是由这样一群人打造的产品：他们既对 agent 式编程上瘾，又尝试过几种不同的做法来看看哪些有效，而不只是围着它做一个花哨的 UI。

Pi 吸引我有两个主要原因：

* 首先，它有一个极小的核心。据我所知，它的系统提示是所有 agent 中最短的，而且只有四个工具：Read、Write、Edit、Bash。
* 第二，它用一个扩展系统来弥补极小的核心，这个系统还允许扩展把状态持久化到会话中，这非常强大。

还有一个小加分项：Pi 本身就是按优秀软件的标准写的。它不闪烁、不占用大量内存、不会随机崩溃，非常可靠，而且写它的人对进入软件的东西非常用心。

Pi 还是一组小部件，你可以在其上构建自己的 agent。OpenClaw 就是这样构建的，我也是这样构建自己的小 Telegram 机器人，Mario 也是这样构建他的 [mom](https://github.com/badlogic/pi-mono/tree/main/packages/mom)。如果你想构建一个连接到某个东西的自己的 agent，把 Pi 指向它自己和 mom，它就会为你变出一个。

## Pi 里没有什么

而要理解 Pi 里有什么，更重要的是理解 Pi 里没有什么、为什么没有，以及更重要的是：为什么以后也不会有。最明显的缺失是对 MCP 的支持。它里面没有 MCP 支持。虽然你可以为它构建一个扩展，但你也可以像 OpenClaw 支持 MCP 那样，使用 [mcporter](https://github.com/steipete/mcporter)。mcporter 通过 CLI 接口或 TypeScript 绑定暴露 MCP 调用，也许你的 agent 能用它做点什么。或者不能，我不知道 :)

这不是偷懒的缺失。这来自 Pi 工作方式的哲学。Pi 的整个理念是：如果你想让 agent 做它现在还不会做的事，你不要去下载一个扩展或 skill 之类的东西。你让 agent 扩展它自己。它推崇编写代码和运行代码的理念。

这并不是说你不能下载扩展。这是完全支持的。但与其一定要鼓励你下载别人的扩展，你也可以把 agent 指向一个已有的扩展，比如说，照着那边那个东西来构建，但做这些你喜欢的改动。

## 为「构建 agent 的 agent」而构建的 agent

当你审视 Pi 以及由此延伸的 OpenClaw 在做什么时，会看到一个像黏土一样可塑的软件例子。这对它的底层架构提出了某些要求，而这些要求在很多时候实际上给系统设定了某些必须进入核心设计的约束。

例如，Pi 底层的 AI SDK 在编写时就考虑让一个会话真正能包含来自许多不同模型提供方的许多不同消息。它认识到会话在模型提供方之间的可移植性有一定限制，因此不会过度依赖任何无法转移到另一个提供方的、特定于某个模型提供方的功能集。

第二，除了模型消息之外，它还在会话文件中维护自定义消息，扩展可以用它们存储状态，系统自身也可以用它们维护那些要么完全不发给 AI、要么只发一部分的信息。

因为这个系统存在，而且扩展状态也可以持久化到磁盘，它具有内置的热重载，让 agent 可以写代码、重载、测试，循环往复，直到你的扩展真正可用。它还附带文档和示例，agent 自己可以用它们来扩展自身。更好的是：Pi 中的会话是树。你可以在一个会话内分支和导航，这开辟了各种有趣的可能，例如支持这样的工作流：开一个支线任务去修复坏掉的 agent 工具，而不浪费主会话中的上下文。工具修好后，我可以把会话回退到更早的位置，Pi 会总结另一个分支上发生了什么。

这一切都很重要，因为例如你想想 MCP 是怎么工作的：在大多数模型提供方上，MCP 的工具和 LLM 的任何工具一样，需要在会话开始时加载到系统上下文或其工具部分中。这使得要想完整重载工具能做什么，而不同时废掉整个缓存或让 AI 对先前调用为何行为不同感到困惑，变得非常困难甚至不可能。

## 上下文之外的工具

Pi 中的扩展可以注册一个工具供 LLM 调用，我偶尔会觉得这很有用。例如，尽管我批评过 Beads 的实现方式，我确实认为让 agent 访问待办列表是非常有用的。我在用一个本地运行的、agent 专用的 issue 跟踪器，是我让 agent 自己构建的。因为我还想让 agent 管理待办事项，在这个特定情况下我决定给它一个工具而不是 CLI。这感觉与问题的范围相称，而且它目前是我加载到上下文中的唯一额外工具。

但大多数情况下，我加到 agent 里的东西要么是 skill，要么是 TUI 扩展，目的是让我与 agent 协作更愉快。除了斜杠命令，Pi 扩展还可以直接在终端中渲染自定义 TUI 组件：加载指示器、进度条、交互式文件选择器、数据表格、预览窗格。这个 TUI 足够灵活，Mario 已经证明你可以在里面[运行 Doom](https://x.com/badlogicgames/status/2008702661093454039)。不实用，但如果你能运行 Doom，你当然也能构建一个有用的仪表板或调试界面。

我想重点介绍几个我的扩展，让你了解能做什么。虽然你可以不加修改地使用它们，但真正的想法是，你把 agent 指向其中一个，然后随心所欲地重新混搭。

### [`/answer`](https://github.com/mitsuhiko/agent-stuff/blob/main/extensions/answer.ts)

我[不使用 plan 模式](https://lucumr.pocoo.org/2025/12/17/what-is-plan-mode/)。我鼓励 agent 提问，进行有成效的来回交流。但我不喜欢给 agent 一个提问工具后出现的那种结构化问题对话框。我更喜欢 agent 自然的文字，其间穿插解释和示意图。

问题是：在对话中直接回答问题会变得很乱。所以 `/answer` 读取 agent 的最后一条回复，提取所有问题，并把它们重新排版成一个漂亮的输入框。

<img src="/static/pi-answer.png" alt="/answer 扩展显示一个提问对话框" style="width: 100%">

### [`/todos`](https://github.com/mitsuhiko/agent-stuff/blob/main/extensions/todos.ts)

尽管我批评 [Beads](https://github.com/steveyegge/beads) 的实现，给 agent 一个待办列表确实很有用。`/todos` 命令会列出存储在 `.pi/todos` 中的所有条目（markdown 文件）。agent 和我都可以操作它们，会话可以认领任务，将其标记为进行中。

<iframe width="100%" style="aspect-ratio: 16/9" src="https://www.youtube.com/embed/ZcKbzxziA5k" frameborder="0" allowfullscreen></iframe>

### [`/review`](https://github.com/mitsuhiko/agent-stuff/blob/main/extensions/review.ts)

随着越来越多的代码由 agent 编写，在 agent 先审查之前就把未完成的工作丢给人类，意义不大。因为 Pi 会话是树，我可以分支到一个全新的审查上下文，得到发现，然后把修复带回主会话。

<img src="/static/pi-review.png" alt="/review 扩展显示审查预设选项" style="width: 100%">

这个 UI 模仿 Codex，后者可以方便地审查提交、diff、未提交的更改或远程 PR。提示词会关注我在意的事情，所以我得到想要的提示（例如：我让它指出新添加的依赖。）

### [`/control`](https://github.com/mitsuhiko/agent-stuff/blob/main/extensions/control.ts)

一个我会试验但并不常用的扩展。它让一个 Pi agent 向另一个发送提示。这是一个没有复杂编排的简单多 agent 系统，适合实验。

### [`/files`](https://github.com/mitsuhiko/agent-stuff/blob/main/extensions/files.ts)

列出会话中更改或引用的所有文件。你可以在 Finder 中显示它们、在 VS Code 中做 diff、快速查看它们，或在提示中引用它们。`shift+ctrl+r` 会快速查看最近提到的文件，当 agent 生成 PDF 时很方便。

其他人也构建了扩展：[Nico 的子 agent 扩展](https://github.com/nicobailon/pi-subagents)和 [interactive-shell](https://www.npmjs.com/package/pi-interactive-shell)，后者让 Pi 在可观察的 TUI 浮层中自主运行交互式 CLI。

## 软件构建软件

这些都只是你的 agent 能做什么的一些想法。重点主要在于，这些没有一个是我写的，而是 agent 按我的规格创建的。我告诉 Pi 做一个扩展，它就做了。没有 MCP，没有社区 skill，什么都没有。别误会，我用了大量 skill。但它们是由我的「clanker」手工打造的，不是从任何地方下载的。例如，我用一个[只用 CDP 的 skill](https://github.com/mitsuhiko/agent-stuff/blob/main/skills/web-browser/SKILL.md) 完全取代了我所有用于浏览器自动化的 CLI 或 MCP。不是因为替代方案不能工作或很糟糕，而是因为这既简单又自然。agent 维护自己的功能。

我的 agent 有[相当多的 skill](https://github.com/mitsuhiko/agent-stuff/tree/main/skills)，关键是，不需要的 skill 我会扔掉。例如，我给了它一个读取其他工程师分享的 Pi 会话的 skill，这对代码审查有帮助。或者我有一个 skill，帮助 agent 按我想要的方式撰写提交信息和处理提交行为，以及如何更新变更日志。这些最初是斜杠命令，但我目前正在把它们迁移为 skill，看看是否同样有效。我还有一个 skill，希望能帮助 Pi 使用 `uv` 而不是 `pip`，但我也加了一个自定义扩展来拦截对 `pip` 和 `python` 的调用，把它们重定向到 `uv`。

使用 Pi 这样的极简 agent 带给我的部分着迷之处在于，它让你真正践行「用软件构建更多软件」这一理念。把它推向极致，就是去掉 UI 和输出，把它连接到你的聊天中。这就是 OpenClaw 所做的，鉴于它的巨大增长，我越来越觉得，无论如何这都会成为我们的未来。

[^1]: https://x.com/steipete/status/2017313990548865292
