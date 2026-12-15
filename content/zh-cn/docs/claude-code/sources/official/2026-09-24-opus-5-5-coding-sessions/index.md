---
title: "Claude Opus 5.5 面向长上下文编码会话"
linkTitle: "Opus 5.5 长会话设计"
date: 2026-09-24
originalTitle: "Coding sessions are longer and use more context. Claude Opus 5.5 is built with that in mind."
sourceUrl: "https://claude.com/resources/articles/claude-opus-5-5-built-for-coding-sessions-that-use-more-context"
author: "Michael Segner"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程, 开放与价格]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished；作者取自页面 JSON-LD。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/。原文存为 original.md。

**内容摘要**：文章介绍 Claude Opus 5.5 针对更长、更耗上下文的编码会话所做的定价、模型行为和 harness 调整；Anthropic 估计按 token 计费的典型工作负载下 Opus 5.5 的运行成本比 Opus 5 低约 40%。文中援引 2026 年 3 月至 9 月 Claude Code 使用数据：Claude 每次提示的工作时长增加 3.3 倍、每次提示的模型调用增加超过 40%、打断减少 68%，连接工具服务器或使用 skill 的可能性约翻倍，粘贴文本的可能性减少三分之一，每次请求的上下文增长 2.6 倍，输入与输出 token 比从 189:1 变为 324:1。按 token 计费时输入和输出 token 价格降低 20%，读取缓存 token 价格降低 60%，截至发布时 Opus 5.5 的缓存 token 价格是竞品模型的五分之一。Claude Code 一侧表示未命中缓存的输入减少超过 50%，并支持 Opus 5.5 和 Fable 5.1 会话中途更改 effort 级别而不重置缓存、API 与云客户设置一小时缓存有效期、fork 的子 agent 从父级缓存开始。文中还引用 Zeta Labs 的观察称 Opus 5.5 每个任务的轮次和工具调用少于 Opus 5，成本近半，最难任务完成数翻倍，并称其输出生成速度比 Opus 5 快 30% 以上。

**保留理由**：提供一组 Claude Code 使用趋势的官方统计和 Opus 5.5 的定价调整细节，并解释缓存机制、会话习惯与成本之间的关系。

---

编码会话更长，使用的上下文也更多。Claude Opus 5.5 正是为此而构建。

我们最新的 Opus 模型在定价和训练上都针对开发者如今的编码方式优化了成本。

