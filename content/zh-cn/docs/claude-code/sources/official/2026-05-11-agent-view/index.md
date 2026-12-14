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
translation: 已翻译
collectedAt: 2026-12-02
tags: [多智能体, 功能更新, 产品形态]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：agent view 是在 CLI 中集中管理所有 Claude Code 会话的界面，用于取代多个终端标签或 tmux 网格。在任一会话按左箭头或在终端运行 claude agents 打开，每行显示会话、是否需要输入、最后一条回复内容和上次交互时间。可选中会话 peek 最后一轮并内联回复，按回车附着到完整对话。用 /bg 把现有会话放到后台，或用 claude --bg [task] 直接启动后台会话。循环类作业（如 PR 看护、仪表盘更新）在列表中显示下次运行时间。research preview，面向 Pro、Max、Ultra、Team、Enterprise 和 Claude API 计划，需运行 claude agents 选择启用。

**保留理由**：展示 CLI 下并行与后台会话的管理方式（状态总览、peek、/bg），是研究后台任务与多会话形态的资料。

---

Claude Code 中的 agent view

今天我们推出 Claude Code 中的 agent view：一个管理所有 Claude Code 会话的地方。

以前并行运行多个 agent 时，你可能不得不管理多个终端标签、一个 tmux 网格，还要在脑子里记着接下来要处理什么，负担很重。

有了 Claude Code 中的 agent view，你可以启动新的 agent、把它们放到后台，只在 Claude 需要你时再介入。一眼就能看到哪些 agent 在等你、哪些还在工作、哪些已经完成，从而轻松地同时引导许多 agent。

[视频：Claude Code 中的 agent view](https://www.youtube.com/watch?v=-INveHwbRz4)

## 工作方式

agent view 改进了在 CLI 中可视化和交互 Claude Code 会话的方式。

### 一眼看到全部

在任一会话中按左箭头，或者在终端运行 `claude agents`，即可打开 agent view。每一行显示该会话、它是否需要你输入、它最后一条回复的内容，以及你上次与它交互的时间。

![](images/img-01-ff500c.png)

### 无需离开即可查看和回复

选中一个会话，查看（peek）其最后一轮内容。如果某个会话正在等待决策，就地回答后该会话就会继续运行。按回车可以直接附着到你想要查看完整转录的会话。

![](images/img-02-33fb53.png)

### 把任何会话放到后台

最后，用户可以用 `/bg` 把任何已有会话添加到 agent view，或者用 `claude --bg [task]` 完全跳过前台，直接启动一个新会话。

## 开发者如何使用 agent view

我们从早期用户那里看到几个模式：

- **扩大并发会话数量：**一次派出多个想法，每个都可以搭配一个 skill，然后回到一列可供评审的 pull request。
- **管理长时间运行的 agent：**PR 看护、仪表盘更新这类循环作业会在列表中直接显示下次运行时间。
- **在独立会话之间切换：**当你在某个会话进行中时，按左箭头，启动一个相关任务或问一个简短的代码库问题，再按右箭头回到原来在做的事。答案到达时，peek 会显示出来。
- **查看产出了什么：**每行的状态指示器加上 peek 中的标题，让你轻松浏览哪些会话产出了 PR。

## 开始使用

agent view 现已作为研究预览（Research Preview）面向 Pro、Max、Ultra、Team、Enterprise 和 Claude API 计划提供。运行 `claude agents` 选择启用。适用常规速率限制。更多信息[见文档](https://code.claude.com/docs/en/agent-view)。
