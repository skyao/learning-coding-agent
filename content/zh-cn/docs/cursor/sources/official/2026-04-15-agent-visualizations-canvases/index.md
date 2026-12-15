---
title: "在 Canvas 中与 Agent 生成的可视化交互"
linkTitle: "Canvas 交互式可视化"
date: 2026-04-15
originalTitle: "Interact with agent-created visualizations in canvases"
sourceUrl: "https://cursor.com/blog/canvas"
author: "Alex Vandak Maloney"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 产品形态, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 现可用 canvas 以可视化方式呈现信息，agent 通过基于 React 的 UI 库和 tables、boxes、diagrams、charts 等第一方组件生成仪表盘及带交互逻辑的界面。canvas 可用于 PR 审阅（对 diff 分组排序、展示伪代码）、学习新库或管理其他 agent；在 Agents Window 中 canvas 是与终端、浏览器和源码管理并列的持久产物。用户可用 skill 教 agent 生成特定类型的 canvas，例如 Docs Canvas skill 生成仓库的交互式架构图。Cursor 内部用它把 Datadog、Databricks、Sentry MCP 数据与本地调试文件合并成单张图表，以及通过 skill 读取 eval 的 rollout、聚类失败模式并生成分析 canvas。该功能在 Cursor 3.1 中可用。

**保留理由**：说明 canvas 的组件化生成机制、skill 扩展方式，以及在 Agents Window 中的产物定位和内部 eval/PR 审阅用例。

---
