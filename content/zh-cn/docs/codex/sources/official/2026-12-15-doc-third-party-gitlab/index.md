---
title: "Codex 文档：用 Codex 评审 GitLab 合并请求"
linkTitle: "GitLab MR 评审"
date: 2026-12-15
originalTitle: "Review GitLab merge requests with Codex"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/gitlab"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 开放与价格]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文没有图片文件；文档含一个指向旧版 cloud chat 的说明链接和多个 GitLab 帮助中心链接，均保留原始 URL。待翻译。

**内容摘要**：文档说明如何用 Codex 代码评审对 GitLab merge request 进行评审：Codex 阅读 MR diff、遵循仓库指引，并在 MR 上发布聚焦严重问题的 GitLab 讨论和备注。GitLab 代码评审集成处于 beta 阶段，对所有 ChatGPT 套餐可用，运行在 Codex cloud 中，不包含桌面应用中类似 Create pull request 的 GitHub 风格仓库控制。文档介绍 GitLab.com 与自托管或 Dedicated GitLab 的连接方式、服务账号和个人访问令牌的创建与权限（Developer 访问、api scope、至少 30 天有效期），以及通过项目或群组 webhook 启用活动（需要 GitLab 19.0 或更新版本，群组 webhook 需要 Premium 或 Ultimate）。评审可通过 @codex review 手动触发或按 On MR open、On every push、Smart Trigger (Experimental) 自动触发，并可用 AGENTS.md 定制规则。文档还说明修复评审发现的问题和其他编码任务需要配置项目环境，并给出排障要点。

**保留理由**：这是 Codex 代码评审接入 GitLab 的官方说明，包含 beta 状态、自托管 GitLab 的服务账号与 webhook 配置以及群组级活动设置，是已收 GitHub 评审资料之外的新渠道细节。
