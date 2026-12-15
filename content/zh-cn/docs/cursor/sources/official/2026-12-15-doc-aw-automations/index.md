---
title: "自动化（Automations）"
linkTitle: "自动化 Automations"
date: 2026-12-15
originalTitle: "Automations"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/automations"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Automations 在后台运行 cloud agents，可按定时或 GitHub、GitLab、Slack、webhooks、Linear、Sentry、PagerDuty 等事件触发；可从 Agents Window、web app、`/automate` skill 或市场模板创建，并配置触发条件、prompt、可选工具（Send to Slack、Comment on Pull Request、MCP 等）和仓库（无仓库、单仓库或多仓库环境）。触发器包含 cron/预设定时、GitHub/GitLab/Bitbucket Cloud 的 PR 与 push 事件（fork 打开的 PR 会报错不支持，PR merged 例外）、Slack 公共频道消息/表情反应/频道创建、返回私有 HTTP 端点的 webhook，以及 Linear、Sentry、PagerDuty 事件。Webhook 用 `Authorization: Bearer` API key 鉴权，成功返回 200 和 `backgroundComposerId`，另有 400/401/403/422/503 等状态码；Memories 默认开启、跨运行读写命名条目，computer use 默认包含。团队可设 Run as（Me 或 Service account）和 Access（Private、Members can view、Members can edit），设为 Service account 的 automation 有独立 service account（如 `automation-<id>`）；删除 automation 不可恢复并吊销其 API key。

**保留理由**：系统记录各类触发器、webhook 请求格式与响应码和轮询方式、工具能力（PR、Slack、MCP、Memories、computer use）及 Run as 计费与权限模型。

---

自动化（Automations）

