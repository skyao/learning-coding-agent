---
title: "从 workflows 迁移到 skills"
linkTitle: "Workflows 转 skills"
date: 2026-12-15
originalTitle: "Migrate from workflows to skills"
sourceUrl: "https://antigravity.google/docs/migration/workflows-to-skills/"
altUrls: ["https://antigravity.google/docs/migration/workflows-to-skills.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：旧版 Antigravity workflows 已弃用，但当前仍可继续使用；新的 workflows 系统是 Dynamic Workflows，由 agent 编写并运行 Python 脚本编排多个 agent。Antigravity 于 2026 年 5 月采用 Agent Skills 开放标准，可在 Antigravity App 2.12.0 及以上版本运行 `/migrate-workflows` 自动迁移，或按手动指南把单文件 workflow 转为目录包 skill。自动迁移会扫描全局和 workspace 目录、生成带合规元数据的 `SKILL.md`，并把原 workflow 文件追加 `.bak` 存档。skills 采用渐进式上下文加载、支持多文件捆绑，旧 workflow 文件上限为 12,000 字符，同名时 skills 优先于 workflows。

**保留理由**：说明旧 workflows 弃用后的迁移路径，并列出 workflows 与 skills 在路径、加载方式、文件上限和优先级上的逐项对照。
