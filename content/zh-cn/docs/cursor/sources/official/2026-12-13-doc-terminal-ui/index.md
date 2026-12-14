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
translation: 已翻译
collectedAt: 2026-12-13
tags: [产品形态, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：页面介绍 Grok Build 的终端界面：作为 `grok` 命令运行，可交互使用、在脚本里无头运行，也可经 Agent Client Protocol（ACP）嵌入其他应用。安装脚本把 `grok` 加入 `PATH`；首次启动走浏览器登录，SSH 用 `grok login --device-auth` 设备码，CI 用 `XAI_API_KEY`。`Shift+Tab` 循环切换模式，Plan 模式只改 Markdown 直到批准；无头模式为 `grok -p`，可加 `--output-format streaming-json`。运行要求 macOS 或 Linux（glibc 2.28 以上），Windows 需 PowerShell 或 WSL。

**保留理由**：这是终端产品线的入口页，交代了同一套 agent 的三种接入形态（交互、无头、ACP）、登录与密钥两种鉴权路径，以及模式切换与 Plan 只改 Markdown 这类约束，可作为对照桌面端的最小 harness 基线。

---

终端界面（Terminal UI）

**Grok Build TUI 以 `grok` 命令在你的终端中运行 Grok Build。** 可以交互使用，在脚本或 bot 中无头运行，或通过 Agent Client Protocol（ACP）在其他应用中使用。桌面应用见 [Agents Window](/build)。

* [安装](#install)
* [CLI 参考](/build/cli/reference)

## 安装

运行适合你的系统的命令。它会下载最新的稳定版，并把 `grok` 加入你的 `PATH`：

```bash
curl -fsSL https://x.ai/cli/unified/install.sh | bash
```

```powershell
irm https://x.ai/cli/unified/install.ps1 | iex
```

## 运行 Grok

在你的项目文件夹中启动 Grok：

```bash
cd your-project
grok
```

如果你的 shell 找不到 `grok`，打开一个新的终端。

首次启动时，Grok 会打开浏览器让你登录，之后会保持登录状态。如果没有浏览器，改用其他方式：

| 你在哪里工作 | 用什么登录 | 命令 |
| -------------------- | ------------ | ------- |
| 你自己的机器 | 浏览器 | `grok` |
| SSH 或远程机器 | 设备码 | `grok login --device-auth` |
| CI 和脚本 | API 密钥 | `export XAI_API_KEY="xai-..."` |

所有登录方式见[身份验证](/build/enterprise#authentication)。

## 问第一个问题

在提示符下，先用一个在任何仓库中都能用的问题开始：

```text
Explain this repo.
```

Grok 会读取它需要的文件，运行时逐步显示每一步，最后给出代码库的摘要作为回答。看到这个结果，就说明安装、登录和项目都正常。

然后用 `@` 指向一个文件：

```text
@src/main.rs Walk me through this file.
```

在会话中，`/usage` 显示你的额度用量。

## 功能

* [模式](/build/modes-and-commands)——Shift+Tab 循环切换模式；在 Plan 模式下，Grok 只编辑 Markdown，直到你批准。
* [Agent Dashboard](/build/features/dashboard)——会话按状态分组，提示可以直接用数字键就地回答。
* [Plugins 与 MCP](/build/features/skills-plugins-marketplaces)——用一条命令添加 MCP 服务器，其工具与内置工具并列。

深入阅读：[CLI 参考](/build/cli/reference) · [无头运行与脚本](/build/cli/headless-scripting) · [MCP 服务器](/build/features/mcp-servers) · [自定义模型](/build/settings/reference#modelid) · [企业部署](/build/enterprise) · [API 上的 Grok 4.7](/developers/grok-4-7#using-the-api) · [Grok Bot](/grok-bot/overview)

## 无头运行

无头模式非常适合脚本、自动化，或集成进其他应用：

```bash
grok -p "Explain this codebase"
grok -p "Explain the architecture" --output-format streaming-json
```

它的标志与输出格式见[无头运行与脚本](/build/cli/headless-scripting)。

## 更新

一条命令即可为交互式和无头两种用法更新 Grok：

```bash
grok update
```

想了解每个版本改了什么，读[变更日志](https://grok.com/product/build/changelog)。

## 要求

* macOS（Apple silicon 或 Intel）或 Linux（x86\_64 或 arm64），glibc 2.28 或更高版本。不支持 Alpine 和其他基于 musl 的发行版。在 Windows 上使用 PowerShell 或 WSL。
* 一个终端，以及一个用来运行 Grok 的项目文件夹。
* 一个用于登录的 SpaceXSI 账号，或一个 API 密钥。

## 浏览终端界面文档

**入门**

* [快速开始](/build/overview)
* [新功能](/build/whats-new)
* [变更日志](https://grok.com/product/build/changelog)

**日常使用**

* [模式与命令](/build/modes-and-commands)
* [键盘快捷键](/build/keyboard-shortcuts)
* [Plan 模式](/build/features/plan-mode)
* [会话](/build/features/sessions)
* [后台任务](/build/features/background-tasks)
* [Agent dashboard](/build/features/dashboard)
* [远程控制](/build/features/remote-control)

**Agents 与自动化**

* [Subagents](/build/features/subagents)
* [Agent 消息传递](/build/features/agent-messaging)
* [工作流（Workflows）](/build/features/workflows)
* [Worktrees](/build/features/worktrees)
* [云端发送（Cloud send）](/build/features/cloud-send)
* [无头运行与脚本](/build/cli/headless-scripting)

**自定义**

* [AGENTS.md](/build/features/project-rules)
* [Skills 与 plugins](/build/features/skills-plugins-marketplaces)
* [MCP 服务器](/build/features/mcp-servers)
* [Hooks](/build/features/hooks)
* [状态栏](/build/features/status-line)
* [主题](/build/features/theming)

**安全与企业**

* [权限](/build/features/permissions)
* [沙箱](/build/features/sandbox)
* [企业部署](/build/enterprise)
* [ZDR 视频存储](/build/settings/zdr-video-storage)

**参考**

* [设置](/build/settings)
* [设置参考](/build/settings/reference)
* [CLI 参考](/build/cli/reference)
* [终端支持](/build/cli/terminal-support)
