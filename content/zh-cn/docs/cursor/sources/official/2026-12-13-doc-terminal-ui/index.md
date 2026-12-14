---
title: "Grok Build 终端界面（TUI）"
linkTitle: "终端界面 TUI"
date: 2026-12-13
originalTitle: "Terminal UI"
sourceUrl: "https://docs.grok.com/build/overview"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [产品形态, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：页面介绍 Grok Build 的终端界面：作为 `grok` 命令运行，可交互使用、在脚本里无头运行，也可经 Agent Client Protocol（ACP）嵌入其他应用。安装脚本把 `grok` 加入 `PATH`；首次启动走浏览器登录，SSH 用 `grok login --device-auth` 设备码，CI 用 `XAI_API_KEY`。`Shift+Tab` 循环切换模式，Plan 模式只改 Markdown 直到批准；无头模式为 `grok -p`，可加 `--output-format streaming-json`。运行要求 macOS 或 Linux（glibc 2.28 以上），Windows 需 PowerShell 或 WSL。

**保留理由**：这是终端产品线的入口页，交代了同一套 agent 的三种接入形态（交互、无头、ACP）、登录与密钥两种鉴权路径，以及模式切换与 Plan 只改 Markdown 这类约束，可作为对照桌面端的最小 harness 基线。
