---
title: "代码搜索命令（/codesearch）"
linkTitle: "代码搜索命令"
date: 2026-12-16
originalTitle: "Code search command (/codesearch)"
sourceUrl: "https://antigravity.google/docs/cli/commands/codesearch/"
altUrls: ["https://antigravity.google/docs/cli/commands/codesearch.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档说明 Antigravity CLI 的代码搜索命令 /codesearch（别名 /cs 和 /search）已被移除，不再出现在 /help 或 / 自动补全中，运行时会提示 The code search feature has been removed.，要求直接让 agent 搜索工作区；下文仅作旧版 CLI 参考。该命令在 TUI 内打开全屏 Code Search 面板，按文件分组显示匹配及上下各一行上下文，支持 ↑/↓（或 K/J）逐条移动、←/→ 切换文件分组、Enter 用内置文件查看器打开、Ctrl + G 用外部编辑器打开、Esc 关闭并取消搜索。查询默认按正则表达式解释并忽略大小写（含大写字母时为 smart case），可用 -F 或 --literal 关闭正则，用 f:（别名 file:、path:）加 glob 过滤文件路径，前缀 - 表示排除。在文件查看器中可按 C 为某行添加行内注释，按删除键 D 删除；退出时选择 Y 会把注释以 <file>:<line>: <comment> 格式作为下一条消息发给 agent。

**保留理由**：记录了 /codesearch 已被移除的现状及旧版规则的交互细节：快捷键表、查询语法（-F、f: 过滤）和行级注释回传格式。

---

代码搜索命令（/codesearch）

适用于：Antigravity CLI

已从 Antigravity CLI 移除

`/codesearch` 命令（及其别名 `/cs` 和 `/search`）已从 Antigravity CLI 中移除。它不再出现在 `/help` 或 `/` 自动补全中，运行它会打印 `The code search feature has been removed.`（译注：意为「代码搜索功能已被移除」）。请改为直接让智能体搜索你的工作区。以下各节作为旧版 CLI 的参考保留。

在 TUI 内部以交互方式搜索工作区中的代码，无需离开会话或打断智能体。

## 概览

`/codesearch` 命令会打开一个全屏的 **Code Search** 面板，在当前工作区中执行搜索，按文件分组显示匹配项，并附带上下文且高亮显示匹配文本。它便于快速定位符号、字符串或模式，然后直接跳转到匹配行所在的文件。`/codesearch` 直接查询你的工作区并即时返回结果。

该命令有两个别名：`/cs` 和 `/search`。

## 运行搜索

要从 TUI 搜索工作区，请按以下步骤操作：

1.  在提示词框中输入 `/codesearch`，后跟你的查询。
2.  按 Enter。

```text
/codesearch UserSession
```

**Code Search** 面板会打开，并在找到匹配项时逐步流式显示结果，在头部显示实时结果计数，并按文件对匹配项分组。每个匹配项显示上方和下方各一行上下文，匹配文本高亮显示：

![Code Search 面板显示按文件分组的查询匹配项，结果高亮显示](images/img-01-7ed547.png)

### 导航与控制

面板由键盘驱动：

| 键 | 操作 |
| --- | --- |
| ↑ / ↓（或 K / J） | 在单个匹配项之间移动 |
| ← / → | 跳到上一个 / 下一个文件分组 |
| Enter | 在文件查看器中打开高亮结果并定位到匹配行 |
| Ctrl + G | 在外部编辑器中打开高亮结果并定位到匹配行 |
| Esc | 关闭面板并返回提示词，取消仍在进行中的搜索 |

## 查询语法

默认情况下，查询被解释为**正则表达式**，匹配不区分大小写，除非查询中包含大写字母（智能大小写，smart case）。

### 字面量（固定字符串）匹配

在查询中的任意位置添加 `-F`（或 `--literal`）可禁用正则表达式并按字面量匹配文本。当查询包含 `.`、`(` 或 `*` 等正则元字符时很有用：

```text
/codesearch -F map[string]*UserSession
```

### 按文件路径过滤

使用 `f:`（别名 `file:` 和 `path:`）后跟 glob，将搜索限制在某些文件。在过滤器前加 `-` 则改为_排除_匹配的文件：

```text
/codesearch f:store.go Session
```

```text
/codesearch -f:*_test.go NewUserSession
```

![使用 f: 路径过滤器限定到单个文件的 Code Search 面板](images/img-02-60aeba.png)

## 打开文件并对行添加评论

Code Search 不只是查看器——你可以打开任意结果，并在不离开 CLI 的情况下向智能体提供精确到行的反馈。

### 打开结果

用 ↑ / ↓ 高亮一个匹配项并按 Enter，在内置文件查看器中打开该文件并滚动到匹配行。改为按 Ctrl + G 可在外部编辑器中打开它。

在文件查看器内部，页脚显示可用操作：

```text
↑/↓ scroll · pgup/pgdown page · shift+g bottom · g top · c comment · ctrl+g editor · / search
```

### 对特定行添加评论

要在文件查看器中给特定行附加评论，请按以下步骤操作：

1.  将光标（↑ / ↓）移到想要标注的行。
2.  按 C 打开该行的行内评论编辑器。
3.  输入你的注释。使用 Shift + Enter（或 Alt + Enter）换行，按 Enter 保存。

保存的评论会关联到该行存储，并在装订线（gutter）中标记一个 💬 图标。可对任意多行重复此操作。要删除评论，将光标放在该行并按删除键（D）。

![在从 Code Search 打开的文件查看器中留下行评论](images/img-03-6b70b0.png)

### 将评论发送给智能体

当你按 Esc 离开文件查看器时，所有待发送的评论会被收集，CLI 会询问是否发送：

*   **Y（发送 + 关闭）**：你的评论会格式化为 `<file>:<line>: <comment>` 作为下一条消息发送给智能体，以便模型知道你所指的行。
*   **N（丢弃 + 关闭）**：退出而不发送。
*   **Esc**：取消并继续编辑。

![确认是否将未发送的行评论发送给智能体](images/img-04-800818.png)

这使得 Code Search 成为一种快速方式，可找到相关代码并在同一流程中把有针对性的、按行锚定的指令交给智能体。

## 后续步骤

探索以下指南，了解更多交互式 CLI 工作流：

*   **[CLI 功能](https://antigravity.google/docs/features?tab=cli#antigravity-cli-features)**：探索交互式 TUI 的其余能力。
*   **[提示指南](https://antigravity.google/docs/cli/prompting)**：了解如何引导智能体为你搜索和编辑代码。
*   **[恢复命令（/resume）](https://antigravity.google/docs/cli/commands/resume)**：导航和管理你过去的对话。
