---
title: "Antigravity IDE 扩展"
linkTitle: "IDE 扩展"
date: 2026-12-15
originalTitle: "IDE extensions"
sourceUrl: "https://antigravity.google/docs/ide/extensions/"
altUrls: ["https://antigravity.google/docs/ide/extensions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity IDE 扩展支持 Visual Studio Code、Visual Studio 2026、JetBrains 系列 IDE、Android Studio、Zed、Xcode 和 Eclipse。集成方式分两类：VS Code、Visual Studio 与 Eclipse 使用内置面板扩展直接运行 Antigravity App 的 agent 界面；JetBrains、Android Studio、Zed 与 Xcode 通过 Agent Client Protocol（ACP）接入编辑器原生 AI 聊天面板，其中 JetBrains、Android Studio 和 Zed 运行 Antigravity CLI 的 ACP 服务器 `agy acp`。所有 IDE 扩展、CLI 和桌面 App 共用统一认证系统，个人开发者可用任意 Google 账号登录，企业用户可接入 Gemini Enterprise 和 Google Cloud 治理。企业保证包括代码、提示和 agent 记录不用于训练 Google 基础模型，并遵守 IAM、VPC-SC 等策略。

**保留理由**：汇总各受支持 IDE/编辑器的两种接入方式（内置面板与 ACP），并给出跨 App、CLI 和扩展的统一认证与企业治理细节。
