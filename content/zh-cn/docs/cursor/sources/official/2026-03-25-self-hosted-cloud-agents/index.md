---
title: "在自有基础设施中运行云 Agent"
linkTitle: "自托管云 Agent"
date: 2026-03-25
originalTitle: "Run cloud agents in your own infrastructure"
sourceUrl: "https://cursor.com/blog/self-hosted-cloud-agents"
author: "Katia Bazzi"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 发布, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 将 self-hosted cloud agents 正式 GA，代码库、工具执行与构建产物留在自有网络内，Cursor 负责编排、模型接入与界面体验。架构上 worker 通过 HTTPS 出站连接 Cursor 云端，无需入站端口、防火墙改动或 VPN；Cursor agent harness 负责推理与规划，把工具调用发给 worker 在本机执行并返回结果。每个 agent 会话有独立 worker，用 `agent worker start` 启动，可长驻或单次使用；大规模场景提供 Helm chart 和 Kubernetes operator，通过 `WorkerDeployment` 资源管理池大小、滚动更新与生命周期，非 K8s 环境可用 fleet management API 监控利用率与做自动扩缩。功能上保留隔离远程环境、多模型（Composer 2 或 frontier model）、plugins（skills、MCPs、subagents、rules、hooks）和团队权限，未来将支持演示产物、远程桌面接管与 automations。

**保留理由**：提供自托管云 agent 的出站 worker 架构、启动命令与 Kubernetes 扩展方式，以及企业安全隔离边界。

---

在自有基础设施中运行云智能体

Katia Bazzi

Cursor 现在支持自托管云智能体（self-hosted cloud agents），让你的代码和工具执行完全留在自己的网络内。

要让智能体自主并行处理许多软件任务，它们需要自己的开发环境。Cursor 云智能体在隔离的虚拟机中运行，每个虚拟机都有终端、浏览器和完整桌面。它们克隆你的仓库、设置开发环境、编写并测试代码、推送更改以供审查，并且无论你是否在线都持续工作。

今天，我们宣布自托管云智能体正式可用（generally available）。自托管智能体提供云智能体的所有优势，并带有更严格的安全控制：你的代码库、工具执行和构建产物永远不会离开你的环境。对于拥有复杂开发环境的团队，自托管智能体可以访问你的缓存、依赖和网络端点——就像工程师或服务账号那样。

![在你自己的基础设施内运行 worker，使用 Cursor 的智能体体验](images/img-01-e221b5.png)

> 「Cursor 云智能体非常擅长在我们的代码库上下文中编写代码。现在有了自托管云智能体，我们可以让它们访问运行测试套件和用内部工具验证更改所需的基础设施。这种自托管方案将让我们把端到端的软件构建完全委托给 Cursor 的云智能体。」

Graham Fuller

Brex 高级软件工程师

## 为什么需要自托管

许多处于高度监管领域的企业由于安全和合规要求，不能让代码、密钥或构建产物离开其环境。一些公司已经建立了成熟的环境，其中缓存、依赖和特定网络端点等关键输入只能通过配置严格的内部机器访问。

为满足这些需求，一些团队把工程资源转去构建和维护自己的后台编程智能体。Brex、Money Forward 和 Notion 等客户则选择了 Cursor 的自托管云智能体。

借助自托管云智能体，团队可以保留现有的安全模型、构建环境和内部网络设置，而 Cursor 负责编排、模型访问和用户体验。这使工程团队花更少时间维护智能体基础设施，更多时间使用它。

> 「鉴于我们作为金融服务提供商的严格安全要求，自托管支持是我们一直热切期待的功能。现在正在构建一个工作流，让近 1,000 名工程师能够使用 Cursor 的自托管云智能体直接从 Slack 创建 pull request。」

Yokoyama Tatsuo

Money Forward SRE & MEPAR 副部长

## 相同的产品，你的基础设施

自托管云智能体提供与 Cursor 托管云智能体相同的能力：

- **隔离的远程环境：** 每个智能体获得自己的专用机器，不共享，从而更好地并行化。
- **多模型：** 在我们的自定义智能体 harness 中使用 [Composer 2](https://cursor.com/blog/composer-2) 或任何前沿模型（frontier model）。
- **插件（Plugins）：** 用技能（skills）、MCP、子智能体、规则和钩子扩展智能体。
- **团队权限：** 控制整个组织中谁可以访问和管理云智能体运行。

自托管云智能体很快将能够通过生成视频、截图和日志来演示其工作供你审查。你还可以接管它们的远程桌面，并使用它们运行[自动化（automations）](https://cursor.com/docs/cloud-agent/automations)。

> 「自托管云智能体是让编程智能体为企业就绪迈出的有意义的一步。在 Notion 这样的大型代码库中，在我们自己的云环境中运行智能体工作负载，可以让智能体更安全地访问更多工具，并让团队无需维护多套技术栈。」

Ben Kraft

Notion 软件工程师

## 工作原理

worker 是一个通过 HTTPS 向 Cursor 云端建立出站连接的进程——无需入站端口、防火墙更改或 VPN 隧道。当用户启动智能体会话时，Cursor 的智能体 harness 负责推理和规划，然后把工具调用发送给 worker，以便在你的机器上执行。结果流回 Cursor 进行下一轮推理。

每个智能体会话都有自己专用的 worker，通过单条命令启动：`agent worker start`。worker 可以长期存在或一次性使用，无限期处理会话，或在任务完成后立即销毁。

对于扩展到数千个 worker 的组织，我们提供 Helm chart 和 Kubernetes operator。你可以用所需的池大小定义 `WorkerDeployment` 资源，控制器会自动处理扩缩容、滚动更新和生命周期管理。对于非 Kubernetes 环境，fleet management API 可让你监控利用率并在任何基础设施上构建自动扩缩。

今天就在你的 [Cursor Dashboard](https://cursor.com/dashboard/cloud-agents#self-hosted) 中启用自托管云智能体来试用，更多信息请参阅我们的[文档](https://cursor.com/docs/cloud-agent/self-hosted)。对于更大规模的全公司部署，请[联系](https://cursor.com/contact-sales?source=self-hosted-cloud-agents-blog)我们的团队。
