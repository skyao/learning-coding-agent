---
title: "Codex 文档：用 Codex 评审 GitLab 合并请求"
linkTitle: "GitLab MR 评审"
date: 2026-12-15
originalTitle: "Review GitLab merge requests with Codex"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/gitlab"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 开放与价格]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文没有图片文件；文档含一个指向旧版 cloud chat 的说明链接和多个 GitLab 帮助中心链接，均保留原始 URL。已翻译。

**内容摘要**：文档说明如何用 Codex 代码评审对 GitLab merge request 进行评审：Codex 阅读 MR diff、遵循仓库指引，并在 MR 上发布聚焦严重问题的 GitLab 讨论和备注。GitLab 代码评审集成处于 beta 阶段，对所有 ChatGPT 套餐可用，运行在 Codex cloud 中，不包含桌面应用中类似 Create pull request 的 GitHub 风格仓库控制。文档介绍 GitLab.com 与自托管或 Dedicated GitLab 的连接方式、服务账号和个人访问令牌的创建与权限（Developer 访问、api scope、至少 30 天有效期），以及通过项目或群组 webhook 启用活动（需要 GitLab 19.0 或更新版本，群组 webhook 需要 Premium 或 Ultimate）。评审可通过 @codex review 手动触发或按 On MR open、On every push、Smart Trigger (Experimental) 自动触发，并可用 AGENTS.md 定制规则。文档还说明修复评审发现的问题和其他编码任务需要配置项目环境，并给出排障要点。

**保留理由**：这是 Codex 代码评审接入 GitLab 的官方说明，包含 beta 状态、自托管 GitLab 的服务账号与 webhook 配置以及群组级活动设置，是已收 GitHub 评审资料之外的新渠道细节。

---

用 Codex 评审 GitLab 合并请求

使用 Codex 代码评审对 GitLab 合并请求（merge request）获得另一轮高信号（high-signal）的评审。Codex 会评审合并请求的 diff，遵循你的仓库指引，并发布一份聚焦严重问题的标准 GitLab 代码评审。

GitLab 代码评审集成处于 beta 阶段，对所有 ChatGPT 套餐可用。它在 Codex cloud 中运行。桌面应用中类似 **Create pull request** 的 GitHub 风格仓库控制不包含在此 beta 中。

