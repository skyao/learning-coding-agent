---
title: "从 Cursor 迁移设置"
linkTitle: "从 Cursor 迁移"
date: 2026-12-15
originalTitle: "Migrate from Cursor"
sourceUrl: "https://antigravity.google/docs/migration/cursor/"
altUrls: ["https://antigravity.google/docs/migration/cursor.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity App 内置迁移技能 `migrate-agent-settings` 可将 Cursor 的 MCP 服务器和 `.cursor/rules/*.mdc` 项目规则导入为单个插件，写入 `~/.gemini/config/plugins/<plugin-name>/`，不修改或删除 `.cursor/` 文件，可随时停用或卸载。迁移会把 Cursor 的 `${env:VAR}` 占位符转换为插件 `variables`，并按 frontmatter 将规则映射为 `always_on`、`glob`、`model_decision` 或 `manual` 触发器。无法自动迁移的内容包括 Cursor 应用数据库里的全局用户规则和设置、旧式 SSE MCP 服务器，以及超过 24 KB 的规则文件（每个 Antigravity 规则文件上限 24 KB）。也可在 Cursor 中安装 Antigravity VS Code 扩展，共享插件、规则、技能和 MCP 服务器。

**保留理由**：给出 Cursor MCP 与 `.mdc` 规则的逐项转换映射、不可自动迁移清单及 24 KB 规则上限，是其他迁移文档没有的 Cursor 专用细节。

---

从 Cursor 迁移

直接在 **Antigravity App** 内导入你的 Cursor MCP 服务器和 `.cursor/rules/*.mdc` 项目规则——无需 CLI 命令——或者在 Cursor 中安装 Antigravity 扩展以保留当前编辑器。

可逆且非破坏性

Antigravity 把导入的 Cursor 设置写入 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件中，绝不修改或删除你的 `.cursor/` 文件。你可以随时关闭或删除该插件。

## 在 Antigravity App 中导入

1.  **开始导入**

    打开 **Antigravity App**（如果你还想导入 `.cursor/mcp.json` 或 `.cursor/rules/*.mdc`，请打开你的项目工作区），通过以下三种方式之一启动内置迁移：

    *   **从主屏幕**：如果你在[入门（onboarding）](https://antigravity.google/docs/getting-started)期间选择了 **Software Engineering**，点击输入框上方的 **Bring over my setup from other Agentic Developer Tools**。

    *   **内置技能**：在任何对话中输入 `/migrate-agent-settings` 以运行内置迁移[技能](https://antigravity.google/docs/skills)。

    *   **自然语言**：直接要求智能体：

        ```prompt
        Import my setup from Cursor into Antigravity.
        ```

2.  **确认要导入的内容**

    智能体会列出它发现的 MCP 服务器和 `.mdc` 规则，但不会在聊天中打印秘密值。如果找到工作区级的 `.cursor/mcp.json` 或 `.cursor/rules/` 文件，智能体会提示：把它们放进全局插件会使其在所有工作区生效，因此你可以选择排除它们，或在 `.agents/rules/` 中保持工作区作用域。

    确认你想导入的内容并选择插件名称（默认为 `migrated-settings`）。

3.  **完成并配置 MCP 变量**

    Antigravity 会创建 `~/.gemini/config/plugins/<plugin-name>/`，验证 `plugin.json` 和 `mcp_config.json`，并在 **Customizations** 中给你一个指向该插件的直接链接。

    *   `headers`、`url`、`args` 或 `env` 中的 Cursor `${env:VAR}` 占位符会转换为 `${VAR}`，并附带匹配的 `variables` 条目（像 `"TOKEN": "${env:TOKEN}"` 这样的冗余透传条目会被丢弃，以便 stdio 服务器从你的环境继承）。
    *   如果没有服务器声明 `variables`，插件会自动加载并在你的下一轮就绪。否则，它会以**禁用**状态启动，直到你在插件页面填写这些值并将其切换为开启。

* * *

## 自动迁移的内容

**Antigravity App** 内置的 `migrate-agent-settings` [技能](https://antigravity.google/docs/skills)会把以下所有内容导入 `~/.gemini/config/plugins/<name>/`：

| Cursor 来源 | 插件中的目标 | 转换细节 |
| --- | --- | --- |
| `~/.cursor/mcp.json` | `mcp_config.json` | 转换 stdio 和远程 `url` 服务器；把 `${env:VAR}` 占位符重写为插件 `variables` |
| `<workspace>/.cursor/mcp.json` | `mcp_config.json` | 在工作区打开时发现（智能体会警告导入后它会变为全局） |
| `<workspace>/.cursor/rules/*.mdc` | `rules/<rule>.md` | 把 `alwaysApply`、`globs` 和 `description` frontmatter 映射为 Antigravity 规则触发器 |

* * *

## Cursor `.mdc` 规则如何映射为 Antigravity 规则

Antigravity 把每个 `.cursor/rules/<name>.mdc` 文件转换为 `rules/<name>.md`，并按如下方式映射其触发器 frontmatter：

| Cursor `.mdc` frontmatter | Antigravity 规则触发器 | 说明 |
| --- | --- | --- |
| `alwaysApply: true` | `trigger: always_on` | 在每个对话中加载 |
| 非空 `globs` | `trigger: glob` | YAML 列表展平为逗号分隔字符串，花括号 glob（`**/*.{ts,tsx}`）会展开，相对路径加上 `**/` 前缀 |
| 非空 `description`（无 `globs`） | `trigger: model_decision` | 与任务相关时自动加载 |
| 既无 `alwaysApply`、`globs` 也无 `description` | `trigger: manual` | 仅在显式引用时调用 |

**之前**

```markdown
---
description: TypeScript API route conventions
globs:
  - src/api/**/*.{ts,tsx}
alwaysApply: false
---

Always validate request payloads with Zod before calling service handlers.
```

**之后**

```markdown
---
trigger: glob
globs: "**/src/api/**/*.ts, **/src/api/**/*.tsx"
description: TypeScript API route conventions
---

Always validate request payloads with Zod before calling service handlers.
```

* * *

## 不会自动迁移的内容

*   **Cursor 应用数据库中的用户规则和设置**：仅在 Cursor 的 UI 设置数据库中配置的全局用户规则不存储在 `.cursor/` 文件中，必须手动复制到[规则（Rules）](https://antigravity.google/docs/rules)。
*   **旧式 SSE MCP 服务器**：带 `"type": "sse"` 或没有 Streamable HTTP 的 `/sse` URL 的服务器会在发现期间被标记。请切换到 Streamable HTTP，或使用 stdio 桥 `npx -y mcp-remote <url>`。
*   **超过 24 KB 的规则文件**：每个 Antigravity 规则文件有 24 KB 上限；更大的 `.mdc` 文件会被标记，以便你拆分它们。

* * *

## 禁用或还原迁移

由于所有迁移的项目都位于 `~/.gemini/config/plugins/<plugin-name>/` 内，还原只需一个操作：

*   **Antigravity App**：打开 **Customizations** > **Installed**，选择你迁移的插件（例如 `migrated-settings`），将其切换为关闭或卸载。
*   **Antigravity CLI**：运行 `agy plugin disable <plugin-name>` 暂停它，或运行 `agy plugin uninstall <plugin-name>` 彻底移除它。

* * *

## 借助 Antigravity 扩展继续使用 Cursor

如果你想在不离开 Cursor 的情况下使用 Antigravity，可以直接在 Cursor（支持 VS Code 扩展）中安装 [Antigravity VS Code 扩展](https://antigravity.google/docs/ide/extensions/vscode)。该扩展与 Antigravity App 和 Antigravity CLI 共享你的 `~/.gemini/config/` 插件、规则、技能和 MCP 服务器。

## 相关文档

*   **[从 Claude Code 迁移](https://antigravity.google/docs/migration/claude-code)**：导入 Claude Code MCP 服务器、技能、命令、子代理、`CLAUDE.md` 和插件。
*   **[从 Codex 迁移](https://antigravity.google/docs/migration/codex)**：迁移 Codex 的 `config.toml` MCP 服务器、技能、提示词和 `AGENTS.md`。
*   **[从 Gemini CLI 迁移](https://antigravity.google/docs/cli/gcli-migration)**：导入 Gemini CLI 扩展、技能和 MCP 服务器。
*   **[规则](https://antigravity.google/docs/rules)** 和 **[MCP](https://antigravity.google/docs/mcp)**：在 Antigravity 中配置工作区和全局规则以及 MCP 服务器。
*   **[VS Code 和 Cursor 扩展](https://antigravity.google/docs/ide/extensions/vscode)**：在兼容 VS Code 的编辑器内直接运行 Antigravity。
