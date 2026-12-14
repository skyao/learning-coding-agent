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
translation: 已翻译
collectedAt: 2026-12-02
tags: [产品形态, 功能更新, 多智能体]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：重新设计的 Claude Code 桌面应用面向并行多会话工作：新侧边栏集中显示所有活跃和近期会话，可按状态、项目、环境过滤或按项目分组，会话的 PR 合并或关闭后自动归档。可用 ⌘+; 或 Ctrl+; 打开 side chat，从主线程取上下文但不回写。内置终端、文件编辑器、更快的 diff 查看器和 HTML/PDF 预览，所有窗格可拖放排列。桌面版与 CLI 插件对等，仍可本地或云端运行，SSH 支持从 Linux 扩展到 Mac。提供 Verbose、Normal、Summary 三种视图模式。面向 Pro、Max、Ultra、Team、Enterprise 计划及 Claude API 的所有用户开放。

**保留理由**：记录桌面形态如何围绕多会话并行编排设计（会话管理、side chat、内置评审与预览），以及与插件和云端、SSH 运行环境的衔接。

---

为并行 agent 重新设计 Claude Code 桌面版

它包括一个新的侧边栏用于管理多个会话、可拖放的工作区布局、集成终端和文件编辑器，以及性能和体验上的改进。

[视频：为并行 agent 重新设计 Claude Code 桌面版](https://www.youtube.com/watch?v=rWaQSQEm_aY)

## 新的桌面体验

对许多开发者来说，agentic 工作的形态已经变了。你不再是输入一个提示词然后等待。你可能在一个仓库里启动重构，在另一个仓库里修 bug，在第三个仓库里写测试，随结果陆续返回逐一查看，在偏离方向时加以引导，并在交付前审阅 diff。

新应用正是为 agentic coding 如今真实的感受而构建的：许多事情同时在推进，而你坐在编排者的位置上。

## 并行运行会话

新的侧边栏把所有活跃和近期的会话放在一处。你可以跨多个仓库启动工作，并在结果到达时在它们之间切换。

你可以按状态、项目或环境过滤，也可以把侧边栏按项目分组，以便更快地找到并恢复会话。当某个会话的 PR 合并或关闭后，它会自动归档，让侧边栏只聚焦于正在进行的内容。

当你需要在任务进行中提问时，可以打开 side chat（⌘ + ; 或 Ctrl + ;）分出一条对话。side chat 会从主线程获取上下文，但不会把任何内容写回该线程，以免误导你的任务。

## 不必离开应用就能审阅和交付

这次重新设计把更多常用工具带进了应用，让你无需切回编辑器就能审阅、调整和交付 Claude 的工作：

- **集成终端**：在会话旁边运行测试或构建。
- **应用内文件编辑器**：打开文件、直接做少量修改并保存更改。
- **更快的 diff 查看器**：为处理大型变更集重建，性能更好。
- **扩展的预览**：除了[在预览窗格中运行本地应用服务器](https://claude.com/resources/articles/preview-review-and-merge-with-claude-code)，还可以在应用内打开 HTML 文件或 PDF。

每个窗格都可拖放。按适合你工作方式的网格，随意安排终端、预览、diff 查看器和对话。

## 适配你的技术栈

桌面应用现在与 CLI 插件对等。如果你的组织集中管理 Claude Code 插件，或者你在本地安装了自己的插件，它们在桌面应用中的工作方式与在终端中完全一样。

你仍然可以在本地或云端运行会话。SSH 支持现在从 Linux 扩展到了 Mac，因此你可以从任一平台把会话指向远程机器。

## 按你的工作方式定制

三种视图模式——Verbose、Normal 和 Summary——让你可以在界面上从完全透明地展示 Claude 的工具调用，一直到只显示结果之间调整。新的键盘快捷键覆盖会话切换、创建和导航；按 `⌘ + /`（或 `Ctrl + /`）可查看完整列表。新的用量按钮让你一眼看到上下文窗口和会话用量。

在底层，应用为可靠性和速度做了重建，现在会在 Claude 生成回复时以流式方式显示。

## 开始使用

重新设计的桌面应用现已面向 Pro、Max、Ultra、Team 和 Enterprise 计划的所有 Claude Code 用户，以及通过 Claude API 使用 Claude Code 的用户提供。

[下载应用](https://claude.com/download)，如果你已经安装，更新并重启即可。浏览[文档](https://docs.claude.com/claude-code)了解更多。
