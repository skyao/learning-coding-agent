---
title: "从 Codex 迁移配置"
linkTitle: "从 Codex 迁移"
date: 2026-12-15
originalTitle: "Migrate from Codex"
sourceUrl: "https://antigravity.google/docs/migration/codex/"
altUrls: ["https://antigravity.google/docs/migration/codex.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity App 内置的 `migrate-agent-settings` 技能可将 Codex 的 `config.toml` MCP 服务器、skills、自定义 prompts 和全局 `AGENTS.md` 指令导入到 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件中，且不改动 `~/.codex/`。工作区中的 `AGENTS.md` 由 Antigravity 原生发现，无需迁移。Codex 的 `bearer_token_env_var`、`env_http_headers` 和 `${VAR}` 占位符会转换为插件 MCP 配置中的 `${VAR}` 引用与 `variables` 声明，需要变量时插件初始为禁用状态。旧版 SSE MCP 服务器、超过 24 KB 的规则文件不会自动迁移，同名 MCP 服务器会加上 `codex-` 前缀。

**保留理由**：说明 Codex 配置到插件 MCP 配置及变量声明的转换规则、自动迁移边界和 24 KB 规则文件上限，是从 Codex 切换时的官方对照。

---

从 Codex 迁移

直接在 **Antigravity App** 内导入你的 Codex `config.toml` MCP 服务器、技能、自定义提示词和全局 `AGENTS.md` 指令——无需 CLI 命令或手动转换。

可逆且非破坏性

Antigravity 会把导入的 Codex 设置写入 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件，并保持 `~/.codex/` 不变。你可以随时禁用或删除该插件。

## 在 Antigravity App 中导入

1.  **开始导入**

    打开 **Antigravity App**，通过以下三种方式之一起始内置迁移：

    *   **从 Home 屏幕**：如果你在[入门](https://antigravity.google/docs/getting-started)期间选择了 **Software Engineering**，点击撰写框上方的 **Bring over my setup from other Agentic Developer Tools**。
    *   **内置技能**：在任意对话中输入 `/migrate-agent-settings` 以运行内置迁移[技能](https://antigravity.google/docs/skills)。
    *   **自然语言**：直接让智能体执行：

        ```prompt
        Import my setup from Codex into Antigravity.
        ```

2.  **确认要导入的内容**

    智能体会检查 `~/.codex/`，按数量和名称列出发现的内容（不会在聊天中打印机密值），以及将被跳过的内容。在写入任何文件之前，请确认：

    *   是导入全部内容还是排除特定项。
    *   生成的插件叫什么名字（默认 `migrated-settings`）。

3.  **完成并配置 MCP 变量**

    Antigravity 会写入 `~/.gemini/config/plugins/<plugin-name>/`，校验 `plugin.json` 和 `mcp_config.json`，并返回指向 **Customizations** 中该插件的直接链接。

    *   如果不需要变量，插件会自动加载，并在下一轮就绪。
    *   如果任何迁移的 MCP 服务器使用了 `bearer_token_env_var`、`env_http_headers` 或 `${VAR}` 占位符，Antigravity 会在 `variables` 中声明这些条目，并以**禁用**状态启动插件。打开插件页面，输入值，然后打开插件开关。

* * *

## 自动迁移的内容

**Antigravity App** 内置的 `migrate-agent-settings` [技能](https://antigravity.google/docs/skills)会将以下所有内容导入到 `~/.gemini/config/plugins/<name>/`：

| Codex 来源 | 插件中的目标位置 | 转换细节 |
| --- | --- | --- |
| `~/.codex/config.toml`（`[mcp_servers.<name>]`） | `mcp_config.json` | 映射 `command`、`args`、`env`、`cwd`、`url`、`http_headers`、`env_http_headers` 和 `bearer_token_env_var` |
| `~/.codex/skills/*/SKILL.md` | `skills/<skill>/SKILL.md` | 完整复制每个技能文件夹，包括 `scripts/` 和 `references/` |
| `~/.codex/prompts/*.md` | `skills/<prompt>/SKILL.md` | 将提示词转换为 `/<name>` 技能并改写 `$ARGUMENTS` / `$1` |
| `~/.codex/AGENTS.md` | `rules/codex.md` | 添加 `trigger: always_on` frontmatter（每个规则文件最多 24 KB） |

注意

**工作区 `AGENTS.md` 文件会自动工作**：Antigravity 会原生发现并加载你打开的项目仓库中的 `AGENTS.md` 文件，因此你无需迁移每个项目的 `AGENTS.md` 文件。

* * *

## Codex `config.toml` MCP 服务器的转换方式

Antigravity 将 `~/.codex/config.toml` 中的 `[mcp_servers.<name>]` 表转换为迁移插件中的 `mcp_config.json`：

*   **Stdio 服务器**：`command`、`args`、`env` 和 `cwd` 直接映射。相对路径或 `~`/`$HOME` 的 `cwd` 路径会解析为绝对路径。
*   **远程 HTTP 服务器**：`url` 映射到 `url`，`http_headers` 映射到 `headers`。
*   **基于环境变量的头部和 bearer token**：由于插件 MCP 配置会从声明的 `variables` 中替换 `${VAR}` 值，而不是展开任意的操作系统环境变量，Codex 的 `bearer_token_env_var = "API_TOKEN"` 会变成 `"Authorization": "Bearer ${API_TOKEN}"`，并在 `variables` 中增加一个 `API_TOKEN` 条目；每个 `env_http_headers` 条目 `Header = "X"` 会变成 `"Header": "${X}"`，并在 `variables` 中增加一个 `X` 条目。

**之前**

```toml
[mcp_servers.github]
url = "https://api.githubcopilot.com/mcp/"
bearer_token_env_var = "GITHUB_MCP_TOKEN"

[mcp_servers.local_db]
command = "npx"
args = ["-y", "@acme/postgres-mcp"]
cwd = "~/projects/api"
```

**之后**

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_MCP_TOKEN}"
      },
      "variables": [
        {
          "name": "GITHUB_MCP_TOKEN",
          "title": "GitHub MCP Token",
          "description": "Bearer token for the GitHub MCP server"
        }
      ]
    },
    "local_db": {
      "command": "npx",
      "args": ["-y", "@acme/postgres-mcp"],
      "cwd": "/Users/alex/projects/api"
    }
  }
}
```

* * *

## 不会自动迁移的内容

*   **旧版 SSE MCP 服务器**：指向旧版 `/sse` 端点而不支持 Streamable HTTP 的服务器会在发现阶段被标记。请将它们更新为 Streamable HTTP，或通过 `npx -y mcp-remote <url>` 桥接。
*   **大于 24 KB 的指令文件**：Antigravity 将每个规则文件限制为 24 KB。如果 `~/.codex/AGENTS.md` 超过 24 KB，智能体会告知你，而不是截断它，以便你将其拆分为更小的规则或技能。
*   **名称冲突**：如果 Codex MCP 服务器与现有 Antigravity 服务器同名，迁移后的条目会加上前缀（例如 `codex-github`）。

* * *

## 禁用或回退迁移

创建后，迁移插件在 **Antigravity App** 和 **Antigravity CLI** 中都可工作：

*   **Antigravity App**：打开 **Customizations** > **Installed** 以检查、切换、配置 MCP 变量或卸载 `migrated-settings`。
*   **Antigravity CLI**：运行 `agy plugin list` 查看已暂存的组件，运行 `agy plugin disable migrated-settings` 暂停它，或运行 `agy plugin uninstall migrated-settings` 移除它。

## 相关文档

*   **[从 Claude Code 迁移](https://antigravity.google/docs/migration/claude-code)**：导入 Claude Code MCP 服务器、技能、命令、子智能体、`CLAUDE.md` 和插件。
*   **[从 Cursor 迁移](https://antigravity.google/docs/migration/cursor)**：转换 Cursor `.mdc` 规则和 `mcp.json` 配置。
*   **[从 Gemini CLI 迁移](https://antigravity.google/docs/cli/gcli-migration)**：导入 Gemini CLI 扩展、技能和 MCP 服务器。
*   **[插件](https://antigravity.google/docs/plugins)**、**[Agent 技能](https://antigravity.google/docs/skills)** 和 **[MCP](https://antigravity.google/docs/mcp)**：管理和扩展你的 Antigravity 设置。
