---
title: "Agent SDK 概览"
linkTitle: "Agent SDK 概览"
date: 2026-12-02
originalTitle: "Agent SDK overview"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [产品形态, 扩展机制, 开放与价格]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Agent SDK 把 Claude Code 的工具、agent 循环和上下文管理作为 Python 和 TypeScript 库提供，用于在自己运营的进程中嵌入 agent。页面对比了 Agent SDK、Claude Code CLI、Client SDK 和 Managed Agents（Anthropic 托管的 agent harness）四种用法；其他语言可用 CLI 的 -p 与 --output-format json 以子进程方式驱动。SDK 提供内置工具、hooks、subagents、MCP、权限、会话、skills/commands/memory 和插件。未经批准，第三方开发者不得为其产品提供 claude.ai 登录或其速率限制，须使用 API key；合作伙伴品牌规范不允许使用「Claude Code」名称；使用受 Anthropic 商业条款约束。

**保留理由**：说明 SDK 与 CLI、Client SDK、Managed Agents 的分工，以及 Claude Code 能力以库形式对外暴露的范围，另有第三方认证与品牌限制。

---

Agent SDK 概览

> 以库的形式使用 Claude Code 构建生产级 AI 智能体

智能体（agent）是一种应用，它通过自行规划步骤并调用读取文件、运行命令或编辑代码的工具来完成任务。Agent SDK 把驱动 Claude Code 的同一套工具、[智能体循环（agent loop）](https://code.claude.com/docs/en/agent-sdk/agent-loop.md)和上下文管理提供给你，可用 Python 和 TypeScript 编程。

## Agent SDK 与其他 Claude 工具的对比

Agent SDK、CLI、Client SDK 和 Managed Agents 的区别在于由谁运行智能体、内置了什么，以及你如何访问它。

| 你的需求 | 使用 | 你得到什么 |
| - | - | - |
| 在你自行运营的进程中，把 Claude Code 的智能体嵌入自己的 Python 或 TypeScript 应用 | **Agent SDK** | 一个运行 Claude Code 二进制的库，带有 Claude Code 的[各项能力](#capabilities)，例如内置工具、权限、会话和 hooks。 |
| 从终端做交互式开发或运行一次性任务 | [**Claude Code CLI**](https://code.claude.com/docs/en/overview.md) | 为日常交互使用而构建的终端界面。 |
| 从自己的代码中直接调用 Claude API | [**Client SDK**](https://platform.claude.com/docs/en/cli-sdks-libraries/overview) | 从任意客户端 SDK 语言直接访问 Claude API。工具循环由你自己编写，或交给客户端 SDK 的 beta [tool runner](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner) 驱动。 |
| 由 Anthropic 托管智能体，通过 Claude API 配置 | [**Managed Agents**](https://platform.claude.com/docs/en/managed-agents/overview) | 一个托管的智能体 harness，运行智能体循环，会话位于 Anthropic 管理的云沙箱中，或你自有基础设施上的[自托管沙箱](https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes)。可从[你所用语言的 SDK](https://platform.claude.com/docs/en/managed-agents/quickstart#install-the-sdk)、`ant` CLI 或 REST API 使用。 |

若要用 Python 或 TypeScript 之外的语言驱动同一个智能体循环，可[把 CLI 作为子进程运行](https://code.claude.com/docs/en/headless.md)，使用 `-p` 标志和 `--output-format json`。

## 能力

以下 Claude Code 能力在 SDK 中可用：

| 能力 | 作用 | 了解更多 |
| - | - | - |
| 内置工具 | 读写、编辑文件，运行命令，搜索网页 | [工具参考](https://code.claude.com/docs/en/tools-reference.md) |
| Hooks | 在智能体生命周期的关键点运行自定义代码 | [Hooks](https://code.claude.com/docs/en/agent-sdk/hooks.md) |
| Subagents | 派生专门化智能体处理聚焦的子任务 | [Subagents](https://code.claude.com/docs/en/agent-sdk/subagents.md) |
| MCP | 通过 Model Context Protocol 连接外部工具和数据源 | [MCP](https://code.claude.com/docs/en/agent-sdk/mcp.md) |
| 权限 | 控制哪些工具自动运行、哪些需要批准 | [权限](https://code.claude.com/docs/en/agent-sdk/permissions.md) |
| 会话 | 在多次交互之间保持上下文，事后恢复或分叉 | [会话](https://code.claude.com/docs/en/agent-sdk/sessions.md) |
| Skills、命令与记忆 | 与 Claude Code 一样，从项目的 `.claude/` 和 `~/.claude/` 自动加载 | [Skills](https://code.claude.com/docs/en/agent-sdk/skills.md)、[命令](https://code.claude.com/docs/en/agent-sdk/skills.md#commands-in-agent-sdk-sessions)、[记忆](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md)、[配置加载](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md) |
| 插件 | 打包 skills、智能体、hooks 和 MCP 服务器，并按本地路径加载 | [插件](https://code.claude.com/docs/en/agent-sdk/plugins.md) |

## 开始使用

按照[快速开始](https://code.claude.com/docs/en/agent-sdk/quickstart.md)安装 SDK、设置 API key 并构建你的第一个智能体，一个能在现有代码中发现并修复缺陷的智能体。

> [!NOTE]
>
> 除非事先获得批准，Anthropic 不允许第三方开发者为其产品提供 claude.ai 登录或速率限制，包括基于 Claude Agent SDK 构建的智能体。请改用[快速开始](https://code.claude.com/docs/en/agent-sdk/quickstart.md)中描述的 API key 认证方式。

## 更新日志

查看 SDK 更新、缺陷修复和新功能的完整更新日志：

* **TypeScript SDK**：[查看 CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)
* **Python SDK**：[查看 CHANGELOG.md](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md)

## 报告缺陷

如果你在使用 Agent SDK 时遇到缺陷或问题：

* **TypeScript SDK**：[在 GitHub 上报告问题](https://github.com/anthropics/claude-agent-sdk-typescript/issues)
* **Python SDK**：[在 GitHub 上报告问题](https://github.com/anthropics/claude-agent-sdk-python/issues)

## 品牌规范

对于集成 Claude Agent SDK 的合作伙伴，是否使用 Claude 品牌是可选的。在你的产品中提及 Claude 时：

**允许：**

* 「Claude Agent」，下拉菜单中推荐使用
* 「Claude」，在已经标为「Agents」的菜单中使用
* 「\{YourAgentName} Powered by Claude」，前提是你已有自己的智能体名称

**不允许：**

* 「Claude Code」或「Claude Code Agent」
* 模仿 Claude Code 的、带 Claude Code 品牌的 ASCII 艺术或视觉元素

你的产品应保持自己的品牌，不应显得像 Claude Code 或任何 Anthropic 产品。关于品牌合规的问题，请联系 Anthropic [销售团队](https://www.anthropic.com/contact-sales)。

## 许可与条款

Claude Agent SDK 的使用受 [Anthropic 商业服务条款](https://www.anthropic.com/legal/commercial-terms)约束，包括当你用它驱动向自己的客户和最终用户提供的产品与服务时；但某个具体组件或依赖若按该组件 LICENSE 文件中的说明适用不同的许可，则从其约定。

## 后续步骤

这些资源涵盖更深入的技术细节和用 Agent SDK 构建的示例项目。

* [快速开始](https://code.claude.com/docs/en/agent-sdk/quickstart.md)：构建你的第一个能发现并修复缺陷的智能体
* [迁移指南](https://code.claude.com/docs/en/agent-sdk/migration-guide.md)：从 Claude Code SDK 包迁移到 Agent SDK
* [智能体循环](https://code.claude.com/docs/en/agent-sdk/agent-loop.md)：Claude 如何规划、调用工具并判断任务何时完成
* [示例智能体](https://github.com/anthropics/claude-agent-sdk-demos)：用于本地开发的演示应用
* [TypeScript SDK](https://code.claude.com/docs/en/agent-sdk/typescript.md)：完整的 TypeScript API 参考与示例
* [Python SDK](https://code.claude.com/docs/en/agent-sdk/python.md)：完整的 Python API 参考与示例
* [智能体 harness 设计](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code)：Claude Code 团队如何用动态工作流同时编排大量 subagent
