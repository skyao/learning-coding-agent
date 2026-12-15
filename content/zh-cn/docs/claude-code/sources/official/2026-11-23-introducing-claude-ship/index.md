---
title: "推出 Claude Ship"
linkTitle: "Claude Ship 发布"
date: 2026-11-23
originalTitle: "Introducing Claude Ship"
sourceUrl: "https://claude.com/resources/articles/introducing-claude-ship"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：Anthropic 宣布推出 Claude Ship（beta），目标是让 PR 打开后的评审、修复和审批也跟上写代码的速度。Claude Ship 由已正式可用的 Code Review 和两个 beta agent——PR Steward 与 Claude Approvals 组成：Code Review 多角度审查 PR 并验证发现，PR Steward 处理失败的 CI、合并冲突和评审反馈但不批准或合并，Claude Approvals 按团队写在仓库中的策略文件决定批准。开发者可在 Claude Code 中用 `/ship` 让 Claude 推送、建 PR、评审并跟进；管理员可按仓库启用，并为各仓库设置评审级别（Quick、Standard、Deep）和支出上限，建议先在 observe 模式运行审批策略。Claude Ship 面向 Claude Team 和 Enterprise 套餐的 GitHub 仓库，按 token 计费，不适用于启用零数据保留、HIPAA 配置或客户管理加密密钥的组织；符合条件的 Claude Enterprise 组织可在 2027 年 1 月 15 日前申领至少 10,000 美元的 Claude Ship 额度，领取后 30 天内使用。

**保留理由**：官方发布公告，给出 Claude Ship 的产品构成、适用套餐、计费方式、限制条件和额度申领的时间线。

---

推出 Claude Ship

提交拉取请求，然后继续构建。Claude 现在可以评审拉取请求、修复它们，并批准团队策略允许的那些。

任何提交过拉取请求的人都知道这是怎么回事。他们开始做下一件事，然后评审结果回来了。于是他们停下来，翻回旧代码，推送一个修复，等着评审再次运行。接着他们还得找个人来批准它。

