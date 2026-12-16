---
title: "认证与登录"
linkTitle: "认证与登录"
date: 2026-12-16
originalTitle: "Authenticate"
sourceUrl: "https://antigravity.google/docs/install/"
altUrls: ["https://antigravity.google/docs/install.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 开放与价格, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 在 Antigravity App、Antigravity CLI 和各 IDE 扩展之间使用统一认证层，在一个本地界面登录会共享凭据；Antigravity SDK 则按应用使用 API key、Google Cloud Application Default Credentials（ADC）或本地模型认证。个人账号可通过浏览器 OAuth 登录 App，企业账号支持 Continue with Google 或 BYOID / Workforce Identity Federation（WIF）单点登录，并可选择 Google Cloud 项目与 Global、United States 或 Europe 区域。CLI（`agy`）尝试从系统 keyring 静默登录，支持 `agy login`、`--no-browser`、`--status` 以及 SSH 环境下的手动 URL 授权码流程，且 `--no-browser` 与 `--status` 不能同时使用。使用 Gemini API key 时需在 `~/.gemini/antigravity-cli/settings.json` 设置 `modelProvider` 为 `gemini` 并导出 `GEMINI_API_KEY`，也可用 `GOOGLE_GEMINI_BASE_URL` 指向自定义端点。此外还涵盖 ADC（通过 `AGY_ADC_AUTH=true` 或 `enableAdc` 启用）、安装脚本的 `--skip-aliases` 与 `--skip-path` 标志，以及 SDK 的程序化认证方式（含 LiteRTAgentConfig 本地模型和 Ollama、LM Studio、vLLM 等 OpenAI 兼容服务器）。

**保留理由**：集中说明各产品形态的登录与凭据切换流程，特别是 CLI 的 Gemini API key 环境变量规则、SSH 授权码流程、安装脚本标志和 API key 认证故障排查表。
