---
title: "规则（Rules）"
linkTitle: "规则（Rules）"
date: 2026-12-14
originalTitle: "Rules"
sourceUrl: "https://antigravity.google/docs/rules/"
altUrls: ["https://antigravity.google/docs/rules.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：规则是自动从文件系统发现并注入智能体上下文的持久指令，工作区和全局规则会累积合并而非替换。触发方式由 `.agents/rules/*.md` 的 YAML frontmatter `trigger` 决定，支持 `model_decision`、`always_on`、`glob`、`manual` 四种，缺少 frontmatter 或 trigger 非法会被静默丢弃。规则文件支持 `@[label](path)` 内联文件与 `@filename` 路径改写，并受单文件 24 KB（24,000 字节）上限与 20,000 token 全局规则预算约束，超出预算时最大的规则会降级为指针。共享规则可通过 `.agents/rules.json` 的 `inherits`、`entries`、`exclude` 与 `include_only` 配置。

**保留理由**：给出规则与技能的分工、四种 trigger 激活语义与查找位置，以及文件包含语法、`rules.json` 继承/过滤配置和 24 KB/20,000 token 双限制。

---

规则

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

规则是持久指令、编码标准和架构约束，用来塑造 Antigravity 在你的代码库中的行为。与只适用于单次对话的聊天提示不同，Antigravity 会自动从文件系统中发现规则并将它们注入智能体的上下文。

提示

**规则 vs. 技能**：为*约束和不变量*编写**规则**（例如「始终使用 `zod` 进行校验」或「绝不跨包导入 `internal/`」）。为*多步骤工作流*编写**[技能](https://antigravity.google/docs/skills)**（例如「如何运行数据库迁移」）。

## 规则的存储位置

Antigravity 在两个作用域中发现规则：你的工作区（包括向上直到仓库根目录的父文件夹）以及你的全局配置。规则是**累积**的而非替换式的：Antigravity 会将找到的所有规则合并到提示中。

远程智能体

附加的 GitHub 仓库和持久远程 `~/.gemini` 目录中的 `AGENTS.md` 和 `GEMINI.md` 文件会在远程对话中自动加载。[了解更多](https://antigravity.google/docs/remote-agents#rules-and-skills)。

### 目录级规则

你可以将 `AGENTS.md` 或 `GEMINI.md` 文件——或 `.agents/rules/` 目录——放在工作区文件夹以及向上直到仓库根目录的任意父文件夹中。Antigravity 会加载这些层级中的规则：

*   `<dir>/AGENTS.md` 或 `<dir>/GEMINI.md`
*   `<dir>/.agents/AGENTS.md` 或 `<dir>/.agents/GEMINI.md`
*   `<dir>/.agents/rules/*.md` _（以及旧版 `<dir>/.agent/rules/*.md`）_

Antigravity 不会加载工作区文件夹以下子文件夹中的规则，即使智能体在那里读取或编辑文件。详情见[自定义项发现](https://antigravity.google/docs/customization-discovery#workspace-folders-and-parent-directories)。

### 全局规则

全局规则适用于你工作站上的**所有**项目：

*   **独立全局文件**（无需 frontmatter，始终生效）：`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md` 或 `~/.gemini/config/GEMINI.md`
*   **模块化全局规则**（需要 YAML frontmatter）：`~/.gemini/config/rules/*.md`

警告

**扁平目录扫描**：Antigravity 只扫描 `.agents/rules/` 内直接一层的 `.md` 子文件（例如 `.agents/rules/typescript.md`）。Antigravity 会忽略嵌套在子目录中的文件（例如 `.agents/rules/frontend/react.md`），除非你在 `.agents/rules.json` 中显式注册它们。

## YAML frontmatter 与激活模式

Frontmatter 要求取决于文件类型：

1.  **`AGENTS.md` 和 `GEMINI.md` 不需要 frontmatter。** Antigravity 让独立的 `AGENTS.md` 和 `GEMINI.md` 文件保持持续激活（`always_on`）。你可以选择添加一个开头的 YAML frontmatter 块，带一个 `description`（或作为回退的 `summary`）字段，以便 Antigravity 显示简明摘要，并在规则于 20,000 token 规则预算下被降级时将其用作回退上下文。缺失或格式错误的 frontmatter 会以失效开放（fail open）的方式处理，不会修改规则内容。
2.  **`rules/` 内的每个 `.md` 文件都必须以 YAML frontmatter 开头**，并声明有效的 `trigger`。

警告

**缺少 frontmatter 或 `trigger` 无效**：如果 `.agents/rules/*.md` 中的文件省略了 frontmatter 或指定了无法识别的 `trigger` 值（例如 camelCase 的 `alwaysOn` 或 `modelDecision`），Antigravity 会静默丢弃该规则。

### 支持的 frontmatter 键

`.agents/rules/` 中的规则支持以下 YAML frontmatter 键：

```yaml
---
trigger: model_decision       # Required: always_on | model_decision | glob | manual
description: "..."            # Required for model_decision; recommended for all rules
globs: "*.ts, *.tsx"          # Required for glob (singular `glob:` is also accepted)
---
```

| 字段 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| `trigger` | `string` | **是** | 控制规则如何以及何时激活：`model_decision`、`always_on`、`glob` 或 `manual`。 |
| `description` | `string` | 对 `model_decision` **必填** | 规则适用时机的简明摘要。对于 `model_decision` 规则，Antigravity 会将此摘要注入提示索引；如果 `always_on` 规则超出 token 预算，则将其用作回退上下文。 |
| `globs` _（或 `glob`）_ | `string` | 对 `glob` **必填** | 逗号分隔的文件 glob 模式（例如 `"*.py, *_test.py"`）。以 `*` 开头的模式要用引号包裹，以免 YAML 将 `*` 当作别名锚点。 |

### 激活模式

配置 `trigger` 键以控制规则如何以及何时加载到上下文中：

*   **`model_decision`** _（最适合详细的领域指南）_：Antigravity 一开始只注入规则的路径和 `description`（渐进式披露）。当你的任务与描述匹配时，智能体会按需读取完整规则。

    ```markdown
    ---
    trigger: model_decision
    description: "Apply these guidelines whenever writing or reviewing database migrations or SQL schema changes."
    ---

    # Database Migration Rules

    1. Never drop or rename a column in a single deployment; use an expand-and-contract migration.
    2. Always add `CONCURRENTLY` when creating indexes on existing tables in PostgreSQL.
    ```

*   **`always_on`** _（在作用域内始终激活）_：Antigravity 在每一轮将完整内容注入系统提示。当你不需要 frontmatter 时，优先将 `always_on` 规则直接放在 `AGENTS.md` 中。

*   **`glob`** _（按文件模式限定作用域）_：当智能体与匹配 `globs` 中任一逗号分隔模式的文件交互时自动激活：

    ```markdown
    ---
    trigger: glob
    globs: "*.proto, **/*.pb.go"
    description: "Protobuf schema design and backward-compatibility rules."
    ---

    # Protobuf Conventions

    * Never reuse a deleted field number; always mark both the field number and name as `reserved`.
    ```

*   **`manual`** _（仅显式 `@` 提及时）_：Antigravity 从不自动加载这些规则。只有当你 [`@` 提及它](https://antigravity.google/docs/at-mentions) 时，Antigravity 才会将该规则添加到你的消息中（非常适合发布检查清单或审计评分标准）。Antigravity CLI 不支持规则提及。

## 高级功能与限制

### 文件包含

在任何规则文件（`AGENTS.md`、`GEMINI.md` 或 `.agents/rules/*.md`）内，Antigravity 支持两种不同的 `@` 语法来引用文件：

*   **`@[label](path)`**：在提示评估和大小限制检查之前，将目标文件的内容直接内联到规则中。
    *   **路径解析**：Antigravity 从包含该规则文件的目录解析相对路径。以 `~/` 开头的路径会展开到你的用户主目录。
    *   **剥离 frontmatter**：如果被包含的文件包含 YAML frontmatter，Antigravity 会剥离 frontmatter，只拼接 Markdown 正文。
*   **`@filename`**：**不会**内联文件内容。相反，它会解析路径（相对于规则文件，或作为工作区相对路径/绝对路径），并将其改写为规范的绝对工作区路径（`@/workspace/path`），以便智能体拥有明确无歧义的文件引用。

```markdown
Follow our shared API design standards:
@[API Design Standards](../docs/api-standards.md)

When updating database models, check @src/db/schema.ts first.
```

### 跨项目共享规则

要共享存储在 `.agents/rules/` 之外的规则，或在保留其 YAML frontmatter 和触发器的同时包含嵌套子目录中的规则，创建 `.agents/rules.json`：

```json
{
  "inherits": [
    { "path": "../shared-config/.agents/rules.json" }
  ],
  "entries": [
    {
      "path": "../shared-rules",
      "exclude": ["deprecated_rules.md", "draft_rules.md"]
    },
    {
      "path": ".agents/rules",
      "include_only": ["frontend/react.md"]
    }
  ]
}
```

`rules.json` 中的目录条目遵循与 `.agents/rules/` 相同的一层扫描深度，因此使用 `include_only` 指向嵌套文件。以 `~` 或 `~/`（Windows 上为 `~\`）开头的路径会展开到你的主目录。你也可以创建 `~/.gemini/config/rules.json` 以在所有项目间加载共享规则，或在仓库根目录的 `.gemini/config.json` 中配置 `personal_customization_dir`（带 `{user}` 占位符），以从共享仓库加载每用户规则。完整细节参见[自定义项发现](https://antigravity.google/docs/customization-discovery#discovery-manifests)和[共享仓库中的个人文件夹](https://antigravity.google/docs/customization-discovery#personal-folders-in-a-shared-repository)。

### 大小限制与 token 预算

为了防止规则耗尽上下文窗口，Antigravity 强制执行两项限制：

1.  **每文件 24 KB（`24,000` 字节）限制**：Antigravity 会截断任何超过 24,000 字节的单个规则文件（展开 `@[label](path)` 包含内容之后）。
2.  **20,000 token 的聚合规则预算**：所有活动的全局规则和 `always_on` 规则共享一个 20,000 token 的预算，该预算独立于自定义项（插件，例如技能和 MCP）的预算。如果总量超过 20,000 token，Antigravity 会自动将最大的规则文件从内联文本降级为轻量指针（`- <path>: <description>`），使智能体可以按需读取它们。

## 各界面配置

选择下面的界面来配置全局规则或工作区特定规则：

### Antigravity App

#### 在 Antigravity App 中管理规则

直接在下面列出的位置创建和编辑规则文件，或在 Antigravity App 中检查已加载的规则：

1.  点击左侧边栏中的 **Customizations**，打开 **Installed** 标签页。
2.  展开 **Skills & Rules**，然后使用筛选菜单将列表缩小到 **Rules**。
3.  要查看限定到特定项目的规则，打开 **Settings**，在 **Projects** 下选择项目，然后滚动到 **Customizations**。

#### Antigravity App 文件位置

Antigravity App 从以下位置加载规则：

*   **工作区规则**：项目文件夹或向上直到仓库根目录的任意父文件夹中的 `AGENTS.md`、`GEMINI.md` 或 `.agents/rules/*.md`。
*   **全局规则**：`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md`，或 `~/.gemini/config/rules/*.md` 中的模块化规则。

### Antigravity CLI

#### 在 Antigravity CLI 中管理规则

Antigravity CLI 在提示展开期间评估工作区、目录级、全局和插件规则：

*   **工作区和目录规则**：你启动 `agy` 的文件夹或向上直到仓库根目录的任意父文件夹中的 `AGENTS.md`、`GEMINI.md` 或 `.agents/rules/*.md`。
*   **全局规则**：`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md`，或 `~/.gemini/config/rules/*.md`。
*   **插件规则**：Antigravity 会自动激活已安装[插件](https://antigravity.google/docs/plugins)中打包在 `~/.gemini/config/plugins/<plugin-folder>/rules/` 下的规则。

### Antigravity IDE 与扩展

#### 在 Antigravity IDE 和扩展中管理规则

按照以下步骤在 Antigravity IDE 和扩展中创建或管理规则：

1.  点击智能体侧面板顶部的 **…** 菜单。
2.  选择 **Customizations**，然后导航到 **Rules** 标签页。
3.  点击 **\+ Global** 创建全工作站范围的规则，或点击 **\+ Workspace** 创建项目特定规则。

#### Antigravity IDE 与扩展文件位置

Antigravity IDE 和扩展从以下位置加载规则：

*   **工作区规则**：项目文件夹或向上直到仓库根目录的任意父文件夹中的 `AGENTS.md`、`GEMINI.md` 或 `.agents/rules/*.md`。
*   **全局规则**：`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`，或 `~/.gemini/config/rules/*.md`。

## 后续步骤

*   [提示与指令](https://antigravity.google/docs/learn/prompting)：了解工作区规则、可复用技能和轮次提示如何分层组合。
*   [智能体技能](https://antigravity.google/docs/skills)：打包按需加载的多步骤流程。
*   [自定义项发现](https://antigravity.google/docs/customization-discovery)：了解一层扫描深度、发现清单（`rules.json`）和每用户仓库文件夹。
*   [自定义项命令（`/agy-customizations`）](https://antigravity.google/docs/commands/agy-customizations)：在聊天中加载内置自定义指南，以创建或排查规则。
*   [学习命令（`/learn`）](https://antigravity.google/docs/commands/learn)：将会话中的纠正转化为持久规则和技能。
