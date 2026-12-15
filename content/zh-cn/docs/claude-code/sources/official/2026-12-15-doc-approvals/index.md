---
title: "文档：Claude Approvals"
linkTitle: "Claude Approvals"
date: 2026-12-15
originalTitle: "Claude Approvals"
sourceUrl: "https://code.claude.com/docs/en/approvals"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Approvals 是 GitHub pull request 上的检查，报告仍需谁批准，依据仓库中 .claude/approvals.yml 策略文件设定路径变更需几人批准以及 Claude 可在何处批准。检查名为 Claude Approvals，标题会说明缺少什么如 Waiting on human review from any person (1/2)，以 (observe mode) 开头表示策略未强制执行；Claude 还会发带原因的评论，并在策略允许时由 claude[bot] 或 claude-approvals[bot] 提交批准评审。规则可依据路径、PR 事实（变更行数、作者、目标分支等）或 classifier 的答案写条件，条件无法读取 CI 结果；示例策略要求所有变更需 2 人、Claude 仅评论（claude: comments），并用 advisory 保留自动 Code Review。Approvals 是 Claude Ship 的一部分，在 Team 和 Enterprise 计划上以 public beta 提供，可用于 github.com 含 GitHub Enterprise Cloud；启用 Zero Data Retention、HIPAA 配置或 CMEK 时不可用，使用 FERPA 或 Access Transparency 设置时无法启动。要让检查阻止合并需在 GitHub 将其设为必需检查并强制执行策略；seats 为 1 时作者可独自满足，seats 为 0 时无需人工评审即可合并；默认策略文件在目录中会使自动 Code Review 停止，除非规则中列出 claude/code_review classifier。

**保留理由**：解释 Approvals 的策略文件、检查标题与评论、兼容性限制、免人工评审条件及与 Code Review 的配合方式。

---

Claude Approvals

> 通过策略文件和一个拉取请求检查，设置 GitHub 仓库中每个路径需要多少人批准，以及 Claude 可以在哪里批准

