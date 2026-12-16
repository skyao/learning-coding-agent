---
title: "终端支持与兼容性排查"
linkTitle: "终端支持排查"
date: 2026-12-16
originalTitle: "Terminal support"
sourceUrl: "https://docs.grok.com/build/cli/terminal-support"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok 使用终端转义序列绘制颜色、剪贴板、鼠标和全屏界面，运行 `/terminal-setup` 可查看检测结果、当前生效的剪贴板路径以及问题修复。颜色异常时可设置 `COLORTERM=truecolor`，在 tmux 中还需启用 24 位 RGB 并配置相关选项。剪贴板方面 Grok 会写入系统剪贴板、tmux 粘贴缓冲并发出 OSC 52，iTerm2 需开启对应设置，Apple Terminal 完全忽略 OSC 52，需用实验性的 `grok wrap ssh user@host` 等包装命令。键盘和弦问题涉及 WezTerm 的 `enable_kitty_keyboard = true`、VS Code 系列终端无法区分 `Shift+Enter` 与 `Enter`、以及 Zellij 0.41+ 的 "Unlock-First (non-colliding)" 预设；全屏与鼠标问题则给出 `alt_screen = "always"`、`--no-alt-screen` 等配置。

**保留理由**：记录了不同终端、复用器和 SSH 场景下的颜色、剪贴板、按键与全屏/鼠标兼容性边界及对应配置。
