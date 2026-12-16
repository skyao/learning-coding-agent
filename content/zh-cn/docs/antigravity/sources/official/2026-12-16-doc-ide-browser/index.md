---
title: "IDE 浏览器概览"
linkTitle: "IDE 浏览器"
date: 2026-12-16
originalTitle: "IDE browser overview"
sourceUrl: "https://antigravity.google/docs/ide/browser/"
altUrls: ["https://antigravity.google/docs/ide/browser.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：在 Antigravity IDE（v2.6.0+）和 Google Antigravity VS Code 扩展（v1.9.0+）中，agent 可通过 /browser 打开、读取并操作本地 Google Chrome，用于测试本地开发站点、阅读文档和验证视觉改动。该功能把任务委派给 browser 子代理，由它通过 Antigravity IDE 用 npx 启动的 Chrome DevTools MCP server 驱动 Chrome：需要在 PATH 中有 npx（安装 Node.js）、在同一台机器上运行 Chrome 144 或更高版本并在 chrome://inspect/#remote-debugging 开启远程调试，运行后在 Chrome 弹窗出现时于 60 秒内点击 Allow。由于 MCP server 与工作区 agent 进程同机运行，仅本地工作区可用，在 Remote-SSH、Dev Containers 或云端工作站会话中远程 agent host 无法连接本地 Chrome。连接后可导航页面、点击与填写表单、检查控制台消息和网络请求、运行性能追踪和 Lighthouse 审计、截图以及可选录制 WebM 交互视频，但共享单个 Chrome 连接和活动配置文件，一次只能运行一个浏览器会话；设置中提供 Enable Browser Tools 开关、Browser Javascript Execution Policy（Request Review 默认、Always Proceed 或 Disabled）以及 Browser Actuation Rules 对打开 URL 与下载文件的站点允许/拒绝配置。Antigravity App 在 v2.30.0+ 的个人 Google 账号下另有内置侧栏浏览器、自然语言自动调用等零配置自动化，IDE 不包含内置浏览器。

**保留理由**：说明 IDE 与扩展中 /browser 的版本要求、本地 Chrome 准备步骤、仅本地工作区限制、子代理能力和三项浏览器设置，并区分其与 Antigravity App 内置浏览器的差异。
