---
title: "用 Remote Control 随处使用 Antigravity"
linkTitle: "Remote Control"
date: 2026-08-21
originalTitle: "Antigravity anywhere with Remote Control"
sourceUrl: "https://antigravity.google/blog/remote-control-for-antigravity/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 运行环境]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Remote Control 让用户只需网页浏览器即可连接并操作运行在不同机器（笔记本、服务器、桌面）上的 Antigravity 会话，同时保留对文件、工作区、构建工具、凭据和环境变量的完整访问。它支持多实例管理与切换，可在离开工作站后监控进度、审查改动和执行命令，且无需在另一台设备重建环境或会话。Remote Control 还提供主动推送通知，在 agent 完成一轮并需要用户输入时提醒，文中给出了移动端推送通知示例。

**保留理由**：说明 Remote Control 的浏览器接入方式、多机实例管理、本地环境保留与主动推送通知机制。

---

用 Remote Control 随处使用 Antigravity

使用智能体式 AI 编写软件已经从逐行生成代码片段，转变为重构整个子系统、运行大规模测试套件、诊断构建故障，甚至跨工作区管理复杂的版本控制。随着智能体在任务中承担更大范围，它们的运行时间也可能更长。对代码库的完整重构很容易花费更长时间。

传统上，软件开发者要么坐在那里自己写代码，要么（更近一些）在办公桌前监控智能体。他们可以盯着智能体日志希望它更快完成，或者在他们走开后对进展一无所知——不知道智能体是在他们离开五秒后完成的，还是二十分钟后。

借助 Antigravity，我们现在让你在移动时随身携带智能体，确保你不再被拴在单个物理工作站上完成工作。

## 什么是 Remote Control？

Remote Control 允许你连接并驱动运行在不同机器（笔记本、服务器、桌面）上的 Antigravity 会话，你只需要一个 Web 浏览器。手边有 Web 浏览器时，你可以远程连接到每台运行 Antigravity 的不同机器，并保留对你的文件、工作区、构建工具、凭据和环境变量的完整访问权限。Remote Control 界面是一个进入你工作区的安全窗口。

## Remote Control 的好处

让我们深入了解 Remote Control 的好处，并探索如何充分利用该功能。

### 多实例管理

我们中的许多人更喜欢为不同类型的工作使用不同的机器。借助 Antigravity Remote Control，你可以轻松让特定机器专用于 UI 开发，同时让其他机器（如云环境）处理基于服务器的任务。最重要的是，你可以无缝在这些实例之间切换，同时管理多个环境和智能体。

Antigravity Remote Control

刚刚更新

gcp-linux-server-env

在线 · 刚刚打开

[连接](https://antigravity.google.com)

local-laptop-ui-env

在线 · 刚刚打开

[连接](https://antigravity.google.com)

Antigravity Remote Control 多实例管理仪表盘的交互式预览。

### 不受束缚的生产力

Remote Control 让你可以从物理位置移动到任何地方。你可以启动一个复杂任务并离开你的机器。即使在你离开时，你也可以在远离工作机器的情况下监控进度、审查更改并在那台机器上执行命令。

### 保留本地上下文

你不再需要确保你构建所在的环境必须与你的工作机器环境匹配。如果你决定离开工作站并把笔记本带到别处，你可以让智能体继续运行，而无需在笔记本上重建该环境。这也意味着你可以继续一个你已经开始的会话，而无需尝试在不同的工作站上重建该会话。

### 主动推送通知

即使你通过 Remote Control 离开了你的机器，当需要你的输入或操作时，你仍然需要收到通知。这就是主动推送通知发挥作用的地方。我们在 Remote Control 中实现了推送通知，这样当你的智能体完成一轮并需要你的输入才能继续工作时，你就能收到提醒。

Antigravity•antigravity.google.com•刚刚

Antigravity

重构博客，加入一些花哨的样式和一条演示通知

移动端推送通知示例：当智能体需要用户输入时。

## 让你移动时智能体继续工作

当你离开键盘时，开发不必停止。使用 Antigravity Remote Control，你可以在办公桌下保留工作站的能力，同时提供在任何支持浏览器的环境中远程工作的灵活性。

要开始使用 Remote Control，请查看 [Antigravity 2.0 Remote Control](https://antigravity.google/docs/remote-control) 文档！在 [X](https://x.com/antigravity) 上告诉我们你是如何使用 Remote Control 的。
