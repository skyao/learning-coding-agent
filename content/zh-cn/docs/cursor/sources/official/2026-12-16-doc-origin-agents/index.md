---
title: "Origin 中的智能体与自动化"
linkTitle: "Origin 智能体与自动化"
date: 2026-12-16
originalTitle: "Agents and automations"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin 目前处于 early beta，Bugbot 可直接审查托管在 Origin 上的仓库 PR，无需连接账号；团队代码库的仓库初始为关闭，个人代码库在开启 Bugbot 后未调整过的仓库默认开启，审查时会在 PR 上发布名为 Grok Build / Grok Build Bugbot 的检查，也可评论 `bugbot run` 手动开始审查。Automations 可在 Origin 仓库上按新推送、PR 打开/推送或 label 变更等事件触发 cloud agent。Cloud agent 能克隆、开分支、提交并推送，在 Origin 自建仓库上打开 Origin PR，在镜像自 GitHub 的仓库上打开 GitHub PR。Grok Build 之外的编码智能体（如 Claude Code、Codex）通过 git 和 Origin CLI 接入：`origin auth login` 同时配置 git credential helper，`origin agent setup --harness claude-code` 安装 skill，skill 要求智能体在首个 `origin` 命令前运行 `origin agent prompt`。Origin MCP server 目前仅在 Agents Window 和 Grok Bot 中可用。

**保留理由**：记录 Origin 与 Bugbot、Automations、Cloud Agents 及外部编码智能体的集成方式和默认开启规则，明确外部智能体接入命令及 MCP 的可用范围。

---

智能体与自动化

> [!NOTE]
>
> Origin 目前以 early beta 发布。你可以创建仓库、使用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、打开和合并拉取请求，并与你的 Grok Build 团队共享。

Origin 可与 Bugbot、Grok Build Automations 和云智能体（cloud agents）协作，使智能体可以在你的 Origin 仓库上审查、更改和推送代码。

## Bugbot

[Bugbot](https://docs.grok.com/build/agents-window/bugbot) 审查托管在 Origin 上的仓库的拉取请求。无需连接账户：你的代码库已出现在 Bugbot 中。

1. **打开 Bugbot**

   转到 [Automations 中的 Bugbot](https://cursor.com/automations/from-cursor/bugbot)。选择拥有该代码库的团队，如果是个人代码库则选择你的个人账户。

2. **打开你的代码库**

   在 **Organizations** 下，选择 **Source** 为 **Origin** 的行。**Account** 显示你的代码库名称。

3. **开启仓库**

   为你想要审查的每个仓库开启 Bugbot。

在团队代码库上，仓库初始为关闭。无法更改 Bugbot 设置的成员会看到 **Request access**，它会请求团队管理员开启该仓库。在个人代码库上，一旦为你的账户开启 Bugbot，你未更改过的仓库即为开启状态，因此关闭你不想审查的仓库。

Bugbot 会在它审查的每个拉取请求上发布名为 **Grok Build / Grok Build Bugbot** 的检查。要手动开始审查，在拉取请求上评论 `bugbot run`。

[从 GitHub 镜像](https://docs.grok.com/build/agents-window/origin/mirror-github)的仓库不会被列出，因为它们的拉取请求留在 GitHub 上。通过 [GitHub 集成](https://docs.grok.com/build/agents-window/integrations/github)为它们设置 Bugbot。

## Automations

[Automations](https://docs.grok.com/build/agents-window/cloud-agent/automations) 按计划或在源代码管理（source-control）事件触发时运行云智能体。像对待已连接的 GitHub 或 GitLab 仓库一样，将自动化指向 Origin 仓库。

Origin 仓库的常见触发器：

* **向分支的新推送**：例如推送到 `main` 或 `master`
* **拉取请求已打开**、**拉取请求已推送**及相关 PR 事件
* **标签变更**，当标签被添加到拉取请求或从中移除时

从 [Web 应用中的 Automations](https://cursor.com/automations)、Agents Window 或 `/automate` 技能创建自动化。选择 Origin 仓库（或包含它的多仓库环境），设置触发器和提示词，然后保存并激活。

有关[计费](https://docs.grok.com/build/agents-window/cloud-agent/automations#billing)、[共享](https://docs.grok.com/build/agents-window/cloud-agent/automations#share)和完整触发器列表，见 [Automations](https://docs.grok.com/build/agents-window/cloud-agent/automations)。

## 云智能体（Cloud Agents）

[云智能体](https://docs.grok.com/build/agents-window/cloud-agent)可以针对 Origin 仓库工作：克隆、开分支、提交和推送。

在 Origin 上创建的仓库上，智能体可以打开 Origin 拉取请求。在[从 GitHub 镜像](https://docs.grok.com/build/agents-window/origin/mirror-github)的仓库上，智能体打开 GitHub 拉取请求。

像将云智能体附加到其他已连接源代码管理一样，从团队的代码库将云智能体附加到 Origin 仓库。智能体使用你 Grok Build 账户的 Origin 访问权限。

### 本地智能体

Agents Window 中的本地智能体还可以使用 [Origin CLI](https://docs.grok.com/build/agents-window/origin/cli) [创建 Origin 仓库](https://docs.grok.com/build/agents-window/origin/create-repository#create-with-a-grok-build-agent)：安装、登录、`origin repo create`、设置远程并推送。

## 其他编码智能体

Grok Build 之外的编码智能体（如 Claude Code 和 Codex）通过 git 和 Origin CLI 与 Origin 协作。在智能体运行的机器上[安装 CLI](https://docs.grok.com/build/agents-window/origin/cli)，然后登录：

```bash
origin auth login
```

登录还会配置 git 的 credential helper，因此智能体可以使用[标准 git](https://docs.grok.com/build/agents-window/origin/git)通过 HTTPS 克隆、推送和拉取 Origin 仓库。

然后为你的智能体安装 Origin 技能：

```bash
origin agent setup --harness claude-code
```

为 Codex 传入 `--harness codex`。对于任何其他智能体，`origin agent setup --print` 会打印技能，你可以将其添加到该智能体读取技能的任何位置。

该技能告诉智能体在第一个 `origin` 命令之前运行 `origin agent prompt`。该提示词是已安装 CLI 版本的指南，包含拉取请求、审查、CI 和堆叠的主题，因此智能体可以打开、审查和合并拉取请求。智能体使用你的 Origin 访问权限。有关每个选项，见 CLI 参考中的[智能体（Agents）](https://docs.grok.com/build/agents-window/origin/cli/reference/commands#agents)。

> [!NOTE]
>
> [Origin MCP 服务器](https://docs.grok.com/build/agents-window/api/origin/mcp)目前仅在 Agents Window 和 Grok Bot 中可用。

## 相关

* [Bugbot](https://docs.grok.com/build/agents-window/bugbot)
* [创建仓库](https://docs.grok.com/build/agents-window/origin/create-repository)
* [拉取请求](https://docs.grok.com/build/agents-window/origin/pull-requests)
* [Origin API](https://docs.grok.com/build/agents-window/api/origin)
