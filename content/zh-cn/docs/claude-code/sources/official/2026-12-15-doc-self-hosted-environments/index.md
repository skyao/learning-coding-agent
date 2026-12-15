---
title: "文档：自托管环境"
linkTitle: "自托管环境"
date: 2026-12-15
originalTitle: "Self-hosted environments"
sourceUrl: "https://code.claude.com/docs/en/self-hosted-environments"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：自托管环境让 Claude Code 云会话在组织自己的网络内执行，目前处于公开测试阶段，面向 Team 和 Enterprise 计划且默认关闭，需由 Owner 在 Cloud environments 管理页开启 Allow self-hosted environments，且前提是组织已启用云会话。它由 environment、runner 和 session 三部分组成：控制面把会话放入环境队列，runner 认领后克隆仓库并启动 Claude Code 子进程；会话可从 claude.ai/code、移动端、桌面端、云定时任务及终端 `claude --cloud` 或 `--environment` dispatch 启动，仓库支持 GitHub 与 GitHub Enterprise Server（`--environment` dispatch 还可用其他 git 主机），但 Claude Security 和 Code Review 会话暂不支持。已启用 Zero Data Retention 或 HIPAA 配置的组织不可用；默认使用 Anthropic API 推理，也可配置 runner 把模型请求发往 Amazon Bedrock 或 Google Cloud's Agent Platform，但会话内容仍会发往 Anthropic，计费方式与 Anthropic 托管环境相同。Runner 一次只服务一个 owner，停止轮询后租约约 60 秒失效，轮询超时 10 秒、失败重试间隔最多 20 秒；`--drain-grace-sec` 默认为 0。仓库检出、构建产物、密钥和会话文件留在组织基础设施上，而对 Anthropic 的流量为出站 HTTPS 到 `api.anthropic.com`，提示词、响应、工具结果及会话转录会发送并存储在 `api.anthropic.com`。

**保留理由**：说明自托管环境的启用条件、environment/runner/session 架构、网络路径、运行生命周期及数据留存边界。

---

自托管环境

> 在你控制的基础设施上运行 Claude Code 云会话：设置自托管环境、部署运行器（runner），并将会话路由到你自己的计算资源。

