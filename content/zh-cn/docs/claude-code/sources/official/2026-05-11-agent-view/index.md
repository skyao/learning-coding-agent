---
title: "Claude Code 中的 agent view"
linkTitle: "Agent view 会话总览"
date: 2026-05-11
originalTitle: "Agent view in Claude Code"
sourceUrl: "https://claude.com/resources/articles/agent-view-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [多智能体, 功能更新, 产品形态]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：agent view 是在 CLI 中集中管理所有 Claude Code 会话的界面，用于取代多个终端标签或 tmux 网格。在任一会话按左箭头或在终端运行 claude agents 打开，每行显示会话、是否需要输入、最后一条回复内容和上次交互时间。可选中会话 peek 最后一轮并内联回复，按回车附着到完整对话。用 /bg 把现有会话放到后台，或用 claude --bg [task] 直接启动后台会话。循环类作业（如 PR 看护、仪表盘更新）在列表中显示下次运行时间。research preview，面向 Pro、Max、Ultra、Team、Enterprise 和 Claude API 计划，需运行 claude agents 选择启用。

**保留理由**：展示 CLI 下并行与后台会话的管理方式（状态总览、peek、/bg），是研究后台任务与多会话形态的资料。
