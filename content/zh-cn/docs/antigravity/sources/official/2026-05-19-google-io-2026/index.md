---
title: "Google Antigravity @ I/O 2026"
linkTitle: "I/O 2026 公告汇总"
date: 2026-05-19
originalTitle: "Google Antigravity @ I/O 2026"
sourceUrl: "https://antigravity.google/blog/google-io-2026/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 多智能体]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：汇总 Google I/O 2026 首日发布的 Antigravity 生态公告：Antigravity 2.0、Antigravity CLI、通过 Gemini API 访问的 Antigravity agent、Antigravity SDK，以及 AI Studio Build 使用 Antigravity harness 并支持导出到 Antigravity。同时宣布 Antigravity 2.0 与 CLI 通过 Gemini Enterprise Agent Platform 向 Google Cloud 客户开放，并推出 $100/月的 Google AI Ultra 方案与 $100 bonus credits。Gemini 3.5 Flash 成为 Antigravity 默认 Gemini Flash 模型，原文给出 Terminal-Bench 2.1（76.2%）、GDPval-AA（1656 Elo）、MCP Atlas（83.6%）、CharXiv Reasoning（84.2%）等数据，并称对 Antigravity 限时快 12x。文中还提到 agent team 能力与 Android、Chrome、Firebase、Science Skills 等技能。

**保留理由**：一页覆盖 I/O 2026 全部产品与价格公告，并给出 Gemini 3.5 Flash 的具体基准分数和 12x 加速等数字。

---

Google Antigravity @ I/O 2026

以防你错过了，我们在 Google I/O 2026 首日宣布了*很多*内容！下面是我们宣布的所有内容的快速概览，并附上了解更多信息的链接。

## Google Antigravity 生态系统

我们宣布了这些构件：它们将 Google Antigravity 从单一产品变成一个协调一致的生态系统——Google 为构建者打造的统一 agent 工作平台。

