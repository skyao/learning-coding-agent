---
title: "扩展 Claude Code"
linkTitle: "扩展机制总览"
date: 2026-12-02
originalTitle: "Extend Claude Code"
sourceUrl: "https://code.claude.com/docs/en/features-overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程, 多智能体]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：页面讲扩展层：CLAUDE.md、output style、skills、code intelligence、MCP、subagents、dynamic workflows、跨会话消息、hooks、plugins 与 marketplace，以及 artifact。对照表说明各自作用、适用场景和示例，并给出何时添加的触发条件（如 Claude 同一约定出错两次就写进 CLAUDE.md）。多层定义的规则不同：CLAUDE.md 叠加，skills 与 subagents 按名称覆盖，MCP 按 local、project、user 覆盖，hooks 合并。上下文成本表显示：CLAUDE.md 每次请求都加载，skills 启动时只加载描述、调用时才加载全文，MCP 启动时只加载工具名、完整 schema 按需加载，subagent 在隔离上下文中运行，hooks 不占上下文除非返回附加内容。建议 CLAUDE.md 保持在 200 行以内。

**保留理由**：把 Claude Code 各扩展机制放在同一框架下比较加载时机、上下文成本和优先级规则，是扩展机制与上下文工程的概览资料。

---

扩展 Claude Code

> 了解何时使用 CLAUDE.md、技能（skills）、子智能体（subagents）、钩子（hooks）、MCP 和插件（plugins）。

