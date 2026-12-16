---
title: "GitHub 集成"
linkTitle: "GitHub 集成"
date: 2026-12-16
originalTitle: "GitHub"
sourceUrl: "https://docs.grok.com/build/agents-window/integrations/github"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Cursor GitHub App（在 GitHub 上仍显示为 Cursor）连接仓库供 Cloud Agents 和 Bugbot 使用，连接 GitHub.com 需要 Grok Build 管理员和 GitHub 组织管理员权限；一个 GitHub App 安装只能属于一个 Grok Build 账户或团队，被其他账户或团队占用时会报错 "GitHub installation is already connected to another Grok Build target."，同团队管理员可将成员个人连接的 organization 安装转移到团队。GitHub Enterprise Server 集成要求受支持的 GHES（推荐 v3.8 或以上）、GHES 管理员和 Grok Build 团队管理员权限，需放行指定的入站 IP 或代理访问 GitHub REST/GraphQL API，并在 dashboard 注册 Grok Build Enterprise App，带数据驻留的 GitHub Enterprise Cloud（`*.ghe.com`）以 `https://<subdomain>.ghe.com` 作为 base URL 注册。Organization 内的团队可把 GitHub 安装共享给其他团队，接收团队可使用全部仓库且用量计入该团队，但同一仓库只有一个团队能开启 Bugbot；撤销共享也会删除该团队的 Bugbot 设置。GitHub IP allow list 场景下可通过托管 egress 代理访问，但代理仅对多席位团队计划开放且需联系支持启用，Agent VM 内的 `gh` 或 GitHub API 请求不走代理；App 申请仓库访问、PR、Issues、Checks、Actions 等权限，Agent VM 内的 `git` 与 `gh` 使用更窄的 token 且不能 dispatch 或重跑 workflow。

**保留理由**：记录 GitHub App 的安装归属、GHES 接入与注册要求、跨团队共享及 IP allow list 代理限制，并列出权限模型和 Agent VM 内 token 的边界。

---

GitHub

