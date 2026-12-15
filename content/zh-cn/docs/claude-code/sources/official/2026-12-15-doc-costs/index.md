---
title: "文档：有效管理费用"
linkTitle: "管理成本"
date: 2026-12-15
originalTitle: "Manage costs effectively"
sourceUrl: "https://code.claude.com/docs/en/costs"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 商业与规模, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 按 API token 消耗计费。原文给出企业部署的平均成本：每位开发者每个活跃日约 13 美元、每月 150–250 美元，90% 用户每个活跃日低于 30 美元。`/usage` 可在本地按列表价估算花费（设置 `modelPricing` 后改用组织合同费率），并展示会话 token 用量、缓存统计、计划用量归因和建议；`/clear` 会重置会话统计（v2.1.211 之前会持续累计）。组织侧可按 Teams/Enterprise 席位额度、Console workspace 消费限额或云厂商账单控制花费，并按团队规模设置 TPM/RPM；agent team 在计划模式下约消耗标准会话 7 倍的 token。降低用量的做法包括主动清理与压缩上下文、按任务选模型、减少 MCP 开销、用 hooks/skills 预处理、调整扩展思考、委派子代理等。

**保留理由**：提供成本追踪与组织花费管理方式，以及减少 token 用量的具体策略和参数。

---

有效管理费用

> 通过上下文管理、模型选择、扩展思考设置和预处理 hooks，跟踪 token 用量、设置团队支出上限并降低 Claude Code 成本。

