---
title: "为并行 agent 重新设计 Claude Code 桌面版"
linkTitle: "桌面版为并行 agent 重设计"
date: 2026-04-14
originalTitle: "Redesigning Claude Code on desktop for parallel agents"
sourceUrl: "https://claude.com/resources/articles/claude-code-desktop-redesign"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [产品形态, 功能更新, 多智能体]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：重新设计的 Claude Code 桌面应用面向并行多会话工作：新侧边栏集中显示所有活跃和近期会话，可按状态、项目、环境过滤或按项目分组，会话的 PR 合并或关闭后自动归档。可用 ⌘+; 或 Ctrl+; 打开 side chat，从主线程取上下文但不回写。内置终端、文件编辑器、更快的 diff 查看器和 HTML/PDF 预览，所有窗格可拖放排列。桌面版与 CLI 插件对等，仍可本地或云端运行，SSH 支持从 Linux 扩展到 Mac。提供 Verbose、Normal、Summary 三种视图模式。面向 Pro、Max、Ultra、Team、Enterprise 计划及 Claude API 的所有用户开放。

**保留理由**：记录桌面形态如何围绕多会话并行编排设计（会话管理、side chat、内置评审与预览），以及与插件和云端、SSH 运行环境的衔接。
