---
title: "解除 harness 的束缚：前沿模型不再需要的反模式"
linkTitle: "解除 harness 束缚"
date: 2026-12-08
originalTitle: "Unhobbling agent harnesses"
sourceUrl: "https://claude.dev/blog/unhobbling-agent-harnesses/"
author: "Lance Martin"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 上下文工程]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本；图片下载到 images/。原文存为 original.md。

**内容摘要**：文章列出一组让前沿模型变慢、变贵的 harness 反模式：为旧模型补缺陷而加的验证仪式、逐次工具调用评审、推理脚手架、固定流程、窄工具、强制子 agent 委派、过小的 token 预算和强调语。作者用同一套 support-desk benchmark 逐项量化：让 Opus 5.5 在退款或升级后复查订单使每张工单成本上升约 23%，逐次工具调用评审上升约 89% 而无准确率收益，强制委派给专家 subagent 上升约 55%，「每张工单格外小心」上升约 11%。给 12 张工单 6,000 token 预算并显示倒计时，最后五张的解决率只有 41%，40,000 token 预算下为 100%。文章提到 Claude Code 在 Opus 5、Fable 5 上删掉超过 80% 的系统提示而无编码评测损失，并给出 `prompt-audit`、`harness-audit` 两个审计命令；植入 8 个反模式后逐个审计，每张工单成本平均降约 23%、准确率升约 0.8 个百分点。

**保留理由**：从「删结构」方向给出每类反模式的单变量成本实测和可直接运行的审计命令，与已收的 harness 设计文章（加结构一侧）互为反面证据。

---

解除 agent harness 的束缚

要避免的常见反模式。

Agent harness 需要在*添加结构*与*不挡 Claude 的路*之间取得平衡。

harness 工程通常涉及*添加结构*，例如规定性的指令，以修补模型局限或修复观察到的智能体失败。但随着 Claude 能力越来越强，重要的是通过移除不再有用的结构来*不挡 Claude 的路*（图 1）。

