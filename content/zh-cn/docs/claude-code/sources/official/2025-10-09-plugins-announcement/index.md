---
title: "用插件定制 Claude Code"
linkTitle: "Claude Code 插件"
date: 2025-10-09
originalTitle: "Customize Claude Code with plugins"
sourceUrl: "https://claude.com/resources/articles/claude-code-plugins"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 功能更新, 发布]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。已翻译。

**内容摘要**：插件是打包和分享 Claude Code 定制的轻量方式，可包含 slash commands、subagents、MCP servers 和 hooks 的任意组合。通过 /plugin 命令在 Claude Code 内安装，进入公开 beta，可按需开关，关闭不用的插件以减少系统提示词上下文和复杂度。任何人都可以创建并托管插件市场（marketplace）：只需一个带有 .claude-plugin/marketplace.json 的 git 仓库、GitHub 仓库或 URL，用 /plugin marketplace add 添加。文中列出的用例包括统一团队规范、支持开源用户、共享工作流、通过 MCP 连接内部工具；社区例子有一位工程师维护的 80 多个专门 sub-agent。插件在终端和 VS Code 中均可使用。

**保留理由**：说明插件作为 Claude Code 统一扩展打包格式的组成、分发方式（marketplace.json）和设计动机，是研究扩展机制的官方入口资料。

---

用插件定制 Claude Code

### 用插件分享你的 Claude Code 配置

斜杠命令（slash commands）、智能体、MCP 服务器和 [hooks](https://claude.com/resources/articles/how-to-configure-hooks) 都是可用来定制 Claude Code 体验的扩展点。随着我们陆续推出这些功能，我们看到用户构建出越来越强大的配置，并希望与队友和更广泛的社区分享。我们构建插件正是为了让这件事更容易。

插件是一种轻量的方式，用来打包并分享以下任意组合：

- **斜杠命令**：为常用操作创建自定义快捷方式
- **子智能体（subagents）**：安装为专门开发任务而构建的智能体
- **MCP 服务器**：通过模型上下文协议连接工具和数据源
- **Hooks**：在 Claude Code 工作流的关键节点定制其行为

你可以直接在 Claude Code 内使用 `/plugin` 命令安装插件，该功能现已进入公开 beta。插件被设计为可按需开关。在需要特定能力时启用，不需要时禁用，以减少系统提示词上下文和复杂度。

![展示 Claude Code 插件菜单的产品截图](images/img-01-80f22c.png)

今后，插件将成为我们打包和分享 Claude Code 定制的标准方式，随着我们增加更多扩展点，我们会持续演进这一格式。

### 用例

插件帮助你围绕一套共享的最佳实践来标准化 Claude Code 环境。常见的插件用例包括：

- **落实标准：** 工程负责人可以用插件确保代码审查或测试工作流运行特定的 hooks，从而在团队中保持一致
- **支持用户**：例如，开源维护者可以提供斜杠命令，帮助开发者正确使用他们的包
- **分享工作流：** 构建提升生产力工作流（如调试配置、部署流水线或测试框架）的开发者可以轻松与他人分享
- **连接工具：** 需要通过 MCP 服务器连接内部工具和数据源的团队，可以使用采用相同安全与配置协议的插件来加速这一过程
- **打包定制：** 框架作者或技术负责人可以为特定用例打包多个协同工作的定制

### 插件市场

为了更便于分享这些定制，任何人都可以构建并托管插件，以及创建插件市场（plugin marketplace）——由他人策划的集合，其他开发者可以在其中发现并安装插件。

你可以用插件市场与社区分享插件、在整个组织内分发已批准的插件，并在现有方案基础上应对常见的开发挑战。

要托管一个插件市场，你只需要一个 git 仓库、GitHub 仓库或 URL，其中包含格式正确的 `.claude-plugin/marketplace.json` 文件。详情请参阅我们的文档。

要使用某个插件市场中的插件，运行 `/plugin marketplace add user-or-org/repo-name`，然后用 `/plugin` 菜单浏览并安装插件。

### 发现新的插件市场

插件市场放大了我们社区已经形成的最佳实践，而社区成员正走在前列。例如，工程师 Dan Ávila 的[插件市场](https://www.aitmpl.com/plugins)提供用于 DevOps 自动化、文档生成、项目管理和测试套件的插件，而工程师 Seth Hobson 在他的 [GitHub 仓库](https://github.com/wshobson/agents)中整理了 80 多个专门的子智能体，让开发者可以通过插件即时使用。

你也可以看看我们开发的几个[示例插件](https://github.com/anthropics/claude-code)，涵盖 PR 审查、安全指引、[Claude Agent SDK](https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk) 开发，甚至还有一个用于创建新插件的元插件。

### 开始使用

插件现已在所有 Claude Code 用户中进入公开 beta。用 `/plugin` 命令安装，它们就能在你的终端和 VS Code 中工作。

查看我们的文档来[开始使用](https://docs.claude.com/en/docs/claude-code/plugins-reference)、[构建你自己的插件](https://docs.claude.com/en/docs/claude-code/plugins)，或[发布插件市场](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)。想看看插件的实际效果，可以试试我们用开发 Claude Code 的这个多智能体工作流：

`/plugin marketplace add anthropics/claude-code`

```
/plugin marketplace add anthropics/claude-code
```

```
/plugin install feature-dev
```
