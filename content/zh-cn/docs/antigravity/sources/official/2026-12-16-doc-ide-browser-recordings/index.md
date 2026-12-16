---
title: "浏览器操作录制"
linkTitle: "浏览器录制"
date: 2026-12-16
originalTitle: "Browser recordings"
sourceUrl: "https://antigravity.google/docs/ide/browser-recordings/"
altUrls: ["https://antigravity.google/docs/ide/browser-recordings.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：在 Antigravity IDE（v2.6.0+）中，浏览器子 agent 在 Antigravity 面板输入 /browser 时启动，通过 Chrome DevTools MCP 服务器（npx）驱动本地 Google Chrome，因此 PATH 中需有 Node.js，且 Chrome 需在开启远程调试的情况下运行。当子 agent 对页面执行点击、输入或填写表单等交互时，IDE 可能把这些操作录制成 WebM 视频，但录制并不保证发生，仅打开页面或截图的会话不会产生录制。产生录制时，子 agent 结束后会保存为 artifacts 中的 recording.webm，并通知用户。

**保留理由**：记录 /browser 录制为 WebM 的触发条件、不保证录制的例外和输出文件位置。

---

浏览器录制

适用于：IDE 扩展、Antigravity IDE

在 Antigravity IDE（`v2.6.0+`）中，当你在 Antigravity 面板中输入 [`/browser`](https://antigravity.google/docs/commands/browser) 时，浏览器子智能体（browser subagent）会运行。它通过 Chrome DevTools MCP 服务器（`npx`）驱动你自己的 Google Chrome，因此 Node.js 必须位于你的 `PATH` 中，且 Chrome 必须已在本地运行并开启远程调试。设置步骤请参见[设置 Chrome](https://antigravity.google/docs/commands/browser#set-up-chrome)。

当子智能体与页面交互时（例如点击、输入或填写表单），Antigravity IDE 可以将这些操作录制为 WebM 视频。录制并不保证：仅打开页面或截图的会话不会产生录制，与页面交互的会话也可能不会产生录制。

当产生录制时，它会在子智能体结束后保存为子智能体 artifact 中的 `recording.webm`，并且智能体会告知你它已可用。
