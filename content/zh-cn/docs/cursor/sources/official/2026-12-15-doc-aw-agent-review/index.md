---
title: "Agent Review 代码评审"
linkTitle: "Agent Review 评审"
date: 2026-12-15
originalTitle: "Agent review"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/agent-review"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent Review 在 Grok Build 内对本地改动运行专门的代码评审。配置位于 Settings > Source Control > Agent Review，可设为每个 agent 任务后自动运行或手动触发，并读取仓库中的 `BUGBOT.md` 规则文件。启动方式有三种：设置开启后每次 commit 后自动运行、在 agent 窗口输入 `/agent-review` 斜杠命令、或在 Source Control 标签页对比全部本地改动与主分支。支持 Quick（快、低成本，适合小 diff、格式改动或快速检查）和 Deep（慢、高成本，适合复杂逻辑、安全敏感代码或大重构）两档深度。

**保留理由**：给出 Agent Review 的配置路径、三种触发入口、BUGBOT.md 规则读取以及 Quick/Deep 两档深度与成本差异。

---