我们估计，对于按 token 计费的典型工作负载，Claude Opus 5.5 的运行成本比 Opus 5 [低约 40%](https://www.anthropic.com/claude-opus-5-5)。对开发者而言，这些节省究竟*如何*累积起来至关重要。

如果你按 token 付费，在运行时间更长、上下文更高的会话中，成本差异最为明显——而这正是过去六个月里越来越普遍的 Claude Code 会话类型。

本文将深入探讨 Opus 5.5 为何能针对开发者今天（以及很可能明天）的编码方式实现成本效益的机制。

## Claude Code 趋势

我们提取了 2026 年 3 月至 9 月开发者使用 Claude Code 的汇总数据。随着模型能力提升，开发者部署智能体的方式日益复杂。每个会话的提示词数量保持稳定，但我们发现了一些有趣的行为：

- Claude 对每个提示词的工作时长增加 3.3 倍，每个提示词的模型调用增加超过 40%。打断减少 68%。
- 开发者连接工具服务器或使用 skill（技能）的可能性约为原来的两倍，而将文本粘贴到提示词中的可能性减少三分之一。
- 每次请求的上下文增长 2.6 倍。输入与输出 token 比从 189:1 变为 324:1。

![](images/img-01-663504.png)

所有这些都表明，开发者正在让更勤奋、信息更充分的 Claude 去处理更大、更开放的任务。对于这类会话，上下文工程的经济影响会被放大。

简而言之，Claude 读取的 token 更多了。你需要确保[你提供的所有上下文都是必要的](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models)，并且[尽可能多的上下文都从缓存读取](https://claude.com/resources/articles/maximizing-the-value-of-your-claude-code-sessions)。

## 是什么让 Opus 5.5 在长时、上下文密集的会话中具有成本效益

有三项变化让长时运行、上下文密集的会话更具成本效益：定价、模型行为和 Claude Code harness（运行框架）的变化。我们逐一来看。

### 缓存很便宜

对于按 token 计费的用量，我们将输入和输出 token 的成本降低了 20%，并*将读取缓存 token 的价格降低了 60%*。后一项降幅意义重大，因为缓存读取构成了智能体和编码工作成本的大部分。

而且正如我们刚才讨论的，每次请求的上下文在六个月内增长了约 2.6 倍，这意味着节省正朝着正确的方向发展。对于按 token 计费的用户，同样的价格调整在今天的 Claude Code 流量上比六个月前节省得更多，因为现在账单中更大比例来自重复读取的上下文。

截至发布之日，Opus 5.5 上一个缓存 token 的价格是竞品模型的五分之一，同时性能优于它们。

![](images/img-02-08cc14.png)

### Claude Code 更善于利用缓存

这一点不那么特定于 Opus 5.5，更多是我们在过去六个月里新增的许多 Claude Code 功能的成果。鉴于我们刚才讨论的编码会话趋势，你可能会预期缓存未命中率更高，但事实恰恰相反。**未命中缓存的输入减少了超过 50%。**

例如，我们让小的琐碎操作（比如刷新登录）更不容易意外破坏你的缓存。我们也让更大的操作（比如在对话中途添加指令或按需加载工具）更不容易破坏缓存。对于 Opus 5.5 和 Fable 5.1 等较新的模型，你现在可以在会话期间[更改 effort 级别](https://claude.com/resources/articles/claude-model-and-effort-level-in-claude-code)而无需重置缓存。

我们还让缓存在长时运行和委派型会话中更有用。使用 API 密钥和云服务提供商的开发者现在可以设置一小时缓存有效期（订阅用户原本就有），并且[分叉的子代理（forked subagents）](https://claude.com/resources/articles/subagents-in-claude-code)会从父级缓存开始，而不必为相同的上下文再次付费。

### 相同的任务，但轮次更少

完成相同任务时，Opus 5.5 可能比其他模型需要更少的轮次。Zeta Labs 观察到，每个任务的轮次和工具调用比 Opus 5 少，但成本近乎减半，且最难任务完成数量翻倍。

这并非适用于每个任务。在 [The cost of a task on Opus 5.5](https://claude.com/blog/what-a-task-costs-on-opus-5-5) 一文中，Addy 写道：「对于范围明确的任务，两个模型完成的轮次大致相同，你得到的只有降价。差距在开放式任务上应该最大，因为模型可能在一个错误想法上耗费很多轮次。没有哪个单一数字适用于所有代码库，所以去测量它。」

换言之，简单、简短和机械性的任务将花费相同的轮次，而更长、更难的任务则更有潜力让 Opus 5.5 避免在错误的思路上消耗 token。减少一个轮次比缓存一个 token 更具成本效益。

同样值得注意的是，尤其是当 Claude 长时间无人值守或不被打断地工作时，Opus 5.5 生成输出比 Opus 5 快 30% 以上。虽然这不会提高缓存命中率或减少 token 使用量，但意味着在长时间运行中等待更少。

## 保护你的缓存读取

随着智能体编码走向成熟，组织已从要求开发者不惜一切代价扩展，转向要求开发者高效扩展。在 Claude Code 中运行 `/usage` 查看你的用量中有多少来自缓存读取。然后保护这个数字：

- 在会话开始时选择模型，而不是中途切换，
- 在离开之前而非之后进行压缩，以及
- 如果你使用 API 密钥或云服务提供商，为长会话设置[一小时缓存有效期](https://code.claude.com/docs/en/prompt-caching#choose-the-ttl-yourself)。

把 Opus 5.5 用于这些习惯会产生复利效应的开放式、上下文密集的工作，并查看 [What a task costs on Opus 5.5](https://claude.com/blog/what-a-task-costs-on-opus-5-5) 获取实际测算数字。
