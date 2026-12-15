---
title: "Plan Mode 计划模式"
linkTitle: "计划模式（Plan Mode）"
date: 2026-12-15
originalTitle: "Agents Window plan mode"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/plan-mode"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Plan Mode 在写任何代码前创建详细实施计划，agent 先提出澄清问题、调研代码库，再生成可审阅和编辑的计划。在聊天输入按 `Shift+Tab` 切换到 Plan Mode，输入暗示复杂任务的关键词时 Grok Build 也会自动建议；计划默认保存在 home 目录，点击 "Save to workspace" 可移入工作区供团队共享和文档化。Terminal UI 额外支持 `/plan` 和 `/plan <description>` 命令进入、`/view-plan` 重新打开已保存计划，规划完成后会打开审批界面，auto 和 always-approve 不会跳过该审阅，审批前只能编辑 Markdown 文件，可在空闲时按 `Shift+Tab` 或在审批界面按 `q` 退出。两套界面的 Plan Mode 工作方式相同，仅 UI 不同。

**保留理由**：说明 Plan Mode 的五步流程、计划保存位置，以及 Terminal UI 的命令、审批界面和编辑限制。

---

Agents Window 的 Plan Mode

> [!NOTE]
> 两个界面
>
> Plan Mode 在两个界面中的工作方式相同，仅在 UI 上有所区别。本页先介绍 Agents Window，然后介绍[终端 UI（Terminal UI）](#plan-mode-in-the-terminal-ui)。终端 UI 页面为 [Plan Mode](https://docs.grok.com/build/features/plan-mode)。

Plan Mode 在编写任何代码之前创建详细的实施计划。Agent 会调研你的代码库、提出澄清问题，并生成一份可审阅的计划，你可以在构建前对其进行编辑。

在聊天输入框中按 `Shift+Tab` 可切换到 Plan Mode。Grok Build 也会在你输入表明复杂任务的关键词时自动建议切换到 Plan Mode。

## Agents Window 中的 Plan Mode

### 工作方式

1. Agent 提出澄清问题以了解你的需求
2. 调研你的代码库以收集相关上下文
3. 创建全面的实施计划
4. 你通过聊天或 Markdown 文件审阅并编辑计划
5. 准备好后点击构建该计划

计划默认保存在你的主目录中。点击 "Save to workspace"（保存到工作区）可将其移入工作区，以便日后参考、团队共享和文档化。

### 何时使用 Plan Mode

Plan Mode 最适合：

* 具有多种可行方案的复杂功能
* 涉及许多文件或系统的任务
* 需求不明确、需要先探索才能理解范围的任务
* 希望先审阅方案再决定的架构决策

对于快速变更或你已经做过多次的任务，直接进入 Agent 模式即可。

### 从计划重新开始

有时 Agent 构建的东西不符合你的期望。与其试图通过后续提示来修复它，不如回到计划。

还原变更，完善计划使其更具体地说明你的需求，然后重新运行。这通常比修复一个进行中的 agent 更快，并且能产生更干净的结果。

> [!TIP]
>
> 对于较大的变更，多花些时间创建精确、范围明确的计划。困难的部分通常在于弄清楚**应该**做**什么**变更。有了正确的指令，就把实现委派给 Agent。

### 切换模式

* 使用 Agent 中的模式选择器下拉菜单
* 按 `Shift+Tab` 快速切换

## 终端 UI 中的 Plan Mode

终端 UI 以相同方式通过 `Shift+Tab` 进入 Plan Mode，当任务看起来有歧义时，agent 也可以自行进入 Plan Mode。差异在于界面：

* 除了快捷键外，还可以用 **`/plan`** 命令进入。`/plan <description>` 进入 Plan Mode 并开始一个轮次。
* 规划完成后，TUI 会打开审批界面。Auto 和 always-approve 不会跳过该审阅。
* 使用 **`/view-plan`** 重新打开已保存的计划。
* 在你批准计划之前，只能编辑 Markdown 文件。
* 空闲时按 `Shift+Tab` 退出 Plan Mode，或在审批界面上按 `q` 退出。

关于终端 UI 的完整行为（包括其注意事项），参见 [Plan Mode](https://docs.grok.com/build/features/plan-mode)。

## 相关

* [Plan mode 帮助](https://docs.grok.com/build/agents-window/help/ai-features/plan-mode)
