---
title: "Gemini API 接入与计费"
linkTitle: "Gemini API 接入"
date: 2026-12-16
originalTitle: "Gemini API"
sourceUrl: "https://antigravity.google/docs/gemini-api/"
altUrls: ["https://antigravity.google/docs/gemini-api.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [开放与价格, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 可通过 Gemini API 按 token 付费使用，无席位费（$0 seat fees），也不需要 Gemini Enterprise 许可。文档给出两条路径：Google Cloud 的 Gemini Platform API 面向 Antigravity App、CLI、IDE 扩展和 Python SDK，账单记到 Cloud Billing 账户；Google AI Studio 的 Gemini API key 面向 Antigravity App 本地对话、CLI 和 Python SDK，无需 Google Cloud 项目。路径一需要项目所有者启用 `aiplatform.googleapis.com` 并授予 Agent Platform User（`roles/aiplatform.user`）角色，然后通过 App、CLI 或 ADC 登录并选择 `global`、`us` 或 `eu` 区域。路径二在 CLI 中需把 `~/.gemini/antigravity-cli/settings.json` 的 `modelProvider` 设为 `gemini` 并导出 `GEMINI_API_KEY`，也可用 `GOOGLE_GEMINI_BASE_URL` 指向自定义端点。文档列出权限被拒、区域不支持模型和 Claude 模型不显示等排查项。

**保留理由**：对比 Google Cloud 项目（Gemini Platform API）与 Google AI Studio API key 两种按量付费接入方式，并给出各自的权限、区域、环境变量与 SDK 配置细节和故障排查表。
