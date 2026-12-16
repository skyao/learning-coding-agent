---
title: "选择 Cloud Agents 的运行位置"
linkTitle: "选择云代理运行位置"
date: 2026-12-16
originalTitle: "Choose where Cloud Agents run"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/choose-runtime"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档比较三种 Cloud Agents 运行方式：托管 Cloud Agents 在隔离云 VM 中运行，自托管 My Machines 通过个人机器执行工具调用，Pools 为组织管理的 worker 池；三种方式的 agent loop 都仍运行在 Grok Build 的云端。托管 VM 为 x86_64（amd64），arm64 需在 arm64 硬件上运行自托管 worker。决策树将是否符合书面策略的边界要求、是否能通过现有网络访问内部服务、是否需要自定义系统、特殊硬件或持久本地磁盘作为选自托管的依据。安全模型上三者都支持 Privacy Mode，但 My Machines 使用机器自身凭据，Pools 仅通过 Secret sync 获取控制台密钥。

**保留理由**：记录托管 Cloud Agents、My Machines 与 Pools 的选型边界、职责划分和凭据差异。

---

选择 Cloud Agents 的运行位置

托管云智能体（Managed Cloud Agents）在隔离的云 VM 中运行每个智能体，具有托管的生命周期、保存的环境、产物捕获，以及用于密钥和网络访问的仪表盘控制。

[自托管机器（Self-Hosted Machines）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted)通过 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) 或[池（pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)在你控制的硬件上运行工具调用。智能体循环仍运行在 Grok Build 的云端。

托管 VM 运行在 x86\_64（amd64）上。对于 arm64，请使用 My Machines 或池在 arm64 硬件上运行自托管 worker。

## 自托管还是托管：哪个适合你？

托管云智能体满足大多数团队的需求。使用这棵决策树评估什么最适合你的组织。

1. 书面策略是否要求仓库检出和工具执行必须留在你的边界内？是：Self-Hosted Machines，边界约束。

2. 智能体是否需要通过 Tailscale、PrivateLink 或出站允许列表仍然无法访问的内部服务？是：Self-Hosted Machines，网络可达性。

3. 你是否需要为大型仓库使用自定义操作系统、特殊硬件或持久本地磁盘？是：Self-Hosted Machines，硬件或磁盘。

所有回答都是否：托管云智能体，具有托管基础设施、弹性并发和全部云智能体功能。如果任一回答为是，则团队和企业选择 Pools，单机个人工作流选择 My Machines。

## 快速对比

| 选项 | 何时选择 | 你管理什么 |
| :--- | :--- | :--- |
| **托管云智能体（Managed Cloud Agents）** | 你希望 Grok Build 在完成初始设置后管理 VM 预配、隔离、快照、启动、产物、容量和环境部署。这是大多数团队推荐的路径。 | 首次环境配置、密钥、仓库访问和网络策略。之后由 Grok Build 管理主机和环境生命周期。 |
| **My Machines** | 你希望用个人笔记本电脑、devbox 或远程 VM 为特定用户和仓库执行工具调用。 | 机器、worker 进程、本地检出、凭据、运行时间、磁盘、网络访问，以及让机器保持干净的工作状态。 |
| **Pools** | 你需要组织管理的 worker 机群，具备服务账号认证、池路由、标签、Kubernetes、自动扩缩容或专用硬件。 | 主机、镜像、VM 重置、容量、自动扩缩容、worker 更新、监控、密钥、网络访问和事件响应。 |

## 从托管云智能体开始

托管云智能体通常是以最少运维让智能体安全访问代码和内部系统的方式。

当你能够通过以下方式配置访问时，请使用托管路径：

* 带设置命令、Dockerfile、快照和密钥的[云智能体环境](https://docs.grok.com/build/agents-window/cloud-agent/setup)。
* 按用户、团队或环境限制出站域名的[网络访问控制](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)。
* 当智能体需要访问你 VPC 或内网中的服务时，在环境中使用 [Tailscale 或类似的私有网络客户端](https://docs.grok.com/build/agents-window/cloud-agent/setup#running-tailscale)。
* 用于私有 GitHub Enterprise Server、GitLab Enterprise、Artifactory 或 Nexus 等软件包仓库、私有源代码控制 API 及相关 webhook 流量的[私有连接](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity)。

这样，设置完成后由 Grok Build 运营智能体基础设施，而你的团队控制每个环境可以访问哪些仓库、密钥和网络资源。

## 何时适合 My Machines

[My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines)最适合个人或小规模工作流：特定用户已经拥有一台机器，具备合适的检出、工具、凭据和私有网络访问。

适用于：

* 开发者的 devbox 或远程工作站。
* 依赖本地状态、而你不希望在云环境中重新创建的一次性仓库。
* 在构建集中管理的 worker 池之前做快速测试。

My Machines 不是组织范围的机群系统。每个 worker 都属于启动它的用户，目标仓库是启动时的仓库，并且必须在会话运行期间保持在线。你还要负责清理：清除状态、刷新检出、修复依赖，并让机器为下一次运行做好准备。

## 何时适合池

[池（Pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)面向希望集中拥有 worker 硬件或需要将工作路由到特定机群的 Enterprise 团队。

在需要以下能力时使用池：

* 使用服务账号认证，而不是按用户登录 worker。
* Kubernetes、自动扩缩容、标签和机群监控。
* 专用硬件配置，例如 GPU worker 或高内存构建机。
* 执行所有终端命令、文件编辑、浏览器操作和本地 MCP 服务器的公司管理主机。

代价是运维归属。你的团队运行机群、保证足够多的 worker 可用、给镜像打补丁和烧录、在运行之间重置 VM、管理容量、轮换凭据、监控健康状态并处理主机故障。如果你的主要要求是私有网络访问，请先尝试带网络控制、Tailscale 或私有连接的托管云智能体。

## 安全模型差异

三种选项都支持 Privacy Mode。主要区别在于工具执行发生的位置以及谁运营该执行环境。密钥也不同：My Machines 使用机器自身的凭据，而池仅通过 Secret sync 获得仪表盘密钥。

| 问题 | 托管云智能体 | My Machines | Pools |
| :--- | :--- | :--- | :--- |
| 智能体循环在哪里运行？ | Grok Build 的云端 | Grok Build 的云端 | Grok Build 的云端 |
| 工具调用在哪里运行？ | 托管隔离 VM | 你的机器 | 你的 worker |
| 谁管理主机和环境生命周期？ | Grok Build，在首次环境配置之后 | 你 | 你的团队 |
| 智能体如何访问私有资源？ | 环境网络、允许列表、Tailscale 或类似客户端，以及受支持的源代码控制路径的私有连接 | 你机器现有的网络 | 你 worker 机群的网络 |
| 哪些[环境](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted#environments-on-self-hosted-machines)设置适用？ | 全部 | 仅仓库列表 | 仅仓库列表 |
| 哪些仪表盘密钥会到达机器？ | 团队、用户和环境范围的密钥 | 无 | 团队和用户密钥，需通过 Secret sync |
| 最适合的运维形态 | 大多数团队和仓库 | 个人用户和特定机器 | 集中化企业机群 |

## 后续步骤

* [云智能体设置](https://docs.grok.com/build/agents-window/cloud-agent/setup)：继续使用托管云智能体，并配置环境、密钥和网络访问。
* [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines)：连接个人笔记本电脑、devbox 或 VM。
* [池（Pools）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)：为你的团队设置共享池。
* [自托管 worker 上的计算机使用](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/computer-use)：让智能体在你的 macOS、Linux 和 x64 Windows 机器上操控桌面和浏览器。
