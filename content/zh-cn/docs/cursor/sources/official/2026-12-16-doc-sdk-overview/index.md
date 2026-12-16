---
title: "Agent SDK 概览"
linkTitle: "Agent SDK 概览"
date: 2026-12-16
originalTitle: "Agent SDK"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent SDK 可用代码定义、测试、评估和部署智能体，底层使用支撑 Bugbot、Security Review、Approval Bot 和 Rollouts 的 Grok Build SDK harness。智能体行为由一组 Markdown 和 TypeScript 文件定义，把确定性代码与模型判断结合起来。使用前需 Node 22.13 或更新版本，运行 `npm install --global @grok/agent-sdk`；该包此前名为 `@cursor/bdk`。安装后可用 `agent-sdk init ./my-bot`、`agent-sdk dev` 等命令初始化并本地运行项目；文档还对比了 Grok Build Automations、Grok Bot 与 Agent SDK，并说明提示和确定性代码钩子由你编写，托管或自建基础设施提供触发器、模型路由、评估、MCP 连接、沙箱、部署和存储等。

**保留理由**：记录了 Agent SDK 的定位、与其他智能体产品的区别、Node 版本门槛、包名变更和项目脚手架命令。

---

Agent SDK

Agent SDK 让你以代码形式定义、测试、评估和部署智能体。它使用 Grok Build SDK harness，后者支撑 Bugbot、Security Review、Approval Bot 和 Rollouts。

智能体的行为定义在一个由 Markdown 和 TypeScript 文件组成的文件夹中，把确定性代码与模型判断结合起来。Agent SDK 让构建有用的智能体变得容易，提供 API 以便在 Slack、拉取请求（pull request）、issue 跟踪器、Grok Build 以及其他你完成工作的地方进行交互。

部署智能体后，打开[已部署智能体（Deployed Agents）](https://grok.com/dashboard/cloud-agents/deployed-agents)进行管理。

## 用你的编程智能体开始

把下面这段提示粘贴到你的编程智能体中。它会安装 CLI，询问你的智能体用途，搭建并检查第一个项目，并告诉你如何测试和部署它。

```text
Set up my first Agent SDK project.

Read https://docs.grok.com/build/agents-window/agent-sdk.md. Add .md to any page under
https://docs.grok.com/build/agents-window/agent-sdk/ to read it as Markdown.

1. Check that Node is 22.13 or newer, then run:
   npm install --global @grok/agent-sdk
2. Follow the agent-sdk-create-agent skill at
   "$(npm root -g)/@grok/agent-sdk/skills/create-agent/SKILL.md".
3. Do not deploy or push until I ask. End by telling me what the agent
   does, how to test it locally, and how to deploy it.
```

## 为什么选择 Agent SDK

你的指令、工具和评估（eval）都是像代码其余部分一样被审查、测试和版本化的文件。你编写指令和工具，Grok Build 运行调用它们的模型循环。

## 何时使用 Agent SDK

| | Grok Build Automations | Grok Bot | Agent SDK |
| - | - | - | - |
| **你定义** | 在 dashboard 中定义提示、模型和触发器 | 在应用中定义指令、技能和连接的工具 | 一个带版本的 Markdown 和 TypeScript 项目 |
| **运行位置** | Grok Build 托管 | Grok Build 托管 | Grok Build 托管或你的基础设施 |
| **选择它的时机** | 任务适合定时或事件触发 | 你想不写代码配置并与智能体对话 | 你希望在模型判断周围加上团队可以做版本控制、审查、测试和爬坡（hillclimb）的代码 |

## 开始使用

安装 `@grok/agent-sdk`，然后搭建并运行一个项目。该包此前名为 `@cursor/bdk`。

```bash
npm install --global @grok/agent-sdk
agent-sdk init ./my-bot
cd my-bot
agent-sdk dev
```

[项目布局](https://docs.grok.com/build/agents-window/agent-sdk/reference/project-layout)解释 `bot/` 下的每个文件夹。

## 后续步骤

* [逐步构建你的第一个 PR 审查智能体](https://docs.grok.com/build/agents-window/agent-sdk/quickstart)。
* 从[审查或分诊模板](https://docs.grok.com/build/agents-window/agent-sdk/templates/reviews)或[所有者策略批准器（owners-policy approver）](https://docs.grok.com/build/agents-window/agent-sdk/templates/agentic-owners)开始。
* 把 [Grok Build Automation](https://docs.grok.com/build/agents-window/agent-sdk/guides/convert-automation) 转换为 Agent SDK 项目。
* 借助编程智能体[用智能体构建智能体](https://docs.grok.com/build/agents-window/agent-sdk/building-with-agents)。
* 在 [CLI 参考](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli)中查找命令，在 [Access](https://docs.grok.com/build/agents-window/agent-sdk/reference/access) 中查看已部署智能体的角色。

## 架构

\[图：Agent SDK 架构]

你以代码形式提供智能体：提示为 .md 或 .ts 文件，以及确定性代码钩子（code hooks）。Grok Build 托管或你的基础设施提供源代码管理、issue 跟踪器和 Slack 触发器；模型路由；评估；MCP 连接；会话、模型循环、subagent 和工具调用；密钥管理；沙箱；部署；以及存储和产物。
