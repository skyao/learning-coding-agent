---
title: "截图"
linkTitle: "截图"
date: 2026-12-15
originalTitle: "Screenshots"
sourceUrl: "https://antigravity.google/docs/screenshots/"
altUrls: ["https://antigravity.google/docs/screenshots.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：介绍 Antigravity App、IDE 扩展和 Antigravity IDE 中的截图能力：browser subagent 可对可见页面或单个元素截图（例如检查页面渲染），可在提示中要求，也会在任务需要时自行截图。Antigravity App 内置浏览器工具栏的 Add screenshot to conversation（相机图标）可把当前页面快照直接附到提示中。在 App v2.30.0+ 的个人 Google 账号下，browser subagent 直接在内置浏览器中运行，无需外部浏览器配置；商业和企业账号（以及 Antigravity CLI）的 /browser 则连接开启了远程调试的 Google Chrome。截图本身不是 artifact，要评论需先让 agent 保存为 artifact，再在图片上拖选区域写评论，评论作为待发送评论随下一条消息或通过 Review 提交。

**保留理由**：说明浏览器子 agent 截图入口、个人与商业/企业账号运行路径差异，以及截图评论需先保存为 artifact 的流程，其他资料未覆盖。
