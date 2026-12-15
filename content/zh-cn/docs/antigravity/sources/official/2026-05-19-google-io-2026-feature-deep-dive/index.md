---
title: "子智能体、hooks、定时任务、agent 管理与语音等功能详解"
linkTitle: "I/O 2026 功能详解"
date: 2026-05-19
originalTitle: "Subagents, hooks, scheduled tasks, agent management, voice, and much more"
sourceUrl: "https://antigravity.google/blog/google-io-2026-feature-deep-dive/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [功能更新, 多智能体, 扩展机制]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：详解 Antigravity 2.0 与 CLI 的新能力：subagent 现可模块化、专用或为空白状态，支持并行与工作区隔离，并继承主 agent 的工具配置与安全权限；异步任务管理把长任务放到后台，子智能体也可作为异步后台任务运行。Hooks 可在工具执行前后、模型调用前后及 agent 循环停止条件执行本地 shell 脚本，分全局与工作区级（工作区优先），以 JSON 文件存储。project 作为管理单位控制设置、可用资源与权限，另有 standalone agent 与原生 Git worktree（主 agent 可为隔离子智能体自动创建并清理 worktree）。定时任务按 cron 触发，当前固定使用 Gemini 3.5 Flash；语音输入用 Gemini Audio 模型实时转写。

**保留理由**：提供 subagent 继承权限、后台任务轮询机制、hooks 触发点、project 权限层级与 worktree 自动清理等具体机制。

---

子智能体、钩子（hooks）、定时任务、agent 管理、语音以及更多内容

[Google Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2) 和 [Google Antigravity CLI](https://antigravity.google/blog/introducing-google-antigravity-cli) 的发布带来了一大批横跨核心 agent、agent 管理和 UI/UX 的新能力。

在这篇博客文章中，我们将介绍其中一些亮点。

## 核心 agent 功能

### 子智能体

Antigravity 现在支持子智能体（subagent），不再仅限于单一的专用浏览器子智能体。子智能体现在是由主 agent 以编程方式派生的模块化、专用或空白状态的助手智能体。它们可以是内置角色、通用克隆（继承与主 agent 相同的提示词和环境），或即时动态注册（即主 agent 根据当前活动任务的需求定义子智能体的目标）。子智能体从主 agent 继承工具配置和安全权限，确保它们有权限执行指定任务，但不会更多。

子智能体支持带工作区隔离的并行化，这意味着更粗粒度的任务可以更快完成，而且往往完成得更好，因为主 agent 的上下文窗口不会被多个活跃的工作线程污染。

### 异步任务管理

过去，某些操作（例如安装 npm 包）会耗时很长，并阻塞 agent 做后续工作（例如编写应用代码）。Antigravity 的 agent 现在支持异步任务管理，意味着这些长时间运行的操作会被卸载到后台进程，从而不会阻塞主 agent 的活跃循环或用户界面。

子智能体也可以作为异步后台任务运行！在这种模式下，主 agent 的处理程序调用子智能体，并立即将控制权交还给用户。后台任务建立一个拦截式消息客户端，以捕获子智能体响应并实时将其流式传回主 agent 的进度日志。随后后台任务循环并定期轮询子智能体状态。一旦所有子智能体完成执行，后台任务便结束。

### 钩子

钩子（hooks）允许用户在 Antigravity agent 执行周期的关键阶段执行自定义本地 shell 脚本，例如在工具执行之前（有助于定制参数）、工具执行之后（用于日志记录）、模型调用之前（注入系统指令）、模型调用之后（覆盖退出规则），或在 agent 循环停止条件处（强制检查或阻止终止）。Antigravity 现在支持全局钩子和工作区特定钩子，后者在存在时优先，存储在 JSON 文件中。有关 schema 和预期文件位置的详情，请查看[文档](https://antigravity.google/docs/hooks)。

## Agent 管理

我们引入了核心的 agent 管理原语「项目」（project）。项目控制在该项目内调用的所有 agent 的设置（即 agent 整体应如何表现？）、可用资源（即 agent 可以访问什么？）和权限（即 agent 是否被允许采取某项操作？）。

由于 agent 不再为了组织和管理原因绑定到单个代码仓库，用户可以让一个特定项目中的 agent 使用多个本地文件夹。项目允许用户为不同的 agent 设置恰当范围的设置和权限，而不必让用户为了*所有* agent 采用任何任务中最宽泛的权限。默认情况下，每个项目采用你的全局权限。这些可以在项目层级扩充，并且设置必须在项目层级显式设置。默认设置是 Antigravity 定义的一组标准、保守的设置。

如果你有一个不需要项目的简单一次性任务，你也可以启动一个「独立」（standalone）agent（使用「新建对话」，不选择项目）。这些 agent 采用你的全局权限和 Antigravity 定义的标准设置，生成的对话会出现在左侧面板的单独区域中。

![独立对话在左侧面板中单独分组。](images/img-01-7764f2.png)

说到左侧面板，它已经过重新设计，以便更轻松地排序和识别。你现在可以按项目、状态或最近时间对对话分组，更改项目的显示名称，并切换是否显示 worktree 名称。说到这个，Antigravity 2.0 自带**原生 Git 工作树（worktree）支持**！只需在开始对话时选择「新建 Worktree」，Antigravity 会在后台先配置好一个工作树，然后在该新工作树路径中开始对话，从而保持你的活动目录干净。有趣的是：如果主 agent 委派给多个需要在隔离环境中工作的子智能体，它会自主为这些对话创建工作树并自动处理清理。

![开始新对话时可以轻松创建原生 Git 工作树。](images/img-02-7e925f.png)

## 定时任务

定时任务（Scheduled Tasks）允许你为希望 agent 定期处理的提示词设置 cron，而无需你手动提示或调用。这些任务可以用于未合并拉取请求（pull request）的每日摘要、对线上部署的每小时检查、系统架构变更的月度报告等等。

你只需设置日程、提示词和项目，agent 就会相应地在后台启动，生成的对话会出现在侧边栏中。你可以继续与这些 agent 中的任何一个交互，实现从异步到人在回路（human-in-the-loop）的无缝交接：

![](images/img-03-4d04df.png)

创建一个定时任务以按重复日程运行 agent 提示词，从侧边栏监控后台运行，并直接交接给人在回路的后续操作。

由定时任务调用的 agent 固定使用 [Gemini 3.5 Flash](https://antigravity.google/blog/gemini-3-5-flash-in-google-antigravity)，我们计划未来探索加入模型选择功能。

## 语音

研究表明，人类打字平均每分钟 50 词，说话平均每分钟 150 词。越来越多的 Google 员工将语音作为首选输入方式。在 Antigravity 2.0 中，我们向所有层级推出使用最新 Gemini Audio 模型的实时转写。只需在产品中文本输入框旁点击麦克风图标，即可开始提示。新的 Gemini Audio 模型最强大的方面之一是，它能够将漫无边际的口语转换为措辞清晰的文本。现在，你不必在把提示词发给模型之前花时间对输入进行文体编辑。如果你想要添加额外信息，或转写中有小错误，你也可以在发送提示词前进行任意编辑。

[视频：实时语音转写。](https://www.youtube.com/watch?v=8vFlYFkZrJY)

实时语音转写。
