---
title: "permissions.json 参考"
linkTitle: "permissions.json"
date: 2026-12-15
originalTitle: "permissions.json reference"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/permissions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 扩展机制, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：`permissions.json` 用于配置 MCP 工具和终端命令白名单，并引导 Auto-review 模式的分类器，使工具无需审批即可运行；定义白名单时会覆盖 Grok Build 设置中的对应应用内白名单，使其变为只读。文件可从 `~/.cursor/permissions.json`（每用户）和 `<workspace>/.cursor/permissions.json`（每仓库）读取，同时存在时各字段数组拼接，支持 JSONC，启动时读取并自动重读变更。顶层可选字段为 `mcpAllowlist`、`terminalAllowlist` 和 `autoRun`，优先级严格为团队管理员（dashboard）> permissions.json（per-user ∪ per-repo）> IDE 设置 UI。MCP 白名单条目为 `server:tool` 格式，支持大小写不敏感匹配和 `*` 通配符；终端白名单按大小写敏感的前缀语义匹配；`autoRun` 的 `allow_instructions` 和 `block_instructions` 仅在 Auto-review 模式生效且属于引导而非强制。白名单与 `autoRun` 不属于安全边界，文件仅在启用 Run Mode 时生效，Grok Build 3.5 之前已废弃的 Ask Every Time 模式不参考白名单。

**保留理由**：给出 permissions.json 的完整字段、文件合并与优先级规则、MCP/终端白名单匹配语法、autoRun 配置示例以及生效条件与局限。

---

permissions.json 参考

