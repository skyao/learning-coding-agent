---
title: "文档：数据使用"
linkTitle: "数据使用"
date: 2026-12-15
originalTitle: "Data usage"
sourceUrl: "https://code.claude.com/docs/en/data-usage"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：原文说明 Claude 的数据训练与保留政策：Free、Pro、Max、Ultra 用户可选择是否允许用其数据改进未来模型；商业用户（Team、Enterprise、API、第三方平台、Claude Gov）默认不用代码或提示词训练，除非明确加入仅面向 Anthropic 第一方 API 的 Developer Partner Program。消费者允许训练的数据保留 5 年、不允许则保留 30 天，商业标准保留 30 天，Enterprise 合格账户可单独启用 Zero Data Retention；本地会话记录默认在 `~/.claude/projects/` 明文存放 30 天（`cleanupPeriodDays` 可调）。通过 `/feedback`、`/bug`、`/share` 提交的反馈保留 5 年；会话质量调查的评分不收集对话，只有选择 Yes 才上传转录并在最多 6 个月内保留。遥测分为指标和错误报告，可用 `DISABLE_TELEMETRY=1`、`DISABLE_ERROR_REPORTING=1` 等关闭；在连接 Claude API、订阅为 Pro/Max/Ultra 且版本为 Claude Code v2.1.198+、组织无 Zero Data Retention 或 HIPAA 协议时才启用错误报告。WebFetch 安全检查会把主机名发到 `api.anthropic.com`，通过的主机名缓存 5 分钟。

**保留理由**：说明 Claude Code 的数据训练、保留、遥测、反馈与 WebFetch 安全检查等隐私机制及可配置开关。

---

数据使用

> 了解 Anthropic 对 Claude 的数据使用政策

## 数据政策

### 数据训练政策

**消费者用户（Free、Pro、Max 和 Ultra 方案）**：
我们让你选择是否允许将你的数据用于改进未来的 Claude 模型。当该设置开启时，我们会使用 Free、Pro、Max 和 Ultra 账户的数据训练新模型（包括你从这些账户使用 Claude Code 的情况）。

