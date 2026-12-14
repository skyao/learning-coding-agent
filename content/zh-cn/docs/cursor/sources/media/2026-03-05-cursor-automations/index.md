---
title: "Cursor 推出自动化：由事件触发的常驻智能体"
linkTitle: "自动化上线"
date: 2026-03-05
originalTitle: "Cursor is rolling out a new kind of agentic coding tool"
sourceUrl: "https://techcrunch.com/2026/03/05/cursor-is-rolling-out-a-new-system-for-agentic-coding"
author: "Russell Brandom"
publisher: "TechCrunch"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [功能更新, 多智能体, 协作流程]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 TechCrunch 文章页，用 extract.py 抽取；删去文末的 Topics 标签、作者简介与「Most Popular」推荐列表。文中嵌入的一条 Cursor 官方推文保留为引用块。已翻译。

**内容摘要**：TechCrunch 报道 Cursor 于 2026-03-05 推出 Automations：智能体可由代码库变更、Slack 消息或定时器自动触发，不再全部由人逐次发起提示。文章引用 Cursor 异步智能体工程负责人 Jonas Nelle 的说法，认为人并未退出流程，只是不再总是发起者，需要时会被拉进审批。文中以 Bugbot 为例说明「花更多 token 找更难的问题」的思路，并称 Cursor 内部每小时运行数百个 automations，用途超出代码评审，例如 PagerDuty 告警触发智能体通过 MCP 查询服务器日志。报道还提到 Cursor 的年化收入已超过 20 亿美元、三个月翻倍（引自 Bloomberg 前一周的报道），以及 Ramp 数据显示 Cursor 在生成式 AI 客户中约占 25% 份额。

**保留理由**：Automations 的首篇一手报道，给出上线日期、触发方式、内部使用量与负责人的说法，可与官方公告和更新日志对照。

---

Cursor 正在推出一类新的 agentic 编程工具

随着 agentic 编程普及，软件工程师的工作生活变得令人眼花缭乱地复杂。一个工程师可能同时监督数十个编程 agent，按需启动和引导不同的流程。

需要跟踪的东西太多了，而人类工程师的注意力很快成了限制性资源。

周四，Cursor 推出了一款旨在控制这种混乱的新工具。这套新系统名为 Automations（自动化），为用户提供了一种在编程环境中自动启动 agent 的方式，触发条件可以是代码库中新增的内容、一条 Slack 消息或一个简单的定时器。按 Cursor 的描述，这是一种审查和维护 agentic 工具所创建的所有新代码的方式——而无需同时跟踪数十个 agent。

在最基本的层面上，Automations 是工程师摆脱定义大多数基于 agent 的工程工作的「提示—监控」动态的一种方式。Cursor 的 Automation 框架让你不用人手输入提示词来启动 agent，而是自动启动 agent，并在需要时把人类拉进来。

「这并不是说人完全不在流程里，」Cursor 负责异步 agent 的工程主管 Jonas Nelle 在接受 TechCrunch 采访时说，「而是他们不总是发起者。他们是在这条传送带的恰当节点上被叫进来的。」

> 我们正在推出 Cursor Automations，用来构建常驻 agent。[pic.twitter.com/uxgTbncJlM](https://t.co/uxgTbncJlM)
>
> — Cursor (@cursor\_ai) [2026 年 3 月 5 日](https://twitter.com/cursor_ai/status/2029604182286856663?ref_src=twsrc%5Etfw)

一个早期的例子是 [Bugbot](https://cursor.com/docs/bugbot)，这是 Cursor 长期存在的一项功能，团队将其视为更广泛的 Automation 系统的前身。Bugbot 系统在工程师每次向代码库添加内容时被触发，审查新代码中的 bug 和其他问题。使用 Automations，Cursor 得以将该系统扩展到更复杂的安全审计和更彻底的评审。

「这种想得更深、花更多 token 去找更难问题的思路，真的很有价值，」工程负责人 Josh Ma 说。

Cursor 估计它每小时运行数百个 automation，远远超出简单的代码评审。该系统还用于事件响应，PagerDuty 事件会启动一个 agent，让它通过 MCP 连接立即查询服务器日志。另一个独立的 automation 在 Cursor 的公司 Slack 中提供代码库变更的每周摘要。

「抽象地说，任何 automation 启动的事情，人本来也可以启动，」Nelle 说，「但通过让它自动化，你改变了模型在代码库中能有效完成的任务类型。」

这套新系统推出之际，agentic 编程领域竞争激烈，[OpenAI](https://techcrunch.com/2026/02/12/a-new-version-of-openais-codex-is-powered-by-a-new-dedicated-chip/) 和 [Anthropic](https://techcrunch.com/2026/03/03/claude-code-rolls-out-a-voice-mode-capability/) 在过去一个月都对各自的 agentic 编程工具做了重大更新。

[Ramp 数据](https://ramp.com/vendors/cursor)显示，Cursor 的市场份额自 5 月以来保持稳定，约 25% 的生成式 AI 客户以某种形式订阅了 Cursor。

不过，agentic 编程领域的整体增长使该公司收入以惊人的速度持续增长。[本周早些时候](https://www.bloomberg.com/news/articles/2026-03-02/cursor-recurring-revenue-doubles-in-three-months-to-2-billion)，Bloomberg 报道 Cursor 的年收入已增长到超过 20 亿美元，在过去三个月里翻了一倍。
