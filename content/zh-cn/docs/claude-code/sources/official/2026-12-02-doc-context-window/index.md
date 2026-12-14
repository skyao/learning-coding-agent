---
title: "探索上下文窗口"
linkTitle: "上下文窗口"
date: 2026-12-02
originalTitle: "Explore the context window"
sourceUrl: "https://code.claude.com/docs/en/context-window"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [上下文工程, Agent 循环, 多智能体]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：页面用交互时间线演示 Claude Code 会话中上下文如何被填充：启动前加载系统提示词、auto memory、环境信息、MCP 工具名、skill 描述和 CLAUDE.md；工作中每次读文件、路径作用域规则和 PostToolUse hook 输出都会累加；subagent 在独立窗口中读大文件，只回传摘要。示例会话压缩前占用 22,225 个 token，subagent 另用 9,890；/compact 后为 17,095，其中含 1,725 token 的对话摘要。压缩后：根 CLAUDE.md 和 auto memory 从磁盘重新注入，最多重读 5 个文件（超 5,000 token 的只留路径引用），已调用 skill 每个上限 5,000、合计 25,000 token，带 paths 的规则和子目录 CLAUDE.md 按需重载。还列出 /compact 指定焦点、/autocompact、/clear 和委派大读取等应对方式，100 万 token 窗口由部分模型支持。

**保留理由**：给出各类内容的上下文占用数字和压缩后哪些内容保留、重新注入或丢弃的明细，是研究 Claude Code 上下文管理的直接资料。

---

探索上下文窗口

> 一个交互式模拟，展示 Claude Code 的上下文窗口在一次会话中如何被填充。看看什么内容会自动加载、每次读取文件要花多少、规则和 hook 何时触发。

