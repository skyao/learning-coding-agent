---
title: "使用 Jules 构建：你的异步编码智能体"
linkTitle: "Jules 公测上线"
date: 2025-05-20
originalTitle: "Build with Jules, your asynchronous coding agent"
sourceUrl: "https://blog.google/innovation-and-ai/models-and-research/google-labs/jules/"
altUrls: []
author: "Kathy Korevec"
publisher: "Google"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 产品形态, 运行环境]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、分享按钮、文末推荐与订阅区，图片下载到 `images/`；大动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Google 的编码智能体 Jules 从 Google Labs 进入公开测试，向所有 Gemini 可用地区的用户开放且无需等待名单。Jules 将代码库克隆到 Google Cloud 虚拟机，读取完整项目上下文，执行写测试、构建功能、修 bug、升级依赖等任务，并异步在后台工作，完成后给出计划、推理和变更 diff。它使用 Gemini 2.5 Pro，支持 GitHub 集成、并行执行、修改计划和音频变更日志，且默认私有、不用私有代码训练。公测期间免费但有限额，未来计划引入收费。

**保留理由**：记录 Jules 的初始产品形态、云端虚拟机执行模型与 Gemini 2.5 Pro 配置，是理解其后来关停与数据导出安排的前史。

---

使用 Jules 构建：你的异步编码智能体

我们去年 12 月在 Google Labs 推出了 [Jules](http://jules.google/)，作为对真正编码智能体能成为什么样的早期一瞥。不是副驾驶，不是代码补全的跟班，而是一个能读取你的代码、理解你的意图并开始工作的自主智能体。

今天，Jules 进入公开测试，面向*所有人*开放。没有等待名单。全球范围内，[Gemini 模型可用](https://ai.google.dev/gemini-api/docs/available-regions)的所有地区均可使用。

### Jules 是什么？

Jules 是一个异步的智能体编码助手，可直接与你现有的代码仓库集成。它将你的代码库克隆到安全的 Google Cloud 虚拟机（VM）中，理解项目的完整上下文，并执行诸如以下任务：

- 编写测试
- 构建新功能
- 提供音频变更日志
- 修复 bug
- 升级依赖版本

Jules 异步运行，让你可以在它于后台工作时专注于其他任务。完成后，它会呈现其计划、推理以及所做更改的 diff。Jules 默认私有，不会用你的私有代码训练，你的数据在执行环境中保持隔离。

Jules 将代码库更新到新版本的 Node.js

我们正处在一个转折点：智能体开发正从原型走向产品，并迅速成为软件构建方式的核心。Jules 使用 Gemini 2.5 Pro，使其能够利用当今一些最先进的编码推理能力。配合其云端 VM 系统，它可以快速而精确地处理复杂的多文件更改和并发任务。

以下是使用 Jules 可以获得的内容：

- **在真实代码库上工作**：Jules 不需要沙箱。它利用你现有项目的完整上下文来智能地推理更改。
- **并行执行：** 任务在云 VM 中运行，支持并发执行。它可以同时处理多个请求。
- **可见的工作流：** Jules 在做出更改前会向你展示其计划和推理。
- **GitHub 集成**：Jules 在你已经工作的地方工作，直接嵌入你的 GitHub 工作流。无需切换上下文，无需额外设置。
- **用户可引导性**：在执行前、执行期间和执行后修改所呈现的计划，以保持对代码的控制。
- **音频摘要：** Jules 提供近期提交的音频变更日志，把你的项目历史转化为可收听的上下文相关变更日志。

![设置你的开发环境](images/img-01-5ce437.webp)

设置你的开发环境

![连接到 Github 并创建分支](images/img-02-2617f8.webp)

连接到 Github 并创建分支

![提示任务并批准 Jules 的计划](images/img-03-4ccc05.webp)

提示任务并批准 Jules 的计划

![在 Jules 执行任务时提供反馈](images/img-04-e57dfc.webp)

在 Jules 执行任务时提供反馈

![从面板管理你的所有 Jules 任务](images/img-05-a668f9.webp)

从面板管理你的所有 Jules 任务

在此公开测试阶段，访问免费，但适用使用限制。详情见[此处](https://jules-documentation.web.app/)。我们预计在此测试之后、随着平台成熟将引入定价。

[开始使用 Jules](http://jules.google/)，并探索[文档](https://jules.google/docs)。
