---
title: "打造更好的 Bugbot"
linkTitle: "打造更好的 Bugbot"
date: 2026-01-15
originalTitle: "Building a better Bugbot"
sourceUrl: "https://cursor.com/blog/building-bugbot"
author: "Jon Kaplan"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, Agent 循环, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Bugbot 是分析 PR 逻辑 bug、性能与安全问题的代码评审 agent；上线以来 40 次主要实验把 resolution rate 从 52% 提升到 70% 以上，每次运行平均标记 bug 数从 0.4 升到 0.7，每个 PR 解决的 bug 数从约 0.2 增至约 0.5。早期流程是 8 路并行、随机化 diff 顺序、合并相似 bug、多数投票、过滤类别、用校验模型去误报并对历史结果去重。文中定义以 PR 合并时由 AI 判断 bug 是否被修复的 resolution rate 指标，用线上 resolution rate 与离线 BugBench 基准做 hill-climbing。2025 年秋季转向全 agentic 架构，可调用工具、自主决定深挖位置，并把静态上下文改为按需动态获取；目前每月评审超过 200 万个 PR，Bugbot Autofix 已进入 Beta。

**保留理由**：给出 Bugbot 质量提升的量化曲线、8 路并行投票流程到 agentic 架构的演进，以及 resolution rate 指标与实验方法。

---

打造更好的 Bugbot

Jon Kaplan

