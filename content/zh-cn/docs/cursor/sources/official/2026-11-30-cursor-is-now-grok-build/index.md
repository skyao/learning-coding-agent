---
title: "Cursor 改名为 Grok Build"
linkTitle: "改名 Grok Build"
date: 2026-11-30
originalTitle: "Cursor is now Grok Build"
sourceUrl: "https://grok.com/news/cursor-is-now-grok-build"
altUrls: ["https://forum.cursor.com/t/cursor-is-now-grok-build/179623"]
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [发布, 产品形态, 商业与规模]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 grok.com 的新闻页，用 extract.py 抽取正文。页面里的产品界面演示是脚本渲染的假界面，抽取后只剩零散文字（重复的产品清单、示例任务、头像文件名等），已删去；发布短片的播放器写成一行视频占位，封面图下载到 images/。同一公告在 forum.cursor.com 有官方帖子（作者为 Cursor 员工 Colin），内容是本篇的摘要版，列为 altUrls，不另存。已翻译。

**内容摘要**：2026-11-30，SpaceXSI 与 Cursor 的编程产品合并到 Grok Build 一个品牌下：Cursor 成为 Grok Build 桌面应用，原来的 Grok Build TUI 成为配套的终端产品，底层换成 Cursor 的 agent harness 并支持第三方模型，IDE、agent 会话与第三方模型照旧可用。桌面端完全重写了 Agents Window，改为不基于 VS Code 内核，宣称加载更快、内存占用更低、响应快 3 倍，可并行管理数十到数百个 agent，网页版改用同一套底层。近期新增多人协作的 Projects、把成果部署成托管应用的 Apps、基于同一 harness 的 Agents SDK、本地与云端的 computer use，以及合上笔记本仍继续运行的 SSH agent；TUI 新增第三方模型、code mode 与 workflows、跨会话记忆、agent 间消息与远程控制，并提供 `/import-claude`、`/resume-claude`、`/resume-codex` 迁移命令，12 月 7 日起 `@Cursor` 标签改用 `@Build`。

**保留理由**：改名与产品合并的一手公告，说明桌面端、终端、云端三条产品线合成一套 harness 后的形态，以及跨产品迁移命令与标签切换的时间点。

---

![](images/img-01-953fb3.png)

[视频：发布短片（页面播放器，封面图见下）]

今天，我们把 SpaceXSI 和 Cursor 的 AI 编程产品合并到同一个名字之下：Grok Build。

Cursor 成为 Grok Build 桌面应用，性能得到提升，并新增了帮助团队协作的功能。Grok Build TUI 成为其配套的终端产品，现在内置 Cursor 的 agent harness 和第三方模型。核心应用体验没有变化：IDE、你的 agent 会话和第三方模型都像以前一样工作。

8 月，SpaceX 完成了对 Cursor 的收购，把 SpaceXSI 和 Cursor 团队聚到同一屋檐下。我们已把产品和 ML 团队合并，作为一个团队，我们正把品牌统一到 Grok 之下：

- **Grok：** 通用聊天助手
- **Grok Build：** 为开发者和企业团队打造的编程应用
- **Grok Bot：** 面向通用知识工作的 AI 队友
- **Grok API：** 语音、图像等产品
- **Grok Origin：** agent 优先的代码仓库

## 新的 Grok Build

本次发布中，我们完全重写了 Agents Window——Grok Build 中用 agent 编程的主要界面。新的 Agents Window 加载更快、内存占用更少，响应速度提升 3 倍。

过去在长 agent 对话之间切换最多要花几秒，现在感觉是即时的。

为实现这一点，我们重构了应用架构，把繁重工作移到独立的 worker 线程，让渲染器尽可能快地响应用户操作。Agents Window 也不再构建在 IDE 的 VS Code 内核之上，而是从零设计，用于并行管理数十或数百个 agent。

这次重写本身就是用 Grok Build Projects 完成的。一小队工程师、PM 和设计师在同一个团队项目中协作，共享上下文，并在团队成员之间进行多 agent 协调。重写在数周内完成，而原计划需要数月。

最近几周我们还为 Grok Build 增加了许多新功能，包括：

- **为多人协作重建的 Projects。** 多名团队成员现在可以在共享空间中使用 agent、共享上下文，一起交付复杂功能或迁移。
- **Apps。** 把你构建的东西部署为托管应用，并用一个 URL 分享。
- **Agents SDK。** 在驱动 Grok Build 的同一套 harness 上构建你自己的 agent 和应用。
- **computer use（计算机操作），本地与云端。** Grok Build agent 可以在你的机器或云 VM 上驱动桌面应用并检查 UI 工作。
- **通过 SSH 的 agent** 现在可以持续工作，即使你合上笔记本。

## Grok Build TUI

终端是许多用 agent 编程的开发者偏好的工作场所。新的 Grok Build TUI 保留了开发者喜爱的原 Grok Build TUI 界面，底层运行 Cursor agent harness 的新改进版本。从 Cursor CLI 过来的用户会获得一系列新能力，包括 agent 之间的协调、workflows（工作流）和记忆。

### 本次发布的新内容

- **第三方模型支持。** 直接在终端中使用来自 Anthropic、Google 的最新模型以及开放模型。
- **code mode 与 workflows。** 自动把大任务拆解，在数百个 agent 上并行运行，验证工作，并把结果汇总成一份报告。
- **动态记忆。** agent 从你的会话中学习并把知识延续下去，因此每次会话都从上一次离开的地方开始。
- **agent 间消息。** 一个会话中的子 agent 可以直接互相交谈，彼此协调、互相解锁，你也可以在任意层级介入并引导其中任何一个。
- **远程控制。** 在笔记本上开始一个会话，然后从 Grok Build 移动应用继续引导它。命令、文件编辑和测试仍在你的机器上运行。

## 从 12 月 7 日起，用 @Build 代替 @Cursor

如果你目前在 Slack、GitHub、Linear、Jira 或其他应用中标记 `@Cursor`，请从 12 月 7 日起改用 `@Build`。调用 `agent` 的命令行和 API 自动化将按原样继续工作。

## 展望

新的 Grok Build 是我们构建过的最完整、最强大的编程工具集，把最好的 agent、桌面应用、终端界面和模型汇聚到一处。展望 2027 年，我们计划上线额外 10 GW 的计算容量，并发射我们的第一颗 Starmind 卫星，让太空计算成为现实。这意味着对每一位使用 Grok Build 构建的人来说，模型将聪明得多，agent 也将强大得多。
