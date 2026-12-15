---
title: "Grok Build 推出 /goal 长任务模式"
linkTitle: "/goal 模式"
date: 2026-06-22
originalTitle: "Introducing /goal"
sourceUrl: "https://grok.com/news/introducing-goal"
reprintUrl: "https://web.archive.org/web/20261209214809/https://grok.com/news/introducing-goal"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, Agent 循环]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:48:09 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:48:09 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去页面中脚本渲染的终端界面演示与文末的安装引导，并删去代码块后抽取残留的语言标签。

**内容摘要**：Grok Build 推出 `/goal` 模式，用于把较大的实现任务交给智能体进行长时间自主执行。智能体会规划方法、把工作拆成进度清单并开始执行，直到任务完成并验证，包括审查代码、检查网页或执行脚本；用户可在执行过程中继续补充指令。该模式还提供 `/goal status` 查看实时进度面板、`/goal pause` 暂停但保留目标、`/goal resume` 恢复以及 `/goal clear` 丢弃目标。目标完成后，面板会切换为 Complete 且所有清单项勾选。该功能已在 Grok Build 中可用，安装并登录后即可调用 `/goal`。

**保留理由**：说明 `/goal` 的自主执行流程、进度清单、监控与暂停等控制命令。

---

今天，我们在 Grok Build 中推出 `/goal`。这个新模式带来长时间运行的自主执行，帮助你将较大的实现任务交给智能体。

现已在 Grok Build 中可用。用一条命令安装并登录你的账户：

大多数编码会话都需要来回执行和验证。使用 `/goal`，智能体会持续工作，直到任务完成并验证，无论这意味着审查代码、检查网页还是执行脚本。

## [一行设定目标](#set-a-goal-in-one-line)

给 `/goal` 一个目标，Grok Build 就会接手：

```
/goal Migrate the auth module to the new API
```

它会规划方法、把工作拆成进度清单，并开始执行。你可以在它工作时继续与智能体分享额外指令。

这个新模式提供额外命令来监控和引导长时间运行的任务：

```
/goal status     # see the live progress panel
/goal pause      # stop work, keep the goal
/goal resume     # pick back up
/goal clear      # drop the goal entirely
```

当目标完成时，面板会切换为 **Complete**，每个清单项都已勾选。

## [开始使用](#getting-started)

使用上面的命令安装 Grok Build，然后调用 `/goal` 交出你的第一个长时间运行的任务。
