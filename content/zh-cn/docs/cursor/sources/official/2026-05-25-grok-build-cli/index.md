---
title: "Grok Build 早期 beta 发布"
linkTitle: "Grok Build beta"
date: 2026-05-25
originalTitle: "Introducing Grok Build"
sourceUrl: "https://grok.com/news/grok-build-cli"
reprintUrl: "https://web.archive.org/web/20261209214823/https://grok.com/news/grok-build-cli"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 多智能体]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:48:23 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:48:23 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去页面中脚本渲染的终端界面演示与文末的安装引导。

**内容摘要**：Grok Build 推出早期 beta，定位为面向专业软件工程和复杂编码工作的新编程智能体，现已向所有 SuperGrok 和 X Premium Plus 订阅者开放，安装后登录账号即可使用。复杂任务可从 plan mode 开始，用户可批准计划、评论单个步骤或重写整个计划，批准后每项更改以清晰的 diff 呈现。现有 AGENTS.md、plugins、hooks、skills 和 MCP servers 均可直接使用，在仓库中启动即可采用既有约定。对于更大任务，Grok Build 将工作委派给并行运行的专用子智能体，并支持深度 worktree 集成，可在各自 worktree 中启动子智能体。无头模式（`-p`）可在脚本和自动化中运行智能体，并提供完整 ACP 支持以构建机器人和智能体编排应用；可通过 `/feedback` 向团队发送 bug、请求和反馈。

**保留理由**：说明早期 beta 的开放范围、计划审查、并行子智能体与 worktree、无头模式及 ACP 支持。

---

今天我们推出 Grok Build 的早期 beta，这是一个面向专业软件工程和复杂编码工作的强大新编程智能体（coding agent）。

现已在所有 SuperGrok 和 X Premium Plus 订阅者中开放。使用一条命令安装 Grok Build，并用你的账户登录：

## [制定计划、审查、批准](#plan-review-approve)

对于复杂任务，在 plan mode 中启动 Grok Build。你可以在执行开始前批准计划、评论单个步骤或完全重写计划。计划获批后，每项更改都会以清晰的 diff 呈现。

## [与你已有的工具配合使用](#works-with-what-you-already-use)

你的 AGENTS.md、插件（plugins）、钩子（hooks）、技能（skills）和 MCP 服务器（MCP servers）都可开箱即用。在仓库中启动 Grok Build，它就会立即采用你的约定。

## [并行工作的子智能体](#subagents-that-work-in-parallel)

对于更大的任务，Grok Build 将工作委派给并行运行的专用子智能体（subagents）。Grok Build 还支持深度 worktree 集成，你可以让子智能体在各自的 worktree 中启动。

## [为适配你的工作流而构建](#built-to-fit-your-workflow)

无头模式（Headless mode，`-p`）让你可以轻松地在脚本和自动化中运行智能体。Grok Build 还提供完整的 ACP 支持，用于构建你自己的机器人和智能体编排应用。

## [今天就试用](#try-it-today)

这是一个早期 beta，你的反馈是让它变得更好的最快方式。在 Grok Build 中输入 `/feedback`，即可将 bug、请求和感想直接发送给团队。

SuperGrok 和 X Premium Plus 订阅者可以使用上面的命令安装 Grok Build，并开始构建。如果你还没有 SuperGrok，请[在此升级](https://grok.com/supergrok?referrer=grok-build) — 我们很期待看到你创造的作品。
