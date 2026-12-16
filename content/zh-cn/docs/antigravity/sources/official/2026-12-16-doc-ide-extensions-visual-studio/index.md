---
title: "Visual Studio 扩展"
linkTitle: "Visual Studio 扩展"
date: 2026-12-16
originalTitle: "Visual Studio"
sourceUrl: "https://antigravity.google/docs/ide/extensions/visual-studio/"
altUrls: ["https://antigravity.google/docs/ide/extensions/visual-studio.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity for Visual Studio 扩展面向 Windows 与 .NET 开发者，支持复杂企业解决方案和多项目 MSBuild 架构。前置条件为 Windows 10 或 11 上的 Visual Studio 2022（17.14 或更高）或 Visual Studio 2026，以及有效的 Google 账号（含 Antigravity 免费套餐）或 Gemini Enterprise 权限。扩展提供可停靠的 Antigravity 工具窗口和设置窗口，以当前解决方案或打开文件夹作为 agent 工作区，并在切换解决方案时同步。它用 Visual Studio 原生 diff 查看器内联或并排显示改动，支持 Accept All 和 Reject All，还展示父 agent 与子 agent（含内建 `research`、`self` 及自定义子 agent，子 agent 可选 `inherit`、`branch` 或 `share` 方式），并可设置终端命令自动执行和非工作区文件访问。MCP 服务器可通过内置 MCP Store 或 `~/.gemini/config/mcp_config.json`、`.agents/mcp_config.json` 配置。

**保留理由**：提供 Visual Studio 扩展的安装前提、快捷键表、原生 diff 与批量审阅、子代理工作区模式，以及该扩展下的 MCP 配置路径。

---

Visual Studio

**Antigravity for Visual Studio** 扩展将 Google 的智能体工程平台带给使用复杂企业解决方案和多项目 MSBuild 架构的 Windows 与 .NET 开发者。

[1\. 下载 Visual Studio 2026](https://visualstudio.microsoft.com/vs/)如果尚未安装，请获取 Windows 版 Visual Studio 2026。

[2\. 安装 Antigravity 扩展](https://marketplace.visualstudio.com/items?itemName=Google.GoogleAntigravity)从 Visual Studio Marketplace 下载官方 Google Antigravity VSIX 扩展。

* * *

## 前置条件

安装扩展前，请确保满足以下前置条件：

*   **Visual Studio**：Windows 10 或 11 上的 Visual Studio 2022（版本 17.14 或更高）或 Visual Studio 2026。
*   **Antigravity 权限（entitlement）**：有效的 Google 账号且拥有任意 Antigravity 套餐（包括免费套餐），或拥有 **Gemini Enterprise** 权限。

* * *

## 安装与设置

完成以下步骤以安装 Visual Studio 扩展：

1.  打开 Visual Studio 2026。
2.  在顶部菜单中，导航到 **Extensions** > **Manage Extensions**。
3.  在右上角的搜索框中，输入 **Google Antigravity**。
4.  选择由 **Google** 发布的官方 **Google Antigravity** 扩展，并点击 **Download**。
5.  关闭所有 Visual Studio 实例，以便 VSIX 安装程序完成安装。
6.  重新打开 Visual Studio。首次启动时会自动打开 **Antigravity** 工具窗口，停靠为 Solution Explorer 旁边的标签页。之后要打开它，请导航到 **View** > **Other Windows** > **Antigravity**，或按 Ctrl + \\、Ctrl + Alt + L。

![Visual Studio 中的 Antigravity](images/img-01-2674d9.png)

* * *

## 身份验证与登录

Antigravity 在所有界面使用统一登录。进一步了解身份验证和权限：

[Gemini Enterprise 身份验证](https://antigravity.google/docs/enterprise)了解企业开发人员和管理员如何配置使用 Google Cloud 凭据和 IAM 策略的登录。

[Antigravity App 概览](https://antigravity.google/docs/overview)了解登录和账号权限在 Antigravity App 与开发者界面中的工作方式。

* * *

## 在 Visual Studio 中使用 Antigravity

该扩展与 Visual Studio 的原生窗口和解决方案模型集成：

*   **Antigravity 工具窗口**：与智能体对话的聊天窗口。可以像其他 Visual Studio 工具窗口一样停靠在任意位置。重启 Visual Studio 时，Antigravity 会为每个解决方案恢复你上次活跃的对话。
*   **Antigravity Settings 工具窗口**：单独的、可停靠的设置窗口，在重启后保留其状态。
*   **解决方案同步**：Antigravity 将打开的解决方案文件夹（或你的 **Open Folder** 工作区）用作智能体的工作区，并在你切换解决方案或文件夹时跟随切换，如果对话正在进行则会先询问。
*   **输出窗口**：在输出窗口中选择 **Google Antigravity** 查看扩展日志，或选择 **Google Antigravity Language Server** 以流式查看后台服务器的日志。

* * *

## 键盘快捷键

Visual Studio 中的 Antigravity 快捷键是以 Ctrl + \\ 开头的组合键（chord）。按下 Ctrl + \\，松开两个键，然后按第二组按键组合。

| 操作 | 快捷键 |
| --- | --- |
| 打开或关闭 Antigravity 工具窗口，并将活动文件或所选内容作为上下文添加 | Ctrl + \\, Ctrl + Alt + L |
| 开始新对话 | Ctrl + \\, Ctrl + Shift + L |
| 批准待处理的智能体步骤 | Ctrl + \\, Alt + Enter |
| 拒绝待处理的智能体步骤 | Ctrl + \\, Shift + Alt + Enter |
| 中断正在运行的智能体 | Ctrl + \\, Esc |

* * *

## 审查智能体更改

当智能体编辑文件时，Antigravity 会在 Visual Studio 的原生差异（diff）查看器中以行内或并排差异的形式显示每处更改，以便你审查：

*   **准确的差异**：更改使用 Visual Studio 的层级差异引擎计算，支持单词级比较和规范化行尾（`CRLF` 与 `LF`）。
*   **批量控制**：使用 **Accept All** 和 **Reject All** 栏应用或丢弃智能体的编辑。在做出决定前，正在审查的文件保持只读。
*   **产物（Artifacts）**：[产物](https://antigravity.google/docs/artifacts)（例如实施计划，比如在你运行 [`/plan`](https://antigravity.google/docs/plan) 之后，以及演练说明）会在 Visual Studio 文档标签页中打开。

* * *

## 智能体与智能体设置

在 **Antigravity** 工具窗口中，你可以跟踪父智能体及其启动的任何子[子代理](https://antigravity.google/docs/subagents)，例如内置的 `research` 和 `self` 子代理或你自己的自定义子代理。每个子代理可以共享父代理的工作区（`inherit`）、在隔离的 Git 工作树（worktree）中工作（`branch`），或共享目录存储（`share`）。请在每个智能体的[产物](https://antigravity.google/docs/artifacts)中查看它收集的证据。

在 **Antigravity Settings** 工具窗口中，你可以控制智能体自行执行操作的程度：

*   **[终端命令自动执行](https://antigravity.google/docs/agent-settings#terminal-command-auto-execution)**：选择 **Request Review** 以批准每条命令，或选择 **Always Proceed** 让智能体无需询问即可运行命令。
*   **[非工作区文件访问](https://antigravity.google/docs/agent-settings#agent-non-workspace-file-access)**：允许或阻止智能体读取和编辑工作区之外的文件。

* * *

## Model Context Protocol（MCP）

通过 [MCP 服务器](https://antigravity.google/docs/mcp)将智能体连接到 BigQuery、Spanner、AlloyDB 和 Cloud SQL for SQL Server 等数据库，以及 GitHub、Atlassian、Linear 和 Notion 等工具：

*   **MCP Store**：从内置的 MCP Store 浏览并安装[支持的 MCP 服务器](https://antigravity.google/docs/mcp#supported-mcp-servers)。
*   **配置文件**：在 `~/.gemini/config/mcp_config.json`（所有项目）或工作区中的 `.agents/mcp_config.json`（仅该工作区）中手动添加服务器。

MCP 服务器的凭据保留在你的机器上，智能体在调用 MCP 工具前会请求你的批准，除非你在[权限设置](https://antigravity.google/docs/permissions)中更改了这一行为。
