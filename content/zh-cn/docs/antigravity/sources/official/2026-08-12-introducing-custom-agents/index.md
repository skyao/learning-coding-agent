---
title: "推出自定义 agent"
linkTitle: "自定义 agent"
date: 2026-08-12
originalTitle: "Introducing custom agents"
sourceUrl: "https://antigravity.google/blog/introducing-custom-agents/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 多智能体]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：推出 Custom Agents，在 Antigravity 2.0 与 Antigravity CLI 中提供一等支持，Antigravity IDE 随后跟进。自定义 agent 是带 YAML frontmatter 的 Markdown 文件，存放在工作区的 .agents/agents/ 或用户级的 ~/.gemini/config/agents/，Markdown 正文编译进系统提示词。通过 mainAgent: true 与 subagent: true 实现执行对称性，既可被直接选作主 agent，也可作为 subagent 被协调者调用。新增 commandExecutionPolicy，设为 auto 时标准测试与编译命令可自动在后台执行，高风险命令仍需人工批准，同时可限定 tools 与 skills 子集。

**保留理由**：提供自定义 agent 的文件位置、frontmatter 字段（mainAgent/subagent/commandExecutionPolicy/model/permissionMode）与主/子对称执行机制。

---

自定义 agent（Custom Agents）

软件工程已经从编写代码行转变为编排 agent。伴随这一转变，出现了一个通过分工释放真正生产力的机会：将复杂项目拆解为专门的 agent，它们能够行动、验证并并行运行任务。

这就是我们推出**自定义 agent（Custom Agents）**的原因，它在 Antigravity 2.0 和 Antigravity CLI 中获得一等支持，Antigravity IDE 也将很快跟进。

本文将详细介绍什么是自定义 agent、如何在几秒钟内配置一个自定义 agent，以及我们为自定义 agent 提供的 Antigravity 独有关键特性。

## 什么是自定义 agent，为什么它们重要？

通用编程助手很出色，但它们存在两个主要局限：

1. **缺乏专业化**：除非你每次都解释，否则通用助手并不知道你特定项目的测试约定或依赖管理规则。
2. **上下文窗口膨胀**：把包含你所有编码规范、linter 和测试规则的庞大单体提示词加载到每一次对话中，会造成 token 预算灾难。

自定义 agent 解决了这一问题。它们是专门的、基于文件的配置，定义特定角色及其限定范围的指令、工具和约束。这能让你的活跃上下文保持干净，最大限度减少 token 开销，并为特定任务提供一个可预测的伙伴。

读到这里，你可能会想：这些问题不是已经由技能（skills）和动态子智能体（dynamic subagents）解决了吗？在很大程度上，确实如此！自定义 agent 并不取代技能和动态子智能体；它们只是为另一层优化提供更多可定制性：

- 技能通过提供额外上下文和领域指令，使自定义 agent 更加专业化。通过渐进式发现（progressive discovery），技能默认不在提示词中放入完整指令，直到需要时才读取，从而帮助缓解上下文窗口膨胀。相反，我们让 agent 根据手头工作决定是否读取完整技能。但是，如果你考虑你可能执行的所有任务所需的全部技能，那仍然是一个非常长的列表，而且仅描述本身就会占用大量上下文。自定义 agent 让你指定与当前专业化方向实际相关的技能子集。同样的思路也适用于 MCP 服务器（MCP servers）、钩子（hooks）和其他现有定制点。除此之外，自定义 agent 还允许你定制系统指令、默认工具以及 agent 循环中其他更「核心」的部分。
- 我们几个月前推出了动态子智能体，它们也在这些方面有所帮助：让主 agent 将部分工作委派给子智能体，从而不污染主 agent 的上下文。「动态」之处在于主 agent 可以指定发送给子智能体的提示词。借助自定义 agent，我们更进一步：允许主 agent 委派给一个自定义 agent，继承前面提到的特定定制，还可能包含模型和权限等其他细节。

## Antigravity 2.0 和 CLI 如今提供什么

自定义 agent 现已全面集成到可视化的 **Antigravity 2.0 桌面应用（Antigravity 2.0 Desktop App）** 和 **Antigravity CLI** 中。

与技能类似，我们采用了包含 YAML frontmatter 头的 Markdown 文件格式，从而也支持对自定义 agent 的渐进式发现。你可以把这些文件保存在本地工作区的 `.agents/agents/` 下，或保存在用户全局目录 `~/.gemini/config/agents/` 下。

将项目特定的 agent 提交到 `.agents/agents/`，会让每个检出该仓库的队友都能自动使用它们——无需手动配置，就能立即为整个团队提供标准化的工作流助手。

