---
title: "文档：Claude Ship"
linkTitle: "Claude Ship"
date: 2026-12-15
originalTitle: "Claude Ship"
sourceUrl: "https://code.claude.com/docs/en/claude-ship"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 协作流程, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Ship 是一组帮助团队把 GitHub pull request 准备到可合并的 agent，包含查找逻辑错误、安全漏洞等问题的 Code Review，处理评审反馈和失败检查的 PR Steward，以及按自写审批策略检查的 Claude Approvals。三者可一起带 PR 走完评审、修复和审批决策，但最终什么能合并仍由团队设置和 GitHub 分支规则决定；Claude Ship 面向 Team 和 Enterprise 计划，需 Owner 在 Organization settings > Claude Ship 中按 Code Review、PR Steward、Claude Approvals 顺序逐个 agent、逐个仓库启用（PR Steward 起始设为 Manual (@claude steward)，Approvals 从 observe 模式开始且该模式计费）。Code Review 已 generally available，PR Steward 与 Claude Approvals 为 public beta；启用 Zero Data Retention、HIPAA 配置或 CMEK 的组织不可用。每个 agent 按 token 用量通过组织 usage credits 单独计费，Approvals 为其 classifier 运行和策略要求的 Code Review 计费；符合条件的 Enterprise 组织可申领促销 Claude Ship credits，关闭 usage credits 不会停止已启用 agent 的运行和计费，需按 Approvals、PR Steward、Code Review 的顺序关闭它们（之后 /ship 和 /steward 仍在）。Code Review 的设置已移至 Organization settings > Claude Ship；默认分支上存在 .claude/approvals.yml 后，自动评审通常会在 PR 上停止，除非匹配规则列出 claude/code_review classifier（强制执行和 observe 模式均如此）。

**保留理由**：汇总 Claude Ship 三个 agent 的分工、启用与关闭顺序、计划和合规限制、计费方式及与 /ship、/steward 的关系。

---

Claude Ship

> 认识用于 GitHub 拉取请求（pull request）的 Claude Ship 智能体：Code Review、PR Steward 和 Claude Approvals

Claude Ship 是一组智能体，帮助你的团队把 GitHub 拉取请求准备到可合并的状态：

