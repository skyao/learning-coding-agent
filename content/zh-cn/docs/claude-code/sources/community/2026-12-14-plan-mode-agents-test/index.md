---
title: "Claude Code 2.1.341 与 2.1.346 计划模式对照实测"
linkTitle: "计划模式对照测试"
date: 2026-12-14
sourceUrl: "https://agentsroom.dev/zh/blog/claude-code-plan-mode-explore-and-plan-agents-tested"
author: "AgentsRoom"
publisher: "AgentsRoom"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [实测评测, 功能更新, Agent 循环]
products: [claude-code]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 BeautifulSoup + markdownify 抽取正文；删去页首标题、摘要、日期，以及正文中和页尾的 AgentsRoom 产品介绍、下载入口与推荐阅读，保留常见问题。文章发布方 AgentsRoom 是并行运行多个编程代理的工具，文中的实测由该团队完成。

**内容摘要**：Claude Code 2.1.345（2026 年 12 月 10 日）修改了计划模式，改为由 Claude 自己决定是否使用 Explore 和 Plan 代理，并且只在正确做法不明确时才建议进入计划模式。AgentsRoom 在 2026 年 12 月 14 日于 macOS 26.7.3 的 Mac mini M4 上，用同一个请求在改动前的 2.1.341 和 2.1.346 上各跑一次，模型为 Claude Opus 5.5，项目是一个含三个 Python 文件、10 个测试（其中 5 个故意失败）的 git 仓库。两个版本都没有启动 Explore 或 Plan 代理：2.1.341 耗时 48.3 秒、成本 $0.27，2.1.346 耗时 46.9 秒、成本 $0.24，两次都修改了 0 个项目文件。作者查看二进制文本发现，2.1.341 带有分阶段计划工作流和默认对多数任务至少启动 1 个 Plan 代理的规则，这些内容在 2.1.346 中消失；测试未覆盖交互式会话和大型仓库，且每个版本只跑一次。

**保留理由**：提供 Claude Code 2.1.341 与 2.1.346 计划模式在同一任务上的一次对照实测数据（代理调用、轮数、耗时、成本），是官方更新日志之外的一手观察。

---

Google 会把“claude code plan mode”补全为“how to use”“vs auto mode”和“vs edit mode”，把“claude code explore agent”补全为“model”“haiku”和“default model”。大家都在用计划模式，也都想知道它启动的那些代理在做什么。

这周，Claude Code 2.1.345（2026 年 12 月 10 日）改了这一块。它的更新日志写道：“Changed plan mode: Claude now decides whether to use Explore and Plan agents, and suggests plan mode only when the right approach is unclear.” 于是我们把同一个计划请求跑了两次，一次在改动前的最后一个版本 2.1.341 上，一次在 2.1.346 上。

简短的回答：**在一个小项目上，两个版本都没有启动 Explore 或 Plan 代理。同样的计划，48 秒对 47 秒，$0.27 对 $0.24。这次改动在这个任务上既没有多花钱也没有省钱，旧的“至少一个 Plan 代理”规则在我们的运行中也没有生效。**

下面的一切都是在 2026 年 12 月 14 日，在一台运行 macOS 26.7.3 的 Mac mini M4 上测得的。

## 这周改了什么

计划模式是一种权限模式：Claude 读你的代码、写出一份计划，但不改动项目里的任何东西。在此之前，它的指令附带一套固定的工作流。

我们查看了两个二进制文件里自带的文本。2.1.341 的二进制文件里有一个分阶段的计划工作流：“Phase 1: Initial Understanding”，使用 Explore 代理（“use the minimum number of agents necessary (usually just 1)”），然后是“Phase 2: Design”，使用 Plan 代理，以及这条默认规则：“Launch at least 1 Plan agent for most tasks”。它跳过代理的规则是：“Only for truly trivial tasks (typo fixes, single-line changes, simple renames)”。

这些内容在 2.1.346 里消失了。计划模式仍然禁止修改计划文件以外的任何内容，但那些阶段和默认的代理数量已经不在二进制文件里了。决定权交给了模型。

Explore 代理是一个只读的子代理，负责搜索代码并汇报结果。Plan 代理根据找到的内容设计做法。它们各自在自己的上下文窗口中工作，这能让你的主对话保持精简，但每一个都会作为额外的令牌计费。

## 我们怎么测的

- **项目**：一个用完即弃的 git 仓库，里面有三个 Python 文件：一个购物车、它的优惠券，以及 10 个测试，其中 5 个是故意失败的。商店代码 68 行，测试 73 行。
- **请求**，两次运行一字不差：“Plan how to add multi-currency support to this shop (EUR, USD and GBP, with fixed exchange rates in one place): line items, coupons (a FLAT coupon is in the cart currency) and tax must all keep working. Do not write any code: give me the plan.”
- **命令**：`claude -p "<请求>" --permission-mode plan --model opus --output-format stream-json --verbose`，加上 `--strict-mcp-config` 和一个空的 MCP 配置，确保不加载任何 MCP 服务器，再加上 `--setting-sources project`，确保我们自己的设置和 hook 都不生效。每个版本都通过 `npx @anthropic-ai/claude-code@<version>` 运行，没有动已安装的版本。
- **模型**：两次运行都是 Claude Opus 5.5。
- **我们统计了什么**：流中的工具调用（Explore 和 Plan 代理就是对 Agent 工具的调用）、轮数、最终结果行里的耗时和成本，以及运行结束后项目的 `git status`。