Claude Approvals 是 GitHub 拉取请求上的一项检查，用于报告还有谁需要批准。它遵循一份[策略（policy）](https://code.claude.com/docs/en/approvals-policy.md)——仓库中的一个文件，可设定对某个路径的变更需要多少人批准，以及 Claude 可以在哪里批准。

> [!TIP]
>
> 要在仓库中开启 Claude Approvals，请按照[设置 Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md)操作。

为评估一个拉取请求，Approvals 会读取策略、找出适用的规则并统计批准数：

![Claude Approvals 如何评估拉取请求的示意图。Approvals 读取默认分支上的策略，找出适用的规则并采用最严格的一条，然后统计批准数。拉取请求上会出现一项检查和一条评论。如果策略允许，还会出现一条批准评审。](images/img-01-677bee.svg)

使用 Approvals 可以设置一项变更需要多少人批准：风险高的变更要求更多人，常规变更要求更少人。例如，你可以要求计费相关代码需要两人批准，而一旦 [Code Review](https://code.claude.com/docs/en/code-review.md) 通过，测试夹具（test fixture）只需一人。

> [!NOTE]
>
> 关于 Claude Code 会话中的权限提示，见[配置权限](https://code.claude.com/docs/en/permissions.md)。

## 在拉取请求上找到 Claude Approvals

Approvals 会在它评估的拉取请求上添加一项名为 **Claude Approvals** 的检查。检查的标题会说明还需要什么，例如 **等待任意人员进行人工评审（1/2）**。标题如果以 **（观察模式）** 开头，表示检查运行时策略尚未强制执行。在[观察模式（observe mode）](#set-up-claude-approvals)下，检查会显示你的策略将会做出什么决定。

Claude 还会发布一条评论说明原因。在策略允许的地方，Claude 可以发布一条批准评审：

* **在 Claude GitHub App 报告该检查的 github.com 仓库中**：该评审来自 `claude[bot]`
* **在 `claude[bot]` 打开的拉取请求上**：添加 [Claude Approvals GitHub App](https://code.claude.com/docs/en/approvals-pull-requests.md#pull-requests-that-claude-opens)之后，该评审来自 `claude-approvals[bot]`

常见标题及各自的处理方法，见[找到你的审批状态和下一步操作](https://code.claude.com/docs/en/approvals-pull-requests.md#find-your-approval-status-and-what-to-do-next)。如果某个拉取请求没有检查，见[没有出现 Claude Approvals 检查](https://code.claude.com/docs/en/approvals-troubleshooting.md#no-claude-approvals-check-appeared)。

## 策略示例

你在 `.claude/approvals.yml` 中把策略写成一列规则。

该策略只有一条规则，要求每项变更都需要两人：

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people, and Claude doesn't approve."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
```

策略的每一部分各设定一件事：

* **`mode: observe`**：以[观察模式](#set-up-claude-approvals)启动该策略
* **`purpose`**：说明该规则存在的原因
* **`paths`**：指定该规则匹配的文件，这里是所有文件
* **`seats: 2`**：要求两人，其中一人[可以是作者](https://code.claude.com/docs/en/approvals-policy.md#whether-a-pull-request’s-author-counts)
* **`claude: comments`**：表示 Claude 不批准
* **`advisory`**：[保留自动 Code Review](#keep-automatic-code-reviews)

你也可以给规则添加条件，条件可以读取有关拉取请求的事实（fact）和分类器（classifier）的答案：

* **有关拉取请求的[事实](https://code.claude.com/docs/en/approvals-policy.md#if)**：例如更改了多少行、谁打开的、目标分支是哪个
* **[分类器](https://code.claude.com/docs/en/approvals-classifiers.md)的答案**：模型对某个问题的判断，例如变更的风险有多高

条件无法读取 CI 结果，因此请在 GitHub 中把 CI 保留为单独的必需检查。

## 开启 Approvals 之前

在向仓库添加策略文件之前，请检查你的组织是否符合条件，以及谁可以开启或关闭 Approvals。然后了解 Approvals 会对合并、Code Review 和计费带来哪些变化。

### 可用性

Approvals 面向位于 [Team 和 Enterprise](https://code.claude.com/docs/en/feature-availability.md#features-that-require-a-claude-subscription) 计划的 Claude 组织提供公开测试版（public beta），是 [Claude Ship](https://code.claude.com/docs/en/claude-ship.md) 的一部分。它可在 github.com（包括 GitHub Enterprise Cloud）上使用。合规设置限制了谁可以使用它：

* **不可用**：启用了[零数据保留（Zero Data Retention）](https://code.claude.com/docs/en/zero-data-retention.md)、应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)或使用客户管理加密密钥（CMEK）时
* **无法启动 Approvals**：使用 FERPA 或 Access Transparency 设置时

### 谁可以开启或关闭 Approvals

满足[前提条件](https://code.claude.com/docs/en/approvals-setup.md#prerequisites)后，任何能将策略文件合并到默认分支的人都可以开启 Approvals。Claude 组织的 Owner 可以为整个组织[关闭 Approvals](https://code.claude.com/docs/en/approvals-setup.md#turn-off-approvals)，之后即使合并策略文件也会保持关闭。

### 无需人工评审即可合并

当你的策略或 GitHub 规则允许时，拉取请求可以在没有人工评审的情况下合并，例如：

* **你把检查保留为可选**：要让 **Claude Approvals** 检查阻止合并，请在 GitHub 中将其设为必需检查并强制执行策略
* **你把 [`seats`](https://code.claude.com/docs/en/approvals-policy#verdict) 字段设为 `1` 或 `0`**：`seats: 1` 时，作者可以独自满足要求。`seats: 0` 时，无论拉取请求由人还是机器人编写，都可以在没有任何人工评审的情况下合并。要要求作者以外的人批准，请[添加排除作者的策略规则](https://code.claude.com/docs/en/approvals-github-rules.md#ask-for-a-person-who-isn’t-an-author)
* **GitHub 计入 Claude 的批准**：如果你在 GitHub 分支规则中要求一次批准，Claude 的批准评审可以充当该批准。要阻止这种情况，请在强制执行的根策略文件中添加一条无条件的 `claude: comments` 规则。为每个路径都写这条规则并设置 `nested: inherit`，如[排除作者的规则](https://code.claude.com/docs/en/approvals-github-rules.md#ask-for-a-person-who-isn’t-an-author)所示。父策略文件可以通过 [`nested: bypass`](https://code.claude.com/docs/en/approvals-policy#rule-keys) 绕过该规则
* **你在规则上设置了 `claude: approves`**：Claude 可以批准未经评审的变更。要先行获得评审，请[让 Claude 仅在 Code Review 通过时批准](https://code.claude.com/docs/en/approvals-setup.md#let-claude-approve-when-code-review-passes)

其他情况见[无需人工评审即可合并](https://code.claude.com/docs/en/approvals-github-rules.md#merges-without-human-review)。

### 保留自动 Code Review

[Code Review](https://code.claude.com/docs/en/code-review.md) 是 Claude Ship 的另一个智能体，可以自动评审每个拉取请求。对于变更的文件各自都位于含有策略文件的目录下的拉取请求，自动评审通常会停止，除非针对这些文件的规则列出了 `claude/code_review` 分类器。这适用于强制执行的策略以及[观察模式](#set-up-claude-approvals)。

要保留自动评审，请[在规则中列出 `claude/code_review`](https://code.claude.com/docs/en/approvals-policy#advisory)，如[策略示例](#example-policy)在 `advisory` 下所做的那样。

### Approvals 的计费

Approvals 会针对策略启动的 Code Review 和分类器运行，按 token 向你的组织收取[用量额度（usage credits）](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)费用。参见[什么会开始计费](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs)。

## 设置 Claude Approvals

要设置 Approvals，请以观察模式启动策略，在此模式下 **Claude Approvals** 检查会显示你的策略将会做出什么决定。观察模式下的评审和分类器运行同样计费。入门策略和步骤见[设置 Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md)。

## 相关资源

* [在拉取请求上使用 Claude Approvals](https://code.claude.com/docs/en/approvals-pull-requests.md)：检查标题和评论命令
* [Approvals 与你的 GitHub 规则](https://code.claude.com/docs/en/approvals-github-rules.md)：必需评审、CODEOWNERS 和合并队列
* [策略文件参考](https://code.claude.com/docs/en/approvals-policy.md)：键和策略示例
* [排查 Claude Approvals 问题](https://code.claude.com/docs/en/approvals-troubleshooting.md)：没有出现检查或策略文件被拒绝时
* [配置权限](https://code.claude.com/docs/en/permissions.md)：Claude Code 中的权限提示
