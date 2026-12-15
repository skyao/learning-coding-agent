---
title: "Codex 文档：自定义概览"
linkTitle: "自定义概览"
date: 2026-12-15
originalTitle: "Customization"
sourceUrl: "https://learn.chatgpt.com/docs/customization/overview"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制, 多智能体]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文保留了两个 <FileTree> 组件树（~/.codex/AGENTS.md 与 repo-root/AGENTS.md；my-skill 目录结构），其内容以组件参数形式存档。已翻译。

**内容摘要**：本页介绍 Codex 的五类定制层：AGENTS.md 提供持久项目指引、Memories 保存过往工作中学到的上下文、Skills 封装可复用工作流、MCP 连接外部工具与系统、Subagents 将工作委派给专职子代理，并强调它们互补而非互相替代。页面分别说明 AGENTS.md 的编写内容与更新时机、全局文件与仓库文件的优先级，Skills 的 SKILL.md 结构、scripts/references/assets 目录与渐进式披露，MCP 的 Host/Client/Server 角色及 Tools/Resources/Prompts，以及子代理按角色分工的用法。最后说明技能与 MCP 结合时可在 agents/openai.yaml 声明依赖，并给出先 AGENTS.md、再插件或技能、然后 MCP、最后子代理的搭建顺序。

**保留理由**：用一页说明 AGENTS.md、记忆、技能、MCP 和子代理之间的分工与组合方式，并给出指引文件的更新时机与上手顺序。

---

自定义

自定义是让 Codex 按照你团队的方式来工作的方法。

在 Codex 中，自定义来自几个协同工作的层次：

