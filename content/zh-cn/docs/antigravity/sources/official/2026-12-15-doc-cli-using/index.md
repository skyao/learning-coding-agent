---
title: "CLI 设置与技巧"
linkTitle: "CLI 设置技巧"
date: 2026-12-15
originalTitle: "CLI settings and tips"
sourceUrl: "https://antigravity.google/docs/cli/using/"
altUrls: ["https://antigravity.google/docs/cli/using.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：说明 Antigravity CLI 的配置系统、常用技巧和键位绑定。配置文件位于 ~/.gemini/antigravity-cli/settings.json，/config 或 /settings 打开全屏设置面板，启动 flags（如 --sandbox、--dangerously-skip-permissions）可临时覆盖设置，会话内强制使用命令行覆盖直到重启。常用技巧包括 @ 触发文件路径补全、! 前缀直接运行终端命令、? 获取帮助、低 verbosity 减少工具调用噪音、/rewind 或 /undo 回退（Esc 两次打开 transcript 模式，v1.5.19+ inline 模式下为仅聊天 rewind 选择器）、/fork、/clear、/resume，关闭 CLI 时会打印恢复该会话的精确命令。键位可在 ~/.gemini/antigravity-cli/keybindings.json 自定义，删除该文件重置默认，键位仅适用于 CLI；cli.exit、cli.escape、cli.enter 不可禁用。

**保留理由**：给出 CLI 设置文件与启动覆盖机制、常用命令与快捷键速查，以及 keybindings.json 的编辑、重置与不可禁用键位规则。

---

CLI 设置与技巧

### 设置

Antigravity CLI 提供灵活的配置系统，用于自定义工作区行为、安全限制、编辑器偏好、视觉样式和性能：

*   **配置文件**：存储在纯 JSON 文件 `~/.gemini/antigravity-cli/settings.json` 中。
*   **设置面板**：输入 `/config` 或 `/settings` 打开全屏覆盖菜单，列出所有可用选项：
    *   选择一个设置以打开其选项列表或文本输入框。
    *   立即将你的选择保存到磁盘并返回主列表。
*   **覆盖**：某些设置可在启动时使用 CLI 标志覆盖（如 `--sandbox` 或 `--dangerously-skip-permissions`）：
    *   设置菜单会显示指示器，表明覆盖来自哪里（例如 _沙箱模式开启，已被 `--sandbox` 覆盖_）。
    *   你仍然可以编辑磁盘上的持久设置，但当前会话在重启前会强制使用命令行覆盖。

### 快速技巧

下表汇总常用快捷键和命令：

| 操作/功能 | 技巧/命令 |
| --- | --- |
| **自动补全文件路径** | `@` 触发路径建议 |
| **清除提示或打开 transcript** | 无流式输出时连按两次 Esc 清空提示框。agent 空闲且提示为空时，在全屏模式下打开 [transcript 模式](https://antigravity.google/docs/cli/conversations#browsing-and-rewinding-with-transcript-mode)，在 inline 模式（`v1.5.19+`）下打开仅聊天的回退选择器 |
| **终端命令** | 在提示开头使用 `!` 直接运行终端命令 |
| **帮助** | 输入 `?` 获取帮助并列出所有斜杠命令 |
| **减少工具调用噪音** | 在 `/config` 中把 verbosity 设为 **low**，以最少化大量工具调用的输出 |
| **管理权限** | 使用 `/config` 或 `/permissions` 控制权限 |
| **回退对话** | 使用 `/rewind` 或 `/undo` 回退对话历史及你的文件，或在空提示上连按两次 Esc 并选择一条提示，只回退对话 |
| **分叉对话** | 使用 `/fork` 在当前点分支对话，同时保留现有工作区 |
| **清除对话** | 使用 `/clear` 清空提示并开始新的对话会话 |
| **恢复对话** | 使用 `/resume` 列出并恢复之前的对话日志 |
| **自动保存恢复命令** | 关闭 CLI 时，它会自动打印恢复该特定会话所需的确切命令 |

### 键位绑定

Antigravity CLI 支持自定义键位绑定。你可以输入 `/keybindings` 或直接修改 JSON 文件来编辑：

*   **文件位置**：`~/.gemini/antigravity-cli/keybindings.json`。
*   **重置**：要重置为默认值，删除 `keybindings.json` 文件。

**默认键位绑定**

这些键位绑定仅适用于 Antigravity CLI。它们在 Antigravity App 中不生效。

| 操作/命令 | 按键 | 用途 |
| --- | --- | --- |
| **清除 TUI 屏幕** | Ctrl + L | 清除终端输出 |
| **Enter / 提交** | Enter | 提交提示或选项 |
| **提交（备用）** | Alt + M | 按与你的 **Queued Messages** 设置相反的方式发送一条消息：在当前步骤结束后发送而不是排队到本轮结束，或者排队而不是在轮次中途发送（`prompt.submit_alternate`） |
| **Escape / 取消** | Esc / Ctrl + C | Esc 停止流式输出、关闭菜单或清除提示。Ctrl + C 中断正在运行的轮次，连按两次则退出。 |
| **退出 CLI** | Ctrl + D | 终止 CLI TUI 会话 |
| **挂起 CLI** | Ctrl + Z | 将 CLI 会话推到终端后台 |
| **循环模式** | Shift + Tab | 在执行模式之间循环（`cli.cycle_mode`） |
| **编辑命令** | Ctrl + G | 当 agent 请求运行命令时，把该命令展开为 CLI 内的全屏编辑器，以便你在批准前修改它。此按键是固定的，不会打开你的外部编辑器。 |
| **确认否** | n | 拒绝执行终端命令 |
| **确认是** | y | 批准执行终端命令 |
| **打开编辑器** | Ctrl + G | 在外部编辑器（例如 `vim` 或 `nano`）中打开提示，编辑器通过 [`editor` 设置](https://antigravity.google/docs/settings?tab=cli)或 `$EDITOR` 选择。仅限 CLI：Ctrl + G 在 Antigravity App 中不会打开编辑器。 |
| **审查产物** | Ctrl + R | 打开 Artifact Review 面板 |
| **切换工具详情** | Ctrl + O | 展开或折叠详细的工具推理输出 |
| **跳到等待中的子代理** | Alt + J | 切换到下一个等待确认的子代理 |
| **批准子代理操作** | Ctrl + K | 在状态提醒中批准待处理的子代理操作 |
| **语音听写** | F5 | 启动或停止[语音听写](https://antigravity.google/docs/cli/commands/voice) |
| **重命名对话** | F2 | 在对话选择器中重命名高亮的对话（`item.rename`） |
| **删除对话** | F4 | 在对话选择器中删除高亮的对话（`item.delete`） |
| **粘贴文本** | Ctrl + V / Alt + V | 从剪贴板粘贴文本或媒体 |
| **重做文本编辑** | Ctrl + Shift + Z | 重做上一次撤销的文本更改 |
| **撤销文本编辑** | Ctrl + \_ / Ctrl + Shift + \- | 撤销上一次文本更改 |
| **提取（粘贴）** | Ctrl + Y | 从 kill ring 粘贴 |
| **向下导航** | ↓ | 在菜单列表中向下滚动 |
| **跳到末尾** | Ctrl + End | 将 TUI 视图直接跳到最底部 |
| **跳到顶部** | Ctrl + Home | 将 TUI 视图直接跳到最顶部 |
| **向左导航** | ← | 将提示光标左移 |
| **向下翻页** | PgDn | 将 TUI 向下滚动一页 |
| **向下半页** | Shift + ↓ | 将 TUI 向下滚动半页 |
| **向上翻页** | PgUp | 将 TUI 向上滚动一页 |
| **向上半页** | Shift + ↑ | 将 TUI 向上滚动半页 |
| **向右导航** | → | 将提示光标右移 |
| **Tab / 聚焦** | Tab | 自动补全选项或切换组件焦点 |
| **向上导航** | ↑ | 在菜单列表中向上滚动 |
| **插入换行** | Alt + Enter / Ctrl + J / Shift + Enter | 向提示添加换行而不提交 |

你可以在 JSON 文件中把单个操作映射到多个键位绑定。要禁用键位绑定，请将列表设为空（例如 `[]`）。如果文件格式有误，CLI 会使用有效的部分，并为出错的操作回退到默认值。

注意

**重要**：键位绑定 `cli.exit`、`cli.escape` 和 `cli.enter` 不能禁用。