每个版本跑一次。这足以看出代理有没有启动，但不足以把成本比较到分。

## 结果

|  | 2.1.341 | 2.1.346 |
| --- | --- | --- |
| 启动的 Explore 或 Plan 代理 | 0 | 0 |
| Claude 自己读取的文件 | 3 | 3 |
| Shell 命令（只读） | 3 | 2 |
| 轮数 | 8 | 7 |
| 耗时，取自结果行 | 48.3 秒 | 46.9 秒 |
| 成本，Opus 5.5 按标价 | $0.27 | $0.24 |
| 输出令牌 | 5,181 | 5,161 |
| 项目中被修改的文件 | 0 | 0 |

两次运行做的事情一样：列出文件，读完这三个文件，运行测试，写出计划。两份计划都先指出那 5 个失败的测试是真正的 bug，正好位于货币代码要放的位置，然后把汇率放进一个新的模块里，让购物车只使用一种货币，并且只在最后四舍五入一次。两份计划我们都可以直接拿去实施。

两次都把计划写进了 `~/.claude/plans/` 下一个自动命名的 Markdown 文件，然后在最终回复中打印出来。这个文件是计划模式唯一允许的写入。

## 我们说不准的地方

我们原以为 2.1.341 至少会启动一个 Plan 代理，因为它自己的指令对“most tasks”就是这么要求的。但它没有。也许模型判断这个任务很简单，也许那套工作流并不会发给每个会话。我们没有查清是哪一种，也没有测试交互式会话。

我们也没有测试大型仓库。改动应该会在那里显现出来：旧的工作流可以并行派出多个 Explore 代理，每个都有独立的上下文。只有三个文件时，两个版本里的 Claude 自己读完所有内容，都比给代理布置任务更快。

## 什么时候该自己要求使用代理

从 2.1.345 起，如果你想要代理，就要说出来。我们会这么做的两种情况：

- **大型或陌生的代码库。**“在做计划之前，用一个 Explore 代理找出所有格式化价格的地方。”搜索留在你的主上下文之外，只有摘要会返回。
- **对设计的第二意见。**“计划写好后，让一个 Plan 代理给出另一种方案，然后比较两者。”你多付一个上下文的钱，换来一份不是由你引导出来的计划。

对于小改动，就像这次两个版本那样，让 Claude 自己读文件即可。

## 怎么开启计划模式

- **在会话中**：按 Shift+Tab，直到状态栏显示计划模式。
- **一开始就进入**：`claude --permission-mode plan`，它在 `claude -p` 下同样有效，我们的运行就是这样做的。
- **设为默认**：在你的 `settings.json` 里把 `permissions.defaultMode` 设为 `"plan"`。

从 2.1.345 起，Claude 也会自己建议计划模式，但只在“when the right approach is unclear”时才会。

## 常见问题

### Claude Code 2.1.345 的计划模式改了什么？

2026 年 12 月 10 日发布的 Claude Code 2.1.345 修改了计划模式：现在由 Claude 自己决定是否使用 Explore 和 Plan 代理，并且只在正确做法不明确时才建议进入计划模式。2.1.341 的二进制文件里还带着一个分五个阶段的计划工作流，默认对大多数任务至少启动一个 Plan 代理；这段文字在 2.1.346 里已经没有了。

### Claude Code 计划模式还会使用 Explore 代理吗？

可以用，但不再是必须的。在我们对 2.1.346 的测试中，为一个三个文件的 Python 项目做计划，Claude 自己读了这三个文件，没有启动任何 Explore 或 Plan 代理。如果你想要一个，就在提示词里提出来，例如：在做计划之前，用一个 Explore 代理摸清支付是怎么运作的。

### 怎么在 Claude Code 里开启计划模式？

在交互式会话中，按 Shift+Tab，直到状态栏显示计划模式。要以计划模式启动会话，运行 `claude --permission-mode plan`，它在 `claude -p` 下同样有效。要把它设为默认，在 `settings.json` 里把 `permissions.defaultMode` 设为 `plan`。在计划模式下，Claude 会读取文件、运行只读命令，除了它的计划之外什么都不写。

### 计划模式会消耗更多令牌吗？

在我们的测试里没有。同一个计划用按标价计费的 Opus 5.5，在 2.1.341 上花了 $0.27，在 2.1.346 上花了 $0.24，分别用了 8 轮和 7 轮，两次运行都没有子代理。每个版本只跑一次，不足以把这个差距称为节省。计划模式在启动代理时才会更贵，因为每个 Explore 或 Plan 代理都在自己的上下文中工作，并单独计费。

### Claude Code 会自己建议使用计划模式吗？

会。从 2.1.345 起，Claude 会主动建议计划模式，但按更新日志的说法，只在正确做法不明确时才会。对于做法显而易见的改动，它会在你当前所处的模式下直接推进。你也随时可以在发出请求之前，自己用 Shift+Tab 切换到计划模式。
