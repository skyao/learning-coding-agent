---
title: "dsh-superagent 设计文档 005：面板"
linkTitle: "superagent 面板"
date: 2026-10-31
originalTitle: "005 Panel"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/005-panel.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [产品形态, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 005 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：005 Panel 说明在 DeepSeek Harness Web 侧栏的 Superagent 面板。面板按三个问题组织：有什么需要我处理、系统是否健康、一项工作的历史。标签页为 Overview、Source、Trigger、Eval、Execution、Settings；设置分为 Sources、Eval、Execution、Prompts、Deployment 五组，Prompts 组可对比完整 prompt 并标记 Default updated。顶部搜索可按文本、id、飞书消息 id 或链接查找 Trigger，也可按 `#12` 或 GitHub URL 查 Thread。文末列出七条设计原则，如 Quiet by default、Honest state、One place per concept。

**保留理由**：提供 007 没有的人工监督界面的信息架构和设计原则，说明人在哪里介入（重试、停止、重新评估、暂停处理）。
