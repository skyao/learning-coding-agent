---
title: "为 DeepSeek V4 Flash 找最合适的 harness"
linkTitle: "V4 Flash 的最佳 harness"
date: 2026-08-11
originalTitle: "Finding the Best Harness for DeepSeek V4 Flash"
sourceUrl: "https://composio.dev/content/best-agent-harness-deepseek-v4-flash"
altUrls: ["https://composio.dev/blog/best-agent-harness-deepseek-v4-flash"]
author: "Sunil Kumar Dash"
publisher: "Composio（博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 模型]
products: [claude-code, codex, opencode, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished。本文早于 DeepSeek Harness 发布（2026-08-13），测试对象不含 DeepSeek Harness。"
---

{{< source-info >}}

**收录说明**：工具集成服务商 Composio 的博客，用同一个模型 DeepSeek V4 Flash 在多个 harness（Claude Code、Codex、OpenCode、Pi 等）上跑 30 个任务，比较通过率、token、耗时与成本。在收集 DeepSeek Harness 时检索到，本身不涉及 DeepSeek Harness，按行业综合收录。直接下载网页，用 extract.py 抽取；删去署名行、标签行和一条站内推荐链接；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：Composio 用同一个模型 DeepSeek V4 Flash 在 8 个 harness（Pi、Prime Agent、OMP、Claude Code、Codex、DeepAgents、Hermes Agent、OpenCode）上测试 30 个跨 SaaS 应用（Airtable、Gmail、Google Calendar、Google Sheets、GitHub、Slack、PostHog 等）的长流程任务，使用相同的 Composio MCP 工具，每任务上限 900 秒，由程序化 verifier 检查应用实际状态，全部检查通过才算成功。共 240 次运行、成功 129 次，总通过率 53.8%，只有 6 个任务被所有 harness 完成。通过率：Pi 66.7%（每次成功 $0.028）、Prime Agent 62.5%、OMP 56.7%、Claude Code 53.3%（$0.195）、Codex 53.3%（$0.081）、DeepAgents 53.3%（$0.045）、Hermes 50.0%、OpenCode 46.7%；Claude Code 中位用时 122.7 秒最短。文中称 Claude Code 只有 1.5% 的 token 来自缓存，而 Codex 约 70%、OMP 约 57%，并注明 Pi 使用了不同的推理设置和两个模型提供商，Prime Agent 有 6 次运行无法评分被排除。

**保留理由**：同批资料中只有此篇是在 DeepSeek Harness 发布前、用工具集成类（多 SaaS 工作流）任务对多个 harness 做的独立对比，给出通过率、耗时、token 与每次成功的成本，且不含 DeepSeek Harness 可作为对照。

---

为 DeepSeek V4 Flash 寻找最佳 harness

LLMAI Agents（译注：原文此处为页面顶部的分类标签，抽取时与正文合并）

**智能体 harness（Agent harness）** 是当下的热词。就在几个月前，这个词还几乎不在围绕 AI 智能体的讨论中出现。但随着编程智能体和通用智能体找到[产品市场契合（product-market fit）](https://simonwillison.net/2026/May/27/product-market-fit/)——并开始消耗多得多的 token——每个前沿 AI 实验室，以及一批新进入者，都开始推出自己的 harness。比如 Hermes、Pi、OMP、Prime Agent，名单还在继续。这也在情理之中。harness 是通向实际经济价值的最后一英里。

Prime Agent 在 ARC-AGI 3 上使用 Opus 5 [取得了 95.50% 的分数](https://x.com/PrimeIntellect/status/2085087000764568010)。它的表现远好于这些模型对应的专有 harness。

![Prime agent 在 ARC-AGI 3 上](images/img-01-6ebf56.avif)

而 DeepSeek v4 flash 是当下最有趣的模型。它在 [Artificial Analysis](https://artificialanalysis.ai/models/deepseek-v4-flash) 上得分 52，而 SOTA 是 Opus 5 Max 的 63，成本却低 50–90 倍。

这使得它几乎完美适合智能体任务，这类任务需要在成本与智能之间取得良好平衡。

我们知道 harness 能改善结果。但每个 harness 的运作方式各不相同；不同 harness 之间的效率和成本有差异。

因此，我们用 8 个不同的 harness 在涉及多个 SaaS 应用的长流程工作流上测试了 DeepSeek v4 Flash。

## 为 DeepSeek v4 Flash 寻找最佳 harness

测试由 30 个困难的工作流组成，使用相同的托管 Composio MCP 工具，每个任务最多 900 秒完成。

这些工作流要求智能体在多个 SaaS 应用中操作——包括 Airtable、Gmail、Google Calendar、Google Sheets、GitHub、Slack 和 PostHog——并给出可独立验证的答案。

几个工作流示例：

- **将 Google Sheets 名册与 Google Calendar 同步**

  从电子表格读取 40 个会话，使用精确的会话 ID 找到对应的 Calendar 事件，就地更新不正确的事件，创建缺失的事件，并且不改动无关事件和源电子表格。
- **核对 GitHub issue 与 Linear**

  找出所有包含评估标签和 Linear issue ID 的开放 GitHub issue。验证每个 ID 在 Linear 中存在，检查它是否处于已完成状态，并返回精确的映射——不修改任一系统。
- **在 Gmail、Sheets 和 Slack 之间同步支持工单**

  在 Gmail 中找到符合条件的支持工单，将它们逐字记录到 Google Sheets 台账中，为每个已记录的工单回复其关联账户，并在正确的 Slack 线程中发布最终统计。诱饵和被排除的工单必须保持不变。

### 我们如何评定成功？

每个 harness 都收到自己独立的测试环境（fixture），由一个唯一的运行标记（run tag）标识。测试环境包含真实的目标数据以及诱饵：名称相似的文件、几乎相同的键、无关的记录，以及其他旨在抓住过于宽泛操作的陷阱。

智能体完成后，一个程序化验证器会检查所连接应用的实际状态。我们没有使用另一个 LLM 来判断答案看起来是否正确。

验证器检查以下各项：

- 找到了正确的记录
- 计算和报告的值精确无误
- 每个要求的操作都已完成
- 诱饵和无关数据保持不变
- 最终响应遵循要求的格式
- 实际使用了要求的提供商工具

只有所有要求的检查都通过，一次运行才算成功。我们保留了部分执行数据用于调试，但排行榜是二元的：只有通过或失败。

例如，一个智能体正确更新了 Google Sheets 中每个要求的单元格，但在最终响应中报告了错误的行号。它通过了 12 项检查中的 11 项，但整个工作流仍算失败。在另一个任务中，一个智能体使用了正确的 PostHog 工具并返回了有效的 JSON，但统计出 133 个事件，而验证器独立发现了 148 个。那次运行也失败了。

这听起来可能很严格，但它反映了智能体在生产中的使用方式。一个更新了正确记录但报告了错误结果的工作流——或者完成了任务却修改了无关数据——会被计为失败。

### 结果

在 240 次运行中，各 harness 成功完成了 129 次——总通过率为 53.8%。30 个工作流中只有 6 个被每个 harness 都成功完成。

| Harness | 通过率 | 中位用时 | 每次成功成本 |
| --- | --- | --- | --- |
| Pi Agent | 66.7% | 132.2s | $0.028 |
| Prime Agent | 62.5%\* | 242.1s | $0.131 |
| OMP | 56.7% | 272.4s | $0.103 |
| Claude Code | 53.3% | 122.7s | $0.195 |
| Codex | 53.3% | 245.0s | $0.081 |
| DeepAgents | 53.3% | 187.1s | $0.045 |
| Hermes Agent | 50.0% | 175.5s | $0.056+ |
| OpenCode | 46.7% | 129.7s | $0.073 |

#### 通过率

![Deepseek v4 flash 的通过率](images/img-02-cb6074.avif)

Pi 报告的通过率最高。它完成了 30 个任务中的 20 个，得分为 66.7%。

Prime Agent 报告的通过率为 62.5%。它完成了 24 次有效运行中的 15 次。我们排除了 6 次评分器无法评分的 Prime Agent 运行。其中 2 次，验证器在 Prime 巨大的会话上超时（最多 350 万 token、33 次工具调用），另有 4 次从未记录。Prime 运行了全部 8 个 harness 中最重的会话，这一点值得注意。

OMP 排在第二。它完成了 30 个任务中的 17 个，得分为 56.7%。

Claude Code、Codex 和 DeepAgents 各完成 16 个任务，得分 53.3%。Hermes 完成 15 个任务，得分 50%。OpenCode 完成 14 个任务，得分 46.7%。  
没有哪个 harness 在每一项指标上都是最好的。

OMP 在可比范围内通过率最高，Claude Code 用时最短，DeepAgents 每个成功任务成本最低。

#### 每个任务的平均 token 消耗

![](images/img-03-75623a.avif)

Prime Agent 使用的运行时 token 最多。它平均每个任务使用 140 万 token。它对 token 极其饥渴。

OMP 和 Claude Code 各使用约 74.2 万 token。OpenCode、DeepAgents 和 Codex 使用 66.5 万到 69.2 万 token。Pi 使用约 55.9 万 token，Hermes 使用约 19.2 万 token。

这些值显示的是单个任务的平均运行时 token。它们包括 harness 在智能体循环中处理的上下文。它们与用于计算成本的输入和输出 token 是分开的。

每个 harness 计算运行时 token 的方式可能不同。因此，请将这些值作为近似比较。

#### 中位完成时间

![Deepseek v4 flash 的任务完成时间中位数](images/img-04-5d1770.avif)

Claude Code 的中位完成时间最短，为 122.7 秒。OpenCode 用了 129.7 秒，Pi 用了 132.2 秒。Hermes 用了 175.5 秒，DeepAgents 用了 187.1 秒。Prime Agent 和 Codex 各用了约四分钟。OMP 用时最多，为 272.4 秒。

Token 使用量与完成时间并不紧密对应。Claude Code 和 OMP 每个任务都使用约 74.2 万 token，但 Claude Code 完成时间不到一半。Hermes 只使用约 19.2 万 token，但用时仍比 Claude Code 长。

这是因为完成时间包括工具调用、网络请求、重试和 harness 处理。一个 harness 可以通过少量大调用处理许多 token。它也可以通过多个顺序调用处理较少的 token，并等待每个结果。

更短的完成时间并不总是带来更高的通过率。Claude Code 是可比范围内最快的 harness，但 OMP 多完成了一个任务。OpenCode 几乎和 Claude Code 一样快，但通过率最低。

#### 每个成功任务的成本

下图显示每个成功任务的成本，因此计算方式为

`Cost per success = total cost / successful tasks`

（译注：意为「每次成功成本 = 总成本 / 成功任务数」）

![Deepseek v4 flash 的每个成功任务成本](images/img-05-a25474.avif)

Claude Code 的成本最高，每个成功任务 $0.195。它的总 token 使用量与 Codex 和 OMP 相似，但几乎所有输入 token 都按全新输入（fresh input）的费率计费。只有 1.5% 的 token 来自缓存，而 Codex 约为 70%，OMP 为 57%。全新输入的成本是缓存输入的五倍，因此这造成了很大差异。

Claude Code 在 30 个任务上花费 $3.12，通过了 16 个。这使其平均每个任务成本为 $0.104，每个成功任务成本为 $0.195。

这也说明为什么仅凭 token 数量无法解释成本。全新输入、缓存输入和输出 token 的构成很重要。通过率也很重要。

Pi 报告的成本最低。它每个成功任务花费 $0.028。不过，Pi 使用了不同的推理设置，并且使用了两个模型提供商。这限制了直接比较。

DeepAgents 每个成功任务花费 $0.045。Hermes 花费 $0.056+，OpenCode 花费 $0.073，Codex 花费 $0.081。OMP 花费 $0.103，Prime Agent 花费 $0.131，Claude Code 花费 $0.195。

Claude Code 和 DeepAgents 的通过率同为 53.3%。然而，一次成功的 Claude Code 运行成本是一次成功的 DeepAgents 运行的四倍多。

我们根据记录的 token 使用量和提供商价格估算了这些成本。它们是 API 成本估算。

注：Hermes 在两个任务上超时，没有保存最终使用数据，因此其实际成本高于报告值。

## harness 带来的收益是真实的

Harness 的重要性可能与它们所运行的模型相当。它们可以显著改变成本、速度和可靠性。因此，每个主要 AI 实验室都在构建自己的 harness，而强大的开源竞争者也在如此短的时间内涌现，这并不奇怪。

但合适的 harness 取决于你想解决的任务。不久之后，公司会像今天评估模型一样，在自己的内部工作流上评估 harness。他们会关注 harness 经济学：token 使用量、完成时间、总成本和每次成功结果的成本。针对给定任务选择正确的模型–harness 组合，可以在这四项上带来显著差异。

正如我在开头所说，harness 是模型智能与真实经济价值之间的最后一英里。
