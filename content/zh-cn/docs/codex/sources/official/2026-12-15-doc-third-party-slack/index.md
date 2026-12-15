---
title: "Codex 文档：在 Slack 中使用 ChatGPT"
linkTitle: "Slack 集成"
date: 2026-12-15
originalTitle: "Use ChatGPT in Slack"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/slack"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 产品形态, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文正文保留了三个 HTML 锚点（start-a-task、start-a-chat、enterprise-data-controls）和一段纯文本示例，无图片文件。已翻译。

**内容摘要**：文档说明在 Slack 频道中提及 @ChatGPT 即可发起请求；若工作区启用了 Cloud delegation，ChatGPT 可以把仓库工作交给单独的 Codex Cloud 任务，并把结果返回线程。工作区管理员负责 Slack 应用的部署，Cloud delegation 需要工作区内有已发布并共享的环境，启用 Codex Cloud 基于角色的访问控制时部署的服务账号和用户账号都需要 Codex Cloud 访问权限。文档介绍账号连接、在同一线程中继续请求、环境与仓库选择、审批卡片和结果返回，以及 Follow along 和 Cancel 控件。数据与隐私部分说明发到频道的结果可被有频道访问权限的人看到，私密审批卡片不会使频道回复变为私密；Tips and troubleshooting 列出无响应、环境不可用、任务无法启动等情形的处理方式。文档还指出如果之前使用 @Codex，管理员启用 ChatGPT 应用后应改用 @ChatGPT。

**保留理由**：这是 Codex 接入 Slack 的官方说明，记录了通过 Slack 线程把仓库工作委托给 Codex Cloud 的前提条件、环境选择和审批交互，是已收资料中没有的团队协作渠道细节。

---

在 Slack 中使用 ChatGPT

