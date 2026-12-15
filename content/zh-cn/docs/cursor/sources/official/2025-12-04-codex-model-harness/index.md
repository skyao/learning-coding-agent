---
title: "为 OpenAI Codex 模型改进 Cursor Agent Harness"
linkTitle: "Codex Harness"
date: 2025-12-04
originalTitle: "Improving Cursor’s agent for OpenAI Codex models"
sourceUrl: "https://cursor.com/blog/codex-model-harness"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍为适配 OpenAI 最新前沿编码模型 GPT-5.1-Codex-Max 对 agent harness 所做的更新。改动包括让工具名称和定义更接近 rg 等 shell 等价物并提示优先调用工具、将推理摘要限制在 1 到 2 句、为 read_lints 提供明确的字面指令、保留模型推理轨迹、引导模型直接动手以及注意消息顺序。文中称在 Cursor Bench 实验中，移除 GPT-5-Codex 的推理轨迹造成 30% 的性能下降，而 OpenAI 报告 GPT-5 在 SWE-bench 上省略推理轨迹的下降为 3%。

**保留理由**：记录了 Cursor 针对 Codex 系列模型调整 harness 的具体提示词、工具设计和推理轨迹保留原因。

---

为 OpenAI Codex 模型改进 Cursor 的 agent

Cursor 与所有前沿 AI 模型集成以用于编码。

每个模型都需要特定的指令和对我们 agent harness（智能体运行框架）的调整，以提高输出质量、防止偷懒、高效调用工具等等。

我们一直与 OpenAI 合作，让开发者能在 Cursor 的 agent 中使用他们的模型。本文将介绍我们如何更新 agent harness，以支持他们最新的前沿编码模型 `GPT-5.1-Codex-Max`。

## 构建稳健的 agent harness

Cursor 的 agent harness 中的每个模型都有特定的指令和可用的工具，以便在 Cursor 环境中针对该模型进行优化。

AI 实验室会用各种不同的指令和工具训练新模型。在编码等特定领域，模型可能更偏好与它们在训练中见过的模式更相似的模式。将新模型加入 Cursor 时，我们的工作是把熟悉的指令和工具与 Cursor 特有的指令和工具整合在一起，然后基于 Cursor Bench——我们的内部评测套件——进行调整。

我们根据模型的成功率、调用工具的能力以及用户的整体采用情况来衡量模型的质量和稳健性。以下是我们为 Codex 对 agent harness 所做的一些更新。

## 为最新的 Codex 模型进行更新

OpenAI 的 Codex 模型是其最新前沿模型的版本，专门针对智能体式编码（agentic coding）训练。

OpenAI 团队与我们密切合作，将工具和提示词与 Codex CLI harness 对齐。以下是我们所做的一些更改：

### 更偏向 shell 的方法

OpenAI 的 Codex CLI 专注于以 shell 为中心的工作流。因此，Codex 模型在训练时只接触到有限的一组工具，转而学习使用 shell 来搜索、读取文件并进行编辑。

如果模型在处理一次困难的编辑时遇到困难，它有时会退回到使用内联 Python 脚本写入文件。这些脚本很强大，但在 Cursor 中，工具调用对于编辑来说既更安全，用户体验也更好。

为了鼓励工具调用，我们让 Cursor 中工具的名称和定义更接近其 shell 等价物，例如 `rg`（ripgrep）。我们对 harness 中的所有模型都做了这一更改。我们还添加了类似这样的指令：

```
If a tool exists for an action, prefer to use the tool
instead of shell commands (e.g. read_file over `cat`).
```

