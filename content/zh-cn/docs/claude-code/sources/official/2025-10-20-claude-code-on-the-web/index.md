---
title: "网页版 Claude Code"
linkTitle: "Claude Code on the web"
date: 2025-10-20
originalTitle: "Claude Code on the web"
sourceUrl: "https://claude.com/resources/articles/claude-code-on-the-web"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [产品形态, 运行环境, 安全, 多智能体]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：Claude Code on the web 以研究预览形式推出，可在浏览器中分派编码任务，任务运行在 Anthropic 托管的云基础设施上，连接 GitHub 仓库后可跨仓库并行运行多个任务，自动创建 PR 并给出变更摘要。每个会话在独立环境中运行，带实时进度跟踪，可中途引导。执行在带网络和文件系统限制的隔离沙箱中，Git 操作经安全代理服务，只能访问已授权的仓库，网络域名可自定义（例如允许下载 npm 包）。同时在 iOS 应用提供移动端预览。云端会话与其他 Claude Code 用量共享速率限制。2026 年 9 月 23 日的更新注明，云端会话已对 Pro、Max、Ultra、Team 用户及部分 Enterprise 席位正式可用。

**保留理由**：给出 Claude Code 云端执行形态的隔离沙箱、Git 代理和网络配置方式，以及并行任务和移动端入口。
