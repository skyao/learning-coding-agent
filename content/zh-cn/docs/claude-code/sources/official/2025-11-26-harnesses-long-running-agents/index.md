---
title: "长时间运行 agent 的有效 harness"
linkTitle: "长时间运行 agent 的 harness"
date: 2025-11-26
originalTitle: "Effective harnesses for long-running agents"
sourceUrl: "https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents"
author: "Justin Young"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 多智能体, 扩展机制]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原文存为 original.md。已翻译。

**内容摘要**：长时间运行的 agent 要跨多个上下文窗口工作，每个新会话都没有前一会话的记忆；只靠 compaction 不够，Opus 4.5 在 Claude Agent SDK 中循环运行，面对「做一个 claude.ai 克隆」这类高层提示也做不出生产级应用。失败模式有两种：一次做太多、中途耗尽上下文；后期的实例看到已有进展就宣布完工。解决办法是两部分：initializer agent 在首次会话建立 init.sh、claude-progress.txt 和初始 git commit，并写出功能清单（claude.ai 克隆超过 200 项，JSON 格式，只允许改 passes 字段）；coding agent 每次只做一个功能，结束时提交 git 并写进度。测试方面，给 Claude 浏览器自动化工具（Puppeteer MCP）后端到端验证明显改善，但看不到浏览器原生 alert 弹窗。文章最后提出开放问题：单一通用 agent 与多 agent 架构哪个更好。

**保留理由**：给出 Claude Code/Agent SDK 跨会话保持进度的具体 harness 做法（进度文件、git 历史、功能清单、init.sh）和各失败模式的对应措施，属于 agent 循环与上下文工程资料。

---

长时间运行智能体的有效 harness

随着 AI 智能体能力增强，开发者越来越多地让它们承担需要数小时乃至数天工作的复杂任务。然而，让智能体跨多个上下文窗口持续取得进展，仍是一个未解决的问题。

长时间运行智能体的核心挑战在于，它们必须在离散的会话中工作，而每个新会话开始时都没有此前的记忆。想象一个软件项目由轮班工作的工程师组成，每位新来的工程师都不知道上一班发生了什么。由于上下文窗口有限，且大多数复杂项目无法在单个窗口内完成，智能体需要一种方式在编码会话之间架起桥梁。

我们开发了一套由两部分组成的方案，让 [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) 能跨多个上下文窗口有效工作：一个在首次运行时搭建环境的**初始化智能体（initializer agent）**，以及一个负责在每次会话中取得增量进展、同时为下一次会话留下清晰产物的**编码智能体（coding agent）**。代码示例见配套的[快速上手](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding)。

## 长时间运行智能体的问题

Claude Agent SDK 是一个强大、通用的智能体 harness（运行框架），擅长编码，也擅长其他需要模型使用工具收集上下文、规划和执行的任务。它具备压缩（compaction）等上下文管理能力，使智能体能在不耗尽上下文窗口的情况下处理任务。理论上，有了这样的配置，智能体应当能够无限期地持续做有用的工作。

