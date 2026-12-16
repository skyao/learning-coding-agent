---
title: "Vim 编辑模式"
linkTitle: "Vim 编辑模式"
date: 2026-12-16
originalTitle: "Vim editor mode"
sourceUrl: "https://antigravity.google/docs/cli/vim-editor-mode/"
altUrls: ["https://antigravity.google/docs/cli/vim-editor-mode.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity CLI 的 Vim 编辑模式为提示词框、/diff 评论编辑器和 artifact 评审评论编辑器提供模态 Vim 键位，默认关闭。可在 /settings 面板或 ~/.gemini/antigravity-cli/settings.json 中把 editorMode 设为 vim，并用 vimInsertFirst 控制新提示是否以 INSERT 模式开始；该设置不同于选择外部编辑器的 editor 设置。页面列出模式切换、光标移动、单键编辑、操作符、文本对象、可视选择和计数前缀（上限 9999）的完整键位，并说明 Enter、Ctrl+S、Ctrl+Enter 和 ZZ 在不同模式下的提交行为。只有三条提交/换行动作可在 ~/.gemini/antigravity-cli/keybindings.json 中重映射，自定义状态栏可通过 JSON 负载中的 vim.mode 字段显示当前模式。

**保留理由**：提供 CLI 内嵌 Vim 模式的完整键位表、行为差异、配置键、不可重映射限制和状态栏集成方式。

---

Vim 编辑模式（Vim editor mode）

适用于：Antigravity CLI

使用模态 Vim 键位编辑提示词，而不是默认的扁平文本编辑器。

Vim 编辑模式替换了 CLI 中每个多行输入界面的编辑模型：

| 界面 | 在此编辑的内容 |
| --- | --- |
| 提示词框（prompt box） | 发给智能体的消息，包括多行提示词和斜杠命令。 |
| [`/diff`](https://antigravity.google/docs/cli/commands/diff) 中的评论编辑器 | 你在已更改文件上留下的审查评论。 |
| 产物审查面板中的评论编辑器 | 在接受生成的[产物](https://antigravity.google/docs/cli/artifacts)之前对其给出的反馈。 |

它还会在帮助浮层中增加一个 `vim` 标签页，并在[状态栏](https://antigravity.google/docs/cli/statusline)上增加模式徽标。

## 启用 Vim 编辑模式

Vim 编辑模式默认关闭。可以在交互式设置面板中开启，也可以直接在 `settings.json` 中开启。

### 使用设置面板

要在设置面板中启用 Vim 编辑模式，请按以下步骤操作：

1.  在提示词面板中输入 `/settings` 并按 Enter。
2.  使用 ↑/↓ 导航到 **Editor Mode**。
3.  按 Enter 选择 `vim`。
4.  设置 **Editor Mode** > **Insert First** 以选择每个提示词开始时所在的模式。保持 `off` 则在普通模式（NORMAL）下开始，设为 `on` 则在插入模式（INSERT）下开始，此时直接按 Enter 即提交。参见[以插入模式开始](#start-in-insert-mode)。
5.  按 Esc 保存并关闭编辑器。

### 使用 `settings.json`

在你的配置档案中设置 `editorMode`：

```json
{
    "editorMode": "vim",
    "vimInsertFirst": false
}
```

CLI 在启动时从 `~/.gemini/antigravity-cli/settings.json` 加载此文件。`editorMode` 接受 `"default"` 和 `"vim"`。`vimInsertFirst` 控制每个新提示词开始时所在的模式，仅在 `editorMode` 为 `"vim"` 时生效；参见[以插入模式开始](#start-in-insert-mode)。

> **注意：** `editorMode` 与 [`editor` 设置](https://antigravity.google/docs/settings?tab=cli)无关。`editor` 选择 Ctrl + G 启动的外部程序，因此把 `editor` 设为 `"vim"` 会在单独的窗口中打开 Vim，对提示词本身没有任何影响。`editorMode` 才是控制 CLI 提示词内部模态编辑的设置。

## 在模式之间切换

Vim 编辑模式以普通模式启动。按 `i` 输入，按 Esc 返回普通模式。

| 命令 | 操作 | 起始模式 |
| --- | --- | --- |
| Esc / Ctrl + C | 进入普通模式 | 插入、可视（VISUAL） |
| `i` | 在光标前插入 | 普通 |
| `I` | 在首个非空白字符处插入 | 普通 |
| `a` | 在光标后插入 | 普通 |
| `A` | 在行尾插入 | 普通 |
| `o` | 在下方打开新行并插入 | 普通 |
| `O` | 在上方打开新行并插入 | 普通 |
| `v` | 开始按字符选择 | 普通 |
| `V` | 开始按行选择 | 普通 |

状态栏会报告当前模式：

| 模式 | 徽标 |
| --- | --- |
| 普通（NORMAL） | 无 |
| 插入（INSERT） | `-- INSERT --` |
| 可视（VISUAL） | `-- VISUAL --` |
| 可视行（VISUAL LINE） | `-- V-LINE --` |

徽标区域为空表示你处于普通模式。如果你运行[自定义状态栏](#show-the-mode-in-a-custom-status-line)，它会替换此徽标，除非你将其与默认状态栏叠加。

> **提示：** 在普通模式下按 ? 打开快捷键浮层，或运行 `/help` 并选择 `vim` 标签页查看完整速查表。

## 提交提示词

Enter 在每种模式下的行为不同，因此你可以编写多行提示词而不会意外提交。

| 场景 | Enter | Ctrl + S / Ctrl + Enter | `ZZ` |
| --- | --- | --- | --- |
| 普通模式 | 提交 | 提交 | 提交 |
| 插入模式 | 插入换行 | 提交 | — |
| 插入模式，insert-first 开启 | 提交 | 提交 | — |

`ZZ` 在普通模式和可视模式下提交，符合编写并退出缓冲区的肌肉记忆。

### 以插入模式开始

当你希望每个新提示词都以插入模式开始、直接按 Enter 即提交时，设置 `vimInsertFirst`。这保留了默认的输入体验，同时只需一个 Esc 即可回到普通模式。

```json
{
    "editorMode": "vim",
    "vimInsertFirst": true
}
```

**Editor Mode** > **Insert First** 选项仅在 **Editor Mode** 设为 `vim` 时出现在 `/settings` 中。它在默认模式下没有效果。

## 移动光标

所有移动命令在普通模式和可视模式下均可单独使用，也可作为操作符的目标。

| 键 | 移动 |
| --- | --- |
| `h` `l` | 左、右 |
| `j` `k` | 下、上 |
| `0` `$` | 行首、行尾 |
| `^` | 行内首个非空白字符 |
| `w` `b` `e` | 下一个词、上一个词、词尾 |
| `W` `B` `E` | 同上，但把以空白分隔的块视为词 |
| `gg` `G` | 输入开头、输入结尾 |
| `f{char}` `F{char}` | 跳到下一个或上一个 `{char}` 上 |
| `t{char}` `T{char}` | 停在下一个或上一个 `{char}` 的前一个字符处 |
| `;` `,` | 向前、向后重复上一个 `f`/`F`/`t`/`T` |

## 编辑文本

编辑命令分为三组：立即执行的单键命令、等待移动命令的操作符（operators），以及选择分隔区域的文本对象（text objects）。

### 单键命令

| 键 | 操作 |
| --- | --- |
| `x` | 删除光标下的字符 |
| `r{char}` | 用 `{char}` 替换光标下的字符 |
| `D` `C` | 从光标删除或更改到行尾 |
| `o` `O` | 在下方或上方打开新行并进入插入模式 |
| `p` `P` | 在光标后或前粘贴 |
| `u` `U` | 撤销、重做。Ctrl + R 不执行重做；它会打开产物审查 |

在普通模式下，你可以在移动命令、操作符、单键操作和文本对象前加数字计数（最大 `9999`）。计数在可视模式下也适用于移动命令，例如 `3w` 将选区扩展三个词。单独的 `0` 仍会移动到行首，而跟在另一个数字后的 `0` 会继续组成多位数计数（例如 `10l`）。在普通模式下，按 Esc 取消待定的计数。

以下示例展示普通模式下常见的计数组合：

```text
3w     Move forward three words
5j     Move down five lines
2fx    Jump to the second "x" on the line
3dd    Delete three lines
3dw    Delete three words
2d3w   Multiply operator and motion counts (deletes six words)
3x     Delete three characters
3rX    Replace three characters with "X"
3p     Paste three times
3u     Undo three changes
2di(   Delete inside the second enclosing (or next) parenthesized pair
```

计数前缀也适用于 `G`、`gg` 和 `$`（例如，`3G` 或 `3gg` 跳到第 3 行）。不支持用 `.` 重复上一次更改。

只有一个无名寄存器，而不是通常的 `"a`–`"z` 集合。删除操作会填充它，因此 `x`、`D`、`C`、`d` 和 `c` 留下的文本都可以用 `p` 粘贴回来。

粘贴会识别行级内容（linewise-aware）。用 `dd` 或 `yy` 复制的文本会粘贴到下方（`p`）或上方（`P`）的新行；其他内容则粘贴在行内。

### 操作符和移动命令

将操作符与任意移动命令组合，即可作用于其覆盖的范围。

| 操作符 | 操作 | 词形式 | 整行 |
| --- | --- | --- | --- |
| `d` | 删除 | `dw` `de` `db` | `dd` |
| `c` | 更改（删除，然后进入插入模式） | `cw` `ce` `cb` | `cc` |
| `y` | 复制 | `yw` `ye` `yb` | `yy` |

```text
dw     Delete to the start of the next word
d$     Delete to the end of the line
c^     Change back to the first non-blank character
yG     Yank to the end of the input
dfx    Delete forward through the next "x"
```

`cw` 更改到当前词的末尾，与真正的 Vim 一致。

### 文本对象

将操作符与 `i`（内部，inside）或 `a`（周围，around）以及分隔符配对。

| 对象 | 选择 |
| --- | --- |
| `iw` `aw` | 一个词，包含或不包含周围空白 |
| `iW` `aW` | 以空白分隔的块 |
| `i"` `a"` `i'` `a'` | 单引号或双引号中的文本 |
| `i(` `a(` `i)` `a)` | 圆括号中的文本 |
| `i[` `a[` `i]` `a]` | 方括号中的文本 |
| `i{` `a{` `i}` `a}` | 花括号中的文本 |

反引号同理：将 `i` 或 `a` 与反引号配对可选择行内代码。

```text
ci"    Change the text inside the nearest quotes
da(    Delete a parenthesized group, parentheses included
yiw    Yank the word under the cursor
```

## 使用选区

按 `v` 或 `V` 选择，用任意移动命令移动，然后应用命令。再次按 `v` 或 `V`，或按 Esc，即可退出。

| 键 | 对选区的操作 |
| --- | --- |
| `d` `x` | 删除 |
| `c` | 更改 |
| `y` | 复制 |
| `r{char}` | 将每个选中字符替换为 `{char}` |
| `~` | 切换大小写 |
| `u` `U` | 小写、大写 |

> **注意：** `~`、`u` 和 `U` 仅在可视模式下更改大小写。在普通模式下，`u` 和 `U` 分别是撤销和重做。

## 运行斜杠命令和 shell 命令

在普通模式下按 / 或 !。CLI 会插入该字符并切换到插入模式，因此无需先按 `i` 即可使用斜杠命令和 shell 命令。

```text
/settings     Open the settings panel from NORMAL mode
!ls -la       Run a shell command from NORMAL mode
```

## 自定义提交和换行键

三个 Vim 动作可在 `~/.gemini/antigravity-cli/keybindings.json` 中重新映射。以下是默认值：

```json
{
    "vim.insert.insert_newline": ["alt+enter", "ctrl+j", "enter", "shift+enter"],
    "vim.insert.submit": ["ctrl+enter", "ctrl+s"],
    "vim.normal.submit": ["ctrl+enter", "ctrl+s"]
}
```

移动命令、操作符和文本对象是固定的，无法重新映射。

### 仅在普通模式下用 Enter 提交

这是默认行为。Enter 在普通模式下提交，在插入模式下插入换行，因此你可以自由输入，然后用 Esc Enter 两个键提交。无需任何配置。保持 `vimInsertFirst` 为关闭：

```json
{
    "editorMode": "vim",
    "vimInsertFirst": false
}
```

### 在插入模式下也用 Enter 提交

将 `enter` 从 `vim.insert.insert_newline` 移出并放入 `vim.insert.submit`。Shift + Enter、Alt + Enter 和 Ctrl + J 仍会插入换行：

```json
{
    "vim.insert.insert_newline": ["alt+enter", "ctrl+j", "shift+enter"],
    "vim.insert.submit": ["ctrl+enter", "ctrl+s", "enter"]
}
```

将 `vimInsertFirst` 设为 `true` 也能在不编辑键位的情况下实现相同的提交行为，但它同时会改变每个新提示词开始时所在的模式。

> **警告：** Enter 在普通模式下始终提交。重新映射 `vim.normal.submit` 只会添加按键；它永远不会移除 Enter。

## 在自定义状态栏中显示模式

[自定义状态栏](https://antigravity.google/docs/cli/statusline)会替换内置状态栏，模式徽标也随之消失。有两种方法可以恢复模式显示。

保留内置状态栏并在其下方叠加你的脚本：

```json
{
    "statusLine": {
        "type": "command",
        "command": "~/.gemini/antigravity-cli/statusline.sh",
        "stack_with_default": true
    }
}
```

或者自行渲染模式。当 `editorMode` 为 `"vim"` 时，通过管道传给脚本的 JSON 负载会携带一个 `vim` 对象：

```json
{
    "vim": {
        "mode": "INSERT"
    }
}
```

`mode` 为 `NORMAL`、`INSERT`、`VISUAL` 或 `VISUAL LINE`。当 Vim 编辑模式关闭时，该字段完全不存在，因此脚本可以用它是否存在来检查是否启用：

```bash
#!/bin/bash
input=$(cat)
mode=$(echo "$input" | jq -r '.vim.mode // empty')
[ -n "$mode" ] && printf -- '-- %s -- ' "$mode"
echo "$input" | jq -r '.model.display_name'
```

> **注意：** `vim.mode` 报告 `NORMAL`，而内置徽标在该模式下不渲染任何内容。打印所有模式的脚本会显示内置状态栏从不显示的 `-- NORMAL --` 徽标。

## 快速参考

## 后续步骤

探索以下指南以进一步自定义你的编辑体验：

*   **[设置、渲染和键位](https://antigravity.google/docs/settings?tab=cli)**：配置其余偏好设置并重新映射按键。
*   **[状态栏自定义](https://antigravity.google/docs/cli/statusline)**：控制状态栏在 Vim 模式徽标旁报告的内容。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查找每个配置键和默认键位。
