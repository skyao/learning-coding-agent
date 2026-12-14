---
title: "Agent Skills"
linkTitle: "Agent Skills"
date: 2026-12-13
originalTitle: "Agent skills"
sourceUrl: "https://docs.grok.com/build/agents-window/skills"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Agent Skills 是可移植、可版本控制的文件包，用来教 agent 完成领域任务，可附带脚本、模板与参考资料并按需加载以节省上下文。Grok Build 启动时从 skill 目录自动发现 skill，agent 自行判断相关性；也可在聊天里用 `/` 手动调用（只作用一条消息），或用 `Option+Enter` / `Alt+Enter` 变成整场会话生效的 Custom Mode。项目级读 `.agents/skills/` 与 `.cursor/skills/`，用户级读 `~/.agents/skills/` 与 `~/.cursor/skills/`，并兼容 `.claude/skills/`、`.codex/skills/`。每个 skill 是含 `SKILL.md` 的文件夹，frontmatter 必填 `name`（须与父文件夹同名）与 `description`，可选 `paths`、`disable-model-invocation` 等字段。

**保留理由**：说明 skill 的发现顺序、生效范围与渐进加载方式，以及「自动判断 vs 显式调用 vs 常驻模式」三种进入上下文的途径，是理解其扩展点与上下文成本的关键一页。

---

Agent Skills

> [!NOTE]
> 在另一个界面上
>
> 本页介绍 Agents Window。终端界面的对应内容见[终端界面中的 Skills、plugins 与 marketplaces](/build/features/skills-plugins-marketplaces)。

Agent Skills 是一个开放标准，用来以专门能力扩展 AI agent。Skills 把领域特定的知识与工作流打包，agent 可以用它们执行特定任务。

## 什么是 skills？

skill 是一个可移植、可版本控制的包，教 agent 如何执行领域特定的任务。Skills 可以包含脚本、模板和参考资料，agent 可以用自己的工具按这些内容行动。

**可移植**——Skills 可在任何支持 Agent Skills 标准的 agent 上工作。

**可版本控制**——Skills 以文件形式存储，可以在你的仓库中跟踪。

**可操作**——Skills 可以包含脚本、模板和参考资料，agent 用自己的工具按它们行动。

**渐进加载**——Skills 按需加载资源，保持上下文用量高效。

## skills 如何工作

Grok Build 启动时，会从 skill 目录自动发现 skills，并让 Agent 可以使用它们。agent 会看到可用的 skills，并根据上下文自行判断它们何时相关。

