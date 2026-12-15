---
title: "CLI /diff 命令：交互查看变更并逐行评论"
linkTitle: "/diff 命令"
date: 2026-12-15
originalTitle: "Diff command (/diff)"
sourceUrl: "https://antigravity.google/docs/cli/commands/diff/"
altUrls: ["https://antigravity.google/docs/cli/commands/diff.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/diff` 命令打开全屏 Interactive Diff Viewer，包含 All Changes、Per Turn 和 Commit Tree 三个视图，分别查看当前工作区修改与未跟踪文件、每轮 agent 引入的改动和仓库提交历史图。All Changes 自动支持 Git、Mercurial（Hg）和 Jujutsu（JJ）仓库，详细视图显示语法高亮统一 diff，可用 N/Shift + N 跨文件跳转变更块，按 F 切换仅显示变更或完整文件。在详细视图中按 C 可对具体行添加评论，退出 `/diff` 时经 Unsent Comments 屏按 Y 将评论格式化并作为下一条提示词发送给 agent，从而引导其下一轮工作。文档还给出文件列表、文件详情、Commit Tree 和 Unsent Comments 各视图的完整键盘快捷键表，并说明 `/diff` 仅用于 Antigravity CLI。

**保留理由**：给出 CLI 内逐行评论并提交给 agent 的评审闭环，以及三个 diff 视图和完整键位表，是 CLI 与代码评审流程集成的操作依据。
