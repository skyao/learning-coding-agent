---
title: "Agent SDK"
linkTitle: "Agent SDK"
date: 2026-10-20
originalTitle: "Introducing the Agent SDK"
sourceUrl: "https://cursor.com/blog/agent-sdk"
author: "Rustam Lalkaka"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [扩展机制, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；产品演示为 Mux 视频播放器，写成一行视频占位并保留播放地址；代码示例照录。

**内容摘要**：Cursor 发布 Agent SDK，即其构建 Bugbot、Security Reviewer、Rollouts 等托管 agent 所用的框架，让团队用代码定义 agent 并像普通软件项目一样管理。agent 目录里，提示词写成 Markdown，工具定义为 TypeScript 函数，配置文件、外部服务连接与评测并列存放，改动可走版本控制与评审。就绪后执行 `agent-sdk deploy` 一条命令即可构建、分配 URL 并跑在 Cursor 基础设施上，也可作为单个 Node 进程打包进容器自托管；SDK 内置 evals 与事件回放，并提供本地 playground。文中举例：Cursor 内部一个团队为让每个 PR 对照其经验知识库，用 SDK 约一天做出 kb-reviewer，现跑在其主仓库的每个 PR 上。PGA Tour 用该 SDK 支撑其软件开发工厂。SDK 即日起正式可用。

**保留理由**：官方说明了托管 agent 的代码组织方式、部署命令与自托管形态，并用 kb-reviewer 的一天开发周期与 PGA Tour 的采用作为落地证据，是理解 Cursor agent 平台化路径的一手资料。

---

推出 Agent SDK

Rustam Lalkaka

软件团队用「以代码定义的 agent」来处理开发生命周期中反复出现的工作。这些 agent 连接到团队工作的地方，在相关事件发生时行动，无论是评审一个 pull request、执行一项合规工作流，还是调查一次事故。

最有用的 agent 是针对某个团队具体运作方式量身定制的。到目前为止，构建这样的 agent，通常意味着采用一个围绕别人工作流设计的产品，或者从零开始。

今天我们发布 Agent SDK，也就是我们用来构建自己的托管 agent（如 Bugbot、Security Reviewer 和 Rollouts）的框架。Agent SDK 让你用代码定义 agent，并像管理其他任何软件项目一样管理它们。可以从模板开始，也可以让你的编码 agent 去读我们的文档。agent 准备好后，用一条命令 `agent-sdk deploy` 把它部署到 Cursor 基础设施上。

## 围绕你的工作流构建

Agent SDK 让你快速构建和部署按你团队方式工作的 agent。它们响应你团队已经在处理的事件，并遵循你团队可以检查和修改的策略。

代码评审是一个例子。每个团队都有自己的标准，规定什么需要关注、该由谁评审。借助 Agent SDK，你可以构建一个响应来自 GitHub、GitLab 或 Bitbucket 的 pull request 事件的 agent。该 agent 可以评估一次改动的风险、把它转给合适的团队，并批准符合你策略的改动。

举个例子：Cursor 内部一个团队建立了一个规模很大、增长很快的经验教训知识库，希望每个 pull request 都对照它来检查。这样即使代码库变化，团队过去的决定仍然有效。借助 Agent SDK，他们用了大约一天做出 kb-reviewer。它现在跑在他们主仓库的每个 PR 上，标记与某条已记录经验相矛盾的改动，为每条发现引用背后的笔记，并鼓励工程师协调它报告的不一致之处。

对于更复杂的工作，agent 可以把任务交给另一个拥有自己工具和会话的专门 agent。它们也可以把一项工作分给并行工作的子 agent。

Agent SDK 还开箱即用地支持评测（evals）和事件回放，让你能快速开发，同时保证关键工作流按你预期的方式执行。PGA Tour 用 Agent SDK 支撑他们的软件开发工厂。评测让他们保持快速推进。

> Agent SDK 让 PGA 得以在 Cursor 的基础设施上构建我们软件工厂的每一个组件。它提供了我们构建驱动开发流程的 agent 所需的灵活性。内置的评测支持让我们能快速试验新想法，并可靠地优化现有能力。

Michael Gyarmathy

PGA America 首席工程师

## 一切皆以代码定义

一个 Agent SDK agent 的组织方式像一个小型软件项目。指导它的指令与工具代码、外部服务连接以及用于测试它的评测放在一起。

每个文件代表 agent 知道的或能做的某件事。提示词用 Markdown 编写，工具定义为 TypeScript 函数。因为一切都是代码，改动可以走与你其余软件相同的版本控制和评审流程。

## 把 agent 部署到你需要的任何地方

准备好让一个 agent 投入使用时，可以在项目目录中运行 `agent-sdk deploy` 把它部署到 Cursor。该命令会构建 agent、给它一个 URL，并在我们的基础设施上启动它。你可以在仪表板里管理密钥和集成，同时继续使用本地可用的同一套日志、评测和 playground。

[视频：产品演示 1（Mux 播放 ID wSa1Fv1OwV2H8jzVwJYAb0202Op2tQXQPBn3Ew021zTWuk）](https://stream.mux.com/wSa1Fv1OwV2H8jzVwJYAb0202Op2tQXQPBn3Ew021zTWuk.m3u8)

你也可以在自己的基础设施上运行 agent。每个 agent 以单个 Node 进程运行，可以打包进容器。

## 开始使用

上手 Agent SDK 很像开始任何其他软件项目。创建一个项目目录，然后启动本地 playground：

```
import { homedir } from "node:os";
import { join } from "node:path";
import { defineAgent } from "@cursor/agent-sdk";

export default defineAgent({
  name: "Robo",
  model: {
    id: "composer-2.5",
    params: [
      { id: "effort", value: "high" },
      { id: "fast", value: "true" },
    ],
  },
  local: {
    cwd: join(homedir(), ".cache", "factory", "robo"),
  },
})
```

从那里，你可以在本地迭代、运行评测，然后用 `agent-sdk deploy` 部署。

Agent SDK 还附带 skill，引导编码 agent 走过开发过程。你可以让 agent 去读文档，让它帮你一起构建这个 bot。

Agent SDK 即日起正式可用。阅读[文档](https://cursor.com/docs/agent-sdk)开始使用。
