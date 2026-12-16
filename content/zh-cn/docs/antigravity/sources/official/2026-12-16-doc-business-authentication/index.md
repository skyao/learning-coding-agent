---
title: "企业认证"
linkTitle: "企业认证"
date: 2026-12-16
originalTitle: "Enterprise authentication"
sourceUrl: "https://antigravity.google/docs/business/authentication/"
altUrls: ["https://antigravity.google/docs/business/authentication.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [开放与价格, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 在其支持商业客户的客户端上使用统一认证层：Antigravity App、Antigravity CLI（agy）和 IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains IDEs、Android Studio、Zed、Xcode）受支持，Antigravity Web（Gemini Enterprise 账户不支持）和独立 Antigravity IDE（仅个人 Google 账户）不受支持。Workforce Identity Federation（BYOID）和 Application Default Credentials（ADC）适用于 Google Cloud 托管的 Gemini Enterprise 与 Google Cloud project 部署，Gemini Team plans、Google Workspace pay-as-you-go 和 Gemini Admin Console 部署使用 Continue with Google。文档列出 Google Cloud SSO、BYOID/WIF、ADC（无头）和 API key 四种认证方式及各自步骤：ADC 可用 gcloud auth application-default login --project YOUR_PROJECT_ID 生成凭据，CLI 需设置 AGY_ADC_AUTH=true，App 需设置 enableAdc 为 true；API key 支持 Python SDK 的 vertex=True 与 api_key 及 CLI 的 GEMINI_API_KEY。还说明 ADC 解析项目 ID 与位置（global、us、eu）的顺序，以及切换套餐和 CLI 项目默认值的保存位置 ~/.gemini/antigravity-cli/settings.json。

**保留理由**：给出各客户端对商业账户的支持范围和四种企业认证方式的具体命令与配置项（如 AGY_ADC_AUTH、enableAdc、ADC 项目与位置解析顺序），其他资料少有集中说明。