Cursor GitHub App 连接你的仓库，让你可以使用 [Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent) 和 [Bugbot](https://docs.grok.com/build/agents-window/bugbot) 等功能。在 GitHub 上，该应用仍显示为 **Cursor**。

## 设置

**GitHub.com**

需要 Grok Build 管理员权限和 GitHub 组织管理员权限。

1. 前往[仪表盘中的集成（Integrations）](https://grok.com/dashboard/integrations)
2. 点击 GitHub 旁边的 **连接（Connect）**；如果已经连接，则点击 **管理（Manage）**
3. 选择 **所有仓库（All repositories）** 或 **选定仓库（Selected repositories）**
4. 返回仪表盘，为你的仓库配置功能

要断开 GitHub 账户，请返回集成仪表盘，在 GitHub 一行点击 **断开连接（Disconnect）**。

首次将 Grok Build 账户连接 GitHub 时，**连接** 会登录 GitHub 以关联你的 GitHub 账户，而不安装应用。你可以把第二个 Grok Build 账户连接到一个已经安装了 Cursor GitHub App 的 GitHub 账户：那第一次连接不会移动或更改现有安装。

每个 GitHub App 安装只属于一个 Grok Build 账户或团队。如果另一个 Grok Build 账户或团队已拥有该安装，从你的账户连接会失败并提示「GitHub installation is already connected to another Grok Build target.」（译注：意为「该 GitHub 安装已连接到另一个 Grok Build 目标」），安装仍归其所有者。有一个例外：当团队管理员连接同一团队成员以个人身份连接的 organization 安装时，Grok Build 会把该安装转移到团队。GitHub Enterprise Server 安装不会显示此错误。

**GitHub Enterprise Server**

### 前提条件

* 运行受支持版本的 GitHub Enterprise Server（推荐 v3.8 或更新版本）
* 在你的 GHES 实例上具有管理员权限
* Grok Build 团队管理员权限（在仪表盘中看到 GitHub Enterprise 注册选项所必需）

### 网络

GHES 需要 Grok Build 的安全入站访问，以及用于 webhook 通知的出站访问。

#### IP 白名单（推荐）

将这些 IP 地址加入允许列表：

```text
184.73.225.134
3.209.66.12
52.44.113.131
100.63.97.141
100.63.144.57
18.210.232.136
3.208.51.163
3.224.130.48
3.234.118.132
34.197.19.148
34.198.251.120
34.199.187.247
35.170.160.152
44.215.226.85
52.202.172.69
54.81.109.217
54.204.61.44
54.236.99.119
67.202.63.191
184.193.125.229
184.193.223.40
184.194.140.210
184.194.175.144
184.194.208.56
34.192.39.182
50.16.106.255
44.217.29.124
3.223.245.201
54.164.185.10
34.194.133.23
35.170.116.221
```

> [!NOTE]
>
> 除 IP 白名单之外的其他连接选项，见[高级网络（Advanced networking）](#advanced-networking)。

#### 代理要求

如果你在 GHES 前面运行代理，确保它允许 Grok Build 的 GitHub App 集成使用经过认证的 GitHub REST 和 GraphQL API。Grok Build 在应用设置期间以及 webhook 投递之后使用这些 API 来解析仓库身份、检查拉取请求（pull request）状态、读取检查（checks）和审查（reviews），并更新先前的 Bugbot 输出。

代理应允许来自 Grok Build 的已认证 GitHub API 请求，不阻塞也不改写它们。

### 注册 Grok Build Enterprise App

1. 前往[仪表盘中的集成](https://grok.com/dashboard/integrations)。在 **源码管理（Source Control）** 部分，找到 **GitHub Enterprise** 一行（列在 GitHub 之下），点击 **管理应用（Manage apps）**。
2. 输入你的 GHES 实例的 **base URL**（例如 `https://git.yourcompany.com`）
3. 输入将拥有该应用的 **Organization** 名称
   * 这应是你 GHES 安装中公司的 Organization
   * 你需要对该 Organization 具有管理员权限
   * 其他 Organization 在应用注册后也可以访问它
   * 留空则使用你的用户账户（不推荐）
4. 点击 **注册（Register）**
5. 为 Grok Build Enterprise Application 选择一个名称（推荐使用默认名称）
6. 该应用会出现在你的 GHES 实例中可用的 GitHub Apps 下
7. 返回仪表盘，为你的仓库配置功能

> [!NOTE]
>
> 对于带数据驻留（data residency）的 GitHub Enterprise Cloud（`*.ghe.com`），使用相同的注册步骤，并将 `https://<subdomain>.ghe.com` 作为 base URL。

## 与其他团队共享安装

[组织（Organization）](https://docs.grok.com/build/agents-window/enterprise/organizations) 中的团队可以将其 GitHub 安装共享给同一 Organization 中的其他团队。这些团队无需再次安装 GitHub app，就能用该安装的仓库使用 Cloud Agents、自动化和 Bugbot。共享适用于 GitHub.com 和 GitHub Enterprise Server 安装。

1. **打开共享对话框**

   作为拥有该安装的团队的管理员，前往[仪表盘中的集成](https://grok.com/dashboard/integrations)，在 **GitHub** 或 **GitHub Enterprise** 一行选择 **与另一个团队共享（Share with another team）**。

2. **授予访问权限**

   在 **共享 GitHub 安装（Share GitHub installation）** 中，选择 **GitHub 账户（GitHub account）** 和 **团队（Team）**，然后点击 **授予访问权限（Grant access）**。

接收团队可以使用该安装上的每一个仓库，其用量计入该团队。集成页面上它的 GitHub 一行会显示拥有该安装的团队。

在共享同一安装的团队中，只有一个团队能为给定仓库开启 Bugbot。如果另一个团队已经为它开启 Bugbot，该团队的管理员必须先将其关闭。

要移除访问权限，再次打开 **与另一个团队共享**，在 **已共享给（Already shared with）** 下选择该团队旁边的 **撤销（Revoke）**。撤销也会删除该团队针对该安装仓库的 Bugbot 设置。

## IP 允许列表配置

如果你的组织使用 GitHub 的 IP 允许列表（IP allow list）功能来限制对仓库的访问，可以配置 Grok Build 使用一个只含少量 IP 的托管出口代理。

> [!WARNING]
>
> 无论你在下面选择哪种允许列表选项，只有在 Grok Build 为你的团队启用之后，Cloud Agents 才会通过出口代理发送 git 流量。请带上团队 ID [联系支持](https://docs.grok.com/build/agents-window/help) 以启用。该代理仅适用于多席位团队计划。个人账户不符合条件，包括个人计划上的 **个人团队（Personal Team）**。agent 的 VM 发出的其他 GitHub 调用（例如 `gh` 或 GitHub API 请求）不走代理。如果你的 agent 进行这些调用，还要把 [Cloud Agent 出口范围](https://docs.grok.com/build/agents-window/cloud-agent/security-network#egress-ip-ranges)加入允许列表。

### 为已安装的 GitHub 应用启用 IP 允许列表配置（推荐）

Cursor GitHub App 已预先配置好 IP 列表。你可以为已安装的应用启用允许列表，使其自动继承此列表。这是**推荐做法**，因为它让我们可以更新列表，你的组织会自动收到更新。

这会继承登记在 Cursor GitHub App 上的 IP 列表。它不会允许恰好使用这些地址的每一个客户端。

要启用：

1. 前往你组织的安全设置
2. 导航到 IP 允许列表设置
3. 勾选 **「为已安装的 GitHub Apps 启用 IP 允许列表配置」（"Enable IP allow list configuration for installed GitHub Apps"）**

详细说明见 [GitHub 的文档](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#allowing-access-by-github-apps)。

### 直接向允许列表添加 IP

如果你的组织在 GitHub 中使用由 IdP 定义的允许列表，或无法使用预配置的允许列表，请添加 [Git 出口代理与 IP 允许列表](https://docs.grok.com/build/agents-window/cloud-agent/security-network#git-egress-proxy-and-ip-allow-list) 中列出的代理 IP。

## 高级网络

自托管实例支持 IP 白名单之外的多种连接方式。设置细节和支持的私有网络选项见[私有连接（Private Connectivity）](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity)。

**AWS PrivateLink**

面向 Enterprise 客户提供。当你的 GitHub Enterprise Server 位于 AWS 中，或可置于 AWS Network Load Balancer 之后时，使用 AWS PrivateLink。PrivateLink 可以覆盖 Grok Build 访问 GHES，以及在需要时让 GHES 将 webhook 发回 Grok Build，而无需公网出口。

**最适合：** AWS 托管的 GHES 实例，以及希望使用私有 VPC 端点连接（private VPC endpoint connectivity）的团队

**安全：** HTTPS 加密、AWS PrivateLink、VPC 端点策略、服务账户访问令牌

**缺点：** 需要与 Grok Build 协调并设置 AWS 端点服务。

**Cloudflare Tunnel**

面向 Enterprise 客户提供。当 AWS PrivateLink 不切实际，或你需要仅出站（outbound-only）的部署模型时，使用 Cloudflare Tunnel。你的网络运行 `cloudflared`，Grok Build 提供隧道主机名和令牌。

**最适合：** 没有入站网络访问的环境

**安全：** HTTPS 加密、Cloudflare Tunnel、服务账户访问令牌

**缺点：** 需要在你自己的环境中运行并维护 `cloudflared`。

## 权限

GitHub app 请求以下权限以支持 Grok Build 功能：

| 权限                              | 用途                                                                      |
| --------------------------------------- | ---------------------------------------------------------------------------- |
| **仓库访问（Repository access）**                   | 克隆你的代码并创建工作分支                                  |
| **拉取请求（Pull requests）**                       | 创建 PR 并留下审查意见                                         |
| **议题（Issues）**                      | 跟踪审查过程中发现的 bug 和任务                               |
| **检查与状态（Checks and statuses）**                 | 报告代码质量和测试结果                                      |
| **Actions 与工作流（Actions and workflows）**           | 监控 CI/CD 流水线并从拉取请求触发 CI 重新运行            |
| **管理（Administration）**                      | 读取分支保护和必需检查规则，以判断 PR 是否可合并 |
| **自定义仓库角色（Custom repository roles）**             | 确定用户访问级别，以便显示正确的合并和审查选项  |
| **组织自定义属性（Organization custom properties）**      | 在筛选时呈现组织定义的仓库元数据                |

所有权限遵循最小权限原则。

这些是 Cursor GitHub App 的权限。在 Cloud Agent 的 VM 内，`git` 和 `gh` 使用另一个更窄的令牌，无法 dispatch 或重新运行工作流。如果 agent 需要这样做，请添加一个 GitHub 个人访问令牌（personal access token）作为名为 `GH_TOKEN` 的[个人密钥（personal secret）](https://docs.grok.com/build/agents-window/cloud-agent/security-network#runtime-secrets)。

## 受保护的 Git 范围（Protected Git scopes）

将你的 GitHub organization 锁定到你的 Grok Build organization，使只有你的团队可以用其仓库使用 Cloud Agents、自动化和 Bugbot。保护范围需要 GitHub 组织所有者或管理员权限。见[受保护的 Git 范围（Protected Git Scopes）](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#protected-git-scopes)。

## 故障排查

**Agent 无法访问仓库**

* 安装具有仓库访问权限的 GitHub app
* 检查私有仓库的仓库权限
* 验证你的 GitHub 账户权限

**拉取请求权限被拒绝**

* 授予 app 对拉取请求的写权限
* 检查分支保护规则
* 如果 app 安装已过期，重新安装

**在 GitHub 设置中看不到该应用**

* 检查是否安装在组织级别
* 从 [github.com/apps/cursor](https://github.com/apps/cursor) 重新安装
* 如果安装已损坏，联系支持

## 后续步骤

GitHub 集成连接后，配置使用它的功能：

* [Bugbot](https://docs.grok.com/build/agents-window/bugbot)：自动审查 PR，发现 bug 和安全问题
* [Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent)：在你的仓库上于云端运行的 AI agent
