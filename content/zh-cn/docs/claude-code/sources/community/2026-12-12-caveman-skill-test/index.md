---
title: "Caveman 技能实测：同一次代码审查为何回答更短却更贵"
linkTitle: "Caveman 技能实测"
date: 2026-12-12
sourceUrl: "https://agentsroom.dev/zh/blog/caveman-skill-claude-code-tested"
author: "AgentsRoom"
publisher: "AgentsRoom"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [实测评测, 上下文工程, 扩展机制]
products: [claude-code]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 BeautifulSoup + markdownify 抽取正文；删去页首标题、摘要、日期，以及正文中和页尾的 AgentsRoom 产品介绍、下载入口与推荐阅读，保留常见问题。文章发布方 AgentsRoom 是并行运行多个编程代理的工具，文中的实测由该团队完成。

**内容摘要**：Caveman 是 GitHub 开源项目（Apache-2.0，2026 年 12 月 12 日约 126,000 颗星，版本 v5.1.0），最初是一个约 750 个单词的 SKILL.md 技能，让代理用简短如原始人的方式回答；README 在 Opus 5.5 上用 10 个问题测输出令牌中位数：无指令 6,983、“Answer concisely.” 4,334、/caveman 4,119、/ultracave 2,693，并称规则约占 1,160 个输入令牌。AgentsRoom 在 Claude Code 2.1.346 上用 claude-sonnet-5-5，对含 4 个文件、3 个真实 bug 的 Python 商店做同一次代码审查各跑一次：不用技能与用 /caveman 都找到 3 个 bug，回答单词数 306 对 187，输出令牌 2,034 对 1,842，会话成本 $0.0571 对 $0.0629。回答短了 39%，但缓存写入与读取的上下文令牌增加，会话贵了 10%；作者认为在短任务上技能自身指令的成本超过省下的输出令牌，并引用 JetBrains 在 86 个真实编程任务上的配对测试称输出令牌少 8.5%。文中还给出插件、npx skills 与需 Node.js 22.13 以上版本的完整安装方式，以及 Codex、Cursor、OpenCode 的支持方式。

**保留理由**：提供 Caveman 技能在同一代码审查任务上开启与关闭两次运行的一手令牌、字数和成本对照数据，并整理了 README 基准与 JetBrains 测试的转述。

---

11 月底，“Caveman claude”在 Google Trends 上走高，如今 Google 会把“caveman skill”补全为 Claude、Codex、Cursor、OpenCode 和“how to install”。卖点很简单：代理像原始人一样说话，字写得少，令牌就花得少。

简短的回答：**caveman 能大幅缩短回答，也省下一点输出，但在短任务上，技能自身指令的花费超过了它省下的。** 我们在 Claude Code 上把同一次代码审查跑了两次，一次不用、一次用这个技能，数据见下文。

本文内容均于 2026 年 12 月 12 日核实，依据 JuliusBrussee/caveman 仓库（README、SKILL.md 和安装指南，版本 v5.1.0）和我们机器上的 Claude Code 2.1.346。

## caveman 是什么

Caveman 是 GitHub 上的一个开源项目（Apache-2.0 许可证，2026 年 12 月 12 日约有 126,000 颗星）。它最初只是一个技能：一个约 750 个单词的 SKILL.md 文件，告诉代理“respond terse like smart caveman. All technical substance stay. Only fluff die.”。README 把这种说话方式概括为“先给答案，去掉废话，保留每一个技术事实”。

有几条规则比语气更重要：

- **只有聊天用这种说话方式。** 代码、注释、提交消息、文档、工单和 pull request 都照常书写。
- **它会主动跳出这种说话方式**：给出安全警告时，执行不可逆操作前，步骤顺序重要时，你显得困惑时，以及向你提问时。
- **它在整个会话中保持开启**，直到你说 `stop caveman` 或 `normal mode`。

这个项目如今远不止一个技能。完整安装会加入一个本地代理服务器，在模型读取的内容（日志、diff、JSON、测试输出）送达模型前先缩短它们，另有几条命令：`/ultracave` 说得更短，`/caveman-commit` 写一行的提交消息，`/caveman-review` 每行一条审查意见，`/caveman-compress` 压缩 CLAUDE.md 这类记忆文件。本文测试的是技能，也就是多数人搜索时指的那部分。

## 如何安装

**Claude Code，作为插件**（最干净的方式，更新随插件而来）：

```
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman
```

在会话中先运行 `/plugin marketplace add JuliusBrussee/caveman`，再运行 `/plugin install caveman@caveman`，效果相同。

