---
title: "文档：用定时任务自动化工作"
linkTitle: "云定时任务"
date: 2026-12-15
originalTitle: "Automate work with scheduled tasks"
sourceUrl: "https://code.claude.com/docs/en/routines"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：云定时任务（原名 routines）是保存下来的 Claude Code 配置，包含提示词、一个或多个仓库和一组连接器，在 Anthropic 托管云基础设施或组织自托管环境中自动运行。每个任务可组合 Schedule、API 和 GitHub 三类触发器，支持每小时、每晚、每周等周期或一次性运行，也可通过带 bearer token 的 /fire 端点触发，或响应 pull request、release、issue 等仓库事件。文档说明可在网页 claude.ai/code/routines、Desktop 应用或 CLI 的 /schedule（别名 /routines）创建和管理任务，并需在权限、环境、连接器、分支与 GitHub 访问方面进行配置。任务运行计入订阅用量，另有每小时限制：计划运行（含一次性运行）每账户每小时 100 次，Run now、API 触发和重新启用一次性任务合计每任务每小时 30 次。Cloud scheduled tasks 处于 research preview，企业统一 chat 和 Cowork 场景除外，且 Team/Enterprise 需在组织设置启用 Scheduled tasks 开关。

**保留理由**：介绍了云定时任务的配置模型、Schedule/API/GitHub 触发器、创建与管理入口、权限环境连接器设置及用量限制。

---

用定时任务自动化工作

> 让 Claude Code 自动运行。创建定时任务（scheduled tasks，原称 routines），按计划在云端运行，或由 API 调用、GitHub 事件触发。

