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
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok 使用终端转义序列绘制颜色、剪贴板、鼠标和全屏界面，运行 `/terminal-setup` 可查看检测结果、当前生效的剪贴板路径以及问题修复。颜色异常时可设置 `COLORTERM=truecolor`，在 tmux 中还需启用 24 位 RGB 并配置相关选项。剪贴板方面 Grok 会写入系统剪贴板、tmux 粘贴缓冲并发出 OSC 52，iTerm2 需开启对应设置，Apple Terminal 完全忽略 OSC 52，需用实验性的 `grok wrap ssh user@host` 等包装命令。键盘和弦问题涉及 WezTerm 的 `enable_kitty_keyboard = true`、VS Code 系列终端无法区分 `Shift+Enter` 与 `Enter`、以及 Zellij 0.41+ 的 "Unlock-First (non-colliding)" 预设；全屏与鼠标问题则给出 `alt_screen = "always"`、`--no-alt-screen` 等配置。

**保留理由**：记录了不同终端、复用器和 SSH 场景下的颜色、剪贴板、按键与全屏/鼠标兼容性边界及对应配置。

---

终端支持

Grok 使用终端转义序列绘制界面，包括颜色、剪贴板、鼠标和全屏控制，而某些终端、复用器和 SSH 会话对这些序列的处理方式不同。在 Grok 中运行 `/terminal-setup` 可以查看检测到了什么、哪些剪贴板路径处于启用状态，以及任何问题及其修复方法。

## 颜色显示不对

在你的 shell 配置中设置 `COLORTERM=truecolor`。在 tmux 中，还要启用 24 位 RGB：

```text
# ~/.tmux.conf
set -g default-terminal "tmux-256color"
set -as terminal-features ",*:RGB"
set -g set-clipboard on
set -g allow-passthrough on
```

最后两行还会修复剪贴板与通知透传；用 `tmux source-file ~/.tmux.conf` 重新加载配置。

## 复制没有进入剪贴板

Grok 会写入原生 OS 剪贴板、在 tmux 内写入 tmux 粘贴缓冲区，并为远程场景（SSH、容器、Linux）发出 OSC 52。两个常见阻碍：

* iTerm2 在你启用 Settings → General → Selection → "Applications in terminal may access clipboard" 之前会忽略 OSC 52。
* Apple Terminal 完全忽略 OSC 52，因此通过 SSH 复制无法到达你的本地剪贴板。改用包装远程命令的方式：`grok wrap ssh user@host` 在本地 PTY 中运行它，拦截 OSC 52 并写入你的剪贴板。`grok wrap docker exec ...` 和 `grok wrap kubectl exec ...` 同样适用。`grok wrap` 是实验性功能。

## 键盘和弦不起作用

* WezTerm：把 `config.enable_kitty_keyboard = true` 加到 `wezterm.lua` 中，然后重启；这会修复 `Ctrl+Enter`（立即发送）和 `Shift+Enter`（换行）。
* VS Code、Grok Build 编辑器、Windsurf 和 Zed 中的终端无法区分 `Shift+Enter` 与 `Enter`；换行请用 `Alt+Enter`。通过 SSH 使用 VS Code 时同样如此。
* Zellij 会拦截许多 Ctrl 和弦。在 Zellij 0.41+ 上，切换到 "Unlock-First (non-colliding)" 预设（`Ctrl+O` → `c` → Change Mode Behavior），然后需要时用 `Ctrl+G` 临时解锁 Zellij。
* Apple Terminal 缺少 Kitty 键盘协议，因此无法把 `Ctrl+Enter` 或 `Ctrl+I` 作为不同的按键发送。其立即发送和弦见[终端差异](https://docs.grok.com/build/keyboard-shortcuts#terminal-differences)。

## 没有全屏，或鼠标滚动停止

Grok 在 Zellij 和 tmux 控制模式（`tmux -CC`）下有意以内联方式运行；可在 `~/.grok/pager.toml` 的 `[terminal]` 下用 `alt_screen = "always"` 强制全屏，或用 `--no-alt-screen` 在任何地方禁用全屏。

如果你的终端原生滚动条接管了滚动，说明鼠标报告已关闭：Apple Terminal 在 View → Allow Mouse Reporting（`Cmd+R`）下重新启用它；iTerm2 在 Settings → Profiles → Terminal → "Enable mouse reporting" 下重新启用。

仍然卡住？运行 `/feedback`。
