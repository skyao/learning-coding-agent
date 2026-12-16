---
title: "自托管 worker 的 computer use 与桌面共享"
linkTitle: "computer use 配置"
date: 2026-12-16
originalTitle: "Computer use and desktop sharing"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：自托管 worker 可通过 `--computer-use` 启用 computer use，让 agent 点击、输入、截图并操作 UI，安装 Chrome 或 Chromium 时可驱动浏览器，支持 macOS、Linux 和 x64 Windows，适用于 My Machines 与 pools；`--share-desktop` 则让授权查看者观看或控制桌面。两项功能都是显式开启，服务端不会启用；macOS 使用 Cursor Computer Use 辅助应用并需授予 Accessibility 和 Screen Recording，Linux 使用 X11 显示并默认在无头机器上启动 TigerVNC/Xfce 托管桌面，Windows 需要 Windows 10 版本 2004 或更高、Windows 11、Windows Server 2022 或更高以及 `cursor-agent` 版本 `2026.12.04` 或更高。桌面共享在 Linux 默认 `view_and_control`，在 macOS 默认 `view`，像素仅通过 worker 既有的出站连接传输，不开放入站端口。Windows 上 computer use 不驱动锁屏、UAC 提示或管理员窗口，同一时间只运行一个桌面任务，且不支持桌面共享、`--display` 和屏幕录制。

**保留理由**：记录了自托管桌面控制与共享的启用标志、跨平台权限要求、显示选择、Windows 版本门槛与限制。
