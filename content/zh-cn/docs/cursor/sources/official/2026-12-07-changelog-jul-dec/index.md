---
title: "Cursor 更新日志合辑（2026-07 至 2026-12）"
linkTitle: "更新日志 2026-07–12"
date: 2026-12-07
originalTitle: "Cursor Changelog"
sourceUrl: "https://cursor.com/changelog"
altUrls: ["https://cursor.com/changelog/multiplayer-slack", "https://cursor.com/changelog/voice-chat", "https://cursor.com/changelog/build-live-apps", "https://cursor.com/changelog/agent-sdk", "https://cursor.com/changelog/cloud-agent-canvases-and-environments", "https://cursor.com/changelog/origin-app-marketplace", "https://cursor.com/changelog/remote-control-local-agents", "https://cursor.com/changelog/rollouts-and-security-reviewer", "https://cursor.com/changelog/projects", "https://cursor.com/changelog/self-hosted-machines", "https://cursor.com/changelog/start-from-scratch", "https://cursor.com/changelog/08-19-26", "https://cursor.com/changelog/origin-code-hosting", "https://cursor.com/changelog/08-13-26", "https://cursor.com/changelog/google-workspace-plugins", "https://cursor.com/changelog/ipad", "https://cursor.com/changelog/cursor-start", "https://cursor.com/changelog/router"]
author: "Cursor"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新, 多智能体]
products: [cursor]
dateNote: "更新日志合辑，共 18 条，覆盖 2026-07-22 至 2026-12-07；date 取区间最后一条的日期（2026-12-07）。"
---

{{< source-info >}}

**收录说明**：收集 cursor.com/changelog 在 2026-07-22 至 2026-12-07 的 18 个条目页，按日期倒序合并为一篇：每个条目保留原标题、原文标注的版本号和正文，各条目地址记在 altUrls；原文存为 original.md。条目中的 Mux 演示视频以占位行保留。

**内容摘要**：合辑收录 2026-07-22 至 2026-12-07 的 18 条更新日志。2026-07 至 2026-09 推出 Cursor Router（2026-07-22）、Cursor Start 印度套餐（2026-07-28）、iPad 应用（2026-07-29）、Google Workspace 插件（2026-08-03）、Builds（2026-08-13）、Origin 代码托管（2026-08-17）、订阅与 Custom modes 及 `/goal`（2026-08-19）、无仓库起步（2026-08-27）、自托管机器（2026-09-02）、Projects（2026-09-10）、Rollouts 和 Security Review（2026-09-23）。2026-10 至 2026-12 推出远程控制本地代理（2026-10-06）、Origin App Marketplace（2026-10-13）、云端代理画布与 Environments API（2026-10-16）、Agent SDK（2026-10-20）、Live Apps（2026-11-05）、语音聊天（2026-11-06）和多人协作代理（2026-12-07）。

**保留理由**：覆盖 Cursor 在模型路由、云端代理、代码托管、Agent SDK 与多人协作上的更新日志时间线，包含各条目的发布日期与功能主题。

---

## 2026-12-07· 随处可用的多人协作代理

