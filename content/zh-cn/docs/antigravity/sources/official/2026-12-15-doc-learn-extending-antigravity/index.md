---
title: "扩展 Antigravity"
linkTitle: "扩展 Antigravity"
date: 2026-12-15
originalTitle: "Extending Antigravity"
sourceUrl: "https://antigravity.google/docs/learn/extending-antigravity/"
altUrls: ["https://antigravity.google/docs/learn/extending-antigravity.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档按从简到繁的顺序列出 Antigravity 的扩展方式：内置工具、Skills、外部连接（MCP）、交互面板（MCP Apps，仅 Antigravity App）、后台助手（sidecars，默认关闭）和打包分发的 Plugins，另有配套的 Rules、Hooks 与自定义 agents。文中通过发布说明团队的工作流示例说明各扩展类型如何组合，并比较 skill 与 MCP、MCP Apps 与 `/generative_ui` 和 sidecars、`/schedule` 与 `/automation` 等相近选项的取舍。Skills 基于开放 Agent Skills 标准，支持用 `/learn` 从已完成任务自动起草或原地更新 skill，保存前需用户审核批准；插件只是打包 skills、MCP、自定义 agents、rules 和 hooks 的文件夹，App 中安装的插件会自动同步到 CLI。

**保留理由**：用一张分层表和同一工作流示例把 skills、MCP、MCP Apps、sidecars、plugins、rules、hooks 和自定义 agent 串起来，并给出相似扩展选项的选型区别。

---

扩展 Antigravity

Antigravity 开箱即可读取和编辑文件、搜索网页、运行命令和浏览页面。

在[选择形态（Choosing a surface）](https://antigravity.google/docs/learn/choosing-a-surface)中选好在哪里工作之后，只添加任务所需的最简单额外层即可。刚接触 AI 智能体？参见 [AI 智能体的工作方式](https://antigravity.google/docs/learn/how-agents-work)。

* * *

## 扩展 Antigravity 的方式

从靠近顶部开始，只有当更简单的选项不够用时再往下移动。

![展示扩展 Antigravity 方式的示意图：顶部是内置工具，下方是可选的插件包，其中包含技能、通过 MCP 的外部连接、通过 MCP Apps 的交互面板以及通过 sidecars 的本地后台助手，页脚注明规则、钩子和自定义智能体也可以打包进插件](images/img-01-2fe2e7.svg)

| 扩展方式 | 用通俗的话说它做什么 | 何时使用 |
| --- | --- | --- |
| **内置工具** | 读取文件、编辑文本、搜索网页或运行命令（加上 [Python SDK](https://antigravity.google/docs/sdk/tools) 函数）。 | 日常工作。 |
| **[技能（Skills）](https://antigravity.google/docs/skills)** | 保存下来的分步指令，可选附带模板或脚本。 | 可重复的任务。纯文本文件，编写或捕获都很快，且仅在需要时加载。 |
| **[外部连接（MCP）](https://antigravity.google/docs/mcp)** | 连接外部应用的标准方式（Model Context Protocol）。 | 实时访问另一个应用。 |
| **[交互面板（MCP Apps）](https://antigravity.google/docs/mcp-apps)** | 与 MCP 配对的可点击屏幕（仅 Antigravity App）。 | 纯文本不够用。 |
| **[后台助手（sidecars）](https://antigravity.google/docs/sidecars)** | 在 App 旁边运行的自定义后台代码（启用前关闭）。 | 监视事件或自定义计划。 |
| **[插件（Plugins）](https://antigravity.google/docs/plugins)** | 将自定义项打包在一起的单个可分享包。 | 复用或分享一套设置。 |

还有三个配套功能与这套堆栈协同工作：

*   **[规则（Rules）](https://antigravity.google/docs/rules)** 设置始终生效的习惯，例如语气或命名（[提示与指令](https://antigravity.google/docs/learn/prompting)）。
*   **[钩子（Hooks）](https://antigravity.google/docs/hooks)** 在操作前后运行自动检查，让护栏始终生效（[验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)）。
*   **[自定义智能体（Custom agents）](https://antigravity.google/docs/subagents)** 是具有自己的指令和允许工具的专业角色（[选择智能体模式](https://antigravity.google/docs/learn/choosing-an-agent-pattern)）。

* * *

## 一个工作流，覆盖所有扩展类型

设想一个编写发布说明、在 Google Docs 中审阅、目视检查就绪状态，并在后台启动自动审计的团队。

1.  **编写检查清单（技能）。** 把团队的大纲、检查清单和链接检查器保存到一个技能中（参见 [`SKILL.md` 示例](https://antigravity.google/docs/skills#manifest-format-skillmd)）。让 Antigravity 起草发布说明，它会加载该技能并自动遵循这些步骤。
2.  **Google Docs 连接（MCP）。** 从 Marketplace 添加官方 [**Google Docs 插件**](https://antigravity.google/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins)（几个 [Google Workspace 插件](https://antigravity.google/docs/marketplace/?shelf=google-workspace#browse-marketplace-plugins)之一），无需复制粘贴即可读取评论并编辑共享草稿。
3.  **可视化审阅面板（MCP App）。** 在 Antigravity App 中，于草稿旁打开可点击的检查清单（[查看 MCP App 示例](https://antigravity.google/docs/mcp-apps#where-mcp-apps-appear)）。使用 CLI（命令行界面）或代码编辑器的队友仍只会得到纯文本。
4.  **后台触发器（自动化或 sidecar）。** 简单的情况下，使用 App 中内置的 `/automation` 设置周一提醒去审计过时页面（参见 [`/automation` 示例提示词](https://antigravity.google/docs/commands/automation#example-prompts)）；需要自定义后台代码监视文件夹或外部事件并自动启动新审阅聊天时，运行 sidecar（[sidecar 配置示例](https://antigravity.google/docs/sidecars#automations)）。

内置工具负责编辑文件，一条[规则](https://antigravity.google/docs/rules#activation-modes)保持措辞一致，一个[钩子](https://antigravity.google/docs/hooks#schema-and-file-format)阻止对归档文件夹的编辑，一个[自定义智能体](https://antigravity.google/docs/subagents#example-markdown-custom-agent-code-auditormd)执行最终准确性检查。最后，把这些部件打包成一个可分享的插件（[插件布局示例](https://antigravity.google/docs/build-plugins#directory-structure)），让编写人员一步安装。内置工具已经包含在内，本地插件还可以包含一个 sidecar，在启用前保持关闭（sidecar 不会随 Marketplace 包分发）。

要了解确切的文件路径或故障排查，参见 [MCP](https://antigravity.google/docs/mcp) 和[自定义项发现](https://antigravity.google/docs/customization-discovery#if-a-customization-doesnt-load)。

* * *

## 在相似选项之间选择

### 技能与外部连接（MCP）

当你只需要可重复的步骤时，先尝试**技能**。Antigravity 只会读取技能的简短摘要，直到你的提示词与之匹配（或你直接运行 `/<skill-name>`），因此额外的技能不会拖慢速度或让聊天变得杂乱。

技能是构建在[开放 Agent Skills 标准](https://agentskills.io/home)上的纯文本文件（可在 [Google 在 GitHub 上的 Agent Skills](https://github.com/google/skills/tree/main/plugins/cloud/google-cloud-developer) 中浏览真实示例），因此易于阅读和分享。如果你已经有一个已登录的命令行工具，技能可以指导 Antigravity 通过它操作，无需额外的 MCP 设置。

当你需要以下内容时，选择 **MCP 连接**（通常称为 MCP 服务器）：

*   实时访问没有良好命令行工具的应用（如 Google Docs、Notion、Linear 或数据库）。
*   内置登录提示，而不是手动登录或 API 密钥设置。
*   托管在云端的 [Remote Agents](https://antigravity.google/docs/remote-agents) 能够访问外部服务（[远程工作](https://antigravity.google/docs/learn/working-remotely)）。
*   交互式面板（MCP App）。

它们也配合得很好：MCP 打开通向某个应用的门（参见 [MCP 演练示例](https://antigravity.google/docs/mcp#example-search-google-developer-docs)），技能则教会 Antigravity 你如何使用它。在 [Python SDK](https://antigravity.google/docs/sdk/overview) 中，你可以用同样的方式组合自定义 [Python 工具](https://antigravity.google/docs/sdk/tools)和 [MCP 连接](https://antigravity.google/docs/sdk/mcp)。

### 用 `/learn` 构建随使用不断改进的技能

你不必手写技能。带 Antigravity 完整走一遍任务，或在过程中纠正一个错误，然后运行 [`/learn`](https://antigravity.google/docs/commands/learn)（在 Antigravity App、CLI 和 IDE 扩展中都可用）。Antigravity 会回顾哪些做法有效，起草一个可复用的技能（或规则），并在保存任何内容之前向你展示一份提案供[审阅和批准](https://antigravity.google/docs/commands/learn#review-and-approve-the-proposal)。

每次改进技能时，技能也会变得更好。下次你遇到新的边界情况或调整希望完成任务的方式时，再次运行 `/learn`。`/learn` 不会创建重复文件，而是原地更新你现有的技能，让你的指令保持最新，并随使用变得更精细。

当你希望与队友分享时，把技能保存在项目文件夹中；或者保存在个人文件夹中以跨形态复用（参见 [`/learn` 把知识保存在哪里](https://antigravity.google/docs/commands/learn#where-learn-saves-knowledge)）。

### 交互面板（MCP App）与一次性可视化与后台助手

*   **[MCP Apps](https://antigravity.google/docs/mcp-apps)** 在 Antigravity App 内显示可复用的可点击屏幕：在聊天中、侧面板中、整页或作为文件查看器。其他形态显示纯文本。
*   **[`/generative_ui`](https://antigravity.google/docs/commands/generative-ui)** 在 Antigravity App 中为单次聊天构建一次性的图表、图示或原型，无需 MCP 连接。
*   **[Sidecars](https://antigravity.google/docs/sidecars)** 在 App 旁边安静地运行自定义后台代码。与等到你开口才行动的 MCP 不同，sidecar 会在自定义计划或外部事件时唤醒，并能启动新的聊天。

Antigravity App 内的交互面板示例：在聊天中内联、在侧面板中、整页以及作为自定义文件查看器。

快速定时器或重复任务？

在当前聊天内使用定时器请用 [`/schedule`](https://antigravity.google/docs/commands/schedule)。在 App 中使用 [`/automation`](https://antigravity.google/docs/commands/automation) 获得打开新聊天的内置重复计划，或添加 [sidecar](https://antigravity.google/docs/sidecars) 运行自定义事件驱动的后台代码。请先查看[权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs)。

### 插件：只是打包的盒子

**[插件（Plugin）](https://antigravity.google/docs/plugins)** 不是在计算机上运行的新工具。它只是一个文件夹，将一个版本下的技能、MCP 连接（包括任何 MCP App 面板）、自定义智能体、规则和钩子打包在一起。本地插件还可以包含 sidecar，在你开启之前保持关闭。

先从一个项目文件夹开始。当你准备好把设置分享到 GitHub 或 [Marketplace](https://antigravity.google/docs/marketplace) 时，按照[构建插件](https://antigravity.google/docs/build-plugins)打包你自己的插件。在 App 中安装的插件会自动更新并同步到 CLI。

向 Marketplace 提交插件

想为其他 Antigravity 用户发布插件？按照[校验与发布检查清单](https://antigravity.google/docs/build-plugins#validating-and-publishing-plugins)操作，然后使用 [Antigravity Marketplace 合作伙伴登记表](https://forms.gle/2EX5RFYPoJe1UgxR9)提交你的插件。

* * *

## 最快的上手方式

*   **用 `/learn` 捕获或改进技能**：在带 Antigravity 完成一个可重复任务后立即进行。在保存任何内容之前先批准草稿，每当遇到新的边界情况时再次运行 `/learn`。
*   **浏览和发现技能**：在 **Customizations**（App 或编辑器侧面板）中，或在 CLI 中用 `/skills`。在 [Marketplace](https://antigravity.google/docs/marketplace#browse-marketplace-plugins)（App、CLI `/plugin` 或 Web）中探索可安装的技能，或查看 [Agent 技能](https://antigravity.google/docs/skills)以保存你自己的技能。
*   **安装插件**：在 App 中从 Marketplace 安装，在 CLI 中用 `/plugin`，或运行 `agy plugin install <name>`。Google 维护的精选见 [Build with Google](https://antigravity.google/docs/build-with-google)。
*   **来自其他 AI 工具？** 无需修改原始文件，即可从 [Claude Code](https://antigravity.google/docs/migration/claude-code)、[Codex](https://antigravity.google/docs/migration/codex)、[Cursor](https://antigravity.google/docs/migration/cursor) 或 [Gemini CLI](https://antigravity.google/docs/cli/gcli-migration) 导入现有设置。

试着在完成一个你想重复的任务后立即捕获技能：

```prompt
/learn Turn our release-notes checklist into a reusable skill.
```

需要引导式帮助来编写你自己的技能？在聊天中运行 [`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations)，或在 App 中运行 [`/mcp-app-development`](https://antigravity.google/docs/commands/mcp-app-development)以构建交互面板。

* * *

## 后续步骤

[

Learn 中的下一节

选择智能体模式

在单个聊天与 Orchestrator、/boost、/swarm 或 /run-workflow 之间做选择。

](https://antigravity.google/docs/learn/choosing-an-agent-pattern/)[

插件

Marketplace

浏览并安装精选的 Google 和合作伙伴插件。

](https://antigravity.google/docs/marketplace/)[

参考

Model Context Protocol (MCP)

连接、登录和故障排查的完整设置细节。

](https://antigravity.google/docs/mcp/)
