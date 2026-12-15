---
title: "Antigravity SDK 概览"
linkTitle: "SDK 概览"
date: 2026-12-14
originalTitle: "Antigravity SDK overview"
sourceUrl: "https://antigravity.google/docs/sdk/overview/"
altUrls: ["https://antigravity.google/docs/sdk/overview.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Google Antigravity SDK（`google-antigravity`）是开源 Python 库，用于在应用、开发工具和评估流水线中嵌入 Antigravity 智能体循环；PyPI 版本为 `v0.1.24`，支持 Python 3.10+，采用 Apache-2.0 许可，状态为 Alpha（`0.1.x`）。SDK 公共接口分三层：Layer 1 `Agent` 负责异步生命周期与安全默认值，Layer 2 `Conversation` 管理 `Step` 轨迹、用量与流式，Layer 3 `Connection` 通过本地 WebSocket 启动 Go 二进制 `localharness` 并连接 Gemini、LiteRT 或本地 OpenAI 兼容服务。`LocalAgentConfig`、`LiteRTAgentConfig`、`LocalOpenAIAgentConfig` 共用同一个 `Agent` 类，并在会话启动时自动选择匹配的 `ConnectionStrategy`。

**保留理由**：补充了 SDK 的包信息、三层架构及各层职责与关键类、`localharness` 传输方式，以及官方 `google-antigravity-sdk` 技能的安装命令。

---
