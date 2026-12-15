---
title: "DeepSeek Harness 作为 Claude Code 的开源对手发布，V4-Pro API 同步涨价"
linkTitle: "VentureBeat：DSH 发布"
date: 2026-08-13
originalTitle: "DeepSeek Harness launches as open source rival to Claude Code, alongside V4-Pro on API with higher prices"
sourceUrl: "https://venturebeat.com/ai/deepseek-harness-launches-as-open-source-rival-to-claude-code-alongside-v4-pro-on-api-with-higher-prices"
altUrls: [https://venturebeat.com/technology/deepseek-harness-launches-as-open-source-rival-to-claude-code-alongside-v4-pro-on-api-with-higher-prices]
author: "Carl Franzen"
publisher: "VentureBeat"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 开放与价格]
products: [deepseek-harness, claude-code, codex]
reprintUrl: "https://web.archive.org/web/20260830013256id_/https://venturebeat.com/technology/deepseek-harness-launches-as-open-source-rival-to-claude-code-alongside-v4-pro-on-api-with-higher-prices"
dateNote: "发布时间 2026-08-13T16:47:55Z（页面元数据）。原站直接下载返回 429，依据 Internet Archive 2026-08-30 01:32:56（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：VentureBeat 发布当日的报道，介绍 DeepSeek Harness 的插件架构、与 Claude Code/Codex 的定位，以及同日 V4-Pro 正式版与峰谷 API 定价调整。原站直接下载返回 429，使用 Internet Archive 快照（gzip 解压后用 extract.py 抽取）；删去页首 Featured 标签，图片下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：2026 年 8 月 13 日 DeepSeek 在发布 DeepSeek-V4-Pro 正式版的同时推出 MIT 许可证、开发者预览阶段的 DeepSeek Harness v0.1，它基于 Cordis 框架并主打“Everything is a plugin”。报道称发布当天其 GitHub 仓库约有 27,500 星和 2,000 fork，并将 DSH 与 Claude Code、OpenAI Codex 在能力、扩展性、成熟度和许可等维度作对比。文章还报道了 V4-Pro 的推理档位和公司自报基准（Terminal Bench 2.1 87.9、Toolathlon-Verified 74.1、DSBench-FullStack 71.1、DSBench-Hard 67.2），以及 DeepSeek 自 8 月 16 日 16:00 UTC 起改为高峰/低谷定价。新价下 V4-Pro 未命中输入/输出由 $0.435/$0.87 升至低谷 $0.66/$1.98、高峰 $1.32/$3.96，V4-Flash 由 $0.14/$0.28 升至低谷 $0.22/$0.66、高峰 $0.44/$1.32，路透社称涨幅在 50% 至 1100% 以上。

**保留理由**：记录 DSH 发布时点、MIT 与预览定位、当时社区热度及同日 API 定价调整，是发布背景的一手媒体报道。

---

DeepSeek Harness 作为 Claude Code 的开源对手发布，V4-Pro API 同步涨价

