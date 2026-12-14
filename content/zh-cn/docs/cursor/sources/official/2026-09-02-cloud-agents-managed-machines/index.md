---
title: "在自己的机器上运行云端 agent"
linkTitle: "自托管机器"
date: 2026-09-02
originalTitle: "Run cloud agents on machines you manage"
sourceUrl: "https://cursor.com/blog/self-hosted-machines"
author: "Jack Pertschuk"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [运行环境, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。文中 AWS、Cloudflare、Vercel、Modal、Namespace 高管的引语按原文保留。

**内容摘要**：Cursor 推出 Self-Hosted Machines：cloud agent 的工具调用改在用户自己网络内动态调度的机器池上执行，基础设施由团队管理，agent 仍从 Cursor 启动和管理。默认的 Cursor 托管环境是每个会话一台专用 VM，带依赖安装、独立网络控制、按 agent 隔离、密钥脱敏与签名提交；自托管时只有执行环境外移，agent 循环、推理与规划仍在 Cursor 云端，worker 安装 Cursor CLI 后执行 `agent worker start` 建立出站长连 HTTPS，Cursor 不主动连入用户网络。配置分 My Machines 与 Pools，池由 controller 按团队提供的 spawn 脚本扩容，支持空闲超时与 hibernation 快照恢复；文中称 cloud agent 已产出 Cursor 内部合并 PR 的 60% 以上。

**保留理由**：给出自托管 cloud agent 的架构边界（哪些留在云端、哪些下沉到用户网络）、worker 注册命令与连接方向、池的扩缩容与休眠机制，以及内部 PR 占比这一数字，是云端执行环境设计的关键一手材料。

---

在你管理的机器上运行云 agent

Jack Pertschuk

Cursor 云 agent 可以执行在你网络内动态调度的机器池上。底层基础设施由你管理，而 agent 仍从 Cursor 启动和管理。

这让团队更能控制 agent 在哪里执行、使用什么基础设施。agent 可以紧挨着内部服务和源码管理运行，跑在定制硬件上，或使用难以打包成 Cloud Agent build 的操作系统和构建流水线。

云 agent 现在产出了我们内部合并的 PR 中的 60% 以上，并在我们合作的许多大型企业中承担着越来越大的软件工作份额。随着角色扩展，它们运行的机器也更重要了。这些新能力让团队能够规模化地提供和管理这类基础设施。

> 以 Lambda MicroVMs 作为 Cursor Cloud Agents 的计算层，开发者可以在自己的 AWS 账户中运行 AI 驱动的编码 agent。每台机器从快照近乎即时启动，空闲时挂起，恢复时保留完整状态。你的编码 agent 可以受益于 Lambda 的快速启动、强隔离和零集群管理，而工作由 Cursor 编排。

Ayush Kulkarni

AWS Lambda 高级产品经理

## 控制 agent 的执行位置

Cursor 托管环境仍是云 agent 的默认选项。每个会话运行在 Cursor 云内的一台专用 VM 上，依赖已安装，并有自己的网络控制。按 agent 隔离、密钥脱敏、出站控制和签名提交满足了大多数团队的安全要求。

团队通常在以下情况使用自托管机器（Self-Hosted Machines）：

- agent 的工具执行需要在其网络内部进行，直接访问源码管理、内部服务和代码仓库。
- agent 需要定制硬件（例如 GPU 或用于 iOS 开发的 Mac），或需要 Kubernetes、沙箱、托管 VM 这类基础设施。
- 其操作系统或构建流水线难以打包成 [Cloud Agent build](https://cursor.com/docs/cloud-agent/builds)。

使用自托管机器时，只有执行环境外移，agent 循环、推理和规划仍留在 Cursor 云端。工具的输出会回传给 Cursor 用于推理，可能包含代码；agent 的对话记录可能由 Cursor 处理和存储。团队仍可从桌面应用、[cursor.com](https://cursor.com/)、移动端、Slack、GitHub 和 Linear 访问云 agent。

![何时使用自托管机器、何时使用 Cursor 托管的云 agent 的判断指南](images/img-01-06d26e.png)![何时使用自托管机器、何时使用 Cursor 托管的云 agent 的判断指南](images/img-02-eec383.png)

## Worker 把你的基础设施接入 Cursor agent 循环

使用自托管机器时，工具执行从 Cursor 托管的 VM 移到你环境中的机器。那台机器持有仓库的工作副本、编辑文件并运行命令。一个 worker 把它连接到 agent 系统的其余部分。

要注册一台机器，安装 Cursor CLI 并运行 `agent worker start` 启动 worker。这会向 Cursor 云打开一条长期存在的出站 HTTPS 连接。会话开始时，Cursor 的 agent harness 负责推理和规划，然后把工具调用发给专用 worker 执行。worker 返回结果供下一轮推理使用。Cursor 从不主动向你的网络发起连接。

![架构图：Cursor agent 循环在云端，工具执行在你网络中的 worker 上进行](images/img-03-3e764d.png)![架构图：Cursor agent 循环在云端，工具执行在你网络中的 worker 上进行](images/img-04-172491.png)

![云 agent 的部署选项：Cursor 托管的机器，或你服务器和公有云上的 worker](images/img-05-95455d.png)![云 agent 的部署选项：Cursor 托管的机器，或你服务器和公有云上的 worker](images/img-06-a89c87.png)

worker 有两种配置方式。

1. **My Machines。** 这种配置把单台笔记本或 VM 连接到你的账户，最适合个人工作流。
2. **池（Pools）。** 池是一个有名称的 worker 队列，可以服务团队或企业。容量随请求到来而增加、在 worker 断开后减少，让你已有的云基础设施随开发者需求伸缩。

> 开发者应当能灵活地在最支持自己工作流的平台上运行编码 agent，企业也不应在「agent 在哪里运行、能访问什么」的控制权上妥协。开发的未来将建立在强大的 agent 之上，它们运行在安全、隔离的环境中。

Meagan Gamache

Cloudflare 开发者平台产品管理总监

## 云 agent 适应你的基础设施

worker 池现在可以随排队请求伸缩，并服务来自任何仓库的工作。我们还增加了对多家沙箱供应商的支持，以及在 Mac 之外支持 Linux 上的 computer use。

### 池按需伸缩，服务任何仓库

对云 agent 的需求常常成批到来，自托管机器池会自动适应这些峰值。这通过一个 controller 实现：它监视请求队列，并使用团队提供的 spawn 脚本按需启动机器。

如果池里有可用的 worker，该 worker 就领取请求。否则请求会等待更多容量可用，因此团队不必决定要留多少台机器一直运行。

团队可以为每个 worker 连接设置空闲超时。超时后，机器可以重置并重新进入池。团队也可以保留其工作区，以防 agent 收到后续消息。

> 自托管机器让团队掌控 Cursor agent 在哪里运行，而 Vercel Sandbox 让这件事毫不费力。每个任务按需获得一个隔离的沙箱，没有集群要管，也没有东西闲置。

Allen Zhou

Vercel 技术人员（Member of Technical Staff）

在 agent 空闲时让机器继续运行可能很贵。但如果释放了机器，后续消息到来时 agent 可能需要几分钟重建工作区。借助休眠（hibernation），团队可以改为对空闲机器做快照并停止它。如果后续消息在重连窗口内到达，快照会被恢复，worker 以相同 ID 启动。否则，请求可以转到新机器。

池并不绑定到单个仓库。请求只需指明池，任何可用的 worker 都能领取。这让一个池服务多个仓库。

### Worker 可运行在受支持的沙箱供应商上

自托管机器不要求从零构建自定义的沙箱层。我们与 [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/microvms-integrations-cursor-self-hosted-machines.html)、[Cloudflare](https://developers.cloudflare.com/sandbox/tutorials/cursor-cloud-agents/)、[Coder](https://coder.com/docs/ai-coder/agent-relay/cursor)、[Daytona](https://daytona.io/docs/en/guides/cursor/cursor-self-hosted-machines)、[E2B](https://docs.e2b.dev/agents/cursor)、[Modal](https://modal.com/docs/cursor)、[Namespace](https://namespace.so/docs/integrations/cursor) 和 [Vercel](https://vercel.com/kb/guide/cursor-vercel-sandbox) 合作，让 worker 可以在团队沙箱已经在运行的任何地方启动和编排。

> 在 Modal 上运行的 Cursor 自托管机器为每个 Cloud Agent 会话提供一个 Modal Sandbox，这样你就能交给它一台为任务量身定制的机器。

Adam Azzam

Modal 产品团队技术人员（Member of Product Staff）

### agent 在 Linux 和 Mac 上控制浏览器

Linux worker 现在与 Mac 一样支持 computer use。安装所需的 [computer use](https://cursor.com/docs/cloud-agent/self-hosted/computer-use) 依赖（包括 Chrome 或 Chromium）后，agent 可以点击、截图并控制浏览器。你可以观察它的桌面，或直接从 Cursor 接管控制。

> 没有 Mac 就无法构建 iOS 或 macOS 应用。Namespace Devboxes 为每个 Cursor Cloud Agent 启动一台真正的 Mac，现在它可以在 Apple silicon 上完成这类工作。

Hugo Santos

Namespace CEO

## 把云 agent 带入你的环境

团队花了多年时间围绕自己构建软件的方式来塑造基础设施。自托管机器让云 agent 更自然地融入其中，我们很期待看到团队把它推进到多远。

要连接一台机器或配置一个池，[从文档开始](https://cursor.com/docs/cloud-agent/self-hosted)。