我们推出了 **Google Antigravity 2.0**，一款独立桌面应用，朝着我们打造独立 agent 聚焦界面的愿景迈出了第一个重大步骤。[阅读更多](https://antigravity.google/blog/introducing-google-antigravity-2)。

一种使用相同 agent 的 CLI 体验？那就是 **Google Antigravity CLI**，直接从终端调用、监控并与 Antigravity agent 交互的最轻量方式。[阅读更多](https://antigravity.google/blog/introducing-google-antigravity-cli)。

我们还让你可以直接访问 agent。通过 Gemini API 提供的 **Antigravity agent** 现已可用，可用于以编程方式查询该 agent。[阅读更多](https://blog.google/innovation-and-ai/technology/developers-tools/managed-agents-gemini-api)。

**Google Antigravity SDK** 今天以预览形式提供，开发者可以使用与 Gemini 协同优化的 Antigravity agent harness 构建自定义 agent，并对其部署拥有完全控制权。[阅读更多](https://antigravity.google/blog/introducing-google-antigravity-sdk)。

在 Google AI Studio Build 中开始原型设计，但意识到你想继续在本地开发？AI Studio Build 现在也使用 Antigravity agent harness，并且我们共同推出了新的 **AI Studio Build 到 Antigravity 的导出流程（export flow）**，它不仅能带来你的代码，还能带来你完整 agent 对话的上下文。[阅读更多](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-studio-io-2026)。

我们首次将 Antigravity 生态系统带给 Google Cloud 客户：Antigravity 2.0 和 Antigravity CLI **通过 Gemini Enterprise Agent Platform 向 Google Cloud 客户开放**。[阅读更多](https://antigravity.google/blog/google-antigravity-for-enterprises)。

为了大规模构建，我们宣布了新的每月 $100 的 Google AI Ultra 套餐。这个新套餐为你提供 Antigravity 的优先访问权，以及 Google AI Pro 套餐五倍的容量。根据客户使用情况和反馈，我们简化了每月 AI 额度（AI credit）系统。最后，作为对 Google AI Ultra 订阅者的感谢，我们还将在即将到来的假日周末赠送 $100 的额外额度（bonus credits），供你扩大对 Antigravity 和你的 agent 的试验规模。[阅读更多](https://antigravity.google/blog/changes-to-antigravity-plans)。

## Antigravity 核心 agent

Antigravity agent 不仅出现在更多地方，而且能力也强大得多。

为 agent 和编程提供前沿性能的 **Gemini 3.5 Flash**，现在是 Google Antigravity 上默认的 Gemini Flash 模型。它是我们迄今最强的 agent 与编程模型，在 Terminal-Bench 2.1（76.2%）、GDPval-AA（1656 Elo）和 MCP Atlas（83.6%）等具有挑战性的编程与 agent 基准测试中胜过 Gemini 3.1 Pro，并在多模态理解（CharXiv Reasoning 上 84.2%）方面领先。通常情况下，3.5 Flash 比其他前沿模型快 4 倍，但在限定时间内，得益于一些进一步的优化，它在 Antigravity 上快 12 倍。[阅读更多](https://antigravity.google/blog/gemini-3-5-flash-in-google-antigravity)。

也不要被「Flash」这个名字骗了。我们的研究人员已经能够编排 Antigravity agent，利用 Gemini 3.5 Flash 自主完成非常令人印象深刻的任务，例如完整构建一个可运行的操作系统。我们也把这种**智能体团队能力（agent team capability）**的预览带给你！[阅读更多](https://antigravity.google/blog/google-antigravity-built-an-os)。

这些复杂任务之所以可能，要归功于 Antigravity agent harness 的新核心原语，包括**动态子智能体（dynamic subagents）、异步任务管理和钩子（hooks）**。[阅读更多](https://antigravity.google/blog/google-io-2026-feature-deep-dive)。

## 产品功能

在 Antigravity 2.0 和 Antigravity CLI 中，我们引入了许多备受请求的产品功能，让与 agent 协作更高效、更可信、更有价值。

我们在 Antigravity 2.0 中引入了**定时任务（Scheduled Tasks）**，agent 会按照预先指定的 cron 日程，使用你预先指定的任务被调用。

有了这么多 agent，我们通过引入**项目、worktree 支持以及新的侧边栏管理**来精简这些 agent 的管理和组织。

我们个人最喜欢的功能之一？**实时语音转写**现在使用最新的 Gemini Audio 模型提供，因为说话比打字快得多。

当然，还有更多新产品功能，包括一批备受请求的**斜杠命令**。查看我们更新后的[文档](https://antigravity.google/docs/getting-started)，并[阅读更多](https://antigravity.google/blog/google-io-2026-feature-deep-dive)关于所有这些新产品功能的内容！

## 为你打造的 Google Antigravity

我们正在与 Google 各团队合作，让你更轻松地构建*你*想构建的东西。

Android 团队为 Android 开发者向 Google Antigravity 推出了 **Android 技能与 CLI（Android skills and CLI）**，用于端到端构建应用。[阅读更多](https://android-developers.googleblog.com/2026/05/android-cli-stable-1-0-agent-development.html)。

Chrome 团队让 **现代 Web 指南（Modern Web Guidance）** 技能易于使用，使 Web 开发者能够使用 Antigravity 的 agent 按照最新 Web 标准进行开发。[阅读更多](https://developer.chrome.com/docs/modern-web-guidance)。

如果你正在使用 **Firebase** 构建应用，Firebase Skills 为 Antigravity 的 agent 提供额外上下文，以便更快更好地构建。[阅读更多](https://firebase.blog/posts/2026/05/google-io-2026-announcements)。

最后，我们开始扩展到专业垂直领域，推出了新的 **科学技能（Science Skills）** 组合包。它整合了来自 30 多个主要生命科学数据库的见解，帮助研究人员在几分钟而不是几小时内完成复杂且往往手动的工作流。[阅读更多](https://storage.googleapis.com/deepmind-media/papers/google_deepmind_science_skills_for_antigravity_towards_efficient_and_reliable_scientific_workflows.pdf)。
