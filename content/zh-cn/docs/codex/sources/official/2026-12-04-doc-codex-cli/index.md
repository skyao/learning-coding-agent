---
title: "Codex 文档：Codex CLI"
linkTitle: "Codex CLI"
date: 2026-12-04
originalTitle: "Codex CLI"
sourceUrl: "https://learn.chatgpt.com/docs/codex/cli"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex CLI 让用户在终端里检查代码、修改并运行命令，并通过 `codex exec` 接入脚本与 CI。安装方式包括 macOS/Linux 与 Windows 的独立安装脚本、`npm install -g @openai/codex` 和 `brew install --cask codex`；首次运行 `codex` 后可选择 Sign in with ChatGPT 登录。页面列出的 CLI 功能有 `codex resume` 恢复会话、`codex --image` 传入图片、subagents、`codex --search` 实时网络搜索、`codex cloud` 移交云端任务、`codex mcp` 连接 MCP 服务器以及 `/permissions` 设置权限边界。建议在任务前后创建 Git checkpoint 以便回退。

**保留理由**：Codex CLI 形态的入口页，给出官方安装命令和 CLI 能力清单，说明 CLI 与云端、MCP、subagents 的关系。

---

Codex CLI

## 在终端中检查、编辑和运行代码

无需离开终端，即可检查代码、做出改动、运行命令并自动化可重复的工作。

### 从这里开始

- [安装 Codex](#getting-started)
- [CLI 参考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)

### 为什么使用 Codex CLI

- **针对本地仓库工作：** 让 Codex 检查文件、做出编辑，并运行你机器上已经安装的工具。
- **保持掌控：** 选择适合任务的模型、推理强度、权限和命令。
- **与脚本和 CI 组合：** 交互式使用 Codex，或在可重复的工作流和流水线中调用 codex exec。

## 开始使用

**开始使用 Codex CLI。**

安装 Codex，登录，然后从项目目录运行你的第一个任务。

### 1. 安装 Codex

从以下安装方式中选择一种：

#### macOS/Linux

用面向 macOS 和 Linux 的独立安装器安装 Codex CLI。

**安装：**

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

**更新：**

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

#### Windows

用面向 Windows 的独立安装器安装 Codex CLI。
请在新的 PowerShell 窗口中执行这些命令。

**安装：**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

**更新：**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

#### npm

你也可以用 npm 安装 Codex CLI。

**安装：**

```bash
npm install -g @openai/codex
```

**更新：**

```bash
npm install -g @openai/codex
```

#### Homebrew

你也可以用 Homebrew 安装 Codex CLI。

**安装：**

```bash
brew install --cask codex
```

**更新：**

```bash
brew upgrade --cask codex
```

### 2. 运行 Codex 并登录

打开一个项目目录并运行 `codex`。第一次运行 Codex 时，选择 **Sign in with ChatGPT** 或其他可用的登录方式。

[查看认证方式](https://learn.chatgpt.com/docs/auth)

### 3. 开始你的第一个任务

描述你想完成的事情。例如，让 Codex 解释这个项目、做一处聚焦的改动，或帮忙调试一个问题。

```text
Tell me about this project
```

在任务前后创建 Git 检查点（checkpoint），以便回退改动。见[最佳实践](https://learn.chatgpt.com/guides/best-practices)。

### 后续步骤

- [浏览 CLI 参考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- [配置 Codex](https://learn.chatgpt.com/docs/configuration?surface=cli)
- [用 codex exec 做自动化](https://learn.chatgpt.com/docs/non-interactive-mode)

## 看看 Codex CLI 能做什么

用一个聚焦的终端循环完成交互工作、自动化、评审和委派。

- [把编码循环留在终端里](https://learn.chatgpt.com/docs/developer-commands?surface=cli)：在仓库中启动 Codex，探索不熟悉的代码、规划改动、编辑文件并运行本地开发工具。引导当前轮次，随命令和 diff 出现时检查它们，并把后续工作保持在同一个会话中。
- [使用 skills 和插件](https://learn.chatgpt.com/docs/skills-and-plugins?surface=cli)：把可重复的指令打包成 skills，然后添加插件把 Codex 连接到团队的工具和数据，同时不离开 CLI。
- [在交付之前评审改动](https://learn.chatgpt.com/docs/code-review?surface=cli)：针对未提交的改动、某个提交或某个基线分支运行专门的评审。Codex 会报告按优先级排序的发现，而不修改你的工作树，让你可以在提交或开拉取请求之前处理风险。

## 围绕 Codex 构建终端工作流

了解可用于恢复会话、添加视觉与网页上下文、拆分复杂工作以及把 Codex 连接到你开发工具的 CLI 功能。

- [**回到已保存的对话**](https://learn.chatgpt.com/docs/developer-commands?surface=cli#codex-resume) — `codex resume`：重新打开当前仓库的最近对话，或在你需要回到更早的工作时跨本地对话搜索。
- [**把视觉上下文带入提示词**](https://learn.chatgpt.com/docs/image-inputs?surface=cli) — `codex --image`：随第一条提示词传入错误截图、架构图或设计参考，或把图片粘贴到交互式输入区。
- [**拆分更大的调查**](https://learn.chatgpt.com/docs/agent-configuration/subagents) — `subagents`：让 Codex 把聚焦的工作委派给专门化的智能体，然后把它们的发现带回主终端会话。
- [**搜索当前上下文**](https://learn.chatgpt.com/docs/web-search?surface=cli) — `codex --search`：当任务依赖当前版本、文档或外部行为时，把一次运行切换到实时网络搜索。搜索活动会一直显示在记录中。
- [**把工作移到 Codex 云端**](https://learn.chatgpt.com/docs/cloud#use-codex-cloud-from-the-cli) — `codex cloud`：浏览进行中和已完成的对话，把工作提交到已配置的环境，并从终端把结果应用到本地仓库。
- [**用 MCP 连接外部工具**](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) — `codex mcp`：添加本地或远程 MCP 服务器，需要时完成认证，并在 Codex 使用之前检查当前会话可用的工具。
- [**为每次运行设定边界**](https://learn.chatgpt.com/docs/agent-approvals-security) — `/permissions`：选择 Codex 何时可以不经询问就编辑文件或运行命令，并在继续之前查看当前沙箱和可写根目录。
- [**让 Codex 适配你的终端**](https://learn.chatgpt.com/docs/cli-customization) — `codex completion`：为你的 shell 生成补全，选择语法主题，并在由 VISUAL 或 EDITOR 配置的编辑器中打开较长的提示词。

## 在以下情况使用 Codex CLI…

- [你从终端工作](https://learn.chatgpt.com/docs/developer-commands?surface=cli)：在一个聚焦的循环中探索、编辑和运行仓库。
- [你需要脚本或 CI](https://learn.chatgpt.com/docs/non-interactive-mode)：在可重复的工作流中运行非交互式命令。
- [你想要本地代码评审](https://learn.chatgpt.com/docs/code-review?surface=cli)：在提交或开拉取请求之前检查改动。
- [你想把工作交给云端](https://learn.chatgpt.com/docs/cloud#use-codex-cloud-from-the-cli)：启动一个云端对话，稍后回到终端。
