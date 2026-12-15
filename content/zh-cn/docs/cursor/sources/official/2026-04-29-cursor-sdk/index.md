---
title: "用 Cursor SDK 构建编程智能体"
linkTitle: "Cursor SDK"
date: 2026-04-29
originalTitle: "Build programmatic agents with the Cursor SDK"
sourceUrl: "https://cursor.com/blog/typescript-sdk"
author: "Roshan Sadanani"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 推出 TypeScript SDK，让开发者在自己的程序中调用与 Cursor 桌面端、CLI 和 Web 端相同的运行时、harness 和模型，当前对所有用户开放公测，可通过 npm install @cursor/sdk 安装并使用内置 /sdk skill。SDK 支持在本机、Cursor 云端的专属 VM 或自托管 worker 上运行 Agent；云端会话复用 Cloud Agents 运行时，有独立 VM、沙箱、仓库克隆和配置好的开发环境，可通过 Cloud Agents API 在 Agents Window 和 Web 端查看并接管任务。SDK 内置上下文管理、MCP 服务器、skills、hooks 和 subagents 等 harness 能力，并可使用 Cursor 支持的任何模型以及 Composer 2.5。文中给出代码示例、Cookbook 示例项目和客户案例，并按标准 token 消耗计费。

**保留理由**：记录了 Cursor SDK 的安装方式、代码示例、运行时选项、harness 能力、模型选择和计费方式。

---

用 Cursor SDK 构建编程智能体

Roshan Sadanani

我们推出 Cursor SDK，让你可以用驱动 Cursor 的相同运行时（runtime）、harness 和模型来构建智能体。

现在只需几行 TypeScript，就能访问运行在 Cursor 桌面应用、CLI 和 Web 应用中的智能体。你可以在自己的机器上运行它，也可以在 Cursor 的云上针对专属 VM 运行它，使用任何前沿模型。

