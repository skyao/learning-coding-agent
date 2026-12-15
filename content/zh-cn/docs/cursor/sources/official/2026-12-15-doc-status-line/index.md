---
title: "状态栏"
linkTitle: "状态栏"
date: 2026-12-15
originalTitle: "Status line"
sourceUrl: "https://docs.grok.com/build/features/status-line"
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

**内容摘要**：状态栏是可选的一行实时会话信息，可显示模型、上下文窗口用量、花费或自定义脚本输出，默认关闭，在 `~/.grok/config.toml` 的 `[ui.status_line]` 中配置并重启 Grok 生效。`type` 可选 `builtin`、`command`、`disabled`，内置项包括 `cwd`、`model`、`context`、`cost`、`turn-timer`、`session-name`，默认按 `cwd`、`model`、`context` 顺序显示。`command` 模式运行脚本并从 stdin 传入包含 `model.display_name`、`context_window.used_percentage`、`workspace.branch`、`cwd` 等字段的 JSON，可用 `refresh_interval` 定时刷新。Grok 只从用户或管理员配置读取该节，克隆仓库无法设置状态栏；可用 `grok inspect` 排查配置问题，脚本失败时显示退出码、超时或信号信息。

**保留理由**：记录状态栏的内置项含义、脚本 JSON 输入字段、刷新与错误提示等配置细节。

---

状态栏

状态栏是可选的一行，显示实时会话值。它可以显示模型、上下文窗口用量、花费，或你提供的脚本的输出。

在全屏视图中，该行位于快捷键栏上方。在极简模式下，它位于提示词信息行下方。欢迎屏幕以及全屏子代理视图打开时该行隐藏。状态栏默认关闭。

## 配置状态栏

在 `~/.grok/config.toml` 中添加 `[ui.status_line]` 小节。重启 Grok。

`type` 键选择模式。`builtin` 显示 Grok 渲染的值。`command` 运行你的脚本。`disabled` 不显示任何内容。

Grok 只从你自己的配置或管理员管理的配置中读取此小节。克隆的仓库无法设置状态栏。

### 内置项

各项按你列出的顺序出现。较长的值用省略号缩短。

```toml
[ui.status_line]
type = "builtin"
items = ["cwd", "model", "context"]   # default when omitted
```

默认集合的渲染效果例如：`my-project │ Grok 4.5 │ 12% ctx`。

| 项 | 描述 |
| --- | --- |
| `cwd` | 当前目录的名称。 |
| `model` | 模型的显示名称。 |
| `context` | 上下文窗口用量，以百分比表示。在自动压缩阈值处，或当智能体未报告阈值时在 80% 处，该值变为琥珀色。 |
| `cost` | 此 Grok 进程的花费。低于 $0.005 时隐藏。恢复的会话从恢复时开始计算。 |
| `turn-timer` | 当前轮次的已用时间，满一秒后显示。 |
| `session-name` | 会话名称（如果已设置）。 |

### 命令脚本

将 `type` 设为 `command`。把 `command` 指向脚本路径或内联 shell 命令。开头的 `~/` 会展开为你的主目录。

这些配方使用 POSIX shell。它们在 macOS 和 Linux 上经过测试。`command` 状态栏在 Windows 上未经过测试。

1. 保存 `~/.grok/statusline.sh`。脚本从标准输入读取 JSON 并打印一行。此示例使用 [`jq`](https://jqlang.org/)：

   ```bash
   #!/bin/sh
   payload=$(cat)
   model=$(printf '%s' "$payload" | jq -r '.model.display_name // "?"')
   ctx=$(printf '%s' "$payload" | jq -r '.context_window.used_percentage // 0')
   printf '%s │ %s%% ctx\n' "$model" "$ctx"
   ```

2. 运行 `chmod +x ~/.grok/statusline.sh`。没有可执行位的文件会显示 `[status line: could not start the script: …]`。

3. 设置命令：

   ```toml
   [ui.status_line]
   type = "command"
   command = "~/.grok/statusline.sh"
   ```

4. 重启 Grok。会话激活后该行出现。

脚本从标准输入接收一个 JSON 对象。常见字段有 `model.display_name`、`context_window.used_percentage`、`workspace.branch` 和 `cwd`。Grok 会省略它无法确定的字段。请防范缺失的键（在 jq 中用 `// "?"`）。

空闲会话不会重新运行脚本。在 `command` 行上设置 `refresh_interval`（秒）以也按定时器运行它。该键在 `builtin` 或 `disabled` 下不起作用。`grok inspect` 仍会在那里报告它。

在配置脚本之前先测试脚本：

```bash
~/.grok/statusline.sh <<'JSON'
{"workspace": {"current_dir": "/tmp/demo", "branch": "main"}, "model": {"display_name": "Grok 4.5"}}
JSON
```

### 禁用状态栏

将 `type` 设为 `disabled`。`off`、`none` 和 `hidden` 含义相同。移除 `[ui.status_line]` 小节也会禁用该行。

## 故障排查

Grok 在启动时读取 `[ui.status_line]`。编辑 `config.toml` 后请重启 Grok。

`grok inspect` 列出该小节中的问题。以 `[ui.status_line]` 开头的一行指明 Grok 无法读取的键。

打印空内容并失败的脚本会显示 `[status line: exit N]`。超时会显示 `[status line: timed out]`。被杀死会显示 `[status line: killed by signal]`。启动失败（包括缺少可执行位）会显示 `[status line: could not start the script: …]`。标准错误从不显示。用 `--debug` 运行 Grok 可读取它。
