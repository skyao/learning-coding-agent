---
title: "在自有算力上运行 Claude Code 会话"
linkTitle: "自托管环境"
date: 2026-08-06
originalTitle: "Run Claude Code sessions on your own compute"
sourceUrl: "https://claude.com/resources/articles/run-claude-code-sessions-on-your-own-compute"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [运行环境, 产品形态, 安全]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。已翻译。

**内容摘要**：自托管环境进入公开 beta，让 Claude Code 会话运行在自有基础设施上：从 web、移动端、桌面或 routine 发起的会话在内网中运行，可访问内部服务、数据库和仓库。仓库检出、构建产物、密钥和会话创建或修改的文件留在自有基础设施，但对话（提示词、回复、工具结果）会发送到 Anthropic 做推理，会话转录也由 Anthropic 存储。部署方式是运行一组 runner：长驻进程领取会话并为每个会话启动 Claude Code 进程，分固定数量和按需（由 orchestrator 按排队会话启停 runner）两种模式，每个会话在独立的 checkout 中运行。Anthropic 仍建议大多数企业使用托管方案；该功能面向 Team 和 Enterprise，默认关闭，不支持启用 ZDR 的组织；与 Remote Control 的区别是后者会话绑定在用户本机。

**保留理由**：描述云端会话执行层的自托管架构（runner、orchestrator、会话隔离）以及数据边界：代码和产物留在本地，对话内容仍发往 Anthropic。

---

在自有算力上运行 Claude Code 会话

自托管环境现已进入公开 beta，让你在自己的基础设施上运行 Claude Code 会话。从 web、移动端、桌面端或 routine 发起一个会话，它会在你的网络内运行，紧邻你的内部服务、工具链和安全管控措施，而不是运行在 Anthropic 托管的基础设施上。

对大多数企业，我们强烈推荐托管方案，它在运营上更简单，无需运行或维护任何基础设施。自托管环境适用于网络、工具或合规要求需要把 agent 执行留在自己控制的基础设施上的团队。如果你选择这条路，请规划好工程人员来负责搭建和持续维护。

### **为什么选择自托管**

我们在预览计划中看到，组织采用自托管环境主要有几个原因：

- **网络访问：**会话在你的网络内运行，可以访问内部服务、数据库和镜像仓库，而无需把它们暴露到公网
- **可定制：**在环境中预装编译器、SDK 和内部 CLI，让每个会话一开始就具备构建能力
- **合规：**源代码和构建产物留在你控制的基础设施上

![Faire](images/img-01-e83f09.svg)

> 「自托管环境让我们能把 Claude Code 集成到现有的开发工作流中，同时保持我们的安全和运营管控。这样的设置意味着 Claude 可以生成 PR、帮助修复 CI 问题、响应开发者工作流事件，算力还能按需扩展。Claude 理解我们的代码库，非常契合我们工程团队的构建方式。」

George Jacob，高级工程经理

### **数据留在你的基础设施上**

仓库检出、构建产物、密钥，以及会话创建或修改的任何文件，都留在你配置的基础设施上。

对话本身，包括提示词、回复和工具结果（其中可能包含 Claude 读取的代码），会发送到 Anthropic 进行推理；会话转录会被存储，以便从任何界面接续会话。

### **工作方式**

使用自托管环境时，你部署一组 [runner](https://code.claude.com/docs/en/self-hosted-environments#key-concepts)。这些长驻进程领取会话，并为每个[会话](https://code.claude.com/docs/en/self-hosted-environments#session-lifecycle)启动一个 Claude Code 进程。runner 有两种模式。

1. **固定数量：**你保持一定数量的 runner 在运行，会话在其中分配。
2. **按需：**orchestrator 监视排队中的会话，随会话到来启动 runner，并在任务完成后停止它们，使容量随需求变化。

一个 runner 可以服务多个会话，但每个会话在自己的 checkout 中运行，因此不同开发者和账号之间的工作保持隔离。来自所有受支持界面的会话都路由到同一个环境，所以你只需设置一次，团队无论从哪里发起会话都能使用。

**注意**：自托管环境不同于 [Remote Control](https://code.claude.com/docs/en/remote-control)，后者让开发者从手机或浏览器继续处理运行在自己机器上的会话。使用 Remote Control 的会话在该机器停止运行会话时结束，并且绑定到运行 `claude` 的用户；而自托管环境在你的平台团队运营的共享基础设施上运行会话，任何用户都可以使用。

### **开始使用**

自托管环境以公开 beta 形式提供给 Claude Team 和 Enterprise 计划的组织。它默认关闭，使用 ZDR 的组织不可用。

请规划由平台、开发者体验或开发者生产力团队负责搭建和持续运营，包括构建和维护 runner 镜像、更新 runner，以及在使用按需模式时运行 orchestrator。

更多信息[见文档](https://code.claude.com/docs/en/self-hosted-environments)。可通过 [GitHub](https://github.com/anthropics/claude-code/issues) 或你的 Anthropic 客户团队分享反馈。