[Carl Franzen](https://venturebeat.com/author/carlfranzen)

太平洋时间 2026 年 8 月 13 日上午 9:47

![正在被营救的鲸鱼](images/img-01-70080d.png)

图片来源：VentureBeat 使用 OpenAI ChatGPT-Images-2.0 制作

DeepSeek 正从模型层向外扩张，进一步深入开发者用来让 AI 智能体（agent）投入工作的软件。

这家中国 AI 实验室周四[发布了 DeepSeek-V4-Pro 的正式版](https://x.com/deepseek_ai/status/2087864585504305397)，这是一个重点面向智能体式工作负载（agentic workload）的升级旗舰模型；同时发布了 [DeepSeek Harness v0.1](https://github.com/deepseek-ai/deepseek-harness)，一个新的开源智能体运行框架（agent harness），为开发者提供了 Anthropic 的 Claude Code 等集成式编程智能体环境的替代方案。

这两项发布合在一起，构成 DeepSeek 更广泛的开发者推进。V4-Pro 现已在 DeepSeek 的网页界面、移动应用和 API 上线，原生支持 OpenAI Responses API，并与 Codex 集成。

与此同时，DeepSeek Harness 以 MIT 许可证进入开发者预览（developer preview），[代码现已在 GitHub 上可供下载和使用](https://github.com/deepseek-ai/deepseek-harness)。它建立在一个异常模块化的前提之上：智能体运行时（agent runtime）的几乎每个部分都可以作为插件（plugin）替换。

但通过 DeepSeek API 访问 V4 的开发者很快要为此支付高得多的费用。DeepSeek 同时[放弃现有的统一 API 定价](https://venturebeat.com/infrastructure/how-deepseeks-radical-architecture-is-shattering-silicon-valleys-token-moat)，改为从 8 月 16 日周日 16:00 UTC（美国东部时间凌晨 2 点）起实行高峰和低谷费率。

即便是打折后的低谷缓存未命中与输出价格，也会明显高于目前的价格。

这一组合意义重大，因为 DeepSeek 不再仅仅在模型智能和 token 价格上竞争。借助 Harness，它正进入这样一层：这层决定模型如何使用工具、操作文件、维护会话和执行长时间运行的智能体工作流——这正是 Anthropic 的 Claude Code 和其他编程智能体日益成为重要开发者产品的领域。

## **DeepSeek 构建自己的智能体运行框架**

DeepSeek 将 Harness（简称 `dsh`）描述为一个基于 Cordis 的开源智能体运行框架；Cordis 是一个围绕可组合插件设计的框架。

它的指导原则很简单：**「一切皆插件。」**

据 DeepSeek 介绍，这延伸到模型、工具、技能（skill）、会话、沙箱、文件系统、循环、编排和用户界面。Harness 并非把这些组件做成单个编程智能体中的固定部件，而是设计为让开发者混合、替换和扩展它们。

该项目以 MIT 许可证提供，目前可通过 `npx @deepseek-ai/dsh web` 从 npm 启动。DeepSeek 还提供了直接从源码构建的说明。仓库明确将该软件描述为开发者预览，并警告称「将会出现破坏兼容性的变更」。

这一提醒对企业开发者很重要。Harness 尚未被呈现为稳定的、可直接替换的生产平台。但其架构指向一种可能重要的战略：DeepSeek 现在不仅能为开发者提供模型，还能提供一个开放框架，用来组装围绕模型的系统。

这使得 Anthropic 的 Claude Code 和 OpenAI 的 Codex 成为有用的竞争参照，不过不应把这些产品视为功能上完全相同。

DeepSeek Harness 是 Claude Code 和 Codex 背后智能体基础设施的开源、模型无关（model-agnostic）替代品——但还不是这两款产品更广泛开发者体验的完整替代。

它已经能够检查仓库、编辑文件、执行 shell 命令、搜索文件和网页、维护计划、调用技能、把工作委派给子智能体（subagent）并执行审批策略。这些正是让 Claude Code 和 Codex 成为智能体式编程工具而非自动补全系统的核心能力。

DeepSeek 明确将标准模式（Standard mode）描述为具备文件编辑、shell 访问、搜索、规划、子智能体和工作流的完整编程智能体。其本地网页界面让用户可以选择工作区并批准敏感操作。

但 Claude Code 和 Codex 如今已远远超出这一智能体循环。下面是一个简短对比：

|  |  |  |  |
| --- | --- | --- | --- |
| **维度** | **DeepSeek Harness** | **Claude Code** | **OpenAI Codex** |
| 读取、编辑和测试仓库 | 是 | 是 | 是 |
| Shell 和开发工具 | 是 | 是 | 是 |
| 规划与子智能体 | 是 | 是 | 是 |
| 权限控制与沙箱 | 是，可通过插件配置 | 是，成熟的内置权限与沙箱系统 | 是，细粒度沙箱与审批控制 |
| 主要界面 | 本地网页 UI；无头命令；Python SDK | 终端、VS Code、JetBrains、桌面端、浏览器、移动端和 Slack | CLI、IDE 扩展、桌面应用、网页/云和集成 |
| 托管的后台智能体 | 未记录为 DeepSeek 托管服务 | 是 | 是 |
| GitHub 原生的 PR 工作流 | 未记录为已完成的集成 | GitHub Actions、自动审查、从 issue 到 PR 的工作流 | 云端任务、自动审查、PR 修复和 GitHub Action |
| 模型选择 | DeepSeek、Anthropic、OpenAI 及自定义兼容端点 | 主要是 Claude，包括 Bedrock、Google Cloud 和 Microsoft 托管 | 主要是 OpenAI 模型，开源 CLI 中可配置供应商 |
| 扩展性 | 卓越：几乎所有组件都可替换 | 强：技能、hooks、MCP、插件和智能体团队 | 强：技能、MCP、自定义智能体、SDK 和应用服务器 |
| 产品成熟度 | 开发者预览；预计会有破坏性变更 | 成熟的商业产品 | 成熟的商业产品加开源 CLI |
| 许可证 | MIT | 带扩展接口的商业产品 | Codex CLI 开源；云端和应用服务为托管产品 |

DeepSeek Harness 反而强调模块化和可替换性：模型本身也只是另一个插件，而不一定是垂直整合技术栈的中心。

DeepSeek 的仓库在发布当天就已吸引大量开发者关注，截至 8 月 13 日约有 27,500 个 GitHub 星和 2,000 个 fork；不过这些快速变化的数字最好视为快照，而非采用度指标。

## **V4-Pro 获得面向智能体的升级**

Harness 与 DeepSeek-V4-Pro-0813 的正式可下载版本（general-availability release）一同到来。

[DeepSeek 最初在 4 月以预览形式推出 V4 系列。](https://venturebeat.com/technology/deepseek-v4-arrives-with-near-state-of-the-art-intelligence-at-1-6th-the-cost-of-opus-4-7-gpt-5-5) 该系列包括 1.6 万亿参数的 V4-Pro（每次 token 激活 490 亿参数）和较小的 2840 亿参数 V4-Flash（激活 130 亿参数）。两者都支持最高 100 万 token 的上下文窗口。

因此公司 8 月 13 日的发布并非 V4-Pro 首次亮相。它是从早先预览版过渡到更新的正式版，DeepSeek 强调其智能体性能。

「DeepSeek-V4-Pro 正式版已发布，智能体能力显著增强，并支持 Responses API 和 Codex 集成，」DeepSeek 在其 [API 网站](https://platform.deepseek.com/transactions) 上表示。「它现已在网页、移动应用和 API 全面可用；欢迎测试和反馈。」

DeepSeek 的更新日志同样表示，这个正式可下载模型具有「显著增强的 Agent 能力」，尤其是在生产环境中。使用 API 的开发者不必更改模型标识符：`deepseek-v4-pro` 现在会解析到最新的 V4-Pro 版本。

公司还新增了原生 [OpenAI Responses API 支持](https://venturebeat.com/orchestration/openai-upgrades-its-responses-api-to-support-agent-skills-and-a-complete)，降低已经围绕该接口构建的应用所需的集成工作量。（译注：原文链接文字为 "OpenAI Responses API suppor"，末尾字母 "t" 落在链接之外，应系排版或抽取错误。）

DeepSeek 表示 V4-Pro 针对 OpenAI 自己的开源运行框架 Codex 进行优化，可一键设置。其当前 API 文档将 Responses API、工具调用、JSON 输出和 Anthropic 格式 API 列为 V4-Pro 与 V4-Flash 均支持的接口。

对于直接使用 DeepSeek 而非通过 API 的开发者，V4-Pro 现在可通过公司应用和网站上的「专家模式（Expert Mode）」访问。

## **推理力度成为又一个部署旋钮**

DeepSeek 还让推理力度（reasoning effort）成为 V4-Pro 和 V4-Flash 上的显式控制项。

V4 模型文档描述了三个级别：Non-think（不思考），适合快速的常规任务；Think High（高力度思考），用于更复杂的问题解决和规划；Think Max（最大力度思考），为困难问题分配远更多的推理。

这种区分对智能体系统在运营上可能很重要，因为每一步都用最大推理会消耗不必要的时间和 token。编程智能体可能在检查文件或执行常规工具调用时只用相对少的推理，而在诊断困难 bug 或规划多阶段代码改动时提高力度。

DeepSeek 最新的基准测试表显示，0813 模型在面向智能体的测试上有明显提升，不过这些数字由公司自报，且部分结果取决于运行框架配置。

DeepSeek 报告 V4-Pro-0813 的得分为 **Terminal Bench 2.1 87.9、Toolathlon-Verified 74.1、DSBench-FullStack 71.1 和 DSBench-Hard 67.2**。它在 DeepSeek 自己的表格中并非每项对比都领先：例如 Fable 5 在 Toolathlon-Verified 上得 77.9，在 DSBench-FullStack 上得 77.2。

基准测试表下面还埋着一个特别重要的限定条件。对于公开的 Code Agent 任务，DeepSeek 表示 V4-Pro-0813 是使用其即将推出的 DeepSeek Harness 的「最小模式（minimal mode）」测试的。

换句话说，与 Harness 一同到来的一些智能体结果并不纯粹是模型基准。它们衡量的是模型在一个智能体执行环境内运行的表现——而这恰恰是 DeepSeek 现在正向开发者发布的软件层。

## **DeepSeek API 价格轨迹的急剧逆转**

对已经在生产环境中运行 DeepSeek 的团队而言，更直接的重大变化可能是定价。

DeepSeek 当前 API 文档列出 V4-Flash 每百万缓存未命中输入 token 0.14 美元、每百万输出 token 0.28 美元，而 V4-Pro 缓存未命中输入 0.435 美元、输出 0.87 美元。缓存命中要便宜得多：Flash 为 0.0028 美元，Pro 为 0.003625 美元。

这些价格本身相比 V4 最初 4 月发布时的经济性已是一次大幅下调。V4 于 4 月面世时，V4-Pro 定价为每百万缓存未命中输入 token 1.74 美元、每百万输出 token 3.48 美元。到 5 月下旬，DeepSeek 将 75% 的降价永久化，强化了它作为高用量智能体工作负载异常廉价选项的地位。现在钟摆正在朝另一个方向摆动。

自 8 月 16 日 16:00 UTC 起，DeepSeek 将根据 API 调用发生的时间收取不同费率。高峰时段为 UTC 01:00–04:00 和 UTC 06:00–10:00（分别为美国东部时间晚上 9:00 至午夜 12:00，以及凌晨 2:00 至 6:00），其他所有时段归类为低谷。低谷费率为相应高峰价格的一半。

对于 V4-Flash，低谷缓存未命中输入从每百万 token 0.14 美元升至 0.22 美元，输出从 0.28 美元升至 0.66 美元。高峰时段这些费率分别达到输入 0.44 美元、输出 1.32 美元。

V4-Pro 从今天每百万缓存未命中输入 token 0.435 美元和输出 0.87 美元，升至低谷的 0.66 美元和 1.98 美元。高峰费率升至输入 1.32 美元、输出 3.96 美元。

缓存输入涨幅更为显著。V4-Pro 缓存命中从今天每百万 token 0.003625 美元升至低谷 0.022 美元、高峰 0.044 美元。Flash 从 0.0028 美元升至低谷 0.007 美元、高峰 0.014 美元。

|  |  |  |  |
| --- | --- | --- | --- |
| **模型** | **旧输入（每百万 token）** | **旧输出（每百万 token）** | **旧合计（百万输入/百万输出）** |
| deepseek-v4-flash | $0.14 | $0.28 | $0.42 |
| deepseek-v4-pro | $0.435 | $0.87 | $1.305 |

新价格仍使 DeepSeek 成为经由 API 获得西方专有实验室替代品的实惠选择，但[路透社周四报道](https://www.reuters.com/world/china/deepseek-releases-official-v4-pro-model-it-steps-up-expansion-2026-08-13/)称，视模型、token 类别和使用时间而定，这些变化相比现有费率涨幅从 50% 到超过 1,100% 不等。

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| **模型** | **输入（美元/百万 token）** | **输出（美元/百万 token）** | **合计（美元/百万 token）** | **来源** |
| Muse Spark 1.2 Contributor | $0.10 | $0.20 | $0.30 | [Meta](https://dev.meta.ai/docs/pricing-rate-limits) |
| MiMo-V2.5 Flash | $0.10 | $0.30 | $0.40 | [Xiaomi](https://platform.xiaomimimo.com/docs/en-US/pricing) |
| **DeepSeek-V4-Flash — 低谷** | **$0.22** | **$0.66** | **$0.88** | [**DeepSeek**](https://x.com/deepseek_ai/status/2087864589895798968) |
| GPT-5.6 Luna | $0.20 | $1.20 | $1.40 | [OpenAI](https://openai.com/index/advancing-the-price-performance-frontier-with-gpt-5-6/) |
| MiniMax-M3 | $0.30 | $1.20 | $1.50 | [MiniMax](https://platform.minimax.io/subscribe/token-plan?tab=api-enterprise) |
| LongCat-2.0 — 限时促销 | $0.30 | $1.20 | $1.50 | [LongCat](https://longcat.chat/platform/docs/APIPayAsYouGo.html) |
| **DeepSeek-V4-Flash — 高峰时段** | **$0.44** | **$1.32** | **$1.76** | [**DeepSeek**](https://x.com/deepseek_ai/status/2087864589895798968) |
| MiMo-V2.5 | $0.40 | $2.00 | $2.40 | [Xiaomi](https://platform.xiaomimimo.com/docs/en-US/pricing) |
| **DeepSeek-V4-Pro — 低谷** | **$0.66** | **$1.98** | **$2.64** | [**DeepSeek**](https://x.com/deepseek_ai/status/2087864589895798968) |
| LongCat-2.0 — 标准 | $0.75 | $2.95 | $3.70 | [LongCat](https://longcat.chat/platform/docs/APIPayAsYouGo.html) |
| MiMo-V2.5 Pro (≤256K) | $1.00 | $3.00 | $4.00 | [Xiaomi](https://platform.xiaomimimo.com/docs/en-US/pricing) |
| **DeepSeek-V4-Pro — 高峰时段** | **$1.32** | **$3.96** | **$5.28** | [**DeepSeek**](https://x.com/deepseek_ai/status/2087864589895798968) |
| Muse Spark 1.1 / 1.2 | $1.25 | $4.25 | $5.50 | [Meta](https://dev.meta.ai/docs/pricing-rate-limits) |
| GLM-5.2 | $1.40 | $4.40 | $5.80 | [Z.ai](https://docs.z.ai/guides/overview/pricing) |
| Grok 4.6 — prompt token 少于 200K | $2.00 | $6.00 | $8.00 | [xAI](https://docs.x.ai/developers/models/grok-4.6) |
| MiMo-V2.5 Pro (>256K) | $2.00 | $6.00 | $8.00 | [Xiaomi](https://platform.xiaomimimo.com/docs/en-US/pricing) |
| Qwen3.8-Max | $2.00 | $6.00 | $8.00 | [QwenCloud](https://www.qwencloud.com/models/qwen3.8-max) |
| Gemini 3.6 Flash | $1.50 | $7.50 | $9.00 | [Google](https://ai.google.dev/gemini-api/docs/pricing) |
| GPT-5.6 Terra | $2.00 | $12.00 | $14.00 | [OpenAI](https://openai.com/index/advancing-the-price-performance-frontier-with-gpt-5-6/) |
| Grok 4.6 — prompt token 不少于 200K | $4.00 | $12.00 | $16.00 | [xAI](https://docs.x.ai/developers/models/grok-4.6) |
| GPT-5.4 | $2.50 | $15.00 | $17.50 | [OpenAI](https://openai.com/api/pricing/) |
| Kimi K3 | $3.00 | $15.00 | $18.00 | [Moonshot AI](https://platform.kimi.ai/docs/pricing/chat-k3) |
| Claude Opus 5 | $5.00 | $25.00 | $30.00 | [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing) |
| Sakana Fugu Ultra (≤272K) | $5.00 | $30.00 | $35.00 | [Sakana AI](https://console.sakana.ai/pricing#subscription-plan) |
| GPT-5.6 Sol — 标准模式 | $5.00 | $30.00 | $35.00 | [OpenAI](https://openai.com/index/advancing-the-price-performance-frontier-with-gpt-5-6/) |
| Claude Fable 5 / Claude Mythos 5 | $10.00 | $50.00 | $60.00 | [Anthropic](https://platform.claude.com/docs/en/about-claude/models/overview) |
| GPT-5.6 Sol — 快速模式 | $10.00 | $60.00 | $70.00 | [OpenAI](https://openai.com/index/advancing-the-price-performance-frontier-with-gpt-5-6/) |

这意味着，如果不加背景，「低谷价低 50%」的说法可能具有误导性。低谷价比 DeepSeek 的*新*高峰费率便宜 50%，并不是相比开发者今天支付的 API 价格打五折。

对于由一百万缓存未命中输入 token 加一百万输出 token 组成的简单工作负载，V4-Pro 目前花费 1.305 美元。同样的 token 组合在低谷将花费 2.64 美元，约为两倍，在高峰时段为 5.28 美元，是当前价格的四倍多。

V4-Flash 在同样的简单计算下从 0.42 美元升至低谷 0.88 美元、高峰 1.76 美元。

实际应用成本会因缓存输入、未缓存输入和生成输出的比例不同而差异很大，因此这些合计数字只是示例性的，并非适用于所有情况的总成本估计。

## **DeepSeek 正向智能体栈上游移动**

时机让这一战略方向难以被忽视。

当 DeepSeek 在 4 月 24 日发布 V4 预览版时，主要话题是该公司凭借异常高效的架构能提供多少前沿级能力。

V4-Pro 采用结合压缩稀疏注意力（Compressed Sparse Attention）与高度压缩注意力（Heavily Compressed Attention）的混合注意力设计；在 100 万 token 上下文下，DeepSeek 表示它只需 V3.2 单 token 推理 FLOPs 的 27% 和 KV 缓存的 10%。

到 5 月下旬，讨论已转向这些效率对高用量智能体在经济上意味着什么——它们的重复上下文读取会使缓存成为推理成本的主要组成部分。DeepSeek 大幅削减 V4 价格放大了这一优势。

8 月 13 日的发布把竞争又向上推进了一层。

DeepSeek 现在有了围绕智能体工作负载调校的更新版 V4-Pro、旨在更容易连接现有开发者工具的标准化接口、可配置的推理力度，以及一个 MIT 许可的运行框架，用于控制模型、工具、沙箱、文件系统和围绕智能体的编排。

与此同时，DeepSeek 也在表明，开发者不能假设其极具侵略性的低 API 费率是永久的。对于考虑该平台的组织，工作负载调度、缓存行为以及在自己的基础设施上运行开放权重的选项，现在成为总成本计算中更重要的部分。

这让 DeepSeek 同时追求两种可能相互冲突的优势：一方面让其智能体栈更易获取、更开放，另一方面让其自有托管 API 大幅变贵。

对企业开发者而言，Harness 最终可能是周四公告中更具深远意义的部分。模型可以越来越多地在标准化接口背后被替换。控制智能体如何推理、调用工具、编辑软件并跨工作流持久化的运行框架，则可能难替换得多。

DeepSeek 现在也在争夺这一层。