Claude Code 的上下文窗口容纳 Claude 关于你这次会话所知道的一切：你的指令、它读取的文件、它自己的回复，以及从未出现在你终端里的内容。下面的时间线播放一次从启动到压缩的完整会话：在你输入之前加载了什么，Claude 工作时每次读文件、每条规则和每个 hook 增加了什么，以及 subagent 如何让大文件读取不进入你的上下文。若要以列表形式查看相同内容，见[文字版分解](#what-the-timeline-shows)。

## 时间线展示了什么

* **在你输入任何内容之前**：CLAUDE.md、auto memory、MCP 工具名和 skill 描述都会加载进上下文。[AGENTS.md 文件](https://code.claude.com/docs/en/memory.md#agents-md)可以代替 CLAUDE.md 加载。你自己的配置还可能在这里添加更多内容，比如[输出风格](https://code.claude.com/docs/en/output-styles.md)或来自 [`--append-system-prompt`](https://code.claude.com/docs/en/cli-reference) 的文本。
* **Claude 工作时**：每次读文件都会增加上下文，[路径作用域规则](https://code.claude.com/docs/en/memory.md#path-specific-rules)会与匹配的文件一起自动加载，每次编辑后还会触发一个 [PostToolUse hook](https://code.claude.com/docs/en/hooks-guide.md)。
* **后续提示**：一个 [subagent](https://code.claude.com/docs/en/sub-agents.md) 在它自己独立的上下文窗口中完成调研，因此大文件的读取不会进入你的窗口。只有摘要和一小段元数据尾部会返回。
* **会话结束时**：你运行 `/compact`，它用一份结构化摘要替换对话。多数启动内容会自动重新加载。关于哪些内容会重新加载、哪些会被摘要，见[压缩后哪些内容保留](#what-survives-compaction)。

> [accordion] 每一步的 token 数量
>
> 比较时间线示例会话中每一步增加了多少 token。这些数字仅作示例，会随你的 CLAUDE.md 大小、MCP 服务器和文件长度而变化。要看真实数字，[检查你自己的会话](#check-your-own-session)。
>
> | 阶段 | 进入上下文的内容 | 示例 token 数 |
> | :- | :- | -: |
> | 在你输入之前 | 系统提示 | 4,200 |
> | 在你输入之前 | Auto memory（`MEMORY.md`） | 680 |
> | 在你输入之前 | 环境信息 | 280 |
> | 在你输入之前 | MCP 工具名 | 120 |
> | 在你输入之前 | Skill 描述 | 450 |
> | 在你输入之前 | `~/.claude/CLAUDE.md` | 320 |
> | 在你输入之前 | 项目 CLAUDE.md | 1,800 |
> | 第一条提示 | 你的提示 | 45 |
> | Claude 工作时 | 读取 `src/api/auth.ts` | 2,400 |
> | Claude 工作时 | 读取 `src/lib/tokens.ts` | 1,100 |
> | Claude 工作时 | 规则 `api-conventions.md` | 380 |
> | Claude 工作时 | 读取 `middleware.ts` | 1,800 |
> | Claude 工作时 | 读取 `auth.test.ts` | 1,600 |
> | Claude 工作时 | 规则 `testing.md` | 290 |
> | Claude 工作时 | 搜索 `refreshToken` | 600 |
> | Claude 工作时 | Claude 的分析 | 800 |
> | Claude 工作时 | 编辑 `auth.ts` | 400 |
> | Claude 工作时 | Prettier hook 输出 | 120 |
> | Claude 工作时 | 编辑 `auth.test.ts` | 600 |
> | Claude 工作时 | Prettier hook 输出 | 100 |
> | Claude 工作时 | `npm test` 输出 | 1,200 |
> | Claude 工作时 | Claude 对其改动的总结 | 400 |
> | 后续提示 | 你的后续提示 | 40 |
> | 后续提示 | Claude 对 subagent 的调用 | 80 |
> | 后续提示 | Subagent 的摘要 | 420 |
> | 后续提示 | Claude 的回复 | 1,200 |
> | 会话结束 | `!git status` 及其输出 | 180 |
> | 会话结束 | `/commit-push` skill 正文 | 620 |
>
> 在 `/compact` 之前，已使用 22,225 个 token。subagent 在它自己的上下文窗口中另外使用了 9,890 个 token。
>
> 在 `/compact` 之后，已使用 17,095 个 token：「在你输入之前」各行、一份 1,725 token 的对话摘要、「Claude 工作时」下读取的四个文件，以及 `/commit-push` skill 正文。

## 压缩后哪些内容保留

当一次长会话被压缩时，Claude Code 会摘要对话历史，以适配上下文窗口。

| 机制 | 压缩之后 |
| :- | :- |
| 系统提示和输出风格 | 两者仍然生效 |
| 项目根的 CLAUDE.md 和未限定范围的规则 | 从磁盘重新注入 |
| Auto memory | 从磁盘重新注入 |
| Skill 描述 | 根据你当前的 [skills](https://code.claude.com/docs/en/skills.md) 重建并重新注入。需要 Claude Code v2.1.304 或更高版本 |
| [Git 状态快照](https://code.claude.com/docs/en/settings-reference.md#includegitinstructions) | 如果会话启动时带有这一项，Claude Code 会从你的仓库读取一份新的 |
| Claude 在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下写出的计划 | 从磁盘重新注入 |
| 带 `paths:` frontmatter 的规则 | Claude Code [按需](https://code.claude.com/docs/en/memory.md#path-specific-rules)重新加载它们 |
| 子目录中嵌套的 CLAUDE.md | Claude Code [按需](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)重新加载它们 |
| Claude 读取或编辑过的文件 | Claude Code 重新读取最多五个，按最近修改优先 |
| 已调用的 skill 正文 | 重新注入，每个 skill 上限 5,000 token、合计上限 25,000 token；最旧的先丢弃 |
| [后台命令](https://code.claude.com/docs/en/interactive-mode.md#background-bash-commands)和后台 [subagent](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background) | 继续运行。Claude Code 会提醒 Claude 哪些仍在运行，以免它启动重复的实例 |
| 此前由 hook 加入的上下文 | 与对话的其余部分一起被摘要 |
| 匹配 `compact` 来源的 [SessionStart hook](https://code.claude.com/docs/en/hooks-guide.md#re-inject-context-after-compaction) | Claude Code 运行它们，并把其输出加入压缩后的上下文 |

压缩之后，Claude Code 会重新读取 Claude 在会话中读取或编辑过的文件中的最多五个，选择最近修改的那些。超过 5,000 token 的文件会以路径引用的形式返回而不带内容，显示为 `Referenced file` 而不是 `Read`。

路径作用域规则和嵌套的 CLAUDE.md 文件在 Claude 读取、写入或编辑其触发文件时加载进消息历史，因此压缩时它们会和其他内容一起被摘要掉。如果某条规则必须在压缩后继续存在，就去掉 `paths:` frontmatter，或把它移到项目根的 CLAUDE.md 中。

skill 正文会在压缩后重新注入，但大型 skill 会被截断以符合每个 skill 的上限，一旦超出总预算，最旧的已调用 skill 会被丢弃。截断保留文件的开头，所以把最重要的指令放在 `SKILL.md` 靠近顶部的位置。

## 当你的上下文被填满时

Claude Code 在你接近[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#context-window-and-auto-compaction)时会自动压缩，因此长对话不会结束你的会话。自动压缩的过程与时间线中的 `/compact` 步骤工作方式相同。关于它会保留什么，见[当上下文被填满时](https://code.claude.com/docs/en/how-claude-code-works.md#when-context-fills-up)。关于 Claude Code 何时也会压缩你搁置空闲的对话，见[空闲压缩](https://code.claude.com/docs/en/settings-reference.md#idlecompaction)。

你也可以在自动压缩运行之前采取行动：

* **带焦点压缩**：在开始一项新的长任务之前，运行带指令的 `/compact`，例如 `/compact focus on the auth bug fix`。摘要会保留你选择的内容，而不是自动压缩猜测的重要内容。
* **压缩对话的一部分**：运行 `/rewind`，选择一条消息，然后选择 **Summarize from here**（从此处开始摘要）或 **Summarize up to here**（摘要到此处）。关于每个选项保留什么以及如何引导摘要，见[回退与摘要](https://code.claude.com/docs/en/checkpointing.md#rewind-and-summarize)。
* **更早或更晚压缩**：运行 [`/autocompact`](https://code.claude.com/docs/en/commands#all-commands) 并带上一个 token 数，例如 `/autocompact 500k`，以设置自动压缩运行前上下文窗口填到多满。关于接受的值和覆盖方式，见[设置自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)。
* **任务之间清空**：切换到无关工作时运行 `/clear`。旧对话会挤占你下一步需要的文件，并在每条消息上消耗 token。
* **委派大读取**：把调研交给 [subagent](https://code.claude.com/docs/en/sub-agents.md)，让文件内容留在它的上下文窗口中，而不是你的。

如果你需要更大的窗口而不是更小的对话，就选择具有 100 万 token 上下文窗口的模型。Fable 模型、Sonnet 5 及之后、Haiku 5.5、Opus 4.6 及之后，以及 Sonnet 4.6 支持它。关于各套餐的可用性和如何选择 `[1m]` 模型变体，见[扩展上下文](https://code.claude.com/docs/en/model-config.md#extended-context)。要避免会话在远未到 100 万时就压缩，见[100 万 token 模型上接近 400K 时的压缩](https://code.claude.com/docs/en/model-config.md#compaction-near-400k-on-a-1m-model)。

自动压缩运行的时点取决于你的模型和配置。关于每个模型的边界，见[默认自动压缩阈值](https://code.claude.com/docs/en/model-config.md#default-auto-compact-thresholds)；如果 Claude Code 对你的模型 ID 假定了错误的窗口——例如某个 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)别名——见[为网关或自定义模型 ID 修正窗口](https://code.claude.com/docs/en/model-config.md#correct-the-window-for-a-gateway-or-custom-model-id)。

## 检查你自己的会话

这个可视化使用的是代表性数字。要在任意时刻看到你实际的上下文用量，运行 `/context`，获得按类别划分的实时分解和优化建议，包括加载了哪些 CLAUDE.md 和 auto memory 文件。运行 `/memory` 打开并编辑这些文件。

## 相关资源

关于时间线中所示功能的更深入介绍，见这些页面：

* [扩展 Claude Code](https://code.claude.com/docs/en/features-overview.md)：何时使用 CLAUDE.md、skills、规则、hooks 和 MCP
* [存储指令与记忆](https://code.claude.com/docs/en/memory.md)：CLAUDE.md 的层级结构与 auto memory
* [Subagent](https://code.claude.com/docs/en/sub-agents.md)：把调研委派到独立的上下文窗口
* [最佳实践](https://code.claude.com/docs/en/best-practices.md#keep-cost-and-context-down)：让会话保持专注、成本保持低廉
* [提示缓存](https://code.claude.com/docs/en/prompt-caching.md)：哪些动作会使缓存的前缀失效
* [减少 token 用量](https://code.claude.com/docs/en/costs.md#reduce-token-usage)：把上下文用量保持在低位的策略
