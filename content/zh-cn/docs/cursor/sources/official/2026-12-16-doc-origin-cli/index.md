---
title: "安装 Origin CLI"
linkTitle: "安装 Origin CLI"
date: 2026-12-16
originalTitle: "Install the CLI"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/cli"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin CLI 的命令是 `origin`，与 Grok Build TUI 的 `grok` 分开；macOS、Linux 和 Windows WSL 可用 `curl -fsSL https://downloads.cursor.com/origin/install.sh | sh` 安装，二进制位于 `~/.local/bin/origin`，原生 Windows 在 PowerShell 用 `irm https://downloads.cursor.com/origin/install.ps1 | iex` 安装到 `%LOCALAPPDATA%\cursor\bin` 并加入用户 PATH。执行 `origin auth login` 登录后还会设置 git credential helper，使对 Origin 远程的 `git push` 和 `git pull` 无需额外配置。CLI 可创建和删除仓库：`origin repo create` 不带斜杠时创建在账户命名空间下，`origin repo delete` 总是接受 `org/name`。`origin agent setup` 会安装 skill，让其他编码智能体读取为其已安装版本编写的 `origin agent prompt` 使用指南；`origin update` 用于升级到当前版本。

**保留理由**：记录 Origin CLI 在各平台的安装路径、登录与 git 凭据配置、仓库管理命令和面向编码智能体的 skill 安装方式。
