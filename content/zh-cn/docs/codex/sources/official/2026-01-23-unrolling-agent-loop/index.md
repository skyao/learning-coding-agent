---
title: "拆解 Codex agent loop"
linkTitle: "拆解 agent loop"
date: 2026-01-23
originalTitle: "Unrolling the Codex agent loop"
sourceUrl: "https://openai.com/index/unrolling-the-codex-agent-loop/"
author: "Michael Bolin"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 上下文工程, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。待翻译。

**内容摘要**：作者 Michael Bolin 解释 Codex CLI 的 agent loop：用户输入组成 prompt，模型推理后要么给出最终助手消息，要么请求工具调用，工具输出追加回 prompt 后继续循环。Codex 通过 HTTP 调用 Responses API，初始 prompt 由 instructions、tools 和 input 构成，input 中依次插入沙箱权限说明、developer_instructions、聚合的 AGENTS.md 与 skills 用户指令（默认上限 32 KiB）以及环境上下文。为保持无状态并支持 Zero Data Retention，Codex 不使用 previous_response_id，而依靠精确前缀匹配的 prompt caching；工具、模型、沙箱配置的变化会导致缓存未命中，配置变化通过追加新消息处理。上下文超过阈值时自动压缩，现使用 /responses/compact 端点，返回包含 encrypted_content 的 compaction 项。

**保留理由**：官方对 Codex harness 内部 agent loop、prompt 构造、缓存与 compaction 的一手工程说明，是理解 Codex 上下文管理最直接的来源。
