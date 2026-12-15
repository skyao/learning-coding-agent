---
title: "智能体技能（Agent skills）"
linkTitle: "技能（Skills）"
date: 2026-12-14
originalTitle: "Agent skills"
sourceUrl: "https://antigravity.google/docs/skills/"
altUrls: ["https://antigravity.google/docs/skills.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：技能是遵循开放标准的文件夹，包含带 YAML frontmatter 的 `SKILL.md` 以及可选的 references、scripts、examples 和 resources。智能体每轮只看到技能名称和描述，判断相关后再读取完整说明并执行，形成渐进式披露。Antigravity 限制单次读取 800 行或 45 KiB（46,080 字节）、预加载正文 24 KB（24,000 字节），所有启用的用户技能与自定义子智能体、工作流、MCP 工具共享 20,000 token 预算，超出时优先驱逐最大项。技能默认位于 `.agents/skills`，兼容 `.agent/skills`，并分别说明各产品表面的加载位置、`disable-slash-command` 字段和 CLI `/skills reload` 行为。

**保留理由**：给出 `SKILL.md` 字段与渐进披露流程、具体读取/预加载/共享 token 预算上限及驱逐规则，并列出各产品表面的技能目录与清单发现机制。

---

智能体技能（Agent skills）

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）、Antigravity IDE

技能是用于扩展智能体能力的[开放标准](https://agentskills.io/home)。技能是一个文件夹，其中包含一个 `SKILL.md` 文件，里面有智能体在处理特定任务时可以遵循的说明。

远程智能体（Remote Agents）

在附加的 GitHub 仓库中提交到 `.agents/skills` 下的仓库技能，以及在**自定义（Customizations）** > **技能（Skills）** 中上传的个人技能，会在远程对话中自动加载，同时还有内置的 `/env-setup` 技能。仅安装在本地机器上的技能在远程会话中不可用。[了解更多](https://antigravity.google/docs/remote-agents#rules-and-skills)。

## 什么是技能？

技能是可复用的知识包，用于扩展智能体能够做的事情。每个技能包含：

*   **说明**：如何着手处理特定任务的明确规程。
*   **最佳实践**：需要遵循的约定、风格指南和检查清单。
*   **脚本和资源**：智能体可以执行的可选辅助脚本和数据模式。

每一轮，智能体会看到可用技能列表及其名称和描述。如果某个技能看起来与你的任务相关，智能体会读取完整说明并遵循它们。

注意

**注意**：Antigravity 默认使用 `.agents/skills`，但仍保持对 `.agent/skills` 的向后兼容。

## 技能的构成

技能组织为目录包，其中包含必需的 `SKILL.md` 文件：

```text
my-skill/
├── SKILL.md       # Required skill instructions and metadata
├── references/    # Optional detailed docs loaded on demand
├── scripts/       # Optional executable scripts
├── examples/      # Optional reference implementations
└── resources/     # Optional templates, schemas, or data files
```

### 清单格式（`SKILL.md`）

每个 `SKILL.md` 文件都以 YAML frontmatter 开头，定义其名称和触发条件：

```yaml
---
name: code-review
description: Reviews code changes for bugs, style issues, and best practices. Use when reviewing pull requests or checking code quality.
---

# Code Review Skill

When reviewing code, follow these steps:

## Review checklist

1. **Correctness**: Verify that the code satisfies specifications.
2. **Edge cases**: Ensure error conditions and boundaries are handled.
3. **Style**: Follow project naming and architectural patterns.
4. **Performance**: Identify potential bottlenecks or inefficiencies.
```

### Frontmatter 字段

YAML frontmatter 支持以下字段：

| 字段 | 必需 | 描述 |
| --- | --- | --- |
| `name` | 否 | 技能的唯一标识符（小写，用连字符表示空格）。如果未提供，则默认为文件夹名称。 |
| `description` | 是 | 对技能做什么以及何时使用的清晰描述。这是智能体在决定是否应用该技能时看到的内容。 |
| `disable-slash-command` | 否 | 布尔值（默认 `false`）。设置为 `true` 时，会从 `/` 斜杠命令菜单中隐藏该技能并禁用 `/<skill-name>` 调用，同时保持该技能可被智能体发现并自动使用。 |

提示

用第三人称编写你的描述，并包含能帮助智能体识别何时该技能相关的关键词。例如：「使用 pytest 约定为 Python 代码生成单元测试。」

## 智能体如何使用技能

技能遵循**渐进式披露（progressive disclosure）**模式：

1.  **发现（Discovery）**：每一轮，智能体会看到可用技能列表及其名称和描述。
2.  **激活（Activation）**：如果某个技能看起来与你的任务相关，智能体会读取完整的 `SKILL.md` 内容。
3.  **执行（Execution）**：智能体在处理你的任务时遵循该技能的说明。

你不需要明确告诉智能体使用某个技能——它会根据上下文决定。但是，如果你希望确保某个技能被使用，可以按名称提及它。

## 大小限制与 token 预算

为了保持上下文窗口响应迅速并确保技能能在单次读取中可靠加载，Antigravity 在遵循 [Agent Skills 规范](https://agentskills.io/specification)指南的同时，强制执行运行时大小和预算限制：

| 限制 | 阈值 | 行为 |
| --- | --- | --- |
| **单次读取文件上限** | 800 行或 45 KiB（`46,080` 字节） | 当智能体按需激活技能（自主或通过 `/<skill-name>`）时，每次文件读取最多返回 800 行或 46,080 字节。超过该阈值的内容需要额外读取调用，并且有被遗漏的风险。 |
| **预加载正文上限** | 24 KB（`24,000` 字节） | 当 Antigravity 直接解析并内联技能正文时（例如对于预加载的技能），它会从底部开始在 24,000 字节处截断 YAML frontmatter 之后的 Markdown 正文，保留文件顶部。当 `SKILL.md` 正文超过 24,000 字节时，插件验证也会发出警告。 |
| **自定义内容总预算** | 20,000 token | 所有启用的用户技能与自定义子智能体、工作流和 MCP 工具共享 20,000 token 的自定义内容预算（与 20,000 token 的[规则预算](https://antigravity.google/docs/rules#size-limits-and-token-budgets)分开）。内置技能不计入此预算。每个用户技能将其名称、路径和 `description` 计入此预算。超出时，Antigravity 优先驱逐最大的项目，将被驱逐的技能缩减为仅名称条目，不含描述。 |
| **推荐标准边界** | `name`：64 字符，`description`：1,024 字符，正文：500 行以下 | 由 Agent Skills 开放标准推荐，用于跨工具可移植性和可靠的单次读取加载。 |

### 如何让技能符合限制

如果你的 `SKILL.md` 文件正在接近或超过这些限制，请使用渐进式披露对其进行重构：

*   **将深层内容转移到 `references/`**：将 API 表格、数据模式、长示例和次要子工作流移入 `references/` 内专门的 Markdown 文件中。保持参考文件只有一层深度，并从 `SKILL.md` 直接链接到它们，附上关于何时读取每个文件的简短说明，以便智能体只在需要时加载它们。
*   **将可重复的逻辑提取到 `scripts/`**：用 `scripts/` 中的可执行脚本替换冗长的内联 shell 配方或多步代码块（并将模板或静态数据存储在 `resources/` 或 `examples/` 中）。指示智能体运行脚本，而不是阅读其完整源代码。
*   **将宽泛的技能拆分为聚焦的技能**：如果一个 `SKILL.md` 涵盖多个不相关的工作流，将其拆分为单独的单一用途技能。每个技能都会更短，触发也更准确。
*   **精简样板和通用建议**：移除智能体已经知道的通用编码最佳实践或背景解释。让 `SKILL.md` 专注于确切的命令、决策点和项目特定的边界情况。
*   **保持 `description` 简洁**：因为每个技能的 `description` 在每一轮都计入共享的 20,000 token 自定义内容预算，所以冗长的描述会使你的技能在启用许多技能或 MCP 工具时成为第一个被驱逐的候选者。

## 最佳实践

### 保持技能聚焦

每个技能都应做好一件事。与其使用一个「包办一切」的技能，不如为不同的任务创建单独的技能。

### 编写清晰的描述

描述是智能体决定是否使用你的技能的依据。要具体说明该技能做什么以及何时有用。

### 添加负面触发条件

随着你的技能库增长，重叠的关键词可能导致智能体激活错误的技能（过度触发）。使用诸如 `"Don't use for..."` 或 `"Don't trigger when..."` 之类的短语，向你的 YAML `description` 添加明确的**负面触发条件**，以定义清晰的边界并引导智能体转向正确的替代方案。

```yaml
---
name: database-migrations
description: >-
  Creates, validates, and applies PostgreSQL schema migrations using Prisma.
  Use when adding tables, altering columns, or writing migration scripts.
  Don't use for ad-hoc read queries, seed data, or ORM query debugging
  (use the database-query skill instead).
---
```

编写负面触发条件时，请遵循以下指南：

*   **指出常见的相似任务**：列出与你的技能共享词汇但需要不同流程的相邻工作流（例如，区分模式迁移与只读 SQL 查询）。
*   **指明正确的替代方案**：当另一个技能处理被排除的任务时，直接在括号中指明它，以便智能体立即转向它。
*   **保持排除项简短**：`description` 末尾的一句话通常就足以防止错误触发，而不会增加你的自定义内容 token 预算。

### 将脚本用作黑箱

如果你的技能包含脚本，鼓励智能体先使用 `--help` 运行它们，而不是阅读整个源代码。这能让智能体的上下文专注于任务。

### 包含决策树

对于复杂的技能，添加一个部分，帮助智能体根据情况选择正确的方法。

## 各产品表面的技能

探索如何在你的首选产品表面上创建和管理技能：

### Antigravity App

#### Antigravity App 技能位置

Antigravity App 从以下位置加载技能：

| 位置 | 作用域 |
| --- | --- |
| `<workspace-root>/.agents/skills/<skill-folder>/` | 工作区专用 |
| `~/.gemini/config/skills/<skill-folder>/` | 全局（所有工作区；优先于 `~/.agents/skills/`） |
| `~/.agents/skills/<skill-folder>/` | 全局（跨工具 Agent Skills 位置；所有工作区） |

每个作用域都有不同的用途：

*   **工作区技能**：限定于单个项目并提交到版本控制，以便在工程团队中共享。Antigravity 还会读取每个父文件夹中的 `.agents/skills/`，直到仓库根目录（包括 `.git` 和非共置的 `.jj` 仓库）。
*   **全局技能**：在你的工作站上的所有项目中可用。`~/.gemini/config/skills/` 中的技能优先于 `~/.agents/skills/` 中的同名技能。

Antigravity 对 `skills/` 的扫描深度为一层，因此每个技能文件夹直接位于 `skills/` 内。你还可以在带版本的目录中组织技能（`<package>/<version>/SKILL.md`，其中 `<version>` 是 SemVer 目录名，例如 `1.0.0` 或 `v2.1.0`）；Antigravity 会自动解析定义好的 `stable` 通道，否则使用最高的 SemVer 版本。要从其他目录或更深的子文件夹加载技能，请在 `.agents/skills.json`（工作区）或 `~/.gemini/config/skills.json`（全局）中注册它们，它们支持以 `~` 和 `~/`（Windows 上为 `~\`）开头的家目录展开。共享仓库还可以在仓库根目录的 `.gemini/config.json` 中设置 `personal_customization_dir`（带 `{user}` 占位符），以从仓库文件夹加载每个用户的技能。有关清单语法和优先级规则，请参阅[自定义发现（Customization discovery）](https://antigravity.google/docs/customization-discovery#discovery-manifests)，或运行 [`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations) 在聊天中加载内置自定义参考。

#### 在 Antigravity App 中调用技能

你可以通过两种方式在 Antigravity App 中调用技能：

*   **自主调用**：智能体根据你的提示自动读取并遵循相关技能。
*   **手动斜杠命令**：在消息框中输入 `/<skill-name>` 以明确调用技能。

被调用和被引用的技能会在对话中显示为可点击的技能胶囊（skill pills）。将鼠标悬停在胶囊上可预览技能的名称和描述，或单击它直接打开其 `SKILL.md` 文件。

### Antigravity CLI

#### CLI 技能位置

Antigravity CLI 完全支持本地和全局智能体技能：

| 位置 | 作用域 |
| --- | --- |
| `<workspace-root>/.agents/skills/<skill-folder>/` | 工作区专用 |
| `~/.gemini/config/skills/<skill-folder>/` | 全局（所有工作区，与 Antigravity App 共享；优先于 `~/.agents/skills/`） |
| `~/.agents/skills/<skill-folder>/` | 全局（跨工具 Agent Skills 位置；所有工作区） |
| `~/.gemini/config/plugins/<plugin-folder>/skills/` | 插件提供的技能（[插件](https://antigravity.google/docs/plugins)） |

Antigravity 还会读取每个父文件夹中的 `.agents/skills/`，直到仓库根目录（包括 `.git` 和非共置的 `.jj` 仓库），并支持带版本的技能目录（`<package>/<version>/SKILL.md`，解析 `stable` 通道或最高 SemVer 版本）。Antigravity CLI 还会从 `~/.gemini/antigravity-cli/skills/` 和 `~/.gemini/skills/` 加载技能，而 Antigravity App 不读取这些位置。Antigravity 对 `skills/` 的扫描深度为一层；要包含来自其他目录或嵌套子文件夹的技能，请添加 `.agents/skills.json` 或 `~/.gemini/config/skills.json` 发现清单（支持以 `~`/`~/` 开头的展开，Windows 上为 `~\`），或在仓库根目录的 `.gemini/config.json` 中配置 `personal_customization_dir`，以支持共享仓库中的每个用户文件夹。有关详细信息，请参阅[自定义发现](https://antigravity.google/docs/customization-discovery?tab=cli#discovery-manifests)或运行 [`/agy-customizations`](https://antigravity.google/docs/commands/agy-customizations)。

#### 斜杠命令转换

每当你定义一个技能（除非它设置了 `disable-slash-command: true`），CLI 都会**自动将其转换为斜杠命令**，在交互式 TUI 中可用。例如，创建一个名为 `deploy-staging` 的技能会使 `/deploy-staging` 在提示框中可用。如果你在 CLI 运行时添加、编辑或移除技能，请运行 `/skills reload` 从磁盘重新加载技能而无需重启会话（CLI 会打印添加、更新和移除技能的摘要），或启动新的对话。

#### 使用插件管理技能

技能也可以打包在插件中，并通过 `agy plugin` 管理：

```bash
# List installed plugins (pass --json to include bundled skill names and paths)
agy plugin list
agy plugin list --json

# Install a plugin from the official marketplace (defaults to @antigravity-plugins-official)
agy plugin install <plugin-name>

# Install a skill bundle from a GitHub URL or local plugin path
agy plugin install https://github.com/<owner>/<repo>
agy plugin install ./my-skills-plugin
```

### Antigravity IDE

#### Antigravity IDE 技能位置

在独立的 Antigravity IDE 中，技能从以下位置被发现：

| 位置 | 作用域 |
| --- | --- |
| `<workspace-root>/.agents/skills/<skill-folder>/` | 工作区专用 |
| `~/.gemini/config/skills/<skill-folder>/` | 全局（所有工作区；也支持旧版 `~/.gemini/antigravity/skills/`） |

你可以在智能体侧面板的**自定义（Customizations）**菜单中检查所有启用的技能。

## 下一步

*   [提示与说明](https://antigravity.google/docs/learn/prompting)：了解如何叠加规则、可复用技能和聚焦的单轮提示。
*   [规则](https://antigravity.google/docs/rules)：设置持久的工作区约束和编码标准。
*   [自定义发现](https://antigravity.google/docs/customization-discovery)：了解一层扫描深度、发现清单（`skills.json`）、个人仓库文件夹和优先级规则。
*   [自定义命令（`/agy-customizations`）](https://antigravity.google/docs/commands/agy-customizations)：在聊天中加载内置自定义指南，以创建或排查技能和清单。
*   [学习命令（`/learn`）](https://antigravity.google/docs/commands/learn)：将会话中艰难获得的修复转化为可复用的技能和规则。
