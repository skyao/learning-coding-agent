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
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：介绍 Antigravity App、IDE 扩展和 Antigravity IDE 中的截图能力：browser subagent 可对可见页面或单个元素截图（例如检查页面渲染），可在提示中要求，也会在任务需要时自行截图。Antigravity App 内置浏览器工具栏的 Add screenshot to conversation（相机图标）可把当前页面快照直接附到提示中。在 App v2.30.0+ 的个人 Google 账号下，browser subagent 直接在内置浏览器中运行，无需外部浏览器配置；商业和企业账号（以及 Antigravity CLI）的 /browser 则连接开启了远程调试的 Google Chrome。截图本身不是 artifact，要评论需先让 agent 保存为 artifact，再在图片上拖选区域写评论，评论作为待发送评论随下一条消息或通过 Review 提交。

**保留理由**：说明浏览器子 agent 截图入口、个人与商业/企业账号运行路径差异，以及截图评论需先保存为 artifact 的流程，其他资料未覆盖。

---

截图

适用于：Antigravity App、IDE 扩展、Antigravity IDE

[浏览器子智能体（browser subagent）](https://antigravity.google/docs/browser)可以对可见页面或页面上的单个元素截图，例如检查页面渲染效果。在提示词中要求截图，或者当任务需要时子智能体也可以自行截图。你还可以点击 Antigravity App 内置浏览器工具栏中的 **Add screenshot to conversation**（相机图标），把正在查看的页面快照直接附加到提示词。

在 Antigravity App（`v2.30.0+`，个人 Google 账号）中，用自然语言提出要求，或输入 [`/browser`](https://antigravity.google/docs/commands/browser) 后跟任务——子智能体直接在内置浏览器中运行，无需外部浏览器配置。在商业和企业账号（以及 Antigravity CLI）中，`/browser` 会连接到启用了远程调试的 Google Chrome；参见[设置 Chrome](https://antigravity.google/docs/commands/browser#set-up-chrome)。

在对话中，子智能体出现在一行中，显示 **Starting** 或 **Started**，后面是智能体给它起的名字，例如「Web Browser Automation Agent」。点击该名称，或点击对话概览的 **Subagents** 区域中的子智能体，即可在侧面板中打开其对话。每张截图都是一个步骤，带有对该子智能体截取内容的简短摘要。展开该步骤可查看工具的参数、结果以及截图缩略图。

![侧面板中打开的浏览器子智能体对话，步骤 "Executed take screenshot of hero image in view" 已展开，显示其结果 "Took a screenshot of the current page's viewport."，以及 antigravity.google 上 Gemini 4 Argon 博客文章及其主视觉图的缩略图](images/img-01-1709aa.png)

截图本身不是产物。要对截图评论，请让智能体将其保存到对话的产物中，然后从智能体的回复中打开图片。拖动选择图片的一个区域，输入评论，然后点击 **Add Comment**。评论不会立即发送：它们作为待发送评论保留，并随你的下一条消息发送，或在你从产物标题栏的 **Review** 按钮提交时发送。

![作为图片产物打开的 antigravity.google 上 Gemini 4 Argon 博客文章截图，文章主视觉图上选中了一个区域，下方评论框写着 "Make this image wider so the wordmark stands out."，带有 Cancel 和 Add Comment 按钮](images/img-02-7e81ad.png)