> [!NOTE]
>
> 自托管环境在 Team 和 Enterprise 计划上处于公开测试（public beta）阶段，默认关闭。启用路径和排除项见[可用性与限制](#availability-and-limitations)。

自托管环境在你组织运营的基础设施上执行 Claude Code 云会话。云会话（cloud session）是在开发者机器之外的某处运行的任何会话。开发者可以从 claude.ai、移动端和桌面应用、终端（使用 [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud)）以及[云定时任务](https://code.claude.com/docs/en/routines.md)启动它们。默认情况下，云会话在 Anthropic 的基础设施上执行。

在自托管环境中，同样的这些会话在你的网络内执行。除[可用性与限制](#availability-and-limitations)中的差异以及部署页面的[已知问题](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#known-issues-and-limitations)外，开发者体验在其他方面相同。

* 如果你的团队不使用云会话，这里无需配置：终端或 IDE 中的会话始终在开发者自己的机器上运行
* 要在你自己的常开机器上运行 Claude Code 并从其他设备驱动它，请使用 [Remote Control](https://code.claude.com/docs/en/remote-control.md)，它也适用于 Pro、Max 和 Ultra 计划
* 准备好设置时，直接前往[快速入门](https://code.claude.com/docs/en/self-hosted-environments-quickstart.md)；如果先评估安全状况，从[部署到生产](https://code.claude.com/docs/en/self-hosted-environments-deploy.md)开始

要了解自托管如何工作以及何时选择它，请阅读[自托管环境如何工作](#how-self-hosted-environments-work)和[为什么自托管](#why-self-host)。

## 自托管环境如何工作

自托管由三部分组成：

* **环境（Environment）**：云会话可以发送到的命名目标。你的组织在 claude.ai 管理设置中创建环境，每个环境分组一组运行器。
* **运行器（Runner）**：在你的网络内主机上运行的程序。运行器执行会话；其思路与自托管 CI runner 相同。
* **会话（Session）**：开发者启动的一个 Claude Code 任务。

当开发者启动云会话时，会话启动 UI 显示环境选择器，列出 Anthropic 托管的环境以及你组织创建的任何环境。如果他们选择你的环境，Anthropic 的控制面（control plane）将会话放入你环境的队列，运行器在那里认领它、克隆开发者选择的仓库，并在你的主机上启动 Claude Code 进程来运行它。运行器使用你配置的凭据向 git 主机认证；[配置 git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#configure-git)涵盖各选项。会话从你的网络内部访问内部服务，git 主机位于内部时也同样；流向 Anthropic 的流量、队列轮询、会话事件流以及默认的模型推理，都是到 `api.anthropic.com` 的出站 HTTPS，会话还可访问的少量其他主机见[网络要求](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#network-requirements)。Anthropic 从不连接进入你的网络。

![自托管环境的架构图：你的网络边界内包含一个运行器、其中两个 Claude Code 会话进程以及你的 git 主机，外部是托管队列、会话流和推理的 api.anthropic.com。运行器轮询队列并访问 git 主机，每个会话进程打开自己的流、推理和 git 连接，所有连接都是从你的网络出站，没有入站连接。](images/img-01-c55d07.svg)

图中的两个 Claude Code 方框是会话进程：一个运行器同时执行两个会话，达到其配置的容量上限。运行器一次只服务一个[拥有者（owner）](#key-concepts)，并在认领第一个会话时锁定到该拥有者，因此检出的代码绝不会在不同拥有者之间混合；[运行器生命周期](#runner-lifecycle)说明了这一规则。

你可以自己启动运行器并保持其运行，也可以运行[自动扩缩编排器（autoscaling orchestrator）](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners)，这是你托管的第二个进程，会随会话入队而启动运行器。无论哪种方式，你只需设置环境一次，它就会出现在每个受支持界面的选择器中。

## 可用性与限制

在规划 rollout 前检查以下各项：

* **计划（Plans）**：面向 Team 和 Enterprise 组织的公开测试。自托管环境默认关闭；[Owner](https://code.claude.com/docs/en/cloud-environments.md#organization-shared-environments) 在 [**Cloud environments** 管理页](https://claude.ai/admin-settings/cloud-environments)打开 **Allow self-hosted environments**，这要求组织已启用[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)。
* **零数据保留（Zero Data Retention）和 HIPAA**：对启用[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)或应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织不可用。
* **模型推理（Model inference）**：除非你配置运行器[将模型请求发送到 Amazon Bedrock 或 Google Cloud's Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)，否则会话使用 Anthropic API。两种情况下会话内容都会发送到 Anthropic。在以这种方式配置的运行器上，[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)和来自 claude.ai 的组织策略不会到达会话。
* **入口（Surfaces）**：从 [claude.ai/code](https://claude.ai/code)、移动端和桌面应用、[云定时任务](https://code.claude.com/docs/en/routines.md)，以及终端（使用 [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud) 或 [`--environment` dispatch](https://code.claude.com/docs/en/self-hosted-environments-testing#run-the-test-loop)）启动的会话可以在自托管环境中运行。[Claude Tag](https://claude.com/docs/claude-tag/overview) 会话也可以在其中运行，但 Claude 在这些会话中尚不能使用 [Access bundles](https://claude.com/docs/claude-tag/concepts/glossary#access-bundle)。[Claude Security](https://code.claude.com/docs/en/claude-security.md) 和 [Code Review](https://code.claude.com/docs/en/code-review.md) 会话尚不会路由到自托管环境。对这两个入口的支持将另行跟进。
* **仓库（Repositories）**：会话从 GitHub 或 GitHub Enterprise Server 检出仓库。使用 `--environment` dispatch 启动的会话还可以使用其他 git 主机：
  * **GitHub**：见 [GitHub 认证选项](https://code.claude.com/docs/en/claude-code-on-the-web.md#github-authentication-options)。
  * **GitHub Enterprise Server**：见其[网络要求](https://code.claude.com/docs/en/github-enterprise-server.md#network-requirements)。
  * **其他 git 主机**：见[使用 `--environment` 启动会话的要求](https://code.claude.com/docs/en/self-hosted-environments-deploy#start-a-session-on-a-repository-outside-github)。
* **计费（Billing）**：自托管环境中的会话与 Anthropic 托管环境中的会话一样，消耗你组织的 Claude Code 用量。

## 为什么自托管

大多数团队更适合使用 Anthropic 托管环境，因为无需运行或维护基础设施。自托管适合网络、工具或合规要求需要将会话执行保留在自己控制的基础设施上的团队。如果这符合你的情况，请为它带来的运营责任做好规划：你构建和维护运行器镜像、运营这组运行器并控制其网络。

作为交换，自托管为你提供网络访问、自定义工具和合规控制：

* **网络访问（Network access）**：会话在你的网络内运行，可以访问内部服务、数据库和注册表，而无需将它们暴露到公网
* **自定义工具（Custom tooling）**：在运行器镜像中预装编译器、SDK 和内部 CLI，让每个会话一开始就具备构建条件
* **合规（Compliance）**：仓库检出和构建产物留在你控制的基础设施上。会话内容仍会发送到 `api.anthropic.com`。

## 环境、运行器和会话

环境在 claude.ai 管理设置的 **Cloud environments** 页面管理；运行器是你在自己的基础设施上启动和管理的进程。

### 核心概念

这些术语贯穿自托管各页：

| 术语 | 是什么 |
| :- | :- |
| Environment | 你的一组运行器的命名分组，在 claude.ai 设置中创建。会话路由到环境，而不是路由到单个运行器。 |
| Environment secret | 运行器用于向环境认证并注册的单一共享凭据。环境创建时显示一次，在管理 UI 中标记为 **environment key**。 |
| Runner | 你部署的长生命周期进程。运行器向环境注册，接收 runner token，并轮询会话。 |
| Session | 一个 Claude Code 任务，从 claude.ai、移动应用或其他 Anthropic 入口（例如定时任务或 agent）启动。每个会话作为运行器派生的子 Claude Code 进程运行。 |

在 API 字段、token 声明和指标名称中，环境显示为 `pool`，环境 ID 是 `pool_id`。[参考](https://code.claude.com/docs/en/self-hosted-environments-reference.md)映射了这两种拼写，包括已弃用的 `pool` 标志名。

运行器一次只服务一个拥有者。运行器领取的第一个会话将运行器锁定到该会话的拥有者，此后运行器只为该拥有者运行会话，最多达到配置的容量。拥有者是谁取决于会话如何启动：

* **用户启动的会话**：拥有者是该用户的账户。
* **Claude Tag 频道会话**：Claude 在没有附加用户账户的情况下运行它们，因此拥有者是启动该会话的 [Claude Tag agent](https://claude.com/docs/claude-tag/concepts/glossary#agent-identity)。该 agent 启动的每个频道会话都具有相同的拥有者，无论发送 Slack 消息的是谁，因此当你在 `--capacity` 大于 1 或使用正值 `--drain-grace-sec` 运行锁定到它的运行器时，它会服务由不同人启动的会话。

因此，最小运行器机群规模等于你预计同时活跃的拥有者数量，计入用户和 Claude Tag agent。

### 会话生命周期

当开发者启动会话并选择你的环境时，Anthropic 的控制面将会话放入环境的队列。从那里开始：

1. 一个有空闲容量的运行器认领会话并持有它的租约（lease）。
2. 运行器将仓库克隆到其工作目录，并派生一个子 Claude Code 进程。
3. 子进程通过 HTTPS 回传事件，同时运行器继续轮询；每次轮询都会刷新租约，并兼作心跳。
4. 如果运行器停止轮询，其租约会在约 60 秒后失效。然后服务器可能需要几分钟（有时更长）才能将会话重新排队给另一个运行器。

运行器给每个轮询请求 10 秒。当请求超时、丢失或得到运行器无法解析的响应时，运行器会继续服务其活跃会话，并在 1 到 2 秒后重试，而不是等待下一次计划轮询。例如，一个拦截代理用它自己的页面响应轮询，会产生运行器无法解析的响应。每当另一个请求以这些方式失败时，运行器会将下一次重试前的间隔翻倍，最多 20 秒，并在租约临近过期时缩短间隔。

### 运行器生命周期

运行器领取的第一个会话将运行器锁定到该会话的拥有者，运行器为该拥有者运行最多 `--capacity` 个并发会话。当运行器有活跃会话且尚未收到关闭信号或到达其 retire 时间时，运行器会继续认领锁定拥有者排队的工作。它们完成后会发生什么取决于 [`--drain-grace-sec`](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags)：

* **默认值为 `0` 时**：运行器在其活跃会话一结束就退出，不再轮询，因此你部署它的编排器（例如 Kubernetes）可以用全新磁盘重启它，准备好服务任何拥有者。
* **为正值时**：运行器在退出前会继续轮询锁定拥有者的队列，持续那么多秒。

此生命周期隔离每个拥有者检出的代码，而无需运行器在拥有者之间删除磁盘状态。

你的基础设施如何停止运行器决定你是否需要 `--retire-at`。发送 `SIGTERM` 的终止不需要该标志：运行器会按[关闭时机](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#shutdown-timing)所述排空（drain），或在你设置 [`--defer-shutdown-max-min`](https://code.claude.com/docs/en/self-hosted-environments-deploy#defer-the-drain-past-the-first-signal) 时继续服务它已经持有的会话。如果你的基础设施改为在已知的墙钟时间销毁主机而不发信号，或宽限期太短无法排空，例如沙箱生存期上限或 spot 实例回收，请传入 `--retire-at <epoch-seconds>`，将其设置为该时间前几分钟。在 retire 时间：

1. 运行器停止接收新工作。
2. 运行器通过 [`--release-idle-session-min`](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags) 标志使用的同一释放路径释放每个活跃会话，因此当用户发送下一条消息时，会话会在新运行器上恢复。运行器何时释放每个会话取决于其状态：
   * 运行器会在轮次进行中的会话完成该轮后释放它。它首先等待该会话的进程向 Anthropic 报告该轮结束，等待时间不超过 [`SELF_HOSTED_RUNNER_POST_TURN_SETTLE_MS`](https://code.claude.com/docs/en/self-hosted-environments-reference#environment-variable-only-settings)。在 v2.1.280 之前，运行器在该轮结束后立即释放会话。
   * 当一轮结束并留下仍在运行的后台任务时，运行器最多等待它们 60 秒，然后即使它们仍在运行也释放会话。如果任务已结束但读取其结果的后续轮次尚未运行，运行器会保留会话直到该轮结束，并等待该轮开始的时间不超过 [`SELF_HOSTED_RUNNER_BG_RESULT_GRACE_MS`](https://code.claude.com/docs/en/self-hosted-environments-reference#environment-variable-only-settings)。
3. 所有会话释放后，运行器以退出码 0 退出。

比终止更持久的轮次仍会丢失；[关闭时机](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#shutdown-timing)涵盖如何留出余量。没有 `--retire-at` 时，无信号的主机终止与崩溃无法区分：控制面记录的是丢失的 worker 而不是干净释放，会话会重新排队到另一个运行器。

### 网络路径

运行器及其会话会发起几种出站连接，不需要来自 Anthropic 的入站连接：

* **控制面（Control plane）**：运行器轮询 `api.anthropic.com` 获取工作，并发布设置进度和失败事件，全部为出站 HTTPS。轮询兼作运行器心跳。
* **Git**：运行器通过 HTTPS 或 SSH 从你的 git 主机克隆并推送到该主机，使用你的部署提供的凭据进行认证。各选项（包括按会话铸造的凭据）见[配置 git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#configure-git)。使用 [Anthropic git 代理](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy)时，位于 github.com 的仓库的 git 流量改为经过 `api.anthropic.com`。
* **会话子进程（Session child）**：子 Claude Code 进程持有会话到 `api.anthropic.com` 的事件流，并自行发起用于模型推理以及会话期间运行的 git 命令的出站调用。在使用 [Anthropic 托管 git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#use-the-anthropic-git-proxy) 的会话中，子进程会打开一个到 `api.anthropic.com` 的 WebSocket 连接，承载来自 `git` 和 `gh` 的 github.com 流量。
* **SCM 连接器（SCM connector）**：可选的编排器 [SCM 连接器](https://code.claude.com/docs/en/self-hosted-environments-reference.md#scm-connector-flags)不可用，因此其隧道不会打开。该隧道是到 `api.anthropic.com` 的 WebSocket 连接。

完整出站列表见[网络要求](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#network-requirements)。[上方示意图](#how-self-hosted-environments-work)展示了这些路径，不包括可选的 SCM 连接器和 Anthropic 托管 git 连接。

默认情况下，模型推理使用 Anthropic API。控制面将 API 端点交付给每个会话，会话使用 Anthropic 签发的、会话范围的 OAuth token 进行认证。要将模型请求改为发送到你自己的云账户，见[将模型请求发送到 Bedrock 或 Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)。

支持企业出站代理。运行器和可选的[自动扩缩编排器](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#on-demand-runners)遵循[网络配置](https://code.claude.com/docs/en/network-config.md)中描述的代理和 mTLS 环境变量，例如 `HTTPS_PROXY` 和 `NO_PROXY`；在每个进程的环境中设置它们。这些变量覆盖控制面调用、编排器的 [SCM 连接器](https://code.claude.com/docs/en/self-hosted-environments-reference.md#scm-connector-flags) WebSocket 以及针对 HTTPS 远程仓库的内置克隆，会话从运行器继承它们。会话流式传输使用基于 HTTPS 的服务器发送事件（server-sent events），因此路径中的代理不得缓冲响应。

* **代理认证（Proxy authentication）**：如果你的代理还要求 `Proxy-Authorization` 头，运行器可以将其添加到它向代理打开的每个连接；见[向出站代理认证](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#authenticate-to-an-egress-proxy)。
* **长生命周期响应（Long-lived responses）**：如果运行器领取了会话但 Claude 从不回答其第一条消息，你的代理可能是原因。见[会话已被领取，但 Claude 从不回答第一条消息](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#when-a-sessions-first-message-is-never-answered)。

## 哪些内容留在你的基础设施上

仓库检出、构建产物、密钥以及会话创建或修改的任何文件都留在你配置的机器上。对话本身（包括提示词、响应和工具结果）会发送到 `api.anthropic.com`，Anthropic 存储会话转录，以便你可以从另一个[受支持入口](#availability-and-limitations)恢复会话。当运行器[将模型请求发送到 Amazon Bedrock 或 Google Cloud's Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#send-model-requests-to-bedrock-or-agent-platform)时，对话仍会通过会话的事件流发送到 `api.anthropic.com`。

自托管环境将会话执行移动到你的网络内。控制面仍由 Anthropic 托管：会话编排、排队和 claude.ai 界面继续在 Anthropic 的基础设施上运行。

## 入门

自托管环境各页面按你要做的事组织：

* [快速入门](https://code.claude.com/docs/en/self-hosted-environments-quickstart.md)：安装 Claude Code、创建环境、启动运行器并路由你的第一个会话
* [部署到生产](https://code.claude.com/docs/en/self-hosted-environments-deploy.md)：安全加固、网络出站、git 凭据、Kubernetes 和 Compose 配方、已知问题和故障排查
* [自定义会话](https://code.claude.com/docs/en/self-hosted-environments-configuration.md)：按会话凭据的包装脚本、生命周期钩子、按需运行器、MCP 服务器和权限
* [端到端测试](https://code.claude.com/docs/en/self-hosted-environments-testing.md)：在提升运行器镜像前验证它的 CI 冒烟测试
* [参考](https://code.claude.com/docs/en/self-hosted-environments-reference.md)：每个 CLI 标志、环境变量、指标和健康端点
* [验证会话身份](https://code.claude.com/docs/en/self-hosted-environments-identity.md)：在授予访问权限前从你自己的服务验证会话 token