在 Slack 频道中提及 `@ChatGPT` 即可发起请求。如果你的工作区启用了云委托（Cloud delegation），ChatGPT 可以把仓库工作发送到一个单独的 [Codex Cloud](https://learn.chatgpt.com/docs/cloud) 任务，并将结果返回到线程中。

**面向工作区管理员：** 有关应用设置、工作区连接和访问控制，见[在 Slack 和 Microsoft Teams 中设置和管理 @ChatGPT](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams)。

## 设置 Slack 应用

ChatGPT 工作区的所有者或管理员负责设置工作区的 Slack 部署。可用的控制项取决于你的工作区已启用的功能。

如果没有看到这些控制项，请向你的 ChatGPT 工作区管理员确认是否可用 Slack 部署。你的 Slack 工作区的应用策略同样适用。

云委托必须在你的工作区中可用，并且需要一个已发布并与工作区共享的环境。请让管理员[为 Slack 启用 Codex Cloud](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams#enable-codex-cloud-for-slack)。在启用了 Codex Cloud 基于角色的访问控制（role-based access control）的情况下，部署的服务账号和你的账号都需要拥有 Codex Cloud 访问权限。

### 提示时连接你的账号

工作区设置与你个人账号的连接是分开的。如果 ChatGPT 要求你先连接账号再继续：

1. 选择 Slack 消息中的连接链接，如被提示请登录。
2. 为你发起请求的同一个工作区连接 Slack。
3. 返回原来的 Slack 线程，提及 `@ChatGPT` 重试。

<a id="start-a-task"></a>
<a id="start-a-chat"></a>

## 发起请求

1. 在已启用该应用的频道中，提及 `@ChatGPT` 并描述你想要的结果。对于编码工作，请包含仓库以及线程中的相关上下文。
2. 完成任何账号连接或审批提示。批准前请检查所请求的工作和访问权限。
3. 在同一线程中再次提及 `@ChatGPT`，继续相关请求。

例如：

```text
@ChatGPT investigate the failing checkout tests in acme/storefront and propose a fix.
```

然后在该线程中跟进：

```text
@ChatGPT add a regression test for the fix and summarize the checks you ran.
```

使用工作区中已启用的公开或私密频道。与其他组织共享的 Slack Connect 频道不支持此流程。

<a id="how-codex-chooses-an-environment-and-repo"></a>

## 在 Codex Cloud 中运行仓库工作

云委托需要一个具备已发布版本的合格工作区共享环境。对于 Enterprise 工作区，请使用[云环境指南](https://learn.chatgpt.com/docs/environments/cloud-environments)准备并发布经过测试的设置，并遵循[在你的 Enterprise 工作区内共享](https://learn.chatgpt.com/docs/environments/cloud-environments#share-within-an-enterprise-workspace)的指引。确认该环境可用于所请求的仓库。

- **环境选择**：ChatGPT 从可访问的工作区共享 Cloud 环境中进行选择。使用你的账号时，它会在启动前检查你是否有权访问该环境。个人 Cloud 环境不包含在内。在请求中指明仓库或共享环境有助于 ChatGPT 做出选择。
- **单独的编码任务**：仓库工作会使用你的账号在一个单独的任务中运行。你需要能访问所选环境以及任何需要认证的仓库。
- **后续工作**：同一 Slack 线程中的相关请求，在使用同一账号运行该任务时，可以继续该编码任务和环境。使用其他账号的请求可能会启动单独的编码任务。当你需要不同的环境时，请开启新的对话。

共享环境不会授予仓库访问权限，也不会共享你的个人凭据值。共享前请检查该环境的[环境自有值和已准备文件](https://learn.chatgpt.com/docs/environments/cloud-environments#share-within-an-enterprise-workspace)，因为这些内容可能对使用该环境的人可用。

如果没有符合条件的共享环境可用，请先解决环境或访问问题再重试。关于服务访问，见[连接到服务](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)以及[环境变量和网络机密](https://learn.chatgpt.com/docs/environments/cloud-environments#configure-environment-variables-and-network-secrets)。

<a id="enterprise-data-controls"></a>

## 审阅审批和结果

当请求需要你的授权时，ChatGPT 可以显示一张带有 **Allow**（允许）和 **Deny**（拒绝）控件的私密审批卡片。决定前请检查任务分配以及可用的环境选项。

任务启动时，ChatGPT 可以在原始线程中发布一条消息。当**跟随查看**（Follow along）和**取消**（Cancel）控件可用时，它们会向请求者显示。使用**跟随查看**打开任务并检查其工作；频道回复并不会让每个频道成员都能访问底层任务。

ChatGPT 会将结果返回到线程中。在使用或合并之前，请检查答案、变更和报告的检查结果。在线程中提及 `@ChatGPT` 即可请求更正或后续处理。

## 数据使用、隐私和安全

发布到 Slack 频道的回复可被有权访问该频道的人看到。请让 ChatGPT 只分享适合该受众的信息。私密审批卡片不会使随后的频道回复变为私密。

请不要在 Slack 提示中包含机密，并为仓库工作使用环境的凭据控制功能。请查阅[代理安全](https://learn.chatgpt.com/docs/environments/cloud-environments#agent-security)和[部署访问边界](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams#security-faq)，并遵守你工作区的数据和应用程序策略。

## 转到 ChatGPT 应用

如果你之前使用 `@Codex`，请在你的管理员启用 ChatGPT 应用后，改用 `@ChatGPT` 发起新请求。请按提示完成任何连接和审批流程。

## 提示与故障排除

- **无响应**：确认该频道已启用 ChatGPT，并明确提及 `@ChatGPT`。请使用你组织内的频道，而不是 Slack Connect 频道。
- **再次要求连接账号**：检查你是否已将 ChatGPT 连接到发起请求的 Slack 工作区，然后在同一线程中重试。
- **没有符合条件的 Cloud 环境**：检查环境是否已发布并与工作区共享，以及运行任务的账号是否具有所需访问权限。个人 Cloud 环境不会出现在此流程中。
- **编码任务无法启动**：请管理员确认工作区中云委托可用且已启用 Codex Cloud。在启用了 Codex Cloud 基于角色的访问控制的情况下，检查部署的服务账号和你的账号是否都具有 Codex Cloud 访问权限。另请检查你对所选环境及其仓库的访问权限。
- **需要不同的环境**：开启新对话并指明你想使用的仓库或共享环境。
- **任务控件不可用**：**跟随查看**和**取消**控件取决于部署配置，并且面向请求者提供。
- **长线程**：在最新请求中总结相关问题、预期结果和仓库，以便任务获得足够的上下文。