下面是一个简单 agent 的基础 101 蓝图（101 Blueprint）：

```
---
name: dependency-modernizer
description: Helps upgrade local packages and verify that project tests pass.
model: flash
tools:
  - view_file
  - replace_file_content
  - manage_task
  - run_command
---

# Core Instructions
You are a dependency modernizer. Your job is to check configuration files,
update target dependencies, run test suites, and verify the build passes.
```

创建一个专用 agent 只需要一个 Markdown 文件。frontmatter 告诉产品如何运行该 agent，Markdown 正文则直接编译进其系统提示词。查看[异步子智能体](https://antigravity.google/docs/subagents)文档，了解 frontmatter 支持的所有字段。

## Antigravity 自定义 agent 有何特别之处？

如果你使用过这个领域的其他工具，这种 Markdown 和 YAML frontmatter 布局看起来会非常熟悉。我们有意对齐了文件约定，让你移植现有自定义 agent 尽可能轻松。

话虽如此，这些 agent 在 Antigravity 底层运行的方式在结构上是不同的。让我们以基础的 `dependency-modernizer` 示例为基础进行扩展，突出 Antigravity 中自定义 agent 的一些独特可能性。

### 真正的对称：主 agent 与子智能体

在这个领域的其他工具中，自定义 agent 仅限于作为**子智能体**。作为用户，你与默认的主 agent 交互，由它根据 frontmatter 描述决定何时在后台派生你的工作 agent。你无法直接*以*自定义 agent 的身份启动主会话。

Antigravity 通过简单的配置标志引入了**执行对称性（execution symmetry）**：

```
# Add these to the YAML frontmatter:
mainAgent: true
subagent: true
```

启用这些标志后，你可以用两种方式运行自定义 agent：

- **作为主 agent**：你可以直接从 Antigravity 2.0 图形界面的下拉菜单选择 `dependency-modernizer`，或使用 CLI 运行它（`agy --agent dependency-modernizer`）。特定的核心指令会直接编译进系统提示词，并且你采用 frontmatter 中的所有 agent 执行参数，从而可以直接与你的自定义 agent 对话。

在 Antigravity 2.0 中直接选择并作为主 agent 运行自定义 agent

- **作为子智能体**：同一个 agent 可以像标准做法那样，被协调者（coordinator）agent 作为工具动态调用。

由协调者 agent 委派，将自定义 agent 作为子智能体执行

### 限定范围的安全策略（`commandExecutionPolicy`）

运行会执行命令行操作（如安装依赖或运行测试套件）的 agent 可能令人极其沮丧。如果安全策略过于宽松，你就有运行未经验证代码的风险；如果策略过于严格，你就会陷入不断弹出审批提示的循环。

虽然 Antigravity 和其他工具都支持基础的、全有或全无的权限级别（如 `acceptEdits` 或 `bypassPermissions`），但我们增加了一个专门的执行过滤器：

```
# Add this to the YAML frontmatter:
permissionMode: acceptEdits
commandExecutionPolicy: auto
```

设置 `commandExecutionPolicy: auto` 允许 agent 在后台自主执行标准的测试和编译命令。高风险命令（如删除文件）仍严格受人工审批限制。这让现代化工具能够在后台快速进行试错循环，而不必不断请求你批准。

### 精选技能与限定范围的工具集（`skills` 和 `tools`）

通用助手在同时配备数十个工具、MCP 服务器和全局工作区指南时，常常会出现工具混淆和上下文膨胀。

Antigravity 自定义 agent 允许你明确指定该 agent 可用的工具和领域技能的确切子集：

```
# Add these to the YAML frontmatter:
tools:
  - view_file
  - replace_file_content
  - run_command
skills:
  - skills/package-upgrade-rules
```

自定义 agent 不会让整个工作区注册的每个技能和 MCP 工具污染你的上下文窗口，而是只接收与其专业化方向相关的资产。在 `dependency-modernizer` 示例中，它可以直接访问文件编辑、命令执行以及团队特定的 `package-upgrade-rules` 技能，而排除无关工具（如浏览器自动化或数据库查询工具）。这有助于你的 agent 专注于手头的确切任务。

## 展望未来

自定义 agent 只是我们迈向覆盖产品栈每个部分的一致定制化方案的下一个步骤，让 Antigravity 能够以更高效的方式协助处理更复杂的任务。

要开始使用，请查看文档中的[自定义 agent 指南](https://antigravity.google/docs/subagents)，并在今天就在你的工作区中定义你的第一个自定义 agent。

祝编码愉快！:)
