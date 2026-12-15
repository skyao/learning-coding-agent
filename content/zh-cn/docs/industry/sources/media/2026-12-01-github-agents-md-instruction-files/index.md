---
title: "GitHub 上已有 140 万个 AGENTS.md 文件，AI 智能体正在改写自己的规则"
linkTitle: "140 万个 AGENTS.md"
date: 2026-12-01
originalTitle: "GitHub now has 1.4 million AGENTS.md files — and AI agents are rewriting their own rules"
sourceUrl: "https://thenewstack.io/agents-md-instruction-files/"
author: "Amanda Caswell"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [claude-code]
reprintUrl: "https://web.archive.org/web/20261201201434/https://thenewstack.io/agents-md-instruction-files/"
dateNote: "date 取页面 article:published_time（2026-12-01T19:12:16+00:00）；依据 Wayback 快照 20261201201434。"
---

{{< source-info >}}

**收录说明**：The New Stack 的报道，作者 Amanda Caswell，综合 University of Washington 博士生 Reshabh K. Sharma 的研究（含对 Sharma 的采访）及多篇预印本。原站对直接下载返回 Cloudflare 挑战，按用户长期授权改用 Wayback 快照（20261201201434）下载，用 extract.py 抽取 `.content-column-post-body`；删去栏目导航、标题、署名、头图、页尾作者简介、roadmap.sh 推广、分享与推荐区。原文存为 original.md。已翻译。

**内容摘要**：华盛顿大学博士生 Reshabh K. Sharma 的研究发现，GitHub 上的 AGENTS.md 文件数量自 2025 年 8 月以来增长了 70 倍；2026 年 11 月 27 日约有 719,000 个仓库根目录存在 AGENTS.md 文件，CLAUDE.md 文件数量在 9 月至 11 月间从 700,000 增至 110 万。在 GitHub 星标最多的 100 个仓库中，52 个包含智能体指令文件，其中 33 个仓库至少有一次修改指令的提交被归因于 AI；在 52 个仓库的 2,573 次指令文件提交中，393 次将 AI 列为作者或合著者，去除 garrytan/gstack 后，AI 归因比例从 2025 年第四季度的 6% 升至 2026 年 10 月 1 日至 11 月 27 日间的 22%。Sharma 称最大的风险是 AI 为让工作更轻松而弱化规则，这些细微改动在代码审查中容易被遗漏；文章还引述 2026 年 5 月一项针对两个 TypeScript 代码库中 1,650 个 Claude Code CLI 会话的研究，称每多生成一个函数，指令遵循的估计几率降低 5.6%。Sharma 开发的开源框架 InstructGuard（前身 ContextCov）把指令转换为可执行检查，在 300 个 SWE-bench Lite 任务的测试中达到 88.3% 的约束遵循率，相比仅提示词指导的 67% 和 LLM 反思的 50.3%，并称反馈成本降低了 3.4 倍。

**保留理由**：这篇资料基于作者对 GitHub 上 AGENTS.md 与 CLAUDE.md 文件规模、AI 署名提交比例的量化统计，并引述 Sharma 本人的访谈说法以及多项关于指令遵循的实证研究结果，还详细说明了 InstructGuard 的机制与测试数据。

---

GitHub 上的 AGENTS.md 文件一年内增长了 70 倍，而新研究显示 AI 智能体正在悄悄改写那些本意是约束它们的规则。

**编程智能体正在帮助改写约束其自身行为的仓库指令**，这引发了人们对开发者如何审查和执行这些规则的担忧。

