---
title: "SDK 结构化输出"
linkTitle: "结构化输出"
date: 2026-12-15
originalTitle: "Structured output"
sourceUrl: "https://antigravity.google/docs/sdk/structured-output/"
altUrls: ["https://antigravity.google/docs/sdk/structured-output.md"]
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

**内容摘要**：在 `LocalAgentConfig` 等配置上用 `response_schema` 指定输出结构，接受 Pydantic `BaseModel` 子类、JSON Schema 字典或 JSON 字符串，原始 dict 和 str 顶层必须是 JSON 对象。配置后 SDK 将模式序列化到 `CapabilitiesConfig.finish_tool_schema_json` 并绑定内置 `finish` 工具，会自动注册并要求该工具，不受 `enabled_tools` 或 `disabled_tools` 限制。结果通过 `await response.structured_output()` 或 `agent.conversation.get_last_structured_output()` 获取，返回反序列化的 Python 数据而非 Pydantic 实例。模型输出格式错误或未通过校验时默认最多自动重试 4 次，可用 `RetryConfig` 的 `ModelOutputRetryConfig.max_retries` 调整，耗尽后返回 `None`。

**保留理由**：给出 `response_schema` 的格式校验时机、`finish` 工具绑定与默认 4 次校验重试上限，是理解 SDK 结构化输出约束和失败降级行为的直接依据。
