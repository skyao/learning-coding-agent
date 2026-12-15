---
title: "Codex 文档：最佳实践"
linkTitle: "最佳实践"
date: 2026-12-04
originalTitle: "Best practices"
sourceUrl: "https://learn.chatgpt.com/guides/best-practices"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [协作流程, 上下文工程, 扩展机制]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把模型选择段落里的 GPT-6.2 Astra 改为 GPT-6.3 Astra；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：指南面向 Codex 新用户，把 Codex 看作需要持续配置和改进的队友，按顺序介绍：提示词包含 Goal、Context、Constraints、Done when 四项；复杂任务先用 Plan mode（`/plan` 或 Shift+Tab）、让 Codex 访谈你或用 `PLANS.md`；用 `AGENTS.md` 沉淀持久指引，`/init` 可生成初版；在 `~/.codex/config.toml` 和 `.codex/config.toml` 配置模型、沙箱和审批；用测试与 `/review` 保证可靠性；用 MCP 接入外部上下文，把重复工作做成 skills，再用定时任务调度。页面还列出 CLI 的 `/resume`、`/fork`、`/compact`、`/subagents` 等斜杠命令和常见错误，并写明 OpenAI 内部 Codex 评审 100% 的 PR。

**保留理由**：官方给出的 Codex 使用方法总纲，把 AGENTS.md、配置、MCP、skills、定时任务串成一条采用路径，其他功能页只讲各自局部。

---

最佳实践

