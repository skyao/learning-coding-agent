---
title: "终端工具与沙箱"
linkTitle: "终端工具"
date: 2026-12-16
originalTitle: "Terminal"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/tools/terminal"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 直接在终端中运行 shell 命令，Run Mode 决定命令何时运行、何时询问以及何时进入沙箱。沙箱在受限环境中运行终端命令，阻止未授权的文件访问和网络活动，平台要求、网络模式、环境变量和 `sandbox.json` 配置见 Run Modes > Sandboxing。某些 shell 主题（如 Powerlevel9k/Powerlevel10k）可能干扰内联终端输出，可在 shell 配置中使用 `CURSOR_AGENT` 环境变量检测 Grok Build 会话，从而跳过主题初始化或改用简单提示符。

**保留理由**：记录了终端命令的运行与沙箱机制，以及重提示符主题干扰输出时的排查配置。

---

终端

Grok Build 直接在你的终端中运行 shell 命令。你的 [Run Mode](https://docs.grok.com/build/agents-window/agent/security/run-modes) 控制命令何时运行、Grok Build 何时询问，以及终端命令何时进入沙箱。

## 沙箱

沙箱（sandbox）在受限环境中运行终端命令，阻止未授权的文件访问和网络活动。关于平台要求、网络模式、环境变量和 `sandbox.json` 配置，请阅读 [Run Modes > Sandboxing](https://docs.grok.com/build/agents-window/agent/security/run-modes#sandboxing)。

## 故障排查

> [!NOTE]
>
> 某些 shell 主题（例如 Powerlevel9k/Powerlevel10k）可能干扰内联终端输出。如果你的命令输出看起来被截断或格式错误，请在 Grok Build 运行时禁用该主题或改用更简单的提示符。

### 为 Grok Build 会话禁用重提示符

在你的 shell 配置中使用 `CURSOR_AGENT` 环境变量来检测 Grok Build 何时在运行，并跳过复杂的提示符/主题初始化。

```bash
# ~/.zshrc - disable Powerlevel10k when Grok Build runs
if [[ -n "$CURSOR_AGENT" ]]; then
  # Skip theme initialization for better compatibility
else
  [[ -r ~/.p10k.zsh ]] && source ~/.p10k.zsh
fi
```

```bash
# ~/.bashrc - fall back to a simple prompt in Grok Build sessions
if [[ -n "$CURSOR_AGENT" ]]; then
  PS1='\u@\h \W \$ '
fi
```

## 相关

* [终端帮助](https://docs.grok.com/build/agents-window/help/ai-features/terminal)
