---
title: "选择 Antigravity 界面"
linkTitle: "选择界面"
date: 2026-12-15
originalTitle: "Choosing a surface"
sourceUrl: "https://antigravity.google/docs/learn/choosing-a-surface/"
altUrls: ["https://antigravity.google/docs/learn/choosing-a-surface.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档比较 Antigravity 的四种界面：桌面 Antigravity App、终端 Antigravity CLI（`agy`）、IDE 扩展和 Python SDK（`google-antigravity`），并按使用场景给出选择建议。App、CLI 和 IDE 扩展是同一 assistant 的三个入口，共享登录、项目指令和 `.agents/` 与 `~/.gemini/config/` 自定义目录（含 skills 和 App 安装的插件）；App 额外提供定时 Automations、MCP Apps 和通过 SSH 访问远程 Linux 文件夹，个人账号可选 Software Engineering 或 Knowledge Work 布局（企业及 Gemini Enterprise 账号固定 Software Engineering）。Python SDK 则由用户代码调用 assistant，可接自定义函数、审批规则和 LiteRT、Ollama 等离线本地模型；CLI 的终端偏好、快捷键和额外 skill 目录不随其他界面共享。

**保留理由**：对照 App、CLI、IDE 扩展和 Python SDK 的适用场景、共享与独有配置、界面布局及离线模型能力，是跨界面分工的总览。

---

选择界面

Antigravity 在你已经工作的地方与你相遇：桌面应用、终端、代码编辑器或 Python 代码。你不必永远只选一个，因为 Antigravity App、Antigravity CLI（终端中的命令行界面）和 IDE 扩展（用于 VS Code 等代码编辑器）共享同一个助手和登录。

关于可筛选的功能矩阵，参见[选择你的 Antigravity](https://antigravity.google/docs/overview)。

* * *

## 从这里开始：应该选哪一个？

| 如果你想…… | 从……开始 | 为什么合适 |
| --- | --- | --- |
| 构建代码、以可视化方式审阅草稿、PDF 或网页、多任务处理，或安排任务（schedule jobs） | **Antigravity App** | 桌面工作区，无需命令行，个人 Google 账号还可使用 **Knowledge Work** 布局。 |
| 在终端中工作、使用远程服务器，或在脚本中自动化步骤 | **Antigravity CLI**（`agy`） | 对键盘友好，作为单条命令易于运行。 |
| 在编辑和调试时留在当前代码编辑器中 | **IDE 扩展** | 在你的文件旁边添加聊天面板和内联编辑预览。 |
| 让你的软件调用 Antigravity，或在本地模型上离线运行 | **Python SDK**（开发者库，`google-antigravity`） | 通过代码运行助手，可使用自定义函数或离线模型。 |

* * *

## 各界面如何配合

**Antigravity App**、**Antigravity CLI** 和 **IDE 扩展**是你计算机上**同一个助手**的三扇前门。对于编程，当你想要委派多文件构建并以可视化方式在并行聊天中审阅计划或更改预览时，使用 App；当你在光标旁边亲手编辑和调试时，使用 IDE 扩展。你也可以在同一个项目中混合使用它们：在 App 中启动草稿，在编辑器中微调细节，从终端运行可重复的检查。

**Python SDK** 则反过来：是_你自己的程序_在幕后调用助手，而不是你直接与它聊天。

### Antigravity App

独立的桌面窗口为你提供空间以可视化方式引导任务并同时运行多个聊天，侧边面板中有文件、网页、PDF、笔记本和更改预览。App 独有的附加功能包括定时 **Automations**、[MCP Apps](https://antigravity.google/docs/mcp-apps)（链接到外部应用的交互式面板），以及通过 SSH（安全远程连接）访问远程 Linux 文件夹。

![Antigravity App 左侧显示一个对话，右侧侧边面板中显示一个实现计划（Implementation Plan）构件，消息框中排着一条内联审阅评论](images/img-01-d2f0ec.png)

**最适合：** 你想要一个用于写作、研究、编程或运行并行任务的可视化工作区。深入阅读[功能概览](https://antigravity.google/docs/features)。

#### 界面布局

在个人 Google 账号上，你可以在设置过程中或在 **Settings** > **General** > **Interface Layout** 中切换布局：

* **Software Engineering：** 显示代码预览、终端和开发者工具。
* **Knowledge Work：** 隐藏编程控件，专注于聊天、文档和文件夹。

两者使用相同的助手、模型、skills 和权限。企业账号和 Gemini Enterprise 账号始终使用 **Software Engineering**。关于 Knowledge Work 工作区中引导式的第一天上手，参见[Knowledge Work 入门](https://antigravity.google/docs/learn/knowledge-work)，或查看[界面布局设置](https://antigravity.google/docs/settings#interface-layout)了解完整的面板分解。

![Antigravity App 中的 Settings > General > Interface Layout，Knowledge Work 与 Software Engineering 并列高亮](images/img-02-9bb70a.png)

### Antigravity CLI

CLI（`agy`）在你的终端中运行同一个助手。除了往返聊天，其[无头模式（headless mode）](https://antigravity.google/docs/cli/headless)（`agy -p`）无需打开聊天窗口即可回答一个提示词，便于嵌入脚本（[权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs)）。

![终端窗口中的 Antigravity CLI，正在总结一个文件并运行一条斜杠命令](images/img-03-79b15c.png)

**最适合：** 你生活在终端中、通过 SSH 工作，或想要脚本中的单命令运行。深入阅读 [CLI 设置与技巧](https://antigravity.google/docs/cli/using) 和 [CLI 命令](https://antigravity.google/docs/cli/reference)。

### IDE 扩展（以及其他编辑器）

[IDE 扩展](https://antigravity.google/docs/ide/extensions)为 Visual Studio Code、Visual Studio、JetBrains IDE、Zed、Xcode、Eclipse 和 Android Studio（Gemini Enterprise 预览）添加聊天和内联编辑预览。其他代码编辑器也可以通过开放的[智能体客户端协议（Agent Client Protocol）](https://agentclientprotocol.com)（ACP）连接，这是编辑器与 AI 助手之间的标准桥梁；设置参见[其他编辑器](https://antigravity.google/docs/ide/extensions/acp)。

![Visual Studio Code 左侧在 src/format.js 中显示绿色内联编辑预览，右侧 Google Antigravity 扩展侧边面板解释这些更改](images/img-04-969a19.png)

**最适合：** 你正在积极编辑或调试，并希望在代码旁边获得帮助。深入阅读 [IDE 扩展](https://antigravity.google/docs/ide/extensions)。

### Python SDK

[Google Antigravity SDK](https://antigravity.google/docs/sdk/overview)（`google-antigravity`）将助手嵌入你自己的 Python 应用中。接入自定义函数、基于代码的审批规则、外部工具，或无需 API 密钥（一种开发者访问密钥）的离线[本地模型](https://antigravity.google/docs/sdk/local-models)，如 LiteRT 和 Ollama。如果要用托管的云端 API，参见 [Gemini API Antigravity Agent 文档](https://ai.google.dev/gemini-api/docs/antigravity-agent)。

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    # Uses your GEMINI_API_KEY by default; see Local models for offline use
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

asyncio.run(main())
```

**最适合：** 你自己的软件调用助手、在代码中强制执行审批规则，或离线运行。深入阅读 [Antigravity SDK 概览](https://antigravity.google/docs/sdk/overview)。

* * *

## 切换时哪些内容会带过去

![比较在 Antigravity App、CLI 和 IDE 扩展之间自动带过去的内容与仅限 CLI 或需在 Python SDK 代码中单独配置的内容的图](images/img-05-2e3473.svg)

* **共享的内容：** 你的登录在 App、CLI 和 IDE 扩展之间通用。三者还读取相同的项目指令和自定义文件夹（`.agents/` 和 `~/.gemini/config/`），包括 skills 和 App 安装的插件。
* **仅限 CLI 的内容：** 终端偏好、键盘快捷键和额外的 CLI skill 文件夹留在 CLI 中。
* **Python SDK 有何不同：** 你的代码设置自己的指令、工具、权限以及 API 密钥（或本地模型），并可选择复用共享的 skills。

关于文件夹路径，参见[自定义发现](https://antigravity.google/docs/customization-discovery)；关于权限在各界面的工作方式，参见[权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs)。

**在哪里输入与工作在哪里运行**

界面只决定你在哪里输入和查看工作。要在另一台机器或云端运行，参见[远程工作](https://antigravity.google/docs/learn/working-remotely)；关于多智能体工作，参见[选择智能体模式](https://antigravity.google/docs/learn/choosing-an-agent-pattern)。

* * *

## 尝试一个界面的最快方式

* **Antigravity App：** 从[快速开始](https://antigravity.google/docs/getting-started)安装并登录。个人账号可以在 **Settings** > **General** > **Interface Layout** 中切换布局。
* **Antigravity CLI：** 按照 [CLI 快速开始](https://antigravity.google/docs/getting-started?tab=cli)操作，运行 `agy`，或尝试 `agy -p "Summarize this project"`。
* **IDE 扩展和其他编辑器：** 在 [IDE 扩展](https://antigravity.google/docs/ide/extensions)中选择你的编辑器，或按照[其他编辑器](https://antigravity.google/docs/ide/extensions/acp)操作。
* **Python SDK：** 运行 `pip install google-antigravity`，设置 `GEMINI_API_KEY`，并打开 [Antigravity SDK 概览](https://antigravity.google/docs/sdk/overview)，或参见[本地模型](https://antigravity.google/docs/sdk/local-models)以离线运行。

关于企业 SSO（single sign-on，单点登录）或 API 密钥设置，参见[身份验证](https://antigravity.google/docs/install)。

* * *

## 后续步骤

* [Learn 中的下一步：扩展 Antigravity](https://antigravity.google/docs/learn/extending-antigravity/)：在 skills、外部连接（MCP）、交互式面板、后台助手和插件之间选择。
* [Antigravity：功能概览](https://antigravity.google/docs/features/)：比较共享的 App 和 CLI 功能以及各界面特有的附加功能。
* [SDK：Antigravity SDK 概览](https://antigravity.google/docs/sdk/overview/)：安装 Python 库并在代码中运行你的第一个智能体。
* [构建指南：构建一个可玩的 3D 浏览器世界](https://antigravity.google/docs/learn/build-3d-browser-world/)：在 Antigravity App 或 CLI 中端到端尝试这些工作流。