这样做有充分的理由。大多数团队希望由人来批准每一项变更，而当每一行都由人编写时，这很容易跟上。但现在很多开发者借助智能体（agent）来构建。在 Claude Code 团队，[Claude 写下了我们的大部分代码](https://claude.dev/blog/solving-code-review-at-anthropic/)，我们也希望 PR 之后的每个环节都能同样快。

这就是我们打造 [Claude Ship](https://claude.com/product/claude-ship) 的原因，它今天以 beta 形式提供。它可以评审 PR、修复它们，并根据每个团队设置的策略决定哪些变更准备好合并。团队依然掌控它在哪里运行，以及哪些变更需要由人处理。目标是：让交付代码的速度跟上团队编写代码的速度。

> 符合条件的 Claude Enterprise 组织可以申领至少 $10,000 的 Claude Ship 额度，须在申领后 30 天内使用。请在 2027 年 1 月 15 日之前申领。[条款适用。](https://support.claude.com/en/articles/17603594-free-code-review-promotional-credits-for-claude-enterprise)

### Claude Ship 如何运作：评审、修复与批准

Claude Ship 由已经正式可用的 [Code Review](https://claude.com/resources/articles/code-review-is-now-generally-available)（代码评审）和两个处于 beta 的新智能体组成：PR Steward 与 Claude Approvals。它们共同把拉取请求推进经过评审、修复和批准决策，这样团队就不必手动管理每个步骤。

![Claude Ship 帮助团队评审 PR、修复它们，并判断哪些变更准备好合并。Claude Ship 使用 AI，可能漏掉缺陷、安全漏洞或其他问题。](images/img-01-71d8d3.png)

**Code Review** 通过多个视角对照代码库对拉取请求进行深入评审。它收集发现的问题，以对抗方式验证这些发现，对它们进行分类，并发布到 PR 上。在 Claude Code 团队，Claude 的评审只是更广泛流程中的一层，从 6 月到 9 月合并的 PR [增长了一倍多](https://claude.dev/blog/solving-code-review-at-anthropic/)，而回滚的比例下降了超过 40%。Code Review 为团队提供快速的评审、清晰的发现，并为每个仓库提供 Quick、Standard 或 Deep 评审级别供选择。

![Code Review 在拉取请求上发布发现的示例。](images/img-02-1e6290.png)

**PR Steward** 致力于让 PR 保持绿灯状态，但按设计它不会批准或合并拉取请求。它会介入失败的 CI 检查、合并冲突，以及来自 Code Review、其他评审工具或团队成员的评审反馈。每次推送后，它会评论说明自己改了什么以及如何撤销。开发者可以评论 `@claude` 加一条指令来引导它的工作，或评论 `@claude stop` 让它停下。

![PR Steward 在拉取请求上进行修复的示例。](images/img-03-20c374.png)

接下来，**Claude Approvals** 会应用团队以仓库中文件形式编写的审批策略。如果策略允许，Claude 可以自行批准例行变更，也可以针对某些场景要求更深入的人工签核。它的运作方式类似更聪明的 CODEOWNERS 文件。团队可以让 Claude Approvals 在决策过程中考虑多种信号，包括 Code Review 的发现或团队用自然语言编写的自定义分类器（classifier）。对大多数客户，我们建议先以仅观察（observe-only）模式启用，以建立信心，然后再配置分支保护要求 Claude Approvals 放行。

![Claude Approvals 策略文件的示例。](images/img-04-c6f60c.png)![满足其审批策略的拉取请求示例。](images/img-05-cbbfd5.png)

## 两种上手方式

### 面向开发者：在 Claude Code 中 `/ship` 它

开发者可以用 Claude Code 中新的 `/ship` 命令，在自己的拉取请求上试用 Claude Ship。当一项变更准备好时，他们运行 `/ship`。Claude 会推送它、打开 PR、评审改动，并处理反馈和失败的检查，帮助它准备好合并。能合并什么取决于开发者的权限和仓库的分支规则。

![在 Claude Code 中运行 /ship 的示例。](images/img-06-415f77.png)

### 面向管理员和工程负责人：逐个仓库设定规则

为整个仓库开启 Claude Ship 后，它会在团队控制的设置和审批策略下自动处理团队的拉取请求。开发者无需手动调用 `/ship` 命令。

- **管理员选择它在哪里运行。** 管理员为每个仓库开启 Code Review 和 PR Steward。当已连接的仓库在其默认分支上有策略文件时，Claude Approvals 会启动，管理员可以将其关闭。
- **每个仓库获得它所需的设置。** 管理员选择评审级别（Quick、Standard 或 Deep）、选择评审何时运行，并配置支出上限。
- **团队继续使用现有的工具。** Claude Ship 与现有的分支保护和必需检查配合工作。

团队自己掌握节奏。他们可以从一个仓库开始，选择评审级别和评审运行时间，设置每月支出上限，并让审批策略在观察模式下运行，直到他们信任它。

### Claude Code 团队如何交付代码

我们在自己的许多拉取请求上运行 Claude Ship。最大的变化之一是，谁能对客户反馈采取行动。例如，Claude Code 团队的一位产品经理现在可以读到一条反馈，与 [Claude Tag](https://claude.com/product/tag) 讨论想法和取舍，让它开一个 PR，然后转去做下一件事，而 Claude Ship 负责把它推进经过评审、修复和批准决策。

最近，一位客户感到困惑，因为我们的 Analytics API 文档暗示 Admin 密钥可以拉取 Pro 和 Team 的用量数据。这位 PM 向 Claude Tag 询问是否已有修复在路上，Claude Tag 开了一个 PR。Code Review 没有发现阻塞问题，一位文档评审人签核，Claude Approvals 通过，修复在当天晚上就合并了。

### 客户怎么说

![TELUS](images/img-07-11590b.svg)

> 「我们有很多次是 Claude Code Review 在人工评审人看到拉取请求之前就发现了真正的问题，PR Steward 则帮助贡献者修复它们。我们的评审人本来就在使用 Claude Code 来应对工作量，因此当拉取请求打开时，Code Review、PR Steward 和 Claude Approvals 自动启动，让这件事变得更简单。我们保留了人工参与，而人的时间现在花在真正需要它的变更上。」

Vatsal Bhatt，工程总监

![Carvana](images/img-08-a04278.svg)

> 「PR Steward 正在帮助我们试点中的团队减少处理代码评审反馈的时间，把更多时间用于构建。我们可以根据团队的流程来调整它，包括它如何建议修改、如何组织反馈。这种灵活性让它成为开发工作流程中有用的一部分。」

Alex Devkar，工程与分析高级副总裁

### 可用性

Claude Ship 在 Claude Team 和 Enterprise 套餐上提供，面向 GitHub 上的仓库。Code Review 已[正式可用](https://claude.com/resources/articles/code-review-is-now-generally-available)，PR Steward 和 Claude Approvals 处于 beta。

Claude Ship 的用量按 token 计费，因此开启它可能增加组织的成本。金额取决于覆盖的拉取请求数量和大小、评审级别、评审运行频率，以及 PR Steward 做多少工作。管理员可以设置 Code Review 和 PR Steward 的支出上限。Claude Approvals 没有基础费用，但策略中的分类器会按它们使用的 token 计费，而且使用 Claude 评审的策略会触发一次计费的 Code Review，即使在观察模式下也是如此。运行 `/ship` 算作常规的 Claude Code 用量。

Claude Ship 不适用于启用零数据保留（Zero Data Retention）、HIPAA 配置或客户管理加密密钥的组织。

### 开始使用

开发者可以更新 Claude Code，并在下一次变更时运行 `/ship`。`/ship` 从今天起开始在 Claude Code 和桌面应用中逐步推出。

已经在使用 Code Review 的团队可以为仓库添加 PR Steward，并在观察模式下添加审批策略。

初次接触 Code Review 的团队可以阅读[设置指南](https://code.claude.com/docs/en/code-review-setup)来连接 GitHub 并开启他们的第一个仓库。

在[文档](https://code.claude.com/docs/en/claude-ship)中了解更多。