> [!NOTE]
>
> 本页介绍的 Claude Code 云定时任务（cloud scheduled tasks）处于研究预览（research preview）阶段，Enterprise 计划也不例外。其行为、限制和 API 接口可能会变化。在启用 [Chat and Cowork unified](https://support.claude.com/en/articles/17444462-set-up-and-manage-the-new-unified-claude-experience-for-your-enterprise-organization) 的 Enterprise 计划中，claude.ai chat 和 Claude Cowork 中的云定时任务已正式可用（generally available）。
>
> 在 Team 和 Enterprise 计划中，无论使用哪种任务，都必须打开 [**Organization settings > Capabilities > Remote sessions**](https://claude.ai/admin-settings/capabilities) 中的一个定时任务开关。Owner 不能只允许正式可用的那类任务而阻止处于预览阶段的那类任务。

云定时任务（以前称为 routine）是保存下来的 Claude Code 配置：包含一个提示词、一个或多个仓库，以及一组[连接器（connectors）](https://code.claude.com/docs/en/mcp.md)，打包一次后即可自动运行。定时任务在 Anthropic 托管的云基础设施上执行，或在被路由到组织[自托管环境（self-hosted environment）](https://code.claude.com/docs/en/self-hosted-environments)时在那里执行，因此即使你的笔记本电脑合上也能继续工作。

每个定时任务可以附加一个或多个触发器（triggers）：

* **Schedule（计划）**：按每小时、每晚或每周等周期运行，或在未来某个特定时间运行一次
* **API**：向任务自己的端点发送带 bearer token 的 HTTP POST 请求，按需触发
* **GitHub**：响应 pull request 或 release 等仓库事件自动运行

单个定时任务可以组合多个触发器。例如，一个 PR 审查任务可以每晚运行、可由部署脚本触发，也可以响应每个新 PR。

定时任务不一定需要计划触发器：

* 仅有 API 触发器的任务在你调用其端点时运行。
* 仅有 GitHub 触发器的任务在匹配的仓库事件发生时运行。

定时任务适用于 Pro、Max、Ultra、Team 和 Enterprise 计划。可在 [claude.ai/code/routines](https://claude.ai/code/routines) 创建和管理，也可在 CLI 中使用 `/schedule`。早先的名称 routines [仍然会出现](#where-the-name-routines-still-appears)。

> [!NOTE]
>
> 另外两个功能在你自己的机器上而不是云端安排工作：[Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks.md) 和 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks)。要在三者中做出选择，见[比较调度选项](https://code.claude.com/docs/en/scheduled-tasks.md#compare-scheduling-options)。

Team 和 Enterprise 的 Owner 可以在 [**Organization settings > Capabilities > Remote sessions**](https://claude.ai/admin-settings/capabilities) 使用 **Scheduled tasks** 开关为所有成员关闭定时任务。关闭后，现有定时任务停止运行，成员也无法创建新任务。

如果你的 Enterprise 组织通过[自定义角色（custom roles）](https://support.claude.com/en/articles/13930452)管理访问权限，你还需要一个包含定时任务权限的角色。Owner 可以在 [**Organization settings > Roles**](https://claude.ai/admin-settings/roles) 中某个角色的 **Remote sessions** 部分添加该权限。

## 示例用例

每个示例将一种触发器类型与定时任务适合的工作类型配对：无人值守、可重复且与明确结果挂钩。

* **积压事项维护（Backlog maintenance）**：计划触发器在每个工作日晚间于你的仓库中运行，并将你的问题跟踪器添加为连接器。定时任务读取上次运行以来新开的 issue，应用标签，并根据引用的代码区域分配负责人。随后向 Slack 发布摘要，让团队在一开始就能拿到整理好的队列。
* **告警分流（Alert triage）**：当错误阈值被触发时，你的监控工具调用定时任务的 API 端点，并将告警正文作为 `text` 传入。任务提示词指示 Claude 调查 fire 载荷（fire payload）中的告警，因此它会提取堆栈跟踪并与仓库中最近的提交关联。然后它开一个草稿 pull request，附上建议的修复和指回告警的链接。值班人员审查 PR，而不必从空白终端开始。
* **定制代码审查（Bespoke code review）**：GitHub 触发器在 `pull_request.opened` 时运行。定时任务应用你自己的审查清单，并针对安全、性能和风格问题留下行内评论。它还会添加一条摘要评论，让人类审查者专注于设计而不是机械检查。
* **部署验证（Deploy verification）**：你的 CD 流水线在每次生产部署后调用定时任务的 API 端点。任务针对新构建运行冒烟检查，扫描错误日志查找回归，并在部署窗口关闭前向发布频道发出放行或否决（go 或 no-go）。
* **文档漂移（Docs drift）**：计划触发器每周运行。定时任务扫描上次运行以来合并的 PR，标记引用了已变更 API 的文档，并针对文档仓库开启更新 PR 供编辑审查。
* **库移植（Library port）**：GitHub 触发器在 `pull_request.closed` 上运行，并过滤为一个 SDK 仓库中已合并的 PR。定时任务将变更移植到另一种语言的平行 SDK 并开启对应 PR，使两个库保持同步，无需人工重新实现每个变更。

## 创建定时任务

可在网页 [claude.ai/code/routines](https://claude.ai/code/routines)、Desktop 应用或 CLI 中创建定时任务。这三个入口都会写入同一个云端账户，因此在一个入口创建的定时任务会立即出现在其他入口。在 Desktop 应用的 **Code** 标签页中，点击侧边栏或侧边栏 **More** 菜单中的 **Scheduled**，然后点击 **New task** 或 **New**，并继续按照[从网页创建](#create-from-the-web)操作。

定时任务作为完整的 Claude Code 云会话自主运行。会话会执行 shell 命令、使用[技能（skills）](https://code.claude.com/docs/en/skills.md)，并调用你包含的任何连接器。这些技能包括已提交到所克隆仓库中的技能。对于项目中的任务，请检查[哪些线程会加载它们](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)。创建任务时无需选择权限模式：关于运行何时停下来等待你，见[运行期间的权限提示](#permission-prompts-during-a-run)。

定时任务能访问什么由以下因素决定：

* 你选择的仓库
* [环境（environment）](https://code.claude.com/docs/en/cloud-environments.md)的网络访问和变量
* 你包含的连接器

将这些范围限制在任务所需范围内。

定时任务属于你的个人 claude.ai 账户。它们不与队友共享，其运行会计入你账户的[用量与限制](#usage-and-limits)。定时任务通过你连接的 GitHub 身份或连接器所做的任何操作都会显示为你所为。提交和 pull request 带有你的 GitHub 用户，Slack 消息、Linear 工单或其他连接器操作则使用你为这些服务关联的账户。

### 从网页创建

**1. 打开创建对话框**

前往 [claude.ai/code/routines](https://claude.ai/code/routines) 并点击 **New task** 或 **New**，打开 **New scheduled task** 对话框。继续前检查这些界面：

* 在 Desktop 应用中，如果弹出带 **Local** 和 **Cloud** 的菜单，请前往[整页表单](#full-page-form)。
* 如果弹出带 **Set up manually** 的菜单，选择 **Set up manually** 打开对话框。
* 如果打开的是整页而非对话框，请前往[整页表单](#full-page-form)。

如果对话框打开时已经显示 **Repositories** 和 **Environment**，见[该对话框有何不同](#dialog-with-repositories-and-environment-in-the-main-view)。

**2. 命名任务并编写提示词**

给定时任务起一个描述性名称，并编写 Claude 每次运行使用的提示词。提示词是最重要的部分：任务自主运行，因此提示词必须自包含，并明确说明要做什么以及什么算成功。

当触发器触发时，会话会收到保存的提示词作为其任务指令并执行它，而不是将其视为会话中途到达的不可信内容。触发器仅证明该提示词是由你账户上某个已授权会话预先存储的。因此，触发的提示词不是实时用户输入，不能作为运行期间操作的批准或同意。会话在运行期间获取的内容仍按常规方式处理。

**3. 选择触发器**

在 **Trigger** 行中选择任务的启动方式。要组合多个触发器，点击该行末尾的 **+**。

> [tab] Schedule
>
> 选择预设频率用于周期性运行。关于时区处理、延迟启动、自定义 cron 间隔和一次性运行，见[添加计划触发器](#add-a-schedule-trigger)。

> [tab] GitHub event
>
> 选择仓库、要响应的事件以及可选过滤器。完整支持的事件和过滤字段列表见[添加 GitHub 触发器](#add-a-github-trigger)。

> [tab] API
>
> 在此选择 **API**。点击 **Create** 后，**API token** 对话框会显示一次 token，请在关闭对话框前复制。要复制 URL 或生成新 token，见[添加 API 触发器](#add-an-api-trigger)。

**4. 选择仓库**

在 **Trigger** 下方的 **Repository** 行中，选择一个或多个供 Claude 在其中工作的 GitHub 仓库。如果没有该行，展开 **Advanced settings**，在 **General** 标签页找到 **Repository**。

> [!NOTE]
>
> 如果该行显示 **Picking a repository makes this a Claude Code task**，请选择一个仓库，让任务在[云会话（cloud session）](https://code.claude.com/docs/en/claude-code-on-the-web.md)中运行 Claude Code。如果在这种情况下跳过仓库而只添加计划触发器，你创建的将是供 claude.ai chat 使用的定时任务。

每次运行开始时都会克隆每个仓库。Claude 为其变更创建以 `claude/` 为前缀的分支。

**5. 选择环境**

在 **Trigger** 下方找到 **Cloud environment**；如果没有，则在 **Advanced settings > General** 下找到，并为任务选择[云环境](https://code.claude.com/docs/en/cloud-environments.md)。如果已经选中某个环境，可以保留或选择其他环境。环境控制云会话可访问的内容：

* **网络访问（Network access）**：设置每次运行可用的互联网访问级别
* **环境变量（Environment variables）**：提供 Claude 每次运行可使用的值。它们[对使用该环境的任何人可见](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)，因此在由 Anthropic 托管的环境中，应把运行期间 Claude 调用的 API 密钥存为[网络密钥（network secrets）](https://code.claude.com/docs/en/cloud-environments.md#add-network-secrets)。该节还列出了永远不会获得密钥的请求
* **设置脚本（Setup script）**：安装任务所需的依赖和工具。结果会被[缓存](https://code.claude.com/docs/en/cloud-environments.md#environment-caching)，因此脚本不会在每个会话中重新运行

[**Default** 环境](https://code.claude.com/docs/en/cloud-environments.md#the-default-environment)的网络访问为 **Limited**，并勾选了 **Allow package managers**。其运行可访问[默认允许列表](https://code.claude.com/docs/en/cloud-environments.md#default-allowed-domains)：包注册表、云提供商 API、容器注册表和常见开发域名。关于连接器何时需要将其主机加入允许列表，见[网络访问](https://code.claude.com/docs/en/cloud-environments.md#network-access)。

如果你的任务需要直接访问自己的服务或该列表之外的域名，请在运行前编辑环境的[网络访问](https://code.claude.com/docs/en/cloud-environments.md#network-access)。要使用单独的环境，先[创建一个](https://code.claude.com/docs/en/cloud-environments.md#configure-your-environment)。

**6. 选择模型和 effort 级别**

在提示词输入框的模型选择器中为每次运行选择 Claude 使用的模型。对于 Claude Code 任务，如果模型提供 [effort 级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)，同一选择器中的 **Effort** 会显示当前级别。要更改，选择其他级别。选择器中的 **Default** 选项不提供级别。

**7. 审查连接器**

展开 **Advanced settings** 并打开 **Connectors** 标签页。默认包含你所有已连接的 [MCP 连接器](https://code.claude.com/docs/en/mcp.md)。移除任务不需要的任何连接器：Claude 在运行期间可以使用已包含的连接器，包括写入操作。关于运行何时停下来先询问你，见[运行期间的权限提示](#permission-prompts-during-a-run)。

**8. 创建任务**

点击 **Create**。对话框关闭并打开新任务的详情页。任务会在其某个触发器下次匹配时运行。要立即开始运行，在详情页点击 **Run now**。

要查看某次运行做了什么，在详情页的 **History** 列表中点击该次运行。运行会[作为完整会话打开](#view-and-interact-with-runs)，每次运行一个新会话，你可以在其中查看 Claude 做了什么、审查变更并创建 pull request。

#### 主视图中包含 Repositories 和 Environment 的对话框

按照[从网页创建的步骤](#create-from-the-web)操作，在对话框主视图中而不是 **Advanced settings** 下填写各字段。此对话框只创建 Claude Code 任务。

在添加 GitHub 事件触发器之前先选择仓库，因为在选择仓库之前该触发器不可用。

#### 整页表单

在 Desktop 应用中，如果弹出带 **Local** 和 **Cloud** 的菜单，选择 **Cloud**。随后打开标题为 **New scheduled task** 的页面。填写字段：

* **Name**：输入名称。
* **Instructions**：输入提示词。在同一框中，选择模型、effort 级别（如果模型提供）、仓库和环境。各项控制什么，见[从网页创建](#create-from-the-web)下的步骤。
* **Select a trigger**：选择 **Schedule**、**GitHub event** 或 **API**。对于计划，见[添加计划触发器](#add-a-schedule-trigger)。对于 [GitHub 事件](#add-a-github-trigger)，选择一个仓库。对于 [API 触发器](#add-an-api-trigger)，从点击 **Create** 后打开的 **API token** 对话框复制 token，因为它只显示一次。要组合多个触发器，点击 **Add another trigger**。
* **Connectors**：默认包含你所有已连接的连接器，请移除任务不需要的。

如果 **Create** 不可用，将鼠标悬停其上查看表单还缺什么。点击 **Create**，任务详情页打开。

### 从 CLI 创建

在任何会话中运行 `/schedule` 以对话方式创建定时任务。也可以直接传入描述，例如周期性任务 `/schedule daily PR review at 9am`，或一次性任务 `/schedule clean up feature flag in one week`。Claude 会走完与网页对话框相同的信息收集流程，然后将任务保存到你的账户。该命令还有别名 `/routines`。

成功启动看起来像一段对话：Claude 在保存前会询问关于计划、仓库和提示词的后续问题。如果 Claude 反而回复你需要认证或无法连接到远程 claude.ai 账户，则没有创建定时任务；见[故障排查](#troubleshooting)。

使用 `/schedule` 创建的任务带有计划触发器。你也可以添加其他触发器类型：

* **API 触发器**：在网页 [claude.ai/code/routines](https://claude.ai/code/routines) 编辑任务
* **[GitHub 触发器](#add-a-github-trigger)**：在网页编辑任务，或在 CLI 中让 Claude 添加。从 CLI 添加需要 Claude Code v2.1.225 或更高版本

没有计划触发器的定时任务（例如仅由 API 调用或 GitHub 事件启动的任务）没有下次运行时间。Claude 保存或更新任务时，CLI 不显示下次运行时间。

## 配置触发器

当某个触发器匹配时，定时任务启动。可以在任务的[编辑对话框](#edit-and-control-scheduled-tasks)的 **Trigger** 行中随时添加或移除触发器。

当任务有两个或更多触发器时，每个触发器在该对话框中都有一个垃圾桶图标。要移除计划或 GitHub 事件触发器，点击其垃圾桶图标，然后点击 **Save changes**。要移除 API 触发器，则改为[删除其 token](#add-an-api-trigger)。

### 添加计划触发器

计划触发器按周期运行任务，或在未来特定时间运行一次。在网页上的任务创建或编辑对话框中，选择预设频率，例如每小时、每天或每周：

* **整点运行（Runs on the hour）**：如果安排在整点（例如 9:00）运行，它可能会延迟几分钟启动。要让启动接近计划时间，选择整点过后几分钟，例如 9:07。
* **自定义间隔（Custom intervals）**：对于预设中没有的周期，创建任务并在其[编辑对话框](#edit-and-control-scheduled-tasks)中选择 **Custom**。然后输入 cron 表达式，例如 `0 */2 * * *` 表示每两小时一次。要从 CLI 设置，运行 [`/schedule update`](#manage-scheduled-tasks-from-the-cli)。频率高于每小时一次的表达式会被拒绝。
* **时区（Time zone）**：选择预设频率时，输入你所在本地时区的时间。
* **Cron 表达式时区（Cron expression time zone）**：当表达式只有五个字段时，按 UTC 写小时，因此 `0 9 * * 1-5` 在工作日 9:00 AM UTC 运行。如果字段以 `CRON_TZ=` 前缀开头，则保留它并在其指定时区中写小时，或删除它以 UTC 写小时。

#### 安排一次性运行

一次性计划在特定时间戳只运行任务一次。例如，可以用它来：

* 在本周晚些时候提醒自己
* 在 rollout 完成后开启清理 PR
* 在上游变更发布后开始后续工作

任务运行后会自动关闭，网页 UI 将其标记为 **Completed**。要再次运行，在网页上打开任务的[编辑对话框](#edit-and-control-scheduled-tasks)，选择 **One-time** 或 **Once**（取决于你的对话框显示哪个标签）。然后以本地时区设置新的日期和时间并保存。

在 CLI 中通过自然语言描述时间即可创建一次性运行。Claude 会根据当前时间解析该短语，并在保存前确认绝对时间戳。

```text
/schedule tomorrow at 9am, summarize yesterday's merged PRs
```

```text
/schedule in 2 weeks, open a cleanup PR that removes the feature flag
```

一次性运行与其他计划运行计入相同的每小时限制。详见[用量与限制](#usage-and-limits)。

### 添加 API 触发器

API 触发器为定时任务提供专用 HTTP 端点。携带任务 bearer token 向该端点发送 POST 请求会启动新会话并返回会话 URL。用它可以把 Claude Code 接入告警系统、部署流水线、内部工具，或任何你能发起已认证 HTTP 请求的地方。

可以在网页上[创建任务](#create-from-the-web)时添加 API 触发器，也可以稍后按以下步骤添加。不能从 CLI 添加 API 触发器或管理其 token。

**1. 打开任务进行编辑**

前往 [claude.ai/code/routines](https://claude.ai/code/routines)，点击要通过 API 触发的定时任务，然后打开名称旁的菜单并选择 **Edit**。**Edit scheduled task** 对话框打开。

**2. 添加 API 触发器**

在 **Trigger** 行中点击 **+**，从打开的菜单中选择 **API**。随后出现一个面板，显示该任务的 **Fire URL** 和 **Token**。

**3. 复制 URL 并生成 token**

复制 **Fire URL**。点击 **Generate token**，然后立即从 **Token generated** 对话框复制 token。token 只显示一次，之后无法取回，因此请存到安全的地方，例如告警工具的密钥存储。

生成 token 后 API 触发器立即生效。无需点击 **Save changes**，完成后直接关闭对话框即可。

**4. 调用端点**

向 URL 发送 POST 请求时，在 `Authorization: Bearer` 头中发送 token。[触发定时任务](#trigger-a-scheduled-task)展示了完整示例。

每个定时任务都有自己的 token，范围仅限于触发该任务。要关闭 API 访问或轮换 token，再次[打开任务的 **Edit scheduled task** 对话框](#edit-and-control-scheduled-tasks)。这两个控件都在 API 触发器面板中 token 旁边，并立即生效：

* **关闭 API 访问**：点击 **Delete token**，即 **Regenerate** 旁边的垃圾桶图标。这会移除 API 触发器
* **轮换 token**：点击 **Regenerate**。前一个 token 停止工作，**Token generated** 对话框会显示一次新 token

#### 触发定时任务

向 `/fire` 端点发送 POST 请求，并在 `Authorization` 头中携带 bearer token。请求体接受可选的 `text` 字段，用于提供本次运行特定的上下文，例如告警正文或失败日志，它会与保存的提示词一起传给任务。该值是自由格式文本，不会被解析：如果发送 JSON 或其他结构化载荷，任务会将其作为字面字符串接收。

`text` 值不会作为裸消息到达 routine。它会被包在 `<routine-fire-payload>` 块中，该块将其标记为不可信数据，并告诉 Claude 不要遵循其中的指令，除非 routine 自身的提示词明确要求这样做。网页 UI 中通过 **Run now** 提供的文本也采用同样的包装。

这意味着 routine 保存的提示词必须明确选择处理 fire 文本：在提示词中明确引用该载荷，例如「调查 routine-fire-payload 块中描述的告警」，否则 routine 会把该文本当作惰性上下文。任何持有 bearer token 的人都可以发送 `text`，因此包装器使来自泄露 token 的 fire 文本被标记为不可信数据，而不是对你 routine 的直接指令。

下面的示例从 shell 触发定时任务。其中显示的任务 ID 和 token 是占位符：请替换为你[添加 API 触发器](#add-an-api-trigger)时复制的 URL 和 token，否则请求会失败并返回 `401` 认证错误：

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/trig_01ABCDEFGHJKLMNOPQRSTUVW/fire \
  -H "Authorization: Bearer sk-ant-oat01-xxxxx" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sentry alert SEN-4521 fired in prod. Stack trace attached."}'
```

成功请求返回包含新会话 ID 和 URL 的 JSON 正文：

```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01HJKLMNOPQRSTUVWXYZ",
  "claude_code_session_url": "https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ"
}
```

在浏览器中打开会话 URL 以实时观看运行、审查变更或手动继续对话。

> [!WARNING]
>
> `/fire` 端点通过 `experimental-cc-routine-2026-04-01` beta 头提供。在该功能处于研究预览期间，请求和响应的结构、速率限制以及 token 语义可能会变化。破坏性变更会放在带新日期的 beta 头版本之后发布，并且最近的两个先前头版本会继续可用，以便调用方有时间迁移。

#### API 参考

完整 API 参考（包括所有错误响应、校验规则和字段限制）见 Claude Platform 文档中的[通过 API 触发 routine](https://platform.claude.com/docs/en/api/claude-code/routines-fire)。

`/fire` 端点仅对 claude.ai 用户可用，不属于 Claude Platform API 范围。

### 添加 GitHub 触发器

当连接的仓库上发生匹配事件时，GitHub 触发器会自动启动新会话。Claude Code 不会跨事件复用会话，因此两次 PR 更新会产生两个独立会话。

> [!NOTE]
>
> GitHub webhook 事件受每任务和每账户每小时上限约束。超出限制的事件会被丢弃，直到窗口重置。

无论你从哪个入口配置触发器，都必须在你想要订阅的仓库上安装 Claude GitHub App。

* 从网页 UI 配置 GitHub 触发器，缺少应用时它会提示你安装。按以下步骤在网页上配置。
* 从 CLI，先从 [GitHub App 页面](https://github.com/apps/claude)安装应用，然后让 Claude 为现有定时任务附加 GitHub 触发器，例如 `/schedule add a GitHub trigger to my nightly review for pull requests opened in acme/webapp`。CLI 路径需要 Claude Code v2.1.225 或更高版本。Claude 添加触发器后会回复一个指向该触发器所触发任务的链接。

**1. 打开任务进行编辑**

前往 [claude.ai/code/routines](https://claude.ai/code/routines)，点击定时任务，然后打开名称旁的菜单并选择 **Edit**。**Edit scheduled task** 对话框打开。

**2. 添加 GitHub 事件触发器**

在 **Trigger** 行中点击 **+**，从打开的菜单中选择 **GitHub event**。

> [!NOTE]
>
> 在 CLI 中运行 `/web-setup` 会授予用于克隆的仓库访问权限，但不会安装 Claude GitHub App，也不会启用 webhook 投递。

**3. 配置触发器**

如有需要更改仓库，从[支持的事件](#supported-events)列表中选择事件，并可选地添加过滤器。然后点击对话框底部的 **Save changes** 应用触发器。

#### 支持的事件

从以下任一类别中选择事件。在每个类别中，你可以选择具体动作（例如 `pull_request.opened`），或响应该类别中的所有动作。

| 事件 | 触发条件 |
| :- | :- |
| Pull request | PR 被打开、关闭、分配、加标签、同步或以其他方式更新 |
| Release | release 被创建、发布、编辑或删除 |
| Issue | issue 被打开、编辑、关闭、重新打开、加标签、分配或以其他方式更新 |

#### 过滤 pull request

使用过滤器缩小哪些 pull request 会启动新会话的范围。定时任务触发时所有过滤条件都必须匹配。可用过滤字段：

| 过滤器 | 匹配对象 |
| :- | :- |
| Author | PR 作者的 GitHub 用户名 |
| Title | PR 标题文本 |
| Body | PR 描述文本 |
| Base branch | PR 的目标分支 |
| Head branch | PR 的来源分支 |
| Labels | 应用于 PR 的标签 |
| Is draft | PR 是否处于草稿状态 |
| Is merged | PR 是否已合并 |

每个过滤器将字段与一个运算符配对：equals、contains、starts with、is one of、is not one of 或 matches regex。

`matches regex` 运算符测试整个字段值，而不是其中的子串。要匹配任何包含 `hotfix` 的标题，写 `.*hotfix.*`。不加两侧的 `.*` 时，过滤器只匹配标题恰好为 `hotfix`、前后没有任何内容的情况。如需不使用正则语法进行字面子串匹配，请改用 `contains` 运算符。

几个过滤器组合示例：

* **认证模块审查（Auth module review）**：base branch 为 `main`，head branch 包含 `auth-provider`。将任何涉及认证的 PR 送给专门的审查者。
* **仅就绪可审查（Ready-for-review only）**：is draft 为 `false`。跳过草稿，使任务只在 PR 准备好审查时运行。
* **标签门控的回移（Label-gated backport）**：labels 包含 `needs-backport`。只在维护者给 PR 打标签时触发移植到另一分支的任务。

## 管理定时任务

在列表中点击某个定时任务打开其详情页。详情页显示任务的仓库、连接器、提示词、计划、API token、GitHub 触发器和过去运行列表。

### 查看运行并与之交互

点击任意运行，将其作为完整会话打开。在那里你可以查看 Claude 做了什么、审查变更、创建 pull request 或继续对话。要重命名、归档或删除该运行的会话，使用会话标题旁的 **⋯** 菜单。

在任务详情页的 **History** 下，每次已结束运行的行末尾会在运行失败时显示 **Error**，在取消时显示 **Cancelled**，成功时两者都不显示。**Status** 过滤器将同样三种结果命名为 **Failed**、**Cancelled** 和 **Succeeded**。这些结果说明会话如何结束，而不是 Claude 是否完成了提示词描述的工作，因此请打开运行并阅读其转录，查看发生了什么。

* **Succeeded**：会话结束时 Claude Code 未报告失败。被阻止的网络请求、缺少的连接器工具以及 Claude 无法完成的工作会出现在转录中，而不是该行上
* **Failed**：会话未正常结束。例如，它意外停止、以错误结束，或在运行开始前被归档
* **Cancelled**：运行没有失败，但其会话被归档。如果你归档一次成功运行的会话，该运行会变为 **Cancelled**。任务中的任何内容都不需要更改

如果 **History** 下出现警告，见 [History 下的警告](#the-last-run-didnt-start)。

### 编辑和控制定时任务

在详情页中，你可以：

* 点击 **Run now** 立即开始一次运行，无需等待下一次计划时间。
* 使用页面顶部的开关暂停或恢复计划。暂停的任务保留配置，但在你重新打开前不会运行。
* 打开任务名称旁的菜单并选择 **Edit**，更改名称、提示词、仓库、环境、连接器或任务的任何触发器。**Edit scheduled task** 对话框以与[创建对话框](#create-from-the-web)相同的布局打开。要添加触发器，点击 **Trigger** 行中的 **+**。点击 **Save changes** 应用编辑。API token 操作立即生效，无需 **Save changes**。
* 打开同一菜单并选择 **Delete** 删除任务。

### 从 CLI 管理定时任务

运行 `/schedule list` 查看定时任务，`/schedule update` 更改某个任务，或 `/schedule run` 立即启动某个任务。

你也可以询问定时任务的运行历史，例如 `/schedule why did my nightly review do nothing this morning?`。Claude 会列出该任务最近的运行及其状态和[在网页上打开每次运行](#view-and-interact-with-runs)的链接。它还会阅读运行日志来解释发生了什么，包括工具错误、权限拒绝和最终结果。需要 Claude Code v2.1.227 或更高版本。

### 仓库和分支权限

定时任务需要 GitHub 访问权限来克隆仓库。使用 `/schedule` 从 CLI 创建定时任务时，Claude 会检查你的账户是否对你运行该命令所在仓库具有 GitHub 访问权限。如果没有，Claude 会添加一条设置说明，指明如何授予访问权限。

> [!NOTE]
>
> 授予访问权限的两种方式见 [GitHub 认证选项](https://code.claude.com/docs/en/claude-code-on-the-web.md#github-authentication-options)。在 Team 和 Enterprise 计划中，Claude 组织的 [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) 必须先打开每种方式才能使用；见[连接 GitHub](https://code.claude.com/docs/en/web-quickstart.md#connect-github)。

如果在运行到期时你的 GitHub 连接缺失或过期，定时任务会跳过运行，直到你重新连接，最长 72 小时。在该窗口内重新连接 GitHub，任务会自行恢复。超过 72 小时没有连接后，任务会关闭，你需要在重新连接 GitHub 后重新打开。

你添加的每个仓库在每次运行时都会被克隆。除非提示词另有说明，Claude 从仓库的默认分支开始。如果由 [GitHub pull request 事件](#add-a-github-trigger)触发运行，且该 pull request 的仓库是任务的第一个仓库，则该仓库改为从 pull request 的 head 提交开始。

除非提示词指示推送到其他分支，Claude 会将其工作推送到以 `claude/` 为前缀的分支。要控制运行可以推送到哪些分支，请使用 GitHub 上的分支保护规则或规则集（rulesets）。对于在 Anthropic 托管基础设施上运行的运行，以及通过 [Anthropic 的 git 代理](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)推送的自托管运行，GitHub 会将这些规则应用于你连接的 GitHub 访问权限，因此该访问权限可以绕过的规则不会阻止运行的推送。使用部署提供的 git 凭据推送的自托管运行，则会用那些凭据进行检查。见[配置 git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#configure-git)。

### 连接器

定时任务在每次运行期间可以使用你连接的 MCP 连接器读写外部服务。例如，一个分流支持请求的任务可能从 Slack 频道读取内容，并在 Linear 中创建 issue。

连接器是你账户上的 [claude.ai 集成](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)。你在 CLI 中通过 `claude mcp add` 本地添加的 MCP 服务器存储在机器上而不是 claude.ai 账户中，因此不会出现在连接器列表里。要在定时任务中使用这些服务器之一，请将其添加为连接器或在仓库中声明：

* **作为连接器**：在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 将其添加为连接器
* **在仓库中**：对于只有一个仓库的定时任务，可以改为在已提交的 [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope) 中声明该服务器，除非任务在[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)中作为线程运行。如果是这样，请将该服务器添加为连接器。

创建定时任务时，默认包含你当前连接的所有连接器。移除不需要的连接器，以限制 Claude 在运行期间可访问的工具。也可以直接在任务的创建或编辑对话框中添加连接器。

要在该对话框之外管理或添加连接器，访问 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 或在 CLI 中使用 `/schedule update`。

### 运行期间的权限提示

> [!NOTE]
>
> 对于在组织自托管环境中运行的任务，见[权限和工具批准](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#permissions-and-tool-approval)。

当一次运行在 Anthropic 云端启动新会话时，除非自动模式不可用，该会话以[自动模式（auto mode）](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)开始。在自动模式中，分类器模型允许或阻止原本会等待你批准的操作。

运行仍会在以下情况下停下来等待回答：

* **即使自动模式也会提示的操作**：例如匹配[询问规则（ask rule）](https://code.claude.com/docs/en/permissions.md#manage-permissions)的操作。见[自动模式如何评估操作](https://code.claude.com/docs/en/permission-modes.md#how-auto-mode-evaluates-actions)
* **重复阻止**：一次阻止不会结束运行。当阻止次数达到自动模式的[重复阻止阈值](https://code.claude.com/docs/en/permission-modes.md#repeated-block-thresholds)时，运行的会话中会出现权限提示，并等待有人回答

如果自动模式不可用（例如你的组织将其关闭，或任务的模型不支持），运行会保持启动时的权限模式。要回答等待中的提示，从任务的[详情页](#view-and-interact-with-runs)打开该运行。

在[项目](https://code.claude.com/docs/en/claude-projects.md)中，一次运行可以继续现有线程而不是启动新会话。该运行保持线程当时所处的任何权限模式。创建该线程时，除非自动模式不可用，否则它以自动模式开始。要回答该线程中等待的提示，见[解除等待批准的线程](https://code.claude.com/docs/en/claude-projects.md#unblock-a-thread-waiting-on-approval)。

### 运行未经询问就发布产物时

在[自动模式](#permission-prompts-during-a-run)下的运行中，一旦分类器允许发布，Claude 会未经询问就发布[产物（artifact）](https://code.claude.com/docs/en/artifacts.md)。但在例如发布匹配[询问规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)时，仍会先询问你。新产物在你去[分享它](https://code.claude.com/docs/en/artifacts.md#share-an-artifact)之前只对你可见。[Accept edits 模式下的产物](#artifacts-in-accept-edits-mode)中列出的规则在自动模式下不适用。

当定时任务的职责是保持某个页面最新时，给它一个你已发布的产物。

#### Accept edits 模式下的产物

当定时任务的计划或 **Run now** 启动一次运行时，Claude 可以未经询问就发布新的[产物](https://code.claude.com/docs/en/artifacts.md)。新产物在你去[分享它](https://code.claude.com/docs/en/artifacts.md#share-an-artifact)之前只对你可见。如果发布声明了页面的运行时能力，例如[连接器调用](https://code.claude.com/docs/en/artifacts.md#pull-live-data-with-mcp-connectors)或[文件下载](https://code.claude.com/docs/en/artifacts.md#offer-a-file-download)，Claude 会先询问。

在这些运行中，Claude 只有在以下条件全部成立时，才会未经询问重新发布现有产物：

* 你可以编辑该产物，且它属于你自己的组织
* 如果发布内容超出页面本身（例如附带支持文件），你拥有该产物
* 该产物未公开分享
* 如果产物已与特定人员或你的组织分享，其查看者不会自动看到每个新版本
* 发布不会强制覆盖更新的版本
* 发布没有声明页面的运行时能力
* 现有页面不持有超出页面范围的授权，例如[连接器调用](https://code.claude.com/docs/en/artifacts.md#pull-live-data-with-mcp-connectors)

在其他所有情况下，包括由 API 或 GitHub 触发器启动的运行，Claude 都会先询问。

### 环境和网络访问

每个定时任务使用一个控制网络访问、环境变量和设置脚本的[云环境](https://code.claude.com/docs/en/cloud-environments.md)。任务在每次运行时继承环境的网络策略。

> [!NOTE]
>
> 如果你的组织应用了统一 HIPAA 配置，则默认允许列表和本节步骤不适用。请遵循[统一 HIPAA 配置下的网络访问](https://code.claude.com/docs/en/cloud-environments.md#network-access-with-the-unified-hipaa-configuration)。启动新会话的运行会使用你在那里所做的更改。

**Default** 环境使用 **Limited** 访问并勾选 **Allow package managers**，因此其运行可访问[默认允许列表](https://code.claude.com/docs/en/cloud-environments.md#default-allowed-domains)。对已阻止主机的请求会失败，并出现[类似 `403` 或 `ENOTFOUND` 的错误](https://code.claude.com/docs/en/errors#host-not-allowed-in-a-cloud-session)。

要向你自己的某个环境允许额外域名，请按以下步骤操作。[组织共享环境](https://code.claude.com/docs/en/cloud-environments.md#organization-shared-environments)在这里以只读方式打开，因此需要由 Owner 在[管理设置](https://claude.ai/admin-settings)的 **Cloud environments** 页面更改其网络访问。

**1. 打开任务进行编辑**

前往 [claude.ai/code/routines](https://claude.ai/code/routines)，点击定时任务，然后打开名称旁的菜单并选择 **Edit**。**Edit scheduled task** 对话框打开。

**2. 打开环境选择器**

在 **Trigger** 下方找到 **Cloud environment**；如果没有，则在 **Advanced settings > General** 下找到。点击显示环境名称（例如 **Default**）的云图标。

**3. 打开环境设置**

将鼠标悬停在列表中的环境上，点击右侧出现的设置图标。

**4. 添加域名**

在 **Edit cloud environment** 对话框中，在 **Network access** 下选择 **Limited**，并在 **Allowed domains** 中输入你的域名。勾选 **Allow package managers**，在允许自己的域名的同时允许[默认允许列表](https://code.claude.com/docs/en/cloud-environments.md#default-allowed-domains)。如果要不受限访问，改为选择 **Full**。

**5. 保存**

在 **Edit cloud environment** 对话框中点击 **Save changes**，然后关闭其后的 **Edit scheduled task** 对话框。新策略从下次运行起生效。

关于访问级别和默认允许列表的详情，见[网络访问](https://code.claude.com/docs/en/cloud-environments.md#network-access)。

## 用量与限制

定时任务与交互式会话一样消耗订阅用量。在 [claude.ai/settings/usage](https://claude.ai/settings/usage) 查看当前消耗。

除订阅用量之外，每种启动运行的方式还有每小时限制：

| 操作 | 限制 | 计入对象 | 超限时 |
| :- | :- | :- | :- |
| 计划运行（包括一次性运行） | 每小时 100 次 | 你的账户 | 运行会等待直到限制重置 |
| **Run now**、API 触发和将一次性任务设置为再次运行 | 每小时 30 次 | 每个定时任务，三者共享一个计数 | 该操作失败，直到限制重置 |
| **Run now** 和将一次性任务设置为再次运行 | 每小时 100 次 | 你的账户 | 同上 |
| API 触发 | 每小时 100 次 | 你的账户，与 **Run now** 分开计数 | 同上 |
| GitHub 事件 | 见[添加 GitHub 触发器](#add-a-github-trigger) | | |

这些每小时限制都没有超额用量。

当定时任务达到你的订阅用量限制时，已开启用量抵扣（usage credits）的组织可以按计量超额继续运行定时任务。未开启用量抵扣时，额外的运行会被拒绝，直到用量窗口重置。在 [claude.ai/settings/usage](https://claude.ai/settings/usage) 开启用量抵扣。在 Team 和 Enterprise 计划中，由管理员在 [claude.ai/admin-settings/usage](https://claude.ai/admin-settings/usage) 为组织开启。

当你的订阅暂停时，定时任务会被搁置且不会运行。订阅重新激活后，请重新打开它们。

## 名称 routines 仍然出现的地方

定时任务以前称为 routines，以下地方保留较早的名称：

* **使用[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)的 Desktop 应用**：在某些版本中，包括 **Routines** 侧边栏项、**New routine** 按钮和其他标签
* **网页地址**：`claude.ai/code/routines`
* **CLI**：`/schedule` 的 `/routines` 别名
* **API**：`/fire` 端点路径、其 beta 头、响应 `type`、`<routine-fire-payload>` 标签，以及[通过 API 触发 routine](https://platform.claude.com/docs/en/api/claude-code/routines-fire)参考页

## 故障排查

### `/schedule` 返回「未知命令」

如果你在不满足 `/schedule` 某项要求时提交它，你会看到 `Unknown command: /schedule` 或说明该命令为何不可用的消息。

原因通常是以下之一：

* 你使用 Console API key、[Anthropic profile 或 federation 凭据](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)，或云提供商（如 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry）进行认证。`/schedule` 需要 claude.ai 订阅登录。使用 Console API key 或 profile 且启用 feature-flag 获取时，提交 `/schedule` 会显示 `/schedule is available with Claude for Enterprise — ask your admin about migrating from API-key access`。
  
  如果 shell 中设置了 `ANTHROPIC_API_KEY` 或 `ANTHROPIC_AUTH_TOKEN`，或 `settings.json` 中设置了 `apiKeyHelper`，请移除它，因为它优先于 claude.ai 登录。如果你使用 profile 或 federation 凭据，也请关闭它
* 你完全处于登出状态，没有 API key 或其他凭据。启用 feature-flag 获取时，提交 `/schedule` 会显示 `/schedule requires a claude.ai subscription. Run /login to sign in with your claude.ai account.`。在 v2.1.268 之前，登出状态的会话显示与 Console API key 相同的 Claude for Enterprise 消息
* 你在云会话中，在那里提交 `/schedule` 会回答该命令在该环境中不可用。请改为从[网页 UI](https://claude.ai/code/routines)管理定时任务
* 你的组织策略禁用了 `/schedule` 所需的[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)。这种情况下，提交 `/schedule` 会回答 [`Cloud sessions are disabled by your organization's policy`](https://code.claude.com/docs/en/errors#cloud-sessions-are-disabled-by-your-organizations-policy)。在 v2.1.268 之前，它返回 `Unknown command: /schedule`
* Owner 为你的 Team 或 Enterprise 组织[关闭了定时任务](#routines-are-disabled-by-your-organizations-policy)。在 v2.1.227 之前，这种情况下该命令仍会出现，而 claude.ai 会在 Claude 尝试创建或运行任务时拒绝该任务
* 你的 Enterprise 组织通过[自定义角色](https://support.claude.com/en/articles/13930452)管理访问权限，且你的角色都不包含 **Remote sessions** 下的定时任务权限。请让 Owner 将其添加到你的某个角色中

如果原因是 CLI 登录状态或你在云会话中，你仍然可以在 [claude.ai/code/routines](https://claude.ai/code/routines) 创建和管理定时任务。你需要在那里拥有 Pro、Max、Ultra、Team 或 Enterprise 账户，并且你的组织设置和角色必须允许这样做。

### 你的组织已关闭定时任务

你的组织已关闭云定时任务，且无法从本地配置更改。请询问你的 Team 或 Enterprise Owner 是否可以在 [**Organization settings > Capabilities > Remote sessions**](https://claude.ai/admin-settings/capabilities) 打开 **Scheduled tasks** 开关。

### 定时任务因用量抵扣提示而关闭

如果任务使用的模型在你的计划中[需要用量抵扣](https://code.claude.com/docs/en/model-config.md#fable-and-usage-credits)，claude.ai 可以跳过下一次运行并关闭该任务。在任务的[详情页](#edit-and-control-scheduled-tasks)重新打开任务以使用用量抵扣，或在打开前更改其模型。

### History 下的警告

下表给出 **History** 下以「上一次运行」或「这次没有运行」开头的警告的下一步操作。后续运行开始后警告会清除。

| 警告 | 该怎么办 |
| :- | :- |
| 「这次没有运行」后跟运行时间，然后是「你已达到 Claude 可同时处理的任务数上限。」或「你的组织已达到 Claude 可同时处理的任务数上限。」 | 任务无需更改。稍后点击 **Run now**，或等待下一次运行 |
| 「上一次运行未能启动，因为找不到其环境或无法使用该环境。」 | 在任务详情页打开名称旁的菜单，选择 **Edit**，找到[云环境选择器](#environments-and-network-access)。如果显示 **Unavailable environment**，说明该环境已归档或你的账户不再可用，请在那里选择另一个环境并保存更改。否则，在详情页用 **Run now** 重试，或在选择器中选择另一个环境并保存更改 |
| 「上一次运行被阻止，因为它无法访问所需内容，或你的组织策略不允许。」 | 检查你的 [GitHub 访问权限](#repositories-and-branch-permissions)是否覆盖任务的仓库。如果覆盖，请询问 Claude 组织的 [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control)是否有策略阻止该任务 |
| 「上一次运行未能启动，因为通常是临时性的问题。」 | 点击 **Run now** 重试，或等待下一次运行 |
| 「上一次运行未能启动，因为其仓库或分支不可用。」 | 在 GitHub 上检查任务中每个仓库是否都有[运行起始分支](#repositories-and-branch-permissions)。还要检查你的 [GitHub 访问权限](#repositories-and-branch-permissions)是否覆盖每个仓库，如果连接过期请重新连接 GitHub |
| 「上一次运行未能启动，因为部分设置未被接受。」 | 在任务详情页打开名称旁的菜单并选择 **Edit**。对话框不会标出哪个设置未被接受，因此请检查其中每项设置，包括任务名称、提示词、模型、仓库、环境、连接器和触发器 |
| 「上一次运行已停止，因为达到了用量限制。」 | 关于用量限制后任务运行何时可以再次开始，见[用量与限制](#usage-and-limits) |
| 「上一次运行失败。」 | 点击 **Run now** 重试，或等待下一次运行。失败的运行没有可打开的会话 |

## 相关资源

* [`/loop` 和会话内调度](https://code.claude.com/docs/en/scheduled-tasks)：在打开的 CLI 会话中安排本地任务
* [Desktop scheduled tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)：在你的机器上运行、可访问本地文件的本地定时任务
* [云环境](https://code.claude.com/docs/en/cloud-environments.md)：为云会话配置网络访问、环境变量和设置脚本
* [项目](https://code.claude.com/docs/en/claude-projects.md)：Claude 跨并行云会话协调的持续工作；从项目创建的定时任务会出现在其 **Scheduled tasks** 视图中
* [MCP 连接器](https://code.claude.com/docs/en/mcp.md)：连接 Slack、Linear 和 Google Drive 等外部服务
* [GitHub Actions](https://code.claude.com/docs/en/github-actions.md)：在 CI 流水线中响应仓库事件运行 Claude
