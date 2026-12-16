---
title: "审阅 Artifacts"
linkTitle: "审阅 Artifacts"
date: 2026-12-16
originalTitle: "Reviewing artifacts"
sourceUrl: "https://antigravity.google/docs/cli/artifacts/"
altUrls: ["https://antigravity.google/docs/cli/artifacts.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Artifacts 是 agent 为完成任务并汇报进展生成的结构化交付物，包括 Markdown 实施计划、代码 diff、架构图和视觉媒体文件。CLI 在 TUI 中通过 Artifact Picker 和详情查看器两层界面审阅这些产出；agent 产出或修改文件时状态栏提示 `/artifact to review`，在输入框按 Ctrl + R 打开选择面板。选择面板支持 y/n 逐个批准或拒绝、Shift + A / Shift + R 批量处理、p 预览 12 行内容，媒体文件集中在可折叠的 Media 抽屉中用系统原生查看器打开。详情查看器支持行级评论、Mermaid 图在 Kitty 图形、ASCII 字符画和原始代码间切换，并按 Esc 保存审阅状态并提交回 agent 线程。

**保留理由**：给出 CLI artifact 审阅界面的完整按键表、选择面板与详情查看器的交互细节（行级评论、Mermaid 渲染模式、媒体抽屉），这些在通用 artifacts 文档中没有。