Claude Code 把一个能推理你的代码的模型，与用于文件操作、搜索、执行和网络访问的[内置工具](https://code.claude.com/docs/en/how-claude-code-works.md#tools)结合在一起。内置工具覆盖了大多数编码任务。本指南讲的是扩展层：你添加的、用来定制 Claude 知道什么、把它连接到外部服务并自动化工作流的功能。

> [!NOTE]
>
> 关于核心智能体循环如何运作，见 [Claude Code 如何工作](https://code.claude.com/docs/en/how-claude-code-works.md)。

**刚接触 Claude Code？** 先从 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 了解项目约定，然后随着[具体触发条件出现](#build-your-setup-over-time)再添加其他扩展。

## 概览

扩展接入智能体循环的不同环节：

* **[CLAUDE.md](https://code.claude.com/docs/en/memory.md)** 添加 Claude 每次会话都能看到的持久上下文
* **[输出风格（Output styles）](https://code.claude.com/docs/en/output-styles.md)** 为一次会话中的每个回复设定 Claude 的角色、语气和回复格式
* **[技能（Skills）](https://code.claude.com/docs/en/skills.md)** 添加可复用的知识和可调用的工作流
* **[代码智能（Code intelligence）](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)** 把 Claude 连接到语言服务器，做符号级导航和实时类型错误
* **[MCP](https://code.claude.com/docs/en/mcp.md)** 把 Claude 连接到外部服务和工具
* **[子智能体](https://code.claude.com/docs/en/sub-agents.md)** 在隔离的上下文中运行自己的循环，返回摘要
* **[动态工作流（Dynamic workflows）](https://code.claude.com/docs/en/workflows.md)** 从一个 Claude 编写的脚本运行许多子智能体，返回一个结果
* **[跨会话消息（Cross-session messaging）](https://code.claude.com/docs/en/cross-session-messaging.md)** 让 Claude 把一条消息从你的一个会话传到另一个会话
* **[钩子](https://code.claude.com/docs/en/hooks-guide.md)** 当 Claude Code 到达生命周期事件时，运行你的脚本、HTTP 请求、MCP 工具调用、提示词或子智能体
* **[插件](https://code.claude.com/docs/en/plugins/overview.md)** 和 **[市场（marketplaces）](https://code.claude.com/docs/en/plugins/overview.md)** 打包并分发这些功能

[技能](https://code.claude.com/docs/en/skills.md)是最灵活的扩展。一个技能就是一个 markdown 文件，里面装着知识、工作流或指令。你可以用 `/deploy` 这样的命令调用技能，Claude 也可以在相关时自动加载它们。技能可以在你当前的对话中运行，也可以通过子智能体在隔离的上下文中运行。

## 把功能与你的目标对应起来

这些功能从 Claude 每次会话都能看到的常驻上下文，到你或 Claude 可以按需调用的能力，再到在特定事件上运行的后台自动化，范围很广。下表列出有哪些功能，以及每一种在什么情况下合适。

| 功能 | 作用 | 何时使用 | 示例 |
| - | - | - | - |
| **CLAUDE.md** | 每次对话都加载的持久上下文 | 项目约定、「总是做 X」的规则 | 「用 pnpm，不用 npm。提交前运行测试。」 |
| **[输出风格](https://code.claude.com/docs/en/output-styles.md)** | 为整个会话设定 Claude 的角色、语气和回复格式的指令 | 你希望每个回复都有的语气、长度或格式，或者 Claude 做软件工程师以外的事情 | 内置的 Concise 风格，用于更短的回复；一个先画图再回答每个问题的自定义风格 |
| **技能** | Claude 可以使用的指令、知识和工作流 | 可复用的内容、参考文档、可重复的任务 | `/deploy` 运行你的部署清单；带端点模式的 API 文档技能 |
| **子智能体** | 返回汇总结果的隔离执行上下文 | 上下文隔离、并行任务、专门的工作者 | 阅读许多文件但只返回关键发现的调研任务 |
| **[动态工作流](https://code.claude.com/docs/en/workflows.md)** | Claude 编写的、在后台运行许多子智能体的脚本 | 规模超出一小批子智能体的工作，或你希望被交叉核对的发现 | 审计整个代码库，由第二组智能体核实每一项发现 |
| **[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)** | Claude 把你的一个会话的消息投递到另一个会话 | 你自己运行的、需要在任务进行中用到彼此发现的会话 | 一个会话提醒另一个会话：它做的改动破坏了后者正在构建的东西 |
| **[代码智能](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)** | 语言服务器导航和诊断 | 类型化语言、grep 又慢又不精确的大型代码库 | 跳到某个符号的定义，而不是读完整个文件 |
| **MCP** | 连接到外部服务 | 外部数据或操作 | 查询你的数据库、发帖到 Slack、控制浏览器 |
| **钩子** | 由事件触发的脚本、HTTP 请求、MCP 工具调用、提示词或子智能体 | 必须在每个匹配事件上运行的自动化 | 每次文件编辑后运行 ESLint |
| **[制品（Artifact）](https://code.claude.com/docs/en/artifacts.md)** | 把会话输出发布为私有的交互式网页 | 你希望以可视化方式查看或分享、而不是作为终端文本的输出 | 一张随 Claude 调查进展而更新的故障时间线 |

**[插件](https://code.claude.com/docs/en/plugins/overview.md)**是打包层。一个插件把技能、钩子、子智能体和 MCP 服务器打包成一个可安装的单元。插件的技能带命名空间（如 `/my-plugin:review`），因此多个插件可以共存。当你想在多个仓库之间复用同一套配置，或通过**[市场](https://code.claude.com/docs/en/plugins/overview.md)**分发给别人时，就用插件。

### 逐步搭建你的配置

每个功能都有一个可识别的触发条件，多数团队大致按这个顺序添加它们：

| 触发条件 | 添加 |
| :- | :- |
| Claude 把某个约定或命令弄错两次 | 把它写进 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) |
| 你不断要求 Claude 更简短、多解释，或按同一种格式回答 | 设置一个[输出风格](https://code.claude.com/docs/en/output-styles.md) |
| 你不断输入同一段提示词来启动任务 | 把它保存为可由用户调用的[技能](https://code.claude.com/docs/en/skills.md) |
| 你第三次把同一份操作手册或多步流程粘贴进对话 | 把它固化成[技能](https://code.claude.com/docs/en/skills.md) |
| 你不断从 Claude 看不到的浏览器标签页里复制数据 | 把该系统作为 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)接入 |
| Claude 为了找到一个符号在何处定义或使用而读了很多文件 | 为你的语言安装[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md) |
| 一项附带任务把大量你之后不会再引用的输出灌进对话 | 把它交给[子智能体](https://code.claude.com/docs/en/sub-agents.md)处理 |
| 你希望某件事每次都发生，而且不用询问 | 写一个[钩子](https://code.claude.com/docs/en/hooks-guide.md) |
| 第二个仓库需要同样的配置 | 把它打包成[插件](https://code.claude.com/docs/en/plugins/overview.md) |

这些同样的触发条件也告诉你何时该更新已有的东西。重复出现的错误或反复收到的评审意见，意味着该改 CLAUDE.md，而不是在对话里做一次性纠正。你反复手动微调的工作流，是一个还需要再改一版的技能。

### 比较相近的功能

有些功能看起来相似。关于如何在它们之间做选择，更深入的讲解见博客文章[驾驭 Claude Code：何时使用 CLAUDE.md、技能、钩子和子智能体](https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more)。下面说明如何区分它们。

> [tab] 技能 vs 子智能体
>
> 技能和子智能体解决不同的问题：
>
> * **技能**是可以加载到任何上下文中的可复用内容
> * **子智能体**是与主对话分开运行的隔离工作者
>
> | 方面 | 技能 | 子智能体 |
> | - | - | - |
> | **它是什么** | 可复用的指令、知识或工作流 | 拥有自己上下文的隔离工作者 |
> | **主要好处** | 跨上下文共享内容 | 上下文隔离。工作在别处完成，只返回摘要 |
> | **[上下文窗口](https://code.claude.com/docs/en/context-window.md)影响** | 加入你的主窗口 | 使用单独的窗口，有自己的输入和输出 token |
> | **最适合** | 参考资料、可调用的工作流 | 读取大量文件的任务、并行工作、专门的工作者 |
>
> **技能可以是参考型或动作型。** 参考型技能提供 Claude 在整个会话中使用的知识（比如你的 API 风格指南）。动作型技能告诉 Claude 去做某件具体的事（比如 `/deploy` 运行你的部署工作流）。
>
> **需要上下文隔离，或你的上下文窗口快满时，用子智能体。** 子智能体可能读取几十个文件或运行大量搜索，但你的主对话只收到一份摘要。由于子智能体的工作不消耗你的主上下文，当你不需要中间工作保持可见时，这也很有用。自定义子智能体可以有自己的指令，也可以预加载技能。
>
> **它们可以组合。** 子智能体可以预加载指定的技能（`skills:` 字段）。技能可以用 `context: fork` 在隔离的上下文中运行。详见[技能](https://code.claude.com/docs/en/skills.md)。

> [tab] CLAUDE.md vs 技能
>
> 两者都存储指令，但加载方式不同，用途也不同。
>
> | 方面 | CLAUDE.md | 技能 |
> | - | - | - |
> | **加载** | 每个会话，自动 | 按需 |
> | **能否包含文件** | 可以，用 `@path` 导入 | 可以，用 `@path` 导入 |
> | **能否触发工作流** | 不能 | 可以，用 `/<name>` |
> | **最适合** | 「总是做 X」的规则 | 参考资料、可调用的工作流 |
>
> **如果 Claude 应该始终知道它，就放进 CLAUDE.md**：编码约定、构建命令、项目结构、「绝不做 X」的规则。
>
> **如果它是 Claude 有时需要的参考资料（API 文档、风格指南），或是你用 `/<name>` 触发的工作流（deploy、review、release），就放进技能。**
>
> **经验法则：** 让 CLAUDE.md 保持在 200 行以内。如果它在变长，就把参考内容移到技能里，或拆分到 [`.claude/rules/`](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) 文件中。

> [tab] CLAUDE.md vs 输出风格
>
> 两者都给 Claude 常设指令。CLAUDE.md 承载 Claude 应该知道的东西，输出风格设定 Claude 如何回复。
>
> | 方面 | CLAUDE.md | 输出风格 |
> | - | - | - |
> | **存放** | 关于你项目的事实和规则 | 角色、语气和回复格式 |
> | **切换** | 总是加载 | 同一时间只有一个生效；你随时可以[切换风格](https://code.claude.com/docs/en/output-styles.md#change-your-output-style) |
> | **最适合** | 构建命令、约定、「绝不做 X」的规则 | 更短的回复、代码旁的讲解、非工程类的角色 |
>
> **如果它对项目成立、与你用什么风格无关，就放进 CLAUDE.md**：编码约定、构建命令、项目结构。
>
> **如果它关乎回复本身、而且你之后可能想关掉，就用输出风格**：长度、格式、Claude 解释多少，或者一个不同的角色，比如写作助手。Claude Code 内置了[若干风格](https://code.claude.com/docs/en/output-styles.md#built-in-output-styles)，你也可以自己写。
>
> **它们可以组合。** Claude 把两者都当作指令来遵循，所以两者都不是强制的。对于任何必须每次都发生的事，用[钩子](https://code.claude.com/docs/en/hooks-guide.md)。

> [tab] CLAUDE.md vs 规则 vs 技能
>
> 三者都存储指令，但加载方式不同：
>
> | 方面 | CLAUDE.md | `.claude/rules/` | 技能 |
> | - | - | - | - |
> | **加载** | 每个会话 | 每个会话，或在打开匹配的文件时 | 按需，在调用或相关时 |
> | **范围** | 整个项目 | 可限定到文件路径 | 任务特定 |
> | **最适合** | 核心约定和构建命令 | 语言特定或目录特定的准则 | 参考资料、可重复的工作流 |
>
> **用 CLAUDE.md** 放每个会话都需要的指令：构建命令、测试约定、项目架构。
>
> **用规则来让 CLAUDE.md 保持聚焦。** 带 [`paths` frontmatter](https://code.claude.com/docs/en/memory#path-specific-rules)的规则只在 Claude 处理匹配的文件时加载，从而节省上下文。
>
> **用技能**放 Claude 只是有时需要的内容，比如 API 文档，或你用 `/<name>` 触发的部署清单。

> [tab] 子智能体 vs 动态工作流
>
> 两者都在你的主对话之外做事。用子智能体时，由 Claude 逐轮决定下一步运行什么。在工作流里，由脚本决定：
>
> * **子智能体**是 Claude 派生出来的工作者，各自把一份摘要返回给派生它的对话
> * **[动态工作流](https://code.claude.com/docs/en/workflows.md)**是 Claude 编写的脚本，在后台运行许多子智能体并返回一个结果
>
> **需要一个快速、专注的工作者时，用子智能体**：调研一个问题、核实一个论断、审查一个文件。子智能体完成工作并返回摘要，你的主对话因而保持干净。Claude 在派生时[命名](https://code.claude.com/docs/en/sub-agents.md#subagent-names)的子智能体还可以[互相发消息](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup)。
>
> **当一项工作[规模超出一小批子智能体](https://code.claude.com/docs/en/workflows.md#when-to-use-a-workflow)，或你希望在看到发现之前先做交叉核对时，用动态工作流**，比如全代码库审计、大规模迁移，或从多个角度起草的计划。要启动一个，[在提示词里请求一个工作流](https://code.claude.com/docs/en/workflows.md#ask-for-a-workflow-in-your-prompt)。
>
> **要把你的一个会话里的发现传给另一个会话**，让第一个会话的 Claude 把它发出去。Claude 会通过[跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)投递。[并行运行智能体](https://code.claude.com/docs/en/agents.md)比较了同时运行多个 Claude 的其他方式，包括你交接出去、之后再回来查看的会话。

> [tab] MCP vs 技能
>
> MCP 把 Claude 连接到外部服务。技能扩展 Claude 知道的东西，包括如何有效使用那些服务。
>
> | 方面 | MCP | 技能 |
> | - | - | - |
> | **它是什么** | 用于连接外部服务的协议 | 知识、工作流和参考资料 |
> | **提供** | 工具和数据访问 | 知识、工作流、参考资料 |
> | **示例** | Slack 集成、数据库查询、浏览器控制 | 代码审查清单、部署工作流、API 风格指南 |
>
> 这些解决不同的问题，而且配合得很好：
>
> **MCP** 给 Claude 针对某个外部系统专门构建的工具，连接和认证由服务器处理。
>
> **技能**给 Claude 关于如何有效使用那些工具的知识，外加你可以用 `/<name>` 触发的工作流。一个技能可能包含你团队的数据库 schema 和查询模式，或一个带团队消息格式规则的 `/post-to-slack` 工作流。

> [tab] 钩子 vs 技能
>
> Claude Code 在生命周期事件上运行钩子；它把技能加载到上下文中，供 Claude 应用。
>
> | 方面 | 钩子 | 技能 |
> | - | - | - |
> | **运行** | shell 命令、HTTP 请求、MCP 工具调用、LLM 提示词或子智能体 | Claude 阅读并遵循的指令 |
> | **触发者** | [生命周期事件](https://code.claude.com/docs/en/hooks.md#hook-events)，如 `PostToolUse` 或 `SessionStart` | 你输入 `/<name>`，或 Claude 把描述与你的任务匹配 |
> | **确定性** | 在自己的事件上触发，不由 Claude 决定 | Claude 解读指令；结果可能不同 |
> | **上下文成本** | 零，除非钩子返回输出 | 描述每次会话加载；完整内容在使用时加载 |
> | **最适合** | 编辑后 lint、阻止不安全命令、记录日志、通知 | 需要推理的工作流、参考资料、多步任务 |
>
> **当动作必须每次都一样、且不需要 Claude 思考时，用钩子。** 例如：保存时格式化、拒绝 `rm -rf /`、会话结束时发一条 Slack 消息。
>
> **当应由 Claude 决定如何应用这些步骤，或内容是知识而非脚本时，用技能。** 例如：一份 `/release` 清单、你的 API 风格指南、一份调试手册。
>
> **把护栏放进钩子。** CLAUDE.md 或技能里像「绝不编辑 `.env`」这样的指令只是一个请求，不是保证。一个阻止该编辑的 `PreToolUse` 钩子才是强制。如果一条规则必须每次都成立，就把它做成钩子，而不是提示词里的指令。
>
> **把钩子和技能配对。** 用 `PostToolUse` 钩子运行你的 linter，并[把错误发给 Claude](https://code.claude.com/docs/en/hooks.md#exit-code-2-behavior-per-event)。要给 Claude 你自己的修错规则，就写一个 `/fix-lint` 这样的技能。

### 理解功能如何分层

功能可以在多个层级上定义：用户级、按项目、通过插件，或通过托管策略。你也可以在子目录里嵌套 CLAUDE.md 文件，或把技能放在 monorepo 的特定包里。当同一个功能存在于多个层级时，它们是这样叠的：

* **CLAUDE.md 文件**是叠加的：所有层级同时向 Claude 的上下文贡献内容。工作目录及其上级目录的文件在启动时加载；子目录的文件在你进入其中工作时加载。当指令冲突时，Claude 用判断来调和。见 [CLAUDE.md 文件如何加载](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)。
* **技能和子智能体**按名称覆盖：当同一个名称存在于多个层级时，按优先级决定哪一个定义生效（技能为托管 > 用户 > 项目；子智能体为托管 > CLI 参数 > 项目 > 用户 > 插件）。插件的技能带[命名空间](https://code.claude.com/docs/en/plugins/components.md#skills)，以避免冲突。见[技能发现](https://code.claude.com/docs/en/skills.md#resolve-skills-that-share-a-name)和[子智能体范围](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope)。
* **MCP 服务器**按名称覆盖：本地 > 项目 > 用户。见 [MCP 范围](https://code.claude.com/docs/en/mcp.md#scope-hierarchy-and-precedence)。
* **钩子**合并：所有已注册的钩子在匹配的事件上都会触发，不论来源。见[钩子](https://code.claude.com/docs/en/hooks.md)。

### 组合功能

每个扩展解决不同的问题：CLAUDE.md 处理常驻上下文，技能处理按需的知识和工作流，MCP 处理外部连接，子智能体处理隔离，钩子处理自动化。真实的配置会按你的工作流把它们组合起来。

例如，你可以用 CLAUDE.md 放项目约定，用一个技能放你的部署工作流，用 MCP 连接你的数据库，再用一个钩子在每次编辑后运行 lint。每个功能处理自己最擅长的事。

| 组合模式 | 如何运作 | 示例 |
| - | - | - |
| **技能 + MCP** | MCP 提供连接；技能教 Claude 如何用好它 | MCP 连接到你的数据库，一个技能记录你的 schema 和查询模式 |
| **技能 + 子智能体** | 技能派生子智能体来做并行工作 | `/audit` 技能启动安全、性能和风格子智能体，它们在隔离的上下文中工作 |
| **CLAUDE.md + 技能** | CLAUDE.md 放常驻规则；技能放按需加载的参考资料 | CLAUDE.md 说「遵循我们的 API 约定」，一个技能装着完整的 API 风格指南 |
| **钩子 + MCP** | 钩子通过 MCP 触发外部动作 | 编辑后的钩子在 Claude 修改关键文件时发送一条 Slack 通知 |

## 理解上下文成本

你添加的每个功能都会消耗 Claude 的一部分上下文。太多会占满你的上下文窗口，但也会增加噪声，让 Claude 变得不那么有效；技能可能无法正确触发，或者 Claude 可能跟丢你的约定。理解这些取舍能帮你搭出一套有效的配置。关于这些功能在运行中的会话里如何组合的交互式视图，见[探索上下文窗口](https://code.claude.com/docs/en/context-window.md)。

### 各功能的上下文成本

每个功能有不同的加载策略和上下文成本：

| 功能 | 何时加载 | 加载什么 | 上下文成本 |
| - | - | - | - |
| **CLAUDE.md** | 会话开始 | 会话开始时加载的每个文件的完整内容 | 每次请求 |
| **输出风格** | 会话开始，以及切换风格时再次加载 | 当前生效风格的完整指令；Default 风格不加载任何内容 | 每次请求 |
| **技能** | 会话开始 + 使用时 | 开始时加载描述，使用时加载完整内容 | 低（描述每次请求都加载）\* |
| **MCP 服务器** | 会话开始 | 工具名；完整 schema 按需加载 | 低，直到某个工具被使用 |
| **代码智能** | 文件编辑后及按需 | 编辑后的诊断；查询符号时的位置信息 | 低；减少别处的文件读取 |
| **子智能体** | 派生时 | 带指定技能的崭新上下文，或 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation) 的父对话 | 与主会话隔离 |
| **钩子** | 触发时 | 不加载任何内容（在外部运行） | 零，除非钩子返回附加上下文 |

\*在技能的 frontmatter 里设置 [`disable-model-invocation: true`](https://code.claude.com/docs/en/skills#control-who-invokes-a-skill)，可以让它的描述不进入 Claude 的上下文。对于不是你写的技能，在设置里配置 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings)，就能不改它的文件达到同样效果。

### 理解功能如何加载

每个功能在你会话的不同时间点加载。下面的标签页说明每一种何时加载、什么东西进入上下文。

![上下文加载：CLAUDE.md 在会话开始时加载，并留在每次请求中。MCP 工具名在开始时加载，完整 schema 推迟到使用时。技能在开始时加载描述，调用时加载完整内容。子智能体获得隔离的上下文。钩子在外部运行。](images/img-01-486dd3.svg)

> [tab] CLAUDE.md
>
> **何时：** 会话开始
>
> **加载什么：** 会话开始时加载的每个 CLAUDE.md 文件的完整内容（托管、用户和项目层级）。
>
> **继承：** Claude 读取你的工作目录一直到根目录的 CLAUDE.md 文件，并在访问子目录中的文件时发现其中嵌套的 CLAUDE.md。详情见 [CLAUDE.md 文件如何加载](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)。如果嵌套的 CLAUDE.md 超出它的[单文件大小限制](https://code.claude.com/docs/en/memory.md#claude-ignores-the-end-of-my-subdirectory-claude-md)，Claude 只会收到文件的开头部分。
>
> > [!TIP]
> >
> > 让 CLAUDE.md 保持在 200 行以内。把参考材料移到技能里，技能是按需加载的。要获得[针对已提交 CLAUDE.md 的删减建议](https://code.claude.com/docs/en/memory.md#my-claude-md-is-too-large)，运行 `/doctor`。

> [tab] 技能
>
> 技能是 Claude 工具箱里的额外能力。它们可以是参考资料（比如 API 风格指南），也可以是你用 `/<name>` 触发的可调用工作流（比如 `/deploy`）。Claude Code 内置了 `/code-review`、`/batch`、`/debug` 这样的[捆绑技能](https://code.claude.com/docs/en/commands.md)。你也可以自己写。
>
> **何时：** 取决于技能的配置。默认情况下，描述在会话开始时加载，完整内容在使用时加载。对于仅用户可调用的技能（`disable-model-invocation: true`），在你调用之前不加载任何内容。
>
> **加载什么：** 对于模型可调用的技能，Claude 在每次请求中都能看到名称和描述。当你用 `/<name>` 调用一个技能，或 Claude 自动加载它时，完整内容会加载进你的对话。
>
> **Claude 如何选择技能：** Claude 把你的任务与技能描述进行匹配，来判断哪些相关。如果描述含糊或相互重叠，Claude 可能加载错误的技能，或漏掉本来会有帮助的技能。要告诉 Claude 使用某个特定技能，用 `/<name>` 调用它。
>
> **上下文成本：** 在使用前很低。仅用户可调用的技能在被调用前成本为零。
>
> **在子智能体中：** 子智能体 `skills` 字段里列出的技能，其完整内容[在启动时加载进它的上下文](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents)，而不是按需加载。子智能体仍可以通过 Skill 工具发现并调用未列出的项目、用户和插件技能。
>
> > [!TIP]
> >
> > 对有副作用的技能使用 `disable-model-invocation: true`。这能节省上下文，并确保它们只在你点名时运行。

> [tab] MCP 服务器
>
> **何时：** 会话开始。
>
> **加载什么：** 已连接服务器的工具名和服务器指令。完整的 JSON schema 推迟到 Claude 需要某个特定工具时。
>
> **上下文成本：**[工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)默认开启，所以闲置的 MCP 工具占用的上下文极少。
>
> > [!TIP]
> >
> > 运行 `/mcp` 查看每个服务器的连接状态。运行 `/context all` 查看每个已加载的 MCP 工具用了多少 token。如果远程服务器掉线，Claude Code 会[自动重连](https://code.claude.com/docs/en/mcp.md#automatic-reconnection)，你也可以断开当前没在用的服务器。

> [tab] 代码智能
>
> **何时：** 文件编辑后，以及 Claude 导航代码时按需。
>
> **加载什么：** 每次文件编辑后的类型错误和警告。Claude 查询某个符号时的定义、引用和类型信息。
>
> **上下文成本：** 低。符号查询常常替代大范围的文件读取，因此净上下文用量可能下降。
>
> > [!TIP]
> >
> > 在你为你的语言安装[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)之前，LSP 工具是不生效的。

> [tab] 子智能体
>
> **何时：** 按需，在你或 Claude 为某项任务派生一个子智能体时。
>
> **加载什么：** 一个崭新、隔离的上下文，包含：
>
> * 该智能体自己的系统提示词，而不是 Claude Code 的系统提示词
> * 该智能体 `skills:` 字段里列出的技能的完整内容
> * CLAUDE.md 和 git 状态。内置的 Explore 和 Plan 智能体[两者都不加载](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup)，而定义里设置了 [`omitClaudeMd`](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields) 的智能体启动时没有用户、项目和本地的 CLAUDE.md 文件。
> * 主控智能体在提示词里传入的任何上下文
>
> 对于 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，Claude Code 改为加载父对话到目前为止的内容、系统提示词和工具。
>
> **上下文成本：** 与主会话隔离。
>
> > [!TIP]
> >
> > 用子智能体做那些不需要你完整对话上下文的工作。它们的隔离能防止你的主会话膨胀。

> [tab] 钩子
>
> **何时：** 触发时。Claude Code 在特定的生命周期事件上运行钩子，比如工具执行、会话边界、提交提示词、权限请求和压缩。完整列表见[钩子](https://code.claude.com/docs/en/hooks.md)。
>
> **加载什么：** 默认不加载任何内容。钩子在主对话之外执行。
>
> **上下文成本：** 零，除非钩子返回的输出作为消息被加入你的对话。
>
> > [!TIP]
>
> > 钩子非常适合那些不需要影响 Claude 上下文的副作用（lint、记录日志）。

## 了解更多

每个功能都有自己的指南，包含设置说明、示例和配置选项。

> [card] [CLAUDE.md](https://code.claude.com/docs/en/memory.md)
>
> 存储项目上下文、约定和指令

> [card] [技能](https://code.claude.com/docs/en/skills.md)
>
> 给 Claude 领域专业知识和可复用的工作流

> [card] [子智能体](https://code.claude.com/docs/en/sub-agents.md)
>
> 把工作卸载到隔离的上下文

> [card] [动态工作流](https://code.claude.com/docs/en/workflows.md)
>
> 从一个脚本运行许多子智能体

> [card] [跨会话消息](https://code.claude.com/docs/en/cross-session-messaging.md)
>
> 让 Claude 给你的其他会话发消息

> [card] [MCP](https://code.claude.com/docs/en/mcp.md)
>
> 把 Claude 连接到外部服务

> [card] [钩子](https://code.claude.com/docs/en/hooks-guide.md)
>
> 用钩子自动化动作

> [card] [插件](https://code.claude.com/docs/en/plugins/overview.md)
>
> 打包并分享功能集

> [card] [市场](https://code.claude.com/docs/en/plugins/create-marketplace.md)
>
> 托管并分发插件集合