如果你刚接触 Codex 或一般的编程智能体（coding agent），这份指南会帮你更快地取得更好的结果。它涵盖了让 Codex 在 [CLI](https://learn.chatgpt.com/docs/codex/cli)、[IDE 扩展](https://learn.chatgpt.com/docs/codex/ide)和 [ChatGPT 桌面应用](https://learn.chatgpt.com/docs/app)中更有效的核心习惯，从提示词（prompt）和计划到验证、MCP、技能（skill）和定时任务。

当你不再把 Codex 当作一次性的助手，而是当作一个你可以持续配置和改进的队友时，它工作得最好。

一个有用的思考方式是：从任务所需的正确上下文开始，用 `AGENTS.md` 承载持久指引，配置 Codex 以匹配你的工作流，用 MCP 连接外部系统，把重复工作变成技能，并自动化稳定的工作流。

## 良好的首次使用：上下文与提示词

即使你的提示词并不完美，Codex 也已经足够强大、能派上用场。你常常只需最少的设置，把难题交给它，仍能得到强有力的结果。清晰的[提示词技巧](https://learn.chatgpt.com/docs/prompting)并不是获得价值所必需的，但它确实能让结果更可靠，尤其是在更大的代码库或风险更高的任务中。

如果你在一个大型或复杂的仓库中工作，最大的突破是给 Codex 提供任务所需的正确上下文，以及对你希望完成什么的清晰结构。

一个好的默认做法是在提示词中包括四件事：

- **目标：** 你想改变或构建什么？
- **上下文：** 哪些文件、文件夹、文档、示例或错误对这项任务重要？你可以用 @ 提及某些文件作为上下文。
- **约束：** Codex 应遵循哪些标准、架构、安全要求或约定？
- **完成标准：** 任务完成之前应满足什么条件，例如测试通过、行为改变或 bug 不再复现？

这有助于 Codex 保持在范围内、减少假设，并产出更容易审查的工作。

如果你可以使用 GPT-6.2 Sol，大多数任务就从它开始。对于跨越多个包的改动，请从模型选择器中选择 GPT-6.3 Astra。无论用哪个模型，都从你的客户端选择的推理强度开始。对于 GPT-6 Luna，从 **High** 开始。对于 GPT-6 Astra，从 **Light** 开始（配置中为 `low`）。可用的推理级别见[模型](https://learn.chatgpt.com/docs/models)。

- Low 用于更快、范围明确的任务
- Medium 或 High 用于更复杂的改动或调试
- Extra High 用于长时间、智能体式、推理密集的任务

为了更快地提供上下文，可以试试在 ChatGPT 桌面应用里使用语音听写，口述你希望 Codex 做什么，而不是打字输入。

## 困难任务先做计划

如果任务复杂、含糊或难以描述清楚，让 Codex 在开始编码之前先做计划。

有几种方法效果不错：

**使用计划模式：** 对大多数用户来说，这是最简单也最有效的选项。计划模式（Plan mode）让 Codex 收集上下文、提出澄清问题，并在实现之前构建更完善的计划。用 `/plan` 或 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换。

**让 Codex 访谈你：** 如果你对想要什么有大致的想法，但不确定如何描述好，就让 Codex 先问你问题。告诉它挑战你的假设，并在写代码之前把这个模糊的想法变成具体的东西。

**使用 `PLANS.md` 模板：** 对于更高级的工作流，你可以配置 Codex 遵循 `PLANS.md` 或执行计划模板，用于运行时间较长或多步骤的工作。更多细节见[执行计划指南](https://developers.openai.com/cookbook/articles/codex_exec_plans)。

## 用 `AGENTS.md` 让指引可复用

一旦某种提示词模式奏效，下一步就是不再手动重复它。这就是 [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 的用武之地。

把 `AGENTS.md` 想象成给智能体看的开放格式 README。它会自动加载到上下文中，是编码你和你的团队希望 Codex 如何在一个仓库中工作的最佳位置。

一份好的 `AGENTS.md` 涵盖：

- 仓库布局和重要目录
- 如何运行项目
- 构建、测试和 lint 命令
- 工程约定和 PR 期望
- 约束和禁止事项
- 完成的含义以及如何验证工作

CLI 中的 `/init` 斜杠命令是快速开始在当前目录中搭建一份初始 `AGENTS.md` 的命令。它是一个很好的起点，但你应该编辑其结果，使其匹配你的团队实际构建、测试、审查和发布代码的方式。

你可以在不同层级创建 `AGENTS.md` 文件：位于 `~/.codex` 的全局 `AGENTS.md` 用于个人默认值，仓库级文件用于共享标准，子目录中更具体的文件用于局部规则。如果离当前目录更近的地方有更具体的文件，那条指引会胜出。

保持实用。一份简短、准确的 `AGENTS.md` 比一份充满模糊规则的长文件更有用。从基础开始，只有在注意到重复犯错之后才添加新规则。

如果 `AGENTS.md` 开始变得太大，让主文件保持简洁，并把规划、代码审查或架构之类的内容引用到任务专用的 Markdown 文件。

当 Codex 两次犯同样的错误时，让它做一次复盘，并更新 `AGENTS.md`。这样指引能保持实用，且基于真实的摩擦。

## 配置 Codex 以保持一致

配置是让 Codex 在不同会话和不同界面中表现更一致的主要方式之一。例如，你可以为模型选择、推理强度、沙箱模式、审批策略、配置档（profile）和 MCP 设置设定默认值。

一个好的起始模式是：

- 把个人默认值放在 `~/.codex/config.toml`（ChatGPT 桌面应用中为 **Settings > Configuration > Open config.toml**）
- 把仓库特定的行为放在 `.codex/config.toml`
- 只在一次性场景中使用命令行覆盖（如果你使用 CLI）

[`config.toml`](https://learn.chatgpt.com/docs/config-file/config-basic) 是你定义持久偏好的地方，例如 MCP 服务器、多智能体设置和功能标志。配置档特定的覆盖放在单独的 `$CODEX_HOME/profile-name.config.toml` 文件中。

Codex 在操作系统层面自带沙箱，并有两个你可以控制的关键旋钮。审批模式决定 Codex 何时征求你的许可来运行命令，沙箱模式决定 Codex 能否在目录中读取或写入，以及智能体可以访问哪些文件。

如果你是编程智能体的新手，从默认权限开始。默认让审批和沙箱保持严格，然后只有在需求明确之后，才为受信任的仓库或特定工作流放宽权限。

注意 CLI、IDE 扩展和 ChatGPT 桌面应用都共享同样的配置层级。更多内容见[示例配置](https://learn.chatgpt.com/docs/config-file/config-sample)页面。

尽早针对你的真实环境配置 Codex。许多质量问题其实是设置问题，比如工作目录错误、缺少写权限、模型默认值错误，或缺少工具和连接器。

## 通过测试与审查提升可靠性

不要只停留在让 Codex 做出一项修改。需要时让它创建测试、运行相关检查、确认结果，并在你接受工作之前审查它。

Codex 可以为你执行这个循环，但前提是它知道什么叫「好」。这种指引可以来自提示词或 `AGENTS.md`。

这可以包括：

- 为改动编写或更新测试
- 运行正确的测试套件
- 检查 lint、格式化或类型检查
- 确认最终行为符合请求
- 审查 diff 中的 bug、回归或高风险模式

在 ChatGPT 桌面应用中切换 diff 面板，以在本地直接[审查改动](https://learn.chatgpt.com/docs/code-review?surface=app)。点击特定的行来提供反馈，该反馈会作为上下文送入下一次 Codex 轮次。

这里一个有用的选项是斜杠命令 `/review`，它为你提供几种审查代码的方式：

- 针对基础分支审查，进行 PR 式的审查
- 审查未提交的改动
- 审查一次提交
- 使用自定义审查指令

如果你和你的团队有一个 `code_review.md` 文件并在 `AGENTS.md` 中引用它，Codex 在审查时也能遵循那条指引。对于希望审查行为在不同仓库和贡献者之间保持一致的团队，这是一个很强的模式。

Codex 不应只是生成代码。有了正确的指令，它还能帮助**测试、检查和审查代码**。

如果你使用 GitHub Cloud，可以把 Codex 配置成对[你的 PR 运行代码审查](https://learn.chatgpt.com/docs/third-party/github)。在 OpenAI，Codex 审查 100% 的 PR。你可以启用自动审查，或者在你 @Codex 时让 Codex 按需响应并审查。

## 用 MCP 获取外部上下文

当 Codex 需要的上下文位于仓库之外时，使用 MCP。它让 Codex 连接你已经使用的工具和系统，这样你就不必不断把实时信息复制粘贴到提示词里。

[模型上下文协议](https://learn.chatgpt.com/docs/extend/mcp)（Model Context Protocol，MCP）是一个开放标准，用于把 Codex 连接到外部工具和系统。

在以下情况使用 MCP：

- 需要的上下文位于仓库之外
- 数据变化频繁
- 你希望 Codex 使用工具，而不是依赖粘贴的指令
- 你需要跨用户或项目的可重复集成

Codex 支持 STDIO 和 Streamable HTTP 服务器，并支持 OAuth。

在 ChatGPT 桌面应用中，进入 **Settings > MCP servers** 查看自定义和推荐的服务器。通常，Codex 可以帮你安装所需的服务器，你只需开口请求。你也可以在 CLI 中用 `codex mcp add` 命令添加自定义服务器，提供名称、URL 和其他细节。

只在工具能解锁真实工作流时才添加它。不要一开始就把你用到的每个工具都接进来。从一两个能明显消除你已经经常做的手动循环的工具开始，然后再扩展。

## 把可重复的工作变成技能

一旦某个工作流变得可重复，就不要再依赖长提示词或反复来回。使用[技能](https://learn.chatgpt.com/docs/build-skills)，把指令打包在一个 `SKILL.md` 文件中，并包含 Codex 应一致应用的上下文和配套逻辑。技能在 CLI、IDE 扩展和 ChatGPT 桌面应用中都能工作。

让每个技能的范围限定在一项工作上。从 2 到 3 个具体用例开始，定义清晰的输入和输出，并把描述写成说明该技能做什么以及何时使用。包含用户实际会说的触发短语类型。

不要试图预先覆盖所有边界情况。从一个有代表性的任务开始，把它做好，然后把这个工作流变成技能并持续改进。只有在能提升可靠性时才包含脚本或额外资源。

一个好的经验法则：如果你不断重复使用同一个提示词或反复纠正同一个工作流，它可能就该变成一个技能。

技能特别适合周期性工作，例如：

- 日志分诊
- 起草发布说明
- 对照检查清单进行 PR 审查
- 迁移规划
- 遥测或事故摘要
- 标准调试流程

`$skill-creator` 技能是搭建第一个版本技能的最佳起点。在你迭代期间让第一个版本留在本地。当它准备好广泛分享时，把它打包成一个[插件](https://developers.openai.com/plugins/build/plugins)。技能最重要的部分之一是描述。它应该说明技能做什么以及何时使用。

个人技能存储在 `$HOME/.agents/skills`，共享的团队技能可以签入仓库内的 `.agents/skills`。这对让新队友上手尤其有帮助。

## 用定时任务处理重复工作

一旦工作流稳定下来，你可以安排 Codex 在后台为你运行它。在 ChatGPT 桌面应用中，[定时任务](https://learn.chatgpt.com/docs/automations)让你为周期性工作选择项目、提示词、节奏和执行环境。

从 **Scheduled** 页面创建定时任务。选择项目、提示词、节奏，以及任务是在专用的 Git 工作树（Git worktree）中运行还是在你的本地环境中运行。提示词可以调用技能。更多内容见 [Git 工作树](https://learn.chatgpt.com/docs/environments/git-worktrees)。

不错的候选任务包括：

- 总结最近的提交
- 扫描可能的 bug
- 起草发布说明
- 检查 CI 失败
- 生成站会摘要
- 按计划运行可重复的分析工作流

一条有用的规则是：技能定义方法，定时任务定义时间表。如果某个工作流仍需要大量引导，先把它变成技能。一旦它变得可预测，安排定时运行就能节省时间。

不仅用定时任务执行，也用它们做反思和维护。回顾最近的对话，总结重复出现的摩擦，并随着时间改进提示词、指令或工作流设置。

<a id="organize-long-running-tasks"></a>

## 管理长时运行的对话

对话会随着时间累积上下文、决定和操作，因此管理好它们对质量有很大影响。

ChatGPT 桌面应用让你可以固定对话并创建工作树。如果你使用 CLI，这些[斜杠命令](https://learn.chatgpt.com/docs/developer-commands?surface=cli)特别有用：

- `/experimental` 切换实验性功能并添加到你的 `config.toml`
- `/resume` 恢复已保存的对话
- `/fork` 在保留原始转录的情况下创建新对话
- `/compact` 在对话变长、你想要早期上下文的摘要版本时使用。Codex 也会自动压缩对话
- `/subagents` 在当前对话的子代理线程之间切换
- `/theme` 选择语法高亮主题
- `/apps` 在 Codex 中直接使用 ChatGPT 应用
- `/status` 检查当前会话状态

每一份连贯的工作保持一个对话。如果工作仍然属于同一个问题，留在同一个对话通常更好，因为它保留了推理轨迹。只有当工作真正分叉时才 fork。

使用 Codex 的[子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)工作流，把范围有限的工作从主线程卸下。让主智能体专注于核心问题，把探索、测试或分诊之类的任务交给子代理。

## 常见错误

初次使用 Codex 时应避免的几个常见错误：

- 用持久规则塞满提示词，而不是把它们移到 `AGENTS.md` 或技能中
- 不说明如何最好地运行构建和测试命令，导致智能体看不到自己的工作
- 在多步骤和复杂任务上跳过规划
- 在你理解工作流之前就给 Codex 对你计算机的完全权限
- 不使用 Git 工作树就在同一批文件上运行实际任务
- 在手动运行尚不可靠之前就安排周期性任务
- 把 Codex 当作必须逐步盯着的东西，而不是把它与自己的工作并行使用
- 整个项目只用一个对话，而不是每个连贯成果一个对话。这会导致上下文膨胀，随时间推移结果变差
