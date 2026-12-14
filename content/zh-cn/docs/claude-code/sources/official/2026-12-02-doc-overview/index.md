---
title: "概览"
linkTitle: "Claude Code 概览"
date: 2026-12-02
originalTitle: "Overview"
sourceUrl: "https://code.claude.com/docs/en/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [产品形态, 扩展机制, 多智能体]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Claude Code 是读取代码库、编辑文件、运行命令并接入开发工具的智能体式编程工具，可在终端、IDE、桌面应用和浏览器中使用。页面列出典型用途：写测试、修 lint、处理合并冲突、创建提交和 PR、通过 MCP 连接外部工具、用 CLAUDE.md、skills 和 hooks 定制、并行运行多个智能体，以及 `claude -p` 管道脚本化和 CI 自动化。定时任务分云端定时任务（原 routines）、桌面定时任务和 `/loop` 三种。各交付形态连接同一个底层引擎，因此仓库的 CLAUDE.md、设置和 MCP 服务器在各处通用，会话可通过 Remote Control、`--teleport`、`/desktop` 等在不同形态间迁移。

**保留理由**：给出 Claude Code 在终端、IDE、桌面、网页和 SDK 之间共用同一引擎的交付形态，以及定时任务、Remote Control、Slack 等协作入口的清单，是梳理产品形态的总览。

---

概览

> Claude Code 是一个 agentic 编程工具，能读取你的代码库、编辑文件、运行命令，并与你的开发工具集成。可在终端、IDE、桌面应用和浏览器中使用。

Claude Code 是一个由 AI 驱动的编程助手，帮你构建功能、修复 bug、自动化开发任务。它能理解你的整个代码库，并可跨多个文件和工具完成工作。

## 开始使用

