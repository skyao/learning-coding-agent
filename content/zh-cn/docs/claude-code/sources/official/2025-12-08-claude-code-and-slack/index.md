---
title: "Claude Code 与 Slack"
linkTitle: "Claude Code 接入 Slack"
date: 2025-12-08
originalTitle: "Claude Code and Slack"
sourceUrl: "https://claude.com/resources/articles/claude-code-and-slack"
altUrls: ["https://claude.com/blog/claude-code-and-slack"]
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [协作流程, 产品形态, 功能更新]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：可直接从 Slack 向 Claude Code 委派任务，以 beta 研究预览形式推出。在 Slack 中 @Claude，Claude 会判断消息是否为编码任务，是则自动创建 Claude Code 会话，也可手动指定按编码任务处理。Claude 收集频道和线程中近期消息作为上下文，并根据已在 Claude Code on the web 认证的仓库自动选择运行任务的仓库。会话进行中 Claude 向 Slack 线程回报状态，完成后给出完整会话链接和直接打开 PR 的链接。使用需要已安装 Claude 的 Slack 应用，并具备 Claude Code on the web 的访问权限。

**保留理由**：说明 Slack 作为任务入口时，上下文收集、仓库选择和结果回传到 PR 的流程，属于协作流程与云端会话的结合。

---

Claude Code 与 Slack

今天我们推出直接从 Slack 向 Claude Code 委派任务的能力。目前以 beta 研究预览形式提供，Claude 让把 Slack 对话中的上下文带入编码会话变得很容易。

[视频：Claude Code 与 Slack](https://www.youtube.com/watch?v=XpXImenrSPI)

## **从讨论到实现**

工程工作周围的关键上下文往往存在于 Slack 中，包括 bug 报告、功能请求和工程讨论。当出现 bug 报告或队友需要修代码时，你现在可以在 Slack 中 @Claude，让它利用周围的上下文自动启动一个 Claude Code 会话。可用于：

- **bug 调查与修复**：在 bug 被报告后立即让 Claude 调查并修复。
- **快速代码评审与修改**：让 Claude 根据团队反馈实现小功能或重构代码。
- **协作调试**：当团队讨论提供了关键上下文——错误复现或用户报告——Claude 可以利用这些信息来指导其调试思路。

## **自动把任务路由到 Claude Code**

这项功能扩展了现有的 [Claude Slack 应用](https://claude.com/resources/articles/claude-and-slack)，让 Claude 可以把任务转交给 Claude Code on the web。当你在 Slack 中提及 @Claude 时，Claude 会查看你的消息以判断它是否为编码任务。如果是，就会自动创建一个新的 Claude Code 会话。你也可以手动告诉 Claude 把请求当作编码任务处理。

Claude 会从 Slack 中最近的频道和线程消息收集上下文，送入 Claude Code 会话。它会根据这些上下文，结合你已在 Claude Code on the web 中认证的仓库，自动选择在哪个仓库上运行任务。

随着 Claude Code 会话推进，Claude 会把状态更新发回你的 Slack 线程。完成后，你会看到完整会话的链接（可在其中审阅改动），以及打开 pull request 的直接链接。

## **开始使用**

开始前，请确保已通过 [Slack App Marketplace](https://slack.com/marketplace/A08SF47R6P4) 在你的 Slack 工作区安装 Claude 应用。安装后，用你的 Claude 账号完成认证，然后就可以 @Claude 提出编码任务。你需要有 [Claude Code on the web](https://claude.com/resources/articles/claude-code-on-the-web) 的访问权限，Claude 才能转交编码任务。

[浏览文档](https://code.claude.com/docs/en/slack)了解更多。
