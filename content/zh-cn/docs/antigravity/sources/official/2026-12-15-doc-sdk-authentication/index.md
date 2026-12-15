---
title: "SDK 认证方式与凭证配置"
linkTitle: "认证与凭证"
date: 2026-12-15
originalTitle: "Authentication"
sourceUrl: "https://antigravity.google/docs/sdk/authentication/"
altUrls: ["https://antigravity.google/docs/sdk/authentication.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 支持四种认证路径：默认的 Gemini Developer API（使用 `GEMINI_API_KEY` 或 `api_key`）、Gemini Enterprise Agent Platform（原 Vertex AI）Express Mode（`vertex=True` 加 `api_key`）、Standard Mode（ADC 加 `project` 与 `location`）以及无需凭证的本地离线模型。云端模式下，显式 Python 关键字参数优先于环境变量。直接连接 Gemini Enterprise 且未设置自定义 `base_url` 时，`api_key` 与 `project`/`location` 互斥，同时传入会抛出 `AntigravityValidationError`。文档还列出 SDK 直接读取的全部 8 个环境变量及其优先级和用途。

**保留理由**：汇总四种认证路径的凭证要求、环境变量优先级与 Express/Standard 模式互斥规则，并列出 SDK 直接读取的 8 个环境变量，是接入云端与离线模型的配置总览。
