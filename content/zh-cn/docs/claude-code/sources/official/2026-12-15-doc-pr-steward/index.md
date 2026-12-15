---
title: "文档：PR Steward"
linkTitle: "PR Steward"
date: 2026-12-15
originalTitle: "PR Steward"
sourceUrl: "https://code.claude.com/docs/en/pr-steward"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：PR Steward 是团队开放 GitHub pull request 上的 agent，会向分支推送提交以处理评审反馈、尝试修复失败检查和解决合并冲突，让团队开完 PR 后即可继续下一项变更；它处于 public beta，面向 Team 和 Enterprise 计划，启用需 Claude 组织 Owner。它在云会话中工作，在 PR 上推送提交和回复评论而无需先询问；仓库设置为 On 时，它在 PR 打开、重新打开、草稿转为 ready，或对尚未启动过的开放 PR 首次有新推送时启动，并跳过草稿、来自 fork 的 PR 和没有写权限者打开的 PR。PR Steward 设计为不批准或合并 PR，审批要求应靠分支保护；在单个 PR 上停止需移除 claude-pr-steward-watching 标签或评论 @claude stop。它修复失败检查、合并冲突、评审意见、评审 bot 发现（Code Review 标为 Important 的发现，其他 bot 为 lint 发现和 bug）以及 Claude Approvals 检查中可由提交解决的问题；与以用户身份运行并计入个人用量的 auto-fix、/steward 不同，PR Steward 以 Claude GitHub App 身份行动并向组织计费，用量按 token 计入 usage credits，在 Owner 设置前没有自身支出上限。

**保留理由**：说明 PR Steward 的触发条件、修复范围、与 auto-fix 及 /steward 的区别、可用计划和计费方式。

---

PR Steward

> 让 PR Steward 为你的 GitHub 拉取请求（pull request）推送修复，处理失败的检查、合并冲突和评审反馈

PR Steward 是一个在你团队开放的 GitHub 拉取请求（pull request）上工作的 agent。它会推送提交以回应评审反馈，并尝试修复失败的检查、解决合并冲突。启用它后，你可以打开一个拉取请求并开始你的下一项改动，同时 PR Steward 处理随之而来的失败检查、冲突和评审评论。它在 Team 和 Enterprise 计划中处于公开测试（public beta）阶段。