本文指出若干让前沿模型束手束脚的 harness 反模式。我们还分享了两条命令——[harness-audit 和 prompt-audit](https://claude.dev/blog/unhobbling-agent-harnesses/#applying-this-guidance)，位于 [claude-api skill](https://github.com/anthropics/skills/tree/main/skills/claude-api) 中——帮助你发现并修复它们。

[视频：harness 结构的「刚刚好」区域因模型而异。](https://claude.dev/media/ed673d996eff9552dbc1d0c6153c8fd47d3117c597fa7895be4d9cc88924e1a7.mp4) — 一张性能随 harness 结构变化的概念图。较新模型的曲线峰值更高，且出现在结构更少的位置；因此对较早模型而言刚刚好的 harness，现在对较新模型造成了过度约束。

## 修补 Claude 已不再有的缺口

Claude 在检查自己的工作和处理长周期任务方面已经变得更好，这让昨天的最佳实践变成了今天的反模式。下面这些修补现在往往只增加成本，而不带来任何性能收益。

### 验证仪式

较早的 Claude 模型[会不检查就宣布工作完成](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)。为了解决这个问题，harness 以规定性指令的形式添加了结构，例如「复查你的工作」。

从 Opus 5 发布开始，更先进的模型会在没有被要求的情况下检查自己的工作。我们现在在文档中建议[移除这类验证仪式指令](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#task-scope-and-over-verification)。

为了展示负面影响，我们在一个简化的客服台基准测试上使用了一种验证仪式。当我们注入一种仪式，告诉 Claude Opus 5.5 在任何退款或升级后都重新查询一次订单时，我们看到成本上升了约 23%，原因是进行了不必要的查询，而性能没有任何提升（图 2）。

![一个智能体循环，提示词中的复查一行导致重复查询订单。柱状图显示每张工单成本上升 23%，从没有该仪式时的 1.59¢ 升至有该仪式时的 1.95¢。](images/img-01-309974.png)

*在一个客服台基准测试上，一种告诉智能体在任何退款或升级后再次查询订单的验证仪式，使全部 44 张工单的平均每张成本上升了约 23%。*

### 冗余的评审步骤

较早的 Claude 模型在长周期任务上可靠性较低。这可以通过添加结构的 harness 来缓解，例如提示 Claude 评审*中间*动作或工作阶段，以引导它的下一步决策。例如，用 Claude Opus 4.5 构建游戏制作器时，[我们添加了一个评估器智能体](https://www.anthropic.com/engineering/harness-design-long-running-apps)，在每个构建阶段之后测试应用。

使用 Claude Opus 4.6 时，我们把这个评估器从中间构建阶段移到了对最终应用的一次工作完成检查。现在你可以使用 harness 功能，例如 Claude Code 中的 [`/goal`](https://code.claude.com/docs/en/goal) 和 Claude Managed Agents（beta）中的[动态工作流](https://platform.claude.com/docs/en/managed-agents/workflow-runs)，来进行那些最终完成检查。

在我们的客服台基准测试上，一个检查每次工具调用的评审者让每张工单成本上升约 89%，而且没有提高准确率（图 3）。

![一个智能体循环，评审者模型在调用到达工具之前检查每次工具调用。柱状图显示每张工单成本上升 89%，从没有评审者时的 1.81¢ 升至有评审者时的 3.42¢。](images/img-02-5491f7.png)

*在我们的客服台基准测试上，一个检查每次工具调用的评审者模型让每张工单的平均成本相比基线 harness 上升了约 89%。*

### 推理脚手架

在内置思考功能之前，Claude 只能在其可见输出中进行推理。harness 添加了结构，告诉 Claude 大声思考或在特定的 `<brainstorm>` 标签中头脑风暴。后来，harness 还可以使用专门的[「思考」工具](https://www.anthropic.com/engineering/claude-think-tool)，在工具调用之间启用思考。

从 Claude 4 系列模型开始，[交错思考（interleaved thinking）](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)让 Claude 能够在工具调用之间原生推理，专用的思考工具在大多数情况下变得不再必要。到了 [Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5)，要求 Claude 写出其推理过程的指令甚至可能导致请求被拒绝。

## 告诉 Claude 如何解决问题

结构可以规定 Claude 如何解决问题，但现在 Claude 往往能自行找到更好的解决方案（图 4）。

[视频：harness 可以通过指定解决某个问题的特定方式来约束 Claude](https://claude.dev/media/be194e02c6999b9f745be927c743ef70c5516f51234b81de6518c56cbce82017.mp4) — 一个智能体循环，工具调用上有一个「固定步骤」框。旁边，一条五步的长路线和 Claude 较短的两步路径都从起点通向完成。

### 固定流程指导

较早的 Claude 模型经常需要关于如何完成任务的指导。harness 在代码中添加这种结构，例如带有固定步骤顺序的[工作流](https://www.anthropic.com/research/building-effective-agents)，或将其作为规则。在我们的游戏制作器中，Claude Opus 4.5 需要[把长构建拆分为冲刺（sprint）](https://www.anthropic.com/engineering/harness-design-long-running-apps)才能保持连贯，而 Claude Code 曾使用规则来防止删除文件之类的错误。

对于 Claude Opus 5 和 Claude Fable 5 这类模型，Claude Code 删除了[超过 80% 的系统提示](https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/)，其中包括许多固定规则，而在编码评测上没有可测量的损失。这一改动把判断从提示词交给了 Claude。

例如，旧版 Claude Code 系统提示告诉 Claude 默认避免写注释。这条规则是预先决定的，因此对于一个带有详细 docstring 的代码库来说可能是不对的。取而代之的提示告诉 Claude 匹配周围代码的「注释密度、命名和惯用法」，让 Claude 根据代码库上下文来决定。

我们对[费马大定理](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)（FLT）的形式化工作也显示了类似的转变。在我们的[第一次形式化](https://www.anthropic.com/research/formalizing-fermats-last-theorem)中，智能体在几次早期尝试中都丢失了项目进展。我们通过切换到 Prove2Me 来添加结构，这是一个组织智能体如何拆分和跟踪工作的平台。随后一个大致相当于 Claude Fable 5.1 的内部研究模型完成了证明。在[后来的一次运行](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)中，我们用 git 和 SQL 数据库等通用工具取代了 Prove2Me。一个早期版本的 Fable 5.2 选择了如何协调团队（图 5）。从先前证明的部分内容出发，团队完成得更快，使用的输出 token 只有三分之一。

[视频：在 FLT 形式化中，我们给了 Claude 一个数据库，但没有告诉 Claude 如何使用它。主智能体建立了表格，由 1,000 个智能体组成的团队向其中写入（红色）并从中读取（绿色）。](https://claude.dev/media/996a30494cb2f3ede1c24e67fe2c93f6e9129a71e844fe732131edd6a2acaf38.mp4) — 一次 30 小时运行的动画。数据库一开始是空的。主智能体建立名为 announce、assign、notes、subtasks 和 landed 的表格，随后还有其他表格出现。一支 1,000 个智能体的团队向这些表格写入（显示为从团队向下延伸到每个表格的红线），并从表格读取（显示为从每个表格向下延伸到同一团队成员的绿线）。到第 30 小时，计数为 36,612 次写入和 311,734 次读取。Notes 是最繁忙的表格，有 20,625 次写入和 177,177 次读取。

### 窄工具

工具通过决定 Claude 可以采取哪些动作，塑造了它解决问题的方式。窄工具可以通过让特定动作易于找到和使用，帮助能力较弱的模型。例如，消息工具为智能体提供了清晰的沟通方式。

但随着 Claude 能力增强，窄工具可能成为上限，因为它的作者预先决定了它能做什么。能力更强的模型可以更好地利用通用工具，通用工具通常把 Claude 熟悉理解的简单接口与广泛的用途结合起来。

在我们的 [FLT](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) 工作中，我们给智能体一个共享 SQL 数据库，而不是消息工具。Claude 为公告、任务分配、笔记、子任务和已完成工作创建了数据库表格（图 5）。

### 校准不当的子智能体

harness 还可以通过划分工作来塑造 Claude 解决问题的方式。对于较早的模型，harness 有时会添加结构，把上下文拆分到预先定义的子智能体角色中，并强制执行子智能体委派决定。

Claude 在上下文管理方面已经变得更好，并且[无需被要求就会委派给子智能体](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#subagent-orchestration)。在若干企业部署中，我们[发现](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)一个使用 skills 管理上下文的单一智能体，往往优于预先定义的专业子智能体团队。

在我们的客服台基准测试上，要求 Claude 把事实调查交给专家（而不是仅仅提供一个专家），让每张工单成本上升约 55%。专家执行了自己的查询，而 Claude 往往仍然查询同一个订单（图 6）。

![一个智能体循环，提示词中的必须委派一行把工作发送给一个执行自己查询的专家智能体，同时 Claude 自己的查询仍在继续。柱状图显示每张工单成本上升 55%，从没有强制委派时的 1.63¢ 升至有强制委派时的 2.52¢。](images/img-03-3e80f0.png)

*在我们的客服台基准测试上，强制把事实调查委派给专家，相比提供专家但不强制要求的同一 harness，使平均每张工单成本上升约 55%。*

## 隐藏或扭曲资源信号

为了决定如何解决问题，Claude 往往受益于知道自己有多少时间、能花多少，以及应该多努力。harness 可能会隐藏或扭曲这些信号（图 7）。

[视频：Claude 无法围绕看不见的限制进行规划，而限制太小会让工作提前停止](https://claude.dev/media/9dba267cb8c0784bcc275a54cac28d852db79741caf18053a2f1eaf6b43e43b1.mp4) — 从 Claude 到完成的三条路径。隐藏的限制会中断工作，可见但太小的限制会让 Claude 过早收尾，而根据工作量设定大小的可见限制则让它完成工作。

### 过小的 token 预算

harness 可以添加限制 Claude 工作输出的结构，例如固定的 token 预算。token 使用量因模型而异，为某一模型设定的预算对另一个模型可能太小。

例如，思考功能会增加[每次请求的输出 token](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide)，它在 Claude Opus 4.8 和更早的 Opus 模型中默认关闭。到了 Opus 5.5，它始终开启。

当预算对任务来说太小时，Claude 可能在完成工作之前就停下来。在我们的客服台基准测试中，我们给 Claude 一个 6,000 token 的预算来处理一个由 12 张工单组成的班次，并向它显示倒计时。

没有任何东西强制执行该限制，但随着倒计时变低，Claude 停下来并写下了无人接收的交接备注。在每个班次的最后五张工单中，它只解决了 41%，而 40,000 token 预算下为 100%（图 8）。

![一个智能体循环，6,000 token 的倒计时随工具结果一起到达，Claude 写下无人接收的交接备注。柱状图显示班次后期解决的工单下降 59 个百分点，从 40,000 token 预算下的 100% 降至 6,000 token 预算下的 41%。](images/img-04-4fad98.png)

*在我们简化的客服台基准测试上，为 12 张工单的班次设置 6,000 token 预算，90 张班次后期工单中有 37 张得到解决（41%），而在同样从 40,000 token 开始倒计时的情况下为 90/90。班次后期指最后五张工单，涵盖 18 个班次。*

### 没有时间感

harness 可以添加限制 Claude 工作时长的结构，例如超时。如果没有一个显示已用时间与该限制对照的时钟，Claude 可能误判自己已经工作了多久。它可能开始一项在超时前无法完成的工作，或者在还有时间检查工作时停下来。

当 harness 向 Opus 5.5 显示经过时间时，它[对经过时间高度敏感](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5#time-signals-for-multi-agent-harnesses)。这对于管理子智能体很有用，因为 Claude 必须决定如何使用分配给它的时间。有了时间预算，Claude 可以调整工作节奏，并让更多子智能体并行工作以更快完成。

### 强调语

较早的模型对指令响应较弱。harness 添加结构来激发 Claude 的努力，包括 IMPORTANT、MUST 或 CRITICAL 之类的指令强调语。

Claude 后来对系统提示变得[更加敏感](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#tool-usage)，你可以使用[努力程度参数（effort）](https://platform.claude.com/docs/en/build-with-claude/effort)来控制它做多少工作。强调语现在成了一种次要的、未经校准的努力信号。在我们的客服台基准测试中，「每张工单都格外小心」会在退款工单上增加对客户退款历史的检查，使成本上升约 11%（图 9）。

![一个智能体循环，提示词中的格外小心一行增加了退款历史检查。柱状图显示每张工单成本上升 11%，从没有强调语时的 1.59¢ 升至有强调语时的 1.77¢。](images/img-05-81111c.png)

*在我们的客服台基准测试上，一条告诉智能体对每张工单都格外小心的强调语，使平均每张工单成本上升 11%。*

## 添加与移除结构

### 总体指导

以下是我们目前关于如何解决和避免这些反模式的指导。

**验证**

- 针对明确的完成标准，对已完成工作[运行检查](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)。
- 把具体的验证失败送回给 Claude，并限制重试次数。
- 避免冗余的验证指令或中间质量评审步骤。

**努力程度**

- 用[努力程度（effort）](https://platform.claude.com/docs/en/build-with-claude/effort)控制 Claude 工作的努力程度。
- 避免强调语（IMPORTANT、MUST、CRITICAL）和脚本化推理。
- 如果工作看起来浮于表面，先尝试提高努力程度，而不是添加指令。

**流程指导**

- 给 Claude 目标、[目标背后的原因](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#add-context-to-improve-performance)和完成标准。
- 除非步骤的顺序或完整性很重要，否则避免规定步骤。
- 移除过时的规则。
- 对于保留的规则，说明何时适用以及为什么。

**工具设计**

- 给 Claude 提供接口简单的通用工具（例如 shell 或 SQL）。
- 避免重叠的单一用途工具。
- 保留那些强制执行边界或测试表明确有用的窄工具。

**多智能体**

- 告诉 Claude [什么时候子智能体委派是值得的](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5#controlling-subagent-spawning)。
- 避免强制委派。
- 让 Claude [根据各部分所需的上下文划分工作](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)。
- 避免固定的子智能体角色（例如与你组织结构图对应的角色）。

**资源信号与持续性**

- 向 Claude 显示它应当围绕其规划的真实时间和 token 限制。
- 说明是快速完成还是使用可用资源。
- 如果 Claude [提前停止](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)，指出应避免的停止类型，但保留必需的批准。
- 避免对任务来说太小的资源限制，但保留硬限制作为后备保护。

### 应用这些指导

我们还将这些指导收录在一个可在 Claude Code 中运行的 [skill](https://github.com/anthropics/skills/tree/main/skills/claude-api) 中。要审计你的 Claude Code 指令（例如 `CLAUDE.md` 和 skills），请在终端更新，然后在一个会话中运行：

```text
$ claude update
$ claude
> /doctor prompt-audit
```

对于基于 [Claude Platform](https://platform.claude.com/) 构建的自定义 harness，请在智能体的工作目录中运行以下命令，检查提示词、工具描述或 skills：

```text
$ claude update
$ claude
> /claude-api prompt-audit
```

你也可以检查 harness 代码本身是否存在反模式：

```text
> /claude-api harness-audit
```

我们在客服台基准测试中每次植入一个反模式，共植入八个，并对每一个运行匹配的审计。平均而言，审计命令让每张工单成本降低约 23%（图 10）。这些模式是我们自己植入的，因此请将其视为示例性的结果。

![两张柱状图。每张工单成本在带反模式时为 2.23 美分，审计后为 1.72 美分，下降 23%。准确率在带反模式时为 99.1%，审计后为 99.9%，上升 0.8 个百分点。](images/img-06-c271a3.png)

*在我们的客服台基准测试上，审计让每张工单成本降低约 23%，准确率上升约 0.8 个百分点。每根柱平均包含五个提示词模式和三个 harness 模式，每个都单独注入并测量。*

我们发现这些指南总体上有用，但它们可能不适用于每个 harness。要衡量对你自己的 harness 的影响，请在应用审计建议的改动前后运行 eval，并比较分数和成本。要发现超出本指南范围的 harness 问题，让 Claude 告诉你。

在无人值守运行中，给 Claude 一个工具来报告其任务或环境的问题，例如缺少文件、凭据无法工作，或工具失败却没有报错。这些报告可以揭示你可能原本会错过的 harness 问题。`/claude-api harness-audit` 建议为没有该工具的无人值守 harness 添加这个工具。如果你的项目保留这些报告，审计会将它们用作证据。

随着时间推移，这套指导以及 harness 结构的「刚刚好」区域会随着 Claude 能力增强而变化。这些命令会更新以反映我们当前的最佳指导，因此你可以继续使用这些命令来根据 Claude 的能力校准你的提示词和 harness。
