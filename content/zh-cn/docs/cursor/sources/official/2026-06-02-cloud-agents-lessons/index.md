---
title: "构建云 agent 的经验"
linkTitle: "云 agent 经验"
date: 2026-06-02
originalTitle: "What we’ve learned building cloud agents"
sourceUrl: "https://cursor.com/blog/cloud-agent-lessons"
author: "Josh Ma"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [运行环境, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面开头原为 GIF 的演示动图改为指向 MP4 的视频链接。

**内容摘要**：Josh Ma 总结构建云 agent 一年的经验，认为输出质量的最大因素是让 agent 拥有和开发者一样的完整开发环境——环境不完整时往往不报错，只表现为输出质量的细微下降。可靠性上，早期把本地做法搬到服务器、用 work-stealing 架构，beta 期常常只有一个 9；迁移到 Temporal 后跨过两个 9，如今 Temporal 每天处理超过 5,000 万个动作、700 多万个唯一工作流，内部超过 40% 的 PR 来自云 agent。架构上把 agent 循环、机器状态与会话状态解耦，agent 循环跑在 Temporal 而非 VM 上，从而可独立管理 pod 生命周期、使用只读或预热 VM。

**保留理由**：云 agent 基础设施的少有一手复盘，含可靠性从 1 个 9 到 2 个 9、Temporal 每日 5,000 万动作与 40% 内部 PR 等内部数字，以及环境/会话/机器解耦的架构取舍。

---

我们在构建云 agent 中学到了什么

Josh Ma

[视频：页面开头的演示动图（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/cloud-agent-learnings.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/cloud-agent-learnings.mp4)

一年前我们首次推出云 agent 时，它们看起来像是本地 agent 的直接延伸。此后，云 agent 的能力大幅扩展。

云 agent 现在运行在自己的专用虚拟机上，有自己的环境、依赖和网络访问。它们可以并行工作、无人值守运行，并能承担比待在笔记本上的本地 agent 更长的任务。

这些能力带来了环境搭建、可靠性和编排方面的挑战，而当 agent 跑在你的笔记本上时，这些挑战没那么明显。

在这篇文章中，我们想分享构建云 agent 时学到的最重要的经验，以及为什么这项工作越来越不像把本地 agent 移植到服务器，而更像在它周围构建一个操作层。

## 开发环境就是产品

过去一年我们认识到，云 agent 输出质量的最大单一因素，是确保它拥有像开发者那样的完整[开发环境](https://cursor.com/blog/cloud-agent-development-environments)。

在本地，你不必为此多想，因为本地 agent 从你的笔记本上免费继承了可用的开发环境。在云上，你必须从零重建这一切，而且很难察觉自己何时没有做到位。

不会崩溃，也不会有错误信息，通常唯一的迹象是输出质量的细微下降。起初你可能注意不到，或者即使注意到了，也可能把它归咎于模型。

但一次又一次，我们把它追溯到同一个诊断：云 agent 没有执行或验证工作所需的环境。一年前这没那么重要，因为模型反正也用不上多少环境。但随着它们变聪明，环境搭建已成为决定它们能否发挥全部潜力的因素。

![云 agent 架构](images/img-retry-03.png)![云 agent 架构](images/img-retry-02.png)

今天，要做到「完整环境」，需要重建多得惊人的基础设施：

- 更好的用户工具，用于构建 [agent 环境](https://cursor.com/blog/cloud-agent-development-environments)
- 在消息之间高效休眠与恢复 agent VM 的方法
- 快速、持久地对 VM 镜像做检查点、恢复与分叉的流水线
- 紧密的 harness 与客户端集成，让 agent 和人一样能理解环境并与环境交互

而随着云 agent 承担更多工作，它们需要受控的网络访问来创建 PR、拉取依赖和做调研。久而久之，我们最终构建出了本质上面向 agent 的企业 IT 系统，包括密钥脱敏、网络策略和凭据管理。

## 长时间运行的 agent 需要持久执行

云 agent 带来的可靠性挑战与本地 agent 不同。云 agent 不再争用你笔记本上的本地资源，而是运行在各自隔离的 VM 中。这让开发者更容易并行运行许多 agent，并委派常常耗时数小时而非数分钟的长任务。

但跑在 VM 里也让它容易受到干扰，例如推理供应商故障、pod 需要替换、EC2 节点宕机。

我们最初构建云 agent 时采用 work-stealing 架构，worker 节点可以领取 agent，并循环执行直到完成。这是把本地有效的东西移植到服务器上，结构很脆弱——我们早期的云 agent beta 经常只有一个 9 的可靠性。

![最初的云 agent 架构](images/img-03-792a6e.png)![最初的云 agent 架构](images/img-04-b6bc0e.png)

随着云 agent 逐渐成熟，我们发现自己快要重建许多 Temporal 已经解决的持久执行原语（例如重试机制、跨机器调度工作、跨节点故障的持久性），于是我们转而迁移到那里。

![当前基于 Temporal 的云 agent 架构](images/img-05-338583.png)![当前基于 Temporal 的云 agent 架构](images/img-06-ac70d1.png)

我们目前在 Temporal 上的 agent 循环能够挺过推理可靠性的短暂波动、pod 的休眠与恢复，以及跨越数天甚至数周的运行。仅这次迁移就把我们带过了两个 9 的可靠性；今天，Temporal 每天处理超过 5,000 万个动作，覆盖 700 多万个唯一工作流。在内部，超过 40% 的 PR 来自云 agent，而且还在增长。

![合并到 Cursor monorepo 的 PR 中来自云 agent 的比例随时间的变化](images/img-07-c6c420.png)![合并到 Cursor monorepo 的 PR 中来自云 agent 的比例随时间的变化](images/img-08-2802d1.png)

随着时间推移，我们学会了更好地设计 Temporal 工作流。我们从「永恒」的 agent 工作流转向多个更短的工作流，每个在完成单个任务后退出，这让版本升级更容易。我们还拆分出各个 activity，以便更好地捕获超时与重试——因为异步工具调用、子 agent 和推理供应商故障已经改变了我们的底层假设。

![云 agent 工作流每天在 Temporal 上的动作数](images/img-09-a621b0.png)![云 agent 工作流每天在 Temporal 上的动作数](images/img-10-f73e42.png)

## 把 agent 和机器与会话状态解耦

云 agent 不再只是一个跑在一台机器上的循环。一个 agent 可能在一台机器上运行，在几台机器上生成异步子 agent，或者先在本地启动再把工作委派到云端。子 agent 甚至可能比它的父 agent 活得更久，或跑在完全不同类型的 pod 上。

![agent、机器与会话状态解耦后的云 agent 循环](images/img-11-c7f00b.png)![agent、机器与会话状态解耦后的云 agent 循环](images/img-12-014ed8.png)

为做到这一点，我们发现把 agent 循环、机器状态和会话状态保持为解耦的组件很有价值。因为 agent 循环住在 Temporal 里而不是 VM 本身上，我们可以独立管理 pod 生命周期，并让 agent 跑在不同类型的 pod 上——包括只读 VM 或预热 VM 这类优化。

在会话这一侧，我们把存储与流式传输层从核心 agent 工作流中分离出来。我们构建了一套高效的只追加（append-only）存储机制，把会话更新流式推送到 Web 与桌面客户端。这一层会考虑重试：如果 agent 循环的某一步在流出部分输出后失败、随后被重试，客户端能够检测到，回退其流，并显示新数据而不是旧数据。

## 知道何时不要挡路

![云 agent 会话流程](images/img-retry-01.png)![云 agent 会话流程](images/img-14-709cc2.png)

构建云 agent harness 意味着不断重新评估有多少行为是确定性的、有多少交给 agent 自己决定。

早期我们不太信任 agent，所以 harness 会在每个任务后复核它的工作、强制提交并推送。随着模型变聪明，我们开始把逻辑从 harness 移到 agent 掌控的工具里。一年前，多仓库设置需要硬编码在 harness 行为中。现在我们可以把仓库布局交给 agent，暴露操作分支和 PR 的工具，让它自己决定怎么完成工作。

CI Autofix 也有同样的演变：早期版本的云 agent harness 里含有抓取任务失败日志并写入 VM 的逻辑。现在我们只需让 agent 能访问 GitHub CLI，并自动把过大的输出写入它可以搜索的文件。给 agent 的通知变得简单得多，我们预期这一趋势会继续。

harness 并没有消失，变化的是它包含的内容。计算机操作（computer use）眼下就是个好例子。我们的云 agent harness 有一个专用于 computer use 的子 agent 类型，有自己的模型路由、定制提示词和屏幕录制。VNC 和 Chrome 属于环境，由父 agent 与子 agent 共享。这让父 agent 也能直接使用它们，例如运行一个 Playwright 脚本。我们使用这套脚手架，是因为模型还没有完全准备好独立处理 computer use，但何时调用它仍由 agent 控制。

云 agent 在 harness 中也需要与本地 agent 不同的提示词。我们鼓励它们更自主，因为被阻塞的代价高得多。在本地，agent 停下来等许可时你知道；而在云上，它可能在那里坐上几个小时，直到你回去查看。

## 自愈的 agent 环境

面向未来，我们专注于超越「牵着 agent 的手」与「完全不挡路」之间这种二选一。更好的模式是给 agent 提供理解周围系统的工具。

我们希望云 agent 能够在缺少密钥、网络访问被阻塞、或环境以其他方式阻碍它取得进展时报告出来，然后能以自愈的方式行动。在[最近一篇研究博客](https://cursor.com/blog/bootstrapping-composer-with-autoinstall)中，我们谈到实现这一点的一条路径，我们称之为「autoinstall（自动安装）」。

云 agent 在短短几个月里进步巨大，我们预期变化的速度只会从这里开始加快。Cursor 云 agent 让团队能利用这一广阔的能力面，而无需构建或维护下面的基础设施。