> [!NOTE]
> 另一界面
>
> 本页涵盖 Agents Window。关于终端 UI（Terminal UI），见 [`config.toml` 的 `[permission]` 部分](/build/settings/reference#permission)。

使用 `permissions.json` 配置 MCP 工具和终端命令的允许清单（allowlist），并引导 [Auto-review 模式](/build/agents-window/agent/security/run-modes#run-mode)的分类器（classifier），使工具无需批准即可运行。

当 `permissions.json` 定义了允许清单时，它会**覆盖** Grok Build 设置（Grok Build Settings）中对应的应用内允许清单。该类型允许清单的应用内编辑器会变为只读。

## 文件位置

Grok Build 从两个位置读取 `permissions.json`：

```text
~/.cursor/permissions.json              # per-user (applies everywhere)
<workspace>/.cursor/permissions.json    # per-repo (applies in this workspace)
```

两个文件都是可选的。两者同时存在时，Grok Build 会把每个字段内的数组**拼接**起来。每用户条目和每仓库条目会合并，一个不会替换另一个。请把每仓库文件提交到版本控制，让队友继承相同的规则。

这些文件在启动时读取，并在发生变化时自动重新读取。支持 JSONC（带注释的 JSON）。

## 顶层字段

所有字段都是可选的。未知键会被忽略。

| 字段 | 类型 | 默认值 | 描述 |
| :---- | :--- | :------ | :---------- |
| `mcpAllowlist` | `string[]` | 未设置 | 无需批准即可运行的 MCP 工具。设置后会覆盖应用内 MCP 允许清单。 |
| `terminalAllowlist` | `string[]` | 未设置 | 无需批准即可运行的终端命令。设置后会覆盖应用内终端允许清单。 |
| `autoRun` | `object` | 未设置 | 面向 **Auto-review** 模式分类器的自然语言指引。见 [`autoRun` 配置](#autorun-configuration)。 |

任一数组中的非字符串条目会被静默丢弃。

## 优先级

允许清单来自三个来源，按严格的优先级顺序评估：

```text
team admin (dashboard)  >  permissions.json (per-user ∪ per-repo)  >  IDE settings UI
       (highest)                                                          (lowest)
```

* **团队管理员控制。** 如果你的团队管理员通过 dashboard 配置了 Run Mode 控制，这些设置会生效。`permissions.json` 和 IDE 允许清单都不能添加额外条目。
* **permissions.json。** 当 Run Mode 不受管理员控制且 `permissions.json` 定义了某个键时，该键的值会**完全替换**对应的 IDE 允许清单。`~/.cursor/permissions.json` 和 `<workspace>/.cursor/permissions.json` 中的数组会在应用前拼接。该允许清单的应用内编辑器会变为只读，「Add to allowlist」按钮会被隐藏。
* **IDE 设置。** 当 Run Mode 不受管理员控制，且两个 permissions 文件都没有定义某个键时，使用 Grok Build 设置中的 IDE 允许清单。

MCP、终端和 `autoRun` 相互独立。你可以在 `permissions.json` 中定义一个，在 IDE 中管理其他几个。文件中只定义 `mcpAllowlist` 会覆盖 MCP 允许清单，但终端允许清单仍由 IDE 控制。

> [!WARNING]
>
> 如果两个文件都不存在、两者都无法解析，或没有文件包含某个键，Grok Build 会为该键回退到 IDE 允许清单。如果任一文件包含某个键，但（拼接后）求值为空数组，则该类型的实际允许清单为空。这种情况下 Grok Build 不会回退到 IDE 允许清单。

## 在 Grok Build 设置中的显示方式

当 `permissions.json` 定义了允许清单时，Grok Build 设置会注明该允许清单是通过 `permissions.json` 配置的。

* 如果允许清单由 `permissions.json` 控制，编辑器会变为只读，并显示文件定义的条目。该类型允许清单不提供「Add to allowlist」选项。
* 如果允许清单由管理员控制，编辑器会变为只读，并显示管理员定义的条目。

## MCP 允许清单格式

每个条目都是一个 `server:tool` 字符串。两部分都按大小写不敏感方式匹配。`*` 通配符匹配该部分的任意值。

| 模式 | 匹配 |
| :------ | :------ |
| `my-server:my_tool` | 仅匹配名为 `my-server` 的服务器中的工具 `my_tool` |
| `my-server:*` | `my-server` 中的所有工具 |
| `*:my_tool` | 任意服务器中的工具 `my_tool` |
| `*:*` | 所有服务器中的所有工具 |

服务器名称就是你在 `mcp.json` 中使用的键（例如 `"github"`、`"linear"`）。通配符风格的 `*` 模式也可用于名称内部（例如 `my-server:list_*` 匹配 `list_issues`、`list_users` 等）。

不含 `:` 的条目会被忽略。

## `autoRun` 配置

`autoRun` 对象引导 LLM 分类器，在 [Auto-review 模式](/build/agents-window/agent/security/run-modes#run-mode)启用时，由它把关 shell、MCP 和 Fetch 工具调用。它在 **Allowlist** 或 **Run Everything** 模式下不起作用。

| 字段 | 类型 | 描述 |
| :---- | :--- | :---------- |
| `allow_instructions` | `string[]` | 用自然语言描述的提示，说明分类器应倾向于放行的调用形态。 |
| `block_instructions` | `string[]` | 用自然语言描述的提示，说明分类器应倾向于拦截、转而弹出批准提示的调用形态。 |

每个条目都是一句自由格式的句子。写指令的方式就像你告诉队友要注意什么一样。匹配 `allow_instructions` 条目的调用仍会经过安全检查；匹配 `block_instructions` 条目的调用在 Grok Build 坚持时仍可被批准。两者都只是引导，而非强制执行。

每用户和每仓库的条目会拼接，因此工作区可以在你的个人默认值之上叠加仓库特定的防护规则。

## 终端允许清单格式

每个条目都是一个命令或命令前缀字符串。

| 模式 | 匹配 |
| :------ | :------ |
| `git` | 任何以 `git` 开头的命令（例如 `git status`、`git diff`） |
| `git status` | 仅 `git status`（以及任何以 `git status ` 开头的内容） |
| `npm:install*` | `npm install`、`npm install express` 等。`:` 用于分隔基础命令和参数通配符。 |

匹配区分大小写并采用前缀语义：`git` 匹配 `git status`，但不匹配 `gitk`。

## 示例

### 全局设置 MCP 允许清单

```json
{
  // Overrides the in-app MCP allowlist entirely.
  "mcpAllowlist": [
    "github:*",
    "linear:list_issues"
  ]
}
```

### 全局设置终端允许清单

```json
{
  "terminalAllowlist": [
    "git",
    "npm",
    "yarn",
    "pnpm",
    "cargo",
    "make"
  ]
}
```

### 只覆盖一种允许清单

如果 `permissions.json` 只定义了 `mcpAllowlist`，MCP 允许清单取自该文件，而终端允许清单仍由 IDE 控制：

```json
{
  "mcpAllowlist": [
    "github:*",
    "linear:*"
  ]
}
```

只要该文件存在，之前在 Grok Build 设置中设置的任何 MCP 条目都会被忽略。Grok Build 设置中的终端允许清单条目仍然生效。

### 组合配置

```json
{
  "mcpAllowlist": [
    "github:*",
    "linear:*",
    "notion:search"
  ],
  "terminalAllowlist": [
    "git",
    "npm",
    "cargo build",
    "cargo test"
  ]
}
```

### 引导 auto-review 分类器

```json
{
  "autoRun": {
    "allow_instructions": [
      "Read-only inspections of build artifacts under ./dist are fine."
    ],
    "block_instructions": [
      "Especially for delete operations, I like for the classifier to reject so I can have a chance to review the operation."
    ]
  }
}
```

### 合并每用户和每仓库文件

`~/.cursor/permissions.json`：

```json
{
  "terminalAllowlist": ["git", "npm", "pnpm"],
  "autoRun": {
    "block_instructions": [
      "Anything that touches my SSH config or shell rc files."
    ]
  }
}
```

`<workspace>/.cursor/permissions.json`：

```json
{
  "terminalAllowlist": ["cargo build", "cargo test"],
  "autoRun": {
    "block_instructions": [
      "Never run database migrations against the production schema in this repo."
    ]
  }
}
```

实际生效的配置是两个文件的拼接：

```json
{
  "terminalAllowlist": ["git", "npm", "pnpm", "cargo build", "cargo test"],
  "autoRun": {
    "block_instructions": [
      "Anything that touches my SSH config or shell rc files.",
      "Never run database migrations against the production schema in this repo."
    ]
  }
}
```

## 注意事项

* **需要 Run Mode。** `permissions.json` 只有在 Grok Build 设置中启用 Run Mode（**Auto-review**、**Allowlist** 或 **Run Everything**）时才生效。`autoRun` 指令只在 **Auto-review** 模式下被参考。在 Grok Build 3.5 之前，已废弃的 **Ask Every Time** 模式不会参考允许清单。
* **不是安全边界。** 允许清单和 `autoRun` 指令是尽力而为的便利功能，不是安全保证。详情见 [agent 安全](/build/agents-window/agent/security)。
* **覆盖 IDE，合并文件。** 当 `permissions.json` 定义某个键时，它会完全替换该类型的应用内允许清单。每用户和每仓库文件中的条目会被拼接；IDE 条目不会合并进来。
* **IDE 显示。** 当 `permissions.json` 控制某个允许清单时，对应的设置区块会变为只读，并显示文件定义的条目。「Add to allowlist」选项会被隐藏。
* **Grok Build TUI 的权限是独立的。** Grok Build TUI 有自己的权限系统。该参考见[终端 UI 中的权限](/build/features/permissions)。
