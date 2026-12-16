---
title: "Chrome 配置文件"
linkTitle: "Chrome 配置文件"
date: 2026-12-16
originalTitle: "Chrome profile"
sourceUrl: "https://antigravity.google/docs/ide/separate-chrome-profile/"
altUrls: ["https://antigravity.google/docs/ide/separate-chrome-profile.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：说明浏览器子 agent 在不同运行位置使用的浏览器配置文件差异。Antigravity App 内置浏览器（个人 Google 账号，`v2.30.0+`）在侧边栏内运行，并为每个 Antigravity 账号维护独立持久的 cookie 配置文件；而通过 `/browser` 连接 Google Chrome 的模式（Antigravity IDE、Antigravity CLI 以及 App 中的 business/enterprise 账号）不创建单独配置文件，而是通过 Chrome 远程调试连接本机已运行的 Chrome，因此共享日常浏览的 cookie 和登录状态。连接步骤要求打开 Chrome 144 或更高版本，在 `chrome://inspect/#remote-debugging` 开启远程调试，并在 60 秒内点击允许，浏览器须与工作区在同一台本机。App 的浏览历史可在 Settings > Browser 中清除，Antigravity IDE 没有内置浏览器。

**保留理由**：交代两种浏览器后端的 cookie 隔离差异、Chrome 远程调试的开启步骤和版本要求，以及共享登录态带来的站点授权范围问题。
