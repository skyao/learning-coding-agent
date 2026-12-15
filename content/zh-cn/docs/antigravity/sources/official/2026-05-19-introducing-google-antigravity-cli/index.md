---
title: "Google Antigravity CLI"
linkTitle: "Antigravity CLI"
date: 2026-05-19
originalTitle: "Google Antigravity CLI"
sourceUrl: "https://antigravity.google/blog/introducing-google-antigravity-cli/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Antigravity CLI 从终端调用、监控和交互 Antigravity agent，是与 Antigravity 2.0 并列的终端 UI 方案。二者使用同一 agent harness 并共享设置，未来核心 agent 的改进会自动应用到两个产品界面。对话默认不共享，但可在 2.0 的 @conversation 下拉中查看 CLI 中开始的对话。Gemini CLI 用户可参考迁移指南转移已有 skills、MCP servers 与其他自定义配置，CLI 侧重速度与低开销。

**保留理由**：说明 CLI 与 2.0 共用 harness 和设置、对话导入方式及与 Gemini CLI 的迁移关系，是单一 harness 整合策略的官方说明。

---

Google Antigravity CLI

Google Antigravity CLI 是最轻量的方式，可直接从终端调用、监控并与 Antigravity 智能体交互。

## 关于 Antigravity CLI

Antigravity CLI 作为终端 UI 替代方案，与 [Google Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2) 互补。这些产品使用相同的 Antigravity 智能体 harness，共享相同的设置，并支持轻松将 CLI 中开始的对话导入 Antigravity 2.0。

Antigravity CLI 专注于调用、监控和与 Antigravity 智能体交互的全部核心功能。它不试图成为 GUI，那更适合 Antigravity 2.0。这样，对于偏好真正快速、轻量 CLI 体验的用户，它依然是完美选择。

[视频：Antigravity CLI 实际演示。](https://www.youtube.com/watch?v=F6sjqXRALY4)

Antigravity CLI 实际演示。

## 开始使用 Antigravity CLI

按照[下载页面](https://antigravity.google/download)上的说明安装 Antigravity CLI。Gemini CLI 用户可按照[这些指南](https://antigravity.google/docs/cli/gcli-migration)转移许多现有 skills、MCP servers 及其他自定义配置。

在 [Antigravity CLI 文档](https://antigravity.google/docs/cli/overview)中阅读可用斜杠命令、设置和键绑定的完整文档。

## Antigravity CLI 与 Antigravity 2.0

如前所述，Antigravity CLI 和 Antigravity 2.0 中的智能体使用相同的智能体 harness。这意味着未来对核心智能体的改进会自动应用于两个产品界面。Antigravity CLI 的一个主要目标是在 Google 构建的开发者界面之间整合单一智能体 harness，以便未来更快改进。

通用设置也在两个产品间共享。因此，举例来说，如果你已经在 Antigravity 2.0 中设置了特定的智能体权限，就不必担心忘记在 Antigravity CLI 中设置，反之亦然。

默认情况下，两个产品之间不共享对话。不过，你可以使用 `@conversation` 下拉菜单从 Antigravity 2.0 调出在 Antigravity CLI 中开始的对话：

[视频：在 Antigravity 2.0 中查看 Antigravity CLI 对话。](https://www.youtube.com/watch?v=w7A-YtMYr0o)

在 Antigravity 2.0 中查看 Antigravity CLI 对话。

## Antigravity CLI 与 Gemini CLI

在 Google，我们通过提供单一、连贯的开发者产品来为用户创造最大的长期价值，该产品利用与 Gemini 模型共同优化的共享智能体 harness。作为这一统一工作的一部分，Antigravity CLI 从 Gemini CLI 的核心产品与 harness 组件中汲取了灵感。这将最佳洞见带入专注的 CLI 与智能体体验，为开发者所用。在[这里](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)阅读更多关于将工作流从 Gemini CLI 迁移到 Antigravity CLI 的内容。

## 展望未来

Antigravity CLI 继续继承并纳入核心 harness 与智能体范式的改进。Antigravity 2.0 针对功能集的全面性进行了优化，而 Antigravity CLI 则针对速度与低开销进行了优化。

我们很高兴通过 Antigravity CLI 扩展 Google Antigravity 的产品阵容，它仍将是 Antigravity 整体产品的重要组成部分。
