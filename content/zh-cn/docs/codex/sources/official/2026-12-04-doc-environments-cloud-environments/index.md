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
collectedAt: 2026-12-15
tags: [运行环境, 安全, 产品形态]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增「在现有 Codex Cloud 对话中检查插件」链接，公网 IP allowlist 说明由 agent egress IP feed 改为联系 OpenAI 账户团队或支持；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex Cloud 在云端运行编码任务，每个任务有独立工作区；可创建并发布可复用环境，Codex 会检查仓库、安装依赖并测试工作流，设置记录为 Install script 与 Start skill 两个字段。环境变量直接传给程序，network secret 则让程序只拿到占位符、由代理为允许的 HTTPS 域名替换真实值；互联网访问可全开或按 Package managers 预设与指定域名限制，另可通过 Tailscale 访问私有网络（TCP 经 `proxy:8088`），并用 OIDC 获取 AWS、Google Cloud、Azure 的短期凭据。VM 默认资源为 Plus 2 vCPU/8 GiB/8 GiB，Pro、Business、Enterprise 为 4 vCPU/16 GiB/32 GiB，任务保存的 VM 状态默认可恢复 7 天；还说明了 Slack 与 Microsoft Teams 触发、不支持自托管 GitHub Enterprise Server，以及 Codex Cloud (Legacy) 计划弃用。页面新增在运行中的 Cloud 任务里检查插件工具的链接；公网服务的 IP allowlist 不再提供 agent egress IP feed，改为联系 OpenAI 账户团队或支持。

**保留理由**：云端运行环境的完整官方参考，涵盖环境创建、凭据与网络控制、VM 规格和已知限制，是运行环境维度的一手依据。

---

Cloud environments

Codex Cloud 在云端运行编码任务，因此即使你的电脑处于休眠状态，工作也可以继续。你可以在网页、移动端或桌面应用中使用它来编辑代码、运行命令并审查结果。

