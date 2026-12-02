---
title: "Armin 错了，原因如下"
linkTitle: "作者：驳 LLM API 状态同步"
date: 2025-11-22
originalTitle: "Armin is wrong and here's why"
sourceUrl: "https://mariozechner.at/posts/2025-11-22-armin-is-wrong/"
author: "Mario Zechner"
publisher: "mariozechner.at（Mario Zechner 个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 模型]
products: [pi]
dateNote: "date 取文章页显示的日期。"
---

{{< source-info >}}

**收录说明**：Pi 作者 Mario Zechner 的个人博客；作者是 Pi 的维护者，按 tracking.md 归 official。文章反驳 Armin Ronacher 同日的「LLM APIs are a Synchronization Problem」（https://lucumr.pocoo.org/2025/11/22/llm-apis/，未收），正文不点名 Pi，讨论的是 pi-ai 这类统一 LLM API 层面对的问题。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题、日期行、开头的「Table of contents」目录和页尾的隐私声明。原文存为 original.md。待翻译。

**内容摘要**：Mario Zechner 回应 Armin Ronacher 的观点：LLM API 实质上是状态同步问题，因为提供方做前缀缓存并对用户隐藏状态，应考虑 local-first 式的方案。Mario 认为 messages 抽象已经通过提示格式固化在模型权重里（以 gpt-oss 的 Harmony 格式为例），不透明的 thinking 数据、服务端工具结果只需原样回传，从客户端看仍是可完整重放的无状态；切换提供方时要丢弃对方的不透明数据并重新格式化。他认为真正的问题是历史重发带来的数据量随对话长度二次增长、Responses API 缺少查询状态的能力，以及 Armin 没提到的提供方托管 VM/容器状态，丢失它对一次 agent 运行是灾难性的。结论是 local-first 只适用于自己这一侧：把自己的消息、工具结果和文件引用作为规范状态，thinking 轨迹可有可无，执行环境自己管理。

**保留理由**：已收的 Earendil「session-portability」讨论推理 API 的会话可迁移性，这篇是 Pi 作者在加入 Earendil 之前对同一问题的立场（客户端保存规范状态、不依赖提供方隐藏状态），是 pi-ai 跨提供方会话设计的背景。
