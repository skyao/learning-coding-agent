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
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、分享按钮与相关文章推荐，图片下载到 `images/`。原文存为 original.md，已翻译。

**内容摘要**：Google 宣布将精力统一到 Google Antigravity，并提供新的终端体验 Antigravity CLI；Gemini CLI 已有数百万用户、超过 100,000 个 GitHub 星标、6,000 个合并 PR 和数百名贡献者。Antigravity CLI 由 Go 构建，保留 Agent Skills、Hooks、Subagents 和 Extensions（现为 Antigravity 插件）等关键功能，但与 Gemini CLI 并非一开始就 1:1 功能对齐。即日起 Antigravity CLI 向所有人开放；2026 年 6 月 18 日起，Gemini CLI 和 Gemini Code Assist IDE 扩展将停止为 Google AI Pro、Ultra 及免费个人版用户服务，Gemini Code Assist for GitHub 同日停止新安装，随后数周停止处理请求。企业客户通过 Gemini Code Assist Standard 或 Enterprise 许可，或通过 Google Cloud 使用 Gemini Code Assist for GitHub 的访问保持不变，Gemini CLI 仍可通过付费 Gemini 和 Gemini Enterprise Agent Platform API 密钥访问。

**保留理由**：记录 Gemini CLI 向 Antigravity CLI 过渡的官方时间表、功能取舍与企业豁免边界，是这条产品线终止过程的一手公告。

---

重要更新：从 Gemini CLI 过渡到 Antigravity CLI

![Gemini CLI 与 Antigravity CLI 博客头图](images/img-01-585ac8.png)

去年我们推出 Gemini CLI 时，目标是把 Gemini 的魔力直接带入你的终端。一路走来，我们从数百万用户的社区中学到了很多——超过 100,000 个 GitHub 星标、6,000 个合并的 pull request 和数百名贡献者，其中包括：你们喜欢好的终端 UI，欣赏我们每周发布版本的节奏，而你们的工作流已经超越了 2025 年初的那些日子。

Gemini CLI 证明了终端可以成为智能体式任务的绝佳界面，但你们的需求发生了变化。你现在需要多个智能体相互通信，以拆分工作并解决复杂问题。这意味着你的终端工具需要与工作流其余部分共享统一的后端。

倾听你们的反馈让一件事变得清晰：要最好地服务你们，我们需要把精力集中到一个为当今多智能体现实而构建的单一产品上。为了交付你们构建未来所需的单一平台，我们正在把努力统一到 [Google Antigravity](http://antigravity.google/blog/introducing-google-antigravity-2-0)——我们首要的智能体优先开发平台，它包括强大的服务器端 harness 和全新的终端体验：[Antigravity CLI](http://antigravity.google/blog/introducing-google-antigravity-cli)。

虽然不会一开始就实现 1:1 的功能对等，但我们确保 Antigravity CLI 保留了 Gemini CLI 最关键的几个功能：Agent Skills、Hooks、子智能体（Subagents）和 Extensions（现在作为 Antigravity 插件）。无论你使用 Gemini CLI 来获取快速、有依据的答案、搭建和构建新的编码项目，还是帮助配置云基础设施，你仍然可以直接在 Antigravity CLI 中完成所有这些事情。为了改善你的体验，我们专注于对你最重要的事情，例如：

- 更快的执行：Antigravity CLI 用 Go 构建，更敏捷、响应更快。
- 异步工作流：Antigravity CLI 在后台为复杂任务编排多个智能体，让你可以运行大规模重构或研究多个主题，而不会锁住终端会话。
- 统一架构：Antigravity CLI 与 [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2-0)（新的 Antigravity 桌面应用）共享相同的智能体 harness，确保未来对核心智能体的所有改进都会自动应用到任何你使用它们的地方。

### **面向消费者的重要时间线**

从今天起，[Antigravity CLI](https://antigravity.google/download) 向所有人开放。

2026 年 6 月 18 日，Gemini CLI 和 Gemini Code Assist IDE 扩展将停止为 Google AI Pro 和 Ultra，以及免费使用 [Gemini Code Assist for individuals](https://developers.google.com/gemini-code-assist/docs/overview#supported-features-gca) 的用户处理请求。

我们在这里帮助你的过渡到 Antigravity CLI 和 Antigravity 2.0 尽可能顺利。你现在就可以通过我们的[技术文档](http://antigravity.google/docs/gcli-migration)开始，我们将在未来几周发布视频演示。

对于 [Gemini Code Assist for GitHub](https://developers.google.com/gemini-code-assist/docs/review-repo-code)，这一变化同样适用：2026 年 6 月 18 日起，GitHub 组织将无法进行新安装，随后几周内请求也将停止处理。

### **面向企业客户**

如果你的组织通过 Gemini Code Assist Standard 或 Enterprise 许可证使用 Gemini CLI 或我们的 IDE 扩展，或者你的组织通过 Google Cloud 使用 Gemini Code Assist for GitHub，你的访问权限保持不变。我们将继续支持 Gemini CLI 和 Gemini Code Assist，提供对最新 Gemini 模型及其他更新的访问。Gemini CLI 仍可通过付费 Gemini 和 Gemini Enterprise Agent Platform API key 访问。如果你也想尝试 Antigravity CLI，现在就可以用你的 [Google Cloud 项目](http://antigravity.google/blog/google-antigravity-for-enterprises)使用它。

我们欢迎你在 Antigravity CLI [社区论坛](https://github.com/google-antigravity/antigravity-cli)中提供反馈，特别是如果你有希望在这次过渡期间提出的功能请求。我们期待看到你接下来用 Antigravity 2.0 和 Antigravity CLI 构建的东西。

在 [io.google](https://io.google/2026/?utm_source=blogpost&utm_medium=pr&utm_campaign=devblogs&utm_content=) 上探索这一公告以及所有 Google I/O 2026 更新。
