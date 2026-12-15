---
title: "Gemini Enterprise 中的 Antigravity"
linkTitle: "Gemini 企业版"
date: 2026-12-14
originalTitle: "Antigravity in Gemini Enterprise"
sourceUrl: "https://antigravity.google/docs/enterprise/"
altUrls: ["https://antigravity.google/docs/enterprise.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [开放与价格, 商业与规模]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：在组织内的 Google Cloud 基础设施中托管模型部署 Antigravity 时，可集成 Gemini Enterprise，每个会话都在 Google Cloud 企业安全控制、数据驻留保证和 Google Cloud 服务条款下运行。支持 Antigravity App、Antigravity CLI 以及 Visual Studio Code、Visual Studio、JetBrains、Android Studio、Zed、Xcode、Eclipse 等 IDE 扩展，独立 Antigravity IDE 不支持企业部署。连接方式有 Gemini Enterprise Pay-as-you-go（无席位许可，按 Cloud Billing 计费，需 roles/discoveryengine.agentspaceUser IAM 角色）和 Gemini Enterprise Standard 或 Plus 席位许可；登录支持 Google Cloud SSO、BYOID/WIF 和面向无头环境的 ADC。企业模型包括 Gemini 4 Neon、Gemini 4 Carbon、Gemini 4 Hydrogen、Orchestrator、Gemini 4 Argon、Gemini 3.8 Flash、Gemini 3.7 Flash、Gemini 3.6 Flash、Gemini 3.1 Pro 及需管理员启用的 Claude Sonnet 5.5、Claude Opus 5.5（四档 thinking level），ADC 下不支持早于 Gemini 3 Flash 的模型。文档还给出 global、us、eu 区域端点、网络白名单与 mTLS 主机、Private Service Connect 配置及常见故障排查。

**保留理由**：提供企业部署所需的许可证类型、SSO/BYOID/ADC 登录流程、企业可用模型清单、区域端点、防火墙白名单与 PSC 要求，是其他资料页没有的企业 IT 配置细节。

---
