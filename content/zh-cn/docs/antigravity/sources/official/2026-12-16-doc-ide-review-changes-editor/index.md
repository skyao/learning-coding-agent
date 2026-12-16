---
title: "在编辑器中审查更改"
linkTitle: "编辑器代码审查"
date: 2026-12-16
originalTitle: "Review changes in the editor"
sourceUrl: "https://antigravity.google/docs/ide/review-changes-editor/"
altUrls: ["https://antigravity.google/docs/ide/review-changes-editor.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：在 Antigravity IDE 中，agent 于对话里编辑文件时，改动会以行内方式显示在编辑器中，新增和修改的行高亮，每处改动上方有 Accept 和 Reject。按 Alt+Enter（macOS 为 Option+Enter）接受当前聚焦的更改，按 Alt+Shift+Enter（macOS 为 Option+Shift+Enter）拒绝。Agent side panel 的提示输入框上方栏会列出有未决更改的文件，并提供 Reject all 和 Accept all 按钮；点击某轮变更总结上的 Review 可跳到编辑器中查看该轮改动。还可以像对 artifacts 一样评论代码：选中行后按 Cmd+Alt+M（Windows/Linux 为 Ctrl+Alt+M）或点击 gutter 中的 +，输入评论并点击 Add Comment to Chat，评论会排到下一次提示中。页面注明这里介绍的是 Antigravity IDE，在 Antigravity App 或 Antigravity CLI 中审查 diff 和提交更改另见 Review changes。

**保留理由**：给出 Antigravity IDE 编辑器内接受或拒绝改动的快捷键、按文件批量操作入口和行级评论操作，并标明与 App、CLI 对应文档的分工。
