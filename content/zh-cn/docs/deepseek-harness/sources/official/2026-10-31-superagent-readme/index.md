---
title: "dsh-superagent 仓库 README"
linkTitle: "superagent README"
date: 2026-10-31
originalTitle: "dsh-superagent"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/README.md"
altUrls: ["https://github.com/deepseek-ai/dsh-superagent-prototype"]
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [发布, 多智能体, 协作流程]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "仓库创建于 2026-10-31，文件最后一次提交也在当天，date 取该日期。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 是 DeepSeek 在 deepseek-ai 组织下开源的研究原型（仓库 deepseek-ai/dsh-superagent-prototype，MIT 许可），作为 DeepSeek Harness 的插件运行；README 自述「仅供参考的研究原型，不是 DeepSeek 官方产品」，发布方仍是 DeepSeek 团队，归官方资料。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。已翻译。

**内容摘要**：dsh-superagent 是针对单个 GitHub 仓库的主动式编程智能体，打包为 DeepSeek Harness 的 bundle，监听 GitHub 和可选的飞书。获授权者向它提出工作后，它开一个工作项，在自己的 agent 会话和目录中处理，并在原对话中回复（例如提交 pull request），Web 面板显示需要人处理的事项。原文声明这是仅供参考的研究原型，不是 DeepSeek 官方产品，且与文中所述文章的实现不完全一致。仓库提供 000 至 008 号编号文档（理念、领域模型、授权、执行、提示词、面板、部署、架构、Cookbook），安装由 coding agent 按 SETUP.md 引导完成，许可证为 MIT，`pnpm check` 运行类型检查、测试和构建。

**保留理由**：提供 dsh-superagent 的官方一手定位与文档目录，说明它是 DeepSeek Harness 之上的插件式 bundle 及其研究原型性质，其他同批页面只在具体设计层面展开。

---

dsh-superagent

> **仅供参考的研究原型，不是 DeepSeek 官方产品。** 这份代码出自我们团队日常的开发工作，其中很大一部分工程由编程智能体完成。请把它当作研究代码，而不是可投产的软件。它可能仍有 bug，编码风格和工程实践也可能不一致。在你自己的环境中使用前，请先审查并调整。
>
> 我们为公开发布做了适配，因此它与我们的内部版本，以及《Exploring Super-agent Design: Towards a More Autonomous Agent System》一文描述的实现并不完全相同。文章中讨论的部分设计属于未来发展方向，并未在此原型中实现。

dsh-superagent 是面向单个 GitHub 仓库的主动式（proactive）编程智能体，打包为 [DeepSeek Harness](https://www.deepseek.com/en/harness/) 的 bundle。它监听 GitHub，以及可选地监听飞书（Feishu）。当获授权的人向它提出工作需求时，它会开一个工作项（work item），在自己的 agent 会话和目录中处理，并在原对话中回复，例如提交一个 pull request。Web 面板会显示哪些事项需要人处理。

它也是一种与智能体协作的方式：**尽可能少占用人的注意力，尽可能多地提供价值。** 一个能为整个团队行动的智能体，也能浪费整个团队的注意力，所以它只在被要求时、或在团队写下的规则允许时行动，只在必须有人行动或有人能用上结果时开口。[docs/000-philosophy.md](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md) 解释了这个原则，以及它对运维者提出了什么要求。

## 安装

安装有很多步骤，所以由智能体陪你完成。对你的编程智能体说：

> 阅读本仓库的 SETUP.md，和我一起安装设置 dsh-superagent。

它一次问一个简短的问题，先完整展示一遍计划，然后安装并配置好一切。它遵循的是 [SETUP.md](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/SETUP.md)。

## 文档

按顺序阅读编号文档；每一篇只建立在它之前的文档之上。

- [000 理念](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/000-philosophy.md)
- [001 领域模型](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md)
- [002 授权](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md)
- [003 执行](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/003-execution.md)
- [004 提示词](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/004-prompts.md)
- [005 面板](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/005-panel.md)
- [006 部署](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md)：手动安装、配置、升级与故障排查
- [007 架构](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/007-architecture.md)
- [008 Cookbook](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/008-cookbook.md)：添加一个来源（Source）

## 开发

`pnpm check` 运行类型检查、测试和构建。

## 许可证

[MIT](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/LICENSE)
