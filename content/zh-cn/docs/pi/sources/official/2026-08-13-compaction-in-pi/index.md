---
title: "Pi 中的上下文压缩如何工作"
linkTitle: "压缩如何工作"
date: 2026-08-13
originalTitle: "How Compaction Works in Pi"
sourceUrl: "https://earendil.com/posts/compaction-in-pi/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [上下文工程]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。已翻译。

**内容摘要**：文章讲 Pi 的压缩（compaction）：上下文超过窗口时只能新开会话或压缩，实践中压缩用一次 LLM 请求总结历史。Pi 在一轮结束后检查自动压缩，遇到上下文溢出错误时也可在轮中压缩，也可用 `/compact` 手动触发；默认保留约 20 thousand tokens 的近期消息（约 5 到 20 轮），之前的内容被序列化后总结。压缩请求是独立请求，系统提示词为 "you are a context summarization assistant"，要求包含目标、进展和关键决策的结构化摘要，可换用别的模型。摘要以纯文本存为会话中的 compaction 条目，便于换模型；压缩会破坏提示词缓存，因为前缀被改变。

**保留理由**：给出 Pi 压缩的触发时机、保留量和提示词设计，和官方压缩参考文档相互印证，并说明压缩与缓存的冲突。

---

如果你曾在 [Pi](https://pi.dev)、Claude Code 或 Codex 这类编程智能体里进行过长时间的编程会话，你一定触发过压缩（compaction）。
本文解释压缩如何工作，以及 Pi 何时需要压缩。

## 一段 LLM 对话
大语言模型（LLM）的[上下文窗口](https://en.wikipedia.org/wiki/Context_window)是有限的。
上下文窗口是模型在生成回复时能「看到」的内容。
LLM 使用的 [Transformer 架构](https://en.wikipedia.org/wiki/Transformer_(deep_learning))限制了它们能处理的输入量。
一次编程智能体会话的输入包括此前所有的消息和工具调用，而且随着你工作不断增长。
一旦超出上下文窗口，LLM 就会拒绝该请求。

与 Pi 这类编程智能体交互工作时，智能体会向 LLM 发送请求并接收回复。
每个请求都包含系统提示词、加载的文件（例如 [`AGENTS.md`](https://agents.md/)）、工具定义以及对话历史。

编程智能体的第一次 LLM 请求包含这些初始上下文，外加第一条用户消息。

```
request 1:
[system][tools][user]
```

这开启了一轮（turn）。
LLM 可能先返回一条包含工具调用的助手消息。
智能体程序执行这些调用，并向 LLM 发送一个包含完整对话的新请求，此时已包含工具结果。
我们又会收到一条助手消息。
当助手完成输出生成时，这一轮就结束了。

```
after request 1:
[system][tools][user][assistant: tool call][tool result][assistant]
                     <------------------->     ^        <--------->
                     returned by LLM           |        returned by LLM
                                               |
                                     produced by the agent
```

我们继续工作，再发一条消息。

```
request 2:
[system][tools][user][assistant: tool call][tool result][assistant][user]
                                                                     ^
                                                               new user message
```

每一轮都会让对话变长。
最终历史超出上下文上限。
下一个请求于是返回错误，例如 `Request exceeds the maximum size`。

```
[system][tools][user][assistant][....][tool result][user]
                                                      ^
                                             exceeds context window
```

## 处理上下文溢出
当我们无法按原样继续现有对话时，有两种选择。

1. 我们可以不带累积的上下文，新开一个空对话。
   这会丢弃历史，包括先前的决定和未完成的工作。
   这样做可能仍然是个好主意，因为[随着上下文变长，LLM 输出的表现会下降](https://www.trychroma.com/research/context-rot)。
2. 我们可以为对话上下文创建一个更小的表示，因为我们想把这个对话继续下去。
   这就是压缩所做的。

## 压缩
理论上，实现压缩有很多方式。
例如，我们可以写一个确定性函数，保留对话中的一部分内容，丢弃其余部分。
但在实践中，压缩的实现会用一次 LLM 请求来总结对话历史。

压缩用一份压缩后的表示替换部分历史，为后续消息和工具调用留出空间。

```
[system][tools][compaction result][user]
                                    ^
                               new message
```

## Pi 的实现
让我们更仔细地看看 Pi 具体是[如何实现压缩](https://pi.dev/docs/latest/compaction#summary-format)的。

当对话变得过长时，Pi 用压缩来总结较早的内容，同时保留近期的工作。
当上下文用量接近上下文窗口的总大小时，会触发压缩。
也可以用 `/compact` 命令手动触发。

Pi 在一轮结束后检查是否自动压缩。
在此之前，每个请求都扩展已有的提示词，并可以复用其已缓存的前缀。
如果遇到上下文溢出错误，Pi 也可能在一轮中间进行压缩。

压缩时，Pi 会原样保留若干条最近的消息。

```
before compaction:
[system + tools][older turns][recent retained messages]
```

保留消息的数量会变化，因为 Pi 使用[可配置的 token 预算](https://pi.dev/docs/latest/compaction#when-it-triggers)。
Pi 当前默认的 20 thousand tokens 大约相当于 5 到 20 轮。
切割点之前的所有消息都会被抽取并序列化，然后会被总结。

## Pi 的压缩提示词
对编程智能体而言，好的总结的理想结果，就像交接班时的一份交接简报。
Pi 的压缩提示词着眼于这样一个事实：现有上下文中很多内容已经不再相关。
我们只应保留对下一次 LLM 请求仍然重要的上下文。

因此，Pi 为压缩发送的请求与常规对话不同。

1. 独立压缩请求中使用的系统提示词不同。
   我们不告诉 LLM「你是一位专家级编程助手」，而是告诉它[「你是一位上下文总结助手。」](https://github.com/earendil-works/pi/blob/47610217098d9ba8f22d223fa7c1413f9f5fd759/packages/coding-agent/src/core/compaction/utils.ts#L152-L158)
2. 压缩请求中的用户消息也不同。
   它要求[「为本对话分支生成一份结构化摘要，以便之后返回时作为上下文。」](https://github.com/earendil-works/pi/blob/47610217098d9ba8f22d223fa7c1413f9f5fd759/packages/coding-agent/src/core/compaction/compaction.ts#L463-L498)
   该提示词规定了目标、进展和关键决策等小节。
3. 这是一个独立请求，不使用任何现有对话历史，因此可以使用不同的 LLM 模型，而不会产生任何不必要的成本。

压缩的结果会作为一条 compaction 条目追加到 Pi 会话中，会话现在可以继续。
压缩请求之后，上下文已被压缩。

```
after compaction:
[system][tools][summary][recent turns][new user message]
```

现在对话上下文中有了容纳更多消息的空间。

Pi 把压缩摘要以纯文本形式存储在会话中。
这使压缩后的上下文保持可读且[可移植](../session-portability)，因为我们可以把 Pi 中的模型换掉，继续使用该摘要。

## 压缩与提示词缓存
LLM 提供商使用[提示词缓存](../prompt-caching)，让同一对话中的重复请求更便宜。
在活跃的编程会话中，对模型已经生成过的上下文，我们付得更少。
这种缓存要求前缀完全匹配，所以压缩一个会话会破坏提示词缓存。

```
cached before compaction:
[system][tools][older history][recent retained turns]
<-------------------- cached prefix -------------------->

first request after compaction:
[system][tools][summary][recent retained turns][new user message]
<-- reusable -->^
                |
        first changed token
                |
                +-- everything after this point must be recomputed
```

保留的轮次包含相同的 token，但它们现在跟在不同的前缀之后。
因此它们先前的缓存状态无法复用。

压缩后的新请求会再次受益于提示词缓存。

## 实验
由于 Pi 可扩展、可塑，你可以用自己的压缩替换它的压缩。
要测试另一种压缩机制，让 Pi 创建一个带有自定义压缩提示词的扩展。
