---
title: "Codex 文档：设置 dev box"
linkTitle: "Dev box"
date: 2026-12-15
originalTitle: "Set up a dev box"
sourceUrl: "https://learn.chatgpt.com/docs/environments/dev-box"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Dev box 让用户在本地电脑使用桌面应用的同时，把 Codex 运行在远程 Linux 开发主机上：远程 app server 和工具运行在主机上，仓库、依赖与测试环境持久保留，推理由配置的模型服务处理，远程托管推理时主机不需要 GPU。页面以 Amazon EC2 为例，配置经 NAT gateway 出站、通过 AWS Systems Manager Session Manager 做 SSH 的私有实例，实例没有公网 IP。EC2 上安装 Git 和 Codex CLI 后，无头主机可用 `codex login --device-auth` 设备码登录，若策略禁用设备码则通过 SSH 转发浏览器登录回调。桌面应用在 **Settings > Connections > SSH** 添加远程主机并选择远程项目文件夹，可先用只读连接检查验证远程目录、用户和版本；手动连接成功后还可下载 EC2 setup skill bundle 解压到 `~/.agents/skills/` 并调用 `$private-ec2-development-host` 引导后续实例配置。

**保留理由**：官方对远程开发主机架构、EC2 私有网络示例、无头认证和桌面端连接步骤的完整操作说明，补充了本地环境与 Codex Cloud 之外的远程执行方式。

---

设置 dev box

在你于自己的电脑上使用桌面应用的同时，在远程 Linux 开发主机上
运行 Codex。dev box 为你的仓库、
依赖和测试提供一个持久环境。Codex 的远程 app server 和工具在主机上运行；
你配置的模型服务负责推理。

当你的项目需要专用计算资源、Linux 环境
或访问私有网络中的资源时，请使用 dev box。为你的
构建和测试选择主机资源。使用远程托管的推理时，主机不需要 GPU
即可运行模型。

