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
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：指南面向 Codex 新用户，把 Codex 看作需要持续配置和改进的队友，按顺序介绍：提示词包含 Goal、Context、Constraints、Done when 四项；复杂任务先用 Plan mode（`/plan` 或 Shift+Tab）、让 Codex 访谈你或用 `PLANS.md`；用 `AGENTS.md` 沉淀持久指引，`/init` 可生成初版；在 `~/.codex/config.toml` 和 `.codex/config.toml` 配置模型、沙箱和审批；用测试与 `/review` 保证可靠性；用 MCP 接入外部上下文，把重复工作做成 skills，再用定时任务调度。页面还列出 CLI 的 `/resume`、`/fork`、`/compact`、`/subagents` 等斜杠命令和常见错误，并写明 OpenAI 内部 Codex 评审 100% 的 PR。

**保留理由**：官方给出的 Codex 使用方法总纲，把 AGENTS.md、配置、MCP、skills、定时任务串成一条采用路径，其他功能页只讲各自局部。

---

最佳实践

如果你是 Codex 或编程智能体的新手，这份指南能帮你更快得到更好的结果。它涵盖让 Codex 在 [CLI](https://learn.chatgpt.com/docs/codex/cli)、[IDE 扩展](https://learn.chatgpt.com/docs/codex/ide)和 [ChatGPT 桌面应用](https://learn.chatgpt.com/docs/app)中更有效的核心习惯，从提示词与规划，到验证、MCP、技能（skills）和定时任务。

把 Codex 当作一个你可以持续配置和改进的队友，而不是一次性的助手，它的表现会最好。

一个有用的思路是：先为任务提供正确的上下文，用 `AGENTS.md` 承载持久的指引，把 Codex 配置成符合你的工作流，用 MCP 连接外部系统，把重复的工作变成技能，再自动化稳定的工作流。

## 好的首次使用：上下文与提示词

Codex 已经足够强大，即使你的提示词不完美也能派上用场。你常常可以用最少的准备把一个难题交给它，仍然得到很强的结果。清晰的[提示词写法](https://learn.chatgpt.com/docs/prompting)并不是获得价值的前提，但它确实能让结果更可靠，尤其是在大型代码库或风险更高的任务中。

如果你在大型或复杂的仓库中工作，最大的突破口是为任务提供正确的上下文，并为你要完成的事情给出清晰的结构。

一个好的默认做法是在提示词中包含四件事：

- **目标（Goal）：** 你想改变或构建什么？
- **上下文（Context）：** 哪些文件、文件夹、文档、示例或错误对这个任务重要？你可以用 @ 提及某些文件作为上下文。
- **约束（Constraints）：** Codex 应该遵循哪些标准、架构、安全要求或约定？
- **完成条件（Done when）：** 任务完成之前应该满足什么，比如测试通过、行为改变，或者 bug 不再复现？

这有助于 Codex 保持在范围内、减少假设，并产出更容易评审的工作。

如果你可以使用 GPT-6.2 Sol，大多数任务从它开始。对于跨多个包的变更，在模型选择器中选择 GPT-6.2 Astra。
无论用哪个模型，都从你的客户端所选的推理强度开始。对于 GPT-6 Luna，
从 **High** 开始。对于 GPT-6 Astra，从 **Light** 开始（配置中为 `low`）。可用的推理级别见[模型](https://learn.chatgpt.com/docs/models)。

- 低（Low）用于更快、范围明确的任务
- 中（Medium）或高（High）用于更复杂的变更或调试
- 超高（Extra High）用于长时间、智能体式、推理密集的任务

为了更快地提供上下文，可以试试在 ChatGPT
  桌面应用里用语音听写，说出你想让 Codex 做什么，而不是打字输入。

## 困难任务先做规划

如果任务复杂、含糊，或者难以描述清楚，先让 Codex 规划再开始写代码。

有几种做法很有效：

**使用 Plan mode：** 对大多数用户来说，这是最简单也最有效的选项。Plan mode 让 Codex 先收集上下文、提出澄清问题，并在实现之前建立更完善的计划。用 `/plan` 或 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换。

**让 Codex 访谈你：** 如果你对自己想要什么只有个粗略的想法，但不确定怎么描述清楚，可以先让 Codex 来问你问题。告诉它挑战你的假设，在写代码之前把这个模糊的想法变成具体的东西。

**使用 PLANS.md 模板：** 对于更进阶的工作流，你可以配置 Codex 遵循 `PLANS.md` 或执行计划模板，用于运行较长或多步骤的工作。更多细节见[执行计划指南](https://developers.openai.com/cookbook/articles/codex_exec_plans)。

## 用 `AGENTS.md` 让指引可复用

一旦某种提示词模式生效，下一步就是不再手动重复它。这就是 [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 的用武之地。

把 `AGENTS.md` 看作给智能体看的开放格式 README。它会自动加载到上下文中，是把“你和你的团队希望 Codex 如何在仓库中工作”写下来的最佳位置。

一份好的 `AGENTS.md` 覆盖：

- 仓库布局和重要目录
- 如何运行项目
- 构建、测试和 lint 命令
- 工程约定和 PR 期望
- 约束和禁止事项
- 什么算完成，以及如何验证工作

CLI 中的 `/init` 斜杠命令是快速起步命令，会在当前目录搭建一份初始的 `AGENTS.md`。它是一个很好的起点，但你应该编辑结果，让它符合你们团队实际构建、测试、评审和发布代码的方式。

你可以在不同层级创建 `AGENTS.md`：位于 `~/.codex` 的全局 `AGENTS.md` 用于个人默认设置，仓库级文件用于共享标准，子目录中的更具体文件用于局部规则。如果有更具体的文件离你当前目录更近，就以那份指引为准。

保持实用。一份简短准确的 `AGENTS.md` 比一份满是笼统规则的长文件更有用。从基础开始，只有在注意到重复的错误之后才添加新规则。

如果 `AGENTS.md` 开始变得太大，就让主文件保持简洁，对于规划、代码评审或架构之类的内容，引用专门的任务级 markdown 文件。

当 Codex 第二次犯同样的错误时，让它做一次复盘，并更新
  `AGENTS.md`。这样指引能保持实用，并基于真实的摩擦。

## 为一致性配置 Codex

配置是让 Codex 在不同会话和不同界面之间表现更一致的主要方式之一。例如，你可以为模型选择、推理强度、沙箱模式、审批策略、配置档（profile）和 MCP 设置设定默认值。

一个好的起步模式是：

- 把个人默认设置放在 `~/.codex/config.toml`（在 ChatGPT 桌面应用中为 **Settings > Configuration > Open config.toml**）
- 把仓库特定的行为放在 `.codex/config.toml`
- 只在一次性场景中使用命令行覆盖（如果你用 CLI）

[`config.toml`](https://learn.chatgpt.com/docs/config-file/config-basic) 是你定义持久偏好的地方，例如 MCP 服务器、多智能体设置和功能开关。配置档特定的覆盖放在单独的 `$CODEX_HOME/profile-name.config.toml` 文件中。

Codex 自带操作系统级的沙箱，并有两个你可以控制的关键旋钮。审批模式决定 Codex 何时请求你允许运行某条命令，沙箱模式决定 Codex 能否在该目录中读写，以及智能体能访问哪些文件。

如果你是编程智能体的新手，从默认权限开始。默认把审批和沙箱收得紧一些，只有在需求明确之后，才对可信仓库或特定工作流放宽权限。

注意，CLI、IDE 扩展和 ChatGPT 桌面应用共享同一套配置层级。更多信息见[示例配置](https://learn.chatgpt.com/docs/config-file/config-sample)页面。

尽早按你的真实环境配置 Codex。很多质量问题其实是设置问题，
  比如工作目录不对、缺少写权限、模型默认值不对，或者缺少工具和连接器。

## 用测试和评审提升可靠性

不要只停留在让 Codex 做一个改动。在需要时让它创建测试、运行相关检查、确认结果，并在你接受之前评审这项工作。

Codex 可以替你完成这个循环，但前提是它知道“好”是什么样子。这份指引可以来自提示词，也可以来自 `AGENTS.md`。

这可以包括：

- 为变更编写或更新测试
- 运行正确的测试套件
- 检查 lint、格式化或类型检查
- 确认最终行为符合要求
- 评审 diff，查找 bug、回归或有风险的模式

在 ChatGPT 桌面应用中切换 diff 面板，可以直接在本地[评审
  变更](https://learn.chatgpt.com/docs/code-review?surface=app)。点击某一行来
  提供反馈，这些反馈会作为上下文喂给 Codex 的下一轮。

这里一个有用的选项是斜杠命令 `/review`，它给你几种评审代码的方式：

- 对照基准分支评审，适合 PR 风格的评审
- 评审未提交的变更
- 评审某个提交
- 使用自定义评审指令

如果你和你的团队有一个 `code_review.md` 文件，并在 `AGENTS.md` 中引用它，Codex 在评审时也能遵循那份指引。对于希望评审行为在仓库和贡献者之间保持一致的团队来说，这是一个很强的模式。

Codex 不该只是生成代码。有了正确的指令，它还能帮你**测试它、检查它、评审它**。

如果你使用 GitHub Cloud，可以设置 Codex 为你的 PR[运行代码评审](https://learn.chatgpt.com/docs/third-party/github)。在 OpenAI，Codex 评审 100% 的 PR。你可以启用自动评审，或者在你 @Codex 时让 Codex 响应式地评审。

## 用 MCP 获取外部上下文

当 Codex 需要的上下文在仓库之外时，就用 MCP。它让 Codex 连接你已经在用的工具和系统，这样你就不必反复把实时信息复制粘贴到提示词里。

[Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp)（MCP）是一个开放标准，用于把 Codex 连接到外部工具和系统。

在以下情况使用 MCP：

- 需要的上下文在仓库之外
- 数据频繁变化
- 你希望 Codex 使用工具，而不是依赖粘贴的指令
- 你需要在多个用户或项目之间建立可重复的集成

Codex 支持带 OAuth 的 STDIO 和 Streamable HTTP 服务器。

在 ChatGPT 桌面应用中，进入 **Settings > MCP servers** 查看自定义和推荐的服务器。很多时候，Codex 可以帮你安装需要的服务器。你只需要开口问。你也可以在 CLI 中使用 `codex mcp add` 命令，用名称、URL 和其他细节添加自定义服务器。

只有当某个工具能打通真实工作流时才添加它。不要一开始就把你用到的每个工具都接上。
  先从一两个能明确省掉你经常做的手工循环的工具开始，然后再扩展。

## 把重复的工作变成技能

一旦某个工作流变得可重复，就不要再依赖冗长的提示词或反复来回。用一个[技能](https://learn.chatgpt.com/docs/build-skills)把指令打包进 `SKILL.md` 文件，连同上下文和 Codex 应一致应用的支撑逻辑。技能在 CLI、IDE 扩展和 ChatGPT 桌面应用中都能用。

让每个技能聚焦于一项工作。从 2 到 3 个具体用例开始，定义清晰的输入和输出，并写好描述，说明这个技能做什么、什么时候使用。把用户实际会说的触发短语也写进去。

不要一开始就想覆盖所有边界情况。先从一个有代表性的任务开始，把它做好，然后把这个工作流变成技能，再在此基础上改进。只有当脚本或额外资源能提升可靠性时才纳入它们。

一个好的经验法则：如果你一直在重复使用同一个提示词，或者一直在纠正同一个工作流，那它多半应该变成一个技能。

技能对这类反复出现的工作特别有用：

- 日志分诊
- 起草发布说明
- 按清单评审 PR
- 迁移规划
- 遥测或事故总结
- 标准调试流程

`$skill-creator` 技能是起步搭建技能第一版的最佳起点。迭代时先让第一版留在本地。当它准备好广泛分享时，把它打包成[插件](https://developers.openai.com/plugins/build/plugins)。技能最重要的部分之一是描述。描述应该说明这个技能做什么、什么时候使用。

个人技能存放在 `$HOME/.agents/skills`，共享的团队技能
  可以签到仓库内的 `.agents/skills`。这对新成员上手
  特别有帮助。

## 用定时任务处理重复工作

一旦某个工作流稳定下来，你就可以安排 Codex 在后台替你运行它。在 ChatGPT 桌面应用中，[定时任务](https://learn.chatgpt.com/docs/automations)让你为反复出现的工作选择项目、提示词、执行频率和执行环境。

从 **Scheduled** 页面创建定时任务。选择项目、提示词、
执行频率，以及任务是在专用的 Git worktree 中运行还是在你的本地
环境中运行。提示词可以调用技能。了解更多关于
[Git worktree](https://learn.chatgpt.com/docs/environments/git-worktrees) 的信息。

合适的候选包括：

- 总结最近的提交
- 扫描可能的 bug
- 起草发布说明
- 检查 CI 失败
- 生成站会总结
- 按计划运行可重复的分析工作流

一个有用的规则是：技能定义方法，定时任务定义时间表。如果某个工作流仍然需要大量引导，先把它变成技能。一旦它可预测了，把它安排成定时任务就能省时间。

用定时任务做反思和维护，而不仅仅是执行。回顾
  最近的对话，总结反复出现的摩擦，并持续改进提示词、指令
  或工作流设置。

<a id="organize-long-running-tasks"></a>

## 组织长时间运行的对话

对话会随着时间累积上下文、决策和行动，因此管理好它们对质量有很大影响。

ChatGPT 桌面应用让你固定对话并创建 worktree。如果你用
CLI，这些[斜杠命令](https://learn.chatgpt.com/docs/developer-commands?surface=cli)特别有用：

- `/experimental`：切换实验性功能，并添加到你的 `config.toml`
- `/resume`：恢复一个已保存的对话
- `/fork`：创建一个新对话，同时保留原来的记录
- `/compact`：当对话变长，你想要早期上下文的摘要版本时使用。Codex 也会自动压缩对话
- `/subagents`：在当前对话的子智能体线程之间切换
- `/theme`：选择语法高亮主题
- `/apps`：直接在 Codex 中使用 ChatGPT 应用
- `/status`：查看当前会话状态

每个连贯的工作单元保持一个对话。如果工作仍属于同一个
问题，留在同一个对话里往往更好，因为它保留了
推理的脉络。只有当工作真正分叉时才 fork。

用 Codex 的[子智能体](https://learn.chatgpt.com/docs/agent-configuration/subagents)工作流，把
  边界明确的工作从主线程卸载出去。让主智能体专注于
  核心问题，把探索、测试或分诊之类的任务交给子智能体。

## 常见错误

刚开始使用 Codex 时要避免的几个常见错误：

- 把持久规则堆在提示词里，而不是把它们移进 `AGENTS.md` 或技能
- 不告诉智能体如何最好地运行构建和测试命令，让它看不到自己的工作结果
- 在多步骤和复杂任务上跳过规划
- 在你理解工作流之前就给 Codex 你电脑的完整权限
- 不使用 Git worktree，就在同一批文件上运行实际任务
- 在某个定时任务手动执行还不可靠时就去安排它
- 把 Codex 当作必须一步步盯着的东西，而不是让它与你自己的工作并行
- 整个项目用一个对话，而不是每个连贯的成果一个对话。这会导致上下文膨胀，时间越长结果越差
