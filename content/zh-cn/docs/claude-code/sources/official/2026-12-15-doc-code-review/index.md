---
title: "文档：Claude Code 代码评审（Code Review）"
linkTitle: "Code Review 代码评审"
date: 2026-12-15
originalTitle: "Code Review"
sourceUrl: "https://code.claude.com/docs/en/code-review"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Code Review 使用多个 agent 在 Anthropic 基础设施上并行阅读 GitHub pull request 的变更及周边代码，查找逻辑错误、安全漏洞或失效边界等问题，并通过验证步骤在报告前对照代码过滤误报，结果按严重程度作为行内评论发布，附摘要和名为 Claude Code Review 的 check run。评审本身不批准也不阻止 pull request，只有仓库的 Claude Approvals 策略文件使用它时才计入审批。它面向 Team 和 Enterprise 计划，支持 GitHub、GitHub Enterprise Server 和带数据驻留的 GitHub Enterprise Cloud，但不适用于启用 Zero Data Retention 或 HIPAA 配置的组织，也不支持客户管理加密密钥（CMEK），且不覆盖 BAA。评审在 Anthropic 托管基础设施上分 Find、Verify、Rank、Post 四个阶段进行，默认关注正确性，提供 Quick、Standard（默认）、Deep 三档评审级别；评审期间对仓库只读、不推送提交，也不构建或运行代码。

**保留理由**：提供 Code Review 的定位、适用计划与限制、四阶段工作方式、三档评审级别、读写权限及与其他评审方式的对比表。

---

Code Review

> 用 Code Review 发现 GitHub 拉取请求（pull request）中的缺陷：Claude 评审每一项变更，验证其发现，并以行内评论的形式发表评论。适用于 Team 和 Enterprise 计划