**商业用户**：（Team 和 Enterprise 方案、API、第三方平台以及 Claude Gov）维持现有政策：除非客户选择向我们提供数据用于模型改进（例如 [Developer Partner Program](https://support.claude.com/en/articles/11174108-about-the-development-partner-program)），否则 Anthropic 不会使用根据商业条款发送给 Claude Code 的代码或提示词训练生成式模型。

### Developer Partner Program

如果你明确选择加入向我们提供用于训练的材料的途径，例如通过 [Developer Partner Program](https://support.claude.com/en/articles/11174108-about-the-development-partner-program)，我们可能会使用所提供用于训练的材料来训练我们的模型。组织管理员可以代表其组织明确选择加入 Developer Partner Program。请注意，该计划仅适用于 Anthropic 第一方 API，不适用于 Amazon Bedrock 或 Google Cloud's Agent Platform 用户。

### 使用 `/feedback` 命令提交反馈

如果你选择使用 `/feedback` 命令向我们发送关于 Claude Code 的反馈，我们可能会使用你的反馈来改进我们的产品和服务。通过 `/feedback`，或通过走同一路径上报的 `/bug` 和 `/share` 共享的对话记录，会保留 5 年。

使用 [Claude 起草的反馈（Claude-drafted feedback）](https://code.claude.com/docs/en/tools-reference.md#sendfeedback-tool-behavior)时，Claude 也可以起草一份反馈报告并把它排在你的机器上供你审阅。在你选择发送草稿之前，Claude Code 不会发送任何内容；发送的草稿会经过与其他 `/feedback` 报告相同的提交路径和保留期限。

### 会话质量调查

当你在 Claude Code 中看到「How is Claude doing this session?」提示时，回应此调查（包括选择「Dismiss」）只会记录你的评分。作为评分提示本身的一部分，我们不会收集或存储任何对话记录、输入、输出或其他会话数据。与赞/踩反馈或 `/feedback` 报告不同，此会话质量调查是一个简单的产品满意度指标。

在评分提示之后，你可能会看到一条单独的后续询问：「Can Anthropic look at your session transcript to help us improve Claude Code?」。这是独立于评分的可选第二步：

* **Yes**：把你的对话记录、任何子代理对话记录以及磁盘上的原始会话日志文件上传给 Anthropic。已知的 API 密钥和令牌模式会在上传前被隐去。源代码、文件内容和其他对话内容按原样上传。共享的对话记录最多保留 6 个月。在 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 以及已登录的 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)会话上，选择 Yes 会把同样的负载写入 `~/.claude/feedback-bundles/` 下的本地归档，而不是上传；在你转发该文件之前，不会有任何内容离开你的机器。
* **No**：拒绝，不发送任何内容
* **Don't ask again**：拒绝，并阻止此后续询问在未来会话中出现

除非你明确选择 **Yes**，否则不会上传任何内容。具有[零数据保留（zero data retention）](https://code.claude.com/docs/en/zero-data-retention.md)的组织，或组织策略禁用产品反馈的组织，或设置了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 的组织，永远不会看到此后续询问。你对此调查的回应（包括在评分提示后提交的会话对话记录）不会影响你的数据训练偏好，也不能用于训练我们的 AI 模型。

要禁用这些调查，设置 `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1`。当设置了 `DISABLE_TELEMETRY`、`DO_NOT_TRACK` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时，调查也会被禁用。屏蔽非必要流量但通过自己的 [OpenTelemetry 收集器](https://code.claude.com/docs/en/monitoring-usage.md)捕获调查回应的组织，可以通过设置 `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL=1` 重新启用调查。此时调查仅把评分记录到所配置的收集器。对话记录共享的后续询问以及所有其他发往 Anthropic 的反馈流量仍保持禁用。若要控制频率而不是禁用，请在设置文件中将 [`feedbackSurveyRate`](https://code.claude.com/docs/en/settings-reference#feedbacksurveyrate)设为 `0` 到 `1` 之间的概率。

### 数据保留

Anthropic 根据你的账户类型和偏好保留 Claude Code 数据。

**消费者用户（Free、Pro、Max 和 Ultra 方案）**：

* 允许将数据用于模型改进的用户：保留 5 年，以支持模型开发和安全改进
* 不允许将数据用于模型改进的用户：保留 30 天
* 隐私设置可随时在 [claude.ai/settings/data-privacy-controls](https://claude.ai/settings/data-privacy-controls) 更改。

**商业用户（Team、Enterprise 和 API）**：

* 标准：保留 30 天
* [零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)：Claude for Enterprise 上符合条件的 Claude Code 账户可用。ZDR 不包含在标准 Enterprise 方案中；确认资格后由你的账户团队按组织启用
* 本地缓存：Claude Code 客户端默认在 `~/.claude/projects/` 下以明文在本地存储会话对话记录 30 天，以支持会话恢复。用 `cleanupPeriodDays` 调整期限。关于存储的内容以及如何清除，参见[应用数据](https://code.claude.com/docs/en/claude-directory.md#application-data)。

  在 Claude Desktop 或 Cowork 中启动或最近继续的会话的对话记录，[默认不受该限制](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)。

你可以随时删除单个云端会话。删除会话会永久移除该会话的事件数据。关于如何删除会话的说明，参见[删除会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#delete-sessions)。

在我们的[隐私中心（Privacy Center）](https://privacy.anthropic.com/)进一步了解数据保留做法。

完整细节请查阅我们的[商业服务条款](https://www.anthropic.com/legal/commercial-terms)（适用于 Team、Enterprise 和 API 用户）或[消费者条款](https://www.anthropic.com/legal/consumer-terms)（适用于 Free、Pro、Max 和 Ultra 用户）以及[隐私政策](https://www.anthropic.com/legal/privacy)。

## 数据访问

对于所有第一方用户，你可以进一步了解[本地 Claude Code](#local-claude-code-data-flow-and-dependencies) 和[远程 Claude Code](#cloud-execution-data-flow-and-dependencies) 会记录哪些数据。[远程控制（Remote Control）](https://code.claude.com/docs/en/remote-control.md)会话遵循本地数据流，因为所有执行都发生在你的机器上；连接期间，会话对话记录也会存储在 Anthropic 服务器上以跨设备同步对话，如[连接与安全](https://code.claude.com/docs/en/remote-control.md#connection-and-security)所述。关于远程 Claude Code 的说明：Claude 会访问你发起 Claude Code 会话所在的仓库。Claude 不会访问你已连接但尚未在其中启动会话的仓库。

## 本地 Claude Code：数据流与依赖

下图显示 Claude Code 在安装和正常运行期间如何连接外部服务。实线表示必需的连接，虚线表示可选或用户发起的数据流。

![显示 Claude Code 外部连接的图：安装/更新连接到分发服务器，用户请求连接到 Anthropic 的 Console 认证和 public-api，可选的遥测流将指标和错误报告发送到 Anthropic 和第三方服务。通过 /feedback 发送的反馈进入 Google Cloud Storage，并可选地创建 GitHub issue](images/img-01-4a2d0b.svg)

Claude Code 在本地运行。为了与 LLM 交互，Claude Code 通过网络发送数据。这些数据包括所有用户提示词和模型输出，通过 TLS 1.2+ 在传输中加密。Claude Code 兼容大多数流行的 VPN 和 LLM 代理。

静态加密取决于你的模型提供商：

| 提供商 | 静态加密 |
| - | - |
| Anthropic API | 基础设施级磁盘加密（AES-256）。启用[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)以不在服务器端持久化。 |
| Amazon Bedrock | 使用 AWS 托管密钥的 AES-256。可通过 AWS KMS 使用客户托管密钥。 |
| Google Cloud's Agent Platform | Google 管理的加密密钥。可使用 CMEK。 |
| Microsoft Foundry | 取决于部署的[托管选项](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)。对于 Hosted on Azure 部署，参见[数据在哪里处理和存储](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)。对于 Hosted on Anthropic 部署，请求路由到 Anthropic 基础设施，使用 AES-256 磁盘加密。 |

Claude Code 构建在 Anthropic 的 API 之上。关于 API 安全控制（包括 API 日志记录流程）的详细信息，参见 [Anthropic Trust Center](https://trust.anthropic.com) 中的合规材料。

### 云端执行：数据流与依赖

[云端会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)默认在 Anthropic 管理的虚拟机中运行，而不是本地。你的组织路由到[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)的会话在你控制的基础设施上运行；关于哪些内容留在你的机器上、哪些仍会发往 Anthropic，参见[你基础设施上保留的内容](https://code.claude.com/docs/en/self-hosted-environments#what-stays-on-your-infrastructure)。在 Anthropic 托管的云端会话中：

* **代码和数据存储：** 你的仓库被克隆到会话的隔离虚拟机中。Anthropic 存储会话对话记录，以便你稍后返回该会话。代码和会话数据受适用于你的账户类型的[保留和使用政策](#data-retention)约束
* **凭据：** GitHub 凭据加密存储在 Anthropic 的服务器上，绝不会进入虚拟机。来自虚拟机的 GitHub 流量经过一个 Anthropic 代理，代理在服务器端附加凭据
* **网络流量：** 所有出站流量经过安全代理，用于审计日志和滥用防护
* **会话数据：** 提示词、代码更改和输出遵循与本地 Claude Code 使用相同的数据政策

关于云端执行的安全细节，参见[安全](https://code.claude.com/docs/en/security.md#cloud-execution-security)。

## 遥测服务

Claude Code 发送两种运行遥测：使用指标和错误报告。你可以用下面的环境变量分别关闭它们，或通过设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 一次性禁用所有非必要流量。设置 `DISABLE_TELEMETRY` 或 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 还会禁用功能标志（feature-flag）评估，这可能使[远程控制](https://code.claude.com/docs/en/remote-control.md#requirements)不可用；`DISABLE_ERROR_REPORTING` 不会。

**指标**：延迟、可靠性和使用模式，通过 TLS 发送到 Anthropic 和第三方日志基础设施。指标从不包含你的代码、提示词或文件路径。设置 `DISABLE_TELEMETRY=1` 选择退出。

**错误报告**：来自 Claude Code 自身内部的错误消息和堆栈跟踪，通过 TLS 发送到第三方错误跟踪服务。Claude Code 在任何内容离开你的机器之前会隐去已知模式的密钥、文件路径、电子邮件地址和其他个人信息。设置 `DISABLE_ERROR_REPORTING=1` 选择退出。

错误报告仅在以下条件全部适用时才开启：

* 你使用 Claude Pro、Max 或 Ultra 订阅登录
* 你运行的是 Claude Code v2.1.198 或更高版本
* 你直接连接到 Claude API
* 你的组织没有零数据保留或 HIPAA 协议

当你运行 `/feedback` 命令时，包括代码在内的对话历史副本会发送给 Anthropic。`/bug` 和 `/share` 命令通过同一路径提交。在反馈对话框中提交报告前，你可以选择包含多少历史：仅当前会话（默认），或还包括同一项目在过去 24 小时或 7 天内的其他会话。Claude Code 会通过同一路径提交 [Claude 起草的反馈](https://code.claude.com/docs/en/tools-reference.md#sendfeedback-tool-behavior)，包括你在草稿审阅界面上选择包含的对话记录。数据通过 TLS 在传输中加密，并存储在 Google Cloud Storage 中，后者默认对存储的数据进行静态加密。可选地，会在公共仓库中创建一个 GitHub issue。要退出，把 `DISABLE_FEEDBACK_COMMAND` 环境变量设为 `1`。

当你使用 Amazon Bedrock 或 Google Cloud's Agent Platform 等第三方提供商，或未配置 Anthropic 凭据时，`/feedback` 会把报告写入 `~/.claude/feedback-bundles/` 下的本地归档，而不是发送给 Anthropic。已知的 API 密钥和令牌模式在写入归档前会被隐去。在你把该文件发送给你的 Anthropic 账户代表或附加到支持请求之前，不会有任何内容离开你的机器。

## 各 API 提供商的默认行为

默认情况下，使用 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 或 Claude Platform on AWS 时，错误报告、遥测和 bug 报告处于禁用状态。会话质量调查和 WebFetch 域名安全检查是例外，不论提供商如何都会运行。在已登录的 [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway)会话上，发往 Anthropic 的使用分析、错误报告和调查评分由网关凭据本身禁用，没有设置可以重新启用它们。你可以通过设置 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 一次性选择退出所有非必要流量（包括调查）。该变量不影响 WebFetch 检查或官方插件市场自动安装；它们各有自己的退出选项：WebFetch 为[设置](https://code.claude.com/docs/en/settings.md)中的 `skipWebFetchPreflight`，插件市场为 `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL`。以下是完整的默认行为：

| 服务 | Claude API | Google Cloud's Agent Platform API | Amazon Bedrock API | Microsoft Foundry API | Claude Platform on AWS |
| - | - | - | - | - | - |
| **指标** | 默认开启。`DISABLE_TELEMETRY=1` 禁用。 | 默认关闭。`CLAUDE_CODE_USE_VERTEX` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_BEDROCK` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_FOUNDRY` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_ANTHROPIC_AWS` 必须为 1。 |
| **错误报告** | 对 v2.1.198+ 上使用 Pro、Max 和 Ultra 登录的情况开启，否则关闭。`DISABLE_ERROR_REPORTING=1` 禁用。 | 默认关闭。`CLAUDE_CODE_USE_VERTEX` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_BEDROCK` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_FOUNDRY` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_ANTHROPIC_AWS` 必须为 1。 |
| **Claude API（`/feedback` 报告）** | 默认开启。`DISABLE_FEEDBACK_COMMAND=1` 禁用。 | 默认关闭。`CLAUDE_CODE_USE_VERTEX` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_BEDROCK` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_FOUNDRY` 必须为 1。 | 默认关闭。`CLAUDE_CODE_USE_ANTHROPIC_AWS` 必须为 1。 |
| **会话质量调查** | 默认开启。`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` 禁用。 | 默认开启。`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` 禁用。 | 默认开启。`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` 禁用。 | 默认开启。`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` 禁用。 | 默认开启。`CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` 禁用。 |
| **WebFetch 域名安全检查** | 默认开启。[设置](https://code.claude.com/docs/en/settings.md)中的 `skipWebFetchPreflight: true` 禁用。 | 默认开启。[设置](https://code.claude.com/docs/en/settings.md)中的 `skipWebFetchPreflight: true` 禁用。 | 默认开启。[设置](https://code.claude.com/docs/en/settings.md)中的 `skipWebFetchPreflight: true` 禁用。 | 默认开启。[设置](https://code.claude.com/docs/en/settings.md)中的 `skipWebFetchPreflight: true` 禁用。 | 默认开启。[设置](https://code.claude.com/docs/en/settings.md)中的 `skipWebFetchPreflight: true` 禁用。 |

所有环境变量都可以写入 `settings.json`（参见[设置参考](https://code.claude.com/docs/en/settings-reference.md)）。

当宿主平台设置 `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` 时，Google Cloud's Agent Platform、Amazon Bedrock、Microsoft Foundry 和 Claude Platform on AWS 的指标默认开启，并遵循标准的 `DISABLE_TELEMETRY` 退出机制。错误报告和 `/feedback` 报告在这些提供商上默认仍处于关闭状态。

### WebFetch 域名安全检查

在获取 URL 之前，WebFetch 工具会把请求的主机名发送到 `api.anthropic.com`，以对照 Anthropic 维护的安全阻止列表检查它。只发送主机名，不发送完整 URL、路径或页面内容。Claude Code 会缓存通过检查的主机名五分钟，并在下一次请求时重新检查被阻止或失败的主机名。

此检查无论你使用哪个模型提供商都会运行，且不受 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 影响。如果你的网络阻止 `api.anthropic.com`，WebFetch 请求会失败，直到你将域名加入白名单，或在[设置](https://code.claude.com/docs/en/settings.md)中设置 `skipWebFetchPreflight: true`。禁用该检查意味着 WebFetch 会尝试获取任何 URL 而不查询阻止列表，因此如果你需要限制 Claude 可访问的域名，请将其与 [`WebFetch` 权限规则](https://code.claude.com/docs/en/permissions#webfetch)结合使用。
