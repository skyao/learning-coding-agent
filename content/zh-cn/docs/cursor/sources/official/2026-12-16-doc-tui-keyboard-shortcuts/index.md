---
title: "终端 UI 键盘快捷键"
linkTitle: "TUI 键盘快捷键"
date: 2026-12-16
originalTitle: "Terminal UI keyboard shortcuts"
sourceUrl: "https://docs.grok.com/build/keyboard-shortcuts"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在 TUI 中按 `Ctrl+.`（在 Windows 以及不支持 Kitty 键盘协议的终端中为 `Ctrl+X`）可打开快捷键列表。文档列出发送提示、在提示与滚动区之间切换焦点、取消当前轮次、按 `Shift+Tab` 循环切换模式（Agent / Plan / Ask / Auto when available / Always-approve）等基础按键。回合运行期间 `Enter` 将提示加入队列，若在 `config.toml` 的 `[ui]` 或 `/settings` 中把 `follow_up_behavior` 设为 `steer`（默认是 `queue`），提示会在下一个工具或模型步骤被接管；`Ctrl+Enter` 或 `Ctrl+I` 表示立即发送。文档还涵盖滚动区、面板、会话与提示队列的按键，并说明 VS Code 系列终端、Apple Terminal 和 WezTerm 的按键差异。

**保留理由**：记录了 TUI 各区域的默认按键、回合运行中的队列与立即发送机制，以及不同终端下的按键映射差异。
