---
title: "Claude Code 现已支持 artifacts"
linkTitle: "支持 artifacts"
date: 2026-06-18
originalTitle: "Claude Code now supports artifacts"
sourceUrl: "https://claude.com/resources/articles/artifacts-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”。页面中的 YouTube 嵌入未出现在抽取结果里，已从 HTML 找出并按所在位置补为视频链接占位行。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：Claude Code 开始支持 artifacts，可将会话中的工作进度转成实时、可分享的交互式网页，例如 PR 讲解、系统说明、仪表盘和发布清单，并随会话推进自动更新。Artifact 基于会话完整上下文（代码库、连接器和对话）构建，发布更新时同一链接原地刷新并保留版本历史，还有画廊用于浏览和管理。每个 artifact 默认仅作者可见，可从页面分享给团队或组织，但只有经过认证的组织成员可查看，不能设为公开；管理员可通过组织级开关、基于角色的范围、保留策略和合规 API 管理访问。该功能以 beta 提供给 Claude Team 和 Enterprise 组织，在 Claude Code CLI 和桌面应用中使用，生成的页面可在任意浏览器查看。

**保留理由**：介绍 artifacts 的功能形式、会话上下文来源、版本与分享机制，以及仅限组织内可见的权限和合规管理方式。

---