Claude Code 按 API token 消耗计费。关于订阅计划定价（Pro、Max、Ultra、Team、Enterprise），见 [claude.com/pricing](https://claude.com/pricing)。每位开发者的成本差异很大，取决于模型选择、代码库大小以及使用模式（如运行多个实例或自动化）。

在企业部署中，每位开发者每个活跃日的平均成本约为 13 美元，每月约为 150–250 美元，90% 的用户每个活跃日的成本低于 30 美元。要估算你自己团队的支出，请先从一个小的试点小组开始，使用下面的跟踪工具建立基线，然后再扩大推广范围。

本页只涵盖 Claude Code 的用量：如何[跟踪你的成本](#track-your-costs)、[为你的组织管理费用](#manage-costs-for-your-organization)以及[减少 token 用量](#reduce-token-usage)。其他 Claude 产品的用量限制见 [Claude 帮助中心](https://support.claude.com)。

## 跟踪你的成本

### 使用 `/usage` 命令

> [!NOTE]
>
> `/usage` 中的 Session 区块显示 API token 用量，面向 API 用户。Claude Pro、Max 和 Ultra 订阅者的用量已包含在订阅中，因此会话成本数字与计费无关。订阅者在同一屏幕上会看到计划用量条、活动统计和用量明细。

在 Claude Code 提示符下运行 `/usage`，查看 **会话（Session）** 标题下当前会话的 token 用量。

Claude Code 会根据 token 计数按列表价在本地计算出美元数字，除非有 [`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing) 表生效。管理员会在组织的受管设置中设置该表，使数字使用你合同的费率；当该表生效时，`Estimated cost` 行会带有说明 `at your organization's configured rates`。该数字只是估算，权威账单见[为你的组织管理费用](#manage-costs-for-your-organization)。

```text
Estimated cost:        $0.55
Total duration (API):  6m 20s
Total duration (wall): 6h 33m 10s
Total code changes:    0 lines added, 0 lines removed
Usage by model:
   claude-sonnet-4-6:  1.2k input, 5.3k output, 940.0k cache read, 50.0k cache write ($0.55)
```

这些总计会在 `/clear` 启动新会话时重置，因此下一个会话的总成本从 0 美元开始。在 v2.1.211 之前，在 Claude Code 进程的整个生命周期内，它们会跨 `/clear` 持续累计。

对于按 1.1 倍[数据驻留费率（data residency rate）](https://platform.claude.com/docs/en/about-claude/pricing#data-residency-pricing)计费的 Claude API 响应，Claude Code 会在会话成本数字中把该响应 token 的列表价乘以 1.1。相同的总额也会出现在[状态行的成本字段](https://code.claude.com/docs/en/statusline.md#cost-and-duration-tracking)中，而且乘以 1.1 后的数字也会计入 [`--max-budget-usd`](https://code.claude.com/docs/en/cli-reference#cli-flags)。

#### 提示词缓存统计

在主对话的第一次 API 响应之后，Claude Code 还会在 Session 区块中添加一行 `Prompt cache (main)`，总结该会话的[提示词缓存（prompt cache）](https://code.claude.com/docs/en/prompt-caching.md)使用情况：请求数、由缓存提供的输入 token 占比、缓存未命中数，以及缓存当前是否处于预热状态。需要 Claude Code v2.1.251 或更高版本。

```text
Prompt cache (main):   14 requests · 91% of input tokens from cache · 2 misses (last 6m 10s ago, 310.2k tokens re-cached) · 1 expected rebuild (compaction or tool-result clearing) · warm (1h TTL, last activity 40s ago)
```

该行中的未命中、预期重建以及预热或冷却部分含义如下：

* **未命中（Misses）**：重新处理了缓存已持有内容的请求，附带最后一次未命中的时间，以及这些请求写回缓存多少 token。[使缓存失效的操作](https://code.claude.com/docs/en/prompt-caching.md#actions-that-invalidate-the-cache)列出了常见原因。当 Claude Code 能识别出最后一次未命中的可能原因时，该行也会写出它，例如 `likely cause: tool definitions changed`。可能原因文本需要 Claude Code v2.1.260 或更高版本。
* **预期重建（Expected rebuilds）**：当 Claude Code 自己刚刚重写了对话时，无论是通过[压缩](https://code.claude.com/docs/en/prompt-caching.md#compacting-the-conversation)还是从上下文中清除旧的工具结果，它会把同类的未命中改计为预期重建。只有至少发生过一次预期重建后，这部分才会出现。
* **预热或冷却（Warm or cold）**：缓存前缀是否仍在其[缓存生命周期](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime)内，并显示当前生效的 TTL。缓存冷却时，该行显示会话空闲了多久。当没有任何响应报告过缓存 token 时，该行末尾改为显示 `no prompt caching reported by the API`。

这些计数来自 API 响应中的缓存 token 字段，因此该行在每个提供商和网关上都能工作。它只涵盖主对话，不包括子代理。`/clear` 会随 Session 区块的其余部分一起重置它。

状态行脚本可以从 [`prompt_cache` 对象](https://code.claude.com/docs/en/statusline#prompt-cache-fields)读取相同的数字。

#### 计划用量明细

在 Pro、Max、Ultra、Team 或 Enterprise 计划上，`/usage` 还会显示哪些内容计入你的计划限制的明细，并附上建议：

* **归因（Attribution）**：最近用量归因到技能、子代理、插件和各个 MCP 服务器，每项显示为总量的百分比。MCP 服务器的份额只计入消耗了其某个工具结果的请求。在 v2.1.222 之前，只要调用过一次某个 MCP 服务器，Claude Code 就会把之后每个请求都归因到该服务器，从而高估其份额。
* **建议（Recommendations）**：建议的更改，每行一条。每行以你最近用量中的一个份额开头，至少 10%，例如 `25%  Trim ~/code/api/CLAUDE.md · 49k tokens per request`。
  * **如何理解份额**：它告诉你该行适用于你多少用量，而不是这项更改能节省多少。一个请求可能计入多行，因此份额合计可能超过 100%。
  * **如何应用建议**：要让 Claude Code 应用它能够应用的项，见[使用 fix 快捷键应用建议](#apply-recommendations-with-the-fix-shortcut)
* **循环（Loops）**：最近运行过的最耗 [`/loop` 或其他会话级计划任务](https://code.claude.com/docs/en/scheduled-tasks)各占一行，按总 token 数排序，并给出其余任务的数量。需要 Claude Code v2.1.242 或更高版本。
  * **每行报告什么**：任务触发的频率、运行了多少次、其总 token 和每次运行的 token，以及上次运行的时间
  * **停止并重新创建的循环**：Claude Code 以任务的提示词作为行的键，因此你停止后重新创建的循环仍算同一行

按 `d` 或 `w` 在最近 24 小时与最近 7 天之间切换。这些数字是近似值，根据本机上的本地会话历史计算，因此来自其他设备或 claude.ai 的用量不包含在内。

在 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md#check-account-and-usage)中，归因份额和建议会出现在 Account & usage 对话框中，带有 Day 和 Week 切换开关，但不包含 Loops 行。

#### 使用 fix 快捷键应用建议

当 `/usage` 页脚显示类似 `f to fix 2 of 3` 的提示时，按 `f` 可让 Claude Code 对它能够处理的建议采取行动。`f` 快捷键需要 Claude Code v2.1.305 或更高版本。

1. 当前正在进行的任何轮次结束后，Claude Code 会运行每一行中显示的、前面没有 `run` 的 [`/effort`](https://code.claude.com/docs/en/model-config#adjust-effort-level) 命令。
2. 随后 Claude 会收到一条提示词，为它能够处理的其他每一行各包含一个步骤。该提示词要求 Claude 在做出每项更改之前先向你展示。

要查看按下 `f` 对你每一行会做什么，在第一列中找到该行的形态：

| 行形态 | 示例行 | 按下 `f` 时 |
| :- | :- | :- |
| 以 `/effort` 命令结尾，且前面没有 `run` | `40%  Switch from max to high effort · /effort high` | Claude Code 运行该命令 |
| 以 `run` 和一条命令结尾 | `30%  Compact before you step away · run /compact` | 该行不会发生任何事。请在 Claude Code 提示符下自行运行该命令 |
| 以其他任何内容结尾 | `25%  Trim ~/code/api/CLAUDE.md · 49k tokens per request` | 其中一些行会在提示词中得到一个步骤，其余行则不会发生任何事。如果 Claude 没有向你展示某行的更改，请自行遵循该建议 |

在 `f to fix 2 of 3` 中，第一个数字统计按下 `f` 时 Claude Code 会处理的行数，第二个数字统计显示出来的行数。不含 `of` 的提示（如 `f to fix both`）表示 Claude Code 会处理显示出来的所有行。

当 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 已连接时，页脚不显示 `f` 提示。如果按下 `f` 会关闭 `/usage` 并显示 `Nothing was sent. Turn off Remote Control to use fixes.`，说明在 `/usage` 打开期间 Remote Control 连接上了。要再次使用 `f`，请[断开 Remote Control](https://code.claude.com/docs/en/remote-control.md#check-connection-status)，然后在 Claude Code 提示符下运行 `/usage` 并再次按 `f`。

#### 查看你的用量额度支出

只要[用量额度（usage credits）](#add-usage-credits-to-your-subscription)开启，`/usage` 也会显示一行用量额度。该行显示什么取决于你的计划：

* **Pro、Max 和 Ultra**：你当月的支出；如果你设置了月度支出上限，则会对照该上限显示。当未设置上限时，该行显示 `Unlimited`，且不显示支出数字。
* **Team 和 Enterprise**：你自己的当月支出，对照你组织设置的任何适用于你的[限制](#claude-for-teams-and-enterprise)显示。覆盖整个组织的限制不会出现在该行中。当你没有自己的限制时，该行只显示支出，旁边没有限制。对你而言用量额度关闭时，`/usage` 不显示用量额度行。

当你有支出上限时，只要用量额度开启，该行就会立即出现，并在你首次花费用量额度之前显示 0%。在 v2.1.236 之前，`/usage` 仅在 Pro、Max 和 Ultra 计划上显示该行，而且带有支出上限的行会在你尚未花费之前保持隐藏。

#### 用量请求失败时

当请求计划限制失败时——最常见的原因是用量端点被速率限制——`/usage` 会显示本机在过去 60 分钟内加载的最近一次用量条，并附带一条 `Showing last-known usage` 说明，注明该数据是多久前获取的。按 `r` 重试；重试成功后，最新数据会替换最近已知的用量条。如果过去 60 分钟内没有快照，`/usage` 会报告用量端点被速率限制，并提供相同的重试快捷键。在 v2.1.208 之前，如果会话尚未加载过用量，被速率限制的请求总是显示错误且没有用量条。

`/usage` 中出现类似 `rate limited until 3:14am` 的消息，意味着 Claude Code 在该时间之前无法再次获取你的计划限制，并不意味着你使用 Claude 的工作受到限制。如果你提前按 `r`，预计会看到同样的消息。在该时间之后再按 `r` 可获取新数据。

### 读取加载指示器旁的 token 计数

当 Claude 在主对话中工作时，加载指示器旁的那一行可能以已用时间和 token 计数结尾，例如 `Deciphering… (10m 27s · ↓ 5.5k tokens)`。这是当前轮次到目前为止已产生输出的实时近似计数。当有输出到达或工具运行时，计数旁的箭头指向下方。

* **涵盖什么**：该轮次产生的输出，例如 Claude 流式返回的文本和工具调用、其思考，以及在前台（foreground）运行的[子代理](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)的输出
* **不包含什么**：Claude Code 发送给模型的内容，因此你的提示词、对话历史以及上下文的其余部分不会让它变化
* **何时重置**：每个轮次开始时，以及 Claude Code [压缩对话](https://code.claude.com/docs/en/prompt-caching.md#compacting-the-conversation)时
* **何时保持隐藏**：在输出开始到达之前、当该行太窄放不下它时，以及处于[屏幕阅读器模式](https://code.claude.com/docs/en/accessibility.md)时

它不会与 `/usage` Session 区块中的 `Usage by model` 输出数字一致，因为后者汇总的是整个会话而不是单个轮次。它也不同于[详细模式添加](https://code.claude.com/docs/en/statusline.md#notifications-share-the-status-line-row)的 token 计数，因为那个计数衡量的是你的上下文大小，而不是单个轮次的输出。

### 分析你的用量模式

运行 [`/insights`](https://code.claude.com/docs/en/commands#all-commands) 可获取一份关于你如何工作、而不是关于你用了多少 token 的报告。它会分析本机上你最近的会话，并生成一份 HTML 报告，涵盖你从事的工作内容、摩擦点（如被误解的请求或有 bug 的代码），以及更有效地使用 Claude Code 的建议。单次运行最多分析 200 个它之前未见过的新会话，并跳过非常短的会话。当有会话被排除时，报告标题会显示已分析的计数，括号中为总数，例如 `200 sessions (412 total)`。

当会话可以使用[自动模式（auto mode）](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)且你最近的会话大多在没有它的情况下运行时，报告还可以包含一个估计值，说明自动模式本来可以在这些会话中处理多少权限提示。

Claude Code 会把最新报告写入 `~/.claude/usage-data/report.html`，并在同一目录中保存每次运行带时间戳的副本，因此较早的报告不会被覆盖。Claude Code 按与其余会话数据相同的计划删除报告：启动时，它会删除早于 [`cleanupPeriodDays`](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically) 的文件，默认为 30 天。

你可以在任何计划、使用任何提供商运行 `/insights`。分析会通过与你常规会话相同的提供商和账号运行，消耗的 token 计入你的计划或 API 用量。来自其他设备和 claude.ai 的会话不包含在内。

### 为订阅添加用量额度

[用量额度（Usage credits）](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)让你可以超出计划用量限制继续工作。要管理它们，请先通过 `/login` 登录 claude.ai 订阅，再运行 `/usage-credits`；使用 API 密钥认证时该命令不可用。在自助式 Enterprise 组织、Enterprise 试用版以及通过 AWS Marketplace 计费的 Enterprise 组织中，该命令需要 Claude Code v2.1.248 或更高版本；更早的版本会以 [`Unknown command: /usage-credits`](https://code.claude.com/docs/en/errors#unknown-command) 拒绝它。它打开什么取决于你的角色：

| 你的角色 | `/usage-credits` 的作用 |
| :- | :- |
| Pro、Max 或 Ultra 订阅者 | 在浏览器中打开 claude.ai 上的 [**设置 > 用量**](https://claude.ai/settings/usage)。在其 **用量额度** 部分，你可以开启或关闭用量额度，并查看额度余额、本月支出和月度支出上限 |
| 有计费权限的 Team 或 Enterprise 成员 | 在浏览器中打开你组织的用量设置 [**组织设置 > 用量**](https://claude.ai/admin-settings/usage) |
| 没有计费权限的 Team 或 Enterprise 成员 | 请求你确认，然后向你组织的管理员发送请求。在 v2.1.211 之前，Claude Code 发送请求时没有确认步骤 |

对于没有计费权限的 Team 和 Enterprise 成员，确认步骤只出现在交互式会话中：在带有 `-p` 参数的非交互模式以及 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 中，该命令不会发送请求，而是告诉你在交互式会话中运行。

如果你在先前的请求仍在等待管理员时再次运行 `/usage-credits`，Claude Code 会告诉你请求已发送，而不会重复发送。管理员驳回你的请求后，再次运行该命令会发送新请求。在 v2.1.222 之前，被驳回的请求也会阻止新请求。

在 Pro、Max 和 Ultra 计划上，当你有剩余用量额度但达到支出上限时，Claude Code 会提示你提高或移除上限，而无需离开 CLI。如果服务器拒绝该更改，见[无法更新支出上限](https://code.claude.com/docs/en/errors.md#could-not-update-your-spend-limit)。

## 为你的组织管理费用

你拥有哪些控制手段取决于你的组织如何访问 Claude Code：Claude for Teams 或 Enterprise 计划、Claude Console，或云提供商。在 Teams 和 Enterprise 计划上，用量从每位成员的席位额度中扣除。在 Console 上和云提供商上，用量按 token 向你的组织计费。如果你的组织混合了多种登录方式，每位开发者按其认证所用的方式计量。

下表将每种设置对应到查看支出、限制支出以及拉取每用户数据的位置。在个人 Pro、Max 或 Ultra 计划上，你没有需要管理的组织，因此请跟踪你自己的用量额度支出，包括[快速模式（fast mode）](https://code.claude.com/docs/en/fast-mode.md#see-where-fast-mode-spend-appears)，方法见[为订阅添加用量额度](#add-usage-credits-to-your-subscription)。

| 你的设置 | 查看支出 | 限制支出 | 每用户报告 |
| :- | :- | :- | :- |
| [Claude for Teams 或 Enterprise](#claude-for-teams-and-enterprise) | [组织分析中的支出报告](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans) | 管理设置中的支出上限 | [支出报告 CSV](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans)；Enterprise 上可用 [Enterprise Analytics API](https://platform.claude.com/docs/en/api/admin/analytics) |
| [Claude Console（API）](#claude-console) | [Console Cost 页面](https://platform.claude.com/cost) | 工作区支出上限 | [Console 仪表板](https://platform.claude.com/claude-code)、[Claude Code Analytics API](https://platform.claude.com/docs/en/build-with-claude/claude-code-analytics-api) |
| [Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry](#cloud-providers) | 你的云计费控制台 | 你云平台的预算控制 | [OpenTelemetry](https://code.claude.com/docs/en/monitoring-usage.md) 或 [LLM 网关](https://code.claude.com/docs/en/llm-gateway) |

[OpenTelemetry 导出](https://code.claude.com/docs/en/monitoring-usage.md)在每种设置上都可用，并且是唯一一种将近实时的每用户 token 和成本指标流式送入你自己的可观测性技术栈的选项。

### 按合同费率报告支出

默认情况下，Claude Code 向开发者显示的所有成本数字都按列表价计算，因此如果你组织支付的是合同费率，`/usage`、状态行和 OpenTelemetry 中的数字与你的账单不符。要让它们一致，请将 [`modelPricing`](https://code.claude.com/docs/en/settings-reference#modelpricing) 受管设置设为你的费率。该设置改变的是 Claude Code 报告的内容，而不是 Anthropic 收取的费用。需要 Claude Code v2.1.242 或更高版本。

**1. 从合同中取得费率**

输入合同中每百万 token 的费率。Claude Code 不会从 Claude Console 获取这些费率，因此合同变化时请更新该设置。

**2. 编写该设置**

将 `multiplier` 设为小于 1（固定折扣）或大于 1（加价），在 `overrides` 下列出每个模型的四项按 token 费率，或两者都做。加价需要 Claude Code v2.1.271 或更高版本。[`modelPricing` 条目](https://code.claude.com/docs/en/settings-reference#modelpricing)给出了格式和一份可直接粘贴的示例。

**3. 通过受管设置部署**

将其作为[受管设置（managed settings）](https://code.claude.com/docs/en/managed-settings.md)下发：服务器管理的设置、MDM 策略、`managed-settings.json` 或[策略辅助程序](https://code.claude.com/docs/en/managed-settings.md#compute-the-policy-with-a-helper-program)。Claude Code 会忽略用户、项目和本地设置以及 `--settings` 中的该键。

要确认费率已生效，请在[已接收到受管设置](https://code.claude.com/docs/en/managed-settings.md#read-the-source-in-%2Fstatus)的会话中运行 `/usage`：Session 区块的 `Estimated cost` 行会带有说明 `at your organization's configured rates`。这些数字仍然只是估算，不是发票。`/model` 选择器中的每百万 token 价格仍保持列表价。

### Claude for Teams 和 Enterprise

在 Claude for Teams 和 Enterprise 计划上，每位成员的 Claude Code 用量从一个按席位计的额度中扣除，该额度在滚动五小时窗口和每周窗口上重置。该额度与 Claude 聊天和 Cowork 共享，其大小取决于成员的[席位层级（seat tier）](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan)（Standard 或 Premium）。你的控制手段位于 claude.ai 管理控制台，而不是 Claude Console。

* **查看支出**：[组织分析中的支出报告](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans)显示每用户和每模型的估算支出，支持导出 CSV，每日更新。该报告涵盖用量额度支出，并在用量额度开启后出现。席位额度内的用量不会以美元计量。
* **查看采用情况**：[分析仪表板](https://claude.ai/analytics/claude-code)显示日活跃用户、会话和贡献指标，并可导出贡献数据的 CSV。见[用分析跟踪团队用量](https://code.claude.com/docs/en/analytics.md)。
* **限制支出**：席位额度就是默认上限。要让成员可以超出该额度继续使用，请开启[用量额度](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)，并在组织、组或单个成员级别设置支出上限。
* **拉取每用户数据**：在 Enterprise 计划上，[Enterprise Analytics API](https://platform.claude.com/docs/en/api/admin/analytics)返回跨 Claude 各产品界面（包括 Claude Code）的每用户用量和成本报告。Primary Owner 在 [claude.ai/analytics/api-keys](https://claude.ai/analytics/api-keys) 用 `read:analytics` 范围创建密钥。在 Teams 计划上，请导出[支出报告 CSV](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans)，其中列出每用户和每模型的 token 用量与估算支出。

[Claude Enterprise 消耗指南](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide)是管理员进行规划时的参考。它解释了 Claude 聊天、Claude Code 和 Cowork 的消耗有何不同。请为编码席位预留比聊天席位更多的预算：每个 Claude Code 轮次都携带文件内容、工具调用和多步推理，因此一个调试会话的消耗可以超过一天聊天。

### Claude Console

API 组织通过[工作区（workspace）](https://platform.claude.com/docs/en/build-with-claude/workspaces)管理 Claude Code 支出。你可以在 Console 中[设置工作区支出上限](https://platform.claude.com/docs/en/build-with-claude/workspaces#workspace-limits)并[查看成本与用量报告](https://platform.claude.com/docs/en/build-with-claude/workspaces#usage-and-cost-tracking)。

> [!NOTE]
>
> 成员首次登录且 Claude Code 为其[创建 API 密钥](https://code.claude.com/docs/en/authentication.md#sign-in-without-an-api-key)时，会在你的 Console 组织中自动创建一个名为 "Claude Code" 的工作区。你无法自己为该工作区创建 API 密钥；它专用于 Claude Code 认证和用量。
>
> 对于设置了自定义速率限制的组织，该工作区中的 Claude Code 流量会计入你组织的整体 API 速率限制。你可以[为该工作区设置速率限制](https://platform.claude.com/docs/en/api/rate-limits#setting-lower-limits-for-workspaces)，在 Claude Console 的[速率限制页面](https://platform.claude.com/usage/limits)操作，以限制该工作区的份额并保护其他生产工作负载。

对于每用户报告，[Console 仪表板](https://platform.claude.com/claude-code)显示每位成员的支出和接受的代码行数，[Claude Code Analytics API](https://platform.claude.com/docs/en/build-with-claude/claude-code-analytics-api)使用 [Admin API 密钥](https://platform.claude.com/settings/admin-keys)以编程方式返回每日每用户指标。见 [API 客户的分析](https://code.claude.com/docs/en/analytics.md#access-analytics-for-api-customers)。

#### 速率限制建议

为团队设置 Claude Code 时，可根据组织规模考虑以下每用户每分钟 token 数（Token Per Minute，TPM）和每分钟请求数（Request Per Minute，RPM）建议：

| 团队规模 | 每用户 TPM | 每用户 RPM |
| - | - | - |
| 1-5 用户 | 200k-300k | 5-7 |
| 5-20 用户 | 100k-150k | 2.5-3.5 |
| 20-50 用户 | 50k-75k | 1.25-1.75 |
| 50-100 用户 | 25k-35k | 0.62-0.87 |
| 100-500 用户 | 15k-20k | 0.37-0.47 |
| 500+ 用户 | 10k-15k | 0.25-0.35 |

例如，如果你有 200 个用户，可以为每位用户申请 20k TPM，即总计 400 万 TPM（200\*20,000 = 4 million）。

每用户 TPM 随团队规模增大而降低，因为在更大的组织中同时使用 Claude Code 的用户比例往往更低。这些速率限制适用于组织级别，而不是单个用户，这意味着当其他人未活跃使用服务时，单个用户可以临时消耗超过其计算份额的量。

> [!NOTE]
>
> 如果你预计会出现并发用量异常高的场景（例如大型群体的现场培训），你可能需要为每位用户分配更高的 TPM。

### 云提供商

在 Amazon Bedrock、Google Cloud's Agent Platform 和 Microsoft Foundry 上，Claude Code 按 token 向你的云账号计费，支出控制位于你的云提供商计费控制台中。Claude Code 不会将你云上的指标发送回 Anthropic，因此[分析仪表板](https://code.claude.com/docs/en/analytics.md)和 Claude Code Analytics API 不涵盖这类用量。

对于每用户成本归因，你有三种选择：

* **OpenTelemetry**：从每位开发者的机器[导出指标](https://code.claude.com/docs/en/monitoring-usage.md)到你自己的可观测性技术栈。无论使用哪个提供商，这都能为你提供每用户的 token 数、成本和工具活动。
* **Claude apps 网关**：自托管的 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)在这些提供商上提供每用户用量归因、带 token 数的 OTLP 指标，以及[每用户支出上限](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md)。
* **LLM 网关**：让所有 Claude Code 流量经过一个按密钥跟踪支出的代理。多家大型企业报告使用 [LiteLLM](https://code.claude.com/docs/en/llm-gateway)，这是一个[按密钥跟踪支出](https://docs.litellm.ai/docs/proxy/virtual_keys#tracking-spend)的开源工具。该项目与 Anthropic 无关联，且尚未经过安全审计。

### 开发者询问限制时

开发者通常向管理员提出限制问题，因此了解他们碰到的是哪种上限很有帮助。以下情况含义各不相同：

* **「你已经达到会话限制」或「你已经达到每周限制」**：订阅计划上基于席位的用量窗口，跨所有模型共享，因此开发者无法通过用 `/model` 切换模型来恢复访问。消息会显示窗口何时重置。在模型特定的「你已经达到 Opus 限制」或「你已经达到 Sonnet 限制」消息之后，用 `/model` 切换到该家族之外的模型确实能让开发者继续工作。见[用量限制错误](https://code.claude.com/docs/en/errors.md#youve-hit-your-session-limit)。在此期间开发者可以：
  * 运行 [`/usage-credits`](#add-usage-credits-to-your-subscription) 来管理或请求用量额度。
  * 在 Claude Code v2.1.234 或更高版本中，[等待并在重置后自动继续被中断的任务](https://code.claude.com/docs/en/interactive-mode.md#wait-for-a-usage-limit-to-reset)；该节列出了 Claude Code 何时自行开始等待，以及开发者何时从 `/rate-limit-options` 中选择它。要为你整个部署控制 Claude Code 是否自行开始该等待，请设置 [`autoContinueAtUsageLimit`](https://code.claude.com/docs/en/settings-reference#autocontinueatusagelimit)，位于[受管设置](https://code.claude.com/docs/en/settings.md#settings-precedence)中。
* **「你已经达到个人支出上限」、「组织的月度支出上限」或「团队的共享预算」**：开发者的请求将计入用量额度，而这些额度已经达到了你设置的支出上限。要让开发者继续使用，请前往 [**组织设置 > 用量**](https://claude.ai/admin-settings/usage)，提高消息中提到的上限。当消息还提到计划重置时间时，开发者也可以等到该时间。每种变体见[错误参考](https://code.claude.com/docs/en/errors.md#youve-hit-your-monthly-spend-limit)。
* **来自 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)的支出上限消息**：开发者超过你在自托管网关上设置的支出上限。网关会阻止其请求，直到你提高上限，或者在上限高于 0 美元的情况下重置上限。关于上限、重置计划以及开发者看到的消息，见[网关支出上限](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits.md)。
* **上下文或自动压缩警告**：这不是用量限制。对话已接近会话的[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)，即 Claude Code 汇总较早历史以腾出空间的阈值。指导开发者参考[减少 token 用量](#reduce-token-usage)。
* **API 或云提供商计划上意外的高支出**：通常可追溯到从未清理过的长会话，或默认模型始终保留为 Opus。最值得分享的习惯是在不相关的任务之间清空对话，并让模型与任务匹配，两者均在[减少 token 用量](#reduce-token-usage)中介绍。

### 智能体团队 token 成本

[智能体团队（Agent teams）](https://code.claude.com/docs/en/agent-teams.md)会启动多个 Claude Code 实例，每个实例都有自己的上下文窗口。token 用量随活跃队友数量及每个队友运行时间的长短而增长。

要让智能体团队的成本可控：

* 队友使用 Sonnet。它在协调任务上平衡了能力与成本。
* 保持团队规模小。每个队友运行自己的上下文窗口，因此 token 用量大致与团队规模成正比。
* 让启动提示词保持聚焦。队友会自动加载 CLAUDE.md、MCP 服务器和技能，但启动提示词中的所有内容从一开始就会计入其上下文。
* 队友完成工作后关闭它们。每个活跃队友在退出或会话结束之前会持续消耗 token。
* 智能体团队默认禁用。在你的 [settings.json](https://code.claude.com/docs/en/settings.md) 或环境中设置 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 以启用它们。见[启用智能体团队](https://code.claude.com/docs/en/agent-teams.md#enable-agent-teams)。

## 减少 token 用量

token 成本随上下文大小增长：Claude 处理的上下文越多，你用的 token 就越多。Claude Code 通过[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md)（降低系统提示词等重复内容的成本）和自动压缩（当对话历史接近[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)时对其进行总结）自动优化成本。

以下策略有助于你保持上下文较小并降低每条消息的成本。

### 主动管理上下文

使用 `/usage` 检查当前 token 用量，或[配置状态行](https://code.claude.com/docs/en/statusline.md#context-window-usage)以持续显示它。

* **在任务之间清空**：切换到不相关的工作时，使用 `/clear` 从头开始。陈旧的上下文会在之后的每条消息上浪费 token。清除前先使用 `/rename`，以便之后找到该会话，再用 `/resume` 返回它。
* **添加自定义压缩指令**：`/compact Focus on code samples and API usage` 告诉 Claude 在总结期间要保留什么。

你也可以在项目根目录的 CLAUDE.md 文件中自定义压缩行为：

```markdown
# Compact instructions

When you are using compact, please focus on test output and code changes
```

### 选择合适的模型

对于大多数编码和其他复杂的多步工作，先从 Opus 开始；对于较轻、范围明确的任务，切换到成本低于 Opus 的 Sonnet。使用 `/model` 在会话中途切换模型，或在 `/config` 中设置默认模型。切换到 Opus 也会应用于[继承你所在会话模型的子代理](https://code.claude.com/docs/en/model-config.md#setting-your-model)。对于简单的子代理任务，在[子代理配置](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)中指定 `model: haiku`。

### 减少 MCP 服务器开销

MCP 工具定义[默认会延迟加载](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)，因此在 Claude 使用某个特定工具之前，只有工具名称和服务器说明会进入上下文。运行 `/context` 查看是什么在占用空间。

* **有 CLI 工具时优先使用**：`gh`、`aws`、`gcloud` 和 `sentry-cli` 等工具仍然比 MCP 服务器更节省上下文，因为它们不添加任何逐工具清单。Claude 可以直接运行 CLI 命令。
* **禁用未使用的服务器**：运行 `/mcp` 查看已配置的服务器，并禁用任何你当前未活跃使用的服务器。

### 为类型化语言安装代码智能插件

[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)让 Claude 进行精确的符号导航，而不是基于文本的搜索，从而在探索不熟悉的代码时减少不必要的文件读取。一次 "go to definition" 调用可替代原本可能需要先 grep 再读取多个候选文件的过程。安装的语言服务器还会在编辑后自动报告类型错误，因此 Claude 无需运行编译器就能发现错误。

### 将处理卸载到 hooks 和技能

自定义 [hooks](https://code.claude.com/docs/en/hooks.md) 可以在 Claude 看到数据之前对其进行预处理。与其让 Claude 读取一个 10,000 行的日志文件来查找错误，hook 可以 grep `ERROR` 并只返回匹配的行，将上下文从数万 token 降到数百 token。

这个 PreToolUse hook 会把测试输出裁剪到最后 100 行：

> [标签页] settings.json
>
> 将此添加到你的 [settings.json](https://code.claude.com/docs/en/settings.md#where-settings-live)，以便在每次 Bash 工具调用之前运行该 hook：
>
> ```json
> {
>   "hooks": {
>     "PreToolUse": [
>       {
>         "matcher": "Bash",
>         "hooks": [
>           {
>             "type": "command",
>             "command": "~/.claude/hooks/filter-test-output.sh"
>           }
>         ]
>       }
>     ]
>   }
> }
> ```

> [标签页] filter-test-output.sh
>
> 该 hook 会调用此脚本。用 `mkdir -p ~/.claude/hooks` 创建文件夹，将以下脚本保存为 `~/.claude/hooks/filter-test-output.sh`，并用 `chmod +x ~/.claude/hooks/filter-test-output.sh` 使其可执行。它会检查命令是否是测试运行器，如果是，则只保留其输出的最后 100 行：
>
> ```bash
> #!/bin/bash
> input=$(cat)
> cmd=$(echo "$input" | jq -r '.tool_input.command')
>
> # If running tests, keep only the last 100 lines
> pattern='^(npm test|pytest|go test)( [^;&|<>`$#\\[:cntrl:]]*)?$'
> if [[ "$cmd" =~ $pattern ]]; then
>   filtered_cmd="$cmd 2>&1 | tail -n 100"
>   echo "$input" | jq --arg filtered "$filtered_cmd" \
>     '{hookSpecificOutput: {hookEventName: "PreToolUse", updatedInput: (.tool_input + {command: $filtered})}}'
> else
>   echo "{}"
> fi
> ```

要验证设置，请运行 `/hooks` 并检查该 hook 是否出现在 PreToolUse 下。你还可以使用 `claude --debug-file ./claude-debug.txt` 启动 Claude Code，并让 Claude 运行 `npm test`。当该 hook 重写命令时，该日志文件会包含一条 `modified tool input keys` 行，列出 `command` 和其他 Bash 输入字段。

[技能（skill）](https://code.claude.com/docs/en/skills.md)可以给 Claude 提供领域知识，使其不必自行探索。例如，一个 "codebase-overview" 技能可以描述你项目的架构、关键目录和命名约定。当 Claude 调用该技能时，它会立即获得这些上下文，而不必花费 token 阅读多个文件来理解结构。

### 将指令从 CLAUDE.md 移到技能

你的 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 文件会在会话开始时加载到上下文中。如果其中包含针对特定工作流（如 PR 评审或数据库迁移）的详细指令，那么即使你在做不相关的工作，这些 token 也会一直存在。[技能](https://code.claude.com/docs/en/skills.md)只在被调用时按需加载，因此把专门指令移入技能可以让你的基础上下文更小。目标是只包含必要内容，让 CLAUDE.md 保持在 200 行以下。

### 调整扩展思考

扩展思考（extended thinking）默认启用，因为它显著提高了复杂规划和推理任务的性能。思考 token 按输出 token 计费，根据模型不同，默认预算可能达到每个请求数万 token。

对于不需要深度推理的简单任务，你可以通过在 `/model` 中用 `/effort` 降低[努力程度（effort level）](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)，或在 `/config` 中禁用思考来降低成本。你无法在 Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 系列模型上关闭思考，它们始终使用扩展思考。

在具有[固定思考预算](https://code.claude.com/docs/en/model-config.md#adaptive-reasoning-and-fixed-thinking-budgets)的模型上，你还可以通过设置 `MAX_THINKING_TOKENS` [环境变量](https://code.claude.com/docs/en/env-vars.md)来降低预算，例如 `MAX_THINKING_TOKENS=8000`。自适应推理（adaptive-reasoning）模型会忽略非零预算，因此在这些模型上请改用努力程度级别。

### 将冗长操作委派给子代理

运行测试、获取文档或处理日志文件可能消耗大量上下文。将这些操作委派给[子代理](https://code.claude.com/docs/en/sub-agents.md#isolate-high-volume-operations)，让冗长的输出留在子代理的上下文中，而只有摘要返回主对话。

子代理自己的请求仍会消耗你的用量。要减少这方面的花费，请[为子代理选择更小的模型](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)或[让所有子代理都运行在同一个模型上](https://code.claude.com/docs/en/sub-agents.md#run-every-subagent-on-one-model)。

### 管理智能体团队成本

当队友以计划模式（plan mode）运行时，智能体团队使用的 token 约为标准会话的 7 倍，因为每个队友维护自己的上下文窗口，并作为单独的 Claude 实例运行。让团队任务保持小而自包含，以限制每个队友的 token 用量。详情见[智能体团队](https://code.claude.com/docs/en/agent-teams.md)。

### 编写具体的提示词

「改进这个代码库」这样含糊的请求会触发大范围扫描。「为 auth.ts 中的登录函数添加输入验证」这样具体的请求能让 Claude 以最少的文件读取高效工作。

### 在复杂任务上高效工作

对于更长或更复杂的工作，以下习惯有助于避免因走错方向而浪费 token：

* **对复杂任务使用计划模式**：在实现之前按 Shift+Tab 切换到[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)。Claude 会探索代码库并提出一个方案供你批准，从而避免在初始方向错误时进行昂贵的返工。
* **尽早纠正方向**：如果 Claude 开始朝错误方向走，按 Escape 立即停止。使用 `/rewind` 或双击 Escape 将对话和代码恢复到之前的检查点。
* **给出验证目标**：在提示词中包含测试用例、粘贴截图或定义预期输出。当 Claude 能自行验证工作时，它会在你需要请求修复之前发现问题。
* **增量测试**：编写一个文件，测试它，然后再继续。这样可以尽早发现问题。

## 后台 token 用量

会话回顾（session recap）和空闲压缩（idle compaction）可能在你空闲时使用 token。关于它们各自何时运行以及如何关闭，见[会话回顾](https://code.claude.com/docs/en/interactive-mode.md#session-recap)和[空闲压缩](https://code.claude.com/docs/en/settings-reference.md#idlecompaction)。

当提示词建议（prompt suggestions）开启时，Claude Code 还会在 Claude 回复之后，向你所在会话使用的模型发送一个短请求，以[建议你的下一条提示词](https://code.claude.com/docs/en/interactive-mode.md#prompt-suggestions)。该请求复用对话的提示词缓存，因此主要是缓存读取加上少量输出 token。当你的账号接近或达到用量限制时，Claude Code 会[跳过该请求](https://code.claude.com/docs/en/interactive-mode.md#when-claude-code-skips-suggestions)。要停止这些请求，请[关闭提示词建议](https://code.claude.com/docs/en/interactive-mode.md#turn-prompt-suggestions-off)。

## 为什么长会话中的用量会攀升

一个已经打开数小时的会话，可能消耗的计划限制远超你的活动所暗示的程度，通常有以下原因之一：

* **长上下文**：Claude Code 在每个请求中都会发送你的完整对话，而且每当 Claude 使用工具时，都会再发送一个携带该批工具结果的请求。借助[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md)，Claude Code 会按[缓存 token 费率](https://platform.claude.com/docs/en/about-claude/pricing)重新读取该历史，因此在一个已打开一整天的会话中问一个单行问题，仍会消耗整个对话的用量。参见[主动管理上下文](#manage-context-proactively)了解保持上下文较小的方法
* **缓存未命中**：在超过[缓存生命周期](https://code.claude.com/docs/en/prompt-caching.md#cache-lifetime)的间隔之后，你的第一条消息会未命中缓存并重新处理你的完整上下文。参见[你的请求获得哪种生命周期](https://code.claude.com/docs/en/prompt-caching.md#which-ttl-each-request-gets)以及[自行设置它的控制项](https://code.claude.com/docs/en/prompt-caching.md#choose-the-ttl-yourself)
* **计划任务**：即使会话空闲，[会话级计划任务](https://code.claude.com/docs/en/scheduled-tasks.md)也会按间隔触发，每次发送你的完整上下文
* **后台命令检查**：在某些账号上，当你在终端之外时，Claude 会检查一个停止产生输出的[后台命令](https://code.claude.com/docs/en/interactive-mode.md#background-bash-commands)。每次检查都是一个发送完整上下文的轮次。要结束检查，请从 `/tasks` 停止该命令。对于主对话启动的命令，你会看到 `Background command "<description>" is still running`，你可以发送任意消息来结束检查并让它继续运行
* **跨会话消息**：当该会话空闲时，Claude Code 会把[来自你另一个会话的消息](https://code.claude.com/docs/en/cross-session-messaging.md)作为一个新轮次投递，每次发送你的完整上下文。要保留收到的消息而不投递，请将 [`crossSessionInbound`](https://code.claude.com/docs/en/settings-reference#crosssessioninbound) 设为 `hold`
* **目标检查**：当后台工作让一个活跃的[目标（goal）](https://code.claude.com/docs/en/goal.md)保持等待时，即使会话空闲，Claude Code 也会[让 Claude 检查该工作](https://code.claude.com/docs/en/goal.md#background-work-defers-evaluation)，从而启动一个发送完整上下文的新轮次。在你的提示词之间，Claude Code 对每个目标最多启动三次空闲检查。在 v2.1.246 之前，空闲检查没有上限。要关闭检查，请将 [`CLAUDE_CODE_GOAL_CHECKIN_MINUTES`](https://code.claude.com/docs/en/env-vars) 设为 `0`。空闲检查需要 Claude Code v2.1.236 或更高版本
* **子代理和工作流**：每个子代理，以及[动态工作流（dynamic workflow）](https://code.claude.com/docs/en/workflows.md#cost)启动的每个智能体，都会在主对话的请求之上发送自己的请求。[归因明细](#plan-usage-breakdown)会显示子代理的份额
* **智能体队友**：每个活跃的[队友](#agent-team-token-costs)在退出之前都会持续消耗 token
* **压缩**：`/compact` 会读取它要总结的对话，因此[压缩大上下文](https://code.claude.com/docs/en/prompt-caching.md#compacting-the-conversation)本身就是一个大请求。当你想要重新开始而不是保持连续性时，`/clear` 不花任何成本

要查看在 Pro、Max、Ultra、Team 或 Enterprise 计划上应该更改什么，请在 Claude Code 提示符下运行 [`/usage`](#plan-usage-breakdown)。它的明细会针对造成你最近用量 10% 或以上的行为推荐更改。这些行为包括长上下文和缓存未命中。

## 了解 Claude Code 行为的变化

Claude Code 会定期收到更新，这些更新可能改变功能的工作方式，包括成本报告。运行 `claude --version` 检查你的当前版本。

关于你具体账号的计费问题，请通过产品内消息工具联系 Anthropic 支持：

* **订阅计划**（Pro、Max、Ultra、Team、Enterprise）：在 [claude.ai](https://claude.ai) 登录，点击左下角的姓名首字母，然后选择 **获取帮助**
* **Console（API）计费**：在 [platform.claude.com](https://platform.claude.com) 登录，点击姓名首字母，然后选择 **获取帮助**

完整流程（包括每种计划上谁可以联系人工客服）见[如何获取支持](https://support.claude.com/en/articles/9015913-how-to-get-support)。
