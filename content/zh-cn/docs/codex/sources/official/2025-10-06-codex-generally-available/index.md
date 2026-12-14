---
title: "Codex 正式发布（GA）"
linkTitle: "Codex 正式发布"
date: 2025-10-06
originalTitle: "Codex is now generally available"
sourceUrl: "https://openai.com/index/codex-now-generally-available/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 扩展机制, 协作流程, 商业与规模]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：Codex 宣布正式发布（GA），同时推出三项新功能：Slack 集成、Codex SDK 和管理员工具。Slack 中 @Codex 可从对话收集上下文并回复云端任务链接；Codex SDK 目前提供 TypeScript 版本，并新增 GitHub Action，也可用 codex exec 在 shell 工作流中运行。披露的使用数据包括：自 8 月初起 Codex 日使用量增长超过 10 倍，GPT-5-Codex 发布三周内处理超过 40 万亿 token，OpenAI 内部几乎所有工程师都在用 Codex，每周合并的 PR 多 70%。Cisco 称评审时间最多缩短 50%；自 10 月 20 日起 Codex 云端任务开始计入用量。

**保留理由**：Codex 从研究预览走向 GA 的节点证据，并包含 SDK、Slack 集成、管理员控制的首次官方说明以及早期客户案例与用量数字。

---

Codex 正式发布（GA）

[$ npm i -g @openai/codex](#)

我们宣布 Codex 正式可用（general availability），并推出三项让它对工程团队更有用的新功能：

- **新的 Slack 集成：** 直接在团队频道或线程中把任务委派给 Codex 或向它提问，就像对待同事一样。
- **Codex SDK：** 把驱动 Codex CLI 的同一个智能体嵌入你自己的 workflow、工具和应用，在 [GPT‑5‑Codex](https://openai.com/index/introducing-upgrades-to-codex/) 上获得最先进的性能，无需额外调优。
- **新的管理员工具：** 借助环境控制、监控和分析看板，ChatGPT 工作区管理员现在有更强的可见性和控制力来大规模管理 Codex。

自 [Codex 云端智能体](https://openai.com/index/introducing-codex/)于 5 月以研究预览形式发布以来，Codex 已稳步演进为更可靠、更有能力的编码协作者。现在你可以在编码的任何地方与它协作——在编辑器、终端和云端，全部由你的 ChatGPT 账户连接起来。自 8 月初以来，Codex 的日使用量增长了 10 倍以上，而 GPT‑5‑Codex 是我们增长最快的模型之一，发布后三周内处理了超过 40 万亿 token。

现在世界各地的开发者都在使用 Codex，从 Duolingo 和 Vanta 这样的初创公司到 Cisco 和 Rakuten 这样的大型企业。在 OpenAI 内部，它已成为我们构建方式中不可或缺的一部分：如今几乎所有工程师都在使用 Codex，而 7 月时还只有略多于一半。他们每周合并的拉取请求多了 70%，Codex 会自动评审几乎每一个 PR，在生产之前抓住关键问题。

Codex 的正式可用反映了各地开发者和团队采纳它的速度，也反映了它已经在多大程度上改变我们的构建方式。

## Slack 中的 Codex

在 Slack 频道或线程中 @Codex，它会自动从对话中收集所需的上下文、选择合适的环境，并回复一个指向 Codex 云端已完成任务的链接。在那边，你可以合并它的改动、继续迭代，或把任务拉到你的电脑上在本地继续。了解如何设置 Slack 集成，见[文档](http://developers.openai.com/codex/integrations/slack)。

[视频：Codex Slack 集成演示视频](https://vimeo.com/1124308790)

## Codex SDK

GPT‑5‑Codex 是为 Codex 训练的——具体说，是为驱动 Codex CLI 的开源智能体实现训练的。我们还调优了该智能体实现，使其提示词、工具定义和智能体循环在与 GPT‑5‑Codex 这类模型配合时交付更快、更准确的结果。

借助 Codex SDK，你只需几行代码就能把同一个智能体带入自己的工程工作流和应用。它提供用于解析智能体响应的结构化输出，以及用于恢复会话的内置上下文管理。SDK 目前提供 TypeScript 版本，更多语言即将推出。

#### TypeScript

```
import { Codex } from "@openai/codex-sdk";

const agent = new Codex({});
const thread = await agent.startThread();

const result = await thread.run("Explore this repo");
console.log(result);

//resume thread
const result2 = await thread.run("Propose changes")
console.log(result2);
```

我们还发布了一个新的 GitHub Action，便于把 Codex 集成进 CI/CD 流水线。如果你需要在 shell 环境中运行的工作流里直接使用 Codex 智能体，只需安装并运行 Codex CLI，使用 `codex exec`。关于使用 SDK 和 GitHub Actions 的更多信息，见我们最新的[指南](http://developers.openai.com/codex/sdk)。

## 新的管理员功能

ChatGPT 管理员现在可以在其工作区中编辑或删除 Codex 云端环境——例如删除敏感信息或清理未使用的环境。他们还可以为 Codex CLI 和 IDE 扩展的本地使用强制执行更安全的默认设置，例如通过受管配置定义覆盖项，或监控 Codex 采取的操作。新的分析看板还帮助管理员跟踪 CLI、IDE 和网页各处的用量，以及 Codex 提供的代码评审质量。

关于配置这些新控制的更多信息，见[管理员指南](https://developers.openai.com/codex/enterprise)。

![Codex 分析看板展示两张图表：按优先级统计每日代码评审问题的柱状图，以及代码评审反馈情绪随时间变化的堆叠面积图。置于带隐约代码的渐变背景上。](images/img-01-7f399f.webp)

## Codex 在实际工作中

### Cisco：代码评审快 50%

在 Cisco，工程师用 Codex 加快复杂拉取请求的评审，把评审时间最多减少 50%。花在人工检查上的时间少了，他们就能把更多精力投入有意义、有变革性的工作。Codex 通过评审人工编写的代码和它自己的输出为他们提供支持，帮助工程师保持高标准，同时实现更快、更有雄心的产品发布。

### Instacart：自动化代码清理

在 Instacart，Codex SDK 与他们的后台编码智能体平台 Olive 集成。工程师启动一个远程开发环境，一键完成端到端任务，用 Codex 编辑和测试改动。Codex 自动清理死代码和过期实验这类技术债，提升代码质量并降低各代码库的延迟。它还承担重复的、已充分理解的改动，减少积压并显著加快工程速度。

## 可用性与定价更新

Slack 集成和 Codex SDK 从今天起向 ChatGPT Plus、Pro、Business、Edu 和 Enterprise 套餐的开发者提供，而新的管理员功能将面向 Business、Edu 和 Enterprise 提供。

从 10 月 20 日起，Codex 云端任务也将开始计入你的 Codex 用量。关于各套餐下 Codex 定价如何运作的更多信息，见[这里](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)。

## 作者

OpenAI