* [Code Review](https://code.claude.com/docs/en/code-review.md)：查找逻辑错误、安全漏洞和未覆盖的边界情况等问题
* [PR Steward](https://code.claude.com/docs/en/pr-steward.md)：处理评审反馈和失败的检查
* [Claude Approvals](https://code.claude.com/docs/en/approvals.md)：按你编写的审批策略检查拉取请求

它们可以一起让一个拉取请求走完评审、修复和审批决策，这样你的团队就不必手动管理每一步。最终什么能合并由你的设置和 GitHub 分支规则决定。Claude Ship 适用于 [Team 和 Enterprise 计划](#who-can-use-claude-ship)。

要开启这些智能体，请前往[设置 Claude Ship](#set-up-claude-ship)。

> [!NOTE]
>
> 要在本地对你自己的某个拉取请求获得评审和修复，请在 Claude Code 中运行 [`/ship`](https://code.claude.com/docs/en/ship-command)。

## Claude Ship 智能体

这张图展示了每个智能体在拉取请求中的职责，以及由你和 GitHub 负责的部分：

![一张拉取请求示意图，开启了全部三个 Claude Ship 智能体：Code Review 发现问题，PR Steward 推送修复，而一次修复可以启动新一轮评审。Claude Approvals 应用你的策略，合并则遵循你的分支规则。](images/img-01-638891.svg)

> [!NOTE]
>
> Claude Ship 使用 AI，可能会遗漏 bug、安全漏洞或其他问题。

### Code Review 发现问题

[Code Review](https://code.claude.com/docs/en/code-review.md) 会结合周围的代码阅读变更。它把发现的问题作为内联评论发布在受影响的行上，并按严重程度排序。

### PR Steward 推送修复

[PR Steward](https://code.claude.com/docs/en/pr-steward.md) 处理失败的检查、合并冲突，以及来自人员和评审机器人（例如 Code Review）的评审评论。它会推送包含其修复的提交。

Steward 的设计使其不会批准或合并拉取请求。请使用分支保护来要求在你想要的批准齐全后才能合并。请参阅[对批准和合并的限制](https://code.claude.com/docs/en/pr-steward-security.md#limits-on-approvals-and-merges)。

### Claude Approvals 应用你的策略

[Claude Approvals](https://code.claude.com/docs/en/approvals.md) 是一项检查，报告还有谁需要批准。你编写它的策略文件，策略可以设定对某一路径的更改需要多少人批准，以及 Claude 可以在何处发布批准评审。只有当你在 GitHub 中[把它设为必需检查](https://code.claude.com/docs/en/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)时，该检查才会阻止合并；在观察模式（observe mode）下通常不会阻止。

> [!WARNING]
>
> 如果你使用 GitHub 自动合并或合并队列，并且策略不要求任何人的批准，那么更改可能在无人操作的情况下被合并。请参阅[未经人工评审的合并](https://code.claude.com/docs/en/approvals-github-rules.md#merges-without-human-review)。

## 设置 Claude Ship

前往 [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship) 进行 Claude Ship 的设置。你需要 [Owner 角色](https://code.claude.com/docs/en/server-managed-settings.md#access-control)。

在一个仓库中一次开启一个智能体，顺序如下：

1. [设置 Code Review](https://code.claude.com/docs/en/code-review-setup.md)
2. [设置 PR Steward](https://code.claude.com/docs/en/pr-steward-setup.md)。一开始将仓库设为 [**Manual (@claude steward)**](https://code.claude.com/docs/en/pr-steward-setup.md#choose-when-pr-steward-starts-in-each-repository)。在你设置之前，PR Steward 没有自己的支出上限。
3. [设置 Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md)。仓库中的策略文件会启动它，因此请查看[谁可以开启它](https://code.claude.com/docs/en/approvals.md#who-can-turn-approvals-on-or-off)。从观察模式开始，在该模式下 **Claude Approvals** 检查会报告你的策略将做出什么决定。观察模式会计费。请参阅 [Approvals 的费用](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs)。

### 如果你已经使用 Code Review

Code Review 的设置已移至 [**Organization settings > Claude Ship**](https://claude.ai/admin-settings/claude-ship)。

一旦默认分支上存在 Claude Approvals 策略文件 `.claude/approvals.yml`，拉取请求上的自动评审通常就会停止，除非匹配规则中列出了 `claude/code_review` [分类器（classifier）](https://code.claude.com/docs/en/approvals-classifiers.md)。这适用于强制执行的策略和观察模式。要保留自动评审，请[把该分类器添加到规则中](https://code.claude.com/docs/en/approvals-policy.md#advisory)。

## 计划和计费

Claude Ship 面向 Team 和 Enterprise 计划的组织。

### 谁可以使用 Claude Ship

Code Review 已正式可用（generally available）。PR Steward 和 Claude Approvals 处于公开测试版（public beta）。启用了[零数据保留（Zero Data Retention）](https://code.claude.com/docs/en/zero-data-retention.md)、应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)或使用客户管理加密密钥的组织无法使用这些智能体。Approvals 有[更多限制](https://code.claude.com/docs/en/approvals.md#availability)。

### 每个 Claude Ship 智能体如何计费

每个智能体都根据 token 用量通过你组织的[用量额度（usage credits）](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)单独计费，与你的计划包含的用量分开计算。Approvals 为[分类器](https://code.claude.com/docs/en/approvals-classifiers.md)运行以及策略要求的 Code Review 计费。

> [!NOTE]
>
> 符合条件的 Enterprise 组织可以申领促销性的 Claude Ship 额度。关于谁符合条件、额度和日期，请参阅[额度条款](https://support.claude.com/en/articles/17603594-free-code-review-promotional-credits-for-claude-enterprise)。

如果你在 [**Organization settings > Usage**](https://claude.ai/admin-settings/usage) 中关闭用量额度，已开启的智能体仍会继续运行并向你的组织计费。要停止其费用，请按[关闭 Claude Ship](#turn-off-claude-ship) 操作。

查看每个智能体的费用：

* [Code Review](https://code.claude.com/docs/en/code-review-costs.md)
* [PR Steward](https://code.claude.com/docs/en/pr-steward-setup.md#set-pr-steward’s-spend-limits)
* [Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs)

## 关闭 Claude Ship

先关闭 Approvals，再关闭 Code Review，因为即使 Code Review 已关闭，策略仍可能启动计费的评审：

1. [关闭 Approvals](https://code.claude.com/docs/en/approvals-setup.md#turn-off-approvals)
2. [关闭 PR Steward](https://code.claude.com/docs/en/pr-steward-setup.md#turn-off-pr-steward)
3. [关闭 Code Review](https://code.claude.com/docs/en/code-review-setup.md#turn-off-code-review-or-remove-a-repository)

关闭这些智能体后，`/ship` 和 `/steward` 命令仍然开启。关于[如何为你的组织关闭它们](https://code.claude.com/docs/en/ship-command.md#turn-off-%2Fship-and-%2Fsteward-for-your-organization)。

## 相关资源

* [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) 和 [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md)：在你自己的 CI 中运行 Claude Code
* [在本地评审代码](https://code.claude.com/docs/en/code-review-local.md)：在推送之前在终端中获得评审
