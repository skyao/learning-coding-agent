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
translation: 已翻译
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

Agent Review

Agent Review 在 Grok Build 内对你的本地改动运行专门的代码评审。

## 设置

要配置 Agent Review：

1. 打开 **Settings**
2. 进入 **Source Control**
3. 找到 **Agent Review** 并配置你的偏好

Agent Review 还会从 `BUGBOT.md` 文件读取仓库规则。要设置这些规则文件，见 [BugBot 文档](https://docs.grok.com/build/agents-window/bugbot)。

你可以将其设置为在每个 agent 任务后自动运行，也可以保留为手动并由你自己触发。

## 运行评审

有三种开始评审的方式：

* **自动**：在设置中启用后，Agent Review 会在每次提交（commit）后进行评审。
* **斜杠命令**：在 agent 窗口输入框中输入 `/agent-review` 以按需触发评审。
* **Source Control 标签页**：打开 Source Control 标签页并运行 Agent Review，将所有本地改动与你的主分支比较。这可以捕获你全部改动中的问题，而不仅仅是最新一次编辑。

\[图：对已完成改动的 Agent Review：Review 然后 Find Issues 逐行读取 diff，一条评论落在一行下面，该行会重试每个失败的响应，Fix 让 agent 添加检查，从而只重试服务器错误。\]

## 评审深度

Agent Review 支持两个深度级别。根据你需要的评审彻底程度选择。

| 深度 | 速度 | 成本 | 最适合 |
| :--- | :--- | :--- | :--- |
| **Quick** | 快 | 低 | 小 diff、格式改动，或快速的基本检查 |
| **Deep** | 慢 | 高 | 复杂逻辑、安全敏感代码或大型重构 |
