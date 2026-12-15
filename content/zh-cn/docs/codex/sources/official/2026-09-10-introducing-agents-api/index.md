---
title: "推出 Agents API"
linkTitle: "Agents API"
date: 2026-09-10
originalTitle: "Introducing the Agents API"
sourceUrl: "https://openai.com/index/introducing-the-agents-api/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环, 多智能体]
products: [codex]
dateNote: "date 取页面显示的日期 September 10, 2026。首轮收集时未收录，2026-12-15 补录。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。抽取前先把带行号的代码查看器（`pre` 内每行一个 `div.flex-row`）还原为普通 `pre`/`code`，避免行号与代码拆成交替段落；删去页首日期与栏目链接、页尾标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「(opens in a new window)」删去，相对链接补 `https://openai.com`。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按正文推断放在开头两段之后；文中 2 张示意图下载到 images/。已翻译。

**内容摘要**：OpenAI 以 public beta 推出 Agents API，把驱动 Codex 的 harness 和基础设施通过 API 提供给开发者；开发者一次调用指定任务、模型、工具和环境即可创建云 agent，可选择 OpenAI 托管 sandbox、自有基础设施或 Blaxel、Cloudflare、Daytona、DigitalOcean、E2B、Modal、Oracle、Runloop 和 Vercel 等沙盒合作伙伴。Harness 提供随模型发布版本化的能力，包括自动压缩上下文以支持长会话、tool search 与 programmatic tool calling，以及把复杂任务拆分给并行 subagents 的 multi-agent 支持。页面还列出客户反馈数字，如 Ciridae 评估分数从 0.71 升至 0.85 并实现 4 倍延迟降低、SafetyKit 单案成本下降 60%、Hypha 将失败的 agent 响应减少 86%。Agents API 基于开源 Codex harness，不收额外费用，只按 token 和使用工具计费。

**保留理由**：官方首次公开 Agents API 的产品说明，包含托管 harness、sandbox 部署选项、长会话与多智能体能力及 beta 收费方式，是 Codex 从桌面产品延伸为平台 API 的关键节点。

---

推出 Agents API

使用由 OpenAI 全托管的 Codex harness，构建和运行云端智能体（cloud agents）。

随着我们把 Codex 和 ChatGPT for Work 扩展到全球数百万人，我们学到了要让长时间运行的智能体在实践中可靠工作，需要具备什么。有用的智能体需要一个强大的 harness，它能管理上下文、高效使用工具并协调子智能体（subagents）。它们还需要能让其连续数天可靠运行的基础设施，以及可以在其中处理文件、运行代码并保存中间结果的环境。

