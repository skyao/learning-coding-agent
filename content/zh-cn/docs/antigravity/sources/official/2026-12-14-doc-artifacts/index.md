---
title: "产物（Artifacts）"
linkTitle: "产物（Artifacts）"
date: 2026-12-14
originalTitle: "Artifacts"
sourceUrl: "https://antigravity.google/docs/artifacts/"
altUrls: ["https://antigravity.google/docs/artifacts.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：产物是智能体为完成任务并向用户传达进展与思路而创建的结构化交付物，包括实现计划等 Markdown 计划、代码 diff、架构图、图片和浏览器录制，用于在更长任务的里程碑处异步审阅。产物主要在智能体的 Planning mode 中生成，App 与 CLI 均可访问。App 侧边栏可查看交互式计划、视觉 diff、PDF、音视频与浏览器录制（流式文件单个上限 200 MB），支持将 Markdown 产物导出为 PDF、使用 /generative_ui 生成交互式 HTML 组件，以及从磁盘刷新内容。CLI 中运行 /artifacts 打开键盘驱动的浏览面板，状态栏在智能体生成或修改需批准文件时通知，查看 Markdown 时按 t 打开标题大纲，并可在支持 Kitty 图形协议的终端中显示内联 Mermaid 图。产物工作流还支持内联反馈以在修改本地文件前引导智能体。

**保留理由**：说明产物的类型、生成时机与跨 App/CLI 的查看操作，补充了 200 MB 流式文件上限、PDF 导出、/generative_ui、Mermaid 终端渲染等已收资料未列出的细节。

---