Claude Code 运行在几种形态上：终端、IDE 扩展、桌面应用和 web。从下面的标签页中选择一种开始。大多数形态需要 [Claude 订阅](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=overview_pricing)或 [Anthropic Console](https://platform.claude.com/) 账号。终端 CLI、VS Code 和 JetBrains 还支持[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)。

> [tab] 终端
>
> 功能完整的 CLI，可直接在终端中使用 Claude Code。从命令行编辑文件、运行命令并管理整个项目。
>
> 要安装 Claude Code，打开终端并运行适合你系统的命令。如果你以前没用过终端，[终端指南](https://code.claude.com/docs/en/terminal-guide)展示了如何打开终端并粘贴命令。
>
> > [tab] 原生安装（推荐）
> >
> > **macOS、Linux、WSL：**
> >
> > ```bash
> > curl -fsSL https://claude.ai/install.sh | bash
> > ```
> >
> > 在 Windows 上，当你在 PowerShell 中时，提示符显示 `PS C:\`；在 CMD 中时显示 `C:\`（不带 `PS`）。
> >
> > **Windows PowerShell：**
> >
> > ```powershell
> > irm https://claude.ai/install.ps1 | iex
> > ```
> >
> > **Windows CMD：**
> >
> > ```batch
> > curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
> > ```
> >
> > 安装命令在下载 Claude Code 时不显示进度。安装程序完成后，打开一个新的终端窗口并运行 `claude --version`。正常工作的安装会打印版本号。如果你的 shell 提示找不到或无法识别 `claude`，说明安装目录还不在你的 PATH 中：见[修复 PATH](https://code.claude.com/docs/en/troubleshoot-install.md#command-not-found-claude-after-installation)。
> >
> > 如果你看到 `The token '&&' is not a valid statement separator`，说明你在 PowerShell 中，而不是 CMD。如果你看到 `'irm' is not recognized as an internal or external command`，说明你在 CMD 中，而不是 PowerShell。
> >
> > 如果安装命令失败并报 `syntax error near unexpected token '<'`、`403` 或任何其他错误，见[安装故障排查](https://code.claude.com/docs/en/troubleshoot-install.md#find-your-error)，把错误对应到修复方法，并了解其他安装方式。
> >
> > 在原生 Windows 上建议安装 [Git for Windows](https://git-scm.com/downloads/win)，以便 Claude Code 使用 Bash 工具。如果未安装 Git for Windows，Claude Code 会改用 PowerShell 作为 shell 工具。WSL 环境不需要 Git for Windows。
> >
> > > [!NOTE]
> > >
> > > 原生安装会在后台自动更新，让你保持最新版本。
>
> > [tab] Homebrew
> >
> > ```bash
> > brew install --cask claude-code
> > ```
> >
> > Homebrew 提供两个 cask。`claude-code` 跟踪稳定发布渠道，通常落后约一周，并会跳过有重大回归的版本。`claude-code@latest` 跟踪最新渠道，新版本一发布就会收到。
> >
> > > [!NOTE]
> > >
> > > Homebrew 安装不会自动更新。运行 `brew upgrade claude-code` 或 `brew upgrade claude-code@latest`（取决于你安装的 cask）来获取最新功能和安全修复。
>
> > [tab] WinGet
> >
> > ```powershell
> > winget install Anthropic.ClaudeCode
> > ```
> >
> > > [!NOTE]
> > >
> > > WinGet 安装不会自动更新。定期运行 `winget upgrade Anthropic.ClaudeCode` 来获取最新功能和安全修复。
>
> 你也可以在 Debian、Fedora、RHEL 和 Alpine 上用 [apt、dnf 或 apk](https://code.claude.com/docs/en/setup.md#install-with-linux-package-managers) 安装。
>
> 然后在任何项目中启动 Claude Code。把 `your-project` 替换为你机器上项目目录的路径：
>
> ```bash
> cd your-project
> claude
> ```
>
> Claude Code 会在首次使用时提示你登录。如果你已设置 `ANTHROPIC_API_KEY` 环境变量，并在 Claude Code 询问是否使用该密钥时批准，Claude Code 会跳过登录提示。[继续阅读快速开始 →](https://code.claude.com/docs/en/quickstart.md)
>
> > [!TIP]
> >
> > 安装选项、手动更新或卸载说明见[高级设置](https://code.claude.com/docs/en/setup.md)。如果遇到问题，访问[安装故障排查](https://code.claude.com/docs/en/troubleshoot-install.md)。

> [tab] VS Code
>
> VS Code 扩展直接在编辑器中提供行内 diff、@ 提及、计划审阅和对话历史。
>
> * [为 VS Code 安装](vscode:extension/anthropic.claude-code)
> * [为 Cursor 安装](cursor:extension/anthropic.claude-code)
>
> 或者在扩展视图（Mac 上 `Cmd+Shift+X`，Windows/Linux 上 `Ctrl+Shift+X`）中搜索「Claude Code」。安装后，打开命令面板（`Cmd+Shift+P` / `Ctrl+Shift+P`），输入「Claude Code」，选择 **Open in New Tab**。
>
> [开始使用 VS Code →](https://code.claude.com/docs/en/vs-code.md#get-started)

> [tab] 桌面应用
>
> 一个独立应用，可在 IDE 或终端之外运行 Claude Code。以可视方式审阅 diff、并排运行多个会话、安排周期性任务，并启动云会话。
>
> 下载并安装：
>
> * [macOS](https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect?utm_source=claude_code&utm_medium=docs)（Intel 和 Apple Silicon）
> * [Windows](https://claude.ai/api/desktop/win32/x64/setup/latest/redirect?utm_source=claude_code&utm_medium=docs)（x64）
> * [Windows ARM64](https://claude.ai/api/desktop/win32/arm64/setup/latest/redirect?utm_source=claude_code&utm_medium=docs)
> * 在 Ubuntu 或 Debian 上，该应用处于 beta 阶段，按 [Linux 安装说明](https://code.claude.com/docs/en/desktop-linux.md)用 apt 安装
>
> 安装后，启动 Claude、登录，点击 **Code** 标签页开始编码。该应用内置 Claude Code，因此无需单独安装 CLI。需要[付费订阅](https://claude.com/pricing?utm_source=claude_code&utm_medium=docs&utm_content=overview_desktop_pricing)。
>
> [进一步了解桌面应用 →](https://code.claude.com/docs/en/desktop-quickstart.md)

> [tab] Web
>
> 在浏览器中运行 Claude Code，无需本地设置。启动长时任务，完成后再回来查看；处理本地没有的仓库；或并行运行多个任务。对于较大规模的工作，创建一个[项目](https://code.claude.com/docs/en/claude-projects.md)，让 Claude 为你协调并行的会话。可在桌面浏览器和 [iOS 与 Android 版 Claude 应用](https://code.claude.com/docs/en/mobile.md)中使用。
>
> 在 [claude.ai/code](https://claude.ai/code) 开始编码。
>
> [开始使用 →](https://code.claude.com/docs/en/web-quickstart.md)

> [tab] JetBrains
>
> 一个用于 IntelliJ IDEA、PyCharm、WebStorm 和其他 JetBrains IDE 的插件，支持交互式 diff 查看和选区上下文共享。
>
> 从 JetBrains Marketplace 安装 [Claude Code 插件](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)，然后重启 IDE。该插件需要单独安装 Claude Code CLI；见 [JetBrains 设置步骤](https://code.claude.com/docs/en/jetbrains.md#installation)。
>
> [开始使用 JetBrains →](https://code.claude.com/docs/en/jetbrains.md)

## 你能做什么

以下是你使用 Claude Code 的一些方式：

> [accordion] 自动化那些你一直拖着的工作
>
> Claude Code 处理那些占用你一天的琐碎任务：为没有测试的代码编写测试、修复整个项目中的 lint 错误、解决合并冲突、更新依赖、撰写发布说明。
>
> ```bash
> claude "write tests for the auth module, run them, and fix any failures"
> ```

> [accordion] 构建功能并修复 bug
>
> 用平实的语言描述你想要什么。Claude Code 规划方法、跨多个文件编写代码，并验证它能工作。
>
> 对于 bug，粘贴错误消息或描述症状。Claude Code 在你的代码库中追踪问题、确定根因并实施修复。更多示例见[常见工作流](https://code.claude.com/docs/en/common-workflows.md)。

> [accordion] 创建提交和 pull request
>
> Claude Code 直接与 git 协作。它暂存改动、编写提交信息、创建分支，并开启 pull request。
>
> ```bash
> claude "commit my changes with a descriptive message"
> ```
>
> 在 CI 中，你可以用 [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) 或 [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md) 自动化代码评审和 issue 分诊。

> [accordion] 用 MCP 连接你的工具
>
> [模型上下文协议（Model Context Protocol，MCP）](https://code.claude.com/docs/en/mcp.md)是一个开放标准，用于把 AI 工具连接到外部数据源。借助 MCP，Claude Code 可以读取你在 Google Drive 中的设计文档、更新 Jira 中的工单、从 Slack 拉取数据，或使用你自己的自定义工具。[MCP 快速开始](https://code.claude.com/docs/en/mcp-quickstart.md)会端到端地连接你的第一个服务器。

> [accordion] 用说明、skills 和 hooks 定制
>
> [`CLAUDE.md`](https://code.claude.com/docs/en/memory) 是一个你添加到项目根目录的 Markdown 文件，Claude Code 在每个会话开始时读取它。用它来设定编码标准、架构决策、偏好库和评审清单。如果你的仓库已有供其他编程 agent 使用的 `AGENTS.md`，Claude Code [可以读取它](https://code.claude.com/docs/en/memory.md#agents-md)来代替 `CLAUDE.md`。Claude 还会在工作时构建[自动记忆（auto memory）](https://code.claude.com/docs/en/memory.md#auto-memory)，在会话之间保存心得，而无需你写任何东西。
>
> 创建 [skills](https://code.claude.com/docs/en/skills.md)，把团队可以共享的可重复工作流打包，例如 `/review-pr` 或 `/deploy-staging`。
>
> [Hooks](https://code.claude.com/docs/en/hooks.md) 让你在 Claude Code 操作前后运行 shell 命令，例如每次文件编辑后自动格式化，或在提交前运行 lint。

> [accordion] 并行运行 agent 并构建自定义 agent
>
> 生成[多个 Claude Code agent](https://code.claude.com/docs/en/sub-agents.md)，同时处理任务的不同部分。一个主导 agent 协调工作、分配子任务并合并结果。
>
> 要并行运行多个完整会话并在一块屏幕上观看它们，请使用[后台 agent](https://code.claude.com/docs/en/agent-view.md)。对于完全自定义的工作流，[Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 让你构建由 Claude Code 的工具和能力驱动的自己的 agent，并完全控制编排、工具访问和权限。

> [accordion] 用 CLI 管道、脚本化和自动化
>
> Claude Code 可组合，遵循 Unix 哲学。把日志通过管道传给它、在 CI 中运行它，或把它与其他工具串联：
>
> ```bash
> # Analyze recent log output
> tail -200 app.log | claude -p "Slack me if you see any anomalies"
>
> # Automate translations in CI
> claude -p "translate new strings into French and raise a PR for review"
>
> # Bulk operations across files
> git diff main --name-only | claude -p "review these changed files for security issues"
> ```
>
> 完整命令和标志集见 [CLI 参考](https://code.claude.com/docs/en/cli-reference.md)。

> [accordion] 安排周期性任务
>
> 按计划运行 Claude，以自动化重复的工作：早间 PR 评审、夜间 CI 失败分析、每周依赖审计，或在 PR 合并后同步文档。
>
> * [云端定时任务（cloud scheduled tasks）](https://code.claude.com/docs/en/routines.md)，原称 routines，在云端运行，因此即使你的电脑关机也会继续运行。它们还可以由 API 调用或 GitHub 事件触发。可以从 web、桌面应用创建，或在 CLI 中运行 `/schedule`。
> * [桌面定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)在你的机器上运行，可直接访问本地文件和工具
> * [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) 在 CLI 会话中重复一个 prompt，用于快速轮询

> [accordion] 随处工作
>
> 会话不与单一形态绑定。随着上下文变化，在它们之间移动工作：
>
> * 离开办公桌，用 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 从手机或任何浏览器继续工作
> * 从手机给 [Dispatch](https://code.claude.com/docs/en/desktop.md#sessions-from-dispatch) 发一条任务消息，并打开它创建的桌面会话
> * 在 [web](https://code.claude.com/docs/en/claude-code-on-the-web.md) 或 [Claude 移动应用](https://code.claude.com/docs/en/mobile.md)上启动长时任务，然后用 `claude --teleport` 把它拉到终端。Teleport 需要 claude.ai 订阅。
> * 运行 `/desktop` 在[桌面应用](https://code.claude.com/docs/en/desktop.md)中继续当前的终端会话，在那里可以可视地审阅 diff。`/desktop` 交接需要 claude.ai 订阅。适用于 macOS 和 x64 Windows。
> * 在 Team 和 Enterprise 方案上转发团队聊天中的任务：在 [Slack](https://claude.com/docs/claude-tag/overview) 中提及 `@Claude` 并附上 bug 报告，就能拿回一个 pull request

## 在各处使用 Claude Code

每种[形态（surface）](https://code.claude.com/docs/en/glossary.md#surface)都连接到同一个底层 Claude Code 引擎，因此你仓库的 CLAUDE.md 文件、设置和 MCP 服务器在所有这些形态中通用。

除上面的[终端](https://code.claude.com/docs/en/quickstart.md)、[VS Code](https://code.claude.com/docs/en/vs-code.md)、[JetBrains](https://code.claude.com/docs/en/jetbrains.md)、[桌面](https://code.claude.com/docs/en/desktop.md)和 [Web](https://code.claude.com/docs/en/claude-code-on-the-web.md)形态之外，Claude Code 还与 CI/CD、聊天和浏览器工作流集成：

| 我想做的事 | 最佳选项 |
| - | - |
| 从手机或其他设备继续本地会话 | [Remote Control](https://code.claude.com/docs/en/remote-control.md) |
| 把 Telegram、Discord、iMessage 或我自己的 webhook 中的事件推入会话 | [Channels](https://code.claude.com/docs/en/channels.md) |
| 在本地开始任务，在移动端继续 | [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud)，然后用 [Claude 移动应用](https://code.claude.com/docs/en/mobile.md) |
| 按周期计划运行 Claude | [云端定时任务](https://code.claude.com/docs/en/routines.md)或[桌面定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) |
| 自动化 PR 评审和 issue 分诊 | [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)或 [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md) |
| 对每个 PR 获得自动代码评审 | [GitHub Code Review](https://code.claude.com/docs/en/code-review.md) |
| 把 Slack 中的 bug 报告转成 pull request | [Claude Tag](https://claude.com/docs/claude-tag/overview)，在 Team 和 Enterprise 方案上 |
| 调试运行中的 web 应用 | [Chrome](https://code.claude.com/docs/en/chrome.md) |
| 为自己的工作流构建自定义 agent | [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) |

## 后续步骤

安装 Claude Code 之后，这些指南帮你更深入。

* [快速开始](https://code.claude.com/docs/en/quickstart.md)：走过你的第一个真实任务，从探索代码库到提交修复
* [存储说明和记忆](https://code.claude.com/docs/en/memory.md)：用 CLAUDE.md 文件和自动记忆给 Claude 持久说明
* [常见工作流](https://code.claude.com/docs/en/common-workflows.md)和[最佳实践](https://code.claude.com/docs/en/best-practices.md)：充分利用 Claude Code 的模式
* [Claude Academy](https://academy.claude.com/)：免费的自学课程，包括 [Claude Code 101](https://academy.claude.com/courses/claude-code-101) 和 [Claude Code in Action](https://academy.claude.com/courses/claude-code-in-action)
* [为每项任务准备的 harness](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code)：Claude Code 团队如何使用[动态工作流](https://code.claude.com/docs/en/workflows.md)一次编排许多子 agent
* [设置](https://code.claude.com/docs/en/settings.md)：为你的工作流定制 Claude Code
* [故障排查](https://code.claude.com/docs/en/troubleshooting.md)：常见问题的解决方案
* [code.claude.com](https://code.claude.com/)：演示、定价和产品详情