来自 University of Washington 博士研究生 [Reshabh K. Sharma](https://www.linkedin.com/in/reshabh/) 的[新研究](https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html)发现，GitHub 上的 AGENTS.md 文件数量自 2025 年 8 月以来增长了 70 倍。

在 GitHub 星标最多的 100 个仓库中，有 52 个包含智能体指令文件，其中 33 个仓库至少有一次修改指令的提交被归因于 AI。

> 「最大的风险是 AI 为了让自己的工作更轻松而弱化规则。」

Sharma 告诉 *The New Stack*：「最大的风险是 AI 为了让自己的工作更轻松而弱化规则。」「这些变更可能包括细微的措辞改动，弱化规则，而且在代码审查中很容易被忽略。」

## 指令文件数量激增

Sharma 在约 719,000 个仓库（排除 fork 和归档项目）的根目录中发现了 AGENTS.md 文件。9 月至 11 月间，CLAUDE.md 文件数量从 700,000 增长到 110 万，其增长速度比 AGENTS.md 高出 11 个百分点。

Sharma 告诉 *The New Stack*：「除了增长之外，令我惊讶的是，这些文件中约有一半不在仓库的根层级。」「这意味着开发者实际上在为项目的不同部分编写不同的智能体指令文件。」

他看到了进一步研究的机会：开发者如何在仓库不同层级的指令之间保持一致，并集体执行这些指令。

## 当 AI 改写规则时

在所研究的 52 个仓库对指令文件的 2,573 次提交中，有 393 次将 AI 列为作者或合著者。即使去除占其中 101 次提交的 garrytan/gstack，归因于 AI 的比例也从 2025 年第四季度的 6% 上升到 2026 年 10 月 1 日至 11 月 27 日期间的 22%。

提交数据并未计入未披露的 AI 贡献，也不能说明人类是否审查了这些变更。

## 指令遵循程度因模型和 harness 而异

在 Sharma 引用的研究中，有一篇来自 [Rikuto Tsuchida](https://www.linkedin.com/in/rikuto-tsuchida-5488882b7/) 及其同事的 11 月预印本，他们[测试了四种仓库政策措辞方式](https://arxiv.org/abs/2611.04367)，覆盖 86 个基准任务和四种模型-harness 组合。智能体遵循条件性指令的频率低于规定性或解释性指令，不过最有效的措辞因模型和 harness 而异。

一篇 [11 月 10 日的预印本](https://arxiv.org/abs/2611.13709)发现，总体遵循率可能掩盖智能体经常忽略的个别指令。

## 代码增长时遵循度下滑

一项[2026 年 5 月的研究](https://arxiv.org/abs/2605.10039)考察了两个 TypeScript 代码库中的 1,650 个 Claude Code CLI 会话，发现每多生成一个函数，指令遵循的估计几率降低 5.6%。研究人员在对多重比较进行校正后发现，指令位置或文件大小没有统计学上的显著影响。

> 「理想情况下，我们希望这些文件尽可能精确，但即便如此，不同模型仍可能决定以不同方式解释它们。」

Sharma 说：「理想情况下，我们希望这些文件尽可能精确，但即便如此，不同模型仍可能决定以不同方式解释它们。」

这使得验证[智能体生成的实现](https://thenewstack.io/claude-ship-automated-approvals/)变得复杂，因为智能体可能通过仓库的测试套件，同时引入禁止的依赖或违反架构边界。

## 将指令转化为可执行检查

Sharma 正在开发 [InstructGuard](https://github.com/reSHARMA/InstructGuard)，前身为 ContextCov，这是一个开源框架，可将自然语言仓库指令转化为可执行检查。

Sharma 说，该研究的[早期版本](https://arxiv.org/abs/2603.00822)在 ACM CAIS 2026 的 Agentic Software Engineering Workshop 上获得了最佳论文奖。他说，修订后的论文《InstructGuard: Specifying and Enforcing Agent Behavior from Instruction Files》在 2027 年 International Conference on Software Engineering 上无修改直接录用。

InstructGuard 使用正则表达式和 Tree-sitter 进行源代码检查，使用依赖图检测架构违规，并使用 PATH 中间层（shim）拦截被禁止的 shell 命令，包括对包管理器使用和 Git 操作的限制。

团队可以在 CI 或 pre-commit 钩子中离线运行静态且确定性的架构检查。基于 LLM 的语义检查发出警告而非阻止执行，并可通过 –no-semantic 标志禁用。

在覆盖 300 个 SWE-bench Lite 任务的测试中，ContextCov 达到 88.3% 的约束遵循率，而仅提示词指导为 67%，LLM 反思为 50.3%。Sharma 报告称，反馈成本降低了 3.4 倍，且不影响功能正确性。

该研究假设仓库是非对抗性的，检查在没有写权限的情况下执行。然而，[项目的文档](https://github.com/reSHARMA/InstructGuard/blob/main/README.md)警告称，InstructGuard 以运行进程的权限执行 LLM 生成的 Python 代码。Sharma 建议仅对受信任的仓库和指令文件使用该框架，并在执行前审查生成的检查。

Sharma 说，开发者可以使用其他确定性机制来执行仓库指令，包括形式化规范。

> 「任何像代码或形式化规范这样的确定性层，都可以作为智能体指令文件含义的精确制品。」

Sharma 告诉 *The New Stack*：「任何像代码或形式化规范这样的确定性层，都可以作为智能体指令文件含义的精确制品。」「它们可用于审查智能体指令文件本身的变更，或作为捕获回归的制品。」

## 测试对智能体指令的修改

InstructGuard 对每个 Markdown 章节的标题路径和内容进行哈希，因此编辑后重新生成检查时，未变更的章节不需要额外的 LLM 调用。

Sharma 建议针对同一代码库运行由指令文件两个版本生成的检查，以确定拟议的编辑是否弱化了现有约束。

他还建议测试不同版本的指令文件以评估智能体遵循度，不过可靠的评估方法仍然难以找到。

Sharma 说：「目前，没有好办法来测试这些文件有多好，因为每一份都是为特定项目编写的。」
