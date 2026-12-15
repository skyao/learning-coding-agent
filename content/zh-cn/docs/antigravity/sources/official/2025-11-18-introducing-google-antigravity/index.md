---
title: "推出 Google Antigravity：AI 辅助软件开发的新时代"
linkTitle: "推出 Antigravity"
date: 2025-11-18
originalTitle: "Introducing Google Antigravity, a new era in AI-assisted software development"
sourceUrl: "https://antigravity.google/blog/introducing-google-antigravity/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, Agent 循环]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Google 推出 agentic 开发平台 Google Antigravity，在 AI IDE 基础上朝 agent-first 方向演进。产品分为同步的 Editor 界面和异步的 Manager 界面，支持浏览器控制、跨工作区多智能体编排，并通过 Artifacts（任务清单、实现计划、walkthrough、截图、浏览器录屏）呈现工作进展。平台围绕 trust、autonomy、feedback、self-improvement 四项原则；public preview 免费，兼容 macOS、Linux、Windows，可访问 Gemini 3、Claude Sonnet 4.5 和 GPT-OSS。速率限制每五小时刷新，且与 agent 实际完成的工作量相关。

**保留理由**：首发官方公告，给出最初的产品形态（Editor/Manager 双界面、Artifacts、知识库）以及免费预览、模型可选性和五小时限流机制。

---

推出 Google Antigravity，开启 AI 辅助软件开发的新时代

模型在编码智能上的每一次进步，都促使我们重新思考软件开发应该如何进行。如今的集成开发环境（IDE）与短短几年前的 IDE 已大相径庭。Gemini 3 是我们最智能的模型，代表着智能体编码（agentic coding）的一次阶跃式变化，也要求我们思考 IDE 的下一次阶跃式变化应该是什么。

今天，我们推出 Google Antigravity，这是一个新的智能体开发平台。其核心虽然是大家熟悉的、搭载 Google 最佳模型的 AI 驱动 IDE 体验，但 Antigravity 正将 IDE 推向智能体优先（agent-first）的未来：具备浏览器控制能力、异步交互模式以及智能体优先的产品形态，这些能力共同使智能体能够自主规划并执行复杂的端到端软件任务。

## 我们为什么构建 Antigravity

我们想让 Antigravity 成为智能体时代软件开发的大本营。我们的愿景是最终让任何有想法的人都能体验起飞，并把那个想法变为现实。从今天起，Google Antigravity 以公开预览（public preview）形式免费提供，并对 Gemini 3 Pro 的使用提供较宽松的速率限制。

借助 Gemini 3 这样的模型，我们已经开始到达智能体智能的一个临界点：模型能够在多个界面之间长时间无人干预地运行。虽然还做不到连续数天无需干预，但我们正越来越接近这样一个世界——我们以更高的抽象层次与智能体交互，而不是针对单个提示词和工具调用。在这个世界里，实现智能体与用户沟通的产品界面应当有不同的外观和体验——Antigravity 就是我们对这个问题的回答。

## 核心原则

Antigravity 是我们的第一款将协作式开发的四项关键原则结合在一起的产品：信任、自主、反馈与自我改进。

### 信任

今天的大多数产品都处于两个极端之一：要么向用户展示智能体所做的每一个动作和工具调用，要么只展示最终的代码更改，对智能体如何走到这一步毫无说明，也没有便捷的方式验证工作。两者都无法让用户对智能体所承担的工作产生信任。Antigravity 以更自然的任务级抽象提供智能体工作的上下文，给出必要且充分的产物与验证结果，让用户获得这种信任。我们着重强调智能体要全面思考对其工作的验证，而不仅仅是工作本身。

在 Antigravity 中与智能体对话时，用户会看到工具调用被分组归入各个任务，并在此过程中监控高层的摘要与进展。智能体在工作时会产生 Artifacts（产物）——以比原始工具调用更容易让用户验证的形式呈现的有形交付物，例如任务清单、实现计划、walkthrough（演示范例）、截图和浏览器录制。Antigravity 中的智能体使用 Artifacts 向用户传达：它理解自己正在做什么，并且正在彻底验证自己的工作。

![查看智能体的任务清单，在调研后、实现前审查实现计划，或在完成时浏览 walkthrough。](images/img-01-461b2b.jpg)

查看智能体的任务清单，在调研后、实现前审查实现计划，或在完成时浏览 walkthrough。

### 自主性

今天，最直观的产品形态是在内嵌于某个界面（如编辑器、浏览器或终端）的智能体旁同步工作。这就是为什么 Antigravity 的主要「编辑器视图」（Editor view）是一个最先进的 AI 驱动 IDE 体验，具备 Tab 补全、行内命令（in-line Commands）以及侧边面板中功能完备的智能体。

话虽如此，我们正在迈入一个新时代：借助 Gemini 3 这样的模型，智能体可以同时在所有这些界面之间自主运行：