随着编程智能体（coding agent）能力越来越强，我们发现自己花在评审上的时间越来越多。为了解决这个问题，我们构建了 [Bugbot](https://cursor.com/bugbot)，一个在进入生产环境之前分析拉取请求（pull request）中的逻辑 bug、性能问题和安全漏洞的代码评审 agent。到去年夏天，它运行得非常好，以至于我们决定将其[发布](https://cursor.com/blog/bugbot-out-of-beta)给用户。

构建 Bugbot 的过程始于定性评估，并逐渐演变为更系统的方法，使用自定义的 AI 驱动指标对质量进行爬山法（hill-climbing）优化。

自上线以来，我们运行了 40 次主要实验，将 Bugbot 的解决率（resolution rate）从 52% 提升到 70% 以上，同时将每次运行平均标记的 bug 数从 0.4 提高到 0.7。这意味着每个 PR 解决的 bug 数增加了一倍多，从大约 0.2 增至约 0.5。

![一张显示 Bugbot 在 11 个版本中改进的图表，绘制解决率与每次运行平均 bug 数的关系，性能向右上方移动](images/img-01-ff41dd.jpg)

我们在 2025 年 7 月发布了 Version 1，在 2026 年 1 月发布了 Version 11。较新版本捕获了更多 bug，而误报没有相应增加。

## 起步之初

当我们最初尝试构建代码评审 agent 时，模型的能力还不足以让评审有帮助。但随着基础模型改进，我们意识到有多种方法可以提高 bug 报告的质量。

我们试验了模型、流水线、过滤器和巧妙上下文管理策略的不同配置，并在此过程中不断在内部询问工程师的意见。如果某种配置似乎误报更少，我们就采用它。

我们早期发现的最有效的质量改进之一，是并行运行多个找 bug 的轮次，并用多数投票合并结果。每个轮次收到不同顺序的 diff，这会促使模型走向不同的推理路径。当多个轮次独立标记同一问题时，我们将其视为该 bug 真实存在的更强信号。

经过数周的内部定性迭代，我们最终确定了 Bugbot 的一个版本，它表现优于市场上其他代码评审工具，并给了我们发布的信心。它使用以下流程：

1. 使用随机化的 diff 顺序运行八个并行轮次
2. 将相似的 bug 合并到一个桶中
3. 多数投票，过滤掉仅在一个轮次中发现的 bug
4. 将每个桶合并为一段清晰的描述
5. 过滤掉不需要的类别（如编译器警告或文档错误）
6. 让结果通过验证器（validator）模型以捕获误报
7. 对照之前运行中已发布的 bug 去重

## 从原型到生产

为了让 Bugbot 在实践中可用，我们必须在核心评审逻辑之外投资一整套基础系统。这包括用 Rust 重建 Git 集成以让仓库访问快速可靠，并尽量减少获取的数据量，以及添加速率限制监控、请求批处理和基于代理的基础设施，以在 GitHub 的约束内运行。

随着采用率增长，团队还需要一种方式来编码代码库特定的不变量，例如不安全的迁移或内部 API 的错误使用。对此，我们添加了 [Bugbot 规则](https://cursor.com/docs/bugbot)来支持这些检查，而无需将它们硬编码到系统中。

这些部分共同让 Bugbot 实用且能适应真实代码库。但它们没有告诉我们质量是否真的在改进。没有衡量进展的指标，我们就无法定量评估 Bugbot 在实际环境中的表现，这也限制了它能走多远。

## 衡量真正重要的东西

为了解决这个问题，我们设计了一个称为解决率（resolution rate）的指标。它在 PR 合并时使用 AI 判断哪些 bug 实际上已被作者在最终代码中解决。开发这个指标时，我们在内部与 PR 作者逐一抽查每个示例，发现 LLM 几乎将所有示例都正确分类为已解决或未解决。

团队经常问我们如何评估 Bugbot 对他们产生的影响，因此我们在[仪表板](https://cursor.com/dashboard/bugbot)中突出展示这个指标。对于评估有效性的团队来说，它比轶事反馈或评论上的表情反应清晰得多。解决率直接回答了 Bugbot 是否在发现工程师会修复的真实问题。

![显示随时间变化的已评审 PR、已解决问题、用户和节省小时数等指标的 Bugbot 仪表板](images/img-02-7fe946.png)

显示团队解决率随时间变化及其他关键指标的 Bugbot 仪表板。

## 爬山法

定义解决率改变了我们构建 Bugbot 的方式。第一次，我们可以基于真实信号而不是仅仅凭感觉进行爬山式优化。我们开始在线上使用实际解决率评估更改，在离线使用 BugBench（一个由人工标注 bug 的真实代码 diff 精选基准）进行评估。

我们在模型、提示词、迭代次数、验证器、上下文管理、类别过滤和智能体化设计方面运行了数十次实验。令人惊讶的是，许多更改使我们的指标退步。事实证明，我们早期定性分析中的许多最初判断是正确的。

## 智能体化架构

今年秋天，当我们将 Bugbot 切换为完全智能体化（agentic）设计时，我们看到了最大的收益。agent 可以对 diff 进行推理、调用工具，并决定在哪里深入挖掘，而不是遵循固定的轮次序列。

智能体循环迫使我们重新思考提示词。在早期版本的 Bugbot 中，我们需要约束模型以尽量减少误报。但采用智能体方法后，我们遇到了相反的问题：它过于谨慎。我们转向激进的提示词，鼓励 agent 调查每个可疑模式，并在标记潜在问题时宁可多标。

此外，智能体架构打开了更丰富的实验空间。我们能够将更多信息从静态上下文转移到[动态上下文](https://cursor.com/blog/dynamic-context-discovery)，改变模型预先接收的上下文量并观察它如何适应。模型在运行时总是能拉取它需要的额外上下文，而无需事先提供一切。

同样的设置让我们可以直接在工具集本身上迭代。由于模型的行为受其可调用工具塑造，工具设计或可用性的微小变化也会对结果产生巨大影响。经过多轮迭代，我们调整并改进了该界面，直到模型的行为始终符合我们的预期。

## 下一步

如今，Bugbot 每月为 Rippling、Discord、Samsara、Airtable 和 Sierra AI 等客户评审超过 200 万个 PR。我们也在 Cursor 的所有内部代码上运行 Bugbot。

展望未来，我们预计新模型会定期出现，具有不同的优势和劣势，既来自其他提供商，也来自我们自己的训练工作。持续进步需要找到模型、harness 设计和评审结构的正确组合。今天的 Bugbot 比发布时的 Bugbot 好上数倍。几个月后，我们预计它会再次显著提升。

我们已经在朝着那个未来构建。我们刚刚推出 Beta 版的 [Bugbot Autofix](https://cursor.com/docs/bugbot#autofix)，它会自动生成一个 [Cloud Agent](https://cursor.com/docs/cloud-agent)来修复 PR 评审中发现的 bug。接下来的主要能力包括让 Bugbot 运行代码以验证自己的 bug 报告，以及在遇到复杂问题时启用深度研究。我们还在试验一个常驻版本，它会持续扫描你的代码库，而不是等待拉取请求。

到目前为止我们取得了巨大进步，这离不开一些关键队友的贡献，包括 Lee Danilek、Vincent Marti、Rohan Varma、Yuri Volkov、Jack Pertschuk、Michiel De Jong、Federico Cassano、Ravi Rahman 和 Josh Ma。我们共同的目标仍然是帮助你的团队在 AI 开发工作流扩展时保持代码质量。

[阅读文档](https://cursor.com/docs/bugbot)或[立即试用 Bugbot](https://cursor.com/bugbot)。
