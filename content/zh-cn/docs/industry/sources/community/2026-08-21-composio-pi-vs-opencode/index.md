---
title: "Pi 与 OpenCode：用了 100 小时后该选哪个开源编程智能体"
linkTitle: "Pi 对 OpenCode"
date: 2026-08-21
originalTitle: "Pi vs OpenCode: After 100 Hours, Which Open-Source Coding Agent Should You Use?"
sourceUrl: "https://composio.dev/content/pi-vs-opencode"
author: "Shrijal"
publisher: "Composio"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测]
products: [opencode, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：Composio 博客的对比文章，作者自述使用两者约 100 小时，并给出 Composio 自己的基准结果；Composio 是集成工具厂商，与两者无隶属关系。直接下载网页，用 extract.py 抽取；删去页首分类标签与页尾推广。原文存为 original.md。已翻译。

**内容摘要**：Composio 的作者自述用过 Pi 与 OpenCode，在 30 个高难度 agent 工具调用任务上让六个 harness 用同一模型 DeepSeek V4 Pro（0813，最高推理）对比：Pi 通过 21/30（每次成功 $0.078，总花费 $1.64），OpenCode 19/30（$0.119，$2.25）；两者都通过的任务上每次共同成功成本接近（$0.031 对 $0.032）。Pi 中位耗时 362.9 秒，OpenCode 280.6 秒，Claude Code 181.8 秒；Pi 平均 16.3 轮，原始 token 最多。文中引用 Systima 的测量：固定开销 Claude Code 约 32,800 token、OpenCode 约 6,900 token，Pi 不到 1,000 token。其余对比包括架构（OpenCode 客户端加服务端，有 LSP 反馈；Pi 单进程，会话为树）、权限（OpenCode 有 allow/ask/deny，Pi 没有）、定价与 2026 年 1 月 Anthropic 拒绝第三方使用订阅 OAuth 令牌一事；文末记分牌 6 比 6。

**保留理由**：已收资料中唯一的同模型多 harness 对照数据（含逐任务通过情况和速度劣势），也是 Pi 与 OpenCode 的直接对比，并给出各 harness 固定上下文开销的引用出处。

---

开源编程智能体在 2026 年的开局很奇怪。

1 月，Anthropic 突然阻止第三方工具使用 Claude 订阅。一夜之间，毫无预警。

OpenCode 受到的打击最大。团队在法律压力下不得不移除 Claude 登录支持。提交信息字面上就只有：「anthropic 的法律要求」（译注：原文为 "anthropic legal requests"）。

![](images/img-01-00ca0a.avif)

Pi 从不太在意。它本来就不是围绕单一提供商构建的。

这就引出了那个显而易见的问题。如果你反正都用自己的 API 密钥，你究竟该选哪个开源 agent？

OpenCode 有 **199K stars**，你读到这篇文章时可能已经超过 200K，月活开发者约 800 万。

然后是 Pi。设计上就是最低限度。四个工具。不到 1,000 token 的系统提示词。而且不知怎么，又拿了我们基准的第一名。

> ℹ️ 我们最近写了 [Pi Agent 对 Claude Code](https://composio.dev/content/pi-agent-vs-claude-code)。如果你不确定 Anthropic 还是 Pi 更适合你，可以看看。

我最简单的说法是这样：

> 💁 OpenCode 是 VS Code（有点臃肿）。Pi 是 NeoVim（最低限度）。

那你该选哪个？我们来谈差异。

## 太长不看
| 类别 | Pi | OpenCode | 胜者 |
| --- | --- | --- | --- |
| 真实工具使用（我们的评测） | 通过 21/30 个任务，每次成功 $0.078 | 通过 19/30 个任务，每次成功 $0.119 | Pi |
| 评测总花费 | 全部 30 个任务 $1.64 | 全部 30 个任务 $2.25 | Pi |
| 速度 | 每任务中位 362.9 秒，是这批里最慢的 | 每任务中位 280.6 秒 | OpenCode |
| 上下文开销 | 不到 1,000 token，提示词加工具定义 | 每请求约 6,900 token | Pi |
| 开箱即用功能 | 四个工具 | 计划模式、MCP、LSP 诊断、撤销/重做、权限、子智能体，以及更多 | OpenCode |
| 模型支持 | 20+ 提供商、300+ 模型，会话中途切换 | 通过 AI SDK 和 `models.dev` 支持 75+ 提供商 | OpenCode |
| 廉价模型访问 | BYOK 或本地，仅此而已 | 按成本价的 Zen 网关，外加每月 $10 的 Go | OpenCode |
| 可扩展性 | 在 agent 进程内运行的 TypeScript 扩展 | 插件、自定义 agent、技能，主要是配置驱动 | Pi |
| 会话 | 可分支的会话树，支持 fork 和回退 | 线性日志，支持撤销/重做，但能在断连后存活 | Pi |
| 界面形态 | 终端 | TUI、桌面应用、Web UI、通过 ACP 的 IDE、GitHub 和 GitLab CI | OpenCode |
| 权限 | 没有。从第一条提示词起就是完整系统访问，这不是我偏好的风格 | 按工具设置 allow/ask/deny，支持 glob 模式 | OpenCode |
| 资源占用 | 轻量，单进程 | TUI 就要 1GB+ 内存，有点离谱 | Pi |

### 总结
**记分牌：Pi 6，OpenCode 6。完全平手。**

说实话，这感觉是对的。这两个本来就是为相当不同的人群打造的。

> 还记得我前面说的 VS Code 对 Neovim 吗？

Pi 更像一个你编程的平台。你拿到一个很小的核心，然后用 TypeScript 在它周围搭建自己的 harness。

OpenCode 更像一个你配置的产品。你第一天拿到的东西就更接近完整的 Claude Code 替代品，然后通过配置去调整它。

Pi 在效率、可改造性上获胜，至少在我们的评测里，原始结果也更好。

OpenCode 在功能、提供商支持、界面形态上获胜，还有一个简单的事实：普通人可以拿起来就用，不用自己搭一半的设置。

所以没错，真正的决胜因素基本上就是你是什么样的人。继续读。

## Pi 是什么？
> ℹ️ 一个极简的终端编程智能体，自带四个工具，其余的要你自己搭。

![](images/img-02-c74d2f.avif)

如果你错过了我们的 [Pi 对 Claude Code](https://composio.dev/blog/pi-agent-vs-claude-code) 文章，这里快速回顾一下。

[Pi](https://pi.dev/) 是 Mario Zechner 对臃肿问题的回答。他厌倦了 Claude Code 在他脚下不断变化，于是做了一个 agent，模型只有 `read`、`write`、`edit` 和 `bash`，几百 token 的系统提示词，别的什么都没有。没有 MCP。没有权限。没有计划模式。没有子智能体。全是故意的。

在他 4 月的博客文章「我把自己卖了」（译注：原文为 "I've sold out"）之后，它现在归于 [Earendil](https://github.com/earendil-works/pi)，核心仍然开源。

真正的产品是扩展系统。TypeScript 文件与 agent 循环运行在同一进程里，Pi 还能读取自己的源代码。所以当你需要某个缺失的功能时，你直接让 Pi 去建。

这个设计也是 Peter Steinberger 选 Pi 作为 OpenClaw 引擎的原因。

> 💁 **趣闻：** Pi「只有」94k stars，但 npm 包每周约有 130 万次下载。在开发者中增长得飞快。

不是每个人都喜欢 VS Code。🤷‍♂️

## OpenCode 是什么？
> ℹ️ 世界上 star 最多的开源编程智能体，也是最接近开放、模型无关的 Claude Code 的东西。

![](images/img-03-105ec8.avif)

[OpenCode](https://opencode.ai/) 是一个开源、模型无关的编程智能体，目标是在不把你锁定到 Anthropic 的前提下，给你完整的 Claude Code 体验。

相关：[OpenCode 对 Claude Code](https://composio.dev/content/claude-code-vs-open-code)

它由 SST 背后的团队打造，该团队在 2026 年改名为 Anomaly，并把仓库移到 `anomalyco/opencode`。

对一个免费工具来说，这些数字很疯狂。大约 **199k stars**。月活跃开发者约 800 万。Cloudflare 为自己的工程师发布了官方的 OpenCode 设置文档。

你能相信这个免费的东西年收入超过 $25M 吗？免费的只是工具；他们推出了订阅计划，大量收入来自那里。

它的起源故事比 Pi 更疯狂。最初的 agent 叫 TermAI，由 Kujtim Hoxha 在 2024 年创建。[Dax Raad](https://x.com/thdxr) 和 Adam Elmore 做了 OpenCode 的品牌重塑并让它流行起来。然后 Charm 雇了 Hoxha，把仓库拉进自己的组织。那导致了重写 git 历史、封禁贡献者，整场闹剧。在反弹之后，Charm 把它的 fork 改名为 **Crush**，Dax 和 Adam 的项目保留了 OpenCode 这个名字，作为一次从零重写。

![](images/img-04-8995b2.avif)

如果你不关心「历史」，就没什么有趣的。笑。

所以 2026 年任何人说 OpenCode，指的都是 Anomaly 那个。

> 💁 **趣闻：** 为了 1.0 版本，团队扔掉了整个基于 Go 的 TUI，用 Zig 和 SolidJS 写了一个叫 OpenTUI 的新框架，因为旧的「有性能和能力问题」。真不敢相信 Golang 在那个规模上会有性能问题。

一队编程智能体为终端写自己的 Zig 渲染引擎，是我能想到的最 2026 的事。疯狂。

## 1. 理念：Pi 对 OpenCode
我们之前的比较是开放对闭源。这次是开放对开放。

两个团队在大事上意见一致。harness 应该采用 MIT 许可证。你应该自带模型。谁都不该被厂商锁定。

他们在 harness 应该有多少上完全不同意。

OpenCode 的理念是，harness 是一个真正的产品。让计划模式、权限、LSP 集成、MCP、桌面应用、Web UI、IDE 支持、GitHub actions 都上线。给人们 Claude Code 有的一切，减去锁定。

Pi 的赌注是，其中大部分都是开销（不是功能，OpenCode 是这么认为的）。前沿模型在编程上经过了如此强的 RL 训练，它们已经知道编程智能体是什么。每个工具 schema 和每条注入的指令都是你在每个请求上要付钱的上下文。所以 harness 应该接近零，只把你个人需要的东西加回来。

[disler 的对比](https://github.com/disler/pi-vs-claude-code/blob/main/PI_VS_OPEN_CODE.md)对此有一句最干净的话。

> 「Pi 在运行时层面给你控制权。OpenCode 在配置层面给你控制权。」

而且没错，这里确实有真过节。Zechner 公开批评 OpenCode 的压缩会裁剪工具结果并破坏提示词缓存。

![](images/img-05-266b0f.avif)

他也不喜欢它们对 Vercel AI SDK 的依赖。下面再谈。

![](images/img-06-acccd0.avif)
> 💁 如果「只用 bash」的理念适合你，这篇可能不错：[提升编程智能体的 10 个 CLI 工具](https://composio.dev/blog/top-10-cli-tools-for-claude-code)。不用 MCP，纯原生 CLI 工具就能完成大部分工作。

## 2. agent 架构：Pi 对 OpenCode
底层上，两者都用相同的基本循环：读取任务、调用模型、运行工具、回传结果、重复。

围绕这个循环的架构才是它们的差异所在。

![](images/img-07-4646c5.avif)

### OpenCode：客户端 + 服务端
OpenCode 拆分为一个常驻的本地服务端和多个独立的客户端。

服务端处理：

- agent 逻辑
- LLM 调用
- 工具执行
- SQLite 会话存储
- MCP 服务器

TUI、桌面应用、Web UI 和 IDE 集成都与同一个服务端通信。

这让会话在终端崩溃或 SSH 断开时更安全，同一个服务端也能在 CI 中无头运行。缺点是占用更重，有人报告 TUI 配置下用了 **1GB+ 内存**。

你没看错。更多内容看这里：[OpenCode 的资源效率相当差](https://news.ycombinator.com/item?id=47465584)

![](images/img-08-2de228.avif)

### Pi：单进程
Pi 把所有东西放在一个进程里：

- 提供商层
- agent 循环
- CLI

全是 TypeScript，而且小到你不用翻巨大的代码库就能理解。

Pi 支持四种运行模式：

- 交互式 TUI
- 用于脚本的 print 模式
- 基于 stdin/stdout 的 RPC
- 用于嵌入的 SDK 模式

OpenClaw 嵌入 Pi 用的也是那个 SDK。

### OpenCode 的 LSP 方式
我会说这是 OpenCode 的明星功能，即它处理 LSP（语言服务器协议）的方式。

OpenCode 可以运行真正的语言服务器，如 `gopls` 和 `typescript-language-server`，并在编辑后把诊断反馈给 agent。

所以流程是这样的：

> 模型改代码 → LSP 报告错误 → 模型看到 → 模型修复

这让 OpenCode 获得快速的编译器和类型反馈，而不必每次都跑完整测试。

Pi 没有开箱即用的这个功能。

### Pi 的会话树
Pi 处理会话的方式挺有意思。

Pi 把会话存为 `JSONL`，每个条目指向一个父条目。这意味着会话历史是一棵树，而不是单一的线性日志。

```
A → B → C
     ↘ D → E
     ↘ F → G
```

你可以：

- 用 `/tree` 跳回较早的点
- 用 `/fork` 从任何过去的消息分支
- 从同一点保留多条调试路径

OpenCode 使用带 `/undo` 和 `/redo` 的线性历史，更简单但不够灵活。

### 上下文压缩
OpenCode 在上下文紧张时用一个隐藏的系统 agent 来总结对话，然后把较旧的消息从活动上下文中隐藏。

批评意见是，这会移除有用的工具输出并损害提示词缓存。

Pi 也支持压缩，但实现可以通过扩展替换，这符合它更可改造的架构。

## 3. 基准。同一模型，不同 harness
现在来说我最想知道的部分。

我们对真实应用运行了 **30 个高难度 agent 工具使用任务**。每个 harness 都通过我们托管的 MCP router 使用同一个模型 **DeepSeek V4 Pro (0813)**，最高推理。

同一模型。同一任务。同一工具。同一验证器检查。

所以这里出现的任何差距，主要都是 harness 造成的。

![](images/img-09-015603.avif)

以下是完整结果。

| Harness（DeepSeek V4 Pro，hard 30 集） | 通过任务 | 每次成功成本 | 每次共同成功成本 | 每任务平均 token | 平均轮数 |
| --- | --- | --- | --- | --- | --- |
| **Pi Agent** | **21/30 (70%)** | **$0.078** | $0.031 | 924,990 | 16.3 |
| Codex | 20/30 (66.7%) | n/a\* | $0.031 | 383,722 | n/a |
| DeepSeek Harness | 20/30 (66.7%) | $0.076 | $0.028 | 88,562 | 0.9 |
| **OpenCode** | **19/30 (63.3%)** | **$0.119** | $0.032 | 710,140 | 13.1 |
| Claude Code | 19/30 (63.3%) | n/a\* | $0.074 | 649,900 | 12.1 |
| Hermes Agent | 18/30 (60%) | n/a\* | $0.037 | 113,894 | 6.5 |

> ℹ️ \* 不可比，因为某些单元格的成本测量不完整。共同成功只统计每个 harness 都通过的任务。

![](images/img-10-69d28d.avif)

### Pi 确实排在榜首
Pi 以 **21/30 个任务通过**排在首位，而 OpenCode 落在 **19/30**。

![](images/img-11-fdbd74.avif)

它在整轮运行中也更便宜。

- **Pi** 花了 $1.64
- **OpenCode** 花了 $2.25
- **Pi 的每次成功成本**是 $0.078
- **OpenCode 的每次成功成本**是 $0.119

最后一个数字对 OpenCode 来说看起来很难看，但有个转折。

在两个 harness 实际都通过的任务上，它们基本持平。Pi 是 **$0.031 每次共同成功**，而 OpenCode 是 **$0.032**。

所以 OpenCode 在工作时并没有真的更贵。它只是失败的任务更多，而**失败的运行仍然烧 token**。

### Pi 也慢得让人难受
Pi 的通过率最好，但它也是**整轮运行中最慢的 harness**。

![](images/img-12-388ea9.avif)

- **Pi 中位时间**是 362.9 秒
- **OpenCode 中位时间**是 280.6 秒
- **Claude Code 中位时间**是 181.8 秒

Pi 还平均**每任务 16.3 轮**，而 OpenCode 是 **13.1**，并且推送的原始 token 比谁都多。

区别在于它的固定开销保持得很小。

系统提示词加工具定义保持在 1,000 token 以下，而且前缀在各轮之间几乎不变。这让大部分重复的上下文都成为缓存命中。

### 逐任务拆分更有意思
| 任务 | Pi | OpenCode |
| --- | --- | --- |
| CRM 迁移归档 | ✅ 10/10 | ❌ 3/10 |
| Slack 行动项 | ✅ 5/5 | ❌ 2/5 |
| 供应商目录 | ✅ 11/13 项检查 | ❌ 7/12 |
| 交接审计 | ✅ 11/11 | ❌ 10/11 |
| PagerDuty 时间线审计 | ✅ 10/10 | ❌ 9/10 |
| 续约界面 | ❌ 5/11 | ✅ 11/11 |
| 赞助界面 | ❌ 4/11 | ✅ 11/12 |
| Sheets 到 Airtable 追踪表 | ❌ 8/10 | ✅ 10/10 |

![](images/img-13-486196.avif)

Pi 在**审计和普查类任务**上更好，这些任务中耐心读完所有内容并检查每个细节很重要。

OpenCode 在**较长的筛选和多步工作流**上更好。

这还挺完美的。

Pi 靠小取胜。当工作流受益于模型周围更多东西时，OpenCode 取胜。

经过这一通折腾，评测结果对两者都恰到好处。🤧

我们在这条推文里做了完整拆解。你可能想[看看](https://x.com/composio/status/2090069397050097864)。

🐦 [在 X 上查看帖子](https://x.com/composio/status/2090069397050097864)

## 4. token 开销
这基本上是两个工具构建时所围绕的论点，所以我们拿些数字来对照。

这里最常被引用的比较是 7 月的 [Systima 研究](https://systima.ai/blog/claude-code-vs-opencode-token-overhead)，它也在 [Hacker News 上拿到 700+ 分](https://news.ycombinator.com/item?id=48883275)。

他们在 harness 和模型之间放了一个日志代理，然后测量**在模型看到你的提示词之前**发送了多少上下文。

| Harness | 每请求固定开销 |
| --- | --- |
| Claude Code（Systima 测量） | 约 32,800 token |
| OpenCode（Systima 测量） | 约 6,900 token |
| Pi | 不到 1,000 token |

OpenCode 在这里已经看起来相当不错。比 Claude Code **少约 4.7 倍开销**。

然后 Pi 带着**不到 1,000 token**（包括工具定义）出现了。

这使它比 OpenCode **精简约 7 倍**。

> 💁 每个人都是某个人的臃肿软件。🗿

Matei Zaharia [在 X 上说](https://x.com/matei_zaharia/status/2074943619610649059)，原因很简单。Pi 用**少 2 倍的成本**达到了相同的成功率。

![](images/img-14-6f2c74.avif)

我们的评测也指向同一方向。Pi 的通过率最好，总花费最低。

但这里有一个重要的转折。

OpenCode 也有一些相当难看的 token 案例。有一个 [GitHub issue](https://github.com/anomalyco/opencode/issues/8234)，在一个全新项目里问一句「这个项目的技术栈是什么」这种基础问题，就烧掉了 **13,088 token**。

![](images/img-15-8d8cd1.avif)

Pi 也不是在每个意义上都便宜得离谱。在我们的评测里，它实际上推送了**六个 harness 中最高的原始 token 数**，主要是因为它完成任务用了更多轮。

所以没错，很小的固定开销帮助很大。但**精简的开销并不总是意味着精简的会话**。

值得记住这个区别。

## 5. 定价与封禁
两个工具都免费且采用 MIT 许可证。可以 fork、修改、发布。

差异从安装之后开始。

### Pi
- 几乎任何提供商都可以 BYOK
- 通过 Ollama、vLLM 或 llama.cpp 使用本地模型（译注：原文为 "llama. cppcpp"）
- 提供商仍允许时可用 OAuth 登录
- 完全没有付费 CLI 档

> 💁 Pi 基本上只是 harness。你带模型，并付钱给提供模型的人。

### OpenCode
OpenCode 也做同样的 BYOK，但它还有自己的模型选项。

- **BYOK**，由提供商直接向你计费
- **Zen**，按用量付费出售精选模型
- **Go**，把开源模型打包进便宜的月度计划

Go 从**首月 $5，之后每月 $10** 起，模型包括 GLM、Kimi K3、Qwen、MiniMax 和 DeepSeek。

> ⚠️ 再核对一下定价。OpenCode 经常改这些东西。

说实话，那个 Go 计划很难忽视。

每月 $10，它可能是目前通过编程智能体运行能力强的开源模型的最便宜的合法方式之一。

Pi 没有真正的对等物。它版本的「便宜」是跑本地模型，这有用，但不是一回事。

### 然后 Anthropic 出手了
2026 年 1 月，Anthropic 开始拒绝在 Claude Code 之外使用的 Claude Pro 和 Max OAuth 令牌。

错误很清楚。该凭据**「仅被授权用于 Claude Code」**（译注：原文为 "only authorised for use with Claude Code."）。

OpenCode 一直通过模仿 Claude Code 客户端来使用那些订阅令牌，所以这直接打击了它们。

然后是法律要求，Claude 登录代码被移除，我们就得到了开头那条如今很有名的提交信息。

![](images/img-16-11f06a.avif)

George Hotz 称这一举动是**「一个巨大的错误」**（译注：原文为 "a huge mistake."）。

据报道 OpenAI 走了另一个方向，向第三方 harness 开放 Codex 订阅访问，包括 OpenCode 和 Pi。

笑。

对这次比较来说，重要的部分现在很简单。

如果你想在 Pi 或 OpenCode 里用 Claude，基本上就是付 API 价格。OpenCode 还给你 Zen 作为另一条路。

## 6. 可扩展性
两者都高度可定制，但扩展模型非常不同。

### OpenCode
OpenCode 主要通过 `opencode.json` 配置驱动：插件、agent、技能和 MCP。

你可以添加：

- 带自己的模型、提示词、权限和步数限制的自定义 agent
- 带 `tool.execute.before` 等生命周期钩子的 JS 或 TS 插件
- 自定义工具
- 本地和远程 MCP 服务器
- 来自 `.opencode/skills` 和 `.claude/skills` 的技能

```
{
  "permission": {
    "bash": {
      "git *": "allow",
      "rm *": "deny",
      "*": "ask"
    }
  }
}
```

### Pi
[Pi 扩展](https://composio.dev/content/top-pi-extensions)是直接加载进单一 agent 进程的 TypeScript 模块。

它们可以：

- 重写或阻止工具调用
- 替换内置工具
- 过滤历史
- 替换压缩
- 持久化自定义会话状态
- 添加 TUI 组件
- 可能还有更多……

这给 Pi 比 OpenCode **深得多的运行时控制**。

> ℹ️ OpenCode 的插件扩展 harness。Pi 的扩展可以修改 harness 本身。

代价是安全。Pi 扩展在进程内以完整系统访问运行，所以它们需要比 OpenCode 的插件模型更多的信任。

相关：[顶级 Pi Agent 技能](https://composio.dev/content/top-pi-agent-skills)

## 7. 权限与安全
这大概是两者之间最大的差距。

OpenCode 有一个像样的权限系统。每个工具都可以设为 `allow`、`ask` 或 `deny`，支持 glob 模式和按 agent 覆盖。默认值也不错。`.env` 读取默认被拒绝，Plan agent 在编辑或 bash 命令之前会询问。

它缺少的是真正的沙箱。没有内置容器或 OS 级隔离。

Pi 走了另一个方向，基本上完全不提供权限层。从第一条提示词起，agent 就以你的完整用户权限运行。

这是故意的。Zechner 的看法是，一旦 agent 能写文件并执行代码，权限提示能起的作用有限。Pi 反而期望你用 Docker、Gondolin 之类的 microVM，或 OpenShell 之类的策略沙箱来隔离整个进程。

> 💁 还有一个可选的 `damage-control.ts` 扩展，按 YAML 规则检查 bash 命令。有点帮助。

所以实际的差异很简单。

> ℹ️ OpenCode 给你工具级的护栏。Pi 期望你在 agent 之外处理隔离。

## 你该选哪个？
**选择 OpenCode，如果**

- 你想要接近完整的 Claude Code 替代品，而不想自己搭一半的设置
- 你想要开箱即用的计划模式、权限、MCP、撤销和重做，以及 LSP 支持
- 你想要每月 $10 的 Go 计划，便宜地访问能力强的开源模型
- 你在类型化语言中工作，想把 LSP 诊断直接反馈给 agent
- 你是在为团队设置，确实需要像样的 `allow`、`ask` 和 `deny` 控制

**选择 Pi，如果**

- 你在意规模化时的 token 成本。在我们的评测里，同一模型用 Pi 通过了更多任务，花费更少
- 你想要一个足够小的 harness，能真正读完并理解全部
- 你喜欢调试时分支。Pi 的会话树对此真的很好
- 你运行本地或较小的模型，这时约 1,000 与约 6,900 token 固定开销的差别真的重要
- 你宁愿用 TypeScript 改 harness，也不想花时间配置别人的抽象

基准反正已经给出了答案。

Pi 在细致的审计类任务上更好。OpenCode 在更长、更有结构的工作流上更好。

所以大概不存在一个能赢下一切的选择。

两者都免费。都试试，留下适合你工作方式的那一个。✌️

## 结论
![](images/img-17-e5af36.avif)

说了这么多，我仍然不觉得这里有明显的赢家。记分牌以 **6-6** 结束。

OpenCode 在采用度、功能和易用性上获胜。Pi 以 **21/30 对 19/30** 赢下我们的基准，总花费更低，固定开销少得多。

更大的差异仍然是我们开始时的那个：

> **OpenCode 给你配置控制。Pi 给你运行时控制。**

如果你只想装点东西然后开始工作，选 **OpenCode**。

如果你想理解并修改 harness 本身，选 **Pi**。

如果每个成功任务的成本在规模下开始变得重要，留意 Pi。🤷‍♂️
