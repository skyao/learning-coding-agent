---
title: "Codex 文档：从其他智能体导入"
linkTitle: "从其他智能体导入"
date: 2026-12-15
originalTitle: "Import from another agent"
sourceUrl: "https://learn.chatgpt.com/docs/import"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文的导入项映射表按 Markdown 表格保留；Illustration 行保留为文字说明，未配图。已翻译。

**内容摘要**：Import 流程用于把另一个 agent 的 instructions、settings、skills、plugins、projects 和 recent work 导入 ChatGPT 桌面 app 或 Codex CLI；桌面 app 可从 Claude Code、Claude Cowork 或 Cursor 导入，Codex CLI 可从 Claude Code 或 Cursor 导入。导入不会改变或删除现有的 agent 设置。桌面 app 在 Settings > Import 中开始导入，并可打开自动更新使导入内容与原 agent 保持同步、查看导入历史；Codex CLI 在空闲会话输入 /import，最多从最近 30 天内导入 50 个聊天。原文列出导入项与目标位置对应表，例如 Instruction files 对应 AGENTS.md、settings.json 对应 config.toml、Slash commands 对应 Skills、Subagents 对应 Codex subagents；导入后需复核导入 skills 和 agents 的工具限制或权限、自定义认证的 MCP 设置、行为可能变化的 hooks、插件以及依赖参数的 prompt templates 等。

**保留理由**：该页是 Codex 官方对从其他 coding agent 导入配置与近期工作的说明，包含支持的来源、数量限制、条目映射表及导入后复核事项。

---

从其他智能体导入

使用导入流程，把另一个智能体的指令、设置、技能、插件、项目和近期工作带入 ChatGPT 桌面应用或 Codex CLI。桌面应用可以从 **Claude Code**、**Claude Cowork** 或 **Cursor** 导入。Codex CLI 可以从 **Claude Code** 或 **Cursor** 导入。

桌面应用会直接导入受支持的项目，并让你完成需要授权的已导入插件或连接的设置。你还可以通过自动更新让已导入的工作保持同步。

导入不会更改或删除你现有的智能体设置。

> 插图：ChatGPT 导入界面，用于选择要从哪些其他 AI 应用导入。

## 开始导入

### 在桌面应用中导入

<WorkflowSteps>

1. 在 ChatGPT 桌面应用中，打开 **Settings > Import**。如果 **Import** 还不是可用的设置分区，请打开 **General** 并找到 **Import other agent setup**。
2. 选择 **Import**。
3. 选择你想要从中导入的智能体，然后选择 **Continue**。
4. 在 **Select items to import** 中选择要带入的内容，然后选择 **Continue**。
5. 导入完成后，打开一个已导入的项目或聊天以继续工作。

</WorkflowSteps>

### 让导入的工作保持同步

在 ChatGPT 桌面应用中，打开 **Settings > Import** 并开启自动更新，使导入的工作与原始智能体保持同步。你也可以在同一个设置分区中查看导入历史。

### 在 Codex CLI 中导入

1. 在一个空闲的 Codex CLI 会话中输入 `/import`。
2. 选择 **Claude Code** 或 **Cursor**。
3. 选择你想要导入的受支持的设置、项目文件和近期聊天。
4. 检查导入的配置，然后在 Codex 中继续工作。

Codex CLI 最多从最近 30 天内导入 50 个聊天。当连接到本地守护进程或远程服务器时，Codex 会在该服务器上查找用户设置和近期聊天。如果当前项目目录可用，它也会检查该目录。见 [CLI 斜杠命令](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-import-claude-code-or-cursor-setup-with-import)。

> 插图：ChatGPT 导入界面，用于选择要导入的设置、项目和近期聊天。

## 导入的工作方式

导入流程会同时检查你的用户级设置和你已有的项目。用户级设置来自你机器上的文件。项目级设置来自你选择的仓库和文件夹中的文件。

导入时，ChatGPT 会：

1. 检测受支持的设置和近期工作。
2. 导入你选择的项目。
3. 保持你现有的智能体设置不变。
4. 检查导入的插件或连接是否仍需要设置。
5. 当你需要完成设置时，显示一张状态卡片。

## ChatGPT 可以导入的内容

| 导入项                     | 目标位置                                             |
| --------------------------------- | ------------------------------------------------------- |
| 指令文件                 | [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md)     |
| `settings.json`                   | [`config.toml`](https://learn.chatgpt.com/docs/config-file/config-basic)        |
| 技能（Skills）                            | [技能](https://learn.chatgpt.com/docs/build-skills)                           |
| 插件                           | 插件                                                 |
| 现有项目文件夹          | 使用相同文件夹的项目                         |
| 来自 Claude Code 的项目记忆 | [记忆](https://learn.chatgpt.com/docs/customization/memories)               |
| 最近 30 天内的聊天       | ChatGPT 聊天                                           |
| MCP 服务器配置          | [Codex MCP 配置](https://learn.chatgpt.com/docs/extend/mcp)            |
| 钩子（Hooks）                             | [Codex 钩子](https://learn.chatgpt.com/docs/hooks)                             |
| 斜杠命令                    | [技能](https://learn.chatgpt.com/docs/build-skills)                           |
| 子智能体（Subagents）                         | [Codex 子智能体](https://learn.chatgpt.com/docs/agent-configuration/subagents) |

## 导入后完成设置

导入完成后，应用会在左下角显示一张状态卡片。如果导入的插件或连接仍需要设置，卡片会指出这一点。

当应用标出某个需要注意的项目时，选择 **Finish** 并按照提示完成设置。

## 导入后需要检查的内容

在依赖导入的设置之前，请检查它们，尤其是：

- 导入的技能和智能体中的工具限制或权限。
- 使用自定义认证、请求头、环境变量或传输方式的 MCP 服务器设置。你可能需要重新登录。
- 导入后行为可能有所不同的钩子。
- 需要手动跟进的插件、市场（marketplaces）或其他设置。
- 依赖参数、shell 插值或文件路径占位符的提示词模板或命令式提示词。

## 导入之后

导入完成后，打开你导入的某个项目，并从那里继续工作。关于如何开始下一项任务，见 [ChatGPT 入门](https://learn.chatgpt.com/docs/get-started-with-chatgpt)。