[视频：演示（Mux 播放 ID 6GD01JjCvJuWP01F92i9GFd00t01CArHGZtTwmCkFmg1ZSU）](https://stream.mux.com/6GD01JjCvJuWP01F92i9GFd00t01CArHGZtTwmCkFmg1ZSU.m3u8)

编程智能体正在从面向个人开发者的交互式工具，演变为面向组织的可编程基础设施。Cursor SDK 让你部署智能体时无需承担构建和维护整个智能体栈的开销。许多团队正直接从 CI/CD 流水线调用智能体、为端到端工作流创建自动化，并把智能体嵌入他们的核心产品中。

Cursor SDK 现已在全量用户的公开测试（public beta）中可用。运行 `npm install @cursor/sdk` 即可开始，然后在构建过程中使用 Cursor 原生的 `/sdk` skill 获取指导。

```
import { Agent } from "@cursor/sdk";

const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2.5" },
  local: { cwd: process.cwd() },
});

const run = await agent.send("Summarize what this repository does");

for await (const event of run.stream()) {
  console.log(event);
}
```

## 快速将智能体部署到生产环境

构建运行快速、可靠、有能力且能安全地针对你的数据运行的编程智能体，需要实实在在的工程投入：安全沙箱、持久化的状态与会话管理、环境设置，以及上下文管理。而当新模型发布时，团队往往需要重做他们的智能体循环以利用它。

Cursor SDK 消除了这种复杂性，让你能专注于构建有用的智能体。

![Cursor SDK 架构图](images/img-02-383c5a.png)![Cursor SDK 架构图](images/img-03-fbf0c1.png)

**使用生产就绪的云基础设施**

从 SDK 发起的云会话运行在我们用于 [Cloud Agents](https://cursor.com/docs/cloud-agent) 的同一优化运行时上。每个智能体都有自己的专属 VM，带有强沙箱、仓库克隆和完全配置好的开发环境。

当你的笔记本电脑休眠或网络断开时，智能体会继续运行。你可以流式订阅对话，稍后再重新连接。智能体完成后，可以打开 PR、推送分支，或附加演示和截图。

```
// Initiate cloud agent to start a task...:
const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "gpt-5.5" },
  cloud: {
    repos: [{ url: "https://github.com/cursor/cookbook", startingRef: "main" }],
    autoCreatePR: true,
  },
});

const run = await agent.send("Fix the auth token expiry bug");
console.log(`Started ${run.id}`);

// ...check back in later, from anywhere:
const result = await (
  await Agent.getRun(run.id, { runtime: "cloud", agentId: run.agentId })
).wait();
console.log(result.git?.branches[0]?.prUrl);
```

SDK 使用我们更新后的 [Cloud Agents API](https://cursor.com/docs/cloud-agent/api/endpoints)，它让云智能体运行可以显示在 Cursor 的 Agents Window 和 Web 应用中。你可以用编程方式启动任务，然后打开 Cursor 查看进度或接管工作。

当你需要不同的运行时，同一个 SDK 可以在[自托管 worker](https://cursor.com/blog/self-hosted-cloud-agents) 上运行智能体，让代码和工具执行留在你的网络内部，或者在你本机运行以快速迭代。

**使用完整的 Cursor harness**

通过 SDK 启动的智能体受益于驱动我们桌面应用、CLI 和 Web 应用中 Cursor 的同一套 harness：

- **智能上下文管理（Intelligent context management）：** 代码库索引、语义搜索和即时 grep 帮助智能体更快、更高效地得到正确结果。
- **MCP 服务器（MCP servers）：** 智能体可以通过 stdio 或 HTTP 连接外部工具和数据源，既可以通过 `.cursor/mcp.json` 配置文件，也可以在调用时内联传入。
- **Skills：** 智能体会自动从仓库的 `.cursor/skills/` 目录获取 skill。
- **Hooks：** 通过 `.cursor/hooks.json` 文件在云、自托管和本地观察、控制并扩展智能体循环。
- **子智能体（Subagents）：** 把子任务委派给有自己提示词和模型的命名子智能体，由主智能体通过 `Agent` 工具启动。

**基于任何模型构建**

Cursor SDK 让你可以访问 Cursor 支持的每一个模型。只需改一个字段，就能把智能体路由到最适合当前任务的模型，达到你想要成本与能力的平衡。

而借助 [Composer 2.5](https://cursor.com/blog/composer-2-5)——一个以一小部分通用模型的成本达到前沿水平的专用编程模型——你能为大多数编程智能体任务获得智能与效率的最佳组合。

## 开发者正在构建什么

团队正在使用 Cursor SDK 更快地发布自定义智能体。例如，直接从 CI/CD 启动的可编程智能体，用于总结变更、定位 CI 失败的根本原因，并更新 PR 附上修复。其他团队则在构建自定义智能体平台，比如让 GTM 团队无需编写代码就能查询产品数据的内部应用。

一些客户甚至把 Cursor 直接嵌入面向客户的产品中，终端用户现在无需离开宿主应用就能获得智能体体验。

听听一些在 Cursor SDK 上构建的客户怎么说：

Faire、Rippling、Notion、C3 AI

「Cursor 提供了出色的云端体验，可以从编辑器和 CLI 并行运行许多智能体。我们对 SDK 感到兴奋，它提供了一条路径，让我们能在同一套云运行时上运行自己的可编程智能体，而无需管理 VM 或绕过内存限制，从而在不需开发者持续介入的情况下保持代码库健康。」

George Jacob

高级工程经理，Faire

## 从示例项目开始

我们在一个[公开的 GitHub 仓库](https://github.com/cursor/cookbook)中添加了几个入门项目，你可以 fork 并扩展它们用于自己的场景：

- **快速开始（Quickstart）：** 一个最小的 Node.js 示例，创建一个本地智能体，发送一条提示词并流式返回响应。
- **原型工具（Prototyping tool）：** 一个 Web 应用，用于启动智能体在沙箱化的云环境中搭建新项目骨架并迭代想法。
- **看板（Kanban board）：** 一个由智能体驱动的看板工具，工程师可以拖动一张卡片，让智能体以编程方式接手工作、打开 PR，并把结果作为附件发回来。
- **编程智能体 CLI（Coding agent CLI）：** 一个轻量级命令行界面，让你从终端启动 Cursor 智能体。

## 下一步

Cursor SDK 对所有用户可用，按标准的基于 token 的用量定价计费。

我们将继续投入 Cursor SDK，重点是让团队更容易跨更多语言、工作流和部署模式构建可编程智能体。

阅读我们的[文档](https://cursor.com/docs/sdk/typescript)了解更多，你也可以使用 Cursor 原生的 `/sdk` skill 来帮助你开始构建。
