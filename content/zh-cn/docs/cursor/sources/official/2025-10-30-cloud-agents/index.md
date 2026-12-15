---
title: "Cloud Agents"
linkTitle: "Cloud Agents"
date: 2025-10-30
originalTitle: "Cloud Agents"
sourceUrl: "https://cursor.com/blog/cloud-agents"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 Cloud Agents，可在不要求笔记本保持联网的情况下同时运行大量 agent，并可从 Cursor 编辑器和改版后的 cursor.com/agents 管理。文中列出内部用法：快速修复 bug、处理小待办、以及在已有详细计划时接管复杂功能的实现。Plan Mode 支持将计划发送到云端实现，Cursor 还改造了 GPT-5 Codex agent harness 以更好适应云端的长时程任务。Cloud Agents 可在 Cursor 编辑器、Cursor Web 以及 Slack、Linear、GitHub 中使用。

**保留理由**：介绍了 Cloud Agents 的使用场景、管理入口、与 Plan Mode 的衔接及可用平台。

---

Cloud Agents

![一个桌面端代码评审与任务管理应用，旁边是它的移动端对应版本。](images/img-01-667990.jpg)

云智能体（Cloud Agents）让你可以轻松地同时运行多个智能体，而不需要你的笔记本电脑保持联网。

你现在可以从 Cursor 编辑器中管理云智能体，并通过大幅改进的 [cursor.com/agents](http://cursor.com/agents) 从任何地方访问它们。

[视频：演示（Mux 播放 ID vRiNBsAVD02IjvMeK1D0234jqV8BwUAr56kMNNSleZokc）](https://stream.mux.com/vRiNBsAVD02IjvMeK1D0234jqV8BwUAr56kMNNSleZokc.m3u8)

## Cursor 如何使用云智能体

### 1. 修复缺陷

如今，从 Slack 或 Cursor 启动一个云智能体，往往比在 Linear 之类的任务跟踪器中添加一个 issue 更快。

当我们在做一件重要的事情、遇到一个不想被分心的缺陷时，能快速把缺陷修复交给云端特别有用。我们只需启动云智能体在后台修复它，等准备好时再回来查看解决方案。

我们通常会多个模型尝试同一个问题，然后挑出最好的结果。我们发现这能显著改善最终输出，尤其是那些可能需要若干处精确修改才能完全解决的较难缺陷。

### 2. 快速待办事项

我们想做的事一直远比我们有时间做的事多。现在我们发现，较小的待办事项可以快速交给云智能体——通常是在早上规划一天的时候，或者在午饭前启动一些任务。

我们中有些人通勤上班，会在还没到办公室之前，就用 [cursor.com/agents](http://cursor.com/agents) 让一组云智能体开始工作。

### 3. 协助处理复杂功能

对于更复杂的功能，我们成功地在已有详细计划、并且已经确定希望如何实现该功能之后，用云智能体接管实现工作。Cursor 的计划模式（plan mode）支持把计划发送到云端执行。我们通常会先在本地与模型反复迭代制定计划，然后转去做下一项任务，让云智能体来实现这些变更。

我们还改造了 GPT-5 Codex 智能体执行框架（agent harness），使其在云端的长时间任务中表现更好。

## 开始构建

我们很高兴让你试用新的云智能体工作流程。你现在就可以在 Cursor 编辑器和 Cursor Web，以及 Slack、Linear 和 GitHub 中试用云智能体。
