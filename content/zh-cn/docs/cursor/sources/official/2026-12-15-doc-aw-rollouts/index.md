---
title: "发布监控（Rollouts）"
linkTitle: "发布监控 Rollouts"
date: 2026-12-15
originalTitle: "Rollouts"
sourceUrl: "https://docs.grok.com/build/agents-window/rollouts"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Rollouts 监控每个 PR 从评审到上线的过程：PR 打开时读取 diff 和涉及的系统，写出列出风险、预期效果、将检查的信号及埋点缺口的 rollout plan，并在 GitHub、GitLab.com、Bitbucket Cloud 上以 PR 评论发布（Origin 显示在 PR 页面）。Rollouts 响应部署事件，对照日志、指标和链路追踪检查改动，按环境分别跟踪，并在部署时以及之后 20 分钟、1 小时、1 天、3 天再次检查；没有记录部署的已合并改动可在页面点 Run checks 手动选择环境和 service 启动检查。检测到回归或改动未按预期生效时，会指出可疑改动、开 issue 并通知作者；可在 issue 页面点 Fix issue 启动 cloud agent，或关闭并填写原因（Fixed、Not a Real Issue、Expected、Duplicate、Other），Rollouts 不会自行合并、回滚或撤销改动。仅在 Teams 和 Enterprise 计划可用，需连接至少一个可观测性工具；设置中最多监视 200 个仓库，部署事件通过 API key 调用 `CreateEnvironment`、`CreateService`、`CreateDeployment`、`AppendDeploymentEvent` 上报，或选择通过 Vercel 发送。

**保留理由**：给出 rollout plan 的内容、20 分钟至 3 天的复检节奏、回归 issue 与修复流程、仓库数量上限和部署事件 API 上报方式。

---

Rollouts

Rollouts 监控每个拉取请求（pull request，PR）从评审到上线的过程。它在拉取请求打开时编写 rollout 计划（rollout plan），在改动部署后对照你的遥测数据检查它，并在每个环境中报告其健康状况。

