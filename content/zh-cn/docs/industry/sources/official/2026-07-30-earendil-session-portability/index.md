---
title: "带不走的会话"
linkTitle: "带不走的会话"
date: 2026-07-30
originalTitle: "The Session You Cannot Take With You"
sourceUrl: "https://earendil.com/posts/session-portability/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [模型, 上下文工程]
products: [codex, pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Pi 的维护方 Earendil 的博客文章，讨论模型厂商推理 API 对会话可迁移性的限制（加密推理、服务端存储会话、不透明的压缩与子 agent 等），以 Codex 为主要例子，只顺带提到 Pi，放在行业综合。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和信头行。原文存为 original.md。待翻译。

**内容摘要**：Earendil 的文章指出推理 API 正在从“输入输出即会话”转向提供方绑定的不可移植状态：加密推理块、托管搜索、服务端压缩、子 agent 加密消息、各类 ID 引用，使用户机器上的转录只是会话的局部视图。文章提出检查、导出、重放、审计、删除五项会话所有权测试，并用 OpenAI（Responses API 默认存储至少 30 天、加密压缩项、多 agent 测试版的 `encrypted_content` 消息）、Gemini Interactions API（默认 `store: true`，付费层保留 55 天、免费层 1 天）、Anthropic（`signature` 字段中的加密思考）逐项举例，并提到 2026 年 6 月 Codex 开源客户端提交 “Encrypt multi-agent v2 message payloads”。提出对推理 API 的七条要求（本地事件日志为准、存储显式、无不透明项独占语义、托管工具全保真日志、子 agent 通信可审计、压缩可检查、产物可导出），并主张对蒸馏从敌视转为支持。文中只一处顺带说 Pi 不会把这类压缩信息传给其他提供方。

**保留理由**：Pi 维护方 Earendil 对会话可移植性的立场陈述和具体 API 事实核对（保留期限、字段名、Codex 提交），解释了 Pi 会话设计关注跨提供方迁移的背景。