今天，我们以公开测试版（public beta）推出 [Agents API](https://developers.openai.com/api/docs/guides/agents-api/overview)，通过一个简单、灵活的 API，把驱动 Codex 的同一套 harness 和基础设施提供给开发者。

[视频：推出 Agents API](https://vimeo.com/1225684862)

## 客户这样评价 Agents API

1 / 8

> 「使用 Agents API 后，我们的评估分数从 0.71 提升到 0.85。API 对子智能体的支持非常好，大大加快了我们的工作流。以前在我们旧的配置里观察和编排子智能体相当麻烦，而新的 API 让我们的延迟降低了 4 倍。我们花了很长时间试图在这方面做优化，而子智能体流程带来了巨大的开箱即用提升。」

Jack Weissenberger，Ciridae 首席技术官

> 「改造现实世界中的业务，意味着要把 AI 部署到各种形态的工作流中。Agents API 提供 harness；环境、上下文和用户体验仍由我们掌握。借助我们的 AI 平台 Nexus，我们现在可以在数小时内跨行业搭建智能体，从住宅服务到建筑设计。」

Rasmus Wissmann，Long Lake 首席技术官

> 「Agents API 让我们能够换一种思路来架构复杂的多步骤工作流。过去我们要编写提示词链并自己管理一组工具调用，但现在我们可以在代码中直接使用智能体，就像 Codex 在你的笔记本电脑上工作那样。它已经帮我们解决了几个原本需要自建定制智能体基础设施才能解决的问题。」

Cole Striler，WithCoverage 工程总监

> 「把我们的案例审查工作流迁移到 Agents API 之后，我们看到每个案例的成本降低了 60%，延迟更低，token 效率显著提升，同时保持了原有的表现。」

Bhavyansh Sabharwal，SafetyKit 技术团队成员

> 「在我们的测试中，最突出的是 Agents API 处理突发性工作负载时多么自然。我们可以把工作分发到数百个智能体，异步运行它们，之后再收集结果，而不必在峰值之间让基础设施闲置。」

Dmitry Khanukov，Dwelly 联合创始人兼首席技术官

> 「在金融服务中，赢得客户信任至关重要。OpenAI 的 Agents API 让我们能够构建更可靠的智能体，让客户有信心在生产环境中使用它们。通过把智能体 harness 与沙箱分开，我们把失败的智能体响应减少了 86%。」

Serhii Shchoholiev，Hypha 主管工程师

> 「Agents API 在一个真实、活跃的代码仓库中完成了实现、独立审查、修复以及真实浏览器验证。总体来看，这个智能体的工程水平非常强。」

Maks Operlejn，deepsense.ai 高级机器学习工程师

> 「在 Nash，我们部署了数千个长时间运行的 AI 智能体，在全球物流网络中管理数亿次配送。OpenAI 的 Agents API 为我们提供了所需的持久会话与编排层，供持续在生产环境中运行的智能体管理上下文、恢复和多步骤执行，而 Nash 提供将它们连接到物理世界的工具和执行环境。这让我们的智能体能够跨越可能持续数小时或数天的复杂工作流进行推理、行动、恢复和协作。这些智能体是生产基础设施，为我们的合作伙伴运行关键任务型物流运营。」

Aziz Alghunaim，Nash.ai 联合创始人兼首席技术官

## 通过一次 API 调用构建云端智能体

使用 Agents API，你只需一次 API 调用，指定任务、模型、工具和环境，就能创建一个可用于生产的智能体：

#### JavaScript

```
import OpenAI from "openai";

const client = new OpenAI();

const session = await client.beta.agents.sessions.create({
  agent: {
    model: "gpt-6-astra",
    tools: [
      {
        type: "mcp",
        server_label: "observability",
        transport: {
          type: "http",
          server_url: "https://observability.example.com/mcp",
        },
      },
    ],
    multi_agent: { enabled: true, max_concurrent_subagents: 3 },
  },
  vault_ids: ["vault_YOUR_VAULT_ID"],
  environment: {
    type: "openai_hosted",
    capability_directories: ["/workspace/capabilities/skills"],
  },
  input:
    "Investigate service-api’s elevated 5xx rate over the last 30 minutes. " +
    "Delegate deployment, error, and dependency analysis to subagents. " +
    "Save findings, evidence, and recommended mitigation in /workspace/outputs.",
});
```

OpenAI 托管并维护 harness。你可以选择智能体的计算环境：在 OpenAI 管理的沙箱（sandbox）中、在你自己的基础设施上，或者使用我们的沙箱合作伙伴之一。Agents API 为你在我们优化过的智能体 harness 和基础设施之上构建智能体提供了坚实基础，让你能够专注于让你的智能体与众不同的工具、知识和工作流。

![一个应用向 Agents API 发送任务并接收事件和输出。Agents API 运行托管的 Codex harness，向沙箱发送工具调用并接收工具结果。应用控制自托管计算。](images/img-01-113a64.webp)

Agents API 用驱动 Codex 的同一套 harness 和基础设施为你的智能体提供动力。

## 选择你的智能体环境

不同的工作负载需要不同的计算、存储和部署选项。Agents API 让你选择适合你的应用的沙箱。

我们正在[与生态系统提供商合作](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted#sandbox-providers)，包括 Blaxel、Cloudflare、Daytona、DigitalOcean、E2B、Modal、Oracle、Runloop 和 Vercel，为一系列需求提供一流的集成：

- 完全托管的环境，或部署在你自己的 VPC 内
- 特定的文件和密钥存储机制
- 不同的 CPU、GPU 和内存配置，以及匹配你公司工作流的性能、冷启动和成本特征。

![沙箱合作伙伴：Modal、Cloudflare、Daytona、Blaxel、Runloop、Vercel、Oracle、E2B 和 DigitalOcean。](images/img-02-c67c7f.webp)

Agents API 为流行的生态系统提供商提供一流的集成。

## OpenAI 托管的沙箱

对于希望快速上手并高效扩展的开发者，我们还推出了 [OpenAI 托管的沙箱](https://developers.openai.com/api/docs/guides/agents-api/environments/openai-hosted)。它利用了驱动 Codex 和 ChatGPT 的同一套沙箱基础设施。

OpenAI 配置并管理沙箱，为你的智能体提供安全且高性能的环境来运行代码、处理文件并生成产出物（artifacts）。这些沙箱可以灵活配置你的文件、软件包、skills 和插件，为智能体提供完成任务所需的一切。

## 基于不断演进的 Codex harness 构建

利用新的模型能力通常意味着改造你的 harness，从而占用了本可用于改进应用的宝贵时间。Agents API 随每次模型发布提供这些能力的版本化访问。我们与模型一起维护并持续改进 harness，帮助你的智能体在每次升级中获得更好的表现。例如，harness 最近的改进包括：

### 让智能体在长会话中持续工作

为了支持模型连续工作数小时，我们构建了上下文管理，帮助智能体在更长的会话中携带相关信息。当会话接近其上下文限制时，Agents API 会[自动压缩](https://developers.openai.com/api/docs/guides/compaction)较早的上下文，保留智能体继续工作所需的信息。开发者可以构建跨越多个上下文窗口的工作流，而无需实现自己的压缩逻辑。

### 帮助智能体高效使用更多工具

Agents API 帮助智能体找到合适的工具并高效使用它们。[工具搜索（Tool search）](https://developers.openai.com/api/docs/guides/tools-tool-search)会按需加载相关工具定义，帮助减少 token 用量和成本，同时保留模型的缓存。工具可用后，[程序化工具调用（programmatic tool calling）](https://developers.openai.com/api/docs/guides/tools-programmatic-tool-calling)让智能体能够并行运行调用、串联相关操作，并在代码中过滤或合并结果，使它们能够处理大量数据，同时只把相关结果带回上下文。Agents API 支持 MCP、自定义函数以及网络搜索等内置工具。

#### JSON

```
"agent": {
  "tools": [
    {
      "type": "mcp",
      "server_label": "openai_docs",
      "transport": {
        "type": "http",
        "server_url": "https://developers.openai.com/mcp"
      }
    },
  ]
}
```

### 让智能体用子智能体并行处理工作

借助[多智能体支持（multi-agent support）](https://developers.openai.com/api/docs/guides/agents-api/multi-agent)，Agents API 可以把复杂任务拆分成独立的部分，并委派给并行工作的子智能体。每个子智能体维护自己的上下文，帮助它专注于自己的任务，而主智能体协调它们的工作并汇总结果。这可以加快研究、分析和编程等受益于并行工作的任务，而无需你构建自己的编排逻辑。

#### JSON

```
"agent": {
  "model": "gpt-6-astra",
  "multi_agent": {
    "enabled": true,
    "max_concurrent_subagents": 3,
  }
}
```

## 开源基础

Agents API 由开源 Codex harness 驱动，让开发者可以了解协调模型调用、工具和上下文的核心逻辑。使用 Agents API 时，OpenAI 运营并维护该 harness，而开发者可以检查其[公开代码库](https://github.com/openai/codex)并从中学习。

## 开始构建

Agents API 今天面向所有开发者提供公开测试版。使用 Agents API 没有额外费用——你只需为智能体使用的 token 和工具付费，具体见我们的[定价页面](https://developers.openai.com/api/docs/pricing)。

浏览 [Agents API 概览](https://developers.openai.com/api/docs/guides/agents-api/overview)了解更多，或者按照[快速开始](https://developers.openai.com/api/docs/guides/agents-api/quickstart)上手，把 Codex 背后的 harness 带入你自己的智能体。

在公开测试期间，我们会根据你的反馈快速迭代，朝着正式可用（general availability）推进。请告诉我们哪些地方好用、你在哪里遇到阻碍，以及你在生产环境中构建和运行智能体需要什么。

## 作者

OpenAI
