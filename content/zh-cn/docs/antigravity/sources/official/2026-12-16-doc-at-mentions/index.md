---
title: "提及与引用"
linkTitle: "提及与引用"
date: 2026-12-16
originalTitle: "Mentions and quoting"
sourceUrl: "https://antigravity.google/docs/at-mentions/"
altUrls: ["https://antigravity.google/docs/at-mentions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍在 Antigravity 中用 `@` 指向特定文件、文件夹、规则或过去对话，以及引用选中文本和向子 agent 发消息的方法。文中以表格对比 Antigravity App 与 Antigravity CLI 的支持范围：CLI 不支持规则、过去对话和选中文本引用，可用 `@` 加子 agent 名称直接发消息。App 中可用 `@rules:` 附加规则（包括 `manual` 触发规则）、用 `@conversation:` 搜索过去对话，引用快捷键为 macOS 的 Cmd + L / Cmd + I 或 Windows/Linux 的 Ctrl + L / Ctrl + I；内联图片上限 20 MB，终端输出最多取最近 8 KB。agent 收到的是文件或文件夹的完整路径而非内容，规则收到全文，过去对话收到标题和 ID，行范围只收到路径与行号。

**保留理由**：给出 App 与 CLI 的 `@` 上下文能力对照表，并明确 agent 对每类上下文实际收到的内容及 20 MB、8 KB 等限制。

---

提及与引用

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

输入 `@` 可让智能体（agent）指向特定文件、文件夹、规则或过去的对话，或引用你选中的文本，从而让智能体从正确的上下文开始，而不是自行搜索。你也可以直接向子代理（subagent）发送消息。

## 你可以添加的内容

此表比较 Antigravity App 与 Antigravity CLI：

| 上下文 | Antigravity App | Antigravity CLI |
| --- | --- | --- |
| 文件与文件夹 | 输入 `@` 和名称的一部分 | 输入 `@` 和路径的一部分 |
| 规则 | 输入 `@`，然后选择 **Rules** | 不可用 |
| 过去的对话 | 输入 `@`，然后选择 **Conversation** | 不可用 |
| 选中的文本 | 选中文本，然后点击 **Quote** | 不可用 |
| 子代理消息 | 打开子代理并使用其消息框 | 以 `@` 和子代理的名称开头输入你的提示词 |

### Antigravity App

#### 提及文件与文件夹

在消息框中输入 `@`，后跟文件或文件夹名称的一部分。单独输入 `@` 只会列出 **Rules** 和 **Conversation** 类别。随着你输入，菜单会缩小范围，显示项目中匹配的类别、文件和文件夹，以及当前对话中匹配的产物（artifacts），例如实施计划。匹配是模糊的，因此 `@bkmk` 可以找到 `bookmarks.js`。例如，输入 `@ru` 会列出 **Rules** 类别、匹配的插件以及匹配的文件和文件夹：

![输入 @ru 后 Antigravity App 消息框上方的 @ 菜单，Browse 下为 Rules，Plugins 下为 Firebase 插件，Files 下为 rules 文件夹、rules.json 和 routes 文件夹，每项都带有其文件夹路径](images/img-01-a4e0be.png)

按 ↑ 或 ↓ 高亮结果，然后按 Enter 或 Tab 选中它，或点击它。提及会以带有图标和名称的标签（chip）形式出现在你的提示词中。要无需输入 `@` 就发起提及，请点击消息框中的 **Add Context**（**+**）并选择 **Mentions**。

智能体会收到你提及的每个文件或文件夹的完整路径，因此它知道你指的确切对象，并在需要时读取它。你也可以将本地文件（包括 `.zip` 归档）拖放或附加到消息框中；内联图片最大为 20 MB，而较大的本地文件通过路径引用。

#### 附加规则

在 `@` 菜单中选择 **Rules**，或输入 `@rules:`，即可列出你的所有工作区和全局[规则](https://antigravity.google/docs/rules)，无论其触发器是什么。每一行显示规则的名称和文本开头。继续输入以按名称筛选。选择一条规则以将其全文添加到你的消息中。

提及规则是应用使用 `manual` 触发器的规则的方式，Antigravity 从不自行加载这类规则，例如你偶尔才需要的发布检查清单。

#### 引用过去的对话

在 `@` 菜单中选择 **Conversation**，或输入 `@conversation:`，即可列出你最近的对话。继续输入以按标题以及你和智能体写过的内容搜索过去对话，例如 `@conversation:rate limiter`。按 Esc 关闭列表。

选择一个对话，即可将其作为带有对话标题的标签添加到你的提示词中。然后智能体可以查阅你在那里讨论和决定的内容，因此你不必重述之前的工作。

#### 引用选中的文本

引用智能体响应的一部分，以便就确切的文本提出后续问题。当你在响应中选中文本时，弹窗会显示 **Quote** 及其键盘快捷键：

![Antigravity App 响应中的一个项目符号已被选中，选区旁显示 Quote ⌘L 弹窗；其上方的用户消息包含一个 bookmarks.js 文件标签](images/img-02-b0689e.png)

1.  在智能体响应中选中文本。
2.  点击弹窗中的 **Quote**，或在 macOS 上按 Cmd + L 或 Cmd + I，在 Windows 和 Linux 上按 Ctrl + L 或 Ctrl + I。
3.  在消息框中输入你的后续问题并发送。

引用的文本会以标签形式出现在消息框中，智能体会随你的消息一起收到完整的引用文本。

##### 从文件、差异和产物中引用

当你在侧面板的文件或差异（diff）中，或在诸如[实施计划](https://antigravity.google/docs/implementation-plan)的产物中选中文本时，弹窗会显示 **Comment** 和 **Quote**。要将所选内容作为标签添加到消息框，请点击 **Quote**，或在 macOS 上按 Cmd + L 或 Cmd + I，在 Windows 和 Linux 上按 Ctrl + L 或 Ctrl + I。标签显示的内容取决于你选择文本的位置：

*   **文件和差异**：标签显示文件名和行范围，例如 `bookmarks.js #L13-17`。智能体会收到文件路径和行号。
*   **产物**：标签显示产物名称和所选文本的开头。智能体会收到所选文本。

若要在所选内容上留下审阅评论，请改为点击 **Comment**。

##### 引用终端输出

在集成终端中选中输出并点击 **Quote**，将其作为终端标签添加到消息框，例如 `terminal:bash`。例如，引用一条错误消息向智能体提问。

#### 向子代理发消息

要直接向正在运行或空闲的子代理发送消息，请在对话中选择该子代理以在侧面板中打开它，然后在子代理自己的消息框中输入。你的消息会发给该子代理而不是父智能体。子代理不会出现在 `@` 菜单中，你也无法向已终止的子代理发消息。有关子代理状态的更多信息，请参阅[自定义子代理](https://antigravity.google/docs/subagents)。

### Antigravity CLI

#### 提及文件和目录

在提示词框中输入 `@` 打开路径建议，并继续输入以筛选。匹配是模糊的，因此 `@bkjs` 可以找到 `src/routes/bookmarks.js`。每条建议显示其相对于工作区的路径、它是 **File** 还是 **Directory**，以及其完整路径。如果对话中有子代理，当 `@` 位于提示词开头时，它们会优先列出：

![Antigravity CLI 提示词框中输入了 @，显示建议列表：标记为 done 的 research 子代理，随后是 src 和 test 目录以及 README.md 和 src/db.js 文件，每项都带有其完整路径的开头](images/img-03-133823.png)

在建议列表中使用以下按键：

| 键 | 操作 |
| --- | --- |
| ↑ | 移到上一条建议。 |
| ↓ | 移到下一条建议。 |
| Enter | 插入高亮的路径，后跟一个空格。 |
| Tab | 插入高亮的路径。如果是目录，列表随后会显示其内容。 |
| Esc | 关闭建议并保留你已输入的内容。 |

当你从列表中选择路径时，它会作为文本保留在你的提示词中，例如 `@src/routes/bookmarks.js`，并且在你发送提示词时，智能体还会收到该项的完整路径。你自己输入或编辑的路径会作为纯文本发送。

要提及工作区外的路径，请以 `~/` 或 `/` 开头输入查询，例如 `@~/Develop/`。提及路径不会授予访问权限：你的[权限设置](https://antigravity.google/docs/permissions)仍会决定智能体是否可以读取工作区外的文件。

#### 向子代理发消息

要绕过父智能体直接给子代理新的指令，请以 `@` 开头输入提示词，后跟子代理的名称和你的消息，例如：

```text
@research:API-Key-Header-Researcher Also check whether the tests cover a missing X-API-Key header.
```

建议列表会按 `<type>:<role>` 名称显示每个正在运行或已完成的子代理，随后是其状态（例如 `[running]` 或 `[done]`）及其任务的开头。

按 Enter 发送。CLI 会用 **Sent message to** 后跟子代理的名称和你的消息进行确认。已经完成的子代理会接收消息，并带着先前工作的上下文继续。名称必须与列出的子代理完全匹配（大小写不敏感）；否则 CLI 会将提示词发送给父智能体。如果你只发送名称，CLI 会要求你输入消息。

要监控子代理并打开其完整对话，请使用 [`/agents` 面板](https://antigravity.google/docs/cli/commands/agents)。

## 智能体收到什么

提及文件或文件夹不会将其内容粘贴到你的提示词中。此表显示智能体对每种上下文收到什么。在 Antigravity CLI 中，你只能添加文件和目录。

| 你添加的内容 | 智能体收到 |
| --- | --- |
| 文件或文件夹 | 其完整路径。智能体在需要时读取它。 |
| 行范围 | 文件路径和行号，而不是所选文本。智能体在需要时读取这些行。 |
| 规则 | 规则的完整文本。 |
| 过去的对话 | 对话的标题和 ID。智能体在需要细节时读取该对话保存的记录。 |
| 引用的文本 | 你引用的文本。 |
| 终端输出 | 你选中的输出（最多最后 8 KB）和终端的名称。 |

## 后续步骤

*   [上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)：了解为什么指向活动工作集比粘贴整个文件夹更好。
*   [规则](https://antigravity.google/docs/rules)：编写规则，包括用 `@` 附加的 `manual` 规则。
*   [自定义子代理](https://antigravity.google/docs/subagents)：了解子代理如何运行以及如何监控它们。
*   [提示与交互](https://antigravity.google/docs/cli/prompting)：在 Antigravity CLI 中编写多行提示词并附加媒体。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览可以使用 `/` 运行的命令。
