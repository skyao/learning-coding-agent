---
title: "OpenCode 2.0"
linkTitle: "OpenCode 2.0"
date: 2026-10-12
originalTitle: "OpenCode 2.0"
sourceUrl: "https://anoma.ly/notes/opencode-2-0/"
altUrls: []
publisher: "Anomaly"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 扩展机制, 多智能体, 上下文工程]
products: [opencode]
---

{{< source-info >}}

**收录说明**：取自 Anomaly 团队官方笔记站 anoma.ly 的正文。该页把文字拆成逐词 span 排版，用脚本按词还原为文本，行内链接保留，装饰性图示与上标脚注未保留。

**内容摘要**：2.0 把原本只在高级用户手中使用的 client/server 模型变成默认形态：server 自动作为单个后台进程运行，TUI、Web 界面和桌面应用都连同一个进程，`@opencode/client` 可自动发现本地服务，也可用 `opencode api` 调用，或通过 `/pair`、`opencode pair` 开放给其他主机。API 从零重写，OpenCode 会调用自己的 API 做「把当前会话移入 git worktree」这类事，新客户端包提供 vanilla JavaScript 与 Effect 两套客户端。Code Mode 在 `@opencode/codemode` 中实现极简 JavaScript 解释器，把 MCP server 或 OpenAPI 端点转成脚本里可调用的函数，无需 Node.js VM 或 QuickJS，单次往返即可串联多个工具调用；2.0 中所有 MCP server 默认启用 codemode，因此可添加上千个而上下文膨胀很小。新增后台子 agent（主 agent 派出工作后继续）和后台 shell 命令（可异步调用、完成时通知，也可用快捷键把前台任务移到后台）；1.0 的插件系统被重做，几乎所有 2.0 功能都以内部插件实现，共 80+ 个，TUI 插件从实验转为稳定，所有内容支持热重载。

**保留理由**：记录 2.0 的架构级改动（单后台服务、Code Mode 把 MCP 与 OpenAPI 转成脚本函数、后台子 agent 与后台 shell）及破坏性变更清单，是判断 harness 取舍与演进方向的直接依据。

---

OpenCode 2.0 是一次重大改造。它汲取了数百万日常用户的经验，打造出一个能够适应智能体（agent）所需一切的灵活系统。新功能、性能改进和 bug 修复相当多，但以下是一些对用户影响较大的变化。

## 服务

从一开始，OpenCode 就采用了客户端/服务器（client/server）模型。然而，它并非默认利用这一点，而主要供高级用户使用。

在 2.0 中，这个服务器现在会自动作为你机器上的单个后台进程运行。当你打开 TUI、Web 界面或桌面应用时，它们都在与同一个中央进程通信。

如果你使用编程客户端 `@opencode/client` 编写自己的脚本，它们会自动发现本地服务并直接工作。这对定时任务特别有用。你也可以通过 CLI 使用 `opencode api` 命令调用它。

你可以将它暴露给其他主机，并运行 `/pair` 或 `opencode pair` 将其连接到其他应用。我们正在开发利用这一流程的原生应用。

## API

随着我们和全世界共同学习智能体是什么以及应该是什么，旧 API 随意地生长。它很糟糕。

我们从零开始，审视了每天使用 OpenCode 的数百万用户中各种奇特的用例。它现在几乎支持你需要做的任何事情。

OpenCode 也了解自己的 API，并会调用它来做有用的事情，例如在开始新工作时把当前会话移入 git worktree。

我们还发布了一个新的客户端包 `@opencode/client`，其中包含用于 vanilla JavaScript 和 Effect 的客户端。

```
import { OpenCode } from "@opencode/client"
import { Service } from "@opencode/client/service"

const endpoint = await Service.ensure()
const client = OpenCode.make({
  baseUrl: endpoint.url,
  headers: Service.headers(endpoint),
})

const session = await client.session.create({
  location: { directory: process.cwd() },
})

await client.session.prompt({
  sessionID: session.id,
  text: "Review the current changes",
})
```

## Code Mode

模型喜欢写代码，OpenCode 2.0 比任何其他编码智能体都更充分地利用这一点。我们在 `@opencode/codemode` 包中构建了一个极简的 JavaScript 解释器。

这个包接收 MCP 服务器或 OpenAPI 端点，将它们转换为智能体可以在脚本中调用的函数。它可以原生运行这些脚本，无需 Node.js VM 的复杂性，也无需嵌入 QuickJS 之类的复杂方案。

这让你的智能体可以编写脚本，做诸如调用一个工具、对结果进行映射再调用另一个工具之类的事情。只需单次往返，而不是逐个调用。

2.0 中的所有 MCP 服务器默认都启用 codemode。这意味着你可以添加一千个 MCP 服务器而上下文膨胀很小，你的智能体会发现并组合它们来完成任务。

## 后台任务

最新一批模型非常擅长编排，而让它们充分表达这种能力对 harness 来说很重要。

首先，我们添加了后台子智能体（subagent）。这允许主智能体把一些工作派发给另一个智能体，同时继续自己的工作。

这会自动发生，但你也可以手动触发——甚至使用不同的模型。它让你可以做一些事情，比如「启动一个后台 fable 子智能体来审查这段代码」，同时你继续输入提示词。

其次，我们添加了后台 shell 命令。shell 工具可以异步调用，因此长时间运行的工作不必阻塞主智能体。完成后它会收到通知。

如果任何前台 shell 命令或子智能体耗时超出预期，你可以按一个快捷键将它们移到后台，以便继续输入提示词。

## 插件

尽管 OpenCode 1.0 有了插件系统，但它从未得到应有的重视。为了纠正这一点，我们迫使自己将几乎所有 OpenCode 2.0 功能都作为内部插件实现，现在已有 80+ 个。这保证了 Plugin API 得到良好维护。

我们还将 TUI 插件从实验性提升为稳定。由于一切都由 OpenTUI 驱动，你几乎可以构建任何东西。下面是一个毫无用处的示例。

我们还花了很多时间确保 OpenCode 2.0 中的所有内容都能热重载。因此它可以在会话中途为自己写一个插件并立即使用——我们在[之前的博客文章](../opencode-reloaded)中介绍了这一设计。

你可以让 OpenCode 构建你想要的任何插件，它知道怎么做。但如果你确实想阅读文档，可以在[这里](https://opencode.ai/v2/docs/build/plugins)找到。

## SDK

OpenCode 现在还可以作为库与 `@opencode/sdk` 包一起使用。这正是驱动我们 CLI 的同一份代码。

这意味着你可以裁剪它，制作你自己的 OpenCode 变体，运行在服务器上或 Durable Objects 等专用环境中。然后你可以从任何 OpenCode 客户端连接到它，因为它使用标准的 OpenCode 服务器协议。

它还有一个可选的基于 Effect 的 API。

这个 API 仍处于开发中，因为情况还在变化，但你可以[已经使用它](https://opencode.ai/v2/docs/build/sdk)。

## 升级

要升级 CLI，请确保你使用的是最新的 1.x 版本，然后运行 `opencode upgrade --major`。

要升级桌面应用，请从[这里](https://opencode.ai/download)下载最新版本。

有一些破坏性变更。

- 1.0 插件在 2.0 中无法工作

- 服务器 API 完全不同

- `tui.json` 配置移到 `json`（译注：原文为 "tui.json config is moved to json"）

还有很多其他变化，但它们是向后兼容的。值得让 OpenCode 查看[这份文档](https://opencode.ai/v2/docs/migrate-v1/)，以便它为你迁移内容。
