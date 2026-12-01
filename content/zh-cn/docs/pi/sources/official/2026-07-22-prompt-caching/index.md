---
title: "agent 中的提示词缓存"
linkTitle: "提示词缓存"
date: 2026-07-22
originalTitle: "Prompt Caching In Agents"
sourceUrl: "https://earendil.com/posts/prompt-caching/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [上下文工程, 模型]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。原文存为 original.md。待翻译。

**内容摘要**：文章从 KV cache 讲起：缓存对应特定 token 前缀，可通过"会话亲和（session affinity）"路由或分布式缓存实现。Pi 会话是树，`/tree`、`/fork`、回退都会让会话 ID 与前缀脱钩。Anthropic 用显式 `cache_control` 断点，其他 API 多为自动前缀缓存；增删工具、调整顺序会让后面的对话缓存失效，Pi 对支持延迟工具的模型（Anthropic 的 `tool_reference`、OpenAI 的 tool-search）用"追加式"加载，其他模型回退为发送完整列表。Anthropic 默认 5 分钟缓存短于许多编码停顿；Pi 因目前不是 Anthropic 订阅允许的 harness，沿用 5 分钟默认，可用 `PI_CACHE_RETENTION=long` 请求更长保留。Pi 不主动裁剪旧工具结果（会破坏缓存），压缩被记为缓存重置；页脚的 `R`、`W`、`CH` 和 `/session` 展示缓存读写、命中率与重复计费估算，`showCacheMissNotices` 可在未命中时提示。

**保留理由**：解释 Pi 为什么选择追加式、不裁剪的 transcript，以及缓存经济学的取舍，是后面压缩、极简和会话可迁移等设计的前提。给出 Pi 的缓存可观测功能和 8 类缓存变差原因。
