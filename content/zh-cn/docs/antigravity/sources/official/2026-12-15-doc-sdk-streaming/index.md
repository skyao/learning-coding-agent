---
title: "SDK 流式响应与多模态输入"
linkTitle: "流式与多模态"
date: 2026-12-15
originalTitle: "Streaming and multimodal"
sourceUrl: "https://antigravity.google/docs/sdk/streaming/"
altUrls: ["https://antigravity.google/docs/sdk/streaming.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`agent.chat()` 立即返回惰性、带缓冲的 `ChatResponse`，每个迭代器在共享缓冲区上维护独立游标，可分别或并发消费文本、思考过程、工具调用和统一事件流，并在回合结束后读取 `usage_metadata` 与 `stop_reason`。`agent.chat()` 支持通过 `from_file`、`from_bytes` 或类构造器附加 `Image`、`Document`、`Audio`、`Video` 媒体及内置斜杠命令，SDK 会按媒体类别校验 MIME 类型。自定义工具可直接或在列表、元组、字典中返回媒体对象，SDK 会在同一回合作为补充内容交给模型。默认开启的 `BuiltinTools.GENERATE_IMAGE` 将图像生成路由到 `gemini-3.1-flash-lite-image`。调用 `response.cancel()` 会中止后端回合并向消费者抛出 `AntigravityCancelledError`，需要先于 `asyncio.CancelledError` 捕获，会话仍可继续新回合。

**保留理由**：展开说明了 `ChatResponse` 多游标共享缓冲的流式机制、媒体附件的加载与 MIME 限制、工具回传媒体和回合取消的错误区分，是其他 SDK 页面未详述的流式与多模态接口细节。
