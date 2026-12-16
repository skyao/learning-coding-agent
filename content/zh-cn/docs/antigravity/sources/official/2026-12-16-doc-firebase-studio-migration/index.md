---
title: "从 Firebase Studio 迁移"
linkTitle: "Firebase 迁移"
date: 2026-12-16
originalTitle: "Firebase Studio migration"
sourceUrl: "https://antigravity.google/docs/firebase-studio-migration/"
altUrls: ["https://antigravity.google/docs/firebase-studio-migration.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：该文档说明 Google 以本地、agent 优先的 Antigravity IDE 取代 Firebase Studio 的 Web 代码视图，并给出项目迁移步骤。迁移前需在本机安装 Antigravity IDE、Node.js 20 或更高版本以及 Firebase CLI 15.10.0 或更高版本。导出有两种方式：在 Firebase Studio 点击 Move now 下载 zip 后在 Antigravity 中输入 `@fbs-to-agy-export` 由 agent 自动转换（原文建议选 Gemini Flash 模型），或用 `npx firebase-tools@latest studio:export <path>` 手动导出（目前针对 Next.js、Flutter 和 Angular 优化）。迁移后可在 Run and Debug 中启动本地预览，在聊天中输入 `Publish my app` 由 agent 通过 Firebase 技能部署，已有的 Firebase Studio 工作流可迁移为 skills。

**保留理由**：集中给出 Firebase Studio 到本地 Antigravity 的迁移前置条件、自动与手动导出命令、模型建议及发布流程，并说明 Firebase 服务在新形态下的对应位置。
