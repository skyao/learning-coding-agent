---
title: "在 Canvas 中与 Agent 生成的可视化交互"
linkTitle: "Canvas 交互式可视化"
date: 2026-04-15
originalTitle: "Interact with agent-created visualizations in canvases"
sourceUrl: "https://cursor.com/blog/canvas"
author: "Alex Vandak Maloney"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 现可用 canvas 以可视化方式呈现信息，agent 通过基于 React 的 UI 库和 tables、boxes、diagrams、charts 等第一方组件生成仪表盘及带交互逻辑的界面。canvas 可用于 PR 审阅（对 diff 分组排序、展示伪代码）、学习新库或管理其他 agent；在 Agents Window 中 canvas 是与终端、浏览器和源码管理并列的持久产物。用户可用 skill 教 agent 生成特定类型的 canvas，例如 Docs Canvas skill 生成仓库的交互式架构图。Cursor 内部用它把 Datadog、Databricks、Sentry MCP 数据与本地调试文件合并成单张图表，以及通过 skill 读取 eval 的 rollout、聚类失败模式并生成分析 canvas。该功能在 Cursor 3.1 中可用。

**保留理由**：说明 canvas 的组件化生成机制、skill 扩展方式，以及在 Agents Window 中的产物定位和内部 eval/PR 审阅用例。

---

在 canvas 中与智能体创建的可视化交互

Alex Vandak Maloney

Cursor 现在可以通过创建画布（canvas）来以可视化方式呈现信息并作出响应。这样你就可以探索自定义界面并与之交互，而不必阅读聊天中成墙的文字或难以消化的 Markdown 文件。

借助画布，智能体可以为真实世界的数据创建仪表盘，也可以创建带有逻辑和交互性、针对你的请求量身定制的自定义界面。智能体可以用它们帮助你评审 PR、学习新库，甚至在 Cursor 中管理其他智能体。在 [Agents Window](https://cursor.com/docs/agent/agents-window) 中，画布是持久产物，与终端、浏览器和源码管理等其他工具并列存在。

## 组件作为构建块

Cursor 使用基于 React 的 UI 库渲染画布，其中包含表格、盒子、图示（diagrams）和图表（charts）等第一方组件。我们让智能体能够使用 Cursor 中已有的组件（如 diff 和待办列表），还指示它遵循数据可视化最佳实践。

你可以创建技能（skills）来教智能体如何创建不同类型的画布。例如，[Docs Canvas 技能](https://cursor.com/marketplace/cursor/docs-canvas)允许 Cursor 生成你的仓库的交互式架构图。

## 我们在 Cursor 如何使用画布

我们发现画布对数据密集型任务特别有用。它们让智能体能够以非线性的方式组织信息，比纯文本更容易消化。

### 事件响应仪表盘

Cursor 中的 [Datadog](https://cursor.com/marketplace/datadog)、[Databricks](https://cursor.com/marketplace/databricks) 和 [Sentry](https://cursor.com/marketplace/sentry) MCP 让我们能够与智能体一起深入观察可观测性数据，智能体常常能发现我们自己会错过的洞见。在画布出现之前，智能体会用 Markdown 表格来表示时间序列数据，这很难解读，而且需要额外的步骤才能可视化。

现在，智能体可以在画布中创建可视化，把来自多个来源的数据（包括本地调试文件）合并到一张图中。

[视频：演示（Mux 播放 ID kMGs01X6Ar00THbfjzAzFC0237Det00efN1v9wiTJl5eFtE）](https://stream.mux.com/kMGs01X6Ar00THbfjzAzFC0237Det00efN1v9wiTJl5eFtE.m3u8)

### PR 评审界面

我们正在评审比以往任何时候都更大的 diff。传统工具把所有变更平等地呈现出来，需要我们自己去弄清楚 diff 的哪些部分最重要。

借助画布，Cursor 可以把变更按逻辑分组，优先呈现对你评审最重要的内容，并提供丰富的界面供你探索变更集。它甚至可以为棘手的算法编写伪代码表示。

[视频：演示（Mux 播放 ID 5C7UDkyai2F6vGvAFPlfvq5CtO8KoNND5fD2e009JGO00）](https://stream.mux.com/5C7UDkyai2F6vGvAFPlfvq5CtO8KoNND5fD2e009JGO00.m3u8)

### 评估分析

在 Cursor，我们花大量时间调查评估（eval）结果，因为我们不断改动测试框架（harness），并在产品中发布新模型。以前，工程师必须逐个检查请求 ID 才能找出模式。我们曾考虑构建并部署一个 Web 应用来自动化这个过程，但最终改为直接用在 Cursor 中的一个技能来实现。

该技能允许智能体读取一次评估中的所有 rollout，对失败进行分组，并构建一个画布来调查评估失败并聚类失败模式。这让我们能够发现之前隐藏的测试框架 bug，而且最近帮助我们以少得多的精力在 Cursor 中发布了两个新模型。

[视频：演示（Mux 播放 ID hc7nzkB1Ty85DJMcGDj2w9P702aYdbA1GOj7MsfYj5QA）](https://stream.mux.com/hc7nzkB1Ty85DJMcGDj2w9P702aYdbA1GOj7MsfYj5QA.m3u8)

### Autoresearch 实验

我们一直在借鉴 [autoresearch](https://github.com/karpathy/autoresearch) 中的想法，使智能体能够应对与我们客户端性能相关的复杂优化挑战。借助画布，智能体可以在运行实验时可视化其研究进展，让用户能够查看进展并了解智能体当前正在测试的假设。

[视频：演示（Mux 播放 ID elZg8pzS004gwJU701iZvZ7zdYu3x5cY2URWgiw3yEN3k）](https://stream.mux.com/elZg8pzS004gwJU701iZvZ7zdYu3x5cY2URWgiw3yEN3k.m3u8)

## 提高信息带宽

最近的改进，如 [Design Mode](https://cursor.com/changelog#design-mode) 和[升级后的语音输入](https://cursor.com/changelog#upgraded-voice-input)，都是我们提高信息带宽努力的一部分。我们希望消除人机协作中的摩擦，让人们更容易在纯文本之外表达意图。

在 [Cursor 3.1](https://cursor.com/download) 中试用画布，或在[我们的文档](https://cursor.com/docs/agent/tools/canvas)中了解更多。
