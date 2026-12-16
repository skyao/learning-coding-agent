---
title: "Bugbot 代码审查"
linkTitle: "Bugbot"
date: 2026-12-16
originalTitle: "Bugbot"
sourceUrl: "https://docs.grok.com/build/agents-window/bugbot"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制, 开放与价格, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Bugbot 审查 PR 并识别缺陷、安全问题和代码质量问题，默认在每次 PR 更新时自动审查，也可在 PR 评论 `cursor review` 或 `bugbot run` 手动触发（机器人账号或 GitHub App 发布的命令会被忽略），并会读取已有 PR 评论避免重复建议。超过默认审查大小限制（按改动行数和 diff 字符数计算）的 PR 会被跳过并提示拆分且不计审查用量，`.gitattributes` 中标记 `linguist-generated` 的文件不计入该限制，机器人账号开的 PR 审查数量按团队有默认上限。仓库可用 `.cursor/config/bugbot.yaml` 配置 triggers（drafts、frequency 取 everyPush 或 oncePerPr）、review（effort 取 low/default/high/smart、smartPrompt、incremental）、prSummary（mode 取 disabled/description/comment、riskScore）和 autofix（mode 取 disabled/newBranch/existingBranch），文件从 PR 的 base 分支读取、超过 64 KB 会被忽略，优先级为 PR 作者个人覆盖高于配置文件、配置文件高于团队和组织设置。审查规则由 Team Rules、`.cursor/BUGBOT.md` 及其嵌套/链接文件、学习规则和手动规则合并，单条规则截断于 30,000 字符、合并上限 100,000 字符，评论 `bugbot run verbose=true` 或 `cursor review verbose=true` 可查看所用规则及截断/省略情况。GitHub 上检查名为 `Cursor Bugbot`，发现问题默认结论为 `neutral`，不产生 `skipped` 结论；Autofix 可关闭或推送到新分支/现有分支（Commit to Existing Branch 每个 PR 最多 3 次尝试），需有可用额度且启用存储，按 Cloud Agent 费率计费，`/bugbot/review` API 限每团队每分钟 30 次请求、dry-run 额外限每分钟 10 次且 dry-run 仍持久化发现并按正常审查计费；Bugbot 使用 usage-based billing，定价随 2026 年 5 月定价更新调整。

**保留理由**：记录 Bugbot 的触发与限制、YAML 配置文件及优先级、规则字符上限与检查状态、Autofix 模式与计费，以及 API 速率和版本门槛。

---

Bugbot

Bugbot 评审拉取请求（pull request），识别缺陷（bug）、安全问题和代码质量问题。