**任意代理，只装技能：**

```
npx skills add JuliusBrussee/caveman -g
```

**Codex CLI：** `npx -y github:JuliusBrussee/caveman -- --only codex` 会安装技能和一个 SessionStart hook。Codex 会请你信任这个 hook：打开 `/hooks` 批准即可。只要技能的话，用 `npx skills add JuliusBrussee/caveman -a codex -g`。在 Codex 中用 `$caveman` 调用，而不是 `/caveman`。

**Cursor：** `npx -y github:JuliusBrussee/caveman -- --only cursor`（技能、Cavecrew 子代理和会话 hook），或用 Cursor 插件。

**OpenCode：** `npx -y github:JuliusBrussee/caveman -- --only opencode` 会安装一个插件和 AGENTS.md 中的一个章节。

**完整安装，含代理服务器：** `npx @caveman-ai/cli@latest`，需要 Node.js 22.13 或更高版本。代理服务器位于你的编程代理和模型 API 之间：装到存有客户代码的机器上之前，先弄清它做了什么。

**关闭：** 说 `stop caveman` 或 `normal mode`，或输入 `/caveman off`。卸载：`npx -y github:JuliusBrussee/caveman -- --uninstall`，只装了技能则用 `npx skills remove JuliusBrussee/caveman -g`。

## README 声称了什么

README 对这种说话方式难得坦诚。它自己的基准测试在 Opus 5.5 上用 10 个问题统计输出令牌：

| 指令 | 输出令牌（中位数） |
| --- | --- |
| 无 | 6,983 |
| “Answer concisely.” | 4,334 |
| `/caveman` | 4,119 |
| `/ultracave` | 2,693 |

也就是说，大部分节省来自“要求简洁回答”本身。在一句简单的“Answer concisely.”之上，`/caveman` 再减 3%，`/ultracave` 再减 35%。README 还说明，规则本身约占 1,160 个输入令牌，且这些数字测于 3.1.0 版规则，尚未重测。

它还引用了 JetBrains 在 86 个真实编程任务上的配对测试：输出令牌少 8.5%，没有可测量的质量损失。页面上最大的数字，整个会话“便宜 42.9%”，归功于代理服务器（它在模型读取前缩短工具输出），而不是说话方式。我们没有测试代理服务器。

## 我们把同一次审查运行了两次

我们想在代理每天都在做的任务上拿到自己的数字：读代码，找问题，讲清楚。

**任务。** 一个由四个文件组成的小型 Python 商店（购物车、定价、结账和描述规则的 README），埋了三个真实的 bug。两次的提示词完全相同：对照 README 审查代码，找出 bug，每个都给出文件、行号、顾客看到的现象和修复方法。

**环境。** Claude Code 2.1.346，`claude-sonnet-5-5`，用 `claude -p` 启动，只读工具（Read、Grep、Glob），无 MCP 服务器，每次运行用一份全新的文件夹副本。运行 A 不用技能。运行 B 在项目中装了 caveman 技能，提示词以 `/caveman` 开头。各跑一次：这是一个数据点，不是基准测试。

|  | 不用 caveman | 使用 `/caveman` |
| --- | --- | --- |
| 找到的 bug | 3 个中找到 3 个 | 3 个中找到 3 个 |
| 回答的单词数 | 306 | 187 |
| 回答的字符数 | 1,971 | 1,189 |
| 输出令牌（其中思考） | 2,034 (730) | 1,842 (788) |
| 写入缓存的上下文 | 8,143 令牌 | 9,980 令牌 |
| 从缓存读取的上下文 | 41,381 令牌 | 45,037 令牌 |
| 轮数、耗时 | 7，19.3 秒 | 7，20.6 秒 |
| 按标价计算的会话成本 | 0.0571 美元 | 0.0629 美元 |

成本一行是 Claude Code 在其 JSON 输出中为这些令牌算出的价格。订阅方案不按令牌计费：它反映的是这次运行占用了你多少用量上限。

**质量完全相同。** 两次都找到了三个 bug：同一商品加两次，数量被替换而非累加（`cart.py`，第 23 行）；免运费按折扣和税后的总额判断，而非商品小计（`checkout.py`，第 13 行）；正好 50 欧元的订单因一个本该是 `>=` 的 `>` 而错失免运费（`pricing.py`，第 21 行）。行号相同，修复相同。

**但两份回答读来截然不同。** 不用 caveman 时，第一条审查意见这样开头：

