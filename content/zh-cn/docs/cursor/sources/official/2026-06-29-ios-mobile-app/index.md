---
title: "Cursor for iOS：随时随地构建"
linkTitle: "Cursor for iOS"
date: 2026-06-29
originalTitle: "Build from anywhere with Cursor for iOS"
sourceUrl: "https://cursor.com/blog/ios-mobile-app"
author: "Chris Brauchli, Rikki Mukherjee & Kevin Niparko"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 产品形态, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。作者头像（avatars.slack-edge.com）一并删去。

**内容摘要**：Cursor 推出原生 iOS 应用 public beta，可启动云端 always-on agent 或通过 Remote Control 控制电脑上的 agent，支持选择 frontier model、语音输入和 slash commands。agent 运行时可离开应用，通过锁屏 Live Activities 与推送通知接收完成、需要输入或待评审提醒；完成后可查看 cloud agent 生成的 demo、截图和日志、检查 diff、追加指令或直接合并 PR。支持本地与云端交接：把本地 plan 发给 cloud agent、将活跃 agent 移到云端继续运行，再把云端会话移回电脑本地测试；还可设置保持电脑不休眠以确保可达。iOS 版在所有付费套餐提供 public beta，2026 年 7 月 5 日前移动端 Composer 2.5 运行享 75% 折扣，官方还计划支持无仓库聊天。

**保留理由**：记录 Cursor 移动端的本地/云端控制方式、通知机制、云 VM 交接流程与上线价格信息。

---

随时随地用 Cursor for iOS 构建

Chris Brauchli, Rikki Mukherjee & Kevin Niparko


[视频：演示（Mux 播放 ID cpYLjD00vBIoesYxitQLcrYWlgC8ZjILLdh3xaS1rIEU）](https://stream.mux.com/cpYLjD00vBIoesYxitQLcrYWlgC8ZjILLdh3xaS1rIEU.m3u8)

Cursor 现已推出原生 iOS 应用，处于公开测试版（public beta），让你随时随地构建。

迄今为止，开发者们一直在设法绕开本地机器的局限，随身带着半开盖、保持清醒的笔记本电脑四处奔波。

借助 Cursor for iOS，你可以在云端启动常驻智能体（always-on agents），也可以在手机上控制运行在电脑上的智能体。灵感来临时随时启动，工作准备好评审时收到通知，还能在路上合并 PR。

无论你的智能体运行在你的机器上还是云端，你都可以在任何地方推进工作。

[获取 Cursor for iOS

→](https://apps.apple.com/app/cursor/id6767085653)

### 随时随地启动和跟踪智能体

无论你是在赶航班、做饭，还是在健身房两组训练之间，现在都可以把握灵感闪现或好奇心起的时刻。

打开 Cursor 移动应用，选择一个代码仓库（repo），像在桌面应用上一样启动智能体。你可以任选前沿模型（frontier model），用语音输入把想法说出来，并使用斜杠命令（slash commands）引导 Cursor 朝正确的方向前进。

[视频：演示（Mux 播放 ID AXlL6PLYms8YkALE4dOsHGkVFC5sVNLgnjEIv93wXYc）](https://stream.mux.com/AXlL6PLYms8YkALE4dOsHGkVFC5sVNLgnjEIv93wXYc.m3u8)

对于运行在电脑上的智能体，使用 Remote Control 从手机继续指挥它们。为了在你离开办公桌时确保机器仍可访问，可以启用一项让电脑保持唤醒的设置。

### 在手机上工作的新方式

在 Cursor，我们从范围明确的小任务到长期运行的项目都使用移动应用。它已经为我们的团队和早期测试用户带来了新的工作流：

- **值班时处理事故：** 午饭时被传呼，你可以启动一个智能体调查并提出修复方案。等你回到电脑前，PR 已经可以评审了。
- **解决客户问题：** 如果你不在办公桌时客户报告了一个时效性强的 bug，你可以从手机启动智能体复现问题、检查相关代码并着手修复。
- **根据其他移动应用上的反馈行动：** 当你在 X 或其他平台看到用户反馈时，截图、添加标注，然后作为视觉上下文发给智能体。这通常是最快开始设计或 UI 改动的方式。

### 随时掌握进展

智能体启动后，你可以离开应用。当智能体完成、需要输入或准备好评审时，Cursor 会通过锁屏上的 Live Activities（实时活动）和推送通知持续向你同步。

[视频：演示（Mux 播放 ID 9C3ezy2Ce00viCd00YLrnj69BsatQdD02OhcqO500xF00P34）](https://stream.mux.com/9C3ezy2Ce00viCd00YLrnj69BsatQdD02OhcqO500xF00P34.m3u8)

除了代码，[云端智能体（cloud agents）](https://cursor.com/docs/cloud-agent)还会生成演示、截图和日志，方便你验证它们的工作。当智能体完成后，你可以查看这些生成的产物、检查差异（diff）、留下后续指令，或者直接从应用合并 PR。

[视频：演示（Mux 播放 ID vHFOuPIVlqmUF7k5bHQUZDOqWZ701sXVx8IXd027ymmxw）](https://stream.mux.com/vHFOuPIVlqmUF7k5bHQUZDOqWZ701sXVx8IXd027ymmxw.m3u8)

### 本地与云端之间的交接

云端智能体运行在隔离的虚拟机中，拥有完整的开发环境来测试、验证和演示工作。由于它们使用各自的工具和资源异步运行，云端智能体可以运行更长时间，并在无需人工干预的情况下反复迭代，直至产出可合并的 PR。

为了利用这些能力，可以把本地计划（plan）发送给云端智能体，或者把活跃的智能体移到云端继续运行。你还可以把云端会话移回你的电脑，在合并前于本地测试改动。

### 后续计划

随着时间推移，在云端运行智能体的体验将变得与在本地机器上运行没有区别。在那之前，我们希望借助 Remote Control 以及本地与云端之间的顺畅交接，让在两种环境中使用智能体都变得轻松。

我们还在开发创建无仓库聊天的能力，以便更轻松地启动不需要代码库上下文的任务。如今已有团队在使用 Cursor 配合 MCP 查询 Datadog 日志、汇总 Slack 频道中的动态等。

Cursor for iOS 现已在所有付费套餐中以公开测试版提供。即日起至 2026 年 7 月 5 日，在移动应用中使用 [Composer 2.5](https://cursor.com/docs/models/cursor-composer-2-5) 可享 75% 折扣。

[下载 iOS 版](https://apps.apple.com/app/cursor/id6767085653) 开始从手机构建，或阅读 [文档](http://cursor.com/docs/cloud-agent/mobile) 了解更多。

![下载 Cursor for iOS 的二维码](images/img-01-9894ff.png)
