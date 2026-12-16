---
title: "Android Studio 集成"
linkTitle: "Android Studio"
date: 2026-12-16
originalTitle: "Android Studio"
sourceUrl: "https://antigravity.google/docs/ide/extensions/android-studio/"
altUrls: ["https://antigravity.google/docs/ide/extensions/android-studio.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：说明在 Android Studio 中可从 ACP Registry 直接使用 Antigravity。前提是 Android Studio 版本支持 Bring Your Own Agent（ACP），以及账号拥有任意 Antigravity 计划（含免费层）或 Gemini Enterprise。安装时打开 Agent 工具窗口，在顶部选择 Google Antigravity 并按提示登录，也可在 Settings > Tools > AI > Agents 的 Marketplace 标签页管理。从早期 ACP 扩展升级后改为运行在 Antigravity CLI ACP server（`agy acp`）上，重新登录后旧对话会自动导入。权限沿用 Antigravity CLI 权限模型，agent 内置工具不使用 `.aiexclude` 文件，需改用权限规则限制文件访问。

**保留理由**：记录 Android Studio 中通过 ACP 安装和升级 Antigravity 的具体步骤，以及 `.aiexclude` 在内置工具中不生效的限制。
