---
title: "终端 UI 键盘快捷键"
linkTitle: "TUI 键盘快捷键"
date: 2026-12-16
originalTitle: "Terminal UI keyboard shortcuts"
sourceUrl: "https://docs.grok.com/build/keyboard-shortcuts"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在 TUI 中按 `Ctrl+.`（在 Windows 以及不支持 Kitty 键盘协议的终端中为 `Ctrl+X`）可打开快捷键列表。文档列出发送提示、在提示与滚动区之间切换焦点、取消当前轮次、按 `Shift+Tab` 循环切换模式（Agent / Plan / Ask / Auto when available / Always-approve）等基础按键。回合运行期间 `Enter` 将提示加入队列，若在 `config.toml` 的 `[ui]` 或 `/settings` 中把 `follow_up_behavior` 设为 `steer`（默认是 `queue`），提示会在下一个工具或模型步骤被接管；`Ctrl+Enter` 或 `Ctrl+I` 表示立即发送。文档还涵盖滚动区、面板、会话与提示队列的按键，并说明 VS Code 系列终端、Apple Terminal 和 WezTerm 的按键差异。

**保留理由**：记录了 TUI 各区域的默认按键、回合运行中的队列与立即发送机制，以及不同终端下的按键映射差异。

---

终端 UI（Terminal UI）键盘快捷键

