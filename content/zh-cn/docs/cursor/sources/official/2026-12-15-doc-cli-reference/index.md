---
title: "CLI 参考"
linkTitle: "CLI 参考"
date: 2026-12-15
originalTitle: "CLI reference"
sourceUrl: "https://docs.grok.com/build/cli/reference"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：无参数运行 `grok` 启动交互式 TUI，页面列出常用子命令与参数。子命令覆盖登录登出（含 `--device-auth`）、`grok inspect`、`models`、`mcp`、`plugin` 及 marketplace、`sessions`、`export`/`import`（从 Claude Code 导入会话）、`memory clear`、`worktree`、`dashboard`、`agent stdio`、`wrap`、`update`（含 `--legacy-stable` 回退旧版）、`version`、`completions`、`setup`。常用参数包括 `--cwd`、`-r`/`-c`/`-s`、`--fork-session`、`-w`/`--ref`、`-m`/`--effort`、`--always-approve`（别名 `--yolo`）、`--allow`/`--deny`、`--sandbox`、`--rules`、`--system-prompt-override`、`--tools`/`--disallowed-tools`、`--max-turns` 及若干功能开关。与 Claude Code 重叠的参数名（如 `--allowedTools`、`--dangerously-skip-permissions` 等）也作为别名接受。

**保留理由**：集中列出 Grok Build CLI 的子命令与常用标志，便于对照其他 CLI 产品的命令设计。

---

CLI 参考

不带参数运行 `grok` 会启动交互式 TUI。本页列出你最可能用到的子命令和标志；完整集合请运行 `grok --help` 或 `grok <subcommand> --help`。

## 子命令

| 命令 | 作用 |
| ------- | ------------ |
| `grok login` | 登录。`--device-auth` 用于无头或远程环境的设备码认证 |
| `grok logout` | 退出登录并清除缓存的凭据 |
| `grok inspect [--json]` | 显示 Grok 为此目录发现的配置：规则、技能、插件、钩子和 MCP 服务器 |
| `grok models` | 列出可用模型 |
| `grok mcp <list\|add\|remove\|doctor>` | 管理 MCP 服务器——见 [MCP 服务器](https://docs.grok.com/build/features/mcp-servers) |
| `grok plugin <list\|install\|uninstall\|update\|enable\|disable\|details\|validate>` | 管理插件 |
| `grok plugin marketplace <list\|add\|remove\|update>` | 管理插件市场（marketplace）来源 |
| `grok sessions <list\|search\|delete>` | 列出、搜索或删除会话——见[会话](https://docs.grok.com/build/features/sessions) |
| `grok export <session-id> [output]` | 将会话记录导出为 Markdown |
| `grok import [targets...]` | 从 Claude Code 导入会话 |
| `grok memory clear [--workspace\|--global\|--all]` | 清除跨会话记忆文件 |
| `grok worktree <list\|show\|rm\|gc>` | 管理为会话创建的 git worktree——见 [Worktrees](https://docs.grok.com/build/features/worktrees) |
| `grok dashboard` | 打开 [Agent Dashboard](https://docs.grok.com/build/features/dashboard) |
| `grok agent stdio` | 作为 ACP 智能体通过 stdin/stdout 运行——见[无头与脚本化](https://docs.grok.com/build/cli/headless-scripting#acp) |
| `grok wrap <command...>` | 在转发 OSC 52 剪贴板写入的本地 PTY 中运行命令——见[终端支持](https://docs.grok.com/build/cli/terminal-support) |
| `grok update` | 检查更新或安装特定版本（`--check`、`--version <V>`、`--alpha`、`--stable`） |
| `grok update --legacy-stable` | 从新 CLI 回到旧版 Grok CLI。见[如何回到更早的版本？](https://docs.grok.com/build/whats-new#how-do-i-go-back-to-an-earlier-version) |
| `grok version` | 打印版本信息 |
| `grok completions <shell>` | 生成 shell 补全脚本 |
| `grok setup` | 获取并安装托管配置 |

## 常用标志

无头运行的标志（`-p`、`--output-format` 及相关标志）在[无头与脚本化](https://docs.grok.com/build/cli/headless-scripting)中介绍。

| 标志 | 作用 |
| ---- | ------------ |
| `--cwd <PATH>` | 工作目录 |
| `-r, --resume [<ID>]` | 按 ID 恢复会话；省略 ID 则恢复最近的会话 |
| `-c, --continue` | 继续当前目录最近的会话 |
| `-s, --session-id <UUID>` | 为新会话使用指定的 UUID |
| `--fork-session` | 恢复时分叉为新的会话 ID |
| `-w, --worktree [<NAME>]` | 在新的 git worktree 中启动会话 |
| `--ref <REF>` | 用作 worktree 基础的分支、标签或提交 |
| `-m, --model <MODEL>` | 使用的模型 ID |
| `--effort <LEVEL>` | 推理力度 |
| `--always-approve` | 自动批准所有工具执行（别名 `--yolo`） |
| `--allow <RULE>`, `--deny <RULE>` | 权限规则——见[权限](https://docs.grok.com/build/features/permissions) |
| `--sandbox <PROFILE>` | 沙箱配置文件——见[沙箱](https://docs.grok.com/build/features/sandbox) |
| `--rules <TEXT>` | 追加到系统提示词的额外规则 |
| `--system-prompt-override <TEXT>` | 完全替换系统提示词 |
| `--tools <LIST>`, `--disallowed-tools <LIST>` | 允许或移除内置工具 |
| `--max-turns <N>` | 智能体最大轮数 |
| `--no-plan`, `--no-subagents`, `--no-memory`, `--disable-web-search` | 为本次会话禁用某个功能 |
| `--experimental-memory` | 启用跨会话记忆 |
| `--oauth` | 在欢迎屏幕开始认证时使用 OAuth |

在名称重叠之处，接受 Claude Code 的标志名作为别名：`--allowedTools`、`--disallowedTools`、`--append-system-prompt`、`--system-prompt` 和 `--dangerously-skip-permissions`。
