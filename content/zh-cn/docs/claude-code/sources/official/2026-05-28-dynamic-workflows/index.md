---
title: "Claude Code 中的动态工作流介绍"
linkTitle: "动态工作流"
date: 2026-05-28
originalTitle: "Introducing dynamic workflows in Claude Code"
sourceUrl: "https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [多智能体, 功能更新, Agent 循环, 开放与价格]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。已翻译。

**内容摘要**：动态工作流让 Claude 动态编写编排脚本，在单个会话中运行数十到数百个并行 subagent，并在结果交给用户前先检查。工作流启动时 Claude 根据提示词拆分子任务并分发给并行 subagent，不同 agent 从独立角度求解，另有 agent 尝试反驳，反复迭代直到答案收敛；进度持续保存，中断后可从断点继续，协调发生在对话之外。文中示例：Jarred Sumner 用它把 Bun 从 Zig 移植到 Rust，99.8% 的现有测试通过，约 75 万行 Rust，从首次提交到合并 11 天。可用 ultracode 设置（把 effort 设为 xhigh）或直接要求创建 workflow 来启动；比普通会话消耗显著更多用量，首次触发时需确认，管理员可通过托管设置禁用。现已正式可用，Max、Ultra、Team、Enterprise 默认开启，Pro 在 /config 中启用。

**保留理由**：说明大规模并行 subagent 编排的机制（动态规划、独立求解、对抗验证、进度持久化）与用量、权限控制，并有 Bun 重写这一规模化案例。

---

Claude Code 中的动态工作流介绍

**更新：** 动态工作流现已正式可用。

今天，我们在 [Claude Code](https://claude.com/product/claude-code) 中推出动态工作流（dynamic workflows），帮助 Claude 端到端地承担最具挑战性的任务。你通常要按季度规划的工作，现在几天就能完成。Claude 会动态编写编排脚本，在单个会话中运行数十到数百个[并行 subagent](https://claude.com/resources/articles/subagents-in-claude-code)，并在任何内容交付给你之前先检查自己的工作。

有些问题对单个智能体的一轮处理来说太大了，在复杂的历史代码库中尤其如此：在整个服务中搜寻缺陷、[触及数百个文件的迁移](https://claude.com/resources/articles/ai-code-migration)、一个你想在投入之前从各个角度压力测试的方案。动态工作流可以端到端处理所有这些。

![](images/img-01-ba31bd.png)

动态工作流已在 Claude Code CLI、[桌面应用](https://claude.com/resources/articles/claude-code-desktop-redesign)和 VS Code 扩展中正式可用，面向 Pro、Max、Ultra、Team 和 Enterprise 套餐，同时也可在 Claude API、Amazon Bedrock、Vertex AI 和 Microsoft Foundry 上使用。

注意：动态工作流消耗的 token 可能远多于典型的 Claude Code 会话，因此我们建议先从一个范围明确的任务开始，感受一下在你的工作中用量如何。

为获得最佳体验，使用动态工作流时请开启[自动模式（auto mode）](https://claude.com/resources/articles/auto-mode)。之后，你有两种方式启动工作流：

1. 直接让 Claude 创建动态工作流（例如「Create a workflow」，译注：意为「创建一个工作流」），或
2. 打开一个名为 `ultracode` 的 Claude Code 专属新设置。它可以通过 effort 菜单访问，会把 effort 级别设为 xhigh，同时让 Claude 自动决定何时使用工作流来处理你的任务。

## **动态工作流实战**

Anthropic 内部的早期访问用户和团队一直在各种用例中使用动态工作流，包括：

- **全代码库的缺陷搜寻、性能剖析器引导的优化审计和安全审计：** Claude 并行搜索一个服务或仓库，然后对每个发现运行独立验证，让报告只呈现真实问题。同样的形态也适用于加固排查：整个代码库中的认证检查、输入校验和不安全模式。
- **大型迁移与现代化工作：** Claude 可以端到端处理框架替换、API 弃用、跨越数千种语言的文件移植。**‍**
- **需要复核两次的关键工作：** 当错误答案的代价很高时，工作流让 Claude 对问题做多次独立尝试，并有对抗性智能体在结果送到你面前之前设法打破它。

![Klarna](images/img-02-758f6f.svg)

> 「动态工作流在大型代码库的发现与评审任务中尤其有价值。我们用它识别死代码、发现传统静态分析遗漏的清理机会，取得了很好的效果，帮助我们的工程师更快地推进维护和重构工作。」

Alessio Vallero，高级工程经理

![CyberAgent](images/img-03-287533.svg)

> 「动态工作流填补了派出单个 subagent 与组建完整智能体团队之间的空白。从计划到实现的推进非常顺畅，因此我们可以信任更长时间的运行，同时不失去可见性。」

Ken Takao，首席系统工程师

### **用动态工作流重写 Bun**

动态工作流在大规模上能释放什么，最近 Bun 的重写就是一个例子。Jarred Sumner 用动态工作流把 Bun 从 Zig 移植到 Rust，现有测试套件 99.8% 通过，约 750,000 行 Rust，从首次提交到合并历时 11 天。其中一个工作流为 Zig 代码库中每个结构体字段映射了正确的 Rust 生命周期。下一个工作流把每个 .rs 文件写成对应 .zig 文件行为完全一致的移植版本，数百个智能体并行工作，每个文件配两名评审者。随后一个修复循环驱动构建和测试套件，直到两者都干净通过。移植落地后，一个通宵运行的工作流处理了不必要的数据拷贝，并为每一处开了 PR 供最终评审。虽然尚未进入生产，所有这些都由动态工作流完成。Jarred 之后会就此写更多内容。

## **它如何工作**

工作流启动时，Claude 根据你的提示词动态规划，把它拆成子任务，并把工作分发给并行运行的 subagent。结果在被汇总之前会经过检查，你最后得到的是一个统一的答复。不同智能体从独立角度处理问题，另一些智能体试图反驳它们的发现，这次运行会持续迭代，直到答案收敛——工作流正是以此得到单轮处理无法达到的结果。

动态工作流是为可延续数小时乃至数天的并行、长时间运行工作而构建的，承担此前需要数周的最复杂工程工作。运行过程中进度会被保存，因此被中断的任务会从中断处继续，而不是从头开始。由于协调发生在对话之外，无论任务变得多大，计划都能保持在正轨上。

需要指出的是，动态工作流消耗的用量明显多于典型的 Claude Code 会话。工作流第一次触发时，Claude Code 会显示即将运行什么，并请你确认。组织管理员也可以选择通过托管设置禁用工作流。

## **开始使用**

对 Max、Ultra、Team 和 Enterprise 套餐，以及通过 API 使用 Claude Code 时，动态工作流默认开启。Pro 套餐用户可以在 `/config` 中启用。让 Claude 创建一个工作流，或打开 Claude Code 专属设置 `ultracode` 即可开始。管理员可以在[设置](https://code.claude.com/docs/en/settings)中管理可用性。

阅读[文档](https://code.claude.com/docs/en/workflows)了解更多。
