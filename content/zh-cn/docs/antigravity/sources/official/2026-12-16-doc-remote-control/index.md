---
title: "远程控制（Remote Control）"
linkTitle: "远程控制"
date: 2026-12-16
originalTitle: "Remote Control"
sourceUrl: "https://antigravity.google/docs/remote-control/"
altUrls: ["https://antigravity.google/docs/remote-control.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity Remote Control：用户可通过任意网页浏览器安全连接并操作本机上的 Antigravity 桌面会话和 CLI 实例。该功能面向个人 Google 账号、Gemini Team plans 以及由管理员启用的 Google Workspace 按量计费账号，不适用于 Google Cloud 上的 Gemini Enterprise 账号。桌面端在 Settings > Application 开启 Enable Remote Control 后从 antigravity.google.com 控制；CLI 提供交互式模式（`/remote-control` 或 `agy --remote-control`，随终端会话结束而断开）和常驻无头守护进程（`agy remote-control start/status/stop`，用 `--name` 或 `cliRemoteControlHostname` 命名）。文中包含两类模式的对比表和 Linux、macOS、Windows 上的守护进程行为与日志排查方法。

**保留理由**：详细对比交互式与无头守护进程两种远程模式的生命周期和适用场景，并给出各平台服务注册、命名配置和排错日志位置。