本页介绍终端 UI（Terminal UI）。关于 Agents Window，见 [Agents Window 中的键盘快捷键](https://docs.grok.com/build/agents-window/reference/keyboard-shortcuts)。

按 `Ctrl+.`（在 Windows 以及不支持 Kitty 键盘协议的终端中为 `Ctrl+X`）可在 TUI 内打开此列表；在当前上下文中不适用的条目会变暗。

表格给出每个按键的基础操作；回合运行期间的变化见[回合运行期间](#while-a-turn-is-running)，因终端而异的组合键见[终端差异](#terminal-differences)。

## 基础按键

| 按键 | 操作 |
| ---- | ------ |
| `Enter` | 发送提示词 |
| `Tab` | 在提示词和滚动回看区之间移动焦点 |
| `Esc` | 关闭菜单、浮层或搜索 |
| `Esc Esc` | 清空提示词；提示词为空时打开回退（rewind） |
| `Ctrl+C` | 取消正在运行的回合。当提示词有焦点且含有文本时，第一次按下会改为清空文本 |
| `Shift+Tab` | 循环切换模式（Agent（智能体）/ Plan（计划）/ Ask（询问）/ Auto when available（可用时自动）/ Always-approve（始终批准）） |
| `Ctrl+P`，或在提示词外按 `?` | 命令面板（command palette） |
| `Ctrl+.` / `Ctrl+X` | 键盘快捷键 |
| `F2` 或 `Ctrl+,` | 设置 |
| `Ctrl+Q` / `Ctrl+D` | 退出（按两次） |

## 回合运行期间

* `Enter` 会把提示词加入队列。当 `follow_up_behavior` 设为 `steer` 而不是默认的 `queue` 时（在 `config.toml` 的 `[ui]` 下，或 `/settings` 中的 Follow-up behavior（后续行为））：
  * 回合会在下一个工具或模型步骤接管该提示词。
  * 当回合正在等待子智能体（subagent）或后台命令且队列中没有其他内容时，`Enter` 改为立即发送。
* 立即发送（`Ctrl+Enter` 或 `Ctrl+I`；见[终端差异](#terminal-differences)）会取消回合并发送提示词。
  * 使用立即发送或 `Enter` 时，内置斜杠命令不会取消回合：大多数会立即运行，而由智能体运行的命令（例如 `/compact`）会进入队列。对 `/goal`、`/deep-research`、`/create-workflow` 这类技能或保存的工作流（以 `/<name>` 运行）执行立即发送，会像其他提示词一样取消回合。
  * 如果提示词为空且队列中有后续提示，`Enter` 或立即发送会取消回合并发送队首的提示词。如果队首是 `/compact`、`/flush`、`/dream`、`/loop` 或其他无法立即发送的后续提示，回合会继续运行，该后续提示会等待回合结束。队列为空时，两者都不会取消回合。
  * 在 `/goal` 期间，提示词或后续提示会为目标引导方向，而不是取消回合。
* `Esc` 从不会取消回合；它会显示提示，让你按 `Ctrl+C`。`Esc Esc` 不会清空提示词，也不会打开回退。

## 输入

| 按键 | 操作 |
| ---- | ------ |
| `Ctrl+Enter` 或 `Ctrl+I` | 回合运行期间立即发送 |
| `Shift+Enter` | 换行——在多行模式下为发送（在不支持 `Shift+Enter` 的地方为 `Alt+Enter`） |
| `Ctrl+M` | 切换多行输入 |
| `Ctrl+S` 或 `Alt+S` | 暂存提示词；提示词为空时恢复暂存的内容 |
| `↑` | 提示词为空时，若提示队列有条目则聚焦提示队列，否则浏览提示历史。用 `/history` 搜索历史 |
| `!` | 在空提示词上进入 shell 模式 |

## 滚动回看区

按 `Tab` 聚焦滚动回看区（scrollback），然后导航。字母键无论是否按 `Shift`，都需要 vim 模式（`/vim-mode`，或在 `config.toml` 的 `[ui]` 下设置 `vim_mode = true`）；`Ctrl` 组合键和方向键等价键始终可用。

| 按键 | 操作 |
| ---- | ------ |
| `j` / `↓`，`k` / `↑` | 选择下一条 / 上一条 |
| `Shift+L` / `Shift+→`，`Shift+H` / `Shift+←` | 下一回合 / 上一回合 |
| `Shift+J`、`Shift+K` | 下一回合 / 上一回合，从视图顶部而非当前选中项开始计数 |
| `g`、`Shift+G` | 跳到顶部 / 底部 |
| `Ctrl+U`、`Ctrl+D` | 向上 / 向下滚动半页 |
| `Page Up`、`Page Down` | 向上 / 向下滚动一页 |
| `h` / `←`，`l` / `→` | 折叠 / 展开选中的条目 |
| `e`、`Shift+E` | 展开或折叠一个条目 / 所有条目 |
| `Ctrl+E` | 切换所有思考块（thinking blocks） |
| `r` | 切换原始 Markdown 视图 |
| `y`、`Shift+Y` | 复制内容 / 复制命令或路径 |
| `Enter` 或 `Ctrl+F` | 在全屏查看器中打开选中的块 |
| `/` | 搜索滚动回看区（vim 模式） |
| `x` | 终止选中的后台任务 |

## 面板和会话

| 按键 | 操作 |
| ---- | ------ |
| `Ctrl+T` | 切换[待办面板（todo pane）](https://docs.grok.com/build/features/sessions#todos)（智能体屏幕） |
| `Ctrl+B` | 将正在运行的命令发送到后台 |
| `Ctrl+;` 或 `Ctrl+'` | 切换提示队列 |
| `Ctrl+R` | 打开会话（与 `/resume` 相同）。当滚动回看区有焦点且 `[ui] mouse_reporting_toggle` 开启时，改为切换鼠标捕获 |
| `Ctrl+L` | 打开扩展 |
| `Ctrl+G` | 切换[任务面板（tasks pane）](https://docs.grok.com/build/features/background-tasks) |
| `Ctrl+O` | 切换始终批准（always-approve） |
| `Ctrl+N` | 新建会话（按两次） |
| `Ctrl+M` | 在提示词没有焦点时选择模型 |
| `Ctrl+\` | 打开 [Agent Dashboard](https://docs.grok.com/build/features/dashboard) |

## 提示队列

按 `Ctrl+;`，或在空提示词上按 `↑` 聚焦提示队列，然后对选中的提示词执行操作。

| 按键 | 操作 |
| ---- | ------ |
| `j` / `↓`，`k` / `↑` | 选择下一条 / 上一条排队提示词 |
| `e` 或 `Enter` | 编辑选中的提示词；`Enter` 保存编辑，`Esc` 取消编辑 |
| `Shift+J`、`Shift+K` | 将选中的提示词下移 / 上移 |
| `x`、`Delete` 或 `Backspace` | 删除选中的提示词 |
| `Ctrl+Enter` 或 `Ctrl+I` | 立即发送：取消正在运行的回合并发送选中的提示词 |

## 终端差异

* VS Code 系列终端（VS Code、Grok Build 编辑器、Windsurf、Zed）：
  * 退出只能用 `Ctrl+D`。
  * 立即发送是 `Ctrl+L`。
  * `Ctrl+L` 不打开扩展；请使用 `/plugins`。
  * 向下滚动半页是 `Shift+D`，仅在 vim 模式下可用。
  * 在本地 Mac 上，`Ctrl+;` 和 `Ctrl+'` 常常无法传入，因此 `Ctrl+4` 会切换提示队列。`Ctrl+\` 会以 `Ctrl+4` 传入，也会切换它，因此请用 `/dashboard` 打开 Agent Dashboard。
  * 使用 `Alt+Enter` 换行。
* Apple Terminal：
  * 在提示词和提示队列中，立即发送是 `Ctrl+O`，因为该终端无法把 `Ctrl+Enter` 或 `Ctrl+I` 作为不同的键发送。
  * 在其他面板中，以及提示词中没有什么可以立即发送时（没有回合在运行，或提示词和提示队列都为空），`Ctrl+O` 会切换始终批准。在没有回合运行的提示队列中，它什么也不做。
* WezTerm 需要 `enable_kitty_keyboard = true` 才能使用 `Ctrl+Enter` 和 `Shift+Enter`。

见[终端支持（Terminal Support）](https://docs.grok.com/build/cli/terminal-support)了解修复方法和诊断信息。
