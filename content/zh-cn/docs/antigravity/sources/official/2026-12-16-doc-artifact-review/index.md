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
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：新建 agent 对话时可在 Planning mode 与 Fast mode 两种执行模式间选择：前者先规划、把工作组织为 task groups、生成结构化实现计划 artifact 并深入调研代码库，后者直接执行，适合变量重命名、运行特定 Bash 命令或小型重构等简单局部任务。在 Planning mode 下，artifact 审查策略决定如何在修改代码前审阅和批准这些计划，可在 Settings > General 的 Plan Review Policy 中设置。Request review（设置中显示为 Always Ask，推荐）会在 agent 生成实现计划或代码 diff 时暂停并请求明确批准，允许添加行内评论并在确认后批准。Always proceed（显示为 Always Proceed）下使用 /plan 时 agent 仍会停下等待批准，此时计划卡片可能没有 Proceed 按钮，需在消息框中回复 proceed 等来批准，或在提示词中事先说明继续执行。

**保留理由**：说明 Planning mode 与 Fast mode 的适用场景差异，以及两种计划审查策略在设置界面中的名称、审批行为和 /plan 在 Always Proceed 下的例外规则。