Grok Build 自动化（Automations）在后台运行[云 agent（cloud agents）](https://docs.grok.com/build/agents-window/cloud-agent)，可以按日程运行，也可以响应来自 GitHub、GitLab、Slack、webhooks、Linear 等的事件。

自动化可以用来执行诸如[审查最近的 PR 提交以发现 bug](https://cursor.com/marketplace/automations/find-bugs)、[对漏洞进行深度审查](https://cursor.com/marketplace/automations/find-vulnerabilities)、[在 Slack 中分诊 bug](https://cursor.com/marketplace/automations/fix-slack-bugs)，以及[按日程总结代码库的变更](https://cursor.com/marketplace/automations/daily-digest)等任务。

## 入门

在 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window) 中、[Web App 的 Automations 页面](https://cursor.com/automations)中、从本地 agent 会话使用 `/automate` skill，或从 [Grok Build Marketplace](https://cursor.com/marketplace/automations) 中的模板创建新的自动化。

`/automate` skill 让你用自然语言描述想要的工作流。Grok Build 会为你配置自动化的触发器、指令和工具。

无论通过哪种路径：

1. 选择触发器，例如每小时运行或打开 pull request 时运行。
2. 编写包含自动化指令的提示词。
3. 选择 agent 可以使用的可选工具，例如 Send to Slack、在 Pull Request 上评论，或来自 MCP 的工具。
4. 选择自动化需要仓库、多个仓库，还是完全不需要仓库。
5. 保存并激活自动化。

Automations 页面还包含三个托管 agent：

* [Bugbot](https://docs.grok.com/build/agents-window/bugbot) 审查 pull request 中的 bug 和代码质量问题。
* [安全审查（Security Review）](https://docs.grok.com/build/agents-window/security-review) 审查 pull request 中的漏洞，[漏洞修复（Vulnerability Remediation）](https://docs.grok.com/build/agents-window/vulnerability-remediation) 则扫描代码库并修补发现的问题。
* [PR 路由与审批（PR Routing & Approval）](https://docs.grok.com/build/agents-window/approval-agents) 将 pull request 路由给审查者，并可以批准低风险变更。

从 **From Grok Build（来自 Grok Build）** 下的卡片打开这些 agent。它们不会出现在 **Mine（我的）** 或 **Team（团队）** 自动化列表中。

## 计费

自动化会创建云 agent，并按云 agent 使用量计费。详情参见[云 agent 定价](https://docs.grok.com/build/agents-window/models-and-pricing#model-pricing)。

> [!NOTE]
>
> 因为自动化作为云 agent 运行，所以使用每个模型支持的最大上下文窗口。没有上下文窗口切换开关。

使用量如何计费取决于 [Share](#share) 中的 **Run as（运行身份）**：

* **Me（我）**：使用量计入你的账单。其他成员看到此选项为 **Creator（创建者）**。
* **Service account（服务账号）**：使用量计入团队的使用量池。自动化以自己专属的服务账号运行，因此不会使用任何成员的个人使用量。

个人账号始终向你自己计费。它们没有 Share 菜单。

## 触发器

触发器决定自动化何时运行。一个自动化可以有多个触发器，任意触发器触发时都会运行。

> [!NOTE]
>
> 对于某些触发器（例如 Slack 或 cron 日程），Grok Build 默认不使用仓库。如果你的自动化应当进行代码变更，请指定 agent 应在哪个或哪些仓库中工作。对于源代码管理触发器，必须指定一个或多个仓库。

### 定时触发器

定时触发器按周期性日程运行。可以从预设选项中选择，或输入 cron 表达式以精确控制。

定时触发器可能会延迟运行，但不会早于指定时间启动。

### 源代码管理触发器

源代码管理触发器响应来自你所连接的 Git 提供方：GitHub、GitLab 和 Bitbucket Cloud 的 pull request 和 push 事件。将自动化连接到一个仓库或多仓库环境。

每个已连接的提供方都支持核心 pull request 和 push 触发器：

* **草稿已打开（Draft opened）**——创建草稿 pull request 时。
* **Pull request 已打开（Pull request opened）**——创建非草稿 PR，或将草稿标记为可供审查时。
* **Pull request 已推送（Pull request pushed）**——向现有 PR 推送新提交时。
* **Pull request 已合并（Pull request merged）**——PR 被合并时。
* **推送到分支（Push to branch）**——在 pull request 之外向特定分支推送提交时。
* **添加评论（Comment added）**——有人在 pull request 上留下顶层评论时。

GitHub 支持的触发器最多。GitLab 和 Bitbucket 支持上述核心触发器，以及各自小节中列出的少量额外触发器。

#### GitHub 触发器

GitHub 是参考提供方，支持所有源代码管理触发器。除了核心触发器，它还增加：

* **Pull request 标签已变更（Pull request label changed）**——向 pull request 添加或从其中移除特定标签或任意标签时。
* **Issue 标签已变更（Issue label changed）**——向非 PR 的 issue 添加或移除标签时。
* **CI 已完成（CI completed）**——GitHub 检查在 pull request 或分支上完成时。
* **Issue 评论（Issue comment）**——在非 PR 的 issue 上发表评论时。
* **PR 审查评论（PR review comment）**——在 pull request diff 上留下行内评论时。
* **已提交 PR 审查（PR review submitted）**——提交审查并给出批准、请求更改或评论时。
* **审查线程已更新（Review thread updated）**——pull request 上的审查线程被标记为已解决或未解决时。
* **工作流运行已完成（Workflow run completed）**——由 `push` 事件启动的 GitHub Actions 工作流运行结束时。由 `pull_request`、`workflow_dispatch` 或 `schedule` 启动的运行不匹配；对 pull request 检查请使用 **CI 已完成**。**Workflow** 过滤器匹配工作流文件名，例如 `deploy.yml`。

[Grok Build Marketplace](https://cursor.com/marketplace/automations) 包含[分诊失败的 GitHub Actions](https://cursor.com/marketplace/automations/triage-github-workflow-failures)和[修复 pull request 审查评论](https://cursor.com/marketplace/automations/autofix-pr-review-comments)的模板。

#### GitLab 触发器

除了核心触发器，GitLab 还增加：

* **Pull request 标签已变更（Pull request label changed）**——向合并请求添加或移除标签时。
* **Pull request 已批准（Pull request approved）**——合并请求被批准时。

#### Bitbucket 触发器

Bitbucket 支持仅覆盖 Bitbucket Cloud（`bitbucket.org`）。不支持 Bitbucket Server 和 Data Center。除了核心触发器，它还增加：

* **Pull request 已批准（Pull request approved）**——pull request 被批准时。

Bitbucket Cloud 没有 pull request 标签或行内审查评论触发器。

> [!NOTE]
>
> Pull request 触发器不会在来自 fork 的 PR 上运行。这些运行会失败并报 "Fork pull requests not supported" 错误，因为该分支只存在于 fork 中，而用仓库的权限运行外部代码并不安全。例外是 **Pull request 已合并** 触发器，它们仍会运行，因为它们从合并提交开始。要绕过此问题，请将分支推送到仓库本身，并从那里打开 PR。

### Slack 触发器

Slack 触发器响应来自 [Grok Build Slack 集成](https://docs.grok.com/build/agents-window/integrations/slack)的事件。

> [!NOTE]
>
> 目前 Slack 触发器只能看到公开的 Slack 频道。

* **频道中新消息（New message in channel）**——有消息发送到已连接的 Slack 频道时。没有消息过滤器时，触发器只在顶层频道消息上触发。如果你也希望从线程回复触发运行，请添加关键词或正则表达式过滤器。
* **表情回应（Emoji reaction）**——有人用特定 emoji 回应 Slack 消息时。
* **频道已创建（Channel created）**——工作区中创建新的公开 Slack 频道时。

### Webhook 触发器

Webhook 触发器为自动化创建一个私有 HTTP 端点。向该端点发送 POST 请求即可启动一次运行。你可以用 webhook 将自动化连接到内部系统、CI 流水线、监控工具等。

保存自动化以获取其 webhook URL，然后点击 **Generate auth header（生成鉴权头）** 创建其 webhook API key。在 `Authorization: Bearer` 头中发送该密钥；**Copy auth header（复制鉴权头）** 复制整个头行，所以请将其粘贴覆盖 `Authorization: Bearer YOUR_WEBHOOK_API_KEY`，而不是粘贴在 `Bearer` 之后。请求体可以是任意 JSON。如果它是一个带有字符串 `context` 字段的对象，agent 会收到该文本连同自动化的提示词，其他字段则作为 webhook 载荷（payload）。

```bash
curl --request POST \
  --url https://api2.cursor.sh/automations/webhook/YOUR_AUTOMATION_ID \
  --header 'Authorization: Bearer YOUR_WEBHOOK_API_KEY' \
  --header 'Content-Type: application/json' \
  --data '{ "context": "Summarize incident INC-4821 for the on-call channel." }'
```

对于以团队服务账号身份运行的自动化，你可以发送具有 **Trigger automations**（`agent:*`）或 **Admin**（`admin:*`）权限的团队 API key，而不是 webhook API key。仅有 **Run Cloud Agents** 权限无法访问该 webhook。

当云 agent 启动时，`200` 响应的 `backgroundComposerId` 字段包含其 ID。其他响应：

* `400`：请求格式错误、密钥无法启动此自动化，或未启动云 agent。`error` 字段说明原因。
* `401`：密钥缺失、未知，或缺少此自动化所需的作用域。
* `403` 伴随 `team_ip_allowlist_violation`：调用方的 IP 地址不在团队的 IP 允许列表中。
* `503` 伴随 `team_ip_allowlist_unavailable`：无法检查 IP 允许列表。请重试请求。
* `422`：对于由 [Project（项目）](https://docs.grok.com/build/agents-window/agent/projects) 设置的自动化，`Idempotency-Key` 头已经与不同的请求体一起使用过。使用相同密钥和请求体重试会复用第一次运行。

要跟进该次运行，在 [Cloud Agents API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints) 中将 `backgroundComposerId` 用作 agent ID。轮询 [Get An Agent](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#get-an-agent) 获取其 `latestRunId`，再轮询 [Get A Run](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#get-a-run) 获取该次运行的状态和 `result`。服务账号自动化的 webhook API key 可以对其启动的 agent 发起这两个调用。若要[流式获取该 agent](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#stream-an-agent)或[列出其运行](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#list-runs)，请使用自动化所属团队的、具有 **Run Cloud Agents** 权限的[服务账号 API key](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)。对于以 **Me** 身份运行的自动化，请使用创建者的用户 API key 发起所有这些调用。

自动化可以在后续运行中继续使用同一个 agent，例如当它的 [Terraform 工作流](https://registry.terraform.io/providers/cursor/cursor/latest/docs)设置 `effort_level = "hard"` 时，因此一次 `FINISHED` 运行或一个 `IDLE` agent 并不意味着已经结束。API 中没有任何标记指出最后一次运行，因此请继续轮询 `latestRunId`。作为一种启发式做法，在最近一次运行结束后的 10 分钟内继续轮询，如果到那时还没有出现更新的运行就停止；之后仍可能启动更晚的运行。

### Linear 触发器

Linear 触发器响应来自 [Grok Build Linear 集成](https://docs.grok.com/build/agents-window/integrations/linear)的事件。

* **Issue 已创建（Issue created）**——创建新 issue 时。
* **状态已变更（Status changed）**——issue 的状态变更时。在 **to** 之后选择一个或多个状态，以仅在 issue 移入其中之一时运行，或保留 **Any status**。
* **周期结束（End of cycle）**——Linear 周期完成时。

### Sentry 触发器

Sentry 触发器在你的 Sentry 项目中发生错误和 issue 事件时运行。用它们来自动调查错误、确定根因并提出修复。有关现成的示例，参见[调查 Sentry issue](https://cursor.com/marketplace/automations/investigate-sentry-issues)市场模板。

* **Issue 已创建（Issue created）**——Sentry 中创建新 issue 时。
* **Issue 已更新（Issue updated）**——现有 issue 发生变化时，例如状态或指派更新。
* **任意 issue 事件（Any issue event）**——匹配所有 issue 事件类型。

### PagerDuty 触发器

PagerDuty 触发器在事故事件上运行，有助于自动分诊甚至解决事故。只有团队管理员才能连接或断开团队的 PagerDuty 集成。

* **事故已触发（Incident triggered）**——创建新事故时。
* **事故已确认（Incident acknowledged）**——事故被确认时。
* **事故已解决（Incident resolved）**——事故被解决时。
* **任意事故事件（Any incident event）**——匹配所有事故事件类型。

## 工具

Grok Build 自动化可以启用工具，以获得围绕 GitHub、Slack、记忆（memory）、MCP 等的更丰富能力。自动化还包含与其他云 agent 相同的基础工具集。详情参见[云 agent 能力](https://docs.grok.com/build/agents-window/cloud-agent/capabilities)。

当有人从 Web、Slack 或 GitHub 跟进（follow up）一次自动化运行时，agent 不会在该回复中使用 Send to Slack 或 Comment on pull request 等消息或评论工具。Grok Build 会将回复发送到跟进请求发起的那个地方。

### 创建 pull request

有仓库支持的自动化可以在按自动化提示词要求完成代码变更后打开 pull request。每个自动化默认启用此工具。

> [!NOTE]
>
> pull request 是针对源代码管理触发器所指定的仓库打开的。对于其他触发器，则使用环境指定的仓库。

### 在 pull request 上评论

在目标 pull request 上发布评论。支持顶层审查评论和行内代码评论。

> [!TIP]
>
> 如果启用批准功能，agent 还可以批准、请求更改和驳回审查。否则它只能发布评论。

### 请求审查者

在目标 pull request 上请求审查者。agent 可以使用 `git`、记忆和其他工具来识别领域专家。

### 发送到 Slack

向 Slack 频道发送消息。你可以指定某个频道，或让 agent 动态选择任何频道。

> [!NOTE]
>
> 当你允许任何频道时，Grok Build 还会包含 agent 发现可用公开频道所需的读取访问权限。

请注意，agent 会被授予对其可发送消息的公开频道的读取访问权限。

要让 agent 标记人员或用户组，请将 Slack 的提及 token 作为纯文本放入提示词，不要使用反引号：人员使用 `<@U123>`，用户组使用 `<!subteam^S123|@handle>`。用户组的 ID 以 `S` 开头。

### 读取 Slack 频道

授予 agent 只读访问权限，用于列出和读取公开 Slack 频道中的消息。

当 agent 在回复或打开 pull request 之前需要更多上下文时使用。

### MCP 服务器

连接一个 [MCP（Model Context Protocol）](https://docs.grok.com/build/agents-window/mcp) 服务器，以便 agent 可以使用外部工具和数据源。

> [!WARNING]
>
> 连接 MCP 服务器会让 agent 可以访问该服务器公开的每个工具。只连接你信任且具有自动化所需权限的服务器。

如果 MCP 服务器拒绝自动化的凭据，运行会在没有该服务器工具的情况下继续，其页面会显示一个 **MCP authentication failed** 事件。在 Enterprise 上，[OpenTelemetry 导出](https://docs.grok.com/build/agents-window/enterprise/opentelemetry-export/wire#cursorcloud_agentmcp_auth_error)还会将其作为 `cursor.cloud_agent.mcp_auth_error` 日志发送。

### 记忆（Memories）

记忆让 agent 可以为同一个自动化在多次运行之间读取和写入持久笔记。用它来构建能够记住并随时间改进的 agent。每条记忆存储为一条具名条目（默认是 `MEMORIES.md`），存在于 agent 工作文件系统之外。

记忆默认启用，但也可以禁用。可以在工具配置 UI 中查看和编辑记忆。

agent 可以在自动化运行期间删除过时的记忆文件。你也可以从工具配置 UI 删除记忆文件。

> [!NOTE]
>
> 记忆跨运行持久存在，如果你的自动化处理不受信任的输入，应谨慎使用。输入可能导致误导性或恶意的记忆，从而无意中影响未来的自动化运行。

### 计算机使用（Computer use）

计算机使用让由自动化启动的云 agent 能像开发者一样使用电脑。这意味着自动化可以操作浏览器、生成截图或录屏，或使用你的内部服务。每个自动化默认包含此功能。

为确保计算机使用有效，请确保已为自动化配置开发环境。然后，当你希望 agent 展示其工作时，可以在自动化指令中要求提供演示。例如，告诉 agent 在更改面向用户的流程后包含一段简短的屏幕录制。

## 自动化设置

### 模型

你可以选择云 agent 用于自动化的模型。

### 仓库

选择自动化需要无仓库、单个仓库，还是多仓库环境。

仓库设置控制每次运行的代码库上下文：

* **无仓库（No repository）**：agent 不克隆代码。用于仅需要 Slack、MCP、webhooks、Linear 或 PagerDuty 的工作流。它不能编辑代码或打开 pull request。
* **单仓库（Single repository）**：agent 在一个仓库和一个分支中工作。当自动化应在单个代码库中读取、审查或更改代码时使用。
* **多仓库环境（Multi-repo environment）**：agent 在环境中的多个仓库间工作。当任务跨越多个代码库时使用。

对于某些触发器（例如 Slack 或 cron 日程），Grok Build 默认不使用仓库。如果你的自动化应当进行代码变更，请指定 agent 应在哪个或哪些仓库中工作。

对于源代码管理触发器，必须指定一个或多个仓库。

#### 单仓库自动化

默认情况下，自动化针对一个仓库和一个分支运行。当 agent 应在单个代码库中读取、审查或更改代码时，这是合适的选择。

源代码管理触发器从 pull request 推断仓库。对于其他触发器，在自动化设置中选择仓库和分支。

#### 多仓库自动化

当自动化需要跨多个仓库工作时，使用多仓库环境。在配置环境时选择多个仓库，或从你的 [Cloud Agents dashboard](https://grok.com/dashboard/cloud-agents) 中选择一个现有的环境。

在 [Self-Hosted Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted#environments-on-self-hosted-machines) 上，自动化只使用环境中的仓库。使用 `--clone-git-repos` 启动的 any-repo 池 worker 会检出所有仓库。其他 worker 使用它们已有的检出。

当团队管理员关闭 **Allow Personal Machines** 时，自动化运行不能使用以个人登录注册的 worker，例如 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) worker。要在你自己的基础设施上运行自动化，请使用以服务账号注册的[池（pool）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool) worker。在[受限池（restricted pool）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#pool-access)上，Grok Build 会按自动化的 [Run as](#run-as) 身份检查其运行。该人员或服务账号必须在池的列表中。

## 共享（Share）

团队账号在自动化详情页顶部的 **Share** 中设置可见性和身份。个人账号没有此菜单。

### Run as（运行身份）

* **Me（我）**：自动化以你的凭据运行。使用量向你计费。其他成员看到此选项为 **Creator（创建者）**。
* **Service account（服务账号）**：自动化以自己专属的服务账号运行。使用量计入团队的使用量池。只有团队管理员才能选择此项。

### Access（访问权限）

* **Private（私有）**：其他团队成员看不到该自动化。只有你能管理它。团队管理员可以查看并禁用它。
* **Members can view（成员可查看）**：团队成员可以查看该自动化。当它以你的身份运行时由你管理。当它以服务账号身份运行时由团队管理员管理。无论哪种情况，管理员都可以开启或关闭它，或将其删除。
* **Members can edit（成员可编辑）**：团队成员可以查看和编辑该自动化。

菜单还包含 **Copy link（复制链接）**。

将 **Run as** 更改为 **Service account** 会改变自动化使用的身份。它停止使用你的凭据，开始使用专用于该自动化的服务账号。如果自动化使用 webhook 触发器，请在更改后[生成新的 webhook API key](#webhook-triggers)。如果它使用依赖个人 OAuth 凭据的 MCP 或其他集成，请确保这些已为团队的服务账号配置好。只有团队管理员才能将自动化切换为服务账号。他们可以将某个自动化切换为 **Members can view** 或 **Members can edit**。对于 **Private** 自动化，只有创建者可以更改 **Share**，因此创建者要先选择 **Members can view** 或 **Members can edit**。一旦它以服务账号身份运行，团队管理员就可以编辑它。

### 自动化的服务账号

每个设置为 **Run as: Service account** 的自动化都会获得自己的服务账号。Grok Build 在自动化首次保存该设置时创建它，无论通过自动化编辑器、API 还是 Terraform provider 保存。

[Grok Build Terraform provider](https://registry.terraform.io/providers/cursor/cursor/latest/docs) 将自动化作为 `cursor_platform_workflow` 资源管理。使用团队服务账号的 API key（provider 的 `token`，或环境变量 `CURSOR_TOKEN`）进行认证，并保持 `team_id` 未设置。工作流的 `scope` 设置其 Share 选项：`team` 以服务账号身份运行并由团队管理员管理，`team_editable` 以服务账号身份运行且成员可以编辑，`team_visible` 以其所有者身份运行且成员可以查看。

在 Enterprise 团队中，这些账号列在 Dashboard → Settings → API Keys → Service Accounts 中，名称形如 `automation-<id>`。名称中的 ID 和服务账号 ID（`sa_...`）都不是自动化的 ID。

一些较早的自动化共享一个名为 `automations` 的团队服务账号。它们会在下次保存时移到各自的服务账号。

以服务账号身份运行的自动化，如果该服务账号被归档或删除，就会停止运行。只有在确定没有自动化仍在使用某个 `automation-` 服务账号后，才归档它。

## 删除与审计

删除自动化是永久性的。Grok Build 会移除该自动化并吊销其自动化 API key，且无法恢复。

在 Enterprise 上，团队的[审计日志](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs)会记录与团队共享的自动化何时被创建、编辑、开启或关闭、删除。私有自动化不会被记录。

## 身份

当自动化对外部服务执行操作时，它使用以下身份：

* GitHub 评论、审查批准和审查者请求以 `cursor` 身份运行。
* 以你的身份运行的自动化，用你的 GitHub 账号打开 pull request。
* 以服务账号身份运行的自动化，以 `cursor` 身份打开 pull request。
* Slack 消息以 Build bot 身份发送。

## 编写提示词

提示词定义 agent 应该做什么。编写方式与你为云 agent 运行编写指令的方式相同。

提示：

* 具体说明 agent 应检查、更改或产出什么。
* 引用你启用的操作——你可以 @ 提及工具，或以非正式方式提及它们的名称。
* 包含在不同情况下该怎么做的决策规则。
* 为 agent 何时应打开 pull request、发表评论或什么都不做设定质量门槛。
* 描述你想要的输出格式。

## 相关

* [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)
* [云 agent 概览](https://docs.grok.com/build/agents-window/cloud-agent)
* [云 agent 设置](https://docs.grok.com/build/agents-window/cloud-agent/setup)
* [云 agent 定价](https://docs.grok.com/build/agents-window/models-and-pricing#model-pricing)
* [Skills](https://docs.grok.com/build/agents-window/skills)
* [GitHub 集成](https://docs.grok.com/build/agents-window/integrations/github)
* [GitLab 集成](https://docs.grok.com/build/agents-window/integrations/gitlab)
* [Slack 集成](https://docs.grok.com/build/agents-window/integrations/slack)
* [Microsoft Teams 集成](https://docs.grok.com/build/agents-window/integrations/microsoft-teams)
* [Linear 集成](https://docs.grok.com/build/agents-window/integrations/linear)
* [Automations 帮助](https://docs.grok.com/build/agents-window/help/ai-features/automations)
