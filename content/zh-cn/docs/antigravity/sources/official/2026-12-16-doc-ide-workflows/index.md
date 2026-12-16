---
title: "工作流（Workflows）"
linkTitle: "工作流"
date: 2026-12-16
originalTitle: "Workflows"
sourceUrl: "https://antigravity.google/docs/ide/workflows/"
altUrls: ["https://antigravity.google/docs/ide/workflows.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity IDE 的工作流（Workflows）：将一系列步骤保存为 Markdown 文件，通过 /workflow-name 斜杠命令调用，引导 agent 完成部署服务、响应 PR 评论等重复任务；规则在提示层提供持久上下文，工作流则在轨迹层提供结构化步骤序列。在编辑器 Agent 面板的 … 菜单打开 Customizations 面板，进入 Workflows 后可创建全局（+ Global）或当前工作区（+ Workspace）工作流，工作流可互相调用，每个文件包含标题、描述和步骤，长度上限为 12,000 字符。页面顶部提示工作流已弃用、新工作流系统正在推出，现有工作流暂时可用，迁移到 Agent skills 需手动操作，自动化迁移命令 /migrate-workflows 仅在 Antigravity App 2.12.0 及以上可用。还提到可以让 agent 根据对话历史自动生成工作流。

**保留理由**：记录了工作流的定义方式、12,000 字符上限、全局与工作区作用域，以及工作流已弃用并迁移到 Agent skills 的现状和 /migrate-workflows 的版本限制。

---

工作流（Workflows）

适用平台：Antigravity IDE

工作流的变化

工作流已弃用，新的工作流系统正在推出。你当前的工作流暂时仍可继续使用。要将其迁移到 **[Agent 技能（Agent skills）](https://antigravity.google/docs/ide/skills)**，请按照 **[从工作流迁移到技能指南](https://antigravity.google/docs/migration/workflows-to-skills#manual-migration-guide)** 中的手动步骤操作。可自动完成迁移的 [`/migrate-workflows`](https://antigravity.google/docs/migration/workflows-to-skills#using-migrate-workflows) 命令仅在 Antigravity App 2.12.0 及更高版本中可用。

工作流让你可以定义一系列步骤，引导 agent 完成一组重复性任务，例如部署服务或响应 PR 评论。这些工作流保存为 Markdown 文件，为你提供可重复运行关键流程的方式。保存后，你可以使用格式为 `/workflow-name` 的斜杠命令在 agent 中调用工作流。

规则在提示词层面为模型提供持久、可复用的上下文，而工作流在轨迹层面提供结构化的步骤或提示词序列，引导模型完成一系列相互关联的任务或动作。

完成以下步骤以创建工作流：

1.  使用编辑器 Agent 面板顶部的 **…** 菜单打开 **Customizations** 面板。
2.  导航到 **Workflows** 面板。
3.  点击 **\+ Global** 创建可在所有工作区访问的新全局工作流，或点击 **\+ Workspace** 创建仅针对当前工作区的工作流。

要运行工作流，请使用 `/workflow-name` 命令在 agent 中调用它。你也可以在工作流内部调用其他工作流。例如，`/workflow-1` 可以包含「调用 `/workflow-2`」和「调用 `/workflow-3`」之类的指令。调用时，agent 会依次处理工作流中定义的每个步骤，按指定执行动作或生成响应。

工作流保存为 Markdown 文件，包含标题、描述以及一系列带有特定指令供 agent 遵循的步骤。每个工作流文件限制为 12,000 个字符。

## Agent 生成的工作流

你也可以让 agent 为你生成工作流。在你手动与 agent 一起完成一系列步骤之后，这种方式效果尤其好，因为 agent 可以利用对话历史来创建工作流。