通过 [Code Review](https://claude.com/product/code-review)，Claude 评审你 GitHub 仓库中的拉取请求。多个智能体（agent）在阅读每项变更的同时阅读周边代码，查找逻辑错误、安全漏洞或失效边界用例等问题。在发现被报告之前，会有一个验证步骤对照代码检查它们。

发现会以行内评论的形式出现在相关代码行上，按[严重程度](https://code.claude.com/docs/en/code-review-pull-requests.md#severity-levels)排序，并在拉取请求上附带一份摘要和一次检查运行（check run）。单靠评审本身，既不会批准也不会阻止拉取请求。只有在仓库的 [Claude Approvals](https://code.claude.com/docs/en/approvals.md) 策略文件使用了评审结果时，评审结果才会计入审批。

![四阶段评审示意图。GitHub 上的一个拉取请求被送入多个在 Anthropic 基础设施上并行搜索的智能体。验证步骤剔除误报，剩余的发现去重并按严重程度排序，随后评审把行内评论、摘要和一次检查运行发布回 GitHub。](images/img-01-60cb92.svg)

> [!NOTE]
>
> Code Review 使用 AI 评审代码，可能漏掉缺陷、安全漏洞或其他问题。没有发现问题的评审并不意味着你的代码没有错误或安全无忧。

要开启 Code Review，你的 Claude 组织的 Owner 需按照[设置 Code Review](https://code.claude.com/docs/en/code-review-setup.md)操作。若想通过其他方式获得评审，可在任意计划的 Claude Code 会话中运行 [`/code-review`](https://code.claude.com/docs/en/code-review-local)，或[比较所有选项](#compare-ways-to-get-a-review)。

## 可用性

设置 Code Review 之前，请检查以下要求：

* **计划**：[Team 和 Enterprise](https://code.claude.com/docs/en/feature-availability.md)
* **代码托管平台**：托管在 GitHub 上的仓库，包括 [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md) 以及带数据驻留（data residency）的 GitHub Enterprise Cloud。对于数据驻留，Owner 需按照 [GitHub Enterprise Server 管理员设置](https://code.claude.com/docs/en/github-enterprise-server.md#admin-setup)操作，并输入你企业的 `ghe.com` 主机名。
* **数据保留**：启用了[零数据保留（Zero Data Retention）](https://code.claude.com/docs/en/zero-data-retention.md)或应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织不能使用 Code Review，且不在 Anthropic 的《业务关联协议》（Business Associate Agreement，BAA）覆盖范围内。
* **加密密钥**：使用客户管理加密密钥（customer-managed encryption keys，CMEK）的组织尚不能使用 Code Review。
* **云提供商**：即使你的开发者通过 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry 使用 Claude Code，你也需要一个属于上述计划之一的 Claude 组织

## 设置和使用 Code Review

根据你要做的事情选择对应页面：

> [card] [设置 Code Review](https://code.claude.com/docs/en/code-review-setup.md)
>
> 检查要求、安装 Claude GitHub App，并选择仓库、评审级别以及评审运行的时机

> [card] [自定义 Code Review](https://code.claude.com/docs/en/code-review-customize.md)
>
> 用仓库中的 `REVIEW.md` 和 `CLAUDE.md` 文件调整会标记哪些内容

> [card] [在拉取请求上阅读和请求评审](https://code.claude.com/docs/en/code-review-pull-requests.md)
>
> 阅读发现及其严重程度，并通过评论请求另一次评审

> [card] [排查 Code Review 问题](https://code.claude.com/docs/en/code-review-troubleshooting.md)
>
> 解决评审未启动、失败或因预算被跳过的问题

> [card] [Code Review 的费用与用量](https://code.claude.com/docs/en/code-review-costs.md)
>
> 了解评审如何计费、估算支出、设置月度支出上限，并跟踪评审活动

## 评审如何工作

默认情况下，Code Review 关注正确性：即会破坏生产环境的缺陷。要更改它标记的内容，可向仓库[添加指导文件](https://code.claude.com/docs/en/code-review-customize.md)。

评审在 Anthropic 基础设施上分四个阶段运行：

1. **查找（Find）**：多个智能体并行检查 diff 和周边代码。
2. **验证（Verify）**：验证步骤对照代码检查候选发现，并过滤掉误报。
3. **排序（Rank）**：剩余的发现经过去重并按严重程度排序。
4. **发布（Post）**：评审把结果发布到拉取请求上。

每次评审会在拉取请求上留下：

* **发现**：受影响的代码行上的行内评论，评审正文中附有摘要
* **一次检查运行**：名为 **Claude Code Review**，其[详细信息](https://code.claude.com/docs/en/code-review-pull-requests.md#check-run-output)中列出发现
* **一条替代发现的说明**：当检查运行的标题显示 **代码评审未发现问题** 时发布

Code Review 自行选择评审所使用的 Claude 模型，其管理员设置不提供模型选择。要让评审更详尽或更简略，请更改[评审级别](#review-levels)。

开启 Code Review 后，Owner 可以更改每个仓库的[评审运行时机](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run)设置。无论设置的是哪个选项，对仓库有写入权限的人都可以在拉取请求上评论 `@claude review` 来[启动评审](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands)。

### 评审级别

评审级别决定每次评审的详尽程度，评审越详尽费用越高：

* **快速（Quick）**：更轻量的审查。速度最快，成本最低。
* **标准（Standard）**：在深度、速度和成本之间取得平衡。默认级别。
* **深度（Deep）**：最详尽的审查。耗时最长，费用最高。

Owner 为组织[选择一个级别](https://code.claude.com/docs/en/code-review-setup.md#set-the-default-review-level)，并可为单个仓库覆盖该级别，例如对常规代码库用 Quick，对关键代码库用 Deep。关于还有哪些因素影响每次评审的成本，见 [Code Review 的费用与用量](https://code.claude.com/docs/en/code-review-costs.md)。

### 评审可以访问什么

评审通过 Owner 在[设置期间安装](https://code.claude.com/docs/en/code-review-setup.md#turn-on-code-review)的 Claude GitHub App 访问你的仓库：

* **在哪里运行**：在 Anthropic 基础设施上的受管环境（managed environment）中运行。评审不在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中运行。
* **读取和写入什么**：在评审内部，对仓库的访问是只读的，评审不会推送提交。在拉取请求上，它会发布评论和[检查运行](https://code.claude.com/docs/en/code-review-pull-requests.md#check-run-output)、解决它自己之前的评论线程，并可以用 👀 回应评论命令。该应用本身持有[更广的权限集](https://code.claude.com/docs/en/github-actions.md#github-app-permissions)，供其他 Claude 功能共用。
* **如何检查你的代码**：评审通过阅读 diff 和周边代码来工作，不构建也不运行你的代码。

### 谁控制评审

* **谁可以启动评审**：在自动运行评审的地方，打开拉取请求或向拉取请求推送都可以启动评审，[草稿和 fork 除外](https://code.claude.com/docs/en/code-review-pull-requests.md#review-drafts-and-pull-requests-from-forks)。在某些推送之后，Code Review 会[保留先前的结果](https://code.claude.com/docs/en/code-review-pull-requests.md#when-a-push-keeps-the-earlier-result)。只有对仓库有写入权限的人才能通过[评论命令](https://code.claude.com/docs/en/code-review-pull-requests.md#comment-commands)启动评审。
* **遵循哪些指令**：来自基础分支或默认分支的 `REVIEW.md`，[绝不来自拉取请求自身的变更](https://code.claude.com/docs/en/code-review-customize.md#which-branch-review-md-is-read-from)。

## 比较获取评审的方式

下表按启动方式、运行位置和使用者比较了获取评审的各种方式：

| 选项 | 启动评审的方式 | 运行位置 | 谁可以使用 |
| :- | :- | :- | :- |
| [Code Review](#how-reviews-work) | 拉取请求活动（取决于仓库设置），或一条 `@claude review` 评论 | Anthropic 基础设施 | 位于 Team 或 Enterprise 计划、使用 GitHub 仓库的组织，需由 Owner 开启 |
| [`/code-review`](https://code.claude.com/docs/en/code-review-local) | 你在自己的分支上运行命令 | 你的 Claude Code 会话 | 任何计划上的任何人 |
| [Ultrareview](https://code.claude.com/docs/en/ultrareview.md) | 你从 Claude Code 启动 | 云沙箱 | 需要使用 claude.ai 账号登录。可用性见 [Ultrareview](https://code.claude.com/docs/en/ultrareview.md) |
| Claude 在你自己的 CI 中，配合 [GitHub Actions](https://code.claude.com/docs/en/github-actions.md) 或 [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md) | 你流水线中的事件，例如每个拉取请求或合并请求 | 你自己的 CI 运行器 | 在 GitHub 或 GitLab 上，任何拥有 Claude API 密钥或云提供商凭据的人 |
| 你自己的评审器，作为[子代理](https://code.claude.com/docs/en/sub-agents.md)或[技能](https://code.claude.com/docs/en/skills.md) | 你或 Claude 在会话期间调用它 | 你运行 Claude Code 的任何地方 | 任何编写了它的人 |

## 相关资源

* [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md)：在自托管的 GitHub 实例上使用 Code Review
* [GitHub App 权限](https://code.claude.com/docs/en/github-actions.md#github-app-permissions)：Claude GitHub App 请求的完整权限集
* [Anthropic 如何保障其 AI 原生软件开发生命周期](https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle)：自动评审如何作为 Anthropic 安全开发流程的一层