> **1. Re-adding a product replaces the quantity** (`shop/cart.py:23`)
> What the customer sees: they add 2 of an item, then 1 more, and the cart holds 1 instead of 3. They are charged for, and would presumably receive, fewer items than they asked for.

使用 caveman 时：

> **1. Re-adding a SKU replaces quantity**: `shop/cart.py:23`
> Customer: adds 2, then 1 more of same SKU. Cart holds 1, not 3. Order arrives short, billed for 1.

事实相同，总单词数少 39%。重要内容一点没丢；caveman 的回答读得更快。

## 为什么更短的回答花得更多

回答只占会话成本的一小部分。这次运行中，Claude 动笔前花了七轮读文件，而每一轮都会重发整个上下文：系统提示词、工具、已读过的文件。装了 caveman，上下文里还多了技能的指令。它们写入缓存一次（比不用时多 1,837 个令牌），之后每轮都被重读（共多 3,656 个令牌）。

caveman 省下的 192 个输出令牌抵不上这些。思考甚至略有增加（788 个令牌对 730 个）。结果：回答短了 39%，会话却贵了 10%。

划不划算取决于工作的形态：

- **划算**：代理说得多、读得少时。长篇解释、来回问答，或输出以回答而非工具调用为主的会话。
- **不划算**：像这次审查这样工具调用密集的短任务，大部分令牌是读入的文件。这也是 JetBrains 的结论：代理会话主要是代码和工具调用，说话方式碰不到它们。
- **真正起作用的是指令，不是说话方式。** 在 CLAUDE.md 或 AGENTS.md 里要求简洁回答，就能拿到 README 自己测出的大部分节省，只花一行字，而不是一个技能。

如果主要想少花钱，就看代理读了什么，而不是写了什么：[是什么推高了 Claude Code 的成本](https://agentsroom.dev/blog/reduce-claude-code-token-costs)逐一讲解上下文、模型和文件，而代理服务器正是 caveman 对同一问题的答案。

## 常见问题

### Claude Code 的 caveman 技能是什么？

Caveman 是一个开源技能，在 GitHub 上以 JuliusBrussee/caveman 发布，它让编程代理用简短干脆的句子回答：先给答案，不说废话，保留每个技术事实。代码、提交消息、文档以及代理在聊天之外写的一切仍是正常文字。该仓库现在还附带一个本地代理服务器，在模型读取前缩短工具输出。2026 年 12 月 12 日，仓库约有 126,000 颗星，最新版本为 v5.1.0。

### 如何在 Claude Code 中安装 caveman？

作为插件：先运行 `claude plugin marketplace add JuliusBrussee/caveman`，再运行 `claude plugin install caveman@caveman`（或在会话中用 `/plugin marketplace add` 和 `/plugin install`）。只装技能：`npx skills add JuliusBrussee/caveman -g`。包含代理服务器的完整安装是 `npx @caveman-ai/cli@latest`，需要 Node.js 22.13 或更高版本。若未自动生效，输入 `/caveman`。

### 如何关闭 caveman？

在对话中说 `stop caveman` 或 `normal mode`，或输入 `/caveman off`。卸载时，用安装程序装的运行 `npx -y github:JuliusBrussee/caveman -- --uninstall`，只装了技能的运行 `npx skills remove JuliusBrussee/caveman -g`。

### caveman 能在 Codex、Cursor 和 OpenCode 中使用吗？

可以。Codex：`npx -y github:JuliusBrussee/caveman -- --only codex` 会安装技能和一个会话 hook（用 `/hooks` 批准），之后用 `$caveman` 调用。Cursor：同一条命令加 `--only cursor`，或用 Cursor 插件。OpenCode：`--only opencode` 会安装一个插件和 AGENTS.md 中的一个章节。

### caveman 能节省令牌吗？

它省的是回答里的字数，不一定是钱。我们实测时，在 Claude Code 上用 `claude-sonnet-5-5` 做同一次审查，开启 `/caveman` 后可见回答短了 39%，输出令牌少了 9%，会话成本却高了 10%，因为技能自身的指令加进了上下文，每轮都要重读。README 自己的基准测试中，`/caveman` 只比一句简单的“Answer concisely.”指令少 3%；JetBrains 测得输出令牌少 8.5%，且无可测量的质量损失。

### caveman 会让代理写代码的能力变差吗？

我们的运行中没有：用不用 caveman，Claude 都找到了同样三个 bug，文件、行号和修复都一样。JetBrains 报告在 86 个真实任务上没有可测量的质量损失。此外，遇到安全警告、不可逆操作和向你提问时，这个技能会切回完整句子，短句可能引发错误的地方仍用正常文字。