对于 OpenAI 托管的执行，请参阅
[Codex Cloud 环境](https://learn.chatgpt.com/docs/environments/cloud-environments)。

## 示例：Amazon EC2

本示例设置一个私有 Amazon EC2 实例，通过 NAT 网关出站访问互联网，
并通过 AWS Systems Manager Session Manager 使用 SSH。你
管理该实例及其运营成本。本示例中的开通和网络
设置特定于 AWS。

### 准备工作

准备以下内容：

- 一个已获准用于 dev box 的 AWS 账户和 Region。
- 一个能够进行 DNS 解析并具有已批准出站 HTTPS 路径的私有子网。
  在本指南中，该子网通过单独出口子网中的公共 NAT
  网关路由出站 IPv4 流量。如果你需要新网络，请先按照 [AWS NAT 网关设置指南](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-scenarios.html)操作。
- 通过已批准认证方式访问 Codex 的权限，例如 ChatGPT
  登录、OpenAI API key 或受支持的模型提供方。
- 在运行桌面应用的电脑上安装 AWS CLI 和 Session Manager 插件，
  并具有获批可连接到该实例的 AWS 身份。
- 当前版本的桌面应用以及你的项目在 Linux 上需要的工具。

同时配置开发者的 AWS 身份和实例角色：

| 身份                   | 所需访问权限                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 你电脑上的开发者 | 启动并管理与目标实例的 Session Manager 连接，包括 `AWS-StartSSHSession` 文档。     |
| EC2 实例角色          | Systems Manager 连接能力。仅在所选工作负载或模型提供方需要时添加其他 AWS 权限。 |

使用具有 `AmazonSSMManagedInstanceCore` 的实例角色。仅为你工作负载需要的
AWS 资源添加权限。此实例角色与 Codex
认证相互独立。如果你选择 Amazon Bedrock 进行推理，请按照其
[设置指南](https://learn.chatgpt.com/docs/amazon-bedrock)配置所需的 AWS 权限。

### 架构

> 插图：在这个 Amazon EC2 示例中，你电脑上的桌面应用通过 AWS Systems Manager Session Manager 连接。私有 EC2 主机上的 SSM agent 通过 NAT 网关和互联网网关向外连接到位于 VPC 之外的区域 Session Manager 服务。EC2 主机存储仓库并运行 Codex 工具，没有公共地址并使用加密的 EBS 存储。它的私有路由表指向单独出口子网中的 NAT 网关；该子网的路由表指向互联网网关。同一出站路径通过 TLS 把任务上下文传送到所配置的模型服务。NAT 网关的公共 Elastic IP 从不分配给 EC2，出口子网中也不运行 EC2 dev box。

桌面应用提供界面。Codex 的远程 app server 和工具
在 EC2 上运行。仓库文件留在实例上，Codex 把任务上下文发送到
所配置的模型服务进行推理。

dev box 没有公共 IP 地址。NAT 网关的 Elastic IP 提供
出站 IPv4 路径；它不会分配给 EC2。Session Manager 通过出站连接
承载 SSH 流量，因此 dev box 不需要入站 SSH 规则。
「私有」描述的是主机的网络暴露面：这种设计仍然通过 NAT 访问
公共服务端点。数据处理和推理位置
取决于所选的模型服务和账户配置。

### 启动实例

在 EC2 控制台中，在已获批准的私有子网中启动一个实例。这些
设置提供一个起点；请根据你的项目确定实例和存储的规格。

| 设置           | 配置                                                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 操作系统  | Amazon Linux 2023，`x86_64`。                                                                                                                        |
| 实例类型     | 按需 `t3.xlarge`；对于持续构建，请检查 CPU credit 设置。                                                                             |
| 根卷       | 50 GiB gp3，启用加密。                                                                                                                 |
| 公共地址  | 禁用公共 IPv4 分配。不要分配公共 IPv6 或 Elastic IP。                                                                          |
| 安全组    | 无入站规则；允许 Systems Manager、Codex 认证、所配置的模型服务和开发工具所需的出站 HTTPS。 |
| 实例配置文件  | 经过审阅的 Systems Manager 角色，仅在需要时添加更多工作负载权限。                                                                 |
| 实例元数据 | 要求 IMDSv2。                                                                                                                                     |
| 关停行为 | 停止。                                                                                                                                               |

选择一个 SSH 密钥对，并把其私钥保存在你的电脑上。根据你的保留要求
选择终止保护和根卷的终止时删除行为。不要
把凭证放进实例用户数据。

默认的 Amazon Linux `ec2-user` 账户可以使用 `sudo`。主机上的进程
即使启用了 IMDSv2 也可能通过元数据获取实例角色凭证。当你的工作负载
需要更强隔离时，使用受限的执行账户和更窄的权限，
并用该账户验证连接。

### 验证已保存的配置

打开已启动实例的详情并检查已保存的资源：

1. 确认预期的 VPC 和私有子网。检查子网生效的
   路由表，包括在不存在显式关联时的主路由表关联。
   其默认 IPv4 路由必须指向已获批准的 NAT 网关。
2. 确认该实例没有公共 IPv4、公共 IPv6 或 Elastic IP。
3. 检查每个已附加的安全组。即使你的 dev box 安全组没有入站规则，
   另一个已附加安全组的规则也可能
   允许入站访问。在组织开通完成之后以及连接之前重新检查；
   自动化可能在初始启动检查之后附加安全组。
4. 确认实例配置文件、IMDSv2 设置和加密的根卷。
5. 确认 Systems Manager 报告该实例在线，并且 SSH
   服务 `sshd` 处于活动状态。

如果组织自动化附加了带入站规则
的托管安全组，请在使用主机之前与网络所有者一起审阅其来源和协议。
不要未经所有者授权就更改共享安全组或路由表
来解决设置不匹配问题。

连接要求请参阅 [Session Manager 先决条件](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-prerequisites.html)。

### 通过 Session Manager 配置 SSH

在你的电脑上，验证要用于 Session
Manager 的工具和 AWS profile：

```bash snippet=setup reason="Check local tools and the AWS identity used by the SSH proxy"
aws --version
session-manager-plugin --version
aws sts get-caller-identity --profile devbox-admin --region us-east-1
```

确认返回的账户是已获批准的 AWS 账户。在浏览器中登录
AWS 控制台并不会认证单独的 CLI 环境。在 SSH 配置中使用
相同的已配置 profile；它可以不同于 EC2 上用于推理的身份。

在 `~/.ssh/config` 中添加一个具体别名。在本示例中，`devbox-admin` 是
本地 AWS profile，私钥位于 `~/.ssh/codex-devbox.pem`。从已验证的 EC2 实例详情中获取
实例 ID 和 Region。

```ssh-config snippet=configuration reason="OpenSSH host configuration for SSH over Session Manager"
Host codex-devbox
    HostName i-0123456789abcdef0
    User ec2-user
    IdentityFile ~/.ssh/codex-devbox.pem
    IdentitiesOnly yes
    ProxyCommand aws ssm start-session --profile devbox-admin --region us-east-1 --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p
```

使用 `chmod 400 ~/.ssh/codex-devbox.pem` 将私钥限制为仅所有者可读，
使用 `chmod 600 ~/.ssh/config` 限制配置文件。用
`ssh -G codex-devbox` 检查解析后的设置。

如果桌面应用找不到 AWS CLI 或 Session Manager 插件，请在 `ProxyCommand` 中使用
AWS CLI 的绝对路径，并提供一个包含插件目录的 `PATH`。
不要把凭证放在 SSH 配置中。

在接受首次 SSH 主机密钥之前，打开一个受信任的 Session Manager shell
并运行 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`。把 SHA256
指纹与你电脑上 `ssh codex-devbox` 的提示进行比较。如果不同，
请停止。

连接后，运行 `whoami`。此配置预期为 `ec2-user`。浏览器
Session Manager shell 可能使用 `ssm-user`，那是另一个独立账户。
关于传输和 IAM 细节，请按照 [AWS 通过 Session Manager 使用 SSH 的指南](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)操作。

### 在 EC2 上安装和配置 Codex

在 EC2 上安装 Git 和 Codex CLI：

```bash snippet=setup reason="Install Git and the official Codex CLI on the EC2 host"
sudo dnf install -y git
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

以 `ec2-user` 身份运行 Codex 安装程序，不要使用 `sudo`。按需安装你的项目的
语言运行时和构建工具。在一个全新的登录 shell 中验证
安装：

```bash snippet=setup reason="Verify that a fresh remote login shell can find the installed tools"
command -v codex
codex --version
git --version
```

桌面应用使用远程用户的登录 shell 来启动 app server。

使用你已批准的方式在 EC2 上认证 Codex。对于无头主机上的 ChatGPT 登录，
请运行：

```bash snippet=setup reason="Start user-operated device-code authentication on the remote host"
codex login --device-auth
```

你的账户或工作区必须允许设备码认证。如果其策略
阻止设备码，请使用常规浏览器登录，并通过 SSH 转发 localhost
回调。在带浏览器的电脑上，打开一个新的 SSH 会话：

```bash snippet=setup reason="Forward the remote browser sign-in callback over a loopback-only SSH tunnel"
ssh -L 127.0.0.1:1455:localhost:1455 codex-devbox
```

在该 SSH 会话中，运行 `codex login` 并在本地浏览器中打开
打印出的登录地址。回调通过 SSH 传输，因此 EC2 不需要公共监听端口或
入站规则。有关 API key 登录和其他受支持方式，请参阅[认证指南](https://learn.chatgpt.com/docs/auth)。

把凭证保存在目标远程用户的凭证存储或已批准的
环境中，不要复制另一台主机的 Codex 认证缓存。如果你
选择 Amazon Bedrock，请按照 [Bedrock 设置指南](https://learn.chatgpt.com/docs/amazon-bedrock)
配置 AWS 凭证、模型访问和 Region 设置。使用 EC2 dev box
并不要求 Bedrock。

启动一个新的 CLI 会话，打开 `/status`，并确认预期的认证
方式、模型提供方和模型。发送一条简短的测试提示。仅凭
回复成功并不能确定是哪个账户或提供方处理了它；还要检查客户端
状态。

### 连接桌面应用并验证执行

在桌面应用中，打开 **Settings > Connections > SSH**，添加或启用
`codex-devbox`，并选择远程主机上的一个项目文件夹。进行首次
检查时，创建一个空文件夹，例如 `/home/ec2-user/codex-smoke`。

为该文件夹开始一个新聊天：

```text snippet=reference reason="A prompt for a scoped read-only remote connection check"
Run a read-only connection check using only:
pwd
id -un
codex --version
git --version

Report the outputs. Do not change files, make network requests,
or inspect credentials or instance metadata.
```

预期得到所选的远程目录、`ec2-user` 以及已安装的 Codex 和 Git
版本。确认远程会话的提供方和模型。然后使用已获批准的认证方式选择或克隆
你的真实仓库，完成一个范围明确的
改动，运行相关测试，并审阅 diff。

关于远程项目的一般行为，请参阅
[连接到 SSH 主机](https://learn.chatgpt.com/docs/remote-connections#connect-to-an-ssh-host)。

### 排查问题

| 症状                                                | 检查                                                                                                                                                                                                            |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Session Manager 无法连接。                         | 验证实例角色、SSM Agent 状态、DNS、NAT 路由、出站 HTTPS 以及开发者的会话权限。                                                                                             |
| 终端 SSH 可用，但桌面应用无法连接。 | 检查具体主机别名、AWS profile、可执行文件绝对路径、插件 `PATH`，以及 `codex` 在远程登录 shell 中是否可用。                                                                |
| 会话报告 `ssm-user`。                        | 确认你处于 SSH 会话中，并且该别名解析到预期的 Linux 用户。                                                                                                                   |
| Codex 认证或模型请求失败。           | 检查所选认证方式、账户访问权限、模型提供方、模型、远程主机上的凭证可用性以及出站连接性。按照适用于你的登录方式的认证指南操作。 |
| 构建或依赖下载失败。                   | 在扩大权限之前检查已安装工具、存储、DNS、registry 访问和已批准的出口控制。                                                                                                |

### 停止或移除 dev box

在不需要计算资源时停止实例。停止会保留 EBS 卷；
它不会移除 NAT 网关或其公共 IPv4 地址。请为保留的
存储、NAT 可用性与数据处理、公共 IPv4、数据传输以及
所选模型服务的任何用量费用做预算。请参阅 [NAT 网关定价](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html)。

终止实例之前，保留必需的仓库更改和数据，
并查看终止会删除哪些卷。仅在确认没有其他工作负载使用专用网络后
才移除它。与所有者协调清理
共享资源。

## 可选后续步骤：Computer Use 与 EC2 设置 skill

手动连接成功之后，如果你的桌面客户端支持，
[Computer Use](https://learn.chatgpt.com/docs/computer-use)可以在未来的设置过程中帮助
检查 AWS 控制台。请自行完成登录和 MFA，并把私钥保存在你的电脑上。

下载 [EC2 设置 skill 包](https://cdn.openai.com/devhub/docs/codex/ec2-private-codex-devbox.zip)
并解压到 `~/.agents/skills/` 下。把 `references` 文件夹放在
`private-ec2-development-host/SKILL.md` 旁边。开始一个新的 Codex 聊天并调用
`$private-ec2-development-host` 来指导后续实例的设置。发现和自定义请参阅
[构建 skills](https://learn.chatgpt.com/docs/build-skills)。

你可以不使用 Computer Use 或该 skill，仅使用 SSH 和 Codex 桌面项目。
