---
title: "从 Gemini CLI 迁移"
linkTitle: "Gemini CLI 迁移"
date: 2026-12-14
originalTitle: "Migrating from Gemini CLI"
sourceUrl: "https://antigravity.google/docs/cli/gcli-migration/"
altUrls: ["https://antigravity.google/docs/cli/gcli-migration.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 功能更新]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity CLI 保留对 Gemini CLI 核心开发体验构造的向后兼容，首次运行时若检测到旧配置会自动弹出交互式清单，供选择要迁移的扩展和全局配置，将活动会话令牌转入系统原生 keyring，并映射默认视觉参数与渲染缓冲。旧扩展可用 `agy plugin import gemini` 转换为原生插件，导入输出会列出 commands 转 skills、mcpServers 迁往 `mcp_config.json` 等结果。工作区规则仍读取 `GEMINI.md` 和 `AGENTS.md`，全局规则在 `~/.gemini/GEMINI.md`，但项目级自定义 skills 路径需从 `.gemini/skills/` 手动迁移到 `.agents/skills/`。MCP 服务器改为独立配置：全局 `~/.gemini/config/mcp_config.json`、工作区 `.agents/mcp_config.json`，远程 URI 键从 `url` 或 `httpUrl` 改为 `serverUrl`。

**保留理由**：给出了 Gemini CLI 到 Antigravity CLI 的逐项路径映射、插件导入命令及输出、MCP schema 键变更和必须手动执行的迁移项。

---

从 Gemini CLI 迁移

转换你的旧配置、将 Gemini CLI 扩展导入为原生插件、适配自定义 skills 路径，并重新格式化 Model Context Protocol 配置。

## 概述

Antigravity CLI 保留了对 Gemini CLI 普及的核心开发者体验构造的向后兼容性。为确保无缝升级，CLI 提供自动的上手转换，以及显式的 CLI 迁移命令序列。

## 首次启动上手

当你在包含旧配置的环境中首次执行 `agy` 时，CLI 会自动检测你现有的配置文件。交互式清单会提示你选择要迁移的资源：

1.  **自动转换**：选择你想转换的扩展和全局配置。
2.  **Keyring 存储**：CLI 将你当前活动的会话令牌安全地迁移到操作系统原生的 keyring 存储中。
3.  **设置对齐**：默认视觉参数和渲染缓冲区会自动映射到你的新设置配置文件。

注意

**部分对等**：虽然 Antigravity CLI 保留了对工作区 skills、规则和 MCP 服务器的支持，但 Gemini CLI 中的某些自定义终端主题或实验性视觉叠加层可能不受支持。

## 将扩展转换为插件

自 Gemini CLI 推出以来，业界已经统一采用 **plugins（插件）** 这一术语。你可以通过执行以下命令，手动将旧的 Gemini 扩展转换为原生 Antigravity 插件：

```bash
agy plugin import gemini
```

该实用工具会搜索你的本地旧目录，解析扩展清单，并把文件转换为原生布局块。

### 预期的导入输出

```text
[ok]   conductor-tools
       - skills     : skipped (none detected)
       - agents     : skipped (none detected)
       ✔ commands   : 4 legacy commands converted to skills
       - mcpServers : skipped (none detected)
[ok]   google-workspace
       ✔ skills     : 5 skills processed
       - agents     : skipped (none detected)
       ✔ commands   : 2 legacy commands converted to skills
       ✔ mcpServers : 1 server definition migrated to mcp_config.json
```

## 上下文文件与工作区规则

两个 CLI 平台使用完全相同的的工作区上下文规则。你现有的规则文档无需修改：

*   **工作区本地上下文**：智能体继续解析并执行你当前活动目录中 `GEMINI.md` 和 `AGENTS.md` 文件内定义的规则约束。
*   **全局开发者上下文**：智能体自动查阅并执行位于 `~/.gemini/GEMINI.md` 的全局约束。

## 更新后的 skills 路径

全局共享 skills 仍留在你的用户主目录中，但本地工作区专用 skills 的目标文件夹路径已更新。

| 配置 | Gemini CLI | Antigravity CLI |
| --- | --- | --- |
| **全局共享路径** | `~/.gemini/skills/` | `~/.gemini/skills/` 或 `~/.gemini/antigravity-cli/skills/` |
| **工作区项目路径** | `.gemini/skills/` | `.agents/skills/` |

注意

**需要采取行动**：如果你的项目包含定义在 `.gemini/skills/` 中的自定义工作区 skills，你必须手动将该文件夹重命名或迁移到 `.agents/skills/`，Antigravity 智能体才会将它们识别为活动的斜杠命令。

## MCP 配置格式变化

Antigravity CLI 将 Model Context Protocol 服务器分离到专用的轻量级 JSON 配置文件中，而不是把它们嵌套在你的主要偏好配置中。

### 目录映射

以下路径比较了旧版和当前的 MCP 配置文件：

*   **旧版 Gemini 配置**：服务器内联声明在 `~/.gemini/settings.json` 中。
*   **Antigravity CLI 配置**：服务器定义在独立的 `mcp_config.json` 配置文件中：
    *   **全局服务器**：`~/.gemini/config/mcp_config.json`
    *   **工作区服务器**：`.agents/mcp_config.json`

### 必需的 schema 更新

手动迁移远程 WebSocket 或 SSE 服务器定义时，更新 URI 键参数以匹配当前标准：

*   **旧版 schema 键**：`url` 或 `httpUrl`
*   **现代 schema 键**：`serverUrl`

```json
{
    "mcpServers": {
        "remote-indexer": {
            "serverUrl": "https://mcp.internal.enterprise.com/sse",
            "env": {
                "AUTH_TOKEN": "secure_alpha_token"
            }
        }
    }
}
```

## 后续步骤

开始配置你的新视觉参数并排查任何设置异常，或探索其他迁移指南：

*   **[从 Claude Code 迁移](https://antigravity.google/docs/migration/claude-code)**、**[Codex](https://antigravity.google/docs/migration/codex)** 或 **[Cursor](https://antigravity.google/docs/migration/cursor)**：使用 Antigravity App 中内置的 `/migrate-agent-settings` skill，将 MCP 服务器、skills、规则和指令迁移到一个可逆的插件中。
*   **[设置、渲染与键位绑定](https://antigravity.google/docs/settings?tab=cli)**：自定义键盘快捷键、主题和屏幕缓冲区。
*   **[故障排查](https://antigravity.google/docs/cli/troubleshooting)**：了解如何解决身份验证锁定或路径问题。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：访问标准参数列表和斜杠命令映射。
