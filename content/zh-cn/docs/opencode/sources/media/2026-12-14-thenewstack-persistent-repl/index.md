---
title: "OpenCode 试验持久 JavaScript REPL，复用跨轮次辅助函数"
linkTitle: "OpenCode 持久 REPL 试验"
date: 2026-12-14
originalTitle: "OpenCode wants to stop AI coding agents from rewriting the same code over and over"
sourceUrl: "https://thenewstack.io/opencode-persistent-javascript-repl/"
altUrls: []
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程, 扩展机制]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载该页被 Cloudflare 验证页拦截，改用网页抓取工具取得正文（Markdown）；删去页面标题上方的栏目与作者行、文末 Roadmap.sh 广告、作者简介与站内推荐，原文唯一的一级标题降为普通文本，图片下载到 `images/`。文章依据 OpenCode 共同创建者 Dax Raad 在 X 上的两条帖子（12 月 10 日与 12 月 13 日）以及 12 月 8 日的 GitHub issue #69260 写成；Anomaly 尚未公布该实验对推理成本或任务完成率的数字。

**内容摘要**：The New Stack 报道 Anomaly 正在 OpenCode 中试验持久 JavaScript REPL：基于从 OpenCode 拆出并独立开源的 JavaScript 解释器 Psychoscript，改进快照与恢复能力后可在 OpenCode 内提供 read-eval-print loop。据 OpenCode 共同创建者 Dax Raad 在 X 上的帖子，智能体可以把辅助函数写一次并在后续多个轮次继续调用，开发者可要求 OpenCode 启用这一实验功能。报道将其与 OpenAI Codex CLI 中需开关启用的 JavaScript REPL（跨工具调用保留 Node.js 内核）对比，并说明 OpenCode 的字节码虚拟机可序列化执行状态并在另一个进程中恢复；Psychoscript 在虚拟机中执行 JavaScript，不直接访问系统资源，Harness 开发者通过暴露宿主函数控制权限。文章也指出复用 500-token 辅助函数每次可能节省近 500 输出 token，但原始函数定义仍留在对话历史中，且 Psychoscript 快照绑定解释器构建哈希，运行时升级不兼容会触发 `SnapshotError`，12 月 8 日的 GitHub issue #69260 还指出失败恢复后可能删除可恢复 REPL 状态的代码路径。

**保留理由**：记录 OpenCode 在 Code Mode 之后探索跨轮次持久化解释器状态的新机制、与 Codex CLI REPL 的差异以及快照兼容性和状态丢失问题，补充了官方 2.0 文章与文档之外对工具编排和 token 复用的最新实验动向。

---

OpenCode 想阻止 AI 编程智能体一遍又一遍地重写同一段代码

Anomaly 正在 OpenCode 中测试一个持久的 JavaScript REPL，让 AI 编程智能体可以只写一次辅助函数，并在整个会话中重复使用。

![题图：OpenCode 想阻止 AI 编程智能体一遍又一遍地重写同一段代码](images/img-01-c01146.jpg)

**一个正在处理棘手 bug 的 AI 编程智能体，可能在一次调试会话中多次重写同一个 JavaScript 辅助函数。**OpenCode 是一家正在试验让智能体只写一次该函数、之后在整个对话中随时调用的公司。OpenCode 是广受欢迎的开源编程智能体，Anomaly 是它背后的公司。

该实验建立在 Psychoscript 之上，这是 Anomaly 在上个月下旬从 OpenCode 拆出并作为独立开源项目发布的 JavaScript 解释器。

> 「最初我们决定把 psychoscript 从 opencode 拆出来时，只是觉得这样做挺有意思。」

「最初我们决定把 psychoscript 从 opencode 拆出来时，只是觉得这样做挺有意思，」OpenCode 共同创建者 [Dax Raad](https://thdxr.com/) [周日在 X 上写道](https://x.com/thdxr/status/2132273623981285536)。

Raad [最近用 Rust 重写了 OpenCode 的浏览器工具，并放弃了 Node 运行时，改用嵌入式 JavaScript 引擎](https://thenewstack.io/opencode-browse-rust-rewrite/)。他在[12 月 10 日的帖子](https://x.com/thdxr/status/2131043007960928320)中解释道，Psychoscript 快照与恢复能力的改进让团队能够给 OpenCode 加上一个读取-求值-输出循环（read-eval-print loop，REPL）。

> 「我们见过它利用这一点写一次辅助函数，然后在后续多个轮次中继续使用。」

「我们见过它利用这一点写一次辅助函数，然后在后续多个轮次中继续使用，」他写道。据 Raad 说，开发者可以要求 OpenCode 启用这项实验性功能。

OpenAI 的 Codex CLI 已经提供一个需开关启用的 JavaScript REPL，它让一个 Node.js 内核跨工具调用保持运行。OpenCode 的字节码虚拟机可以序列化执行状态，并在另一个进程中恢复。

## 跨轮次复用代码

当 Anomaly 在[十月详细介绍 OpenCode 2.0 的架构重构](https://thenewstack.io/opencode-2-shared-service/)时，其中一项新增内容是 Code Mode，它让模型编写 JavaScript 来编排对现有工具的调用。在此之前，智能体为这些调用生成的代码寿命有限。

每重复使用一个 500-token 的辅助函数，本应由模型重新生成的近 500 个输出 token 就可能省下来。原始函数定义仍留在对话历史中，而 OpenCode 已经支持通过 Code Mode 过滤工具输出。

Anomaly 尚未公布数字说明这个实验性 REPL 是否降低了推理成本或提升了任务完成率。

## 一个沙箱化的 JavaScript 解释器

开发自己的智能体运行框架的开发者也可以[不依赖 OpenCode 直接使用 Psychoscript](https://github.com/anomalyco/psychoscript)。该解释器把 JavaScript 编译成字节码，并在虚拟机中执行，不直接访问系统资源。

> 运行框架开发者向解释器暴露一个个宿主函数，让智能体在开发者已授予的权限内，把现有工具组合成新函数。

运行框架开发者向解释器暴露一个个宿主函数，让智能体在开发者已授予的权限内，把现有工具组合成新函数。

## 削减 token 账单

[MiniMax 最近用八个智能体运行框架运行了同样的 230 个任务](https://thenewstack.io/minimax-harness-token-benchmark/)，发现其 M4 模型在 Claude Code 中消耗的 token（4,823 万）几乎是 pi 中（1,735 万）的三倍。

由于 OpenCode 已经支持通过 Code Mode 过滤工具输出，REPL 能额外节省多少 token 在一定程度上取决于智能体复用函数的频率。原始函数定义仍留在对话历史中，而且 Anomaly 尚未公布关于推理成本或任务完成率的数据。

## 快照在升级时失效

[Psychoscript 的快照格式](https://github.com/anomalyco/psychoscript)把执行状态绑定到解释器构建的哈希。不兼容的运行时升级会触发 `SnapshotError`，即使原始 JavaScript 仍然有效。

[12 月 8 日的一个 GitHub issue](https://github.com/anomalyco/opencode/issues/69260)指出了若干代码路径，它们可能在恢复失败后删除本可恢复的 REPL 状态。