在 [Automations](https://cursor.com/automations/rollouts) 中配置 Rollouts。

> [!NOTE]
>
> Rollouts 在 Teams 和 Enterprise 计划上可用。

## 工作方式

### Rollout 计划

当拉取请求打开时，Rollouts 读取 diff 以及它触及的系统，然后编写 rollout 计划。计划列出 Rollouts 发现的风险、改动预期应产生的效果、它将检查的信号，以及任何会令改动难以验证的埋点缺口。在 GitHub、GitLab.com 和 Bitbucket Cloud 上，Rollouts 把该计划作为拉取请求的评论发布。在 Origin 上，计划显示在拉取请求页面中。

要更改计划，在拉取请求评论中提及 Rollouts 评论所指的名称（handle），并说明要关注或忽略什么。Rollouts 会修订计划并回复。只有对仓库拥有写权限的人才能更改计划。

### 部署跟踪

Rollouts 在改动对应提交的部署事件上唤醒，并对照你的日志、指标和追踪运行计划。它分别跟踪每个环境，因此一个改动可以在预发布环境（staging）中验证通过，同时在生产环境（production）中仍被标记问题。

Rollouts 在部署发生时检查一次，之后在 20 分钟、1 小时、1 天和 3 天后再次检查。

如果一个已合并的改动在没有记录部署的情况下上线，请在改动页面选择**运行检查（Run checks）**。该按钮位于环境标签页右侧，在改动还没有检查时则单独占据该行。选择环境和 service，然后启动检查。Rollouts 会把该改动的版本视为在该环境中已上线，并按相同的时间表检查它。

### 回归

当 Rollouts 检测到回归时，它指出它怀疑的改动，打开一个 issue，并通知作者。当改动没有造成回归但没有按预期工作时，它也会这样做：新的代码路径运行了，但其效果缺失、报错或行为错误。在 issue 的页面上，选择**修复 issue（Fix issue）**以在该 issue 上启动 cloud agent，或**关闭（Close）**它。关闭时需要提供原因（**已修复（Fixed）**、**不是真实问题（Not a Real Issue）**、**预期行为（Expected）**、**重复（Duplicate）**或**其他（Other）**）以及一条备注，两者都会保留在 issue 的历史中。该代理在 issue 页面上的面板中打开。修复开始后，**查看修复（View fix）**会取代**修复 issue** 并重新打开该代理。Rollouts 不会自行合并、回退或回滚改动。

### 跟踪改动

[Rollouts 页面](https://cursor.com/automations/rollouts)列出已合并的拉取请求，并将它们分为**需要关注（Attention）**、**监控中（Monitoring）**、**待处理（Pending）**和**已验证（Verified）**。**我的（Mine）**列出你订阅的改动，**团队（Team）**列出团队中的每个改动。团队管理员默认落在**团队**，其他人默认落在**我的**。改动部署到的每个环境都会显示自己的状态，例如**部署中（Deploying）**、**监控中（Monitoring）**、**已验证（Verified）**、**部署失败（Deploy failed）**或**发现问题（Issues found）**。

当改动有未关闭的 issue 或部署失败时，它位于**需要关注**中。一旦改动上的每个 issue 都关闭，它就算作**已验证**。重新打开 issue 会把它移回**需要关注**。

### 服务

在 Rollouts 页面顶部选择**服务（Services）**，查看你的部署管道报告的每个 service。要从该列表中隐藏一个 service，打开它并选择**归档（Archive）**。它的部署保留在历史中。该 service 会移到**已归档（Archived）**下，在那里**恢复（Restore）**能把它带回来。

## 设置 rollouts

在 [Automations](https://cursor.com/automations) 中打开**团队（Team）**标签页，并在 **From Grok Build** 下的 Rollouts 卡片上选择**启用（Enable）**。设置分为四步：

1. **受监控仓库的访问权限**

   选择要监视的仓库。从这些仓库发出的每个拉取请求都会获得自己的监视，并与它的作者绑定。Rollouts 开启时已经打开的拉取请求不会被监控，连接部署也不会把它们纳入。要监控其中一个，请重新打开它，或在拉取请求评论中请 Rollouts 监视它。Rollouts 监视 Origin、GitHub、GitLab.com 和 Bitbucket Cloud 上的仓库。

2. **向 Rollouts 发送部署事件**

   告知 Rollouts 每次生产部署何时开始和结束。[创建 API 密钥](https://docs.grok.com/build/agents-window/api#creating-api-keys)并将其保存为 `CURSOR_API_KEY` CI 密钥。使用用户 API 密钥、服务账号 API 密钥，或具有 `admin:*` 范围的团队 Admin API 密钥。你可以[手动](https://docs.grok.com/build/agents-window/rollouts#send-deployment-events)完成，也可以使用一个代理完成。使用代理时，设置代理会打开一个添加这些调用的拉取请求，然后你合并它来完成设置。

   如果你使用 Vercel 部署，请改选**通过 Vercel 发送部署（Send deployments through Vercel）**。Vercel 的 GitHub 集成已经为你的项目发送部署事件。Rollouts 会以 Vercel 项目作为 service 记录 Production 和 Staging 部署，并忽略预览部署。

3. **遥测**

   连接你的可观测性工具，例如 Datadog，以便对照生产环境的行为验证每个改动。Rollouts 需要至少一个已连接的工具。没有的话，改动会停留在待处理状态，Rollouts 无法检测问题。

4. **通知**

   选择拉取请求作者如何收到关于其 rollouts 的通知。

## 发送部署事件

1. **用 API 密钥换取 token**

   在部署作业的顶部，把 `CURSOR_API_KEY` 密钥换取为一个 token。下面每个调用都发送该 token。

   ```bash
   TOKEN=$(curl -s -X POST https://api2.cursor.sh/auth/exchange_user_api_key \
     -H "Authorization: Bearer $CURSOR_API_KEY" -H "Content-Type: application/json" -d '{}' \
     | jq -r .accessToken)
   ```

2. **每个环境和 service 各创建一次**

   手动运行此步骤，或作为部署作业之前的一个引导步骤。它创建下面调用所指的行，因此请在第一次上报之前运行它。

   ```bash
   curl -s -X POST https://api.cursor.com/factory.v1.DeploymentsService/CreateEnvironment -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -H "Connect-Protocol-Version: 1" \
     -d '{"environmentId":"{env}","environment":{"displayName":"{env}"}}'
   curl -s -X POST https://api.cursor.com/factory.v1.DeploymentsService/CreateService -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -H "Connect-Protocol-Version: 1" \
     -d '{"serviceId":"{service}","service":{"displayName":"{service}"}}'
   ```

3. **创建部署**

   在发布前立即运行此步骤。`deployVersion` 是正在发布的提交 SHA。

   ```bash
   DEPLOYMENT=$(curl -s -X POST https://api.cursor.com/factory.v1.DeploymentsService/CreateDeployment -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -H "Connect-Protocol-Version: 1" \
     -d '{"deployment":{"deploySourceUri":"https://github.com/{owner}/{repo}","environment":"environments/{env}","service":"services/{service}","deployVersion":"'"$GIT_SHA"'"},"event":{"started":{},"actor":"'"$CI_JOB_URL"'"}}' \
     | jq -r .deployment.name)
   ```

4. **追加完成事件**

   在结果已知后立即运行此步骤。上报失败绝不能导致部署失败。

   ```bash
   curl -s -X POST https://api.cursor.com/factory.v1.DeploymentsService/AppendDeploymentEvent -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -H "Connect-Protocol-Version: 1" \
     -d '{"name":"'"$DEPLOYMENT"'","event":{"completed":{"succeeded":{}},"actor":"'"$CI_JOB_URL"'"}}'
   # On failure:   "event":{"completed":{"failed":{"message":"<why>"}},"actor":...}
   # If cancelled: "event":{"aborted":{},"actor":...}
   ```

## 设置

Rollouts 设置分为四个部分：

* **代码访问（Code access）。** Rollouts 监视的仓库（最多 200 个），以及要监控哪些改动。
* **部署事件（Deployment events）。** 你的管道如何报告部署了什么以及部署到哪里。
* **数据源（Data sources）。** Rollouts 查询的 MCP 连接，用于验证已部署的改动并检测回归。
* **通知（Notifications）。** 你如何得知对你改动的部署和回归。

设置顶部的开关为你的团队开启或关闭 Rollouts。它的标签显示**已启用（Enabled）**或**已禁用（Disabled）**。只有团队管理员能开启或关闭 Rollouts，或设置部署事件。其他成员能看到这些控件但无法更改它们。

### 选择要监控哪些改动

在**要监控哪些改动（Which changes to monitor）**下，用通俗英文描述 Rollouts 应跳过的拉取请求。默认情况下，Rollouts 会跳过无法影响已部署环境中运行内容的改动：仅文档的改动、没有行为变化的格式调整、lint 或拼写修复，以及仅测试的改动。清空该文本可监控受监视仓库中的每个改动。

只有拉取请求明确匹配时才会被跳过。当 Rollouts 跳过一个拉取请求时，它会在评论中说明原因。要仍然监控它，请提及该评论所指的名称。

### 通知

开启**个人 Slack 通知（Personal Slack Notifications）**以在 Slack 中得知你的改动。它开始时只发送**发现问题（Issues found）**消息。若要同时得知部署成功或失败、或检查未发现问题，开启**部署成功（Deployment succeeded）**、**部署失败（Deployment failed）**或**检查通过（Check clear）**。在**发送到（Deliver to）**下，选择**私信（Direct message）**或**频道（Channel）**。对于频道，输入公开频道名称或其 ID，邀请该字段下提到的每个应用，然后保存。不支持 Slack Connect 频道。

团队管理员必须先将 Rollouts 添加到 Slack。只有团队管理员能更改团队的通知默认值。开启团队默认值后，当检查发现成员的拉取请求有问题时会给成员发送一条 Slack 消息，直到他们更改自己的设置。启用 Rollouts 会把**团队的 Slack 通知（Slack notifications for the team）**在**发现问题**消息上开启，除非团队已有通知默认值。隐私模式（Privacy Mode）下不提供 Slack 通知。

## 相关页面

* [Automations](https://docs.grok.com/build/agents-window/cloud-agent/automations)
* [安全评审（Security Review）](https://docs.grok.com/build/agents-window/security-review)
* [漏洞修复（Vulnerability Remediation）](https://docs.grok.com/build/agents-window/vulnerability-remediation)
* [Bugbot](https://docs.grok.com/build/agents-window/bugbot)
