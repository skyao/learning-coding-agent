---
title: "选择你的 Antigravity 入口"
linkTitle: "Antigravity 产品总览"
date: 2026-12-14
originalTitle: "Choose your Antigravity"
sourceUrl: "https://antigravity.google/docs/overview/"
altUrls: ["https://antigravity.google/docs/overview.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 从 Agent Manager 演进为独立桌面指挥中心 Antigravity App 与 Web 应用 Antigravity Web，并提供终端 CLI、IDE 扩展和 Python SDK 等入口，支持同步交互式结对编程与异步云端或后台智能体工作流。各入口共享与 Gemini 模型联合训练的智能体执行框架，具备 Gemini 4 系列（Neon、Carbon、Argon、Hydrogen）动态推理控制、异步子智能体、可视化产物和安全边界等能力。Remote Agents 在 Antigravity Web 上要求使用 Google AI Pro 或 Google AI Ultra 的个人 Google 账号，支持云端 Automations（/automation）、/swarm 和精选 Marketplace 插件。企业功能在 IDE 扩展中覆盖 SSO、BYOID、区域数据驻留、VPC Service Controls 和日志记录；Gemini Enterprise 中的 Orchestrator 仅以 Gemini 4 Carbon（High）为规划模型搭配 Gemini 4 Hydrogen（High）执行模型。

**保留理由**：提供了 Antigravity 各产品形态的统一入口对照与跨入口能力比较表，并给出 Gemini 4、Orchestrator 在不同套餐和企业版中的可用性差异及 Remote Agents 的账号与功能限制。

---

选择你的 Antigravity

Antigravity 在专为智能体构建的各种产品入口上提供原生智能体辅助，具备动态推理控制、多智能体编排和企业级安全。Antigravity 从 Agent Manager 演进而来，现在包括独立的桌面指挥中心（Antigravity App）和 Web 应用（[Antigravity Web](https://antigravity.google.com)），以及原生的终端、编辑器和编程 SDK 接口；它同时支持同步的交互式结对编程，以及不依赖单个 IDE 的异步云端或后台智能体工作流。选择下方任意入口，探索实时界面预览、核心工作流和快速上手指引：

## Antigravity App

### 概述

![Antigravity App 工作区，显示左侧项目侧栏、带有浏览器验证的智能体对话、显示 Gemini 4 Neon Medium 的消息框，以及右侧显示 antigravity.google 的内置浏览器](images/img-01-b950de.png)

主工作区：左侧为可折叠的项目栏，中间为按时间顺序排列的智能体验证流，右侧为实时内置浏览器侧面板。

* **侧边栏与项目：** 切换仓库、启动并行线程，以及管理 Automations 或 Customizations。（[项目指南](https://antigravity.google/docs/projects/)）
* **智能体流与浏览器验证器：** 在同一个流中按时间顺序跟踪文件编辑、测试运行和实时 /browser 验证结果。（[浏览器指南](https://antigravity.google/docs/browser/)）
* **消息框与 Orchestrator：** 使用 @ 引用文件、触发 / 工作流、选择 Gemini 4 或 Orchestrator，并设置权限。（[模型与路由](https://antigravity.google/docs/models/)）
* **内置浏览器与侧面板：** 在内置浏览器中预览实时网站，或切换标签页并排检查差异、产物和终端输出。（[侧边面板文档](https://antigravity.google/docs/side-panel/)）

### 侧面板与计划

![Antigravity App 工作区，消息框中显示 Gemini 4 Neon (Medium)，右侧 Overview 面板包含 Review、Files、Terminal、Plugins 和 Artifacts](images/img-02-09ce95.png)

在统一的 Overview 侧面板中检查 Review 差异、Files、Terminal、Plugins 以及生成的 Walkthrough 或 Implementation Plan 产物。

* **Overview 侧面板与插件：** 在一个右侧栏中切换 Review、Files、Terminal、Plugins 和生成的 Artifacts。（[侧边面板文档](https://antigravity.google/docs/side-panel/)）
* **实现计划与走查：** 直接在对话流旁边审查结构化的 Implementation Plans 和 Walkthrough 产物。（[产物指南](https://antigravity.google/docs/artifacts/)）

### 实现计划

![Antigravity App 显示 Implementation Plan 产物，对话流旁有拟议代码差异和 Proceed 批准按钮](images/img-03-b4820e.png)

在点击 Proceed 之前，在结构化的 Implementation Plan 中审查拟议变更和行内代码差异。

* **执行前审查：** 使用 Proceed 批准计划，或留下行内评论来完善方案，然后再运行代码更改。（[产物指南](https://antigravity.google/docs/artifacts/)）
* **拟议文件差异：** 在产物查看器中并排检查确切的路由、测试和文档更改。（[审查变更](https://antigravity.google/docs/review-changes/)）

### Swarm 看板

![Antigravity App 多智能体 Swarm 看板，包含并行工作者名单和共享信息流](images/img-04-9740b0.png)

在共享看板上协调专家工作者，同时实时审查他们的工作区编辑。

* **协调器与任务流：** 将隔离的软件包切片分发给专家子智能体和验证器。（[智能体 Swarm](https://antigravity.google/docs/swarm/)）
* **共享 Swarm 看板：** 实时审计活跃的工作者交接、验证门禁和完成状态。（[Swarm 看板文档](https://antigravity.google/docs/swarm/)）

一款独立的桌面应用，用于启动、编排和检查自主智能体团队，并提供可视化差异和计划审查。

[开始使用 Antigravity App](https://antigravity.google/docs/getting-started/) · [桌面功能指南](https://antigravity.google/docs/features/)

## Antigravity Web

### 云端工作区

![Antigravity Web 工作区，显示左侧导航栏、云端项目选择器、Set up my environment 快捷方式和消息框中的 Gemini 4 Neon Medium](images/img-05-e66ccb.png)

从任何桌面或移动浏览器在受 Google 管理的隔离云端工作区中启动 Remote Agents，支持 Automations、Plugins 和 Gemini 4 模型。

* **Web 工作区导航栏：** 直接在浏览器中启动新的云端对话、管理定时 Automations 并浏览 Plugins。（[远程智能体指南](https://antigravity.google/docs/remote-agents/)）
* **云端项目与消息框：** 在浏览器中选择云端项目、运行 /env-setup、选择 Gemini 4 Neon 并调整权限。（[远程智能体设置](https://antigravity.google/docs/remote-agents/#getting-started)）
* **设置与桌面交接：** 管理云端环境设置、随时安装桌面 App，或通过 Remote Control 切换到已连接的本地机器。（[Remote Control](https://antigravity.google/docs/remote-control/)）

### 云端项目

![Antigravity Web 的创建项目对话框，打开 Add Resource 后显示 Google Drive、Upload Files 和 GitHub 连接](images/img-06-aaad5f.png)

附加 GitHub 仓库、Google Drive 文件或本地文件上传，直接挂载到云端工作区中。

* **附加云端资源：** 在云端项目中连接 GitHub 仓库、Google Drive 文件或上传文件，它们会在对话之间持久保留。（[项目与资源](https://antigravity.google/docs/remote-agents/#projects-and-resources)）
* **模型与权限控制：** 直接在浏览器的消息框中选择 Gemini 4 模型和每次对话的权限预设。（[权限指南](https://antigravity.google/docs/permissions/)）

### 插件与 Marketplace

![Antigravity Web 的 Customizations Marketplace，显示 Featured Firebase 以及 Google Workspace 和 Build with Google 插件](images/img-07-bbd0e1.png)

直接在 Antigravity Web 中浏览并添加 Google Workspace 和 Build with Google 插件，以便在新的云端对话中立即使用。

* **精选 Marketplace 插件：** 一键安装精选集成，并在浏览器中在 Marketplace 和 Installed 自定义项之间切换。（[插件市场](https://antigravity.google/docs/marketplace/)）
* **Google Workspace 与 Build with Google：** 直接在 Remote Agents 中连接 Docs、Sheets、Slides、Drive、Calendar、Gmail、Gemini API、Firebase 和 Android CLI。（[Build with Google](https://antigravity.google/docs/build-with-google/)）

直接在 antigravity.google.com 上运行云端 Remote Agents，无需本地安装；或使用 Remote Control 连接你的桌面 App 和 CLI 会话。

[开始使用 Antigravity Web](https://antigravity.google/docs/getting-started?tab=web) · [打开 Web 应用](https://antigravity.google.com)

## Antigravity CLI

### 交互式会话

![Antigravity CLI 会话，显示完整的 Antigravity 像素标志、实时工具流、行内 /btw 侧边问题和 Gemini 4 Argon 状态栏](images/img-08-1cdc75.png)

在终端中运行端到端任务，享受实时文件探索、测试输出和非阻塞的 /btw 侧边问题。

* **实时智能体工具流：** 在终端内按时间顺序观察文件读取、git 历史检查和测试运行。（[CLI 命令](https://antigravity.google/docs/cli/reference/)）
* **回合中的 /btw 侧边问题：** 在运行过程中快速询问代码库问题，而不会中断正在执行的命令或编辑。（[/btw 命令](https://antigravity.google/docs/commands/btw/)）
* **执行模式与模型：** 在 accept-edits、auto、plan 和 default 模式之间切换，并调整 Gemini 4 推理 effort。（[执行模式](https://antigravity.google/docs/cli/modes/)）

### Swarm TUI

![终端中的 Antigravity CLI Swarm 看板，显示多智能体状态和看板帖子](images/img-09-2cdb24.png)

直接在终端中进行多智能体 Swarm 协调，提供实时成员名单和消息流。

* **终端工作者名单：** 直接在 SSH、tmux 或云端 shell 中跟踪等待中和活跃的工作者。（[CLI 智能体](https://antigravity.google/docs/cli/commands/agents/)）
* **看板信息流与差异摘要：** 在 TUI 中检查分支提交、导出的 API 和验证器签核。（[Swarm 指南](https://antigravity.google/docs/swarm/)）

一款键盘优先的终端客户端，可在本地 shell、远程云端环境和 SSH 会话中运行 Antigravity 工作流。

[开始使用 Antigravity CLI](https://antigravity.google/docs/getting-started?tab=cli) · [CLI 参考手册](https://antigravity.google/docs/cli/reference/)

## 面向 IDE

### 智能体面板

![Antigravity IDE 编辑器标签页，右侧为 Agent 对话面板和模型选择器](images/img-10-c78c1d.png)

在停靠于右侧的 Agent 面板中结合工作区上下文聊天，同时在左侧保持活跃的源代码标签页打开。

* **停靠的智能体面板与提示框：** 在代码旁聊天，带有当前仓库、Git 分支和 Gemini 4 模型控制。（[智能体侧边面板](https://antigravity.google/docs/ide/agent-side-panel/)）
* **打开的编辑器上下文：** 自动共享活跃的编辑器标签页、光标选区和 工作区诊断。（[IDE 扩展](https://antigravity.google/docs/ide/extensions/)）

### 行内差异与审查

![Antigravity IDE 显示带 Accept/Reject 控件的行内差异更改、行内评论编辑器和 Agent 摘要面板](images/img-11-9c87b5.png)

逐行的 Accept/Reject 差异控件和锚定评论线程，与 Agent 侧边面板同步。

* **行内变更与评论线程：** 在行内接受或拒绝单个更改，或附加针对性的修订评论。（[编辑器差异审查](https://antigravity.google/docs/ide/review-changes-editor/)）
* **停靠的变更摘要：** 查看聚合的文件差异（+81 -8），并从侧边面板接受所有更改。（[智能体侧边面板](https://antigravity.google/docs/ide/agent-side-panel/)）

### Android Studio 与 ACP

![Android Studio 显示在 Tools > AI > Agents 下安装了 Google Antigravity，右侧 Agent 工具窗口选中了 Gemini 4 Neon](images/img-12-3d04b7.png)

通过 Agent Client Protocol（ACP）在 Android Studio、JetBrains IDE、Zed 和 Xcode 中原生运行 Antigravity。

* **原生 Android Studio 设置：** 直接从 Tools > AI > Agents 安装 Google Antigravity，与 Gradle 构建和 Android 模拟器并排使用。（[Android Studio 设置](https://antigravity.google/docs/ide/extensions/android-studio/)）
* **ACP Agents 工具窗口：** 在 Android Studio 和 JetBrains 中将 Antigravity 作为 ACP 智能体连接，并具备明确的工具批准。（[ACP 集成](https://antigravity.google/docs/ide/extensions/acp/)）

将智能体能力、行内补全和侧面板交互直接嵌入 IDE 的编辑器扩展。

[开始使用 IDE 扩展](https://antigravity.google/docs/getting-started?tab=ide) · [支持的扩展指南](https://antigravity.google/docs/ide/extensions/)

## Antigravity SDK

**`hello_agent.py`**（Python SDK · 最小权限策略）

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig, policy
 
async def main():
    config = LocalAgentConfig(
        policies=[policy.deny_all(), policy.allow("view_file")],
    )
    async with Agent(config) as agent:
        response = await agent.chat(
            "Summarize README.md and highlight the main entry points."
        )
        print(await response.text())
 
if __name__ == "__main__":
    asyncio.run(main())
```

示例运行输出

$ python3 hello\_agent.py

\[policy\] policy.allow("view\_file") active • policy.deny\_all() enforcing read-only workspace access

src/server.py — HTTP API entrypoint and route handlers

tests/test\_api.py — Unit and integration suite for endpoint contracts

直接来自 SDK 指南的快速上手代码：围绕异步工作区智能体强制执行明确的工具策略。

* **显式策略护栏：** 组合 policy.deny_all() 与 policy.allow("view_file") 以实现最小权限执行。（[SDK 策略](https://antigravity.google/docs/sdk/policies/)）
* **异步生命周期上下文：** 通过 async with Agent(config) 干净地管理启动、会话状态和拆卸。（[智能体生命周期](https://antigravity.google/docs/sdk/lifecycle/)）
* **类型化响应流：** 等待 response.text() 或在 CI 流水线中流式处理结构化工具事件。（[结构化输出](https://antigravity.google/docs/sdk/structured-output/)）

一个编程式 Python SDK，用于在你的应用和 CI/CD 流水线中构建、定制和部署自主 AI 智能体与执行框架。

[开始使用 Antigravity SDK](https://antigravity.google/docs/getting-started?tab=sdk) · [工具与技能 API](https://antigravity.google/docs/sdk/tools/)

* * *

## 核心智能体能力

Antigravity 的每个入口都运行在同一个共享的、高度优化的智能体执行框架上，该框架与 Gemini 模型联合训练，将同步的逐轮代码编辑和工具执行与异步后台子智能体、定时 cron sidecar 以及自动验证循环结合起来：

**前沿 Gemini 模型** · Gemini 4

与 Google DeepMind 联合训练。以领先的速度、可配置的推理级别和较大的上下文容量为所有 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Argon 和 Gemini 4 Hydrogen 上的本地智能体提供动力。

[模型规格](https://antigravity.google/docs/models/)

**异步子智能体** · 并行执行

将复杂的后台任务委托给在隔离的 Git worktree 中并发工作的子智能体，而不阻塞你的活跃终端或编辑器会话。

[子智能体指南](https://antigravity.google/docs/subagents/)

**可视化产物** · 验证循环

通过结构化的可视化报告跟踪并验证智能体输出，包括交互式实现计划、统一的多文件差异和浏览器会话录制。

[产物检查](https://antigravity.google/docs/artifacts/)

**设计即安全** · 有界访问

通过细粒度的工具批准门禁、工作区目录范围限定、本地代理和企业 VPC Service Controls 来执行本地执行安全保障。

[权限与安全](https://antigravity.google/docs/permissions/)

**Google 平台集成** · 与 Google 各产品团队合作打造的精选套件（curated bundles），包含技能、MCP 服务器和扩展——包括 Firebase、Android、Modern Web、Chrome DevTools、Flutter、Google Cloud Data、Maps、Science 以及 Antigravity SDK。

[查看所有套件](https://antigravity.google/docs/build-with-google/) · [插件市场](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins)

* * *

## 前沿模型与动态推理

Antigravity 利用 Google DeepMind 的前沿 Gemini 模型，并具备动态推理控制。你可以按对话轮次调整推理 effort，或将长时间运行的任务委托给自主的[智能体 swarm](https://antigravity.google/docs/swarm)：

### 交互式模型与思考级别选择器

直接在下方的模型选择器中体验。Antigravity 让你按对话轮次动态调整推理深度和模型速度。

[模型规格与限制](https://antigravity.google/docs/models/)

† 随付费 Google AI Pro 套餐提供，或在符合条件的旗舰设备上试用时可用。要切换到付费 Google AI Pro 套餐，请[提交请求](https://one.google.com/support)。

‡ 在 [Gemini Enterprise](https://antigravity.google/docs/enterprise/#supported-models-in-gemini-enterprise) 中，Orchestrator 仅运行 Gemini 4 Carbon（High）作为规划模型、搭配 Gemini 4 Hydrogen（High）作为执行模型；自定义规划模型和执行模型选择仅在 Google AI Pro 和 Google AI Ultra 上提供。

置灰的模型仅供参考，需要付费的 Google AI Pro 或 Google AI Ultra 套餐。详情见[套餐](https://antigravity.google/docs/plans/)。

* * *

## 产品比较

比较 Antigravity 各入口的主要能力和执行环境：

全部 / 核心工作流 / 扩展性 / 安全与企业

| 能力 | App | Web | CLI | IDE 扩展 | SDK |
| --- | --- | --- | --- | --- | --- |
| 桌面应用 |  |  |  |  |  |
| [Web 应用（antigravity.google.com）](https://antigravity.google/docs/remote-agents/) |  |  |  |  |  |
| [Remote Agents（云端环境）](https://antigravity.google/docs/remote-agents/) |  |  |  |  |  |
| 终端用户界面（TUI） |  |  |  |  |  |
| [编辑器扩展（VS Code、JetBrains、Android Studio、VS、Zed、Xcode、Eclipse）](https://antigravity.google/docs/ide/extensions/) |  |  |  |  |  |
| [编程式 Python SDK](https://antigravity.google/docs/sdk/overview/) |  |  |  |  |  |
| [远程控制与无头执行](https://antigravity.google/docs/remote-control/) |  |  |  |  |  |
| [工作区与 Git worktree 隔离](https://antigravity.google/docs/projects/) |  |  |  |  |  |
| [智能体 swarm（/swarm）](https://antigravity.google/docs/swarm/) |  |  |  |  |  |
| [Teamwork 编排（/teamwork）](https://antigravity.google/docs/teamwork/) |  |  |  |  |  |
| [深度推理模式（/boost）](https://antigravity.google/docs/boost/) |  |  |  |  |  |
| [交互式可视化产物与差异](https://antigravity.google/docs/artifacts/) |  |  |  |  |  |
| [沙箱化 Chromium 浏览器自动化](https://antigravity.google/docs/browser/) |  |  |  |  |  |
| [自定义技能（SKILL.md）与规则文件](https://antigravity.google/docs/skills/) |  |  |  |  |  |
| [Model Context Protocol（MCP）客户端](https://antigravity.google/docs/mcp/) |  |  |  |  |  |
| [定时任务与 cron sidecar](https://antigravity.google/docs/sidecars/) |  |  |  |  |  |
| [企业 SSO 与 BYOID（Workforce Identity）](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |
| [区域数据驻留（美国与欧盟）](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |
| [VPC Service Controls（VPC-SC）](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |
| [请求、响应与遥测日志](https://antigravity.google/docs/enterprise/) |  |  |  |  |  |

能力针对每个入口的执行目标量身定制。Antigravity Web 上的 Remote Agents 需要 Google AI Pro 或 Google AI Ultra 的个人 Google 账号，并支持云端 Automations（/automation）、/swarm 和精选 Marketplace 插件（本地 MCP 客户端配置、本地 cron sidecar 和 /teamwork 适用于本地入口）。IDE 扩展下的企业功能适用于 Antigravity IDE 扩展（已在 VS Code、Visual Studio、JetBrains、Zed、Xcode 和 Eclipse 中正式提供；在 Android Studio 中为预览版）。

[功能指南](https://antigravity.google/docs/features/)

* * *

## 文档支柱

浏览涵盖六个核心架构支柱的文档：

*   [从这里开始 · 快速入门](https://antigravity.google/docs/getting-started/)：安装 Antigravity App、设置 CLI、集成 SDK，并配置 IDE 扩展。
*   [概念与指南 · 学习](https://antigravity.google/docs/learn/)：构建 AI 工程基础（提示、上下文和智能体），然后按照分步构建指南实践。
*   [扩展性 · 扩展](https://antigravity.google/docs/skills/)：编写自定义技能（`SKILL.md`）、连接 MCP 服务器并定义生命周期 hook。
*   [安全 · 企业](https://antigravity.google/docs/enterprise/)：企业 SSO 与 BYOID、区域数据驻留、VPC Service Controls 和 Cloud Logging。
*   [生态 · Build with Google](https://antigravity.google/docs/build-with-google/)：Firebase、Chrome DevTools、Android CLI、Dart 和 Flutter、Science 以及 Data Agent Kit 技能。
*   [规格 · 参考](https://antigravity.google/docs/cli/reference/)：CLI 命令手册、模型规格、设置模式和 API 参考。

## 按用例探索

从设置直接进入跨 Antigravity App、CLI、IDE 和 SDK 的端到端工程、研究和团队工作流。

[全部 21 个用例→](https://antigravity.google/use-cases/)

*   **前端与实时浏览器 QA**（适用：App、CLI、IDE）
    
    构建响应式 UI，然后让浏览器子智能体点击走查流程、捕获截图并报告控制台错误。
    
    使用
    
    *   浏览器子智能体
    
    [查看用例→](https://antigravity.google/use-cases/frontend/) · [浏览器使用指南](https://antigravity.google/docs/browser/)
    
*   **全栈与实现计划**（适用：App、CLI、IDE、SDK）
    
    通过可审查的实现计划和行内差异审查来协调多文件后端与前端更改。
    
    使用
    
    *   实现计划
    
    [查看用例→](https://antigravity.google/use-cases/fullstack/) · [实现计划指南](https://antigravity.google/docs/implementation-plan/)
    
*   **遗留迁移与智能体 swarm**（适用：App、CLI、SDK）
    
    将框架升级和多模块重构拆分给具名 swarm 工作者，并由运行测试的验证器进行验证。
    
    使用
    
    *   /swarm
    
    [查看用例→](https://antigravity.google/use-cases/legacy-migrations/) · [Swarm 指南](https://antigravity.google/docs/swarm/)
    
*   **自动化测试与沙箱化**（适用：App、CLI、IDE）
    
    在操作系统级终端沙箱中运行测试套件，使智能体命令远离你的敏感文件。
    
    使用
    
    *   终端沙箱
    *   /goal
    
    [查看用例→](https://antigravity.google/use-cases/automated-testing/) · [终端沙箱指南](https://antigravity.google/docs/sandbox/)
    
*   **数据管道与 SQL 工程**（适用：App、CLI、SDK）
    
    使用 Data Agent Kit 套件编写 BigQuery SQL 和 dbt 转换，然后在 Jupyter notebook 中分析结果。
    
    使用
    
    *   Notebooks
    *   MCP
    
    [查看用例→](https://antigravity.google/use-cases/data-pipelines/) · [Build with Google 指南](https://antigravity.google/docs/build-with-google/)
    
*   **企业治理与团队工作流**（适用：App、CLI、IDE、SDK）
    
    使用 Gemini Enterprise 许可证、集中式管理员控制以及 Google Cloud 上的 VPC Service Controls 在团队中推广。
    
    使用
    
    *   Google Cloud
    
    [查看用例→](https://antigravity.google/use-cases/enterprise/) · [企业指南](https://antigravity.google/docs/enterprise/)