在 [Automations](https://cursor.com/automations/from-cursor/bugbot) 中配置 Bugbot。

\[图：Bugbot 评审拉取请求：它的检查运行，随后在出错行下方展开评论，指出缺陷及其严重程度，解释该缺陷，并提供 Fix in Grok Build 和 Fix in Web。\]

## 工作方式

Bugbot 分析 PR diff 并留下带解释和修复建议的评论。它在每次 PR 更新时自动运行，或在手动触发时运行。

* 在每次 PR 更新时运行**自动评审**（automatic review）
* **手动触发**：在任何 PR 上评论 `cursor review` 或 `bugbot run`。如果这些命令由机器人账号或 GitHub App 发布，Bugbot 会忽略它们。
* **把已有 PR 评论用作上下文**：读取已连接提供商的 PR 评论（顶层评论和行内评论），以避免重复建议，并在既有反馈的基础上继续
* **在 Grok Build 中修复（Fix in Grok Build）**链接直接在桌面应用中打开问题
* **在网页端修复（Fix in Web）**链接直接在 [Grok Build 网页应用](https://cursor.com/agents)中打开问题

### 限制

* **PR 大小**：Bugbot 会跳过大于其默认评审大小限制的 PR（按改动行数和 diff 字符数计算），并发表评论要求你拆分改动。被跳过的运行不计入评审用量。
* **生成文件**：Bugbot 会排除 `.gitattributes` 中标记为 `linguist-generated` 的文件。这些文件不计入 PR 大小限制。
* **机器人创建的 PR**：Bugbot 会按团队限制对机器人账号创建的 PR 运行评审的次数。每次评审都计入，包括对同一 PR 的重复评审。该上限是默认值，你团队的上限可能不同。

## 设置

通过 Grok Dashboard 连接你的仓库，即可开始使用 Bugbot。

* **Origin**：参见 [Origin 上的 Bugbot](https://docs.grok.com/build/agents-window/origin/agents#bugbot)
* **GitHub**（包括 GitHub Enterprise Server）：参见 [GitHub 集成页面](https://docs.grok.com/build/agents-window/integrations/github)
* **GitLab**（包括 GitLab Self-Hosted）：参见 [GitLab 集成页面](https://docs.grok.com/build/agents-window/integrations/gitlab)
* **Bitbucket**（包括 Bitbucket Data Center）：参见 [Bitbucket 集成页面](https://docs.grok.com/build/agents-window/integrations/bitbucket)
* **Azure DevOps**（Azure DevOps Services）：参见 [Azure DevOps 集成页面](https://docs.grok.com/build/agents-window/integrations/azure-devops#set-up-bugbot)

连接后，打开 [Automations 中的 Bugbot](https://cursor.com/automations/from-cursor/bugbot) 来管理 Bugbot 评审哪些仓库。

> [!NOTE]
>
> 在 GitHub 上，连接后 Bugbot 会为你授予访问权限的仓库开启。当非团队管理员连接企业团队，或连接已开启 Bugbot 的团队时，仓库保持关闭。在 GitLab、Bitbucket、Azure DevOps 和 Origin 上，需按仓库开启 Bugbot。

在团队中，对 Bugbot 处于关闭状态的仓库，无法更改安装实例（installation）设置的成员会看到**请求访问（Request access）**按钮，而不是开关。请求会向你的团队管理员发送一封邮件，其中包含一键为该仓库开启 Bugbot 的链接，按钮随后变为**已请求（Requested）**。在管理员开启之前，该仓库保持关闭。

与 Security Reviewer 的对比，参见 [Security Review 源代码控制支持](https://docs.grok.com/build/agents-window/security-review#source-control-support)。

## CI 检查状态

Bugbot 为每次评审运行发布一个状态。在 GitHub 上，它显示为一个名为 `Cursor Bugbot` 的检查。在 Bitbucket 上，它显示为一个键为 `cursor-bugbot` 的构建状态。在 Azure DevOps 上，它显示为一个上下文为 `cursor-bugbot/review` 的状态。该状态使用以下结论：

* `success`：Bugbot 未发现问题，且之前运行遗留的 Bugbot 评论均无未解决项。
* `neutral`：Bugbot 发现了问题、运行被更新的提交取消，或 Bugbot 遇到内部错误。这是 Bugbot 报告发现时的默认结论。
* `failure`：Bugbot 发现了问题，且该检查配置为在存在未解决问题时失败。

如果你使用分支保护（branch protection），请要求 Bugbot 检查或构建状态，以确保 Bugbot 在合并前运行。仅要求该状态并不能因发现问题而阻止合并，因为发现默认结论为 `neutral`。如果你的组织提供「未解决问题即失败」（fail-on-unresolved-issues）行为，请启用它，使未解决的发现产生失败状态。Bugbot 不会发出 `skipped` 结论。

启用 Bugbot Autofix 时，GitHub 还可能显示一个单独的 `Cursor Bugbot Autofix` 检查。该检查只使用 `success` 或 `neutral`。

## 配置

**个人**

### 仓库设置

在安装列表（installations list）中按仓库启用或禁用 Bugbot。Bugbot 只在你作为作者的 PR 上运行。

### 个人设置

* **仅在被提及时运行（only when mentioned）**：通过评论 `cursor review` 或 `bugbot run`
* **每个 PR 只运行一次（only once）**，跳过后续提交

在 [Bugbot](https://cursor.com/automations/from-cursor/bugbot) 中的组织页面上按组织开启或关闭学习。打开 **Organizations**，选择一个组织，然后使用 **自动学习规则（Automatically Learn Rules）**开关。在 [仓库规则（repository rules）](https://grok.com/dashboard/bugbot)页面上的 **管理学习（Manage learning）** 会打开同一个开关。[Azure DevOps](https://docs.grok.com/build/agents-window/integrations/azure-devops#differences-from-other-providers) 没有此开关。

**团队**

### 仓库设置

团队用户和管理员可以按仓库启用 Bugbot，为评审者配置允许/拒绝列表（allow/deny lists），并设置：

* 每个安装实例的每个 PR **只运行一次**，跳过后续提交

对于已启用的私有仓库，Bugbot 会为所有贡献者运行，无论其是否属于团队。在公开仓库上，Bugbot **Team** 设置中的 **Public repositories** 开关决定自动评审是否覆盖团队外部人员和机器人发起的拉取请求。如果没有管理员修改过它，对于 2026 年 10 月 22 日之前创建的团队，它处于开启状态；对于之后创建的团队，它处于关闭状态。该开关不影响用 `cursor review` 或 `bugbot run` 启动的手动评审。

### 个人设置

团队成员可以覆盖自己 PR 的设置：

* **仅在被提及时运行（only when mentioned）**：通过评论 `cursor review` 或 `bugbot run`
* **每个 PR 只运行一次（only once）**，跳过后续提交
* **启用草稿 PR 的评审（Enable reviews on draft PRs）**，让草稿拉取请求也纳入自动评审

**Enterprise**

### 仓库设置

企业管理员可以按仓库启用 Bugbot，为评审者配置允许/拒绝列表（allow/deny lists），并设置：

* 每个安装实例的每个 PR **只运行一次**，跳过后续提交

对于已启用的私有仓库，Bugbot 会为所有贡献者运行，无论其是否属于团队。在公开仓库上，Bugbot **Team** 设置中的 **Public repositories** 开关决定自动评审是否覆盖团队外部人员和机器人发起的拉取请求。如果没有管理员修改过它，对于 2026 年 10 月 22 日之前创建的团队，它处于开启状态；对于之后创建的团队，它处于关闭状态。该开关不影响用 `cursor review` 或 `bugbot run` 启动的手动评审。

### 个人设置

企业用户可以覆盖自己 PR 的设置：

* **仅在被提及时运行（only when mentioned）**：通过评论 `cursor review` 或 `bugbot run`
* **每个 PR 只运行一次（only once）**，跳过后续提交
* **启用草稿 PR 的评审（Enable reviews on draft PRs）**，让草稿拉取请求也纳入自动评审

### 仓库配置文件

你可以选择用仓库级别的 YAML 文件配置 Bugbot：

```yaml
# .cursor/config/bugbot.yaml
version: 1

triggers:
  drafts: false
  frequency: everyPush # everyPush | oncePerPr

review:
  effort: default # low | default | high | smart
  smartPrompt: ""
  incremental: true

prSummary:
  mode: comment # disabled | description | comment
  riskScore: true

autofix:
  mode: disabled # disabled | newBranch | existingBranch
```

所有字段都是可选的。如果文件不存在，Bugbot 使用与之前相同的行为。如果某个字段缺失或无效，Bugbot 会忽略该字段，并回退到优先级顺序中的下一个设置。Bugbot 忽略大于 64 KB 的文件。

Bugbot 从 PR 的基础分支（base branch，即 PR 合并的目标分支）读取仓库根目录下的 `.cursor/config/bugbot.yaml`。该文件必须提交并推送到仓库，其设置仅适用于该仓库。Bugbot 不读取 PR 头（head）版本，因此 PR 无法改变 Bugbot 评审自身的方式。使用代码评审（code review）和 `CODEOWNERS` 来控制谁可以修改此文件。

优先级顺序（从高到低）：

* PR 作者的个人覆盖设置，仅用于其自己的 PR。
* `.cursor/config/bugbot.yaml`。
* 来自仪表盘的团队和组织设置。

`autofix.mode` 可以降低仪表盘设置中的 [Autofix](#autofix) 模式，但不能提高。例如，它可以将 **提交到现有分支（Commit to Existing Branch）** 改为 `newBranch` 或 `disabled`，但在仪表盘关闭 Autofix 时无法开启。

## 分析统计

打开 [Automations 中的 Bugbot](https://cursor.com/automations/from-cursor/bugbot) 查看评审活动和结果。

## API

企业团队可以使用 Bugbot API 触发评审并获取按次评审的分析数据。在 [Grok Dashboard → API Keys](https://grok.com/dashboard/api-keys) 创建 API 密钥，并使用 [Basic Authentication](https://docs.grok.com/build/agents-window/api#basic-authentication) 进行身份验证。

### 触发评审

`/bugbot/review`

为一个拉取请求或合并请求（merge request）排队一次 Bugbot 评审。请求在评审进入队列时返回；评审异步运行。

需要具有 `admin:*` 范围的 API 密钥。该端点限每个团队每分钟 30 次请求。

将 `dryRun` 设为 `true`，即可运行完整分析流程而不发布评审评论、行内评论、检查或其他 SCM 副作用。dry-run（试运行）评审仍会持久化发现，并按正常评审计费。用 `GET /analytics/team/bugbot-reviews` 获取这些评审。dry-run 请求另有每个团队每分钟 10 次请求的限制。

#### 请求体

`prUrl` 字符串（必填）

完整的 GitHub 拉取请求或 GitLab 合并请求 URL。

`dryRun` 布尔值（可选）

为 `true` 时，运行分析并持久化发现，但不向 SCM 提供商发布任何内容。默认：`false`。

#### 示例

```bash
curl --request POST \
  --url https://api.cursor.com/bugbot/review \
  -u YOUR_API_KEY: \
  --header 'Content-Type: application/json' \
  --data '{
    "prUrl": "https://github.com/your-org/your-repo/pull/42"
  }'
```

```bash
curl --request POST \
  --url https://api.cursor.com/bugbot/review \
  -u YOUR_API_KEY: \
  --header 'Content-Type: application/json' \
  --data '{
    "prUrl": "https://github.com/your-org/your-repo/pull/42",
    "dryRun": true
  }'
```

**响应：**

```json
{
  "outcome": "success",
  "message": "Bugbot review queued",
  "request_id": "6e0d261c-86a2-4383-89f0-9162c1c10662",
  "dry_run": false
}
```

dry-run 响应使用 `"message": "Bugbot dry-run review queued"` 和 `"dry_run": true`。

保存 `request_id`，以便在分析端点中匹配已完成的评审。

如果 Bugbot 无法评审该拉取请求，端点返回 `400 Bad Request` 及原因：

```json
{
  "outcome": "error",
  "message": "Bugbot is disabled for this repository"
}
```

### 评审分析

`/analytics/team/bugbot-reviews`

每次已完成的 Bugbot 评审返回一项，包括拉取请求作者、被评审的提交、发现数量、计费成本以及每个发现的解决数据。

包含已发布的评审和 dry-run 评审。已发布的发现由 `comment_id` 和 `resolution_status` 标识。dry-run 发现则返回 `title`、`description` 和 `locations`，因为没有向 SCM 发布任何内容。

需要具有 `read:*` 范围的 API 密钥。

#### 查询参数

`startDate` 字符串（可选）

分析范围的起始时间。默认为 7 天前。参见 [Date Formats](https://docs.grok.com/build/agents-window/account/teams/analytics-api#date-formats)。

`endDate` 字符串（可选）

分析范围的结束时间。默认为当前时间。参见 [Date Formats](https://docs.grok.com/build/agents-window/account/teams/analytics-api#date-formats)。

`repo` 字符串（可选）

以 `host/owner/repo` 形式筛选仓库。协议和 `.git` 后缀可选。

`prNumber` 数字（可选）

拉取请求或合并请求的编号。

`page` 数字（可选）

分页页码。默认：`1`。

`pageSize` 数字（可选）

每页评审数量。默认：`100`，最大：`250`。

`dryRun` 布尔值（可选）

仅筛选 dry-run（`true`）或已发布（`false`）的评审。

#### 示例

```bash
curl --get https://api.cursor.com/analytics/team/bugbot-reviews \
  -u YOUR_API_KEY: \
  --data-urlencode 'startDate=2026-06-01' \
  --data-urlencode 'endDate=2026-06-29' \
  --data-urlencode 'repo=github.com/your-org/your-repo' \
  --data-urlencode 'prNumber=42' \
  --data-urlencode 'page=1' \
  --data-urlencode 'pageSize=100'
```

```bash
curl --get https://api.cursor.com/analytics/team/bugbot-reviews \
  -u YOUR_API_KEY: \
  --data-urlencode 'dryRun=true' \
  --data-urlencode 'repo=github.com/your-org/your-repo' \
  --data-urlencode 'prNumber=42'
```

**响应（已发布的评审）：**

```json
{
  "data": [
    {
      "request_id": "6e0d261c-86a2-4383-89f0-9162c1c10662",
      "timestamp": "2026-06-29T19:42:18.000Z",
      "repo": "github.com/your-org/your-repo",
      "repo_node_id": "R_kgDOABCDEF",
      "pr_author": "octocat",
      "pr_number": 42,
      "commit_sha": "9f3c2a1b7d8e4f5061728394a5b6c7d8e9f0a1b2",
      "bugs_found": 2,
      "cost_cents": 42.5,
      "dry_run": false,
      "publication_status": "posted",
      "bugs": [
        {
          "comment_id": "2147483999",
          "resolution_status": "resolved",
          "severity": "high"
        },
        {
          "comment_id": "2147484000",
          "resolution_status": "unresolved",
          "severity": "medium"
        }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 100,
    "totalItems": 1,
    "totalPages": 1,
    "hasNextPage": false,
    "hasPreviousPage": false
  },
  "params": {
    "metric": "bugbot-reviews",
    "teamId": 12345,
    "startDate": "2026-06-01",
    "endDate": "2026-06-29",
    "repo": "github.com/your-org/your-repo",
    "prNumber": 42,
    "page": 1,
    "pageSize": 100
  }
}
```

**响应（dry-run 评审）：**

```json
{
  "data": [
    {
      "request_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "timestamp": "2026-06-29T20:15:03.000Z",
      "repo": "github.com/your-org/your-repo",
      "repo_node_id": "R_kgDOABCDEF",
      "pr_author": "octocat",
      "pr_number": 42,
      "commit_sha": "9f3c2a1b7d8e4f5061728394a5b6c7d8e9f0a1b2",
      "bugs_found": 1,
      "cost_cents": null,
      "dry_run": true,
      "publication_status": "dry_run",
      "bugs": [
        {
          "comment_id": null,
          "resolution_status": null,
          "severity": "medium",
          "title": "Unbounded retry loop",
          "description": "retry() recurses without a ceiling.",
          "locations": [
            { "file": "src/net.ts", "start_line": 5, "end_line": 9 }
          ]
        }
      ]
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 100,
    "totalItems": 1,
    "totalPages": 1,
    "hasNextPage": false,
    "hasPreviousPage": false
  },
  "params": {
    "metric": "bugbot-reviews",
    "teamId": 12345,
    "startDate": "2026-06-01",
    "endDate": "2026-06-29",
    "repo": "github.com/your-org/your-repo",
    "prNumber": 42,
    "dryRun": true,
    "page": 1,
    "pageSize": 100
  }
}
```

`pr_author` 是拉取请求作者的 SCM 用户名。可将其与 `cost_cents` 一起用于把 Bugbot 花费归因到作者。`repo_node_id`、`pr_author`、`pr_number`、`commit_sha`、`cost_cents`、`bugs[].comment_id`、`bugs[].resolution_status` 和 `bugs[].severity` 在不可用时可能为 `null`。当该评审不单独计费时，`cost_cents` 为 `null`。对于 dry-run 评审，`bugs[].title`、`bugs[].description` 和 `bugs[].locations` 携带发现内容。dry-run 发现的 `comment_id: null` 且 `resolution_status: null`，因为没有向 SCM 发布任何内容。

### 触发并获取评审

1. 用拉取请求 URL 调用 `POST /bugbot/review`。传入 `"dryRun": true` 可在不向 SCM 发布内容的情况下进行分析。
2. 保存返回的 `request_id`。
3. 轮询 `GET /analytics/team/bugbot-reviews`，按 `repo` 和 `prNumber` 筛选。当你触发的是 dry-run 评审时使用 `dryRun=true`。
4. 找到 `request_id` 与触发响应匹配的项。

评审进入队列后，分析数据可能需要一小段时间才可用。

## 增量评审

默认情况下，Bugbot 只评审自上次 Bugbot 评审以来的改动。在 [Bugbot Automations](https://cursor.com/automations/from-cursor/bugbot) 中关闭 **增量评审（Incremental Review）**，可在每次推送时评审完整的拉取请求 diff。

\[图：Bugbot Automations 中的 Incremental Review 设置，处于开启状态，仅评审自 Bugbot 上次评审以来的改动\]

## PR 摘要

Bugbot 会为它评审的每个拉取请求写摘要。[Bugbot Automations](https://cursor.com/automations/from-cursor/bugbot) 中的 **发布 PR 摘要（Post PR Summary）** 控制摘要的去向：

* **写入描述（In Description）**（默认）：Bugbot 把摘要添加到拉取请求描述中，并在每次评审时更新。
* **作为评论（As Comment）**：Bugbot 把摘要作为评论发布，并在每次评审时更新该评论。
* **关闭（Off）**：Bugbot 不发布摘要。

通过 **PR 摘要（PR Summaries）** 个人设置为自己的 PR 开启或关闭摘要。可选择 **开启（On）**、**关闭（Off）** 或 **使用安装默认值（Use Installation Default）**。

## 投入级别

投入级别控制 Bugbot 在评审期间花多少时间进行推理。更高的投入级别可能发现更多缺陷，但每次评审可能耗时更长、占用更多用量。

从以下投入级别中选择：

* **低（Low）**：以成本为优化目标，质量接近 Default。评审更便宜，但耗时更长。
* **默认（Default）**：以效率和速度为优化目标。评审费用较低，但 Bugbot 可能发现更少的缺陷。
* **高（High）**：花更多时间推理。评审更贵、耗时更长，但 Bugbot 可能发现更多缺陷。
* **智能（Smart）**：让你描述 Bugbot 应在何时使用 Low、Default 或 High。Grok Build 根据你的指令动态设置投入级别。为进行选择，Smart 会读取你的指令以及 PR 的标题、作者、仓库名称和 diff（在大型 PR 上会截断）。它不读取 PR 描述、标签或 `BUGBOT.md`。仅当你的指令要求时 Smart 才使用 Low，当指令未明确要求其他级别时使用 Default。当 Smart 选择 Default 或 High 且评审发现问题时，评审评论会注明所使用的投入级别。

> [!TIP]
>
> 投入级别仅适用于按用量计费（usage-based）的 Bugbot 方案。

## 规则

用团队规则、仓库规则和项目 `.cursor/BUGBOT.md` 文件指导评审。

### 团队规则

团队管理员可以在 [Bugbot Automations](https://cursor.com/automations/from-cursor/bugbot) 中创建适用于团队所有仓库的规则。这些规则对所有已启用的仓库可用，便于在整个组织范围内执行标准。

> [!NOTE]
>
> 当 Team Rules、仓库规则和项目规则文件都适用时，Bugbot 将它们合并为一个评审规则块。包含顺序：**Team Rules → 项目 .cursor/BUGBOT.md（包括嵌套文件）→ 学习规则 → 手动规则**。

### 规则限制

每条规则在纳入评审时会在 30,000 个字符处截断。从 `.cursor/BUGBOT.md` 文件链接的每个 `.md` 或 `.mdc` 文件都算作独立规则，拥有各自 30,000 字符的限制，且 Bugbot 对每个链接路径只加载一次。Bugbot 为一次评审纳入的规则合计上限为 100,000 个字符。如果超过该合计上限，部分规则可能被省略。必需的团队规则优先于非必需规则。

### 查看评审使用了哪些规则

在拉取请求上评论 `bugbot run verbose=true` 或 `cursor review verbose=true`。Bugbot 会发布该次运行中纳入的每条规则的表，并标记任何被截断或省略的规则。

### 仓库规则

#### 项目规则

创建 `.cursor/BUGBOT.md` 文件，为评审提供项目特定的上下文。Bugbot 始终包含根目录的 `.cursor/BUGBOT.md` 文件，以及从改动文件向上遍历时找到的任何附加文件。

```bash
project/
  .cursor/BUGBOT.md          # Always included (project-wide rules)
  backend/
    .cursor/BUGBOT.md        # Included when reviewing backend files
    api/
      .cursor/BUGBOT.md      # Included when reviewing API files
  frontend/
    .cursor/BUGBOT.md        # Included when reviewing frontend files
```

Bugbot 不会查找 `.cursor/` 目录之外的 `BUGBOT.md` 文件，例如仓库根目录下的文件。

> [!NOTE]
>
> Grok Build [项目规则](https://docs.grok.com/build/agents-window/rules)（`.cursor/rules/` 中的 `*.mdc` 文件）不适用于 Bugbot 运行，除非某个 `.cursor/BUGBOT.md` 文件链接到它们。

##### 链接其他文件

在拉取请求评审中，Bugbot 还会加载 `.cursor/BUGBOT.md` 文件通过 Markdown 链接指向的 `.md` 和 `.mdc` 文件，因此你可以把规则拆分到多个文件中。

* 链接相对于包含它的文件所在目录解析。在 `.cursor/BUGBOT.md` 中，`bugbot/api.md` 加载 `.cursor/bugbot/api.md`，`../docs/review-standards.md` 加载 `docs/review-standards.md`。
* 链接文件可以位于仓库中的任意位置。Bugbot 也会跟随它们内部的链接，且每个路径只加载一次。
* Bugbot 忽略 URL、绝对路径（如 `/docs/review-standards.md`）、离开仓库的路径，以及指向其他扩展名文件的链接。
* Bugbot 会移除 `.mdc` 文件的 frontmatter 而不读取它，因此 `globs`、`alwaysApply` 和 `description` 不生效。只要链接它的文件被加载，被链接的文件就会生效。
* Bugbot 从拉取请求的头部提交读取这些文件，因此改动它们的拉取请求会用其自身版本接受评审。
* 每个文件是独立的规则。[`verbose=true` 表](#see-which-rules-a-review-used) 以其第一个 `#`、`##` 或 `###` 标题命名该规则，如果没有标题，则用第一行命名。

例如，将 `.cursor/BUGBOT.md` 作为简短索引，并把每个领域的规则放在各自文件中：

```text
# Review rules

- [Security](bugbot/security.md)
- [API conventions](bugbot/api.md)
- [Review standards](../docs/review-standards.md)
```

每个被链接的文件都同团队规则、学习规则和手动规则一起计入 [规则限制](#rule-limits) 中的 100,000 字符合计上限。把规则拆分到更多文件不会提高该上限。

#### 学习规则

在 [Bugbot](https://cursor.com/automations/from-cursor/bugbot) 中的组织页面上，使用 **自动学习规则（Automatically Learn Rules）** 开关按组织开启或关闭学习。打开 **Organizations** 并选择一个组织，或在 [仓库规则](https://grok.com/dashboard/bugbot) 页面上使用 **管理学习（Manage learning）**。在该开关存在的地方，手动规则仅在开启学习时适用，因此关闭学习也会停止手动规则的应用。[Azure DevOps](https://docs.grok.com/build/agents-window/integrations/azure-devops#differences-from-other-providers) 没有 **Automatically Learn Rules**。你手写的仓库规则在那里仍然适用。

规则会根据你团队在该仓库的 GitHub 活动自动生成，或从仓库历史手动回填（backfill）生成。

当拉取请求被合并或关闭时，Bugbot 会从中学习。它不会在拉取请求上发布任何内容，且每次学习运行都会像评审一样计入 Bugbot 用量。对于设为仅手动（manual-only）的仓库，学习不会运行；在个人账号上，当你的个人设置将 Bugbot 设为**仅在被提及时运行**时，学习也不会运行。团队成员个人的**仅在被提及时运行**设置不会停止团队拥有的仓库上的学习。关闭 **Automatically Learn Rules** 会停止该组织的学习。

`@cursor remember` 和手动回填也会计入 Bugbot 用量。仅手动设置不会跳过它们，因为它们是你自己启动的。

你也可以在任何 PR 上评论 `@cursor remember [fact]`，以内联方式教给 Bugbot 新规则。Bugbot 会将该事实保存为学习规则，并将其应用于未来的评审。

随着 Grok Build 逐渐了解更多你团队的活动，它会自动启用或禁用规则。

| 字段 | 说明 |
| :---- | :---------- |
| **名称（Name）** | 规则的简短标题。 |
| **规则内容（Rule content）** | Bugbot 应遵循的指令（例如风格门槛、路径或评审期望）。 |
| **作用域路径（Scoped paths）** | 可选的 glob 模式，例如 `src/components/**`。留空则在整个仓库范围内应用该规则。 |

#### 手动规则

在 [Bugbot 仓库规则](https://grok.com/dashboard/bugbot)中，你可以为单个仓库创建手动规则。与学习规则一样，手动规则仅在组织为该仓库启用学习时适用。[Azure DevOps](https://docs.grok.com/build/agents-window/integrations/azure-devops#differences-from-other-providers) 没有该开关，因此你手写的仓库规则在那里仍然适用。

| 字段 | 说明 |
| :---- | :---------- |
| **名称（Name）** | 规则的简短标题。 |
| **规则内容（Rule content）** | Bugbot 应遵循的指令（例如风格门槛、路径或评审期望）。 |
| **作用域路径（Scoped paths）** | 可选的 glob 模式，例如 `src/components/**`。留空则在整个仓库范围内应用该规则。 |

#### 规则分析

Bugbot 规则上的 **Analytics** 显示它在真实 PR 上的表现：

| 指标 | 含义 |
| :----- | :------ |
| **发现的问题数（Issues found）** | Bugbot 报告的涉及该规则的发现数量。 |
| **已评审的 PR 数（PRs reviewed）** | 出现这些发现的拉取请求数量。 |
| **已接受的问题数（Accepted issues）** | 你团队接受的发现数量。 |
| **接受率（Acceptance rate）** | 被接受的发现所占百分比。 |

#### 示例

**安全：标记任何使用 eval() 或 exec() 的情况**

```text
If any changed file contains the string pattern /\beval\s*\(|\bexec\s*\(/i, then:
- Add a blocking Bug with title "Dangerous dynamic execution" and body:
  "Usage of eval/exec was found. Replace with safe alternatives or justify with a detailed comment and tests."
- Assign the Bug to the PR author.
- Apply label "security".
```

**开源许可证（OSS licenses）：阻止引入不允许的许可证**

```text
If the PR modifies dependency files (package.json, pnpm-lock.yaml, yarn.lock, requirements.txt, go.mod, Cargo.toml), then:
- Run the built-in License Scan.
- If any new or upgraded dependency has license in {GPL-2.0, GPL-3.0, AGPL-3.0}, then:
  - Add a blocking Bug titled "Disallowed license detected"
  - Include the offending package names, versions, and licenses in the Bug body
  - Apply labels "compliance" and "security"
```

**语言标准：标记 React componentWillMount 的使用**

```text
For files matching **/*.{js,jsx,ts,tsx} in React projects:
If a changed file contains /componentWillMount\s*\(/, then:
- Add a blocking Bug titled "Deprecated React lifecycle method"
- Body: "Replace componentWillMount with constructor or useEffect. See React docs."
- Suggest an autofix snippet that migrates side effects to useEffect.
```

**标准：要求后端改动附带测试**

```text
If the PR modifies files in {server/**, api/**, backend/**} and there are no changes in {**/*.test.*, **/__tests__/**, tests/**}, then:
- Add a blocking Bug titled "Missing tests for backend changes"
- Body: "This PR modifies backend code but includes no accompanying tests. Please add or update tests."
- Apply label "quality"
```

**风格：禁止 TODO 注释**

```text
If any changed file contains /(?:^|\s)(TODO|FIXME)(?:\s*:|\s+)/, then:
- Add a non-blocking Bug titled "TODO/FIXME comment found"
- Body: "Replace TODO/FIXME with a tracked issue reference, e.g., `TODO(#1234): ...`, or remove it."
- If the TODO already references an issue pattern /#\d+|[A-Z]+-\d+/, mark the Bug as resolved automatically.
```

## 在你的 agent 中运行

使用 `/review-bugbot` 或 `/review` 技能（skill），在推送代码前从你的 agent 运行 Bugbot。

**评审哪些 diff：**默认情况下，`/review-bugbot` 评审你的分支改动：相对于基础分支的每一处改动，包括已提交和未提交的改动。如果你想要更窄范围的反馈，可以要求它只评审你未提交的改动。

**对比哪个分支：**`/review-bugbot` 与你的默认基础分支对比。当你的基础分支不是默认分支（例如 `main`）时，告诉 agent 要与哪个分支对比，或让它从上下文推断。

\[图：从 agent 输入中运行评审技能：输入了 /review，并从评审技能中选择了 /review-bugbot。\]

### 与你的拉取请求同步

`/review-bugbot` 的评审与你已连接 SCM（GitHub、GitLab 或 Bitbucket）上的 Bugbot 保持同步。

在底层，`/review-bugbot` 会存储所评审 diff 的 [补丁 ID（patch ID）](https://git-scm.com/docs/git-patch-id)。当你的 SCM 上的 Bugbot 看到具有相同补丁 ID 的 diff 时，它会跳过评审并留下评论，说明已经评审过该 diff。

一个常见用例：运行 `/review-bugbot`，然后用相同的 diff 打开拉取请求，Bugbot 会识别出该评审并跳过远程 PR 评审。

> [!NOTE]
>
> `/review` 和 `/review-bugbot` 在 Grok Build 3.7+、[网页应用](https://cursor.com/agents)以及旧版 CLI（`cursor-agent`）中可用。

## Autofix

Bugbot Autofix 会自动启动一个 [Cloud Agent](https://docs.grok.com/build/agents-window/cloud-agent) 来修复 PR 评审期间发现的缺陷。

### 工作方式

当 Bugbot 在 PR 评审期间发现缺陷时，它可以自动：

1. 启动 Cloud Agent 分析并修复报告的问题
2. 将修复推送到现有分支或新分支（取决于你的设置）
3. 在原始 PR 上发布结果评论

\[图：拉取请求上的 Bugbot Autofix：在 Bugbot 的评审下，Autofix 在 Cloud Agent 上修复问题，评论说明它已向分支推送提交，随后 Bugbot 的检查通过。\]

### 配置

在 [Bugbot Automations](https://cursor.com/automations/from-cursor/bugbot) 中配置 autofix 行为。

**个人**

个人用户可以在个人 Bugbot 设置中配置 autofix 偏好：

* **使用安装默认值（Use Installation Default）**：遵循你的组织设置
* **关闭（Off）**：禁用 autofix；请使用手动的「Fix in Grok Build」或「Fix in Web」链接
* **创建新分支（Create New Branch）**（推荐）：将修复推送到新分支
* **提交到现有分支（Commit to Existing Branch）**：将修复推送到你的分支（每个 PR 最多 3 次尝试，以防循环）

对于你自己的 PR，用户设置会覆盖团队默认设置。

**团队**

团队管理员可以为 GitHub 组织中的所有团队成员设置默认 autofix 模式：

* **关闭（Off）**：默认禁用 autofix
* **创建新分支（Create New Branch）**（推荐）：把修复推送到新分支供团队成员使用
* **提交到现有分支（Commit to Existing Branch）**：将修复直接推送到 PR 分支（每个 PR 最多 3 次尝试，以防循环）

团队成员可以在个人设置中覆盖这些默认值。

可用的 autofix 模式取决于你的仓库提供商：

| 提供商 | 创建新分支（Create New Branch） | 提交到现有分支（Commit to Existing Branch） |
| :------- | :---------------- | :------------------------ |
| GitHub、[Origin](https://docs.grok.com/build/agents-window/origin) | 是 | 是 |
| GitLab、Bitbucket | 否 | 是 |
| Azure DevOps | 否 | 否 |

安装设置只提供你的提供商支持的模式。如果你的个人设置选择了提供商不支持的模式，Bugbot 会跳过该 PR 的 autofix 运行。

在堆叠 PR（stacked PR，即基础分支不是仓库默认分支的 PR）上，**Commit to Existing Branch** 不会推送到你的分支。在 GitHub 和 Origin 上，Autofix 改为在新分支上交付修复；通过在 PR 上评论 `@cursor push <sha>` 来应用它。在 GitLab 和 Bitbucket 上，Autofix 会跳过堆叠 PR。

> [!NOTE]
>
> Autofix 使用你在 [Settings → Models](https://grok.com/dashboard/workspace-settings) 中的 **默认 agent 模型（Default agent model）**。如果你没有设置个人模型偏好，autofix 会回退到团队默认模型（如果你在团队中）或系统默认模型。

### 要求

Autofix 需要：

* 有可用额外用量：The X Subscription 上的[预付费额度（prepaid credit）](https://docs.grok.com/build/agents-window/models-and-pricing#top-ups-and-spending-caps)，或在旧版 Grok Build 方案上启用[按需用量（on-demand usage）](https://docs.grok.com/build/agents-window/account/pricing/legacy-cursor-plans#on-demand-usage-on-legacy-plans)
* 已启用存储（且不处于旧版隐私模式（Legacy Privacy Mode））

### 计费

Autofix 使用 Cloud Agent 额度，并按你的方案费率计费。Cloud Agent 计费遵循你现有的[定价方案](https://docs.grok.com/build/agents-window/models-and-pricing)。

## MCP 支持

Bugbot 与你的 [MCP 服务器](https://docs.grok.com/build/agents-window/mcp) 集成，使你的 AI 工具能够直接与 Bugbot 交互。使用该 MCP 服务器提供额外工具，以指导 Bugbot 的评审流程。

要开始使用：

1. 按照 [MCP 文档](https://docs.grok.com/build/agents-window/mcp) 获取 MCP 服务器设置说明。
2. 将工具添加到 [Automations 中的 Bugbot](https://cursor.com/automations/from-cursor/bugbot)。

> [!NOTE]
>
> MCP 支持仅在 Team 和 Enterprise 方案中可用。

## 管理员配置 API

团队管理员可以使用 Bugbot Admin API 管理仓库，并控制哪些用户可以使用 Bugbot。可用它自动化仓库管理、在多个仓库中启用 Bugbot，或将用户配置（user provisioning）与内部工具集成。

### 身份验证

所有端点都需要以 Bearer token 传递的团队 Admin API Key：

```bash
Authorization: Bearer $API_KEY
```

创建 API 密钥：

1. 访问 [Grok Dashboard 中的 API Keys](https://grok.com/dashboard/api-keys)
2. 点击 **新建 API 密钥（New API Key）**
3. 保存该 API 密钥

所有端点限每个团队每分钟 60 次请求。

### 启用或禁用仓库

使用 `/bugbot/repo/update` 端点按仓库开启或关闭 Bugbot：

```bash
curl -X POST https://api.cursor.com/bugbot/repo/update \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "repoUrl": "https://github.com/your-org/your-repo",
    "enabled": true,
    "manualTriggerOnly": false
  }'
```

**参数：**

* `repoUrl`（字符串，必填）：仓库的完整 URL
* `enabled`（布尔值，必填）：`true` 启用 Bugbot，`false` 禁用
* `manualTriggerOnly`（布尔值，可选）：为 `true` 时，Bugbot 不会在该仓库的 PR 更新时自动运行。手动触发（例如评论 `cursor review` 或 `bugbot run`）仍然有效。当该仓库中的拉取请求被合并或关闭时，Bugbot 还会停止自动[学习规则](#learned-rules)。

> [!NOTE]
>
> 由于缓存，Automations UI 可能需要一些时间才能反映通过 API 所做的更改。API 响应显示数据库中的当前状态。

对于 Azure DevOps 仓库，请在 [Automations 中的 Bugbot](https://cursor.com/automations/from-cursor/bugbot) 中开启或关闭 Bugbot。该端点对 `dev.azure.com` 或 `*.visualstudio.com` 上的仓库 URL 返回 `400`。

### 列出仓库

使用 `/bugbot/repos` 端点列出你团队的所有仓库及其 Bugbot 设置：

```bash
curl https://api.cursor.com/bugbot/repos \
  -H "Authorization: Bearer $API_KEY"
```

响应包含每个仓库的启用状态、仅手动设置和时间戳。

### 管理用户访问

使用 `/bugbot/user/update` 端点控制哪些 GitHub、GitLab 或 Bitbucket 用户可以使用你团队的 Bugbot 许可证。企业用它来将 Bugbot 的开通（provisioning）与内部访问申请工具集成。

#### 前提条件

调用此端点前，请在你的 [团队 Bugbot 设置](https://cursor.com/automations/from-cursor/bugbot) 中启用允许列表（allowlist）或阻止列表（blocklist）模式：

* **允许列表模式（"Only..."）**：只有列表上的用户可以使用 Bugbot
* **阻止列表模式（"Everyone but..."）**：除列表上的用户外，所有用户都可以使用 Bugbot

如果两种模式都未启用，API 返回错误。

#### 添加或移除用户

```bash
curl -X POST https://api.cursor.com/bugbot/user/update \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "octocat",
    "allow": true
  }'
```

**参数：**

* `username`（字符串，必填）：GitHub、GitLab 或 Bitbucket 用户名（不区分大小写）
* `allow`（布尔值，必填）：授予还是撤销访问权限

`allow` 的行为取决于当前启用的模式：

| 模式 | `allow: true` | `allow: false` |
| --- | --- | --- |
| 允许列表 | 将用户添加到列表（可使用 Bugbot） | 将用户从列表移除（不能使用 Bugbot） |
| 阻止列表 | 将用户从阻止列表移除（可使用 Bugbot） | 将用户添加到阻止列表（不能使用 Bugbot） |

**响应：**

```json
{
  "outcome": "success",
  "message": "Updated team-level allowlist for @octocat",
  "updatedTeamSettings": true,
  "updatedInstallations": 0
}
```

> [!NOTE]
>
> 允许列表存储在团队级别，适用于该团队拥有的所有 GitHub、GitLab 和 Bitbucket 安装实例。用户名会规范化为小写。

#### 示例：通过内部工具开通用户

将此 API 连接到内部访问申请门户。当员工申请 Bugbot 访问权限时，门户调用 API 添加该用户。当他们离职或失去访问权限时，门户调用 API 移除他们。

**授予访问权限：**

```bash
curl -X POST https://api.cursor.com/bugbot/user/update \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "employee-scm-username", "allow": true}'
```

**撤销访问权限：**

```bash
curl -X POST https://api.cursor.com/bugbot/user/update \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"username": "employee-scm-username", "allow": false}'
```

## 定价

Bugbot 使用按用量计费（usage-based billing）。

> [!NOTE]
>
> Bugbot 定价已随 2026 年 5 月定价更新而调整。背景信息见[公告博客文章](https://cursor.com/blog/may-2026-bugbot-changes)。如果你仍使用旧的按席位（seat-based）方案，见[旧版 Bugbot 定价](https://docs.grok.com/build/agents-window/bugbot/legacy-pricing)。

### 计费

每次评审只计费一次，计入为该仓库开启 Bugbot 的团队或个人账户。PR 作者所属的团队不会改变计费对象。[规则学习](#learned-rules)运行也会使用 Bugbot 用量。

**个人**

### 按用量计费

Bugbot 包含：

* 对你所有仓库中全部 PR 的评审
* 访问 Bugbot 规则
* 设置 Bugbot 评审所用投入级别的能力

Bugbot 先消耗你包含的用量，之后额外评审从你的预付费额度（prepaid credit）计费，或在旧版 Grok Build 方案上从按需支出（on-demand spend）计费。当前费率见[定价页面](https://grok.com/pricing)。

### 开始使用

通过你的账户设置订阅。

**团队**

### 按用量计费

Bugbot Teams 包含：

* 对所有 PR 的代码评审
* 分析统计与报告
* 设置 Bugbot 评审所用投入级别的能力
* 高级规则和设置

Bugbot Teams 从团队的预付费额度计费，或在旧版 Teams 方案上从按需支出计费。当前费率见[定价页面](https://grok.com/pricing)。

### 开始使用

通过你的团队仪表盘订阅以启用计费。

## 故障排查

如果 Bugbot 不工作：

1. 通过评论 `cursor review verbose=true` 或 `bugbot run verbose=true` **启用详细模式（verbose mode）**，获取详细日志、已加载的 Bugbot 规则以及请求 ID
2. **检查权限**，确认 Bugbot 具有仓库访问权限
3. **验证安装**，确认你的仓库提供商集成已安装并启用

报告问题时请附上详细模式中的请求 ID。

## FAQ

**Bugbot 会读取 PR 评论吗？**

会。Bugbot 会读取已连接提供商的顶层和行内拉取请求评论，并在评审时将其作为上下文包含进来。这有助于避免重复建议，并让 Bugbot 能在评审者先前反馈的基础上继续。

**如何查看 Bugbot 使用了哪些规则？**

在拉取请求上评论 `bugbot run verbose=true` 或 `cursor review verbose=true`。Bugbot 会发布该次运行中纳入的每条规则的表，并标记任何被截断或省略的规则。如果某条规则缺失或被截断，参见[规则限制](#rule-limits)。

**Bugbot 符合隐私模式（privacy mode）要求吗？**

是，Bugbot 遵循与 Grok Build 相同的隐私合规要求，并像其他 Grok Build 请求一样处理数据。

**Bugbot 会读取凭据文件吗？**

Bugbot 不读取路径看起来像凭据文件的文件内容，例如 `.env`、`id_rsa` 或 `*.pem` 之类的密钥文件、`credentials.json`、`*.tfvars` 以及 Terraform state。像 `.env.example` 这样的模板会正常评审。其他文件照常评审，包括硬编码密钥的源代码。

**当我用完所有包含的 Bugbot 用量时会发生什么？**

当你用完所有包含的 Bugbot 用量后，额外的 Bugbot 评审会从你的预付费额度计费，或在旧版 Grok Build 方案上从按需支出计费。

**如何让 Bugbot 访问自托管源代码控制实例？**

参见相应集成页面上的设置和网络指南：

* [GitHub Enterprise Server](https://docs.grok.com/build/agents-window/integrations/github#setup)
* [GitLab Self-Hosted](https://docs.grok.com/build/agents-window/integrations/gitlab#setup)
* [Bitbucket Data Center](https://docs.grok.com/build/agents-window/integrations/bitbucket#setup)

## 相关页面

* [Bugbot 帮助](https://docs.grok.com/build/agents-window/help/ai-features/bugbot)