[视频：Antigravity 智能体自主编写一个新前端功能的代码，使用终端启动 localhost，并驱动浏览器测试新功能是否正常工作。](https://www.youtube.com/watch?v=HRH4kUlMeAM)

Antigravity 智能体自主编写一个新前端功能的代码，使用终端启动 localhost，并驱动浏览器测试新功能是否正常工作。

我们还相信，智能体理应拥有一种能最优地展现这种自主性、并让用户能更异步地与它们交互的产品形态。因此，除了类 IDE 的编辑器界面外，我们还推出了智能体优先的管理器（Manager）界面，它颠倒了「智能体内嵌于界面」的范式，转变为「界面内嵌于智能体」。你可以把它想象成一个任务控制中心，用于并行地启动、编排和观察跨多个工作区运行的多个智能体。

[视频：用户启动了一个智能体在不同工作区后台调研，同时在前台专注于一项更复杂的任务，并通过智能体管理器中的收件箱和侧边面板获知进度。](https://www.youtube.com/watch?v=JG28VZRHRe0)

用户启动了一个智能体在不同工作区后台调研，同时在前台专注于一项更复杂的任务，并通过智能体管理器中的收件箱和侧边面板获知进度。

我们决定不尝试把异步的管理器体验与同步的编辑器体验硬塞进同一个窗口，而是优化管理器与编辑器之间的即时交接。Antigravity 的设计面向未来，随着 Gemini 等模型继续快速变得更智能，它将直观地把软件开发带入异步时代。

### 反馈

纯远程形态的一个核心缺陷是无法轻松地与智能体迭代。智能体智能确实已经有了显著提升，但依然并不完美。一个能完成 80% 工作的智能体理应很有用，但如果没有便捷的方式提供反馈，那么解决剩下 20% 反而会变得比收益更费力。用户反馈让我们不必把智能体当作一个非黑即白的系统——要么完美要么无用。Antigravity 从本地运行起步，允许在每个界面和每个产物（Artifact）上进行直观的异步用户反馈，无论是对文本类 Artifacts 的 Google 文档风格评论，还是对截图的选中并评论式反馈。这些反馈会自动并入智能体的执行过程，无需你停止智能体的运行。

[视频：对文本类 Artifacts（例如实现计划）提供反馈的示例，以及对视觉类 Artifact（例如智能体拍摄的截图）提供反馈的示例。](https://www.youtube.com/watch?v=WpjiSzypOkY)

对文本类 Artifacts（例如实现计划）提供反馈的示例，以及对视觉类 Artifact（例如智能体拍摄的截图）提供反馈的示例。

### 自我改进

Antigravity 将学习视为核心原语，智能体的动作既从知识库中检索，也向知识库贡献内容。这种知识管理让智能体能够从过去的工作中学习。这些知识可以是有价值的显式信息，例如有用的代码片段或推导出的架构，也可以更抽象，例如成功完成某个子任务所经历的一系列步骤。

[视频：智能体从工作和反馈中学习，生成并利用知识条目，可在智能体管理器中查看。](https://www.youtube.com/watch?v=tB7flTt8A1E)

智能体从工作和反馈中学习，生成并利用知识条目，可在智能体管理器中查看。

## 立即体验 Antigravity

我们相信，Antigravity 的产品形态代表着智能体辅助开发的下一次根本性阶跃。因此，我们的目标是把它打磨成尽可能好的面向最终用户的产品。今天的公开预览包含以下特性：

- 面向个人用户免费提供 Google Antigravity
- 兼容 macOS、Linux 和 Windows
- 在智能体内可访问 Google 的 Gemini 3、Anthropic 的 Claude Sonnet 4.5 模型以及 OpenAI 的 GPT-OSS，为开发者提供模型可选性 [1](#user-content-fn-rate-limits)

在[我们的文档](https://antigravity.google/docs/getting-started)中了解更多关于 Antigravity 的特性，并通过浏览各类[用例](https://antigravity.google/use-cases)进一步了解 Antigravity 如何帮助你。新功能发布频繁，请通过本博客以及 [X](https://x.com/antigravity)、[LinkedIn](https://www.linkedin.com/showcase/google-antigravity/) 和 [YouTube](https://www.youtube.com/@GoogleAntigravity) 上的社交账号保持关注。

体验起飞：3… 2… 1…

## 脚注

1. [1] 我们会根据自身容量提供模型访问，并设置速率限制以防滥用，速率限制每五小时刷新一次。在底层，速率限制与智能体完成的工作量相关，而不同提示词的工作量可能不同。因此，如果你的任务更简单、智能体能快速完成，你可能会得到多得多的提示次数，反之亦然。我们的建模表明，只有极小比例的深度用户曾触及每五小时的速率限制，所以我们希望你不必为此担心，能够无拘无束地使用 Antigravity。[↩](#user-content-fnref-rate-limits)