> [!TIP]
>
> 要开启 PR Steward，请按照[设置 PR Steward](https://code.claude.com/docs/en/pr-steward-setup.md)操作，这需要你在 Claude 组织中的 Owner 角色。

PR Steward 会从 GitHub 接收问题，在云会话中处理，并在拉取请求上回报：

![PR Steward 示意图：失败的检查、评审评论或合并冲突交给云会话中的 PR Steward，其提交和回复随后出现在 GitHub 上。](images/img-01-20646d.svg)

要停止某个拉取请求上的 PR Steward，移除 `claude-pr-steward-watching` 标签或[评论 `@claude stop`](https://code.claude.com/docs/en/pr-steward-pull-requests#start-or-stop-pr-steward-on-one-pull-request)。

PR Steward 被设计为不批准或合并拉取请求。使用分支保护来要求任何合并前所需的批准。见[批准与合并的限制](https://code.claude.com/docs/en/pr-steward-security.md#limits-on-approvals-and-merges)。

## PR Steward 在拉取请求上的工作

当 PR Steward 监视某个拉取请求时，它会推送提交并回复评论而无需先询问，并且该拉取请求会带有 `claude-pr-steward-watching` 标签。见[PR Steward 会向拉取请求添加什么](https://code.claude.com/docs/en/pr-steward-pull-requests.md#what-pr-steward-adds-to-a-pull-request)。

### PR Steward 何时启动

在 Owner 将 PR Steward 设置为 **On** 的仓库中，它会在你打开拉取请求、重新打开拉取请求，或将草稿（draft）标记为可供评审时启动。它也会在对一个它之前尚未启动过的开放拉取请求进行下一次推送时启动。对于 bot 的拉取请求，它只会[在检查失败后](https://code.claude.com/docs/en/pr-steward-setup.md#when-pr-steward-starts-on-pull-requests-from-bots)自行启动。

PR Steward 会跳过草稿、来自 fork 的拉取请求，以及由没有仓库写权限的人打开的拉取请求。它会跳过 bot 的拉取请求，除非仓库位于 github.com、设置为 **On**，并且[列出了该 bot](https://code.claude.com/docs/en/pr-steward-setup.md#run-pr-steward-on-pull-requests-from-bots)。Owner 可以[更改仓库设置](https://code.claude.com/docs/en/pr-steward-setup.md#choose-when-pr-steward-starts-in-each-repository)，让 PR Steward 包含草稿，或者通常仅在有人要求它启动时才启动。

### PR Steward 修复什么

PR Steward 处理失败的检查、合并冲突、评审反馈以及 Claude Approvals 检查：

* **失败的检查**：当原因位于拉取请求所触碰的代码中时尝试修复
* **合并冲突**：尝试合并基础分支并解决冲突
* **个人的评审评论**：尝试小型、具体的改动，并回复该评论。当请求较大或涉及设计时，可以只回复而不推送
* **评审 bot 的发现**：处理 [Code Review](https://code.claude.com/docs/en/code-review.md) 标记为 **Important** 的发现。对于其他 bot，处理 lint 发现和 bug
* **[Claude Approvals](https://code.claude.com/docs/en/approvals.md) 检查**：当该检查在等待可由提交修复的事项（例如未解决的 Code Review 发现）时，处理该事项。当该检查在等待人的批准时，不予处理。PR Steward 推送后，该检查可以[再次要求批准](https://code.claude.com/docs/en/approvals-policy.md#earlier-approvals-after-a-new-push)

### 停止或限制 PR Steward

要停止单个拉取请求上的 PR Steward，移除 `claude-pr-steward-watching` 标签或[评论 `@claude stop`](https://code.claude.com/docs/en/pr-steward-pull-requests#start-or-stop-pr-steward-on-one-pull-request)。要对以后你打开的拉取请求关闭或限制 PR Steward，请前往 claude.ai 上 **Settings > Code** 中的 [**PR Steward**](https://claude.ai/settings/claude-code#pr-steward)。

## 判断 PR Steward 是否适合你的团队

PR Steward 是 [Claude Ship](https://code.claude.com/docs/en/claude-ship.md) agent 之一，与 Code Review 和 Claude Approvals 并列。在开启它之前，将它与 auto-fix 和 `/steward` 比较，确认你的组织符合条件，并了解它的计费方式。

### PR Steward 与 auto-fix 和 /steward 的区别

[Auto-fix](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests) 和 [`/steward` 命令](https://code.claude.com/docs/en/ship-command#start-a-watch-with-%2Fsteward)也处理失败的检查和评审评论。它们在你自己的会话中运行，以你的身份行动，并计入你自己的用量。PR Steward 以 [Claude GitHub App](https://github.com/apps/claude) 的身份行动，并向你的组织计费。

如果你请求自动修复（auto-fix）一个 PR Steward 正在监视的拉取请求，该请求会失败。见[自动修复不可用](https://code.claude.com/docs/en/pr-steward-troubleshooting.md#auto-fix-is-unavailable)。

### 可用性

PR Steward 适用于位于 github.com 上的仓库，或位于已连接的 [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md) 实例（端口 443）上的仓库。你需要一个处于 [Team 或 Enterprise 计划](https://code.claude.com/docs/en/feature-availability.md#features-that-require-a-claude-subscription)的 Claude 组织。

PR Steward 不适用于已启用[零数据保留（Zero Data Retention）](https://code.claude.com/docs/en/zero-data-retention.md)、应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)，或使用客户管理的加密密钥的组织。

### PR Steward 的费用

PR Steward 的用量按 token 向组织的 [usage credits](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans) 计费。在你[设置上限](https://code.claude.com/docs/en/pr-steward-setup.md#set-pr-steward’s-spend-limits)之前，它没有自己的支出上限；设置上限需要 Owner 角色。

## 下一步

* [设置 PR Steward](https://code.claude.com/docs/en/pr-steward-setup.md)，需要 Owner 角色
* 在拉取请求上[使用 PR Steward](https://code.claude.com/docs/en/pr-steward-pull-requests.md)
* [PR Steward 可以访问什么](https://code.claude.com/docs/en/pr-steward-security.md)
* [排查 PR Steward 问题](https://code.claude.com/docs/en/pr-steward-troubleshooting.md)
