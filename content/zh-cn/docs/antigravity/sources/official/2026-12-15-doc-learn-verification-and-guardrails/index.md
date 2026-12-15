---
title: "验证与护栏"
linkTitle: "验证与护栏"
date: 2026-12-15
originalTitle: "Verification and guardrails"
sourceUrl: "https://antigravity.google/docs/learn/verification-and-guardrails/"
altUrls: ["https://antigravity.google/docs/learn/verification-and-guardrails.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档主张把验证作为提示的一部分，组合类型检查与 linter、单元测试、真实浏览器检查和独立 review 等验证层，并列出单元测试容易漏掉的失败模式及对应护栏。机器保护手段包括权限规则（Deny > Ask > Allow）、终端沙箱（出站网络默认阻断、仅 `read_url` 域名可放行，`~/.ssh` 和 `.env` 等敏感文件被阻止）、生命周期 hooks、计划审批和 diff review。各界面还提供具体能力：App 的 Request Review、Auto、Turbo 预设和内置浏览器护栏，CLI 从 `v1.5.7` 起在可用处默认 `auto` 并自动启用沙箱，浏览器检查需本地 Google Chrome `v144+`。文档还给出示例 Deny 规则和防止幻觉、削弱测试的习惯。

**保留理由**：汇总各界面与版本的具体护栏、沙箱网络和敏感文件限制、示例 Deny 规则，以及单元测试盲区与对应验证手段的对照。