每个云端任务都在各自的工作区中运行。如果默认环境可用，你可以不选择仓库直接开始。要在多个任务间复用一套配置，请选择 [**Create environment**](#create-and-publish-an-environment)，选择任务所需的仓库、依赖、工具和访问设置，然后发布该环境。

介绍见 [Codex Cloud 概览](https://learn.chatgpt.com/docs/cloud)。

**Codex Cloud (Legacy)** 继续支持 Code Review 以及 Linear 和 GitHub 集成。我们计划弃用这一体验。有关为这些工作流创建和管理环境的内容，见[旧版指南](https://learn.chatgpt.com/docs/environments/cloud-environment)。

## 在 Codex Cloud 中启动任务

在网页或[桌面应用](https://learn.chatgpt.com/docs/app)中，选择 **Work in** > **Cloud**。在移动端，打开 **Codex**。如果选择器中显示 **Default environment**，选择它并描述你的任务。

> 插图：桌面应用的 Work in 菜单，其中 Cloud 已打开并高亮显示 Default environment

- **没有项目时**，你可以在没有仓库的情况下开始。例如，让 Codex 使用示例数据编写并测试一个脚本。如果任务之后需要现有代码，告诉 Codex 要克隆哪个仓库。
- **从桌面应用中的项目开始时**，如果关联的仓库托管在 GitHub.com 且你已连接 GitHub 账户，默认环境可以自动使用该项目关联的仓库。这种自动项目设置不包括 GitLab 仓库。

向运行中的任务添加仓库与本节的自动项目设置相互独立。你可以让 Codex 克隆环境能够访问的仓库，包括在移动端启动任务时。要通过仓库选择器检出 GitLab.com 仓库，请在网页或桌面应用中[创建可复用环境](#create-and-publish-an-environment)。

要使用你已经准备好的配置或他人与你共享的配置，请改选已发布的环境。在 Enterprise 工作区中，使用你有权访问的已发布环境。管理员可以[审查工作区访问权限](https://learn.chatgpt.com/docs/enterprise/admin-setup#step-5-configure-codex-cloud)。

### 复用运行中任务的设置

如果桌面应用中 **Environment** 下的 **Cloud** 旁边出现 **Edit**，你可以在不离开聊天的情况下配置该任务。

1. 选择 **Edit**，审查仓库、脚本和访问设置。
2. 选择 **Apply to this chat**，将更改应用到当前任务。
3. 要复用 **Default environment** 的设置，选择 **Save for future chats**，输入名称，然后选择 **Save environment**。

启动另一个任务时选择这个有名称的环境。重新打开原始聊天，继续使用该任务的文件。

要查看运行中的任务可以使用哪些插件工具，见[在现有 Codex Cloud 聊天中检查插件](https://learn.chatgpt.com/docs/plugins#check-a-plugin-in-an-existing-codex-cloud-chat)。

## 创建并发布环境

当你想在多个任务间复用仓库、工具或访问设置时，在网页或[桌面应用](https://learn.chatgpt.com/docs/app)中创建可复用环境。使用你的 ChatGPT 账户登录：

1. 在新任务中，选择 **Work in** > **Cloud**，打开 **Select environment**，然后选择 **Create environment**。
2. 选择要检出的仓库。如果有提示，连接 GitHub。如果仓库选择器中有 GitLab，选择你的 GitLab.com 连接并搜索仓库。
3. 选择 **Get started**。Codex 会检查仓库、安装依赖和工具，并测试工作流。
4. 在需要时提供缺少的访问权限或信息。你也可以申请特定版本、命令或服务。
5. 审查设置报告、配置和文件。解决未完成的工作，保存更改，然后选择 **Publish**。
6. 出现 **Environment published** 后，选择 **Start a new task** 并描述你希望 Codex 做什么。

你也可以从 **Settings** > **Codex Cloud** > **Environments** > **Create environment** 开始。

> 插图：桌面应用的环境选择器，在已保存的环境下方有 Create environment 和 Manage environments

保存会存储配置；某些设置会立即应用到当前生效的配置。发布会为新任务捕获准备好的文件系统。共享控制谁可以使用该环境。

<a id="default-universal-image"></a>
<a id="automatic-setup"></a>
<a id="manual-setup"></a>

## 自定义安装和启动

Codex 会从你的仓库中识别运行时、包版本、工具和服务。在对话中完善设置；你不需要自己编写安装脚本。

Codex 可以把测试过的设置记录在两个字段中：

- **Install script：** 安装依赖并准备开发资源的命令。
- **Start skill：** 启动服务并检查其是否就绪的说明。

当[浏览器使用或电脑使用](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer)可用时，可以让 Codex 与云电脑上的网站或应用交互。这两个工具都不需要你安装 Playwright。

对于可重复的浏览器测试，你也可以[运行 Playwright 测试](https://learn.chatgpt.com/docs/browser#run-playwright-tests)。如果你选择 Playwright，请连同其浏览器二进制文件、系统依赖以及你的应用的依赖一起安装。

> 插图：云端环境设置对话，旁边是仓库、脚本、网络、密钥、变量、隐私和 Advanced 控件，以及 Save draft 和 Publish 操作

<a id="container-caching"></a>

## 复用和更新已保存的状态

- **在已发布环境中新建任务：** 从该环境准备好的文件系统开始。
- **现有任务：** 继续使用其自己保存的文件，包括未提交的更改和已安装的工具。
- **仓库刷新：** 在后台自动运行，保留依赖缓存，而不重新运行安装或启动命令。

要更新可复用的配置，打开 **Settings** > **Codex Cloud** > **Environments**。在环境的 **…** 菜单中选择 **Edit**。描述更改，让 Codex 准备并测试它，保存更改，然后选择 **Republish**。启动新任务以使用更新；现有任务保留各自的状态。

> 插图：Codex Cloud 设置，包含 Environments 和 Personal vault 标签页，以及针对已发布环境打开的 Edit 菜单

提交重要工作或保存你需要的输出。保存的状态不能替代版本控制。

<a id="give-setup-access-to-private-dependencies"></a>
<a id="prepare-access-to-dependencies-and-services"></a>
<a id="environment-variables-and-secrets"></a>

## 配置环境变量和网络密钥

Codex 会识别缺少的配置，并询问它无法推断的值。在环境配置中，选择 **Environment variables** 或 **HTTP secrets** 旁边的 **Manage**。选择如何提供每个值：

| 配置 | 用途 | 传递方式 |
| --- | --- | --- |
| 环境变量（Environment variable） | 程序必须直接读取的值 | 直接传递给环境中的程序。 |
| 网络密钥（Network secret） | 发送给特定 HTTPS 服务的凭据 | 程序收到占位符；代理会为允许的目标替换为真实值。 |

对于网络密钥，设置 **Key**、**Value** 和 **Allowed domains**。使用与任何直接变量不同的键。替换适用于 443 端口上的 HTTPS，在设置和任务期间都可工作；它不会把原始凭据放进本地进程或文件。

保存环境拥有的网络密钥会把这些密钥的目标添加到受限互联网访问中。直接变量和个人值不会添加目标。在测试前请审查[已保存的网络策略](#connect-to-services)。有关工作区要求，见 [Agent Security](#agent-security)。

> 插图：Manage secrets 对话框，带有一个被遮罩的 registry token、Environment 归属信息，以及作为其允许目标的 packages.example.com

### 提供个人值

使用个人保管库（Personal vault）为你工作区中的云端环境保存自己的环境变量和网络密钥。

共享环境可以请求由每个人从自己的账户提供的值。共享该环境共享的是这些要求，而不是你的个人凭据。

出现提示时，在 **Add personal secrets** 中输入必需的值，然后选择 **Save and start**。可选值可以保持未设置。

要提前管理值：

1. 打开 **Settings** > **Codex Cloud**，然后选择 **Personal vault** 标签页。
2. 选择 **Add**，在 **Type** 下选择 **Environment variable** 或 **Network secret**，然后输入对应的 **Key** 和你的 **Value**。
3. 在 **Applies to** 下选择 **All environments** 或 **Selected environments**，然后选择 **Save**。

> 插图：Personal vault 对话框，为所有环境添加取值为 development 的 APP_MODE 环境变量

只有被请求的值才会传达到任务。针对特定环境的值优先于通用默认值。个人网络密钥使用环境允许的目标，并以同样的方式替换占位符。

<a id="share-an-environment-with-your-workspace"></a>

## 在 Enterprise 工作区内共享

共享准备好的配置，让同事可以基于它启动自己的任务：

1. 打开该环境的配置。
2. 在 **Privacy** > **Who can use** 下，选择你的工作区。
3. 保存更改。如果尚未发布环境，请发布它。

在 **Who can use** 下选择 **Only me** 可让环境保持私有。每个任务有独立的工作文件；拥有该配置的访问权限并不会授予访问他人任务的权限，也不会授予编辑该环境的权限。

共享前请审查准备好的文件和环境拥有的凭据。云端身份和 VPN 连接也可以提供共享的服务访问。仓库访问和个人连接取决于运行任务的账户。

**Use Codex in the cloud** 控制任务访问。**Manage workspace environments** 控制创建和编辑与工作区共享的环境。见[角色与工作区权限](https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions#review-codex-cloud-access-and-environment-administration)。

## Agent Security

环境的[互联网访问设置](#connect-to-services)定义其 VM 可以访问哪些公共互联网目标。VPN 设置则独立地把该 VM 连接到私有网络上的服务。

在 Enterprise 工作区中，管理员使用 [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security) 配置工作区对 agent 行为、托管执行网络和受支持工具使用的要求。这些要求与每个环境保存的域名设置一并适用。有关 Global 策略和受支持的 Codex Cloud 覆盖项，见 Agent Security。

<a id="internet-access-and-network-proxy"></a>

## 连接到服务

配置对你的工作流所需的包仓库、API 和其他服务的访问：

1. 在环境配置中，选择你的工作流需要多少公共互联网访问。开启 **Enable all public internet access** 以获得完整的公共访问权限。这包括包管理器控件和附加域名控件所涵盖的目标，因此那些范围更窄的控件会被禁用。
2. 要限制公共互联网访问，关闭 **Enable all public internet access**，然后在 **Additional allowed domains** 下允许包管理器或添加特定主机。关闭完全公共访问仍会允许这些已允许的目标。
3. 保存并在设置期间测试这些服务。发布或重新发布，然后在新任务中验证访问。

公共互联网访问和 [VPN 访问](#private-networking-vpn)相互独立。你可以使用其中任意一个或两者都用。公共互联网设置适用于 Tailscale 之外的连接，即使 Tailscale 子网路由使用公共 IP 地址也是如此。限制公共互联网访问不会禁用已配置的 VPN。

有关工作区要求，见 [Agent Security](#agent-security)。允许某个目标不会提供该服务的凭据，也不会授予该服务中的权限。

### 包管理器预置中包含的域名

**Package managers** 预设允许这些注册表、仓库和下载主机：

- **npm 和 Yarn：** `registry.npmjs.org`, `registry.yarnpkg.com`
- **PyPI 和 PyTorch：** `pypi.org`, `files.pythonhosted.org`, `download.pytorch.org`, `download-r2.pytorch.org`
- **Rust：** `crates.io`, `index.crates.io`, `static.crates.io`, `static.rust-lang.org`
- **Go：** `proxy.golang.org`, `sum.golang.org`
- **Maven 和 Gradle：** `repo.maven.apache.org`, `repo1.maven.org`, `plugins.gradle.org`, `plugins-artifacts.gradle.org`, `services.gradle.org`, `downloads.gradle.org`
- **Bazel：** `bcr.bazel.build`, `mirror.bazel.build`
- **Buf：** `buf.build`
- **CPAN：** `cpan.metacpan.org`
- **Ubuntu 和 Debian 仓库：** `archive.ubuntu.com`, `security.ubuntu.com`, `ports.ubuntu.com`, `ppa.launchpadcontent.net`, `deb.debian.org`, `security.debian.org`
- **供应商仓库：** `packages.microsoft.com`, `apt.buildkite.com`, `developer.download.nvidia.com`, `deb.nodesource.com`
- **GitHub 源码、归档、发布和 LFS：** `github.com`, `codeload.github.com`, `github-cloud.githubusercontent.com`, `github-cloud.s3.amazonaws.com`, `release-assets.githubusercontent.com`
- **其他下载：** `dl.google.com`, `pkgconfig.freedesktop.org`

对于已注册的根域名，Codex 也允许对应的 `www` 主机名。其他子域名需要各自的允许域名条目。在 **Additional allowed domains** 下添加你的依赖所需的任何其他主机。

如果你需要为通过公共互联网访问的服务设置 IP 允许列表（IP allowlist）方面的帮助，请联系你的 OpenAI 账户团队。如果你没有账户团队，请联系 [OpenAI Support](https://help.openai.com/en/articles/6614161-how-can-i-contact-support)。请保留该服务的身份验证和授权控件。

<a id="connect-to-private-services-with-tailscale"></a>

## 私有网络（VPN）

通过 VPN 连接让云端任务访问你私有网络上的服务。Tailscale 使用你配置的私有 DNS、子网路由和访问规则。对于通过 Tailscale 到达的目标，包括 HTTP、HTTPS 和其他 TCP 服务，你不需要单独的 Codex IP 或域名允许列表。

1. 在环境配置中，选择 **Tailscale** 旁边的铅笔图标。
2. 输入来自你的 VPN 提供商的连接凭据。
3. 在 Tailscale 中配置所需的路由、DNS 和访问规则，使该环境的 VPN 身份可以到达目标服务。
4. 保存，然后发布或重新发布。启动新任务并测试服务。

Tailscale 目前是受支持的 VPN 提供商。创建 Tailscale 身份验证密钥（auth key）时，同时启用 **Reusable** 和 **Ephemeral**。可复用的密钥让新的云端任务 VM 可以加入你的网络。Tailscale 会在临时设备离线后自动将其移除。计划支持更多 VPN 提供商。

支持私有 IPv4 子网路由。任务可以使用 Tailscale 拆分 DNS（split DNS）和 MagicDNS 通过主机名访问私有服务。

如果你的服务使用你组织的内部 DNS，请在 Tailscale 管理控制台中配置拆分 DNS，将针对内部域名的查询发送到你的 DNS 服务器。使用服务的完全限定主机名，例如 `api.corp.example.com`，它必须解析为一个 IPv4 地址。该目标必须能通过你配置的 Tailscale 路由到达，并且被你的 Tailscale 访问规则允许。

共享环境中的任务使用其配置的 VPN 身份。

### 连接到 TCP 服务

使用 VPN 连接到数据库或 SSH 等 TCP 服务。TCP 目标必须使用通过 Tailscale 路由的 IPv4 地址。对于主机名，每个解析出的 IPv4 地址都必须使用这些路由。受平台保护的地址仍会被阻止。

TCP 客户端必须通过环境的 HTTP CONNECT 代理 `proxy:8088` 连接，可以直接连接或通过本地转发工具连接。对于主机名目标，请保留主机名以便代理端进行 DNS 解析。TCP 隧道不会拦截 TLS，也不会注入网络密钥：客户端必须提供该服务的凭据，并在适用时验证其 TLS 证书。需要[网络密钥替换](#configure-environment-variables-and-network-secrets)的请求必须使用配置的 HTTPS 代理，并满足密钥的允许域名规则；替换在 443 端口上生效。

更改 VPN 配置后，保存更改，然后发布或重新发布该环境。替换现有的运行中环境以使用更新后的 VPN 配置。启动新任务并测试访问。将 VPN 从草稿中分离不会撤销现有连接；请替换或终止受影响的环境以撤销访问。

<a id="connect-a-cloud-identity"></a>
<a id="configure-an-aws-role-connection"></a>
<a id="attach-an-azure-connection"></a>

## 使用 OIDC 访问云端资源

OpenID Connect（OIDC）让任务可以获取云端资源的短期凭据。你的组织需与云提供商配置信任，并授予该身份工作流所需的权限。

1. 打开已保存环境的 **Advanced** > **OIDC** 设置。
2. 选择 **Add**，然后为受支持的提供商选择一个可用的连接，或选择 **Create connection…**。
3. 对于新连接，输入提供商的身份详细信息并创建它。在提供商中，使用显示的 **Issuer**、**Audience** 和 **Subject** 或声明条件配置信任，并授予资源权限。
4. 确认连接已附加，并审查其别名。保存，然后发布或重新发布该环境。
5. 启动新任务，测试一个允许的操作和一个被拒绝的操作。

提供商的设置各不相同，只有受支持的连接才能附加。该身份的权限决定访问权限；你的个人提供商权限不会转移给它。在网络策略中单独允许所需的提供商端点和目标服务。

保存附加关系或别名更改以在设置期间应用它们；发布或重新发布以在新任务中使用它们。编辑共享的身份连接可能会影响使用它的其他环境。

<a id="oidc-compatibility"></a>

### 各提供商的 OIDC 兼容性

兼容性取决于你使用的服务、操作和客户端。支持范围适用于此处列出的操作和客户端。

### AWS

| 服务或工作流 | 状态 | 范围和限制 |
| --- | --- | --- |
| AWS CLI 和 boto3 | 支持 | 身份验证和凭据续期。 |
| Amazon S3 | 支持 | 对象读取和上传、Terraform 状态，以及在 Codex 环境内发出的预签名请求。 |
| Amazon ECR | 支持 | 私有镜像仓库的镜像拉取和推送。 |
| AWS CodeArtifact | 支持 | npm 和 Python 包的安装与发布。 |
| Amazon EKS | 支持 | `kubectl`、Helm、日志、exec 和端口转发。 |
| Amazon ECS | 支持 | Fargate exec 和端口转发。 |
| Amazon Bedrock | 支持 | Nova Micro 文本推理和流式传输。不涵盖其他模型。 |
| Amazon RDS IAM 数据库登录 | 尚不支持 | PostgreSQL 和 MySQL IAM 数据库认证。 |

### Google Cloud

| 服务或工作流 | 状态 | 范围和限制 |
| --- | --- | --- |
| `gcloud` 和 Cloud Storage | 支持 | `gcloud`、Terraform 状态、对象读取和上传，包括可恢复上传。 |
| Artifact Registry 容器 | 支持 | Docker 镜像拉取和推送，已使用最大 1 GiB 的层进行测试。 |
| Artifact Registry 软件包 | 支持 | npm、Python 和 Maven 包的安装与发布。上传限制为 10 MiB。Maven 使用 `gcloud` 凭据。 |
| Google Kubernetes Engine (GKE) | 支持 | `kubectl`、部署、日志、exec 和端口转发。 |
| IAM、Secret Manager 和 Cloud KMS | 支持 | 服务账号管理、密钥操作以及 KMS 加密和签名。不包括服务账号密钥导出。 |
| Cloud SQL IAM 数据库登录 | 尚不支持 | IAM 数据库认证。 |

### Azure

| 服务或工作流 | 状态 | 范围和限制 |
| --- | --- | --- |
| Azure CLI 和身份配置文件 | 支持 | 身份验证和配置文件选择。 |
| 资源管理器、Blob Storage 和 ADLS | 尚不支持 | 尚不支持这些服务的 OIDC 工作流。 |
| 容器注册表镜像拉取 | 尚不支持 | 尚不支持镜像拉取。 |
| 容器注册表镜像推送 | 尚不支持 | 镜像推送不可用。 |

<a id="how-codex-cloud-tasks-run"></a>
<a id="how-codex-cloud-chats-run"></a>

## 运行和返回任务

在聊天中描述你的目标。Codex 可以编辑文件、运行命令并检查自己的工作。
在提交或打开拉取请求之前审查更改和测试结果。

### 在网页或移动端继续

在网页上，选择 **Work in** > **Cloud** 并选择一个环境。在移动端，打开 **Codex** 并选择一个可用的环境。在网页或桌面应用中创建新环境。

重新打开同一任务以跨设备继续工作。每个新任务在自己的工作区中开始。Codex Cloud 中的任务可以在你的电脑休眠时继续工作。

### 预览应用或通过 SSH 连接

你看到的控件取决于你的应用版本、工作区和环境。要[观看 Codex 与应用的交互](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer)，打开 **Desktop**。要在你自己的浏览器中试用应用，如果可用请使用 **HTTP Previews**：

1. 让 Codex 启动服务器并告诉你它使用哪个端口。
2. 如果该端口未列出，编辑任务的环境。在 **HTTP Previews** 下添加端口，按 Enter，选择 **Apply**，然后选择 **Apply to this chat**。
3. 在任务的 **HTTP Previews** 下打开该端口。只有你可以访问这个私有 HTTPS 链接。移除该端口以阻止对该链接的新请求。

当 **SSH access** 已启用时，要从本地终端或编辑器连接，请在桌面应用中 **SSH** 旁边选择 **Set up SSH**。选择一个配置名称并选择 **Create and copy command**。Codex 会向你的本地 SSH 配置添加一个配置文件。在终端中运行复制的命令，或在编辑器中选择该配置文件。关闭 SSH 访问可能会让现有连接保持活跃。

<a id="start-work-from-a-team-conversation"></a>

### 从 Slack 或 Microsoft Teams 启动任务

在启用了 Cloud delegation 的 Enterprise 工作区中，在 Slack 或 Microsoft Teams 中请 `@ChatGPT` 处理一个仓库。Codex 使用对话上下文来选择一个与你的工作区共享且运行任务的账户可用的环境。你可以在提示词中指定首选环境或添加指引。

对于 Slack，具有 Codex Cloud 基于角色的访问控制的工作区必须同时授予部署的服务账号和发起请求的用户 Codex Cloud 访问权限。管理员设置见[为 Slack 启用 Codex Cloud](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams#enable-codex-cloud-for-slack)。

完成任何连接和审批提示，然后在对话中审查结果。从同一个已连接账户跟进以继续任务；另一位参与者的请求不会自动继续你的任务。

工作区设置见[在 Slack 和 Teams 中管理 ChatGPT](https://learn.chatgpt.com/docs/enterprise/chatgpt-slack-and-teams#before-you-start)，Slack 任务控件见[在 Slack 中使用 ChatGPT](https://learn.chatgpt.com/docs/third-party/slack#review-approvals-and-results)。

## VM 规格

每个云端任务都在具有以下默认资源的 VM 中运行：

| ChatGPT 套餐 | vCPU | 内存 | 磁盘空间 |
| --- | --- | --- | --- |
| Plus, Edu Plus | 2 | 8 GiB | 8 GiB |
| Pro, Business, Enterprise | 4 | 16 GiB | 32 GiB |
| Edu, Edu Pro | 4 | 16 GiB | 32 GiB |

默认情况下，在你最后一次开始一轮对话或恢复任务后，任务保存的 VM 状态最多可恢复七天。

Enterprise 可使用更大的 VM 和自定义规格。有关可用配置和定价，请联系你的 OpenAI 账户团队。

## 当前限制

[浏览器使用和电脑使用](https://learn.chatgpt.com/docs/browser#use-the-cloud-browser-or-computer)并非在每个云端任务中都可用。对 **Desktop** 查看器的访问也可能因应用版本和工作区而异。

云端环境不支持自托管的 GitHub Enterprise Server。

存储在仓库中的技能（Skills）在云端任务中可用。来自你本地电脑的个人技能不会同步到云端环境。

## 排查设置和运行时访问问题

### 设置失败或缺少必需的工具

检查设置对话中失败的命令。让 Codex 诊断错误，并在修复后重新运行该命令。例如："Install pnpm and run the project's tests."（译注：意为「安装 pnpm 并运行项目的测试。」）

- 如果初始设置失败，选择 **Try again**，使用该设置会话中已经选择的仓库重试。
- 如果修复需要更改源文件、包清单或锁文件，请在编码任务中进行更改，然后返回设置。

Codex 验证设置后，发布或重新发布该环境。

### 包下载或 HTTPS 请求失败

分别检查目标主机名和身份验证：

1. 确认该主机被环境的[互联网访问设置](#connect-to-services)允许。对于位于 `packages.example.com` 的私有注册表，检查这个确切的主机名。如果下载还使用 `downloads.example.com`，该主机也需要访问权限。
2. 检查包管理器或客户端配置的 URL 和凭据。允许某个域名不会授予该服务的访问权限。
3. 如果身份验证使用网络密钥，检查其 **Allowed domains** 是否包含该目标，以及请求是否使用 443 端口上的 HTTPS。
4. 在 Enterprise 工作区中，请管理员在检查环境设置的同时检查适用的 [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security) 要求。

保存任何配置更改并在设置期间测试该请求。发布或重新发布，然后在新任务中验证访问。

### 缺少必需的值或其无法使用

检查你是否把值添加到了环境配置中的正确位置：

- **环境变量（Environment variables）：** 用于程序需要直接读取的值，例如 `APP_MODE=development`。
- **HTTP 密钥（HTTP secrets）：** 用于发送给允许的 HTTPS 服务的凭据，例如私有注册表 token。程序收到占位符；代理会在匹配的请求中替换该凭据。如果程序需要读取原始值，请将其添加到 **Environment variables** 下。

对于个人值，检查其 **Key** 是否与环境请求的键匹配，以及 **Applies to** 是否包含该环境。针对特定环境的值优先于通用默认值。

有关设置说明，见[环境变量和网络密钥](#configure-environment-variables-and-network-secrets)。

### VPN 已连接，但 HTTP 或 HTTPS 服务无法访问

1. 确认客户端使用环境配置的 HTTP/HTTPS 代理。使用 `curl` 测试时，不要加 `--noproxy`，以便请求使用该代理。
2. 对于 Tailscale 目标，检查 VPN 的路由和访问规则。对于公共互联网目标，检查环境允许的域名。
3. 如果该服务通过 IP 地址可以访问但通过主机名无法访问，检查你的 Tailscale DNS 设置。对于公司内部域名，验证拆分 DNS 指向正确的 DNS 服务器，并且该服务器可通过你的 Tailscale 网络到达。使用服务的完全限定主机名，并确认它解析为一个 IPv4 地址。

有关连接设置，见[私有网络（VPN）](#private-networking-vpn)。

### 环境或其更新无法用于某个任务

在 **Settings** > **Codex Cloud** > **Environments** 中检查该环境。如果它带有 **Unpublished** 徽章，完成设置并选择 **Publish**，使其可用于任务。

要更改已发布的环境，打开其 **Edit** 流程，让 Codex 准备并测试更改，然后选择 **Republish**。从更新后的环境启动新任务以使用新的设置。现有任务保留各自的工作状态。