也可以在 Agent 聊天中输入 `/` 并搜索 skill 名来手动调用 skill。这样调用的 skill 只附着到一条消息。要让一个 skill 在整场会话中保持开启，把它作为自定义模式（Custom Mode）使用：按 `Option+Enter` / `Alt+Enter`（Mac）或 `Alt+Enter`（Windows）。见[自定义模式](/build/agents-window/agent/prompting#custom-modes)。

## Grok Build 内置 skills

Grok Build 包含一小套内置 skills，用来改善你的日常工作流。这些 skills 由 Grok Build 管理，与你自行添加的 skills 一起出现。

| Skill | 作用 |
|-------|--------------|
| `/automate` | 创建由定时计划、Slack 消息、GitHub 事件和其他来源触发的 Grok Build 自动化（Automations）。 |
| `/autopilot` | 监视一个 pull request，处理反馈、冲突、失败的检查与后续工作。 |
| `/canvas` | 创建在对话旁渲染的交互式 React 产物。 |
| `/create-hook` | 为 agent 生命周期事件创建 Grok Build hooks 并更新 `hooks.json`。 |
| `/create-rule` | 创建具有合适作用范围和指令的 Grok Build rules。 |
| `/create-skill` | 创建 Agent Skills，包括其结构和 `SKILL.md` 文件。 |
| `/create-subagent` | 创建具有聚焦角色和委派指令的自定义 subagent。 |
| `/cursor-blame` | 调查由 AI 编写的改动，以及产生这些改动的提示词。 |
| `/loop` | 按指定间隔重复运行一个提示词或 skill。 |
| `/migrate-to-skills` | 把符合条件的动态 rules 和斜杠命令转换为 Agent Skills。 |
| `/review` | 选择并运行合适的代码审查 agent。 |
| `/review-bugbot` | 用 Bugbot 审查代码中可能的 bug 和回归。 |
| `/review-security` | 用 Security Review 审查代码中的安全漏洞。 |
| `/sdk` | 帮你用 Grok Build SDK 构建应用与集成。 |
| `/shell` | 把提供的文本作为字面的 shell 命令运行。 |
| `/split-to-prs` | 把大的改动拆成更小的 pull request。 |
| `/update-cursor-settings` | 找到并更新相应的 Grok Build 或 VS Code 设置。 |

在 Agent 聊天中输入 `/` 并选择名称，即可运行任意内置 skill。当你的请求明显符合某些内置 skill 的用途时，Agent 也可能自动使用它们。

## Skill 目录

### 各个界面在哪里查找 skills

| | Agents Window | 终端界面 |
|---|---|---|
| 项目 | `.agents/skills/` 和 `.cursor/skills/` | `./.grok/skills/`、plugin skills，以及 `[skills] paths` |
| 用户 | `~/.agents/skills/` 和 `~/.cursor/skills/` | `~/.grok/skills/` 和 `~/.agents/skills/` |

`~/.agents/skills/` 是两个界面都会读取的唯一目录，所以想让一个 skill 在两个界面中都能用时，把它放在那里。

Skills 会从下列位置自动加载：

| 位置 | 作用范围 |
|----------|-------|
| `.agents/skills/` | 项目级 |
| `.cursor/skills/` | 项目级 |
| `~/.agents/skills/` | 本机上的用户级（全局） |
| `~/.cursor/skills/` | 本机上的用户级（全局） |

> [!NOTE]
>
> 放在 `~/.cursor/skills/` 中的用户级 skills 会留在你的机器上，直到你把它们[同步给 Cloud Agents](#use-personal-skills-with-cloud-agents) 或[发布到你的团队](/build/agents-window/plugins#publish-a-skill-to-your-team)。Grok Build 不会把 `~/.agents/skills/` 或未同步的本地 skills 复制到 Cloud Agents 或 Agents Window 的远程 SSH 会话。已同步的 skills 也能到达运行在[自托管 worker](/build/agents-window/cloud-agent/self-hosted/pool) 上的 Cloud Agents。

自托管 worker 也会读取它自己主目录中的 skill 文件夹，例如 worker 机器上的 `~/.cursor/skills/`。agent 可以使用那些 skills，worker 的 `~/.cursor/skills/` 中的 skills 会出现在 `/` 菜单中。worker 的 `~/.agents/skills/` 中的 skills 不会出现在菜单中。见[各个界面从你的主目录读取什么](/build/agents-window/customize-cursor#what-each-surface-reads-from-your-home-folder)。

为了兼容，Grok Build 也会从 Claude 和 Codex 的目录加载 skills：`.claude/skills/`、`.codex/skills/`、`~/.claude/skills/` 和 `~/.codex/skills/`。

每个 skill 应是一个包含 `SKILL.md` 文件的文件夹：

```text
.agents/
└── skills/
    └── my-skill/
        └── SKILL.md
```

Skills 还可以包含可选的脚本、参考资料和资源目录：

```text
.agents/
└── skills/
    └── deploy-app/
        ├── SKILL.md
        ├── scripts/
        │   ├── deploy.sh
        │   └── validate.py
        ├── references/
        │   └── REFERENCE.md
        └── assets/
            └── config-template.json
```

### 嵌套的 skill 目录

Skill 目录可以组织成子目录。按类别、团队或领域把相关的 skills 分组时，这很有用。Grok Build 会递归遍历 skills 根目录，拾取它找到的每个 `SKILL.md`：

```text
.cursor/
└── skills/
    ├── shipping/
    │   ├── land-it/
    │   │   └── SKILL.md
    │   └── careful-merge-conflicts/
    │       └── SKILL.md
    ├── debugging/
    │   └── using-datadog-mcp/
    │       └── SKILL.md
    └── workflow/
        └── tdd/
            └── SKILL.md
```

类别文件夹纯粹是组织用的。skill 的身份来自包含 `SKILL.md` 的那个文件夹（这里是 `land-it`、`tdd` 等），而不是父级类别。

Grok Build 也会发现嵌套的项目子目录中的 skills。仓库内任意位置的 `.cursor/skills/`（或 `.agents/skills/`）文件夹都会被拾取，因此 monorepo 可以把 skills 与它们适用的包放在一起：

```text
my-monorepo/
├── .cursor/skills/         # repo-wide skills
│   └── land-it/SKILL.md
└── apps/
    └── web/
        └── .cursor/skills/  # app-specific skills
            └── deploy-web/SKILL.md
```

嵌套项目目录中的 skills 会自动限定到该目录内的文件。在上面的例子里，只有当 agent 处理 `apps/web/` 下的文件时，`deploy-web` 才会出现，而仓库级 `.cursor/skills/` 中的 skills 在任何地方都可用。这与 [`paths` 前置元数据字段](#scoping-a-skill-to-specific-files)类似——你不需要为嵌套的 skill 设置 `paths` 来把它限定到自己的目录。

## SKILL.md 文件格式

每个 skill 定义在一个带 YAML 前置元数据（frontmatter）的 `SKILL.md` 文件中：

```text
---
name: my-skill
description: Short description of what this skill does and when to use it.
---

My Skill

Detailed instructions for the agent.

## When to Use

- Use this skill when...
- This skill is helpful for...

## Instructions

- Step-by-step guidance for the agent
- Domain-specific conventions
- Best practices and patterns
- Use the ask questions tool if you need to clarify requirements with the user
```

### 前置元数据字段

| 字段 | 必填 | 说明 |
|-------|----------|-------------|
| `name` | 是 | skill 标识符。只能用小写字母、数字和连字符。必须与父文件夹同名。 |
| `description` | 是 | 描述该 skill 做什么、何时使用。agent 用它判断相关性。 |
| `paths` | 否 | 把 skill 限定到匹配文件的 glob 模式。接受逗号分隔的字符串或列表。设置后，只有当 agent 处理匹配的文件时该 skill 才会出现。 |
| `disable-model-invocation` | 否 | 设为 `true` 时，只有通过 `/skill-name` 显式调用才会包含该 skill。agent 不会根据上下文自动应用它。 |
| `icon` | 否 | 当该 skill 用作[自定义模式](/build/agents-window/agent/prompting#custom-modes)时，徽章上显示的图标。默认为闪电图标。 |
| `color` | 否 | 当该 skill 用作自定义模式时的徽章颜色。取 `default`、`green`、`cyan`、`blue`、`purple`、`magenta`、`orange`、`yellow`、`red` 或 `brand` 之一。 |
| `metadata` | 否 | 用于附加元数据的任意键值映射。 |

在 [Cloud Agents](/build/agents-window/cloud-agent) 中，如果某个 skill 的 `SKILL.md` 无法读取、前置元数据无法解析或没有 `description`，运行中会显示一条警告并指明该 skill。没有描述时，agent 不太可能自行挑中该 skill，但你仍可按名称调用它。

## 把 skill 限定到特定文件

用 `paths` 字段把 skill 限定到匹配一个或多个 glob 模式的文件。这样只有当 agent 正在读取或编辑匹配的文件时，该 skill 才会呈现给它。这可以让针对特定文件的指引不进入无关工作的上下文。

```text
---
name: react-component-patterns
description: Conventions for writing React components in this codebase.
paths:
  - "**/*.tsx"
  - "packages/ui/**/*.ts"
---

React component patterns

...
```

你也可以传入单个逗号分隔的字符串：

```text
---
name: python-style
description: Style rules for Python files.
paths: "**/*.py, scripts/**/*.py"
---
```

模式遵循标准 glob 语法。对于应当无论打开哪些文件都保持可用的 skill，把 `paths` 留空不设。

> [!NOTE]
>
> 旧的 `globs` 字段仍作为较老 skill 的回退被接受，但新的 skills 应使用 `paths`。

## 关闭自动调用

默认情况下，当 agent 判定 skills 相关时会自动应用它们。设置 `disable-model-invocation: true` 可让 skill 表现得更像传统的斜杠命令：只有你在聊天中显式输入 `/skill-name` 时，它才会被包含进上下文。

## 把 skill 用作自定义模式

任何带有合法前置元数据块的 skill 都可以支撑一个[自定义模式](/build/agents-window/agent/prompting#custom-modes)，从而让该 skill 在整场会话中留在上下文里。激活的模式会在聊天输入框中显示一个徽章。用可选的 `icon` 和 `color` 前置元数据字段为它设置样式：

```text
---
name: tdd
description: Test-driven development playbook for this repo.
icon: beaker
color: green
---
```

图标来自 Grok Build 的图标集，名称比如 `code`、`terminal`、`bug`、`git-branch`、`book-open`、`beaker`、`shield` 和 `rocket`。无法识别的图标或颜色回退为默认徽章，即闪电图标。

## 在 skill 中包含脚本

Skills 可以包含一个 `scripts/` 目录，里面是 agent 可以运行的可执行代码。在 `SKILL.md` 中用相对 skill 根目录的路径引用脚本。

```text
---
name: deploy-app
description: Deploy the application to staging or production environments. Use when deploying code or when the user mentions deployment, releases, or environments.
---

Deploy App

Deploy the application using the provided scripts.

## Usage

Run the deployment script: `scripts/deploy.sh <environment>`

Where `<environment>` is either `staging` or `production`.

## Pre-deployment Validation

Before deploying, run the validation script: `python scripts/validate.py`
```

agent 会读这些指令，并在 skill 被调用时执行所引用的脚本。脚本可以用任何语言编写——Bash、Python、JavaScript，或 agent 实现所支持的任何其他可执行格式。

> [!NOTE]
>
> 脚本应自包含、包含有用的错误信息，并妥善处理边界情况。

## 可选目录

Skills 支持这些可选目录：

| 目录 | 用途 |
|-----------|---------|
| `scripts/` | agent 可以运行的可执行代码 |
| `references/` | 按需加载的附加文档 |
| `assets/` | 模板、图片或数据文件等静态资源 |

让主 `SKILL.md` 保持聚焦，把详细的参考资料移到单独的文件里。这样上下文用量更高效，因为 agent 会渐进加载资源——只在需要时加载。

## 查看 skills

要查看已发现的 skills，打开侧边栏中的 **Customize**，进入 **Skills**。从 plugins 或你的项目安装的 skills 会与 rules 一起出现在 **Agent Decides** 区域。

## 在 Cloud Agents 中使用个人 skills

`~/.cursor/skills/` 中的个人 skills 在你的本机上运行。打开 **Sync Skills for Cloud Agents**，就能把同样的 skills 用于 [Cloud Agents](/build/agents-window/cloud-agent)。

已同步的 skills 只对你自己可见，不会与团队共享。

已同步的 skills 会在你自己启动的 Cloud Agents 中加载，包括 Grok Build 的 VM 和[自托管 worker](/build/agents-window/cloud-agent/self-hosted) 上的。[Automation](/build/agents-window/cloud-agent/automations) 运行不会加载它们，包括设为[以 **Me** 运行](/build/agents-window/cloud-agent/automations#run-as)的自动化。要给自动化提供 skill，把它加到仓库的 `.cursor/skills/` 文件夹中。

### 同步你的 skills

1. 打开 **Settings → Agents**。
2. 在 **Context and Tools** 下打开 **Sync Skills for Cloud Agents**。
3. 确认。Grok Build 会把 `~/.cursor/skills/` 的内容移入同步存储，好让你的 Cloud Agents 可以使用它们。

此后，只要 Grok Build 在运行，你在保存 skill 改动后不久 Grok Build 就会上传。Cloud Agents 使用最新的已同步副本。

你也可以从 **Customize → Skills** 发起同步。

只有 `~/.cursor/skills/` 会被同步。项目 skills、`~/.agents/skills/` 以及你机器上的其他文件都留在本地。

### 停止同步

在 **Settings → Agents** 下关闭 **Sync Skills for Cloud Agents**。Grok Build 会把已同步的 skills 移回你的机器。

### 团队管理员控制

在 Teams 和 Enterprise 套餐上，管理员决定成员能否同步：

1. 打开 [Team Settings](https://grok.com/dashboard/workspace-settings)。
2. 进入 **Security & Identity**。
3. 关闭 **Sync Skills for Cloud Agents**，为团队中所有人禁用同步。

团队设置为开时，每位成员仍自行选择是否同步。团队设置为关时，团队中任何人都不能同步。

要与队友共享 skill，[把它发布到你的团队 marketplace](/build/agents-window/plugins#publish-a-skill-to-your-team)。发布不同于同步：队友可以安装已发布的 skill，Grok Build 会在为你的团队托管的仓库中保存一份副本。

## 从仓库安装 skills

Skills 不会自行导入。要从 GitHub 仓库引入 skills，请把它们打包进一个 [plugin](/build/agents-window/plugins)，并通过 marketplace 发布该 plugin：在 **Customize** 中用 **From GitHub Repository** 导入仓库（仓库需要有 `.cursor-plugin/marketplace.json`），或把它添加为[团队 marketplace](/build/agents-window/plugins#add-a-team-marketplace)，然后[安装该 plugin](/build/agents-window/plugins#installing-plugins)。skills 随 plugin 一起到达，并与其他 skills 一起出现在 Customize 中。

## 把 rules 和 commands 迁移到 skills

Grok Build 在 2.4 中内置了 `/migrate-to-skills` skill，帮你把现有的动态 rules 和斜杠命令转换为 skills。

迁移 skill 会转换：

* **动态 rules**：使用「Apply Intelligently」配置的 rules——即 `alwaysApply: false`（或未定义）且未定义 `globs` 模式的 rules。它们会被转换为标准 skills。
* **斜杠命令**：用户级和工作区级的命令都会转换为带 `disable-model-invocation: true` 的 skills，保留其显式调用的行为。

迁移方法：

1. 在 Agent 聊天中输入 `/migrate-to-skills`
2. agent 会找出符合条件的 rules 和 commands，把它们转换为 skills
3. 在 `.cursor/skills/` 中检查生成的 skills

> [!NOTE]
>
> 带 `alwaysApply: true` 或特定 `globs` 模式的 rules 不会被迁移，因为它们有与 skill 行为不同的显式触发条件。用户 rules 也不会被迁移，因为它们不存储在文件系统上。

## 了解更多

Agent Skills 是一个开放标准。在 [agentskills.io](https://agentskills.io) 了解更多。

## 相关

* [Skills 帮助](/build/agents-window/help/customization/skills)
* [把 skill 发布到你的团队](/build/agents-window/plugins#publish-a-skill-to-your-team)
* [自托管机器](/build/agents-window/cloud-agent/self-hosted/choose-runtime)
