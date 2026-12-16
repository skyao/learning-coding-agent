---
title: "使用 Antigravity 学习"
linkTitle: "学习中心"
date: 2026-12-16
originalTitle: "Learn with Antigravity"
sourceUrl: "https://antigravity.google/docs/learn/"
altUrls: ["https://antigravity.google/docs/learn.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：汇总 Antigravity 的 Learn 学习资源，按目标提供入门路径，涵盖写作、研究与日常知识工作，AI 基础，功能与任务匹配，从空文件夹构建软件，以及扩展现有工作流。AI foundations 包含提示词与指令、上下文窗口与 token、AI agent 工作原理以及验证与护栏等内容。Choosing your workflow 指导选择工作界面（桌面 App、终端 CLI、代码编辑器扩展、Python 库 SDK）、扩展 Antigravity 的方式、agent 模式（单对话、Orchestrator、/boost、/swarm、/run-workflow）、远程工作方式、权限与无人值守运行，以及 Knowledge Work 工作区设置。Build guides 包含从空文件夹开始、配可运行提示词的构建指南，如用 /swarm 和 /browser 构建可玩的 3D 浏览器世界、用 /plan 和 /browser 构建实时弹跳球赔率游戏、用 /rewind 和 /copy 构建 3D 弹出式海报工作室。Knowledge Work guides 提供基于示例文件的逐步练习，如用 10 到 15 分钟整理示例文件并起草单页简报。

**保留理由**：集中列出 Antigravity 各学习路径、工作流指南与示例项目的入口及所用命令，是其他单篇资料没有的总览索引。

---

使用 Antigravity 学习

与 AI 智能体高效协作，始于如何界定问题、共享合适的上下文并验证输出。使用 **Learn**（学习中心）构建实用的 AI 基础，为写作、研究或编程选择合适的 Antigravity 配置，并在可直接在 Google Antigravity 中启动的分步指南中应用这两者。

## 选择你的路径

| 你的目标 | 从这里开始 | 你将获得 |
| --- | --- | --- |
| **写作、研究与日常知识工作** | [Knowledge Work 入门](https://antigravity.google/docs/learn/knowledge-work) 和 [Knowledge Work 指南](#knowledge-work-guides) | 第 1 天工作区设置、Google Workspace 连接、行内文档审阅、安全的团队共享，以及使用示例文件夹的 10 到 15 分钟演练。 |
| **初次接触 AI 智能体** | 按顺序阅读 [AI 基础](#ai-foundations) | 提示词、上下文整洁、工具和验证的核心思维模型。 |
| **将功能与任务匹配** | [选择你的工作流](#choosing-your-workflow) | 并排指南，用于选择在哪里工作、添加扩展、使用多个智能体、远程工作、设置权限以及设置 Knowledge Work。 |
| **通过构建软件学习** | [构建指南](#build-guides) | 从空文件夹开始、使用可运行提示词构建的可玩 3D 世界和实时浏览器游戏。 |
| **扩展现有工作流** | [上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens) 和 [验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails) | Antigravity 上下文命令（`/compact`、`/btw`）、沙箱化、hooks 和审查门禁。 |

* * *

## AI 基础

从这里开始，打磨你在提示词、上下文整洁、多智能体协作和验证护栏方面的思维模型。这些基础适用于每个 Antigravity 形态和任何前沿模型。

[

基础

提示词与指令

借助目标、约束、规则和示例，把含糊的请求转化为清晰的规格说明。

](https://antigravity.google/docs/learn/prompting/)[

基础

上下文窗口与 token

理解模型如何读取 token、让活跃上下文保持聚焦，并避免上下文膨胀。

](https://antigravity.google/docs/learn/context-and-tokens/)[

智能体

AI 智能体的工作方式

了解智能体如何制定计划、调用工具、通过 MCP 连接，并在并行 swarm 之间拆分工作。

](https://antigravity.google/docs/learn/how-agents-work/)[

质量

验证与护栏

结合自动化测试、实时浏览器检查、权限、hooks 和沙箱化，交付可靠的代码。

](https://antigravity.google/docs/learn/verification-and-guardrails/)

* * *

## 选择你的工作流

为眼前的任务选择最简单的配置：在哪里工作、如何扩展 Antigravity、何时使用多个智能体、如何远程工作、哪些操作无需询问即可运行，以及如何设置 Knowledge Work 工作区。

[

工作流

选择界面

比较桌面 App、终端 CLI、代码编辑器扩展和 Python 库（SDK），并了解切换时会保留哪些内容。

](https://antigravity.google/docs/learn/choosing-a-surface/)[

工作流

扩展 Antigravity

从内置工具开始，然后只添加你需要的：技能（skills）、外部连接（MCP）、交互面板、后台助手或插件（plugins）。

](https://antigravity.google/docs/learn/extending-antigravity/)[

工作流

选择智能体模式

将你的任务匹配到单个聊天、Orchestrator（规划器 + 快速模型）、用于解决一个棘手问题的 /boost、用于协作助手的 /swarm，或用于可重复多步骤运行的 /run-workflow。

](https://antigravity.google/docs/learn/choosing-an-agent-pattern/)[

工作流

远程工作

根据你在哪里输入以及 Antigravity 在哪里工作，在 Connect over SSH、Remote Control 和 Remote Agents 之间选择。

](https://antigravity.google/docs/learn/working-remotely/)[

工作流

权限与无人值守运行

设置 Antigravity 可以在不询问的情况下执行多少操作，并在聊天内定时器（/schedule）、后台作业（/automation）和一次性终端运行（agy -p）之间选择。

](https://antigravity.google/docs/learn/permissions-and-unattended-runs/)[

Knowledge Work

Knowledge Work 入门

设置 Knowledge Work 布局，连接本地文件夹和 Google Workspace，使用行内评论审阅草稿，并与队友安全地共享工作。

](https://antigravity.google/docs/learn/knowledge-work/)

* * *

## 构建指南

从概念走向可运行软件。每篇指南都使用 Google Antigravity 中可运行的提示词，从空文件夹构建一个完整项目。

[

![金色夕阳下的 Skycrest Archipelago，显示低多边形松树岛屿、带发光水晶的浮空岛屿，以及一架滑翔飞行器。](images/img-01-37f2ab.webp)

构建指南

构建可玩的 3D 浏览器世界

在一条 /swarm 提示词中从空文件夹构建可玩的 Three.js 群岛，包含滑翔机物理和三种天空预设，然后用 /browser 实时验证。

1 条提示词/swarm + /browserApp 与 CLI

打开构建指南

](https://antigravity.google/docs/learn/build-3d-browser-world/)

[

![BounceOdds 深色玻璃风格弹珠板游戏，显示发光的弹跳球、实时 Left vs. Right 赔率迷你折线图、50 份交易控件以及自动化的机器人行情条。](images/img-02-51fc7b.webp)

构建指南

构建实时弹跳球赔率游戏

构建 BounceOdds，一个零依赖的 Node.js 和 HTML5 Canvas 预测市场游戏，带实时 SSE 赔率和三个对手机器人，使用 /plan 确定架构，并用 /browser 进行有针对性的冒烟检查。

1 条提示词/plan + /browserApp 与 CLI

打开构建指南

](https://antigravity.google/docs/learn/build-live-bouncing-ball-odds-game/)

[

![以 Ambient Dark 为背景居中的 Kyoto Twilight 海报，磨砂深色玻璃标题胶囊「从平面海报到 3D 弹出效果」，显示朱红色鸟居、石阶、灯笼和三花猫。](images/img-03-b59592.webp)

构建指南

构建 3D 弹出式海报工作室

构建由 Nano Banana 3 驱动的零依赖 Node.js 工作室，将平面海报拆分为可编辑的浮动 3D 图层，使用 /rewind 干净地回退大胆的视觉实验，并用 /copy btw 粘贴定制的图层替换提示词。

1 条提示词/rewind + /copyApp 与 CLI

打开构建指南

](https://antigravity.google/docs/learn/build-3d-pop-out-poster-studio/)

* * *

## Knowledge Work 指南

使用可下载的示例文件练习日常知识工作流程。按照为 Antigravity App 中的写作、研究和团队审阅设计的分步指南操作。

[

![Ambient Dark 背景上的 Google Antigravity Knowledge Work 实操指南标题卡，写着「从杂乱文件中起草发布简报，四个源文件，一份可直接分享的简报」。](images/img-04-f9812e.webp)

Knowledge Work 指南

从杂乱文件中起草发布简报

在 10 到 15 分钟内把四个示例发布文件变成一份精炼的单页简报，用行内草稿评论完善它，并打包供团队审阅。

10 到 15 分钟示例文件夹仅 App

打开指南

](https://antigravity.google/docs/learn/draft-a-launch-brief/)

* * *

## 准备好深入学习了吗？

[

设置

开始使用

安装 Antigravity App、CLI 或 IDE 扩展，并运行你的第一个任务。

](https://antigravity.google/docs/getting-started/)[

模型

选择模型

比较前沿模型、Orchestrator 模式以及各套餐中的推理强度控制。

](https://antigravity.google/docs/models/)[

工作流

斜杠命令

探索内置工作流命令，包括 /plan、/swarm、/browser、/btw 和 /compact。

](https://antigravity.google/docs/slash-commands/)
