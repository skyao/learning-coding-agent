---
title: "Agent（智能体）"
linkTitle: "Agent 概述"
date: 2026-12-14
originalTitle: "Agent"
sourceUrl: "https://antigravity.google/docs/agent/"
altUrls: ["https://antigravity.google/docs/agent.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：智能体是 Google Antigravity 中的主要 AI 功能，是由前沿 LLM 驱动的多步推理系统，能够推理现有代码、调用包括浏览器在内的多种工具，并通过任务和产物等方式与用户沟通。智能体包含推理模型、工具、产物和知识四个核心组件。用户可通过智能体模式与设置、MCP、规则和工作流对其进行定制。页面还说明可以并行开启多个智能体会话，并可在 Agent Manager 中右键选择 Delete Conversation 或在编辑器 Agent 面板点击垃圾桶图标删除会话。

**保留理由**：给出 Antigravity 智能体的定义、四大核心组件和定制入口清单，并注明删除智能体会话的操作位置。

---

Agent（智能体）

适用于：IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

智能体是 Google Antigravity 中的主要 AI 功能。它是由前沿 LLM 驱动的多步推理系统，可以推理你现有的代码、使用多种工具（包括浏览器），并通过任务、产物等方式与你沟通。

## 核心组件

智能体包含以下核心组件：

*   推理模型
*   工具
*   产物
*   知识

## 自定义

你可以通过以下选项自定义智能体：

*   智能体模式和设置
*   MCP
*   规则和工作流

你可以开启多个智能体对话，包括并行开启。在 Agent Manager 中选择 **Right-click** > **Delete Conversation**，或在编辑器的 Agent 面板中点击垃圾桶图标，即可删除智能体对话。
