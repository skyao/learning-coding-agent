---
title: "重要更新：从 Gemini CLI 过渡到 Antigravity CLI"
linkTitle: "Gemini CLI 迁移公告"
date: 2026-05-19
originalTitle: "An important update: Transitioning Gemini CLI to Antigravity CLI"
sourceUrl: "https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/"
altUrls: []
author: "Dmitry Lyalin, Taylor Mullen"
publisher: "Google Developers Blog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、分享按钮与相关文章推荐，图片下载到 `images/`。原文存为 original.md，待翻译。

**内容摘要**：Google 宣布将精力统一到 Google Antigravity，并提供新的终端体验 Antigravity CLI；Gemini CLI 已有数百万用户、超过 100,000 个 GitHub 星标、6,000 个合并 PR 和数百名贡献者。Antigravity CLI 由 Go 构建，保留 Agent Skills、Hooks、Subagents 和 Extensions（现为 Antigravity 插件）等关键功能，但与 Gemini CLI 并非一开始就 1:1 功能对齐。即日起 Antigravity CLI 向所有人开放；2026 年 6 月 18 日起，Gemini CLI 和 Gemini Code Assist IDE 扩展将停止为 Google AI Pro、Ultra 及免费个人版用户服务，Gemini Code Assist for GitHub 同日停止新安装，随后数周停止处理请求。企业客户通过 Gemini Code Assist Standard 或 Enterprise 许可，或通过 Google Cloud 使用 Gemini Code Assist for GitHub 的访问保持不变，Gemini CLI 仍可通过付费 Gemini 和 Gemini Enterprise Agent Platform API 密钥访问。

**保留理由**：记录 Gemini CLI 向 Antigravity CLI 过渡的官方时间表、功能取舍与企业豁免边界，是这条产品线终止过程的一手公告。

---
