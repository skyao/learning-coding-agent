---
title: "任务组（Task groups）"
linkTitle: "任务组"
date: 2026-12-15
originalTitle: "Task groups"
sourceUrl: "https://antigravity.google/docs/tools/"
altUrls: ["https://antigravity.google/docs/tools.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：页面说明 Antigravity IDE 中规划模式（planning mode）下的任务组机制：agent 将大型复杂任务拆成较小的子任务，并可在同一时间处理大型任务的多个部分。任务组顶部显示总体目标与本次工作的变更摘要，编辑文件区域可点击文件标签查看当前状态；子任务默认折叠，可展开查看 agent 的具体步骤。末尾另有待处理步骤区，集中展示需要审批的浏览器设置或终端命令等步骤。

**保留理由**：补充了 Antigravity IDE 规划模式下任务组的界面结构与交互细节（目标摘要、子任务折叠、待处理步骤集中审批），是其他资料页未覆盖的 IDE 专属机制。

---

任务组

适用于：Antigravity IDE

当 agent 处于规划模式（planning mode）时，它通过任务组（task groups）处理大型复杂任务，把问题分解成更小、更易处理的工作单元。agent 常常同时处理一个大型任务的多个部分，任务区段会把这些更改呈现给你。以下各节描述一个示例任务组。

## 概述

任务组的顶部组件指定任务的总体目标，并总结此工作单元内所做的更改。已编辑文件区段让你快速审查更改：点击文件胶囊（file pill）查看已更改文件的当前状态。

![展开的任务组](images/img-01-192272.png)

## 子任务与进度更新

在任务组内，agent 识别出将必要更改模块化的子任务，你可以在这些进度更新区段中查看 agent 所做的所有工作。默认情况下，每个子任务的详细信息处于折叠状态，但你可以使用切换按钮展开 agent 采取的确切步骤。

![点击文件胶囊后的任务组](images/img-02-072f64.png)

## 待处理步骤

有时，进度更新包含待处理步骤，例如需要审批的浏览器设置或终端命令。agent 不会要求你展开所有更新，而是在任务组末尾提供一个专门的区段，让你审查这些待处理步骤。

![含待处理步骤的任务组](images/img-03-61ec48.png)
