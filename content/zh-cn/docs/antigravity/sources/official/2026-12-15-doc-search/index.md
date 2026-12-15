---
title: "搜索与命令面板"
linkTitle: "搜索与命令面板"
date: 2026-12-15
originalTitle: "Search and command palette"
sourceUrl: "https://antigravity.google/docs/search/"
altUrls: ["https://antigravity.google/docs/search.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：介绍 Antigravity App 命令面板与 Antigravity CLI 的搜索能力。App 中命令面板按类别提供快捷键：Conversations（Cmd+K / Ctrl+K）、Files（Cmd+P / Ctrl+P）、Projects（Cmd+Shift+K / Ctrl+Shift+K）、Commands（Cmd+Shift+P / Ctrl+Shift+P）；对话搜索覆盖标题、项目或文件夹名、用户提示和 agent 回复（含代码块），不搜思考过程、artifacts、命令输出和文件内容。2.26.0 及之后支持按 Last Updated / Last Prompt 排序和 Only Unread、Only Archived、Only Automations 过滤，归档对话在 2.26.0+ 搜索结果中带归档图标。CLI 中 /resume（别名 /switch、/conversation）仅按标题、首条提示首行或对话 ID 过滤，不支持全文搜索，还可用 agy -c 或 agy --conversation <id> 恢复。另说明 /codesearch（别名 /cs、/search）在 Antigravity CLI v1.5.28 被移除。

**保留理由**：汇总搜索覆盖与不覆盖的内容、版本新增的排序过滤选项，以及 CLI 对话查找的局限和 /codesearch 移除情况。

---

搜索与命令面板

适用于：Antigravity App、Antigravity CLI

无需离开键盘即可找到过去的对话、文件或命令。在 Antigravity App 中，命令面板会搜索对话的全文，包括你的提示词和智能体的回复。在 Antigravity CLI 中，`/resume` 用于查找过去的对话，你也可以直接请智能体搜索工作区中的代码。

## Antigravity App

### 打开命令面板

命令面板搜索你过去的对话、项目文件、项目和应用程序命令。这些类别各有自己的键盘快捷键：

| 类别 | macOS | Windows 和 Linux |
| --- | --- | --- |
| **Conversations** | Cmd + K | Ctrl + K |
| **Files** | Cmd + P | Ctrl + P |
| **Projects** | Cmd + Shift + K | Ctrl + Shift + K |
| **Commands** | Cmd + Shift + P | Ctrl + Shift + P |

你也可以点击窗口左上角后退和前进按钮旁的 **Search Conversations**（放大镜图标）来打开 **Conversations** 类别。

在面板打开时，要切换到其他类别，请执行以下操作之一：

*   点击搜索框左侧的类别名称，然后选择另一个类别。
*   在空的搜索框中输入 `>` 切换到 **Commands**。

使用 ↑ 和 ↓ 在结果中移动，按 Enter 打开选中的结果，按 Esc 关闭面板。

### 搜索过去的对话

按 Cmd + K（macOS）或 Ctrl + K（Windows 和 Linux）。当搜索框为空时，面板列出你最近的对话，默认按最近更新时间从新到旧排列。当你输入时，面板搜索每个对话的以下部分：

*   对话标题，包括你重命名后的标题。
*   对话所属的项目名称及其文件夹名称（如果项目有多个文件夹，则为第一个文件夹）。
*   你的提示词。
*   智能体的回复。

搜索涵盖你的提示词和智能体回复中的文本，包括其中的任何代码块。它不包括智能体的思考过程、artifacts、智能体运行的命令或命令输出，也不包括它读取或更改的文件内容。

每条结果显示对话标题、所属项目、最后更新时间，以及一段匹配文本的片段，并高亮你的搜索词。例如，搜索 `401` 会找到提到该状态码的对话，包括该状态码只出现在提示词或智能体回复的代码块中的对话：

![命令面板的 Conversations 类别，查询词为 401，列出 bookmarks-api 项目中的五个对话。每条结果显示对话标题、匹配的提示词或智能体回复片段（其中 401 高亮）以及对话最后更新的时间。](images/img-01-b7efda.png)

搜索时请记住以下事项：

*   搜索不区分大小写。
*   只有你仍在输入的词会匹配较长单词的开头，因此 `pagin` 可以找到关于分页（pagination）的对话。其他词必须匹配整个单词。
*   如果你输入多个词，每个词都必须出现在对话的同一部分：全部在标题中、全部在项目名称中、全部在文件夹名称中、全部在你的提示词中，或全部在智能体的回复中。这些词可以以任意顺序出现，也不需要彼此相邻，但如果例如一个词只出现在你的提示词中而另一个只出现在智能体的回复中，该对话就不会匹配。在长对话中，这些词还需要大致出现在相同的几条消息范围内。
*   结果按相关性排序。包含你的词作为精确短语的对话排在前面。标题以及项目或文件夹名称中的匹配比分提示词或智能体回复中的匹配权重更高，最近更新的对话排名也更靠前。
*   已归档的对话不会出现在最近对话列表中，但会出现在搜索结果中，排名较低。在 2.26.0 及之后版本中，已归档的结果带有归档图标。
*   当前视图中打开的对话不会出现在最近对话列表中，但可以出现在搜索结果中。

选择一个结果即可打开该对话。

#### 排序和筛选对话

在 2.26.0 及之后版本中，你可以对列表排序和筛选。点击搜索框右侧的筛选图标，然后选择以下选项之一：

| 选项 | 作用 |
| --- | --- |
| **Sort Conversations** > **Last Updated** | 按最近活动时间列出对话。这是默认选项。 |
| **Sort Conversations** > **Last Prompt** | 按你最后发送提示词的时间列出对话。 |
| **Filter** > **Only Unread** | 只显示有你尚未查看的更新的对话。 |
| **Filter** > **Only Archived** | 只显示已归档的对话。 |
| **Filter** > **Only Automations** | 只显示由 Automations 启动的对话。 |

排序适用于搜索框为空时显示的列表，因此搜索时 **Sort Conversations** 选项会隐藏。筛选同时适用于列表和搜索结果。

#### 在提示词中引用过去的对话

要为智能体提供来自较早对话的上下文，请在消息框中输入 `@` 并选择 **Conversation**。对话列表使用与命令面板相同的全文搜索。

### 查找文件

按 Cmd + P（macOS）或 Ctrl + P（Windows 和 Linux），然后输入文件名或路径的一部分。结果会显示每个文件的名称及其在项目中的路径。选择一个文件即可在侧面板中打开它。

当搜索框为空时，面板显示当前对话的 **Recent Files**，例如智能体更改过的文件。

**Files** 类别匹配文件名和路径，而不是文件内容。要在文件中查找文本，请打开该文件并按 Cmd + F 或 Ctrl + F，详见[在对话或文件中查找文本](#find-text-in-a-conversation-or-file)。

### 运行命令

按 Cmd + Shift + P（macOS）或 Ctrl + Shift + P（Windows 和 Linux）列出当前视图中可用的命令。每条命令都会显示其键盘快捷键（如果有）。输入文字以筛选列表，然后按 Enter 运行选中的命令。例如，输入 `conversation` 会列出名称中包含该词的命令：

![命令面板的 Commands 类别，按单词 conversation 筛选，列出 New Conversation、Move Conversation Up、Open Conversation Picker 和 Split Conversation Vertically 等命令，每条命令右侧都有其键盘快捷键。](images/img-02-e4ce74.png)

某些命令只在对话打开时出现，例如 **Pin This Conversation**、**Archive This Conversation** 和 **Find in Conversation**。要查看主要的键盘快捷键，请前往 **Settings** > **Shortcuts**。

### 切换项目

按 Cmd + Shift + K（macOS）或 Ctrl + Shift + K（Windows 和 Linux），然后输入项目名称的一部分。选择一个项目即可在其中开始新对话，或选择 **Outside of Project** 开始不属于任何项目的对话。了解更多请参阅[项目](https://antigravity.google/docs/projects)。

### 在对话或文件中查找文本

按 Cmd + F（macOS）或 Ctrl + F（Windows 和 Linux）打开当前聚焦视图的 **Find** 栏：当前对话，或在侧面板中打开的文件、artifact 或 diff。当你输入时，匹配项会被高亮，该栏会显示当前选中的匹配项，例如 **1 of 2**。

要缩小匹配范围，请开启以下任一选项：

| 选项 | 作用 |
| --- | --- |
| **Match Case (Aa)** | 只匹配大小写字母相同的文本。 |
| **Match Whole Word (ab)** | 只匹配整个单词。 |
| **Use Regular Expression (.\*)** | 将你的搜索文本视为正则表达式。 |

按 Enter 跳转到下一个匹配项，按 Shift + Enter 跳转到上一个匹配项。按 Esc 关闭 **Find** 栏。

## Antigravity CLI

### 查找过去的对话

在提示词框中运行 `/resume`（或其别名 `/switch` 和 `/conversation`）以打开对话选择器：

```text
/resume
```

输入文字可按对话标题、第一条提示词的首行或对话 ID 筛选列表。该选择器不搜索对话全文，因此找不到只出现在对话后面的词，例如只出现在智能体回复中的词。按 Enter 恢复选中的对话。

要查找你在 Antigravity App 中开始的对话，按 Tab 切换到 **Other** 标签页。选择该对话，按 Enter，然后按 Y 将副本导入 CLI。

你也可以在启动 CLI 时恢复对话：

*   运行 `agy -c` 恢复当前文件夹中最近的对话。
*   运行 `agy --conversation <conversation-id>` 恢复指定对话。

要了解如何重命名、删除和导入对话，请参阅[恢复命令（`/resume`）](https://antigravity.google/docs/cli/commands/resume)。

### 搜索代码

在提示词框中直接请智能体搜索整个工作区中的符号、字符串或模式。

注意

`/codesearch` 斜杠命令（及其别名 `/cs` 和 `/search`）已在 Antigravity CLI `v1.5.28` 中移除。对于较旧的 CLI 版本，请参阅[代码搜索命令（`/codesearch`）](https://antigravity.google/docs/cli/commands/codesearch)。

## 后续步骤

探索相关文档：

*   [项目](https://antigravity.google/docs/projects)：将文件夹、设置和对话组织到项目中。
*   [恢复命令（`/resume`）](https://antigravity.google/docs/cli/commands/resume)：在 Antigravity CLI 中浏览、重命名、删除和导入对话。
*   [代码搜索命令（`/codesearch`）](https://antigravity.google/docs/cli/commands/codesearch)：较旧 Antigravity CLI 版本中已移除的 `/codesearch` 命令参考。
*   [设置](https://antigravity.google/docs/settings)：配置 Antigravity App 和 Antigravity CLI。
