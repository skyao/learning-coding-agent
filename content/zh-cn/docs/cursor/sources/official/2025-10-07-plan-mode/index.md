---
title: "推出 Plan Mode"
linkTitle: "Plan Mode"
date: 2025-10-07
originalTitle: "Introducing Plan Mode"
sourceUrl: "https://cursor.com/blog/plan-mode"
author: "Jai Smith"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 Plan Mode，为模型提供创建和更新计划的工具，以及可原地编辑计划的可交互编辑器。Agent 会研究代码库、查找相关文件、查阅文档并提出澄清问题，最终生成包含文件路径和代码引用的 Markdown 文件，用户可直接编辑计划、增加或删除待办项。原文称许多新功能现在都从 Agent 编写计划开始，并称这显著改进了生成的代码。用户在 agent 输入框按 Shift + Tab 启动，描述复杂任务时 Cursor 也会自动建议使用 Plan Mode。

**保留理由**：说明了 Plan Mode 的工作流程、生成计划的形式和启动方式。

---

推出 Plan Mode

Jai Smith

![Cursor 中的 Plan Mode](images/img-01-772e88.png)

Cursor 现在可以创建计划、研究你的代码库，并运行耗时更长的 agent。

Plan Mode（计划模式）为模型提供了创建和更新计划的新工具，以及一个可原地修改计划的交互式编辑器。Cursor 现在的许多新功能都从 Agent 编写计划开始。我们看到这显著改进了生成的代码。

当你提示 Agent 创建计划时，Cursor 会研究你的代码库以找到相关文件、查阅文档并提出澄清问题。当你对计划满意时，它会创建一个包含文件路径和代码引用的 Markdown 文件。你可以直接编辑该计划，包括添加或删除待办项。

[视频：演示（Mux 播放 ID pKHdZecYt5Cu4Y1IFvolb6nTBC7UZM02SPwrLB55YiWQ）](https://stream.mux.com/pKHdZecYt5Cu4Y1IFvolb6nTBC7UZM02SPwrLB55YiWQ.m3u8)

### 如何使用 Plan Mode

- 在 agent 输入框中按 Shift + Tab 开始规划。
- 回答关于需求的澄清问题，以获得最佳输出质量。
- 审查或编辑详细的计划，准备好后直接基于计划进行构建。
- 可选地，将计划保存为仓库中的 Markdown 文件，以备将来参考。

当你描述复杂任务时，Cursor 也会自动建议使用 plan mode。

在我们的最新版本中试试 Plan Mode。
