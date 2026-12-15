---
title: "斜杠命令概览"
linkTitle: "斜杠命令概览"
date: 2026-12-15
originalTitle: "Slash commands overview"
sourceUrl: "https://antigravity.google/docs/slash-commands/"
altUrls: ["https://antigravity.google/docs/slash-commands.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：页面按用途列出 Antigravity 各形态可用的斜杠命令，包括先规划（`/plan`、`/grill-me`）、委派任务（`/goal`、`/boost`、`/swarm`、`/teamwork`、`/run-workflow`、`/browser`、`/automation`、`/schedule`）、求助、会话管理、自定义、CLI 配置与账号等分组，并标明每条命令支持的形态。其中 `/boost` 与 `/teamwork` 仅限付费方案，`/swarm` 与 `/run-workflow` 所有方案可用，`/codesearch` 已从 CLI 移除。用户、工作区与已安装插件的 skills 会以 `/<skill-name>` 出现在 `/` 菜单中，插件 skill 不带插件前缀，且 skill 不能覆盖内置系统命令或 `/plugin`；可在 `SKILL.md` frontmatter 设置 `disable-slash-command: true` 将其隐藏但仍允许 agent 自动发现使用。单个提示中可用空格或换行串联多个前导斜杠命令，按输入顺序激活。

**保留理由**：提供跨 App、CLI、Web 与 IDE 扩展的斜杠命令总表及各命令的方案门槛，并记录 skill 斜杠入口、隐藏开关和多命令串联规则。

---

斜杠命令概览

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）、Antigravity IDE

斜杠命令是智能体工作流和工具的快捷方式。在 **Antigravity App** 或 **Antigravity CLI** 的提示词框中输入 `/` 打开命令菜单，继续输入即可筛选。

下面的命令按你想做的事情分组，每个都链接到其指南。**Available on** 列出你可以在哪里使用：Antigravity App（App）、Antigravity CLI（CLI）、Antigravity Web（Web）或 IDE 扩展。除非另有说明，IDE 扩展指 VS Code、Visual Studio 和 Eclipse。独立的 Antigravity IDE 与 VS Code 扩展具有相同的命令。

关于键盘快捷键、CLI 启动标志和单页快速参考，参见[命令速查表](https://antigravity.google/docs/cheatsheet)。关于每条 CLI 命令（包括 `/clear`、`/help` 和 `/model` 等实用工具），参见 [CLI 命令](https://antigravity.google/docs/cli/reference)。

## 构建前先规划

在智能体更改任何代码之前先商定方法。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/plan`](https://antigravity.google/docs/plan) | 在做出任何编辑之前探索代码库、澄清需求，并起草可审阅的实现计划。 | App、CLI、IDE 扩展（所有编辑器） |
| [`/grill-me`](https://antigravity.google/docs/commands/grill-me) | 在智能体开始工作之前，一次一个问题地采访你，每个问题都带一个推荐答案。 | App、CLI、IDE 扩展 |

例如：

```prompt
/plan Refactor our authentication middleware to support OIDC token verification with JWKS caching
```

要把访谈变成计划，两者一起使用：`/plan /grill-me <task>`。

## 委派工作

给智能体更多自主权、更深的推理、更多智能体、一个浏览器或一个日程。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/goal`](https://antigravity.google/docs/commands/goal) | 持续工作，不暂停等待确认，直到目标被验证完成。 | App、CLI、IDE 扩展 |
| [`/boost`](https://antigravity.google/docs/boost) | 对困难 bug、竞态条件和算法运行多智能体深度推理。仅限付费方案。 | App、CLI、IDE 扩展 |
| [`/swarm`](https://antigravity.google/docs/swarm) | 把任务分配给具名智能体和一个验证者，它们在一个共享留言板上协调。所有方案。 | App、CLI、Web |
| [`/teamwork`](https://antigravity.google/docs/teamwork) | 为多日项目、迁移和研究启动一个智能体团队。仅限付费方案。 | App、CLI、IDE 扩展 |
| [`/run-workflow`](https://antigravity.google/docs/dynamic-workflows) | 编写并运行一个脚本，以并行和串行阶段编排许多智能体。所有方案。 | App、CLI |
| [`/browser`](https://antigravity.google/docs/commands/browser) | 把 UI 测试、截图和 Web 检查交给浏览器子代理，在 App 的内置浏览器或 Chrome 中进行。 | App、CLI、IDE 扩展 |
| [`/automation`](https://antigravity.google/docs/commands/automation) | 设置一个重复的后台任务，你在 Automations 标签页中管理它。 | App、Web |
| [`/schedule`](https://antigravity.google/docs/commands/schedule) | 稍后在同一个对话中唤醒智能体，一次或按重复日程。 | App、CLI、IDE 扩展 |

要在 `/boost`、`/swarm` 和 `/teamwork` 之间选择，参见[在 Swarm、Teamwork、Boost 和子代理之间选择](https://antigravity.google/docs/swarm#choose-between-swarm-teamwork-boost-and-subagents)。

例如：

```prompt
/schedule "0 9 * * 1-5" Run git fetch, prune stale local branches, and summarize pending PR reviews.
```

```prompt
/browser Open http://localhost:3000/dashboard, verify that the analytics charts render, and capture a screenshot.
```

## 获取帮助

提出一个旁支问题、搜索你的代码、与智能体对话或口述、获取可视化解释，或询问如何使用 Antigravity。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/btw`](https://antigravity.google/docs/commands/btw) | 在对话的只读分叉中回答一个旁支问题，不打断智能体，也不增加其历史。 | App、CLI、IDE 扩展 |
| [`/codesearch`](https://antigravity.google/docs/cli/commands/codesearch) | 已从 Antigravity CLI 移除；请改为让智能体搜索你的工作区。 | CLI |
| [`/voice`](https://antigravity.google/docs/cli/commands/voice) | 在语音模式下与智能体大声交谈，或用实时转录口述提示词。 | CLI |
| [`/generative_ui`](https://antigravity.google/docs/commands/generative-ui) | 在侧边面板或对话中内联构建交互式小部件，例如图表、图形或讲解器。 | App |
| [`/antigravity-guide`](https://antigravity.google/docs/commands/antigravity-guide) | 根据官方文档回答关于使用和配置 Antigravity 的问题。 | App、CLI |

例如：

```text
/btw Which file did you say defines the UserSession interface?
```

## 审查和管理会话

检查更改、压缩或查看上下文使用情况、重新打开过去的对话，并监控正在运行的智能体。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/diff`](https://antigravity.google/docs/cli/commands/diff) | 在交互式差异查看器中显示工作区更改、提交历史和智能体的轮次。 | CLI |
| [`/compact`](https://antigravity.google/docs/commands/compact) | 把目前为止的对话总结为一个检查点，以释放模型上下文窗口中的空间。 | App、CLI |
| [`/context`](https://antigravity.google/docs/cli/commands/context) | 显示对话使用了模型上下文窗口的多大比例。 | CLI |
| [`/resume`](https://antigravity.google/docs/cli/commands/resume) | 查找并重新打开过去的对话。 | CLI |
| [`/agents`](https://antigravity.google/docs/cli/commands/agents) | 在自定义智能体之间切换，并监控后台子代理。 | CLI |

例如：

```prompt
/compact Keep the API schema findings, and now add integration tests for the handler.
```

## 自定义智能体

教智能体你的工作方式，并添加新能力。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/learn`](https://antigravity.google/docs/commands/learn) | 通过你批准的提案，把会话中的纠正转化为规则或 skills。 | App、CLI、IDE 扩展 |
| [`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations) | 加载自定义参考，以便智能体创建、修复或解释规则、skills、插件、钩子和 MCP 服务器。 | App、CLI、IDE 扩展 |
| [`/mcp-app-development`](https://antigravity.google/docs/commands/mcp-app-development) | 加载 MCP Apps 开发指南，以便智能体构建、设置主题、打包或调试交互式 MCP App 插件。 | App |
| [`/plugin`](https://antigravity.google/docs/plugins) | 管理你的插件并浏览 Marketplace。 | App、CLI、IDE 扩展 |

## 配置 CLI

调整 Antigravity CLI 的推理方式、权限请求方式和外观。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/permissions`](https://antigravity.google/docs/cli/commands/permissions) | 在交互式面板中管理智能体的权限规则。 | CLI |
| [`/effort`](https://antigravity.google/docs/cli/commands/effort) | 设置模型花费多少推理努力，在速度和深度之间权衡。 | CLI |
| [`/statusline`](https://antigravity.google/docs/cli/commands/statusline) | 打开或关闭状态栏，或设置渲染它的命令。 | CLI |
| [`/title`](https://antigravity.google/docs/cli/commands/title) | 打开或关闭实时终端窗口标题。 | CLI |

## 账号和更新

查看你的配额和积分，并了解 CLI 中的新内容。

| 命令 | 做什么 | 适用于 |
| :-- | :-- | :-- |
| [`/usage`](https://antigravity.google/docs/cli/commands/usage) | 显示你已使用了多少模型配额。 | CLI、IDE 扩展（JetBrains、Android Studio、Zed、Xcode） |
| [`/credits`](https://antigravity.google/docs/cli/commands/credits) | 显示你的 AI 积分余额，并附有购买更多的链接。 | CLI |
| [`/changelog`](https://antigravity.google/docs/cli/commands/changelog) | 在终端中打开 Antigravity CLI 发布说明。 | CLI |

## 自定义和插件 skill 命令

用户、工作区和已安装插件的 [skills](https://antigravity.google/docs/skills)会自动以 `/<skill-name>` 的形式出现在 `/` 菜单中。插件 skill 直接使用其 skill 名称（`/<skill-name>`），没有 `/<plugin>:<skill>` 前缀。

当你调用 `/<skill-name>` 时，Antigravity 指示智能体读取并遵循该 skill 的 `SKILL.md` 指令。Skills 不能覆盖内置系统命令或 `/plugin`。

要从 `/` 菜单和 `/<skill-name>` 解析中隐藏某个 skill，同时保持它可供智能体自行发现和使用，请在其 `SKILL.md` 前置元数据（frontmatter）中设置 `disable-slash-command: true`：

```yaml
---
name: internal-helper
description: Formats error codes during code generation.
disable-slash-command: true
---
```

## 串联多个命令

你可以在单个提示词中组合多个前导斜杠命令（包括内置命令和 skills），用空格或换行分隔它们。Antigravity 按输入顺序解析并激活每个连续的命令，并把从第一个非命令词开始的一切视为你的提示词：

```prompt
/plan /grill-me Design the webhook retry queue for billing events
```

## 快速参考

## 后续步骤

* [命令速查表](https://antigravity.google/docs/cheatsheet)：键盘快捷键、CLI 启动标志、斜杠命令和自定义文件路径的单页快速参考。
* [CLI 命令](https://antigravity.google/docs/cli/reference)：每条 CLI 斜杠命令、键盘快捷键和命令行标志。
* [实现计划](https://antigravity.google/docs/implementation-plan)：审阅并批准 `/plan` 创建的计划。
* [规则](https://antigravity.google/docs/rules) 和 [Skills](https://antigravity.google/docs/skills)：`/learn` 保存智能体所学内容的地方。
* [插件](https://antigravity.google/docs/plugins) 和 [Marketplace](https://antigravity.google/docs/marketplace)：用 `/plugin` 查找并安装扩展。
