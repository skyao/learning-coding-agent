---
title: "SDK 模型配置：默认模型、路由、重试与预设"
linkTitle: "SDK 模型与配置"
date: 2026-12-15
originalTitle: "Models and configuration"
sourceUrl: "https://antigravity.google/docs/sdk/models/"
altUrls: ["https://antigravity.google/docs/sdk/models.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`LocalAgentConfig()` 无模型参数时默认提供两个目标：`DEFAULT_MODEL` 为 `"gemini-4-hydrogen"`（文本），`DEFAULT_IMAGE_GENERATION_MODEL` 为 `"gemini-3.1-flash-lite-image"`（图像）。最终模型列表按显式 `models`、简写 `model`、按缺失 `ModelType` 补默认的顺序合并，同一类型多个条目时先出现的生效。`GeminiModelOptions` 可控制 `thinking_level`（MINIMAL、LOW、MEDIUM、HIGH、EXTRA_HIGH）、`service_tier`（STANDARD、PRIORITY、FLEX，PRIORITY 超限时可回退到 STANDARD）和 `max_output_tokens`（未设时的回退默认值为 `65,535`，可设范围 `1` 到 `2,147,483,647`）。默认重试为模型 API `8` 次（共 `9` 次尝试，初始等待 `4,000` ms，指数倍率 `2.0`）和模型输出校验 `4` 次；`.lightweight()` 与 `.eval()` 返回修改后的配置副本，会调整内置工具、agent 行为、子 agent、命令执行、策略、重试、压缩阈值和思考级别等。文档还完整列出 `LocalAgentConfig` 各关键字字段的默认值，包括 `api_key`、`vertex`、`workspaces`、`capabilities`、`policies`、`session_continuation_mode`、`compaction_config`、`budget_config` 和 `retry_config` 等。

**保留理由**：给出 SDK 默认模型 ID、模型合并优先级、thinking level/服务层级/输出上限与重试参数的具体数值，以及 `.lightweight()`/`.eval()` 预设对照和 `LocalAgentConfig` 字段参考。