然而，压缩并不够。开箱即用的情况下，即便是在 Claude Agent SDK 上循环运行、跨多个上下文窗口的前沿编码模型（如 Opus 4.5），如果只给一个高层提示，比如「build a clone of [claude.ai](http://claude.ai)」，也达不到构建生产级网页应用的要求。

Claude 的失败表现为两种模式。第一，智能体倾向于一次做太多事——本质上想一把做完整个应用。这常常导致模型在实现中途耗尽上下文，让下一次会话从一个实现了一半、又没有文档的功能开始。智能体随后只能猜测发生了什么，并花大量时间试图让基础应用重新跑起来。即使有压缩也会如此，因为压缩并不总能向下一个智能体传递完全清晰的指令。

第二种失败模式常出现在项目后期。在已经构建了一些功能之后，后来的某个智能体实例会四处看看，看到已有进展，就宣布工作完成。

这把问题分解成两部分。第一，我们需要建立一个初始环境，为给定提示所需的*所有*功能打下基础，使智能体能够一步一步、一个功能一个功能地工作。第二，我们应当提示每个智能体朝着目标取得增量进展，同时在会话结束时把环境留在干净的状态。所谓「干净状态」，指的是适合合并到主分支的那种代码：没有重大 bug，代码有序、有良好文档，总体而言，开发者可以轻松开始一个新功能，而不必先清理无关的烂摊子。

在内部实验时，我们用一套两部分的方案解决这些问题：

1. 初始化智能体：第一个智能体会话使用专门的提示，要求模型建立初始环境：一个 `init.sh` 脚本、一个记录智能体做过什么的 claude-progress.txt 文件，以及一个显示添加了哪些文件的初始 git 提交。
2. 编码智能体：之后每个会话都要求模型取得增量进展，然后留下结构化的更新。[1](#footnote-1)

这里的关键洞察是找到一种方法，让智能体在新的上下文窗口开始时能快速理解工作状态，这通过 claude-progress.txt 文件配合 git 历史实现。这些做法的灵感来自了解高效的软件工程师每天做什么。

## 环境管理

在更新的 [Claude 4 提示指南](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices#multi-context-window-workflows)中，我们分享了一些多上下文窗口工作流的最佳实践，其中包括一种「为第一个上下文窗口使用不同提示」的 harness 结构。这个「不同的提示」要求初始化智能体搭建环境，带上未来编码智能体有效工作所需的全部必要上下文。这里我们深入介绍这种环境的一些关键组成部分。

### 功能清单

为解决智能体一把做完应用或过早认为项目完成的问题，我们提示初始化智能体编写一份全面的功能需求文件，在用户初始提示的基础上展开。在 [claude.ai](http://claude.ai) 克隆的例子里，这意味着超过 200 项功能，例如「用户可以打开新对话、输入查询、按回车，并看到 AI 的回复」。这些功能最初都标记为「失败」，以便后续编码智能体清楚知道完整功能是什么样子。

```
{
    "category": "functional",
    "description": "New chat button creates a fresh conversation",
    "steps": [
      "Navigate to main interface",
      "Click the 'New Chat' button",
      "Verify a new conversation is created",
      "Check that chat area shows welcome state",
      "Verify conversation appears in sidebar"
    ],
    "passes": false
  }
```

我们提示编码智能体只能通过修改 passes 字段的状态来编辑这个文件，并使用措辞强硬的指令，如「删除或修改测试是不可接受的，因为这可能导致功能缺失或有 bug。」经过一些实验，我们最终选择用 JSON，因为与 Markdown 文件相比，模型不太可能不当修改或覆盖 JSON 文件。

### 增量进展

有了这样的初始环境脚手架，下一轮编码智能体只被要求一次处理一个功能。这种增量方式最终对解决智能体一次做太多事的倾向至关重要。

在增量工作之后，模型在做出代码改动后把环境留在干净状态仍然必不可少。在实验中，我们发现引出这种行为的最佳方式，是要求模型用描述性的提交信息把进展提交到 git，并在进度文件中写下进展摘要。这让模型可以用 git 回滚糟糕的代码改动，并恢复代码库可工作的状态。

这些做法也提高了效率，因为它们免去了智能体猜测发生了什么、并花时间让基础应用重新跑起来的需求。

### 测试

我们观察到的最后一个主要失败模式，是 Claude 倾向于在没有适当测试的情况下把功能标记为完成。在没有明确提示时，Claude 往往会做代码改动，甚至用单元测试或对开发服务器执行 `curl` 命令来做测试，但不会意识到该功能端到端并不能工作。

在构建网页应用的例子里，一旦明确提示 Claude 使用浏览器自动化工具、像人类用户那样做全部测试，它在端到端验证功能方面大多做得很好。

![Claude 通过 Puppeteer MCP 服务器测试 claude.ai 克隆时截取的屏幕截图。](images/img-01-70367c.gif)

Claude 通过 Puppeteer MCP 服务器测试 claude.ai 克隆时截取的屏幕截图。

给 Claude 提供这类测试工具极大地改善了表现，因为智能体能够发现并修复仅靠代码看不出来的 bug。

仍有一些问题，例如 Claude 视觉能力的限制和浏览器自动化工具的限制，使某些类型的 bug 难以被识别。举例来说，Claude 通过 Puppeteer MCP 看不到浏览器原生的 alert 弹窗，依赖这些弹窗的功能因此往往更容易出 bug。

## 快速进入状态

有了上述一切，每个编码智能体都被提示按一系列步骤熟悉情况，其中有些相当基础但仍然有用：

1. *运行 `pwd` 查看你所在的目录。你只能编辑这个目录中的文件。*
2. *读 git 日志和进度文件，了解最近做了什么。*
3. *读功能清单文件，选择一个尚未完成的最高优先级功能来处理。*

这种做法在每个会话中为 Claude 省下一些 token，因为它不必再弄清如何测试代码。它还帮助要求初始化智能体写一个 `init.sh` 脚本，用来运行开发服务器，然后在实现新功能之前跑一遍基本的端到端测试。

在 claude.ai 克隆的例子里，这意味着智能体总是启动本地开发服务器，并用 Puppeteer MCP 开始新对话、发送消息、接收回复。这确保 Claude 能快速判断应用是否处于损坏状态，并立即修复已有的 bug。如果智能体直接开始实现新功能，很可能会让问题更糟。

基于这一切，一个典型的会话以如下助手消息开始：

```
[Assistant] I'll start by getting my bearings and understanding the current state of the project.
[Tool Use] <bash - pwd>
[Tool Use] <read - claude-progress.txt>
[Tool Use] <read - feature_list.json>
[Assistant] Let me check the git log to see recent work.
[Tool Use] <bash - git log --oneline -20>
[Assistant] Now let me check if there's an init.sh script to restart the servers.
<Starts the development server>
[Assistant] Excellent! Now let me navigate to the application and verify that some fundamental features are still working.
<Tests basic functionality>
[Assistant] Based on my verification testing, I can see that the fundamental functionality is working well. The core chat features, theme switching, conversation loading, and error handling are all functioning correctly. Now let me review the tests.json file more comprehensively to understand what needs to be implemented next.
<Starts work on a new feature>
```

## 智能体的失败模式与解决办法

| 问题 | 初始化智能体的行为 | 编码智能体的行为 |
| --- | --- | --- |
| Claude 过早宣布整个项目完成。 | 建立功能清单文件：根据输入规格建立结构化 JSON 文件，其中包含一组端到端功能描述。 | 在会话开始时读功能清单文件。选一个功能开始工作。 |
| Claude 留下的环境有 bug 或未记录的进展。 | 写入初始 git 仓库和进度记录文件。 | 会话开始时读进度记录文件和 git 提交日志，并在开发服务器上运行基本测试，以发现任何未记录的 bug。会话结束时写下 git 提交和进度更新。 |
| Claude 过早把功能标记为完成。 | 建立功能清单文件。 | 自行验证所有功能。只有在仔细测试后才把功能标记为「通过」。 |
| Claude 必须花时间弄清如何运行应用。 | 写一个能运行开发服务器的 `init.sh` 脚本。 | 在会话开始时读 `init.sh`。 |

概括长时间运行 AI 智能体的四种常见失败模式与解决办法。

## 未来工作

这项研究展示了长时间运行智能体 harness 中一组可能的解决办法，使模型能跨多个上下文窗口取得增量进展。然而，仍有开放问题。

最值得注意的是，目前仍不清楚是单一的通用编码智能体在不同上下文中表现最好，还是通过多智能体架构可以获得更好的表现。像测试智能体、质量保证智能体或代码清理智能体这样的专门智能体，在软件开发生命周期的各个子任务上可能做得更好，这似乎是合理的。

此外，这个演示是针对全栈网页应用开发优化的。未来的方向是把这些发现推广到其他领域。其中一些或全部经验很可能可以应用到科学研究或金融建模等场景所需的长时间运行智能体任务。

## 脚注

01我们在这种语境下把它们称为不同的智能体，只是因为它们的初始用户提示不同。系统提示、工具集和整体智能体 harness 在其他方面完全相同。

## 致谢

作者 Justin Young。特别感谢 David Hershey、Prithvi Rajasakeran、Jeremy Hadfield、Naia Bouscal、Michael Tingley、Jesse Mu、Jake Eaton、Marius Buleandara、Maggie Vo、Pedram Navid、Nadine Yasser 和 Alex Notov 的贡献。

这项工作体现了 Anthropic 多个团队的集体努力，是他们让 Claude 能够安全地做长周期自主软件工程，尤其是 code RL 和 Claude Code 团队。有兴趣贡献的候选人欢迎通过 [anthropic.com/careers](http://anthropic.com/careers) 申请。
