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
translation: 已翻译
collectedAt: 2026-12-02
tags: [产品形态, 运行环境, 安全, 多智能体]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：Claude Code on the web 以研究预览形式推出，可在浏览器中分派编码任务，任务运行在 Anthropic 托管的云基础设施上，连接 GitHub 仓库后可跨仓库并行运行多个任务，自动创建 PR 并给出变更摘要。每个会话在独立环境中运行，带实时进度跟踪，可中途引导。执行在带网络和文件系统限制的隔离沙箱中，Git 操作经安全代理服务，只能访问已授权的仓库，网络域名可自定义（例如允许下载 npm 包）。同时在 iOS 应用提供移动端预览。云端会话与其他 Claude Code 用量共享速率限制。2026 年 9 月 23 日的更新注明，云端会话已对 Pro、Max、Ultra、Team 用户及部分 Enterprise 席位正式可用。

**保留理由**：给出 Claude Code 云端执行形态的隔离沙箱、Git 代理和网络配置方式，以及并行任务和移动端入口。

---

Claude Code on the web（网页版 Claude Code）

***更新：**云端会话（原名为 Claude Code on the web）现已面向 Pro、Max、Ultra 和 Team 用户，以及拥有高级席位（premium seats）或 Chat + Claude Code 席位（seats）的 Enterprise 用户正式可用。最新信息请阅读[文档](https://code.claude.com/docs/en/claude-code-on-the-web)，或我们的[云端会话实地指南](https://claude.dev/blog/claude-code-in-the-cloud/)。2026 年 9 月 23 日。*

今天，我们推出 Claude Code on the web，这是一种直接从浏览器委派编码任务的新方式。

目前以研究预览形式处于 beta 阶段，你可以把多个编码任务指派给 Claude，这些任务运行在 Anthropic 托管的云基础设施上，非常适合处理 bug 积压、常规修复或[并行开发工作](https://claude.com/resources/articles/claude-code-desktop-redesign)。

## 并行运行编码任务

Claude Code on the web 让你无需打开终端就能启动编码会话。连接你的 GitHub 仓库，描述你的需求，Claude 便负责实现。

每个会话都在各自隔离的环境中运行，并有实时进度跟踪，你可以在 Claude 处理任务的过程中主动引导它调整方向。

[视频：Claude Code on the web](https://www.youtube.com/watch?v=s-avRazvmLg)

有了在云端运行的 Claude Code，你现在可以从一个界面**跨不同仓库并行运行多个任务**，并通过自动创建 PR 和清晰的变更摘要**更快地交付**。

## 适配各种工作流

网页界面是对你现有 Claude Code 工作流的补充。在云端运行任务对以下场景尤其有效：

- 回答关于项目如何运作、仓库之间如何映射的问题
- 修复 bug 以及常规的、定义明确的任务
- 后端改动，此时 Claude Code 可以用测试驱动开发来验证改动

你也可以在移动端使用 Claude Code。作为这次研究预览的一部分，我们在 iOS 应用中提供 Claude Code，让开发者可以随时随地和 Claude 一起探索编码。这是一个早期预览，我们希望根据你的反馈快速改进移动端体验。

## 安全优先的云端执行

每个 Claude Code 任务都在[带网络和文件系统限制的隔离沙箱环境](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents#chapter-4)中运行。Git 交互通过一个安全的代理服务处理，确保 Claude 只能访问已授权的仓库——帮助在整个工作流中保护你的代码和凭据。

你还可以添加自定义网络配置，选择 Claude Code 可以从其沙箱连接哪些域名。例如，你可以允许 Claude 通过互联网下载 npm 包，以便运行测试和验证改动。

想深入了解 Claude Code 的沙箱方案，请阅读我们的[工程博客](https://www.anthropic.com/engineering/claude-code-sandboxing)和[文档](https://docs.claude.com/en/docs/claude-code/sandboxing)。

## 开始使用

Claude Code on the web 现已以研究预览形式面向 Pro 和 Max 用户提供。访问 [claude.com/code](https://claude.ai/code) 连接你的第一个仓库并开始委派任务。

基于云的会话与其他所有 Claude Code 用量共享速率限制。[浏览我们的文档](https://docs.claude.com/en/docs/claude-code/claude-code-on-the-web)了解更多。
