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
translation: 待翻译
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
