---
title: "推出 Debug Mode：带运行时日志的 Agent"
linkTitle: "Debug Mode"
date: 2025-12-10
originalTitle: "Introducing Debug Mode: Agents with runtime logs"
sourceUrl: "https://cursor.com/blog/debug-mode"
author: "Alexey Kozy & Albert Slepak"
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

**内容摘要**：Cursor 推出 Debug Mode，这是一种围绕运行时信息和人工验证构建的新 agent 循环。Agent 会先阅读代码库，生成多个关于问题原因的假设，再在代码中插入日志语句以测试这些假设。用户复现 bug 时 agent 收集运行时日志，查看变量状态、执行路径和时序信息，定位根因并生成针对性修复；修复后用户再次复现验证，确认修复后 agent 会移除所有插桩。若问题未解决，agent 会添加更多日志并继续迭代；该功能随 Cursor 2.2 推出。

**保留理由**：说明了 Debug Mode 从生成假设、插桩收集日志到人工复现验证的完整循环及其所属版本。

---

推出 Debug Mode：带运行时日志的 Agent

Alexey Kozy & Albert Slepak

编程智能体（coding agent）擅长很多事情，但有些 bug 总能难住它们。因此我们推出 Debug Mode，这是一种围绕运行时信息和人工验证构建的全新 agent 循环。

为了构建它，我们考察了团队中最优秀的调试人员（debugger）的做法。我们把他们的工作流融入一个 agent 模式，为它配备了用运行时日志对代码插桩（instrument）的工具、生成多个关于问题原因的假设的提示词，以及回调你以复现问题并验证修复的能力。

最终形成的是一个交互式流程，它能可靠地修复此前即使最聪明的模型单独工作也无法解决的 bug，或者那些需要开发者花费大量时间才能处理的问题。

[视频：演示（Mux 播放 ID NmrZf9NTZvRDR4SLT4PyYNpALN9Ur60100700026noqcwW8）](https://stream.mux.com/NmrZf9NTZvRDR4SLT4PyYNpALN9Ur60100700026noqcwW8.m3u8)

## 描述 bug

开始使用时，从下拉菜单中选择 Debug Mode，并尽可能详细地描述这个 bug。

agent 不会立即尝试生成修复，而是通读你的代码库，生成多个关于哪里可能出错的假设。有些是你自己也会想到的思路，但另一些很可能是你未曾考虑过的方法。

然后，agent 用旨在检验这些假设的日志语句对你的代码插桩。这为 agent 接收关于 bug 发生时实际发生了什么的具体数据做好了准备。

## 复现 bug

接下来，转到你的应用并复现该 bug，同时让 agent 收集运行时日志。

agent 能准确看到 bug 发生时你的代码中发生了什么：变量状态、执行路径、时序信息。有了这些数据，它就能精确定位根因并生成有针对性的修复。通常这只是一处精确的两三行修改，而不是标准 agent 交互中你会得到的数百行推测性代码。

## 验证修复

此时，Debug Mode 会请你应用提议的修复后再复现一次该 bug。如果 bug 消失了，你就把它标记为已修复，agent 会移除所有插桩，留给你一处干净、最小、可以交付的改动。

这种人在环路中（human-in-the-loop）的验证至关重要。有时 bug 很明显，但其他时候它们会落在灰色地带：修复在技术上可能可行，但感觉不对。agent 无法独自做出这个判断。如果你认为 bug 没有被修好，agent 会添加更多日志，你再次复现，它改进方法，直到问题真正解决。

这种紧密的往返配合正是我们认为 AI 编程效果最好的方式之一。agent 处理繁琐的工作，而由你做那些需要人类判断的快速决定。有了 Debug Mode，过去难以企及的棘手 bug 现在能够被可靠地修复。

阅读 [Debug Mode 文档](https://cursor.com/docs/agent/debug-mode)。了解 [Cursor 2.2](https://cursor.com/changelog/2-2) 的全部新功能。
