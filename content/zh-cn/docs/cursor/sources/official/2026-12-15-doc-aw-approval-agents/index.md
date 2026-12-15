---
title: "PR 路由与审批（PR Routing & Approval）"
linkTitle: "PR 路由与审批"
date: 2026-12-15
originalTitle: "PR routing & approval"
sourceUrl: "https://docs.grok.com/build/agents-window/approval-agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：PR Routing & Approval 根据代码所有权和提交历史把 PR 分派给评审者，并在满足条件时批准低风险改动；它不替代完整代码评审，而是综合风险评分、审批策略文件、AI 评审结果和配置做决定。在 GitHub 上仅当有证据（来自 PR 目标分支的 CODEOWNERS 条目或近期改动该文件的提交）时才请求评审者，CODEOWNERS 团队不展开成员，无符合者则不请求。启用 Bugbot Review Context 或 Security Review Context 时会等待相关检查至多约 8 分钟，超时则不批准，有需人工处理的发现也不会批准；Use Risk Score 与 Maximum Risk Threshold 控制风险分类与可批准阈值。策略文件按目录和祖先目录查找严格名为 `APPROVAL_POLICY.md` 的文件，就近优先且祖先策略仍适用，路由文件为 `.cursor/approval-policies/ROUTING.md`；策略冲突时遵循更具体或更严格者，若 PR 修改策略文件则使用目标分支版本，无法确定时要求人工评审。仅支持 GitHub 与 Origin，触发器含 PR opened、pushed/updated、commented 和 GitHub 专属 PR stacked；Fail Check When Not Approved 默认关闭，开启后检查默认 30 分钟截止；Team 计划成员均可编辑，Enterprise 仅管理员可编辑。

**保留理由**：记录审批代理的评审者证据门槛、AI 评审等待 8 分钟超时、策略文件发现与优先级规则、检查超时和套餐权限差异。

---

PR 路由与审批

PR Routing & Approval 将拉取请求（pull request）路由给合适的评审者，并可以批准低风险改动。

