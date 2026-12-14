---
title: "Cloud Agents"
linkTitle: "Cloud Agents"
date: 2026-12-13
originalTitle: "Cloud Agents"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [运行环境, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Cloud Agents 沿用与本地 agent 相同的基本机制，但跑在云端隔离 VM 上，拥有克隆好的仓库、装好的依赖、secrets、启动命令与网络访问这套完整开发环境。可从 iOS、网页、桌面端、Slack 的 `@Build`、GitHub 的 `@cursor`、Linear 与 API 启动；环境可用 agent 引导配置、保存快照或在 `.cursor/environment.json` 写 Dockerfile，Builds 提前在后台准备。运行期由 Grok Build 管理 VM 的开通、隔离、快照与容量，团队可加 secrets、限制出站域名或用自托管机器。云端用团队配置的 MCP，只运行仓库 `.cursor/hooks.json` 里的 command 类 hook，产出可合并的 PR 与截图、视频、日志等产物。

**保留理由**：说明同一 harness 迁移到云端后哪些机制保留、哪些被替换（环境快照、团队级 MCP、hook 子集、远程桌面接管），是理解本地/云端能力边界与交付形态的一页。

---

Cloud Agents

\[图：Agents Window 中的 Cloud Agents：侧边栏里几个 agent 各自在自己的机器上工作，圆环逐渐填满；打开的那一个正部署到 staging，交回一段演示走查和一张截图，并打开 pull request。]

Cloud agents 沿用相同的 [agent 基础知识](/build/agents-window/learn/agents)，但运行在云端的隔离 VM 中，拥有完整的开发环境，而不是在你的本机上运行。开发环境与你笔记本上的设置类似：克隆好的仓库、装好的依赖、secrets、启动命令和网络访问。

高效的开发环境让 agent 对代码库和组织有完整上下文，从而能测试并验证自己的工作。

## 为什么使用 Cloud Agents？

你可以并行运行任意多个 agent，而且它们不需要你的本机连接互联网。Cloud Agents 在设计上支持多人协作，队友可以从 Slack、Microsoft Teams、Jira、Linear 和 GitHub 等共享界面共同驾驭同一个 agent。

因为拥有自己的虚拟机，cloud agents 可以构建、测试并与改动后的软件交互。它们还可以用计算机控制桌面和浏览器。Cloud agents 支持 [MCP 服务器](/build/agents-window/mcp)，从而能访问数据库、API 和第三方服务等外部工具与数据源。

Cloud agents 还可以在多仓库环境中运行。当一项任务横跨独立的前端、后端、基础设施或共享库仓库时，就用它。agent 可以检查整个工作区，做协同一致的改动，并在它改动的仓库中打开 pull request。

## 如何访问

> [!NOTE]
>
> 在任何人能从仓库启动 cloud agent 之前，Grok Build 的账户管理员需要为账户连接源代码管理。设置 [GitHub（Cloud 和 Enterprise Server）](/build/agents-window/integrations/github)、[GitLab（Cloud 和 Self-Hosted）](/build/agents-window/integrations/gitlab)、[Bitbucket Cloud](/build/agents-window/integrations/bitbucket) 或 [Azure DevOps](/build/agents-window/integrations/azure-devops)。不想用仓库起步时，使用[从零开始](/build/agents-window/cloud-agent/setup#start-from-scratch)。

你可以在任何工作的地方启动 cloud agents：

1. **Grok Build for iOS**：从 [Grok Build iOS 应用](/build/agents-window/cloud-agent/mobile) 启动和管理 agent
2. **Web**：在任何设备上通过 [Grok Build web 应用](https://cursor.com/agents) 启动和管理 agent
3. **Grok Build Desktop**：在 agent 输入框下方的下拉菜单中选择 **Cloud**
4. **Slack**：使用 `@Build` 命令启动 agent
5. **GitHub 或 Bitbucket**：在 GitHub 的 PR 或 issue 下评论 `@cursor`，或在 Bitbucket 的 PR 下评论 `@build`，以启动 agent
6. **Linear**：使用 `@Build` 命令启动 agent
7. **API**：用 API 启动 agent

> [!TIP]
>
> 在 **Android** 上，用 Chrome 打开[该 web 应用](https://cursor.com/agents)，
> 点击 **Install App** 安装为渐进式 Web 应用（PWA）。原生 iPhone 和 iPad 应用以及更多移动端选项见
> [Grok Build for iOS](/build/agents-window/cloud-agent/mobile)。

[在 Slack 中使用 Grok Build](/build/agents-window/integrations/slack)——进一步了解如何设置和使用 Slack 集成，包括触发 agent 和接收通知。

## 工作原理

### 仓库提供方连接

Cloud agents 从 GitHub、GitLab、Azure DevOps Services 或 Bitbucket Cloud 克隆你的仓库，在单独的分支上工作，然后把改动推送到你的仓库以便交接。

你需要对仓库以及任何依赖仓库或子模块有读写权限。

### 环境

agent 的能力不会超过它运行的环境。一个能写代码但无法运行测试、查询服务或访问 API 的 agent，无法闭环完成工作。

不为 cloud agents 设置开发环境，就像不给你的工程师配电脑。这就是为什么环境设置是提升 cloud agents 效能最重要的一步。它让 cloud agents 像工程师那样工作：写代码、测试并验证工作、交付软件。

你可以用 agent 主导的配置、保存的快照，或 `.cursor/environment.json` 中的 Dockerfile 来配置环境。开始使用见 [Cloud agent 设置](/build/agents-window/cloud-agent/setup)。[Builds](/build/agents-window/cloud-agent/builds) 在后台为每个环境做准备，好让 agent 启动时仓库和依赖都已就绪。

Cloud Agents dashboard 显示 agent 使用了哪个环境和哪次 Build，以及环境详情和版本历史。在 agent 页面中，把鼠标悬停在页面顶部的仓库名上，可以查看该次运行使用的环境。配置细节见 [Cloud agent 设置](/build/agents-window/cloud-agent/setup)。

### 运行时与环境控制

Grok Build 为每个 Cloud Agent 管理 VM 的开通、隔离、快照、启动、产物和容量。你可以添加 secrets、限制出站域名、用 Tailscale 或类似客户端连接私有网络，并对受支持的源代码管理路径使用私有连接。

完整的环境与网络控制见 [Cloud Agent 安全与网络](/build/agents-window/cloud-agent/security-network)。要让自己管理的硬件执行工具调用，见[自托管机器](/build/agents-window/cloud-agent/self-hosted)。

## 模型

Cloud Agents 使用一组精选的模型。对于受支持的模型，你可以选择上下文窗口大小。

## MCP 支持

Cloud agents 可以使用为你的团队配置的 [MCP（Model Context Protocol）](/build/agents-window/mcp) 服务器。在[该 web 应用](https://cursor.com/agents)中通过 MCP 下拉菜单添加和管理 MCP 服务器。

HTTP 和 stdio 两种传输都受支持。需要 OAuth 的 MCP 服务器支持 OAuth。设置细节见 [Cloud Agent 能力](/build/agents-window/cloud-agent/capabilities)。

Cloud Agents 还内置一个 [Grok Build Cloud MCP](/build/agents-window/cloud-agent/capabilities#grok-build-cloud-mcp)，用于运行诊断，包括 transcript、运行事件、环境详情和设置日志。

## Hooks 支持

Cloud agents 运行你仓库中 `.cursor/hooks.json` 里的基于命令的 hooks。在 Enterprise 套餐上，它们还会运行团队 hooks 和企业管理的 hooks。

这样当工作在云端运行时，格式化工具、审计脚本和策略检查仍然生效。受支持的 hooks 包括工具与文件 hooks（`preToolUse`、`beforeShellExecution`、`afterFileEdit`），以及生命周期 hooks（`beforeSubmitPrompt`、`subagentStart` / `subagentStop`、`preCompact`、`afterAgentResponse` / `afterAgentThought` 和 `stop`）。

在只读环境中的早期探索回合里 hooks 不会运行；一旦 agent 有了可写环境，它们就开始运行。有些 hooks 是 IDE 特有的（Tab hooks、`workspaceOpen`）。来自 `~/.cursor/hooks.json` 的用户级 hooks 也不可用，因为云端 VM 无法访问你本地的 home 目录。

完整的支持矩阵与细节见 [Hooks：Cloud agent 支持](/build/agents-window/hooks#cloud-agent-support)。

## 产物与远程桌面控制

Cloud agents 产出的 pull request 已可合并，并附带演示改动的产物。你也可以控制 agent 的远程桌面，亲自使用被改动的软件。

* **产物（Artifacts）**：agent 生成截图、视频和日志，让你确切看到改了什么，以及 agent 如何验证自己的工作。
* **远程桌面控制（Remote desktop control）**：接管 agent 的桌面，在完整的开发环境中亲自测试软件，而无需在本地检出一个分支。把控制权交回 agent，让它继续工作。

产物、计算机使用和远程桌面控制的细节见 [Cloud agent 能力](/build/agents-window/cloud-agent/capabilities)。

## 与团队共享 agents

队友可以直接在 [Slack](/build/agents-window/integrations/slack)、[Microsoft Teams](/build/agents-window/integrations/microsoft-teams) 和 [Jira](/build/agents-window/integrations/jira) 等多人协作界面中协作处理 Cloud Agents，或打开共享的 agent URL 查看其对话、代码改动和产物。

从多人协作界面启动的 agents 默认运行在团队拥有的服务账号下，因此个人 secrets 不会留在机器上，而队友可以一起驾驭同一个 thread。每条消息都使用发送者自己的 MCP 连接、批准、PR 与提交归属以及计费。

Agents 对启动它时所属 Grok Build 团队的成员可见。Grok Build 还会核验每个人的仓库访问权限：要查看或跟进队友的 agent，在 [Integrations](https://grok.com/dashboard/integrations) 下连接你自己的源代码管理账号，并确保你有权访问该 agent 工作过的仓库。仅有团队成员身份并不授予访问权限。

谁能向 agent 发送后续消息由[团队 follow-ups](/build/agents-window/cloud-agent/settings#team-follow-ups) 控制。

## 相关页面

* 进一步了解 [Cloud agent 能力](/build/agents-window/cloud-agent/capabilities)。
* 进一步了解 [Cloud agent 设置](/build/agents-window/cloud-agent/setup)。
* 进一步了解 [Cloud Agent Builds](/build/agents-window/cloud-agent/builds)。
* 进一步了解 [Apps](/build/agents-window/cloud-agent/apps)。
* 进一步了解 [Cloud agent 安全](/build/agents-window/cloud-agent/security-network)。
* 进一步了解 [OIDC tokens](/build/agents-window/cloud-agent/identity)。
* 进一步了解 [Agent 元数据](/build/agents-window/cloud-agent/metadata)。
* 进一步了解 [Cloud agent 设置项](/build/agents-window/cloud-agent/settings)。

## 计费

Cloud Agents 像其他 agent 工作一样消耗你套餐的用量，按所选模型的[费率](/build/agents-window/models-and-pricing#model-pricing)计算。在[旧的按请求计费套餐](/build/agents-window/account/pricing/request-based-legacy)上，它们按 API 费率加上 [Max Mode](/build/agents-window/help/ai-features/max-mode) 附加费计入你的包含请求。你可以选择上下文窗口大小，更大的上下文窗口会增加 token 用量和成本。首次开始使用时，系统会要求你设置支出上限。

## 故障排查

**agent 运行没有启动**

* 确认你已登录，并已连接 GitHub、GitLab、Azure DevOps 或 Bitbucket 账号。
* 检查你是否有必要的仓库权限。
* 你需要包含 Cloud Agents 的套餐：Premium 及以上、Teams、Enterprise，或旧的付费套餐。Free 和 Plus 不包含它们。

**我的 secrets 对 cloud agent 不可用**

* 确认你已在 [grok.com/dashboard/cloud-agents](https://grok.com/dashboard/cloud-agents) 添加 secrets
* Secrets 以工作区/团队为范围；确认你使用的是正确的账号
* Secrets 在 agent 启动时注入。已经在运行的 agent 不会获取新的 secrets，所以添加后要启动新的 agent

**找不到 Secrets 标签页**

* 如果看不到它，确认你有必要的权限

**快照会复制 .env.local 文件吗？**

快照保存你的基础环境配置（已安装的软件包、系统依赖等）。
如果在创建快照时包含 `.env.local` 文件，它们会被保存。不过，推荐在 Grok Build 设置的 Secrets 标签页中管理环境变量。

**队友打不开我的 agent**

* 该队友必须与你属于同一个 Grok Build 团队。
* 他们需要在 [Integrations](https://grok.com/dashboard/integrations) 下连接自己的源代码管理账号，并有权访问该 agent 工作过的仓库。
* 细节见[与团队共享 agents](#share-agents-with-your-team)。

**Slack 集成不工作**

确认你的工作区管理员已安装 Grok Build Slack 应用，并且你
有相应的权限。

## 命名历史

Cloud Agents 以前叫作 Background Agents。
