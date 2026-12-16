---
title: "Artifact 审查"
linkTitle: "Artifact 审查"
date: 2026-12-16
originalTitle: "Artifact review"
sourceUrl: "https://antigravity.google/docs/artifact-review/"
altUrls: ["https://antigravity.google/docs/artifact-review.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：新建 agent 对话时可在 Planning mode 与 Fast mode 两种执行模式间选择：前者先规划、把工作组织为 task groups、生成结构化实现计划 artifact 并深入调研代码库，后者直接执行，适合变量重命名、运行特定 Bash 命令或小型重构等简单局部任务。在 Planning mode 下，artifact 审查策略决定如何在修改代码前审阅和批准这些计划，可在 Settings > General 的 Plan Review Policy 中设置。Request review（设置中显示为 Always Ask，推荐）会在 agent 生成实现计划或代码 diff 时暂停并请求明确批准，允许添加行内评论并在确认后批准。Always proceed（显示为 Always Proceed）下使用 /plan 时 agent 仍会停下等待批准，此时计划卡片可能没有 Proceed 按钮，需在消息框中回复 proceed 等来批准，或在提示词中事先说明继续执行。

**保留理由**：说明 Planning mode 与 Fast mode 的适用场景差异，以及两种计划审查策略在设置界面中的名称、审批行为和 /plan 在 Always Proceed 下的例外规则。

---

产物审查（Artifact review）

适用于：Antigravity App、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

开始新的智能体对话时，你可以在两种主要执行模式之间选择，它们决定更改如何被提议和审查：

*   **规划模式（Planning mode）**：智能体在执行任务前进行周密规划。在此模式下，智能体以[任务组](https://antigravity.google/docs/ide/agent-side-panel)组织工作，生成称为[产物](https://antigravity.google/docs/artifacts)的结构化实现计划，并彻底研究代码库以获得最佳质量。
*   **快速模式（Fast mode）**：智能体直接执行任务，没有单独的规划阶段。适用于简单、高度局部的任务，这些任务可以快速完成，例如变量重命名、运行特定 Bash 命令或小型重构。

在**规划模式**下，产物审查策略（artifact review policy）控制在对代码库进行更改前，你如何与这些计划交互并批准它们。

## 产物审查策略

你可以在 **Settings** > **General** 中通过 **Plan Review Policy** 自定义审查工作流。可在两种策略之间选择：

### 请求审查（推荐）

在设置中显示为 **Always Ask**。智能体始终会暂停并请求你的明确批准，然后才继续进行提议的更改：

*   当智能体生成实现计划或代码 diff 时，它会暂停执行并通知你。
*   这让你能够彻底审查提议的更改，添加行内评论，并在工作区中验证计划。
*   满意后，你可以批准计划，让智能体继续。

![Antigravity App 对话中的 Implementation Plan 卡片，计划批准后显示 Proceeded with Implementation Plan](images/img-01-e39993.png)

### 始终继续

在设置中显示为 **Always Proceed**。此设置不会让智能体越过计划继续执行。当你使用 [`/plan`](https://antigravity.google/docs/plan) 请求计划时，无论审查策略如何，智能体始终会停下并等待你的批准：

*   要让智能体在编写计划后继续执行，请在提示词中说明。
*   在 **Always Proceed** 下，计划卡片可能不显示 **Proceed** 按钮。要批准计划，请在消息框中回复，例如 `proceed`。

![Settings > General 中 Agent Behavior 下的 Plan Review Policy 设置，设为 Always Proceed](images/img-02-ca0d80.png)