- **项目指引（`AGENTS.md`）** 用于持久指令
- **[记忆（Memories）](https://learn.chatgpt.com/docs/customization/memories)** 用于保存从过往工作中学到的有用上下文
- **技能（Skills）** 用于可复用的工作流和领域专业知识
- **[MCP](https://learn.chatgpt.com/docs/extend/mcp)** 用于访问外部工具和共享系统
- **[子代理（Subagents）](https://learn.chatgpt.com/docs/agent-configuration/subagents)** 用于把工作委派给专职子代理

这些层次互补而非互斥。`AGENTS.md` 塑造行为，记忆把本地上下文延续下去，技能打包可重复的流程，而 [MCP](https://learn.chatgpt.com/docs/extend/mcp) 把 Codex 连接到本地工作区之外的系统。

## AGENTS 指引

`AGENTS.md` 为 Codex 提供随你的仓库一起携带的持久项目指引，并在智能体开始工作之前生效。保持它精简。

用它来写入你希望 Codex 在某个仓库中每次都遵守的规则，例如：

- 构建和测试命令
- 评审期望
- 仓库专属约定
- 特定目录的指令

当智能体对你的代码库做出错误假设时，在 `AGENTS.md` 中纠正它们，并让智能体更新 `AGENTS.md`，使修复得以持续。把它当作一个反馈循环。

**更新 `AGENTS.md`：** 从只写重要的指令开始。把反复出现的评审反馈固化下来，将指引放在其适用的最近目录中，并在你纠正某件事时告诉智能体更新 `AGENTS.md`，让未来的会话继承这一修复。

### 何时更新 `AGENTS.md`

- **重复的错误**：如果智能体反复犯同样的错误，就添加一条规则。
- **阅读过多**：如果它找对了文件但读了太多文档，就添加路由指引（优先查看哪些目录/文件）。
- **反复出现的 PR 反馈**：如果你不止一次留下同样的反馈，就把它固化下来。
- **自动化漂移检查**：使用[定时任务](https://learn.chatgpt.com/docs/automations)运行定期检查（例如每天一次），查找指引缺口并建议在 `AGENTS.md` 中补充什么。

把 `AGENTS.md` 与强制执行这些规则的基础设施配合使用：提交前钩子（pre-commit hooks）、代码检查工具和类型检查器可以在你看到问题之前就捕获它们，让系统在预防重复错误方面变得更聪明。

Codex 可以从多个位置加载指引：你的 Codex 主目录中的全局文件（面向作为开发者的你），以及团队可以检入仓库的仓库专属文件。越接近工作目录的文件优先级越高。用全局文件来塑造 Codex 与你沟通的方式（例如评审风格、详细程度和默认设置），并让仓库文件专注于团队和代码库规则。

<FileTree
  class="mt-4"
  tree={[
    {
      name: "~/.codex/",
      open: true,
      children: [
        { name: "AGENTS.md", comment: "全局（面向作为开发者的你）" },
      ],
    },
    {
      name: "repo-root/",
      open: true,
      children: [
        { name: "AGENTS.md", comment: "仓库专属（面向你的团队）" },
      ],
    },
  ]}
/>

[用 AGENTS.md 自定义指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

## 技能

技能为 Codex 提供可复用的能力，用于可重复的工作流。技能通常是最适合可复用工作流的形式，因为它们支持更丰富的指令、脚本和参考材料，同时跨任务保持可复用。技能会被加载并对智能体可见（至少其元数据），因此 Codex 可以隐式地发现并选择它们。这使丰富的工作流随时可用，而不会在一开始就让上下文膨胀。

在本地用技能文件夹编写和迭代工作流。如果某个工作流已经有插件（plugin），先安装它以复用经过验证的方案。当你想在团队之间分发自己的工作流，或者把它与连接器一起打包时，就把它打包为[插件](https://learn.chatgpt.com/docs/build-plugins)。技能仍是编写格式；插件是可安装的分发单元。

一个技能通常是一个 `SKILL.md` 文件，外加可选的脚本、参考材料和资源。

<FileTree
  class="mt-4"
  tree={[
    {
      name: "my-skill/",
      open: true,
      children: [
        { name: "SKILL.md", comment: "必需：指令 + 元数据" },
        { name: "scripts/", comment: "可选：可执行代码" },
        { name: "references/", comment: "可选：文档" },
        { name: "assets/", comment: "可选：模板、资源" },
      ],
    },
  ]}
/>

技能目录可以包含 `scripts/` 文件夹，其中放有 Codex 作为工作流一部分调用的 CLI 脚本（例如生成种子数据或运行验证）。当工作流需要外部系统（问题跟踪器、设计工具、文档服务器）时，把技能与 [MCP](https://learn.chatgpt.com/docs/extend/mcp) 搭配使用。

`SKILL.md` 示例：

```md
---
name: commit
description: Stage and commit changes in semantic groups. Use when the user wants to commit, organize commits, or clean up a branch before pushing.
---

1. Do not run `git add .`. Stage files in logical groups by purpose.
2. Group into separate commits: feat → test → docs → refactor → chore.
3. Write concise commit messages that match the change scope.
4. Keep each commit focused and reviewable.
```

以下情况使用技能：

- 可重复的工作流（发布步骤、评审例行流程、文档更新）
- 团队专属的专业知识
- 需要示例、参考材料或辅助脚本的流程

技能可以是全局的（放在用户目录中，面向作为开发者的你），也可以是仓库专属的（检入 `.agents/skills`，面向你的团队）。当工作流适用于某个项目时，把仓库技能放在 `.agents/skills`；对于你想在所有仓库中使用的技能，使用用户目录。

| 层次   | 全局                 | 仓库                                           |
| :----- | :------------------- | :--------------------------------------------- |
| AGENTS | `~/.codex/AGENTS.md` | 仓库根目录或嵌套目录中的 `AGENTS.md`           |
| 技能   | `~/.agents/skills`   | 仓库中的 `.agents/skills`                      |

Codex 对技能采用渐进式披露（progressive disclosure）：

- 从元数据（`name`、`description`）开始以进行发现
- 仅在选中某个技能时才加载 `SKILL.md`
- 仅在需要时读取参考材料或运行脚本

技能可以被显式调用，Codex 也可以在任务与技能描述匹配时隐式选择它们。清晰的技能描述能提高触发的可靠性。

[构建技能](https://learn.chatgpt.com/docs/build-skills)

## MCP

MCP（Model Context Protocol，模型上下文协议）是连接 Codex 与外部工具和上下文提供商的标准方式。它对于远程托管的系统尤其有用，例如 Figma、Linear、GitHub，或者你团队依赖的内部知识服务。

当 Codex 需要位于本地仓库之外的能力时使用 MCP，例如问题跟踪器、设计工具、浏览器或共享文档系统。

可以这样理解：

- **Host**：Codex
- **Client**：Codex 内部的 MCP 连接
- **Server**：外部工具或上下文提供商

MCP 服务器可以暴露：

- **工具（Tools）**（操作）
- **资源（Resources）**（可读数据）
- **提示词（Prompts）**（可复用的提示词模板）

这种分离有助于你思考信任和能力边界。有些服务器主要提供上下文，而另一些则暴露强大的操作。

在实践中，MCP 与技能搭配时往往最有用：

- 技能定义工作流，并指明要使用的 MCP 工具

[模型上下文协议](https://learn.chatgpt.com/docs/extend/mcp)

## 子代理

你可以创建具有不同角色、并以不同方式提示使用工具的不同智能体。例如，一个智能体可能运行特定的测试命令和配置，而另一个拥有 MCP 服务器来获取生产日志以便调试。每个子代理都保持专注，并使用适合其工作的工具。

[子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## 技能 + MCP 结合

技能加 MCP 是一切汇聚之处：技能定义可重复的工作流，MCP 把它们连接到外部工具和系统。如果某个技能依赖 MCP，请在 `agents/openai.yaml` 中声明该依赖，让 Codex 可以自动安装并接通它（见[构建技能](https://learn.chatgpt.com/docs/build-skills)）。

## 下一步

按以下顺序搭建：

1. [用 AGENTS.md 自定义指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)，让 Codex 遵循你的仓库约定。添加提交前钩子和代码检查工具来强制执行这些规则。
2. 当可复用工作流已经存在时，安装一个[插件](https://learn.chatgpt.com/docs/plugins)。否则，创建一个[技能](https://learn.chatgpt.com/docs/build-skills)，并在想分享时把它打包为插件。
3. 当工作流需要外部系统（Linear、GitHub、文档服务器、设计工具）时，使用 [MCP](https://learn.chatgpt.com/docs/extend/mcp)。
4. 当你准备把嘈杂或专门化的任务委派给子代理时，使用[子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)。
