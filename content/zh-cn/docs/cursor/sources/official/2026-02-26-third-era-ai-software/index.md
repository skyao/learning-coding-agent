---
title: "AI 软件开发的第三个时代"
linkTitle: "第三个时代"
date: 2026-02-26
originalTitle: "The third era of AI software development"
sourceUrl: "https://cursor.com/blog/third-era"
author: "Michael Truell"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [产品形态, 商业与规模]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；页面开头原为 GIF 的演示动图改为指向 MP4 的视频链接。

**内容摘要**：Michael Truell 提出 AI 软件开发的第三个时代：从 Tab 自动补全，到同步的 agent 提示循环，再到能独立处理更大任务、时间跨度更长、人工指导更少的 agent。他说 Cursor 因此不再主要是写代码，而是帮开发者搭建「生产软件的工厂」，由 agent 群作为队友工作。文中的数据包括：内部合并 PR 中超过三分之一由云端自运行 agent 创建；2025 年 3 月 Tab 用户约为 agent 用户的 2.5 倍，如今反转为 agent 用户是 Tab 用户的 2 倍；过去一年 agent 使用量增长超过 15 倍；内部 35% 的合并 PR 来自云 VM 中的自主 agent。文章认为 Tab 时代持续近两年，第二个时代可能撑不到一年，并指出云 agent 以日志、录像和实时预览代替 diff，使并行运行变得可行。

**保留理由**：Cursor 官方对「第三时代」的定调文章，给出 Tab 与 agent 用户比例反转、15 倍增长、35% 云 PR 等时间线数字，是判断产品战略转向的一手依据。

---

AI 软件开发的第三个时代

Michael Truell

[视频：页面开头的演示动图（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-third-era-og-r1.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-third-era-og-r1.mp4)

几年前我们开始构建 Cursor 时，大部分代码是一次一个按键写出来的。Tab 自动补全改变了这一点，开启了 AI 辅助编程的第一个时代。

随后 agent 到来，开发者转向通过同步的提示—响应循环来指挥 agent。那是第二个时代。现在第三个时代正在到来。它的定义是：agent 能在更少人工指导下、在更长时间跨度上独立处理更大的任务。

因此，Cursor 不再主要是关于写代码。它是关于帮助开发者构建生产其软件的工厂。这个工厂由一群群 agent 组成，开发者像对待队友一样与它们互动：提供初始方向，为它们配备独立工作所需的工具，并审查它们的工作。

我们 Cursor 的许多人已经在以这种方式工作。我们合并的 PR 中已有超过三分之一由在云端自己的电脑上运行的 agent 创建。一年之后，我们认为绝大多数开发工作都将由这类 agent 完成。

### 从 Tab 到 agent

Tab 擅长识别哪些低熵、重复性的工作可以被自动化。在近两年里，它产生了显著的杠杆效应。

然后模型进步了。agent 能持有更多上下文、使用更多工具，并执行更长的动作序列。开发者的习惯开始转变，整个夏天缓慢变化，最近几个月随着 Opus 4.6、Codex 5.3 和 Composer 1.5 的发布而迅速变化。

这种转变如此彻底，以至于今天大多数 Cursor 用户从不碰 tab 键。2025 年 3 月，我们的 Tab 用户大约是 agent 用户的 2.5 倍。现在情况反转了：我们的 agent 用户是 Tab 用户的 2 倍。

![agent 成为主流，然后成为默认](images/img-01-17717d.png)![agent 成为主流，然后成为默认](images/img-02-68b54d.png)

过去一年，Cursor 中的 agent 使用量增长了超过 15 倍。

但这一转变已经在让位于更大的东西。Tab 时代持续了近两年。第二个时代——大多数工作用同步 agent 完成——可能撑不到一年。

### 云 agent 与工件

与 Tab 相比，同步 agent 在技术栈更高的层次工作。它们处理需要上下文和判断力的任务，但每一步仍把开发者留在环中。然而，这种实时交互的形式，加上同步 agent 在本地机器上争夺资源这一事实，意味着一次实际只能同时使用少数几个。

云 agent 消除了这两个限制。每个都在自己的虚拟机上运行，让开发者可以交出一个任务，转而去做别的事。agent 会花数小时完成它，迭代和测试直到对输出有信心，然后带着可以快速审查的东西回来：日志、录像和实时预览，而不是 diff。

这使得并行运行 agent 变得可行，因为工件（artifact）和预览给了你足够的上下文来评估输出，而无需从头重建每个会话。人的角色从引导每一行代码，转变为定义问题和设定审查标准。

### 转变正在 Cursor 内部发生

我们在 Cursor 内部合并的 PR 中，有 35% 现在由在云 VM 中自主运行的 agent 创建。我们看到采用这种新工作方式的开发者有三个特征：

1. 他们的代码几乎 100% 由 agent 编写。
2. 他们把时间花在拆解问题、审查工件和给出反馈上。
3. 他们同时启动多个 agent，而不是手把手陪一个做到完成。

在这套方法成为软件开发标准之前，还有大量工作要做。在工业规模下，单个开发者能绕过的偶发失败的测试或坏掉的环境，会变成中断每一次 agent 运行的故障。更广泛地说，我们还需要确保 agent 能尽可能有效地运作，并充分访问它们所需的工具和上下文。

我们认为[昨天发布的](https://cursor.com/blog/agent-computer-use) Cursor 云 agent 是朝这个方向迈出的初步但重要的一步。