在 [Automations](https://cursor.com/automations/from-cursor/pr-routing-and-approval) 中配置 PR Routing & Approval。

## 工作方式

PR Routing & Approval 在你的拉取请求上运行。它根据代码所有权和提交历史指派评审者，并在满足你的条件时批准低风险的 PR。

它不替代完整的代码评审。它综合风险评分（risk scoring）、审批策略文件、AI 评审 agent 的发现以及你的配置，来决定是路由还是批准。

## 核心能力

### 评审者指派

PR Routing & Approval 可以根据代码所有权和提交历史为拉取请求指派评审者。

使用「评审者指派」来描述 agent 应在何时请求评审者。agent 还会考虑适用的策略文件、风险设置、AI 评审器的发现以及当前评审状态。

在 GitHub 上，只有当 agent 有证据支持某位评审者时才会请求他们：某条改动路径在从 PR 目标分支读取的 CODEOWNERS 中有条目，或目标分支上最近有提交改动了某个被改动的文件。在 **Custom Prompt** 中以 `@login` 命名的评审者始终会被接受。CODEOWNERS 中的团队不会展开为其成员。当无人符合条件时，agent 不请求任何评审者。

### 基于风险的批准

当满足你的批准条件时，PR Routing & Approval 可以批准低风险的拉取请求。

使用「批准条件」来描述 PR 必须满足哪些条件 agent 才会批准它。agent 还会考虑适用的策略文件、风险设置、AI 评审器的发现以及当前评审状态。

## 核心功能

### AI 评审器感知

PR Routing & Approval 可以使用其他 Grok Build 评审系统的发现：

* **Bugbot Review Context** 在批准决定中使用 Bugbot 的发现。
* **Security Review Context** 在批准决定中使用 Security Agent 的发现。

启用这些上下文后，agent 会等待相关的 agentic 评审检查完成，并将它们的发现用作批准信号。

agent 最多等待约 8 分钟。如果届时某项检查仍未完成，agent 不会批准该 PR。开启 **PR pushed / updated** 触发器后，下一次推送会再次运行 agent。

agent 只等待 PR 最新提交上的检查。如果评审器尚未在该提交上启动检查，或跳过了它，agent 将在没有该评审器发现的情况下作出决定。除非启用了对草稿 PR 的评审，否则 Bugbot 会跳过草稿 PR；当它被设置为每个 PR 只运行一次时，它会在首次评审后跳过后续提交。请参阅 [Bugbot 配置](https://docs.grok.com/build/agents-window/bugbot#configuration)。

如果 Bugbot 或 Security Agents 报告了需要人工评审的发现，PR Routing & Approval 不会批准该 PR。

> [!NOTE]
>
> Security Agents 需要团队版（team）或企业版（enterprise）套餐。

### 风险评分

PR Routing & Approval 可以按风险对 PR 分类，并强制执行最高批准阈值。

* **Use Risk Score** 启用风险分类，可通过提示进一步定制。
* **Maximum Risk Threshold** 设置 agent 可以批准的最高风险级别。

如果 PR 超过配置的阈值，agent 不会批准它。

### 审批策略文件

PR Routing & Approval 可以发现仓库策略文件，并在决定是否批准之前应用它们。

对于每个改动的文件，agent 会检查该文件所在目录及每个祖先目录中的完全同名文件：

```text
APPROVAL_POLICY.md
```

只有完全匹配基本文件名的文件才会被信任。在目录策略发现过程中，诸如 `POLICY.md`、`approval_policy.md`、`APPROVAL_POLICY.md.bak` 和 `team_APPROVAL_POLICY.md` 的文件会被忽略。

最近的适用 `APPROVAL_POLICY.md` 对该目录下的文件具有最高优先级。祖先策略仍然适用，除非它们与更具体的策略冲突。

### 路由策略

PR Routing & Approval 还会检查一个顶层路由文件：

```text
.cursor/approval-policies/ROUTING.md
```

`ROUTING.md` 是一个由产品条目组成的 YAML 列表。每个条目包含：

* `product`：产品或领域名称。
* `boundary`：语义边界，或显式的相对于仓库的路径或 glob。
* `policies`：策略提示指针，既可以是显式文件路径，也可以是语义描述。

如果缺少 `ROUTING.md`，基于目录的 `APPROVAL_POLICY.md` 发现仍会运行。缺少路由不会削弱策略发现。

### 策略优先级

适用的审批策略提示会覆盖通用审批条件、风险阈值、评审者选择指导、自定义审批指令以及默认的自动评审姿态。

如果策略冲突，agent 遵循最具体的策略。如果具体程度不明确，它遵循更严格的指令并避免自动批准。

如果 PR 更改了审批策略文件、路由文件、被路由的策略文件或评审者专属策略文件，agent 不会使用更改后的内容来放宽同一 PR 的评审要求。它会在可用时使用目标分支版本，或者在无法确定基础版本时要求人工评审。

## 设置

打开 [Automations 中的 PR Routing & Approval](https://cursor.com/automations/from-cursor/pr-routing-and-approval) 进行配置。

### 启用路由与批准

打开你想要的能力：

* **Enable PR Routing and Requests for Review** 根据代码所有权和提交历史指派评审者。
* **Automatically Approve PRs** 在你配置批准条件后批准低风险的 PR。

选择 agent 应运行的组织和仓库。

> [!NOTE]
>
> PR Routing & Approval 仅支持 GitHub 和 [Origin](https://docs.grok.com/build/agents-window/origin) 仓库。保存之前，请从该 agent 中移除任何 GitLab、Bitbucket 或 Azure DevOps 仓库。

### 配置触发器

触发器决定 agent 何时运行。PR Routing & Approval 支持如下拉取请求事件：

* **PR opened** 在创建非草稿拉取请求或将草稿标记为可供评审时运行 agent。
* **PR pushed / updated** 在有新提交推送到现有 PR 时运行 agent。
* **PR commented** 在现有 PR 上发布匹配正则表达式的评论时运行 agent。
* **PR stacked** 在 GitHub 拉取请求被加入堆叠（stack）时运行 agent，包括草稿 PR。在触发器菜单中用 **Pull request stacked** 添加它。它仅适用于 GitHub 仓库。

触发器可以限定到仓库或组织。对于团队拥有的仓库，团队管理员可以配置更广的团队作用域。

### 配置评审信号

在 **Configuration** 中，选择 agent 应使用的信号：

* **Use Bugbot Review Context**
* **Use Security Review Context**
* **Fail Check When Not Approved**
* **Use Risk Score**
* **Maximum Risk for Approval**

使用这些信号来决定 agent 在批准之前是否应依赖 AI 评审器输出、安全发现和风险阈值。

**Fail Check When Not Approved** 默认关闭，因此一次已结束的运行会报告成功的状态检查。开启后，除非该运行批准了拉取请求，否则检查会失败：当 agent 拒绝、批准了另一个 PR、出错、超时或从未启动时，检查失败。之后的运行如果在检查的截止时间（默认 30 分钟）内批准了该 PR，会将检查标记为成功。

**Mode** 是 **Configuration** 中的第一个选项，设置 agent 如何以速度换取成本。**Default** 更快。**Low** 成本更低、运行更慢。

### 自定义审批规则

使用 **Custom Prompt** 为你的团队添加审批条件。你可以描述本地评审预期、可安全批准的 PR 示例，或需要人工评审的情况。要让 agent 请求特定评审者，将他们命名为 `@login`。

对于适用文件，策略文件仍然优先于自定义提示。

如果未设置自定义提示，agent 将使用 Grok Build 管理的默认条件。

### 配置工具与 MCP

该 agent 必须启用至少一项主要操作：

* **Request Reviewers**
* **Approve PR**

可选集成可以包括：

* Slack 通知。
* Microsoft Teams 通知。
* 用于额外工具访问的 MCP 服务器。

使用自定义提示来指导 agent 应如何使用 MCP 工具。

### 保存并启用

配置完成后，保存该 agent。现有 agent 可以在详情页中启用或禁用。

在 Team 计划中，每位团队成员都可以创建和编辑 PR Routing & Approval。在 Enterprise 计划中，只有团队管理员可以编辑它；其他成员可以查看它。