[视频：演示（Mux 播放 ID vB0165sW98mqjoT9X37VDU8KB7r1OtnBCAy2FZEcrvf4）](https://stream.mux.com/vB0165sW98mqjoT9X37VDU8KB7r1OtnBCAy2FZEcrvf4.m3u8)

云端代理（Cloud Agents）现在默认面向多人团队协作和操控（steering）而构建。在任何 Slack 或 Microsoft Teams 频道或线程中提及 `@Build`，或在 GitHub PR 上提及 `@cursor`，队友就可以加入、补充上下文，或在代理工作时操控它。

在 Slack、Microsoft Teams、Linear、GitHub 和 Jira 等共享界面上，代理以团队拥有的服务账号身份运行，并使用每位用户的认证、归属和计费来开展工作。个人凭据和资源不会暴露，因此默认可以安全地进行多人协作操控。

### 更快速、更简洁的协作

在 Slack 和其他共享界面上与 Grok Build 协作，现在专为多人协作而打造。

- **多人协作操控：** 队友可以在线程中补充上下文或操控运行中的代理，而不是打断它。
- **即时回复和实时进度：** `@Build` 会立即确认它正在处理什么，并在进行过程中发布实时状态更新。
- **简洁的回复和更好的频道礼仪：** 回复更短、更易解析。代理只会在相关消息上被唤醒。
- **线程内权限：** 当代理需要澄清或权限时，它会在线程中向合适的人请求授权或指导，同时通知频道它正在等待什么。代理在获得合适的答复或权限后恢复运行。

### 以团队拥有的服务账号运行

在共享界面上启动的代理以团队拥有的服务账号而非创建者的账号运行，因此个人机密、文件和其他资源永远不会附加到云端代理虚拟机上。这使得默认情况下可以安全、稳妥地进行多人协作操控。

请注意，Automation 和 API 服务账号仍会使用为该服务账号配置的团队凭据和 MCP 连接独立运行。

### 按用户认证、归属和计费

代理以正在操控其工作的队友身份运行，而不是以最初启动代理的人的身份运行。代理使用操控者的认证，将审批提示私下路由给该用户，以该用户的名义打开拉取请求并署名提交，并将用量计入该用户。队友只有在属于同一个 Cursor 团队并且自己拥有该仓库访问权限时，才能查看或操控代理。

### 需要注意的行为变化

检查 [Cloud Agents 设置](https://cursor.com/dashboard/cloud-agents)中的 **Team Followups** 下是否已开启共享跟进，或请团队管理员启用它们。

多人协作代理不再加载个人机密、个人文件或个人技能。请将任何依赖这些内容的工作流迁移到团队级或环境级配置。

当代理在个人自托管机器、个人环境上启动，或所在团队将 Cloud Agent 访问限制为个人用户时，会回退为以个人账号运行。

### 开始使用

在频道或线程中提及 `@Build` 即可试用，或在 [Cloud Agents 仪表板](https://cursor.com/dashboard/cloud-agents)中查看设置。可在 [Cloud Agents 文档](https://cursor.com/docs/cloud-agent)、[Slack 集成文档](https://cursor.com/docs/integrations/slack)和 [Team Followups 设置文档](https://cursor.com/docs/cloud-agent/settings#team-follow-ups)中了解更多。

## 2026-11-06· 与代理语音聊天

你现在可以通过实时语音通话与代理交谈。大声描述一项变更，询问代理正在做什么，并在工作推进时听取更新。

语音聊天可在 Agents Window、IDE、web 以及 Cursor for iOS 中使用。

### 发起通话

当代理空闲且聊天输入框为空时，点击标有 **Start voice chat**（开始语音聊天）的波形按钮。它位于通常放置发送按钮的位置，紧邻用于听写的麦克风按钮。

在 iOS 上，你还可以说「Hey Siri, call Cursor」来与新代理发起通话，并通过实时活动（Live Activity）从锁定屏幕静音或挂断。

### 在代理工作时交谈

语音代理会倾听、回复，并将编码工作交给聊天中的代理。当该代理运行时，你可以继续对话。询问某个 diff 中改动了什么、查看运行情况、搜索与该代理之前的消息和通话，或在拥有多个工作代理的项目中切换。

编码代理也会自己发声。它会在工作时分享简短进度说明，并在完成时给出简短回答，因此你通常听到的是简短更新，而不是完整的书面回复。

### 由 Grok Voice 驱动

语音聊天由 Grok Voice 驱动。可在 Voice 设置中从多种声音中选择，包括 Ara、Eve、Leo、Rex 和 Sal。开启隐私模式（Privacy Mode）后，语音聊天以零数据保留方式运行。

### 语音聊天与听写

语音聊天与听写是分开的，早期版本将听写称为 Voice Mode。听写仍会将你的语音转换为聊天输入框中的文本，在 IDE 中仍可用 Cmd+Shift+Space 切换。语音聊天是双向对话，代理会大声回答。

更新 Cursor 即可尝试语音聊天。在我们的[文档](https://cursor.com/docs/agent/voice-chat)中了解更多。

## 2026-11-05· 在 Cursor 中构建实时应用

代理降低了编写代码的成本，但用户构建的大多数应用和工具从未离开 localhost。

现在，你可以直接在 Cursor 中构建实时应用（live apps），并通过链接分享。描述你想创建的内容，Cursor 会处理其余工作：构建应用、设置数据库、配置认证并部署。

通过此版本，你组织中的任何人都可以为工作构建有用的工具并与队友分享。更新 Cursor 即可试用。

### 工作原理

首先，启动一个[云端代理](https://cursor.com/docs/cloud-agent)，并明确告诉它你想构建一个应用。

Cursor 会搭建 Web 应用脚手架，在需要时启动 Postgres 数据库，设置基于 Cursor SSO 的认证，并配置托管资源。如果应用需要连接你的系统（如数据仓库），Cursor 会向你索要所需的机密信息。

发布应用时，你选择一个唯一域名，Cursor 会返回一个可访问的链接。

在 Cursor，销售、运营、法务、财务和工程部门的用户都在构建内部应用。其中一些最有用的包括：

- 用于活动报名、账号分配和工位安排的内部运营工具
- 结合幻灯片、视频和交互式演示的客户多媒体演示
- 为新员工提供的培训、赋能和入职体验
- 供销售团队了解销售管道和机会的实时仪表板和工具
- 管理工程服务的门户

Cursor 可以从 Cursor Origin 和 GitHub 上的新仓库或现有仓库部署应用。对其他 git 提供商（如 GitLab）的支持即将推出。

### 控制与防护措施

发布应用时，Cursor 会运行确定性和代理式的安全检查，以发现常见问题，例如应用文件中写入的机密或暴露的凭据。如果检查失败，代理会告诉你需要修复什么。在检查通过且你明确发布应用之前，不会上线任何内容。

团队管理员可以看到团队中的每个应用和机密。他们还可以向安全审查添加自己的规则、批准被审查阻止的发布，以及取消发布任何应用。

### 与团队共享

检查通过后，Cursor 会将应用部署到你选择的 URL。随后你可以与特定人员、群组或整个团队分享应用，所有这些都位于 Cursor 登录之后。在个人套餐上，你也可以公开分享应用。

如果你希望脚本或 Grok Bot 使用你的应用，也可以配置一个 Cursor API 密钥。

### 开始使用

此功能现已在所有启用了云端代理的付费套餐上可用。阅读我们的[文档](https://cursor.com/docs/cloud-agent/apps)了解更多。

## 2026-10-20· Agent SDK

[视频：演示（Mux 播放 ID oU5xjcW00Macdup2JMvwi2c701xHwUs6ZB22Wm018NgKnA）](https://stream.mux.com/oU5xjcW00Macdup2JMvwi2c701xHwUs6ZB22Wm018NgKnA.m3u8)

Agent SDK 现已可用。它让你可以把代理定义为一个代码文件夹，用评测（evals）测试它，并将其部署到 Cursor 或你自己的基础设施。

运行 `npx @cursor/agent-sdk init ./my-bot`，然后运行 `agent-sdk dev`，在本地启动该机器人并附带一个演练场（playground）。传入 `--template` 可以从安全审查员、所有者策略审批器、PR 自动修复器，或 Linear 或 Jira 分类器模板开始。

### 将代理部署到你需要的任何地方

当你准备好使用代理时，可以在项目目录中运行 `agent-sdk deploy` 将其部署到 Cursor。该命令会构建代理、为其分配 URL，并在我们的基础设施上启动。你可以从仪表板管理机密和集成，同时继续使用本地可用的相同日志、评测和演练场。

[视频：演示（Mux 播放 ID wSa1Fv1OwV2H8jzVwJYAb0202Op2tQXQPBn3Ew021zTWuk）](https://stream.mux.com/wSa1Fv1OwV2H8jzVwJYAb0202Op2tQXQPBn3Ew021zTWuk.m3u8)

### 代理即代码

代理就是一个项目。`instructions.md` 是提示词。`tools/` 中的每个文件是模型可以调用的一项带类型的操作。`skills/` 存放模型按需加载的过程，`mcp-connections/` 添加来自 MCP 服务器的工具，`channels/` 定义机器人接收和回复消息的位置。`agent-sdk validate` 检查项目，`agent-sdk info` 打印发现的内容。

### 渠道

代理会在以下情况下被唤醒：来自 GitHub、GitLab 和 Bitbucket 的拉取请求、评论和 CI 事件；Slack 中的提及和私信；来自任何提供商的 webhook；以及 cron 计划。GitHub 事件通过你的 Cursor 账号拉取，因此不需要公开的 webhook URL。Slack 开箱即用且支持完善。

每个对话保留自己的会话以及每条消息和工具调用的完整记录。在拉取请求或 Slack 线程上的后续跟进会恢复同一会话。

### 评测

评测会向机器人发送一条固定消息，并断言它做了什么：运行了哪些工具、使用了什么输入以及回复的结构。可在本地或 CI 中运行 `agent-sdk eval`。

`agent-sdk github replay <pr-url>` 将一个真实的拉取请求转换为签名的 webhook 负载并发送给机器人，因此无需等待推送即可测试由 GitHub 驱动的机器人。添加 `--dry-run --fixtures-dir fixtures/` 可将负载保存为评测夹具（fixtures）。

### 开始使用

Agent SDK 现已正式可用。阅读[文档](https://cursor.com/docs)并开始使用。

## 2026-10-16· 云端代理画布与环境改进

### 来自云端代理的画布

云端代理（[Cloud agents](https://cursor.com/docs/cloud-agent)）现在可以在工作过程中构建交互式[画布](https://cursor.com/docs/agent/tools/canvas)。发送链接即可与团队分享完成的画布。

了解更多关于[共享画布](https://cursor.com/docs/agent/tools/canvas#sharing-canvases)的信息。

### Environments API

[Environments API](https://cursor.com/docs/cloud-agent/api/endpoints#environments) 现已推出 beta 版。你可以用它以编程方式创建和管理代理运行所在的云环境。

### 更大、更快的环境

[云端代理环境](https://cursor.com/docs/cloud-agent/setup)现在最多支持 300 个仓库。大型环境的加载速度也快了 5 倍。

## 2026-10-13· Origin 应用市场

Origin 现已集成超过 20 个应用，涵盖部署、CI、代码审查、安全、监控和项目管理，合作伙伴包括 Cloudflare、Linear、Sentry 和 Socket Security。

从今天起，该市场也向公众提交开放，因此任何开发生者工具的团队都可以为 Origin 发布应用。

### 适配你的技术栈的应用

该市场现在包含以下类别的应用：

- **部署：** [Cloudflare](https://cursor.com/codebase/apps/public/cloudflare)、[Netlify](https://cursor.com/codebase/apps/public/netlify)、[Render](https://cursor.com/codebase/apps/public/render)、[Spacelift](https://cursor.com/codebase/apps/public/spacelift-deploy-us) 和 [Vercel](https://cursor.com/codebase/apps/public/vercel)
- **CI：** [Buildkite](https://cursor.com/codebase/apps/public/buildkite)、[CircleCI](https://cursor.com/codebase/apps/public/circleci)、[CloudBees](https://www.cloudbees.com/blog/enterprise-jenkins-now-builds-from-cursor-origin)、[Depot](https://cursor.com/codebase/apps/public/depot)、[EngFlow](https://cursor.com/codebase/apps/public/engflow)、[Namespace](https://cursor.com/codebase/apps/public/namespacelabs) 和 [RWX](https://cursor.com/codebase/apps/public/rwx)
- **代码审查：** [CodeRabbit](https://cursor.com/codebase/apps/public/coderabbitai)、[Greptile](https://cursor.com/codebase/apps/public/greptile) 和 [Tenki](https://cursor.com/codebase/apps/public/tenki)
- **安全：** [Artemis Security](https://cursor.com/codebase/apps/public/artemis-security)、[Semgrep](https://cursor.com/codebase/apps/public/semgrep)、[Socket Security](https://cursor.com/codebase/apps/public/socket-security) 和 [Upwind](https://cursor.com/codebase/apps/public/upwind-security)
- **监控：** [Sentry](https://cursor.com/codebase/apps/public/sentry)
- **项目管理：** [Linear](https://cursor.com/codebase/apps/public/linear)

![Origin 应用市场展示涵盖部署、CI、代码审查、安全、监控和项目管理的应用](images/img-01-54f33a.png)

### 发布到市场

要提交应用：

1. 在你的命名空间中[创建应用](https://cursor.com/codebase/settings/apps)。在构建期间，它仅对你的命名空间可见。
2. 基于 [Origin API](https://cursor.com/docs/api/origin) 构建。应用使用应用 JWT 和安装访问令牌进行认证，接收 webhook 事件，并写回检查运行（check runs）、拉取请求评论和审查结果。
3. 将应用设为公开，然后从应用页面提交，附上 slug、建议的标签和演示视频。视频应展示安装、卸载以及你的核心产品流程。
4. 我们会审核提交内容，并在批准后列出该应用。

![向 Origin 应用市场提交应用](images/img-02-ec37df.png)

### 开始使用

立即在 Origin 应用市场中[试用应用](https://cursor.com/codebase/apps)。

想构建 Origin 应用？从[发布指南](https://cursor.com/docs/origin/apps/publish)和 [Origin API 参考](https://cursor.com/docs/api/origin)开始。

[Origin Apps 插件](https://github.com/cursor/plugins/tree/main/origin-apps)还可以根据实时 Origin API 文档回答问题，并为你已在运行的应用规划迁移到 Origin。

## 2026-10-06· 本地代理的远程控制

你现在可以从 Cursor iOS 应用查看并回复运行在你电脑上的本地代理。

### 开始使用

远程控制（Remote Control）默认对所有用户开启，Enterprise 组织除外。

下载 Cursor iOS 应用并登录。你账号上的电脑会自动出现在应用中。在应用中点击你的电脑，并在 Cursor 桌面应用中批准配对请求。你的本地代理会出现在列表中。点击一个代理即可查看它正在做什么或向它发送消息。

![Cursor iOS 应用中本地代理的远程控制](images/img-03-ac7a15.png)

### 代理继续在你的电脑上运行

远程控制不会将你的代理转移到任何地方。代理继续在你的电脑上运行，应用连接到它。远程控制要正常工作，你的电脑需要保持开机并在线。

### 让电脑保持唤醒

为了防止你在离开时电脑进入睡眠，请在 Cursor 桌面设置的 Remote Control 下开启「Keep this computer awake」（保持此电脑唤醒）。你的电脑需要接通电源并保持盖子打开。

### 面向 Enterprise 团队

远程控制默认开启，Enterprise 组织除外。Enterprise 管理员可以在 Org settings > Security and identity > Remote control 中开启它。

远程控制不依赖云端代理即可工作。

远程控制现已在 [Cursor iOS 应用](https://cursor.com/mobile)中可用。

## 2026-09-23· Rollouts 与 Security Review

今天，我们推出两个用于代码交付最后一公里的 Cursor 机器人。Rollouts 会在每次变更部署时进行监视，并报告其在各个环境中的健康状况。Security Review 会在每个拉取请求上报告可利用的漏洞。

两者现已在 Teams 和 Enterprise 套餐上可用。

### Rollouts

Rollouts 会为每个拉取请求附加一个监视器，在变更部署时观察它，并按环境报告变更健康状况：已验证健康、检测到回归或无法确定。它是 Cursor 版的 [Firetiger](https://cursor.com/blog/firetiger) Change Monitors，使用 Bot Development Kit 重新构建。

[视频：演示（Mux 播放 ID 5Tb5ctSIPf90200no008q8EIiacgKGmFjxrFLk1tAmRmjI）](https://stream.mux.com/5Tb5ctSIPf90200no008q8EIiacgKGmFjxrFLk1tAmRmjI.m3u8)

从仪表板启用它，并连接源代码管理、部署系统和遥测提供商。Rollouts 会在下一个拉取请求开始监视。

##### 监控计划

当拉取请求打开时，Rollouts 会读取差异及其涉及的系统，然后以 PR 评论的形式编写监控计划。计划会列出它识别出的风险、变更预期产生的影响、它将检查的信号，以及任何会导致变更难以验证的观测数据缺口（instrumentation gaps）。在 PR 中编辑计划后，Rollouts 会使用你的版本。

##### 部署跟踪

Rollouts 会在该变更提交的部署事件上被唤醒，并依据你的日志、指标和追踪运行计划。它分别跟踪每个环境，因此同一变更可能在预发布环境通过验证，但在生产环境仍被标记。Rollouts 会同时检查变更的预期效果以及错误和延迟信号，并在得出结论时在 PR 上回报。

##### 回归

当 Rollouts 检测到回归时，它会指出怀疑的变更并通知作者。根据配置，它还可以打开一个回滚 PR 供审查，或将发现交给云端代理修复。Rollouts 目前不会自行合并或回滚。

##### 集成

Rollouts 连接到 Origin 或 GitHub 以获取源代码管理信息，连接到你的持续交付系统以获取部署事件，并连接到 Datadog 和其他遥测提供商以获取信号。功能标志（feature flag）集成即将推出。

### Security Review

Security Review 现已可用。它会在代码库的上下文中读取每个拉取请求，并发布一条审查评论来报告可利用的漏洞。代码风格和质量仍由 Bugbot 负责。

![拉取请求上的 Security Review 评论，报告一个可利用的漏洞及其严重程度和拟议修复](images/img-04-830137.png)

从仪表板为你想审查的仓库启用它。草稿 PR 会被跳过。

##### 它报告什么

Security Review 会查找跨 SQL、命令和模板面的注入，以及认证和授权绕过，包括检查重构后停止运行的校验。它还会标记提交到源代码中的机密和凭据、SSRF 和未验证的重定向、不安全的反序列化，以及引入已知漏洞的依赖变更。它会追踪用户输入从何处进入以及经过了什么。

##### 发现

每个发现都带有严重程度、攻击路径和拟议修复。附上理由忽略某个发现后，Security Review 不会在该 PR 上再次提出它。

##### 团队规则

为你的代码库添加规则，例如外部调用必须经过哪个客户端，或哪些表绝不能从请求处理程序查询，Security Review 会在每个 PR 上执行这些规则。

### 开始使用

Rollouts 和 Security Reviewer 现已在 Teams 和 Enterprise 套餐上可用。从[自动化](https://cursor.com/automations)标签页启用任一机器人。

在接下来的 10 天内，我们会包含用量 credits，以便团队在真实变更上试用 Rollouts。Teams 和 Enterprise 客户分别可获得约相当于 50 次和 500 次变更的 credits。

## 2026-09-10· Cursor Projects

[视频：演示（Mux 播放 ID 7PpKLPBRpzltNUsAM2tITF544siux77yeTAtxXaM5zY）](https://stream.mux.com/7PpKLPBRpzltNUsAM2tITF544siux77yeTAtxXaM5zY.m3u8)

今天，我们在 Cursor 中推出项目（Projects）。项目让你可以承担更大规模的工作，例如一项功能、一次迁移或一个完整的应用。它可以在数月的工作中保持上下文，将任务委派给数千个子代理（subagents），并在无需提示的情况下执行周期性工作。

从左侧导航栏访问项目。项目中的协调器代理（coordinator agent）本身不写代码；它规划工作，将工作委派给实施它的代理，并把完成的工作带回给你检查。协调器会代表你创建和管理代理，根据工作需要并行运行任意数量的代理。

[视频：演示（Mux 播放 ID guK4iheYZylsctjoMBOuaqStvXVcqvHC7KfB022wD9g00）](https://stream.mux.com/guK4iheYZylsctjoMBOuaqStvXVcqvHC7KfB022wD9g00.m3u8)

### 由云端代理驱动

项目在云端的独立计算机上运行，因此合上笔记本电脑不会使它停止。当某些内容需要在你机器上测试时，协调器会启动一个本地代理在那里运行。

### 共享上下文

[视频：演示（Mux 播放 ID pVrq015he7aaw7HqmbsMMYrOMMVmhkOZQn01hqLBhHqSE）](https://stream.mux.com/pVrq015he7aaw7HqmbsMMYrOMMVmhkOZQn01hqLBhHqSE.m3u8)

你不应该每次开始任务时都要重新引导代理上手。每个项目维护一组文件，在其代理使用的每台云端和本地机器之间同步。代理会添加研究内容和产物（artifacts），以及它们学到的关于代码库和你偏好的工作方式的知识。例如，如果一个代理弄清楚了如何测试某个服务，所有未来的代理都可以使用这些说明。共享上下文随项目一起增长，使协调器随着时间推移更加高效。

### 订阅

[视频：演示（Mux 播放 ID F02pXSeJF6CAeEE39x6AM6EHptkXadTzcHwoJ8yNd88o）](https://stream.mux.com/F02pXSeJF6CAeEE39x6AM6EHptkXadTzcHwoJ8yNd88o.m3u8)

让协调器代理关注某个 Slack 频道、按计划运行，或跟进你的所有 PR。这样它就能根据检测到的信号采取行动，而无需等待你的提示。

连接 Slack 并将其指向一个缺陷报告频道，每次收到缺陷时它就会开始委派任务。

项目处于 beta 阶段，从今天起向所有用户逐步推出。

## 2026-09-02· 自托管机器

Cursor 支持**自托管机器（self-hosted machines）**，让你将工具执行完全保留在自己的网络中。

你的代码库、构建产物和机密都保留在你基础设施中运行的内部机器上，而代理在本地处理工具调用。

![Run on 菜单显示 Remote Machines 以及自托管选项 lambda-test、cloud-demo 和 jacks-desktop](images/img-05-5dab9a.png)

### 动态池调度

**我的机器（My Machines）**将单台笔记本电脑或虚拟机连接到你的账号，用于个人工作流。

**团队池（Team pools）**是为团队或企业命名的 worker 队列。容量可以随着请求到达而扩展，并在 worker 断开时收缩，因此你的自托管机器可以随需求伸缩。池不绑定到某个仓库：为池命名后，任何可用的 worker 都可以领取请求。

池还可以让空闲机器休眠，然后在后续请求到达时于重连窗口内恢复，因此你不必仅为下一个提示保持昂贵的容量热备。

![Cloud Agents 仪表板列出各自托管机器池及活跃和空闲 worker 数量](images/img-06-9f1f88.png)

### 在你的沙箱上运行

云端代理现在可以在[你已在使用的基础设施](https://cursor.com/docs/cloud-agent/self-hosted/integrations)上执行，包括 AWS Lambda、Coder、Cloudflare、Daytona、Modal、Namespace、Vercel 和 E2B。

### 在 Linux 和 Mac 上使用计算机

自托管 worker 现在支持在 Linux 和 Mac 上使用计算机（computer use）。安装合适的桌面软件包后，代理可以点击、输入、截屏并驱动浏览器。你可以观看其桌面，也可以从 Cursor 接管控制。

## 2026-08-27· 无需仓库，从零开始

云端代理不再需要连接 GitHub 或其他第三方源代码管理（SCM）提供商才能开始。直接开始提示，然后将工作保存到 Cursor Origin 仓库。

### 开始使用

在仓库选择器中选择 **Start from scratch**（从零开始），然后提示代理。Cursor 会在后台为你创建一个 Origin 仓库。

![仓库选择器中的从零开始选项](images/img-07-f42e4e.png)

### 随时将其变为真正的仓库

当代理的构建结果令你满意后，点击 **Create repo**（创建仓库）按钮将工作保存到 Origin 仓库。选择一个自定义名称或从建议名称中挑选一个，然后将可见性设为私有或内部。你会得到一个完整脚手架化的 Origin 仓库，可以分享或继续在其上构建。转到 Codebase 标签页即可找到你的仓库并访问你的项目。

[视频：演示（Mux 播放 ID yEdl83bhgp2jxRDt2FWFXUEiz4cheJgy64qFPxSqNRI）](https://stream.mux.com/yEdl83bhgp2jxRDt2FWFXUEiz4cheJgy64qFPxSqNRI.m3u8)

### 直接在浏览器中实时预览

Cursor 现在会将云端代理的实时环境端口转发直接送到你的浏览器，因此你可以预览它并使用设计模式等工具。

### 发布你的工作

连接 Vercel 账号并点击发布，即可为你构建的内容获得一个可访问的 URL。

[视频：演示（Mux 播放 ID 3oSuYfWwhu5oxtFIWtolOleAS02gGKQX1g00vVR4p02UfE）](https://stream.mux.com/3oSuYfWwhu5oxtFIWtolOleAS02gGKQX1g00vVR4p02UfE.m3u8)

使用发布功能需要 Vercel 账号。

立即[开始使用](https://cursor.com/agents)。

## 2026-08-19· 云端代理与 Cursor Harness 改进

我们持续改进云端代理和 Cursor 执行框架（harness），使始终在线的代理能够作为一个系统运作，自行构建和交付软件，无需在每个循环中人工干预。

通过此版本，云端代理可以响应事件自动接手工作、坚持目标直到达成，并在长时间运行的会话中保持方向。

### 订阅

Cursor 现在可以监控你的 PR、关注 Slack 线程或运行计划任务。Cursor Agent 订阅一个事件源（线程或对话），并在有事情发生时唤醒。订阅目前仅适用于云端代理。

云端代理会自动订阅它们创建的 PR 并推动其完成，修复 CI 并处理机器人评论。在 Slack 中，可以询问 `@cursor check back in an hour and keep going until that feedback is in`。

### 自定义模式

可将任何技能用作自定义模式（Custom Mode）：一个在聊天中保持固定的技能。自定义模式让代理专注于某项技能——可以将其理解为「始终开启」的技能。

在 `/` 中选择一个技能，按 ⌥⏎（Mac）或 Alt+Enter（Windows），或选择 **Use as Mode**（用作模式）。

### 子代理运行在自己的机器上

子代理现在可以在自己的虚拟机上运行。每个子代理都会在其独立的云环境中获得一份隔离的项目副本和干净的上下文。

让子代理在全新的环境中测试父代理的变更，或让它们并行群发（swarm）独立修复而不发生冲突。试试 `run a swarm of subagents to test my app for bugs, each in its own environment`。

### /goal

使用 `/goal` 为代理设定一个长期目标，让它持续努力直到完全完成。

在新聊天中试试 `/goal fix all flaky tests and make CI green`。可将其与自定义模式搭配以遵循操作手册，或与 `/loop` 搭配进行周期性检查。

### 操控改进

你现在可以在代理工作时发送消息来操控它，而不会打断它。后续消息会等待下一次工具调用，而不是在代理行动中途将其打断。

输入后续消息并点击 Send now，或按两次 ⏎。

## 2026-08-17· Origin 代码托管

Cursor 现在可以托管你的代码。

Origin 从今天起以早期 beta 在所有付费套餐上逐步推出。我们从基础功能开始，为代理规模而设计：仓库、拉取请求、代码浏览和 GitHub 同步。代理原生功能即将推出。

[视频：演示（Mux 播放 ID 77mdVzn4etNKg8d1jf5lxNv5jM9pskqlMx2UFl3bMxU）](https://stream.mux.com/77mdVzn4etNKg8d1jf5lxNv5jM9pskqlMx2UFl3bMxU.m3u8)

### Origin Repos

新的 **Codebase** 标签页是 Origin 仓库的所在。

点击 **+New** 创建新仓库并为其命名。完成后，页面会展示如何安装 CLI，以及如何克隆仓库或推送本地项目的命令。推送后，你的代码就托管在 Origin 上。

对于由 Origin 托管的仓库，Origin 是唯一可信来源（source of truth）。推送落到 Origin，GitHub 不在链路中。

[视频：演示（Mux 播放 ID nyet53wYAxz6cwoy3XA52GMM02nbmnDVIL9gxLlrlnO00）](https://stream.mux.com/nyet53wYAxz6cwoy3XA52GMM02nbmnDVIL9gxLlrlnO00.m3u8)

创建第一个仓库时请为你的代码库命名。该名称会成为每个仓库 URL 的一部分：cursor.com/codebase/`acme-corp`。

### 引入你的 GitHub 仓库

你的 GitHub 仓库可以与 Cursor 托管的仓库并列存在。将 GitHub 连接到 Cursor，选择你的组织，你会看到可以同步的仓库。选择一个，Cursor 会将其拉取进来。你决定同步哪些内容，并可随时断开某个仓库。任何对已同步仓库拥有读取或写入权限的人也可以在 Cursor 中查看它。

已同步的仓库实时更新。你可以浏览、搜索并从 Origin 中的副本拉取。对于已同步的仓库，GitHub 仍是唯一可信来源：推送继续发往 GitHub，Origin 镜像结果。每个仓库名称旁的图标会告诉你哪些由 Cursor 托管、哪些来自 GitHub。

[视频：演示（Mux 播放 ID ZfBbwlFeOEygTrSvx7Z5P2xaDc7nVDAb5f00zwDoHRYo）](https://stream.mux.com/ZfBbwlFeOEygTrSvx7Z5P2xaDc7nVDAb5f00zwDoHRYo.m3u8)

### 拉取请求

每个仓库都有拉取请求。打开一个即可查看时间线、提交、检查和变更的文件。审阅差异、发表评论并合并。

[视频：演示（Mux 播放 ID 01kV6uQe602ZFmKiy9k3HrZYrbL7VEEI9jQ95llkYzRKg）](https://stream.mux.com/01kV6uQe602ZFmKiy9k3HrZYrbL7VEEI9jQ95llkYzRKg.m3u8)

已同步仓库上的拉取请求双向同步：在 Cursor 中评论会发布到 GitHub，在 GitHub 上回应或回复会在几秒内显示在 Cursor 中。在 GitHub 上分配给你一个审查任务？直接从 Cursor 审查并合并它。

[视频：演示（Mux 播放 ID pXPC02zZSXlgtjckYmNsO6HdTteFSN6NY8NBf00wEXyso）](https://stream.mux.com/pXPC02zZSXlgtjckYmNsO6HdTteFSN6NY8NBf00wEXyso.m3u8)

### 每个仓库中的代理

你的代码、PR 和代理现在都在同一个地方。就你正在浏览的代码向 Cursor 提问。它可以回答、做出更改、更新 PR 或推送分支。

[视频：演示（Mux 播放 ID bZTgDTCIiQ5kcK201GStxQ00hVKyxFbZegPi2RYznQTb00）](https://stream.mux.com/bZTgDTCIiQ5kcK201GStxQ00hVKyxFbZegPi2RYznQTb00.m3u8)

### Cursor 仓库的应用扩展

我们正在构建一个应用生态系统，让你的整个技术栈与 Origin 无缝协作。与 Vercel、Depot 和 Buildkite 的集成已经可用，更多集成即将推出。

从仓库的 **Apps** 标签页连接 Vercel，每个 PR 都会获得一个预览部署，你可以在其中测试并发表评论。合并后即发布到生产环境。对于 CI，连接 Depot 或 Buildkite。两者都运行你现有的 GitHub Actions 工作流，Buildkite 还会运行其原生流水线。

![连接到 Origin 仓库的 Vercel、Depot 和 Buildkite 应用](images/img-08-cf34a3.png)

### 设置

每个仓库都有设置。检查 GitHub 仓库的同步状态、管理谁有访问权限，以及查看已连接的应用。

![Origin 仓库设置，显示同步状态、访问权限和已连接的应用](images/img-09-89c263.png)

Origin 从今天起以早期 beta 向所有付费套餐用户逐步推出，管理员选择退出的企业组织除外。为你的代码库命名并创建第一个仓库。

在我们的[文档](https://cursor.com/docs/origin)中了解更多，或立即[开始使用](https://cursor.com/codebase)。

## 2026-08-13· 借助 Builds，云端代理启动速度提升至 3 倍

代理在就绪的环境中能发挥最佳表现：仓库已克隆、依赖已安装、安装脚本已运行。

此版本引入**构建（builds）**：Cursor 在后台预先准备的开发环境即用副本。代理直接启动到就绪环境中，无需每次会话从头设置。Builds 随 Cloud Agents 提供，不额外收费。

[视频：演示（Mux 播放 ID ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s）](https://stream.mux.com/ViYArQ01v4qyb9tk92kH02q025jj1elx5UwgVtyJ01UDv01s.m3u8)

### 更快的启动

Cursor 会定期运行你的环境的新构建。构建成功后，它就成为未来代理启动所用的环境。Cursor 会保持热副本就绪，让下一个代理无需等待。在内部，我们的环境现在启动速度快了 10 倍，首个 token 时间（time to first token）快 3 倍。

将可以提前准备的所有内容放在[安装命令](https://cursor.com/docs/cloud-agent/builds#what-runs-during-a-build-and-an-agent-start)中。启动命令仍会在你首次提示代理时运行，应专注于需要在会话中保持最新的服务。

### 更具韧性的代理运行

当错误的提交或依赖更新破坏你的环境时，代理会继续使用上一次成功的构建。损坏的构建永远不会变为活跃状态，你会收到问题通知，代理会在你后台调试期间继续工作。

### 构建历史和调试

每个环境在 Cloud Agents 仪表板中都有一个 **Builds** 标签页。你可以检查构建状态、日志、提交 SHA，以及每次代理运行使用了哪个构建。代理也可以使用内置工具检查和管理构建。

![Cloud Agents 仪表板中的构建详情，包括日志和提交 SHA](images/img-10-a99405.png)

### 开始使用

新环境会自动使用 Builds。对于现有环境，请在 [Cloud Agents 仪表板](https://cursor.com/dashboard/cloud-agents#environments)中打开它，转到 **Builds** 标签页，然后点击 **Enable Builds**（启用 Builds）。或者先点击 **Run setup agent**（运行设置代理）来测试迁移并查看任何建议的配置更改。

你还可以手动触发构建、用代理调试失败的构建，并通过可配置的阈值控制过期构建的刷新方式。

在我们的[公告文章](https://cursor.com/blog/builds)和[文档](https://cursor.com/docs/cloud-agent/builds)中了解更多。

## 2026-08-03· Google Workspace 插件

Cursor 现在可以在你的 Google Workspace 中读取、写入并执行操作。

新的插件让编码代理直接访问 Gmail、Google Drive 和 Calendar，因此你无需离开 Cursor 即可提取上下文、起草和更新文件，以及管理收件箱和日历。

安装插件以连接：

- **[Google Drive](https://cursor.com/marketplace/cursor/google-drive)：** 搜索文件和文件夹、打开和下载内容、创建和整理文件
- **[Gmail](https://cursor.com/marketplace/cursor/gmail)：** 搜索和阅读邮件、起草和发送消息、应用标签并管理线程
- **[Google Calendar](https://cursor.com/marketplace/cursor/google-calendar)：** 读取日程、创建和更新事件、查找空闲时间

在 [Cursor Marketplace](https://cursor.com/marketplace)中浏览新插件，或从 Cursor 中的 Customize 页面安装它们。在我们的[文档](https://cursor.com/docs/plugins)中了解更多。

## 2026-07-29· Cursor 现已登陆 iPad

适用于 iPad 的 Cursor 现已在所有付费套餐上可用。

iPhone 和 iPad 均新增：帮助保持条理的收件箱，以及覆盖整个 PR 的审查体验。随时随地创建、审查和合并。

### 为大屏幕而构建

[视频：演示（Mux 播放 ID EWno4va5z7TyVPPA5ApJ01QSyr6PeiFSqkbyZavOxN600）](https://stream.mux.com/EWno4va5z7TyVPPA5ApJ01QSyr6PeiFSqkbyZavOxN600.m3u8)

iPad 布局围绕额外空间重新构建。侧边栏聊天保持固定，让你可以同时查看多个代理运行。分屏让审查面板在聊天旁边保持打开，文件差异完整渲染。

标注也有更多操作空间。附加截图后，点击即可在特定位置添加评论，或用 Apple Pencil 直接在图像上绘制。

### 完整的审查界面

在 iPhone 和 iPad 上，审查屏幕现在覆盖完整的 PR：评论、检查和批准。添加或更改审查者、阅读评论，并提示代理解决它们。从代理输出到已合并 PR 的整个流程现在可以随身携带。

[视频：演示（Mux 播放 ID hBsywc3W502eCHkwFuWDUFmE6pQzelcgIYam4k02hQx1Y）](https://stream.mux.com/hBsywc3W502eCHkwFuWDUFmE6pQzelcgIYam4k02hQx1Y.m3u8)

### 收件箱

收件箱（Inbox）帮助你和你代理保持条理。查看哪些正在进行、哪些需要你关注，以及哪些 PR 正在审查中。

![Cursor for iPad 上的收件箱](images/img-11-9abdc5.png)

### Cursor iPhone 与 iPad 版的其他改进

- 支持 Bitbucket 和 Azure DevOps 源代码管理
- 多 PR 会话：当一个聊天创建多个 PR 时，现在可以打开每一个，而不只是最后一个。
- 直接在应用中切换你所属的团队

[下载 Cursor 应用](https://apps.apple.com/app/cursor/id6767085653)或阅读我们的[文档](https://cursor.com/docs/cloud-agent/mobile)了解更多。

## 2026-07-28· Cursor Start

我们推出 [Cursor Start](https://cursor.com/blog/cursor-start-india)，这是面向印度开发者的新套餐，每月 ₹649，通过本地定价和 UPI 让日常的代理式开发触手可及且支付便捷。

印度现有的 Free 用户可以从[仪表板](https://cursor.com/dashboard?modal=plan-selection)升级套餐。印度新用户可以访问 [cursor.com/signup](https://cursor.com/signup)，并在引导流程中选择 Start 套餐。

Start 按月计费并自动续订，自 2026 年 7 月 28 日起可用。

Cursor Start 包含：

- **充裕的 Cursor 模型使用额度：** Grok 和 Composer，使用量足以每天用代理进行构建。
- **始终在线的云端代理**，在你继续工作的同时构建、测试和交付代码。
- **带有远程控制的 Cursor for iOS**，让你可以从手机启动和操控代理。
- **插件、MCP 服务器、hooks 和 skills**，用于在各类工作流中扩展 Cursor。
- **本地定价**：每月 ₹649，含税，以 INR 计费，支持 UPI 或银行卡。

在我们的[公告](https://cursor.com/blog/cursor-start-india)和[文档](https://cursor.com/docs/models-and-pricing)中了解更多。

## 2026-07-22· Cursor Router

Auto 模式现在由 Cursor Router 驱动。

[Cursor Router](https://cursor.com/blog/router) 是我们的智能模型路由器。它分析每个请求，并将其发送给适合该工作的模型。前沿模型处理对它们有要求的工作。高性价比模型处理其余工作。

### 优化模式

[视频：演示（Mux 播放 ID AC024YXVlowL4Il401J53YRrYDr7ycm4XAe01bRcBZSEyo）](https://stream.mux.com/AC024YXVlowL4Il401J53YRrYDr7ycm4XAe01bRcBZSEyo.m3u8)

选择 Auto，然后选择路由器的优化方式：

- **智能（Intelligence）：** 前沿品质，匹配最昂贵、最强大的模型，这些模型可能超出日常使用的承受范围。
- **平衡（Balance）：** 强大品质，匹配大多数人喜欢日常使用的前沿模型。
- **成本（Cost）：** 良好品质，在优化 token 支出的同时达到可用的最高智能水平。

Balance 和 Intelligence 按被路由到的模型费率计费。每种模式都让你沿着成本-智能帕累托前沿（cost-intelligence pareto frontier）移动。

### 管理员控制

[视频：演示（Mux 播放 ID DGBWaIvClPyn78KuqYqlGXLYpP5zD5nUSIayseGcp6I）](https://stream.mux.com/DGBWaIvClPyn78KuqYqlGXLYpP5zD5nUSIayseGcp6I.m3u8)

管理员可以按团队或群组启用路由器、限制成员可以使用的优化模式、设置默认模式，以及允许或阻止底层模型。

Cursor Router 可在桌面、web、iOS、CLI 和我们的 SDK 中使用。它在 Teams 套餐上默认开启。Enterprise 管理员可以从仪表板启用它。

在我们的[公告](https://cursor.com/blog/router)和[文档](https://cursor.com/docs/cursor-router)中了解更多。

#### 改进↓↑

- 按任务类型和复杂度对每个请求进行分类
- 优化模式：Cost、Balance 和 Intelligence
- 管理员控制：按团队和按群组启用、模式限制、默认模式，以及模型允许和阻止列表
- 路由到的模型可以显示或隐藏（默认隐藏）
- 用于统一采用 Auto 的软性执行和硬性执行选项
- 要求将 Grok 4.5 作为高性价比路由选项
