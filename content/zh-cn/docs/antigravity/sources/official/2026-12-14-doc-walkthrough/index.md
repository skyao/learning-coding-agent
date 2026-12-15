---
title: "走查（Walkthrough）"
linkTitle: "走查报告"
date: 2026-12-14
originalTitle: "Walkthrough"
sourceUrl: "https://antigravity.google/docs/walkthrough/"
altUrls: ["https://antigravity.google/docs/walkthrough.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：走查是智能体在完成并验证任务后写出的 Markdown 产物 `walkthrough.md`，概述改动、已检查内容和验证结果。通常覆盖摘要、按文件或功能分组的改动（带可点击文件与行范围链接）、测试内容和验证结果四个领域，布局与标题不固定。智能体在任务完成后创建它，后续相关编辑会更新同一文件；在 Antigravity App 中可从对话里的 Walkthrough 卡片或 Overview 面板打开，CLI 中运行 `/artifact` 或按 Ctrl + R 打开。与实施计划不同，走查不构成阻塞式审核关卡，可通过内联评论或 `.agents/rules/` 下的工作区规则要求补充证据。

**保留理由**：给出走查产物 `walkthrough.md` 的四类内容结构、创建与更新时机、CLI 入口，以及它与实施计划在是否阻塞执行上的区别和用工作区规则约束证据的具体做法。

---
