---
title: "浏览器命令（/browser）"
linkTitle: "浏览器命令 /browser"
date: 2026-12-16
originalTitle: "Browser command (/browser)"
sourceUrl: "https://antigravity.google/docs/commands/browser/"
altUrls: ["https://antigravity.google/docs/commands/browser.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：`/browser` 把网页任务交给独立的 `browser` 子 agent，在隔离的上下文窗口中打开页面、操作应用、检查控制台与网络活动、截图并验证修复。该命令支持 Antigravity App、Antigravity CLI、IDE 扩展和 Antigravity IDE；个人 Google 账号的 App（`v2.30.0+`）使用内置侧边栏浏览器，CLI、IDE（`v2.6.0+`）及商业/企业账号改用 Chrome DevTools MCP 控制本机 Chrome（`v144+`），需先在 `chrome://inspect/#remote-debugging` 开启远程调试并在 60 秒内允许连接。通过 Chrome DevTools MCP 时可使用性能 trace、Lighthouse 审计、堆快照、设备与网络限速、`evaluate_script` 和可选的会话录制（CLI `v1.5.9+` 为 MP4）。使用 Gemini Enterprise 许可登录时浏览器访问默认关闭，需管理员在 Google Cloud 控制台开启 **Browser access**。App 的 **Settings > Browser** 下可设置 Browser Actuation Rules 和 **Browser Javascript Execution Policy**（默认 Request Review）。

**保留理由**：对比了 App 内置浏览器与 Chrome DevTools MCP 两种引擎的版本要求、能力差异、Chrome 远程调试步骤和浏览器权限策略设置，是 `/browser` 的完整运行条件说明。