如果在你[创建 Cloud 环境](https://learn.chatgpt.com/docs/environments/cloud-environments)时 GitLab 出现在仓库选择器中，选择一个你已连接的账号可以访问的 GitLab.com 项目。对于由 GitLab 触发的任务和评审，请使用下面的 webhook 设置。

## 开始之前

请确保你已具备：

- 已连接的 GitLab 账号。GitLab.com 需要[标准连接流程](https://help.openai.com/articles/20001486)；自托管（self-managed）或 Dedicated GitLab 实例需要[工作区管理员模板设置](https://help.openai.com/articles/20001487)。
- 一个 `AGENTS.md` 文件，如果你希望 Codex 遵循仓库特定的评审指引。

## 设置 Codex 代码评审

### 设置 GitLab 连接和 Codex 评审身份

对于 GitLab.com，在你[在 ChatGPT 中连接 GitLab](https://help.openai.com/articles/20001486)之后，在 Codex 中连接你的 GitLab 账号。对于自托管或 Dedicated GitLab，每位评审者应在[工作区管理员模板](https://help.openai.com/articles/20001487)发布后连接。

对于自托管或 Dedicated GitLab，打开 **Codex Cloud** → **Settings** → [**Connectors**](https://chatgpt.com/codex/cloud/settings/connectors)。工作区管理员可以让 Codex 创建服务账号（service account），或保存现有的服务账号个人访问令牌（personal access token）。

#### 让 Codex 创建账号

在 **Codex Cloud** → **Settings** → **Connectors** 中，为你自托管或 Dedicated GitLab 主机选择应用 → 选择 **Set up service account** → **Create a service account**。完成设置的工作区管理员必须对该 GitLab 实例拥有管理员访问权限。选择 **Selected groups** 或 **Selected projects only**，然后选择 Codex 应在哪些位置运行并创建账号。群组选项授予每个选中群组 Developer 访问权限，并由其项目和子群组继承；项目选项仅授予你所选单个项目的 Developer 访问权限。Codex 将创建 ChatGPT Codex Connector 实例服务账号，并附带一个具有 `api` 作用域（scope）的个人访问令牌。

#### 使用现有账号

在 GitLab 中创建或选择一个服务账号，仅授予它在 Codex 应运行的群组或项目中的 Developer 访问权限。在 **Service accounts** 页面，选择该账号 → **Manage access tokens** → **Add new token**，[创建个人访问令牌](https://docs.gitlab.com/user/profile/service_accounts/#create-a-personal-access-token-for-a-service-account)，其具有 `api` 作用域且到期日期至少在 30 天之后。回到 Codex，选择 **Use an existing service account**，粘贴令牌，然后选择 **Save token**。令牌保存时会加密，且之后不再显示。

#### 管理服务账号令牌

工作区管理员可以在 **Codex Cloud** → **Settings** → **Connectors** 中管理服务账号。对于由 Codex 创建的账号，管理员可以吊销当前令牌并生成新令牌。对于现有账号，管理员可以在 Codex 中替换或移除已保存的令牌，并在需要时单独在 GitLab 中吊销它。在配置有效令牌之前，Codex 无法响应 GitLab 活动。

### 选择 GitLab 活动如何到达 Codex

#### 为编码任务或项目特定设置创建项目环境

在 **Codex Cloud** → **Settings** → **Environments** 中，选择 GitLab 项目并创建项目环境：当你希望 Codex 为该项目编写或执行代码（例如编辑文件、提交变更，或向合并请求分支推送更新）时，或当评审依赖项目特定的密钥、网络访问或设置命令时。

对于 GitLab.com，启用 Codex 评审还需要项目环境。

创建环境时，打开 **Enable Codex activity from GitLab** 以安装项目 webhook，它会将合并请求、评论和议题事件投递给 Codex。创建项目 webhook 需要 Maintainer 或 Owner 访问权限、管理员访问权限，或能够管理项目 webhook 的自定义角色。签名项目 webhook 和群组 webhook 需要 GitLab 19.0 或更新版本。在自托管 GitLab 19.0 上，确认 `webhook_signing_token` 功能标志（feature flag）已启用；它默认启用，并在 GitLab 19.1 中移除。

#### 为 GitLab 群组内各项目的 Codex 评审启用活动

对于自托管或 Dedicated GitLab，工作区管理员可以打开 **Environments** → **GitLab activity** → **Manage groups**，为整个群组及其子群组启用 Codex 评审。Codex 将安装一个覆盖该群组内所有项目的群组 webhook。已连接的 GitLab 用户必须是群组 Owner，群组 webhook 需要 GitLab Premium 或 Ultimate 以及 GitLab 19.0 或更新版本。

群组活动会启用代码评审，但不会创建项目环境。要运行由 GitLab 触发的编码任务，例如编辑文件、运行命令、提交变更或向合并请求推送更新，请创建项目环境。

### 配置代码评审策略

在 [Codex 评审设置](https://chatgpt.com/settings/code-review?provider=gitlab)中配置代码评审策略。选择你的仓库，然后在 **Review code** 下打开 **Automatic review**。用 **Review** 选择哪些人的合并请求会接受评审，用 **Trigger** 选择评审何时运行。仓库设置可以覆盖个人默认值。

## 请求 Codex 评审

1. 在合并请求评论中提及 `@codex review`。
2. 等待 Codex 作出反应（👀）并发布评审。

Codex 会在合并请求上发布 GitLab 讨论（discussions）和备注（notes），就像队友一样。默认情况下，手动请求的评审可以包含 P0、P1 和 P2 发现，而自动评审聚焦于 P0 和 P1 发现。

## 启用自动评审

要自动评审符合条件的合并请求，在 Codex 设置中打开 **Automatic reviews**，选择 GitLab 仓库策略，并选择一个触发器：**On MR open**、**On every push** 或 **Smart Trigger (Experimental)**。当合并请求事件匹配该策略和触发器时，Codex 会在没有 `@codex review` 评论的情况下运行。

必须通过项目 webhook 或祖先群组 webhook 启用 GitLab 活动。对于自托管或 Dedicated GitLab，配置的服务账号还必须拥有回写到项目的权限。如果存在已配置的项目环境，Codex 会使用它。如果祖先群组已启用活动，后代项目会继承该覆盖范围。

## 自定义 Codex 评审的内容

Codex 会在你的仓库中搜索 `AGENTS.md` 文件，并遵循适用的代码评审规则。在离规则所管辖代码最近的文件中添加 `## Code Review Rules` 章节。有帮助时，使用 `###` 标题对相关检查分组。

例如，一个实验报告服务可以防止暴露后行为改变比较队列（cohort）：

```md
## Code Review Rules

### Experiment cohorts

- Do not filter treatment comparisons on post-exposure behavior, including conversion or retention.
  Safe path: build cohorts from assignment or exposure; report conversion as an outcome.
```

把仓库范围的规则放在根 `AGENTS.md` 中，把服务特定的规则放在嵌套文件中，例如 `services/experiment_reporting/AGENTS.md`。Codex 会应用覆盖每个被改动文件的根级指引和更具体的指引，因此无关的变更不必携带服务特定的上下文。

从两三条简洁的规则开始，这些规则应编码评审者经常解释的检查。有用的规则：

- **聚焦重要且仓库特定的行为。** 描述需要标记的兼容性约束、数据边界或不安全的副作用，以及为什么重要。
- **说明安全路径或例外情况。** 给 Codex 足够的上下文，以区分真正的问题和预期行为。
- **保持规则范围明确且持久。** 优先使用结果而不是可能变化的函数名，并把指引放在它所管辖的代码附近。
- **把机械性检查留给 CI。** 把格式化、lint 和其他确定性检查排除在评审规则之外。

打开一个有代表性的合并请求，并用 `@codex review` 请求评审。根据你看到的发现和反馈细化规则，并缩小或移除产生噪音的指引。

代码评审规则指导 Codex；它们不会取代测试、分支保护或必需审批。

如需一次性的关注点，把它加到合并请求评论中：

`@codex review for issues in the database migration`

## 处理评审发现

修复评审发现需要**已配置的项目环境**；仅群组活动支持评审，但不能运行编码任务。如果项目已有环境，请在同一合并请求中再留一条评论，请 Codex 修复问题：

```md
@codex fix the P1 issue
```

Codex 会启动一个以合并请求为上下文的[旧版云端对话（legacy cloud chat）](https://learn.chatgpt.com/docs/environments/cloud-environment)，并在有权限时将修复推送回该分支。

## 给 Codex 其他任务

其他编码任务也需要**已配置的项目环境**；仅群组活动支持评审。如果你在评论中提及 `@codex` 且内容不是 `review`，Codex 会启动一个以你的合并请求为上下文的[旧版云端对话](https://learn.chatgpt.com/docs/environments/cloud-environment)。

```md
@codex fix the CI failures
```

## 代码评审排障

如果 Codex 没有作出反应或没有发布评审：

- 确认已选择预期的 GitLab 应用；如果你使用项目特定设置，确认该项目具有预期的 Codex cloud 环境。
- 确认项目或祖先群组的活动已启用。在 GitLab 中，检查 **Webhooks** → [**Recent events**](https://docs.gitlab.com/user/project/integrations/webhooks/)并确认合并请求和备注投递成功。
- 对于自托管或 Dedicated GitLab，确认项目或群组 webhook 已签名、已启用 SSL 验证，且实例运行 GitLab 19.0 或更新版本。在自托管 GitLab 19.0 上，确认 `webhook_signing_token` 功能标志已启用；修复因失败而自动禁用的钩子。
- 对于自托管或 Dedicated GitLab，确认现有服务账号个人访问令牌处于有效状态并具有 `api` 作用域。如果服务账号由 Codex 创建，确认它在 [Codex 连接器设置](https://chatgpt.com/codex/cloud/settings/connectors)中配置正确，且项目或群组已启用。
- 对于自托管或 Dedicated GitLab，确认工作区服务账号——而不仅仅是已连接的 GitLab 用户——对项目或父群组拥有 Developer 访问权限，以便 Codex 发布评审和反应。成员关系可继承；活动与服务账号访问权限是分开的。
- 确认 **Code review** 或 **Automatic reviews** 已启用，且该 MR 符合仓库策略和触发器。
- 使用 `@codex review`。
