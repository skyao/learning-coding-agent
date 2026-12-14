---
title: "Codex 文档：云端环境"
linkTitle: "云端环境"
date: 2026-12-04
originalTitle: "Cloud environments"
sourceUrl: "https://learn.chatgpt.com/docs/environments/cloud-environments"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [运行环境, 安全, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex Cloud 在云端运行编码任务，每个任务有独立工作区；可创建并发布可复用环境，Codex 会检查仓库、安装依赖并测试工作流，设置记录为 Install script 与 Start skill 两个字段。环境变量直接传给程序，network secret 则让程序只拿到占位符、由代理为允许的 HTTPS 域名替换真实值；互联网访问可全开或按 Package managers 预设与指定域名限制，另可通过 Tailscale 访问私有网络（TCP 经 `proxy:8088`），并用 OIDC 获取 AWS、Google Cloud、Azure 的短期凭据。VM 默认资源为 Plus 2 vCPU/8 GiB/8 GiB，Pro、Business、Enterprise 为 4 vCPU/16 GiB/32 GiB，任务保存的 VM 状态默认可恢复 7 天；还说明了 Slack 与 Microsoft Teams 触发、不支持自托管 GitHub Enterprise Server，以及 Codex Cloud (Legacy) 计划弃用。

**保留理由**：云端运行环境的完整官方参考，涵盖环境创建、凭据与网络控制、VM 规格和已知限制，是运行环境维度的一手依据。

---

Cloud environments

Codex Cloud 在云端运行编码任务，因此即使你的电脑处于睡眠状态，工作也能继续。你可以在 Web、移动端或桌面应用中使用它来编辑代码、运行命令和查看结果。

每个云任务在自己的工作区中运行。如果默认环境可用，你无需选择仓库即可开始。要在多个任务间复用一套设置，选择[**Create environment**](#create-and-publish-an-environment)，挑选任务需要的仓库、依赖、工具和访问设置，然后发布该环境。

入门介绍见 [Codex Cloud 概览](https://learn.chatgpt.com/docs/cloud)。

**Codex Cloud (Legacy)** 继续支持 Code Review 以及 Linear 和 GitHub 集成。我们计划弃用这一体验。要为此类工作流创建和管理环境，见[旧版指南](https://learn.chatgpt.com/docs/environments/cloud-environment)。

## 在 Codex Cloud 中启动任务

在 Web 或[桌面应用](https://learn.chatgpt.com/docs/app)中，选择 **Work in** > **Cloud**。在移动端，打开 **Codex**。如果选择器中显示 **Default environment**，选中它并描述你的任务。

> 示意图：桌面应用的 Work in 菜单，Cloud 已打开，Default environment 被高亮

- **不使用项目**：你无需仓库即可开始。例如，让 Codex 用示例数据编写并测试一个脚本。如果任务之后需要现有代码，告诉 Codex 克隆哪个仓库。
- **从桌面应用中的项目开始**：当该项目的关联仓库托管在 GitHub.com 上且你已连接 GitHub 账户时，默认环境可以自动使用这些仓库。这种自动项目设置不包括 GitLab 仓库。

向正在运行的任务添加仓库与这种自动项目设置是两回事。你可以让 Codex 克隆环境能够访问的仓库，包括在移动端启动任务时。要通过仓库选择器检出 GitLab.com 仓库，请在 Web 或桌面应用中[创建可复用环境](#create-and-publish-an-environment)。

要使用你已准备好的设置或别人共享给你的设置，请改为选择已发布的环境。在 Enterprise 工作区中，使用你有权访问的已发布环境。管理员可以[审查工作区访问权限](https://learn.chatgpt.com/docs/enterprise/admin-setup#step-5-configure-codex-cloud)。

### 复用运行中任务的设置

如果桌面应用在 **Environment** 下的 **Cloud** 旁显示 **Edit**，你无需离开聊天即可配置该任务。

1. 选择 **Edit**，查看仓库、脚本和访问设置。
2. 选择 **Apply to this chat**，在当前任务中应用你的更改。
3. 要复用 **Default environment** 的设置，选择 **Save for future chats**，输入名称，然后选择 **Save environment**。

在你启动另一个任务时选择这个命名环境。重新打开原来的聊天可继续使用该任务的文件工作。

## 创建并发布环境

当你希望在多个任务间复用仓库、工具或访问设置时，在 Web 或[桌面应用](https://learn.chatgpt.com/docs/app)中创建可复用环境。用你的 ChatGPT 账户登录：

1. 在一个新任务中，选择 **Work in** > **Cloud**，打开 **Select environment**，然后选择 **Create environment**。
2. 选择要检出的仓库。如有提示，连接 GitHub。如果仓库选择器中提供 GitLab，选择你的 GitLab.com 连接并搜索该仓库。
3. 选择 **Get started**。Codex 会检查仓库、安装依赖和工具，并测试工作流。
4. 在有询问时补充缺失的访问权限或信息。你也可以请求特定的版本、命令或服务。
5. 查看设置报告、配置和文件。处理未完成的工作，保存更改，然后选择 **Publish**。
6. 出现 **Environment published** 后，选择 **Start a new task** 并描述你希望 Codex 做什么。

你也可以从 **Settings** > **Codex Cloud** > **Environments** > **Create environment** 开始。

  

> 示意图：桌面应用的环境选择器，已保存环境下方是 Create environment 和 Manage environments

保存会存储配置；部分设置会立即作用于当前活动的设置。发布会为新区任务捕获已准备好的文件系统。共享则控制谁可以使用该环境。

<a id="default-universal-image"></a>
<a id="automatic-setup"></a>
<a id="manual-setup"></a>

## 自定义安装与启动

Codex 会从你的仓库中识别运行时、包版本、工具和服务。在对话中逐步完善设置；你无需自己编写安装脚本。

Codex 可以把测试过的设置记录到两个字段中：

- **Install script：** 安装依赖和准备开发资源的命令。
- **Start skill：** 启动服务并检查它们是否就绪的指令。

当 [Browser Use 或 Computer Use](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer)可用时，让 Codex 与云计算机上的网站或应用交互。这两个工具都不需要你安装 Playwright。

对于可重复的浏览器测试，你还可以[运行 Playwright 测试](https://learn.chatgpt.com/docs/browser#run-playwright-tests)。如果你选择 Playwright，请连同其浏览器二进制文件、系统依赖和你应用的依赖一起安装。

  

> 示意图：云环境设置对话，旁边是仓库、脚本、网络、机密、变量、隐私和 Advanced 控件，以及 Save draft 和 Publish 操作

<a id="container-caching"></a>

## 复用并更新已保存的状态

- **已发布环境中的新任务：** 从该环境已准备好的文件系统开始。
- **现有任务：** 使用其自己保存的文件继续，包括未提交的更改和已安装的工具。
- **仓库刷新：** 在后台自动运行，保留依赖缓存，不重新运行安装或启动命令。

要更新可复用的设置，打开 **Settings** > **Codex Cloud** > **Environments**。从该环境的 **…** 菜单中选择 **Edit**。描述更改，让 Codex 准备并测试它，保存更改，然后选择 **Republish**。启动新任务以使用更新；现有任务保留各自的状态。

  

> 示意图：Codex Cloud 设置页，含 Environments 和 Personal vault 标签页，以及某个已发布环境的 Edit 菜单已打开

提交重要的工作或保存你需要的输出。已保存的状态不能替代源码控制。

<a id="give-setup-access-to-private-dependencies"></a>
<a id="prepare-access-to-dependencies-and-services"></a>
<a id="environment-variables-and-secrets"></a>

## 配置环境变量与网络机密

Codex 会识别缺失的配置，并询问它无法推断的值。在环境配置中，选择 **Environment variables** 或 **HTTP secrets** 旁的 **Manage**。选择提供每个值的方式：

| 配置 | 用于 | 传递方式 |
| -------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 环境变量 | 程序必须直接读取的值 | 直接传给环境中的程序。 |
| 网络机密 | 发送给特定 HTTPS 服务的凭据 | 程序收到的是占位符；代理会为允许的目标替换真实值。 |

对于网络机密，设置 **Key**、**Value** 和 **Allowed domains**。使用与任何直接变量不同的键。替换仅适用于 443 端口上的 HTTPS，在设置和任务期间均如此；它不会把原始凭据放进本地进程或文件。

保存环境所有的网络机密会将其目标添加到受限互联网访问中。直接变量和个人值不会添加目标。测试前请审查[已保存的网络策略](#connect-to-services)。关于工作区要求，见 [Agent Security](#agent-security)。

  

> 示意图：Manage secrets 对话框，包含一个已遮蔽的 registry token、Environment 所有权，以及作为其允许目标的 packages.example.com

### 提供个人值

使用 Personal vault（个人保管库）为工作区中的云环境保存你自己的环境变量和网络机密。

共享环境可以请求由每个人从自己账户提供的值。共享该环境共享的是这些要求，而不是你的个人凭据。

出现提示时，在 **Add personal secrets** 中输入必需的值并选择 **Save and start**。可选值可以保持未设置。

要提前管理这些值：

1. 打开 **Settings** > **Codex Cloud**，然后选择 **Personal vault** 标签页。
2. 选择 **Add**，在 **Type** 下选择 **Environment variable** 或 **Network secret**，并输入匹配的 **Key** 和你的 **Value**。
3. 在 **Applies to** 下选择 **All environments** 或 **Selected environments**，然后选择 **Save**。

  

> 示意图：Personal vault 对话框，为所有环境添加值为 development 的 APP_MODE 环境变量

只有被请求的值才会进入任务。针对特定环境的值优先于通用默认值。个人网络机密使用环境的允许目标，并以同样的方式替换占位符。

<a id="share-an-environment-with-your-workspace"></a>

## 在 Enterprise 工作区内共享

共享已准备好的设置，让同事可以基于它启动自己的任务：

1. 打开该环境的配置。
2. 在 **Privacy** > **Who can use** 下选择你的工作区。
3. 保存更改。如果尚未发布，请发布该环境。

在 **Who can use** 下选择 **Only me** 可使该环境保持私有。每个任务有独立的工作文件；对设置的访问权限并不授予对他人任务的访问权限，也不授予编辑该环境的权限。

共享之前，请审查已准备的文件和环境所有的凭据。云身份和 VPN 连接也可以提供共享的服务访问。仓库访问和个人连接取决于运行任务的账户。

**Use Codex in the cloud** 控制任务访问权限。**Manage workspace environments** 控制创建和编辑与工作区共享的环境。见[角色与工作区权限](https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions#review-codex-cloud-access-and-environment-administration)。

## Agent Security

环境的[互联网访问设置](#connect-to-services)定义其 VM 可以访问哪些公共互联网目标。VPN 设置则单独把该 VM 连接到私有网络上的服务。

在 Enterprise 工作区中，管理员使用 [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security)为代理行为、托管执行的网络和支持的工具使用配置工作区要求。这些要求与每个环境保存的域名设置一并生效。关于全局策略和受支持的 Codex Cloud 覆盖项，见 Agent Security。

<a id="internet-access-and-network-proxy"></a>

## 连接服务

配置对你的工作流所需的包注册表、API 和其他服务的访问：

1. 在环境配置中，选择你的工作流需要多少公共互联网访问。打开 **Enable all public internet access** 以获得完整的公共访问。这包括包管理器和附加域名控件覆盖的目标，因此这些更窄的控件会被禁用。
2. 要限制公共互联网访问，关闭 **Enable all public internet access**，然后在 **Additional allowed domains** 下允许包管理器或添加特定主机。关闭完整公共访问仍会允许这些被允许的目标。
3. 在设置期间保存并测试这些服务。发布或重新发布，然后在新任务中验证访问。

公共互联网访问与 [VPN 访问](#private-networking-vpn)相互独立。你可以使用其中之一或两者。公共互联网设置适用于 Tailscale 之外的连接，即使某个 Tailscale 子网路由使用公共 IP 地址。限制公共互联网访问不会禁用已配置的 VPN。

关于工作区要求，见 [Agent Security](#agent-security)。允许某个目标并不会提供凭据，也不会授予该服务中的权限。

### Package managers 预设包含的域名

**Package managers** 预设允许以下注册表、仓库和下载主机：

- **npm 和 Yarn：** `registry.npmjs.org`、`registry.yarnpkg.com`
- **PyPI 和 PyTorch：** `pypi.org`、`files.pythonhosted.org`、`download.pytorch.org`、`download-r2.pytorch.org`
- **Rust：** `crates.io`、`index.crates.io`、`static.crates.io`、`static.rust-lang.org`
- **Go：** `proxy.golang.org`、`sum.golang.org`
- **Maven 和 Gradle：** `repo.maven.apache.org`、`repo1.maven.org`、`plugins.gradle.org`、`plugins-artifacts.gradle.org`、`services.gradle.org`、`downloads.gradle.org`
- **Bazel：** `bcr.bazel.build`、`mirror.bazel.build`
- **Buf：** `buf.build`
- **CPAN：** `cpan.metacpan.org`
- **Ubuntu 和 Debian 仓库：** `archive.ubuntu.com`、`security.ubuntu.com`、`ports.ubuntu.com`、`ppa.launchpadcontent.net`、`deb.debian.org`、`security.debian.org`
- **厂商仓库：** `packages.microsoft.com`、`apt.buildkite.com`、`developer.download.nvidia.com`、`deb.nodesource.com`
- **GitHub 源码、归档、发布和 LFS：** `github.com`、`codeload.github.com`、`github-cloud.githubusercontent.com`、`github-cloud.s3.amazonaws.com`、`release-assets.githubusercontent.com`
- **其他下载：** `dl.google.com`、`pkgconfig.freedesktop.org`

对于已注册的根域名，Codex 还会允许对应的 `www` 主机名。其他子域需要各自被添加为允许域名。把你的依赖所需的任何其他主机添加到 **Additional allowed domains** 下。

对于通过公共互联网访问、按源 IP 过滤连接的服务，使用[代理出口 IP 源](https://openai.com/chatgpt-agents.json)。允许每个已发布的网段，每天检查该源，并在网段变化时更新服务的允许列表。这些网段在客户之间共享；请保持服务本身的认证和授权控制。

<a id="connect-to-private-services-with-tailscale"></a>

## 私有网络（VPN）

通过 VPN 连接让云任务访问你私有网络上的服务。Tailscale 使用你配置的私有 DNS、子网路由和访问规则。对于通过 Tailscale 到达的目标（包括 HTTP、HTTPS 和其他 TCP 服务），你不需要单独的 Codex IP 或域名允许列表。

1. 在环境配置中，选择 **Tailscale** 旁的铅笔图标。
2. 输入来自你的 VPN 提供商的连接凭据。
3. 在 Tailscale 中配置所需的路由、DNS 和访问规则，使该环境的 VPN 身份能够访问预期的服务。
4. 保存，然后发布或重新发布。启动新任务并测试该服务。

Tailscale 目前是受支持的 VPN 提供商。创建 Tailscale 认证密钥时，同时启用 **Reusable** 和 **Ephemeral**。可复用密钥让新的云任务 VM 加入你的网络。Tailscale 会在临时设备离线后自动将其移除。对其他 VPN 提供商的支持已在计划中。

支持私有 IPv4 子网路由。任务可以使用 Tailscale 拆分 DNS 和 MagicDNS，按主机名访问私有服务。

如果你的服务使用你组织的内部 DNS，请在 Tailscale 管理控制台中配置拆分 DNS，把内部域的查询发送到你的 DNS 服务器。使用服务的完全限定主机名，例如 `api.corp.example.com`，它必须能解析为 IPv4 地址。目标必须能通过你配置的 Tailscale 路由到达，并且被你的 Tailscale 访问规则允许。

共享环境中的任务使用其配置的 VPN 身份。

### 连接 TCP 服务

使用 VPN 连接数据库或 SSH 等 TCP 服务。TCP 目标必须使用通过 Tailscale 路由的 IPv4 地址。对于主机名，每个解析出的 IPv4 地址都必须使用这些路由。受平台保护的地址仍被阻止。

TCP 客户端必须通过环境的 HTTP CONNECT 代理（`proxy:8088`）连接，可以直接连接，也可以通过本地转发工具连接。对于主机名目标，保留主机名以便代理侧进行 DNS 解析。TCP 隧道不会拦截 TLS，也不会注入网络机密：客户端必须提供服务的凭据，并在适用时验证其 TLS 证书。需要[网络机密替换](#configure-environment-variables-and-network-secrets)的请求必须使用所配置的 HTTPS 代理，并符合该机密的允许域名规则；替换仅在 443 端口上有效。

更改 VPN 配置后，保存更改，然后发布或重新发布环境。替换正在运行的环境以使用更新后的 VPN 配置。启动新任务并测试访问。从草稿中解除 VPN 不会撤销现有连接；替换或终止受影响的环境以撤销访问。

<a id="connect-a-cloud-identity"></a>
<a id="configure-an-aws-role-connection"></a>
<a id="attach-an-azure-connection"></a>

## 用 OIDC 访问云资源

OpenID Connect（OIDC）让任务能够获取云资源的短期凭据。你的组织与云提供商配置信任关系，并授予该身份工作流所需的权限。

1. 打开已保存环境的 **Advanced** > **OIDC** 设置。
2. 选择 **Add**，然后选择一个可用的连接，或为受支持的提供商选择 **Create connection…**。
3. 对于新连接，输入该提供商的身份详情并创建它。在该提供商中，用显示的 **Issuer**、**Audience** 和 **Subject** 或声明条件配置信任，并授予资源权限。
4. 确认连接已附加，并审阅其别名。保存，然后发布或重新发布环境。
5. 启动新任务，测试一项被允许的操作和一项被拒绝的操作。

各提供商的设置方式不同，且只能附加受支持的连接。该身份的权限决定访问范围；你的个人提供商权限不会转移给它。请在网络策略中单独允许所需的提供商端点和目标服务。

保存附加或别名更改以便在设置期间应用它们；发布或重新发布以便在新区任务中使用它们。编辑共享的身份连接可能影响其他使用它的环境。

<a id="oidc-compatibility"></a>

### 各提供商的 OIDC 兼容性

兼容性取决于你使用的服务、操作和客户端。支持范围限于此处列出的操作和客户端。

### AWS

| 服务或工作流 | 状态 | 范围与限制 |
| ----------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------- |
| AWS CLI 和 boto3 | 支持 | 认证和凭据续期。 |
| Amazon S3 | 支持 | 对象读取和上传、Terraform 状态，以及从 Codex 环境内发出的预签名请求。 |
| Amazon ECR | 支持 | 私有注册表的镜像拉取和推送。 |
| AWS CodeArtifact | 支持 | npm 和 Python 包的安装与发布。 |
| Amazon EKS | 支持 | `kubectl`、Helm、日志、exec 和端口转发。 |
| Amazon ECS | 支持 | Fargate exec 和端口转发。 |
| Amazon Bedrock | 支持 | Nova Micro 的文本推理和流式传输。其他模型不在覆盖范围内。 |
| Amazon RDS IAM 数据库登录 | 尚不支持 | PostgreSQL 和 MySQL 的 IAM 数据库认证。 |

### Google Cloud

| 服务或工作流 | 状态 | 范围与限制 |
| ---------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `gcloud` 和 Cloud Storage | 支持 | `gcloud`、Terraform 状态、对象读取和上传，包括可续传上传。 |
| Artifact Registry 容器 | 支持 | Docker 镜像拉取和推送，已用高达 1 GiB 的层测试。 |
| Artifact Registry 包 | 支持 | npm、Python 和 Maven 包的安装与发布。上传限制为 10 MiB。Maven 使用 `gcloud` 凭据。 |
| Google Kubernetes Engine（GKE） | 支持 | `kubectl`、部署、日志、exec 和端口转发。 |
| IAM、Secret Manager 和 Cloud KMS | 支持 | 服务账户管理、机密操作，以及 KMS 加密和签名。不包括服务账户密钥导出。 |
| Cloud SQL IAM 数据库登录 | 尚不支持 | IAM 数据库认证。 |

### Azure

| 服务或工作流 | 状态 | 范围与限制 |
| ---------------------------------------- | ----------------- | -------------------------------------------------------- |
| Azure CLI 和身份配置文件 | 支持 | 认证和配置文件选择。 |
| Resource Manager、Blob Storage 和 ADLS | 尚不支持 | 这些服务的 OIDC 工作流尚不支持。 |
| Container Registry 镜像拉取 | 尚不支持 | 尚不支持镜像拉取。 |
| Container Registry 镜像推送 | 尚不支持 | 镜像推送不可用。 |

<a id="how-codex-cloud-tasks-run"></a>
<a id="how-codex-cloud-chats-run"></a>

## 运行并返回任务

在聊天中描述你的目标。Codex 可以编辑文件、运行命令并检查自己的工作。提交或打开拉取请求之前，请审查更改和测试结果。

### 在 Web 或移动端继续

在 Web 上，选择 **Work in** > **Cloud** 并选择一个环境。在移动端，打开 **Codex** 并选择一个可用环境。在 Web 或桌面应用中创建新环境。

重新打开同一个任务，即可跨设备继续它的工作。每个新任务在自己的工作区中开始。Codex Cloud 中的任务可以在你的电脑处于睡眠状态时继续工作。

### 预览应用或通过 SSH 连接

你看到的控件取决于你的应用版本、工作区和环境。要[观察 Codex 与应用交互](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer)，打开 **Desktop**。要在你自己的浏览器中试用该应用，如果可用，使用 **HTTP Previews**：

1. 让 Codex 启动服务器，并告诉你它使用哪个端口。
2. 如果该端口没有列出，编辑该任务的环境。在 **HTTP Previews** 下添加该端口，按 Enter，选择 **Apply**，然后选择 **Apply to this chat**。
3. 在任务中的 **HTTP Previews** 下打开该端口。只有你能访问该私有 HTTPS 链接。移除该端口会阻止对该链接的新请求。

当 **SSH access** 启用时，要从本地终端或编辑器连接，在桌面应用的 **SSH** 旁选择 **Set up SSH**。选择配置文件名称并选择 **Create and copy command**。Codex 会在你的本地 SSH 配置中添加一个配置文件。在你的终端中运行复制的命令，或在编辑器中选择该配置文件。关闭 SSH 访问可能使现有连接保持活动。

<a id="start-work-from-a-team-conversation"></a>

### 从 Slack 或 Microsoft Teams 启动任务

在启用了 Cloud 委派的 Enterprise 工作区中，在 Slack 或 Microsoft Teams 中请 `@ChatGPT` 处理某个仓库。Codex 使用对话上下文选择一个与你的工作区共享、且对运行任务的账户可用的环境。你可以在提示词中指定首选环境或添加指导。

对于 Slack，启用 Codex Cloud 基于角色的访问控制的工作区必须同时为部署的服务账户和发起请求的用户授予 Codex Cloud 访问权限。管理员设置见[为 Slack 启用 Codex Cloud](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams#enable-codex-cloud-for-slack)。

完成任何连接和审批提示，然后在对话中查看结果。从同一已连接账户跟进以继续该任务；其他参与者的请求不会自动继续你的任务。

工作区设置见[在 Slack 和 Teams 中管理 ChatGPT](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams#before-you-start)，Slack 任务控件见[在 Slack 中使用 ChatGPT](https://learn.chatgpt.com/docs/third-party/slack#review-approvals-and-results)。

## VM 规格

每个云任务在具有以下默认资源的 VM 中运行：

| ChatGPT 套餐 | vCPU | 内存 | 磁盘空间 |
| ------------------------- | ----: | -----: | ---------: |
| Plus、Edu Plus |     2 |  8 GiB |      8 GiB |
| Pro、Business、Enterprise |     4 | 16 GiB |     32 GiB |
| Edu、Edu Pro |     4 | 16 GiB |     32 GiB |

默认情况下，任务保存的 VM 状态在你最后一次开始一轮或恢复该任务后最多可恢复七天。

Enterprise 可获得更大的 VM 和自定义规格。请联系你的 OpenAI 账户团队了解可用的配置和价格。

## 当前限制

[Browser Use 和 Computer Use](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer)并非在每个云任务中都可用。对 **Desktop** 查看器的访问也可能因应用版本和工作区而异。

云环境不支持自托管的 GitHub Enterprise Server。

存储在仓库中的技能在云任务中可用。本地计算机上的个人技能不会同步到云环境。

## 排查设置与运行时访问问题

### 设置失败或缺少必需的工具

在设置对话中查找失败的命令。让 Codex 诊断该错误，并在修复后重新运行该命令。例如：「Install pnpm and run the project's tests.」

- 如果初始设置失败，选择 **Try again**，用该设置会话中已选好的仓库重试。
- 如果修复需要更改源文件、包清单或锁文件，请在编码任务中做该更改，然后回到设置。

Codex 验证设置后，发布或重新发布该环境。

### 包下载或 HTTPS 请求失败

分别检查目标主机名和认证：

1. 确认该主机被环境的[互联网访问设置](#connect-to-services)允许。对于 `packages.example.com` 上的私有注册表，请检查该确切主机名。如果下载还使用 `downloads.example.com`，该主机也需要访问权限。
2. 检查包管理器或客户端配置的 URL 和凭据。允许某个域名并不会授予对该服务的访问权限。
3. 如果认证使用网络机密，检查其 **Allowed domains** 包含该目标，且请求使用 443 端口上的 HTTPS。
4. 在 Enterprise 工作区中，请管理员结合环境设置一并检查适用的 [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security)要求。

保存任何配置更改，并在设置期间测试该请求。发布或重新发布，然后在新任务中验证访问。

### 缺少必需的值或该值不可用

检查你是否把该值添加到了环境配置中正确的位置：

- **环境变量：** 用于程序需要直接读取的值，例如 `APP_MODE=development`。
- **HTTP 机密：** 用于发送给允许的 HTTPS 服务的凭据，例如私有注册表 token。程序收到的是占位符；代理会在匹配的请求中替换该凭据。如果程序需要读取原始值，请把它添加到 **Environment variables** 下。

对于个人值，检查其 **Key** 与环境请求的一致，且 **Applies to** 包含该环境。针对特定环境的值优先于通用默认值。

设置说明见[环境变量与网络机密](#configure-environment-variables-and-network-secrets)。

### VPN 已连接，但 HTTP 或 HTTPS 服务无法访问

1. 确认客户端使用环境所配置的 HTTP/HTTPS 代理。用 `curl` 测试时，省略 `--noproxy`，使请求使用该代理。
2. 对于 Tailscale 目标，检查 VPN 的路由和访问规则。对于公共互联网目标，检查环境允许的域名。
3. 如果该服务可以通过 IP 地址访问但不能通过主机名访问，检查你的 Tailscale DNS 设置。对于公司内部域，确认拆分 DNS 指向正确的 DNS 服务器，且该服务器可通过你的 Tailscale 网络访问。使用服务的完全限定主机名，并确认它解析为 IPv4 地址。

连接设置见[私有网络](#private-networking-vpn)。

### 环境或其更新对任务不可用

在 **Settings** > **Codex Cloud** > **Environments** 中检查该环境。如果它带有 **Unpublished** 标记，请完成设置并选择 **Publish**，使其对任务可用。

对于已发布环境的更改，打开其 **Edit** 流程，让 Codex 准备并测试更改，然后选择 **Republish**。从更新后的环境启动新任务以使用新设置。现有任务保留各自的工作状态。