Cursor 中的[沙箱化（Sandboxing）](https://cursor.com/docs/agent/tools/terminal)无需用户手动批准每条命令即可防止未经授权的文件访问和网络活动，如果模型确实仍选择运行 shell 命令，这也有助于提高安全性。

### 开场白（Preambles）

与主线 GPT-5 系列模型不同，Codex 模型系列目前使用推理摘要（reasoning summaries）在工作的同时向用户传达更新。这些更新可以是一行标题，也可以是一整条消息。

对于这些推理摘要，我们希望取得平衡：让用户能跟随 agent 的进展并尽早识别不良轨迹，同时又不至于频繁打扰到用户将其忽略。我们给了模型指导原则：将推理摘要限制在 1 到 2 句，在发现新信息或开始新策略时加以说明，并避免评论自己的沟通行为（“I’m explaining to the user…”）。

由于 Codex 模型在一轮 agent 结束之前无法正常“说话”，我们删除了提示词中所有与轮次中与用户沟通相关的语言。我们发现这提高了模型最终代码输出的表现。

### 读取 lint

Cursor 为 harness 中的所有模型提供读取 linter 错误（例如 ESLint、Biome）并让 agent 自动修复这些错误的工具。

我们发现，仅向 Codex 提供工具定义不足以让它倾向于调用我们的 `read_lints` 工具。相反，明确而字面的调用时机说明对 Codex 很有帮助：

```
After substantive edits, use the read_lints tool to check
recently edited files for linter errors. If you've introduced
any, fix them if you can easily figure out how.
```

### 保留推理轨迹

OpenAI 的推理模型会在工具调用之间输出内部推理轨迹，它们实际上是一条“思维链”（chain of thought），解释模型为何选择每个动作。[Responses API](https://cookbook.openai.com/examples/responses_api/reasoning_items) 旨在捕获并传递这些推理项（在敏感上下文中为加密的推理项），使模型能够跨轮次保持连续性，而不必从头重建其计划。

Codex 尤其依赖这种连续性。当推理轨迹被丢弃时，模型必须推断其先前的思考过程，这往往会导致子目标丢失、规划能力下降、工具调用顺序错误，或反复重新推导先前的步骤。在我们的 Cursor Bench 实验中，移除 GPT-5-Codex 的推理轨迹造成了 30% 的性能下降。相比之下，OpenAI [观察到](https://platform.openai.com/docs/guides/migrate-to-responses) GPT-5 在 SWE-bench 上省略推理轨迹时性能下降的幅度较小，为 3%。

鉴于这一影响之大，我们添加了告警，以确保推理轨迹始终被正确保留和转发。这使 agent 的内部计划保持完整，并防止模型被迫在工具调用之间“填空”时出现性能回退。

### 引导模型采取行动

在 Cursor 的默认 agent 模式下，你希望 agent 根据用户请求自主读取和编辑文件。如果你切到别处，回来却发现 agent 一直在等你批准才能继续，这可能会令人沮丧。

我们一直在尝试更具体的指令来引导 Codex：

```
Unless the user explicitly asks for a plan or some other intent that
makes it clear that code should not be written, assume the user wants
you to make code changes or run tools to solve the user's problem. In
these cases, it's bad to output your proposed solution in a message, you
should go ahead and actually implement the change. If you encounter
challenges or blockers, you should attempt to resolve them yourself.
```

在 [Cloud Agents](https://cursor.com/docs/cloud-agent) 这一异步远程工作流中，我们的措辞更加强硬。

### 消息顺序

OpenAI 模型经过训练，会尊重消息顺序并优先考虑它。例如，system prompt 总是优先于用户消息和工具结果。

这虽然有用，但也意味着我们需要调整我们的 harness，确保 Cursor 提供的提示词不包含可能意外与用户消息相矛盾的指令。否则，Codex 可能进入一种不愿遵从用户请求的状态。

例如，曾有一段时间我们告诉 Codex 它应注意节省 token、不要浪费。但我们注意到这条消息影响了模型执行更有雄心任务或大规模探索的意愿。有时它会停下来固执地说：*我不该浪费 token，我觉得继续这项任务不值得！*

## 展望

模型发布的节奏正在加快。我们的目标是让每个前沿模型在 Cursor 的 agent harness 中发挥最大价值。还有更多工作要做，我们会继续分享我们在 Cursor 上所做的改进。
