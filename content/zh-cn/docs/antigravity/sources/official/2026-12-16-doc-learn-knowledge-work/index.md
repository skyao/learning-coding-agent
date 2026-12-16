---
title: "Knowledge Work 入门"
linkTitle: "知识工作入门"
date: 2026-12-16
originalTitle: "Getting started with Knowledge Work"
sourceUrl: "https://antigravity.google/docs/learn/knowledge-work/"
altUrls: ["https://antigravity.google/docs/learn/knowledge-work.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：面向非编程用途介绍桌面 Antigravity App 的 Knowledge Work 布局及其使用流程。个人 Google 账号在 v2.30.0+ 上可在首次启动角色选择或 Settings > General > Interface Layout 中开启 Knowledge Work，使用与 Software Engineering 相同的助手、隐私控制和已连接应用，但隐藏开发者面板，界面分为 Documents、Artifacts、Links、Uploads、Background Tasks 等分组；商业与 Gemini Enterprise 账号固定使用 Software Engineering 布局。文档介绍不建项目或打开本地文件夹项目、拖入 PDF 和文档、通过 Plugins 的 Marketplace 连接 Google Workspace 官方插件及 Notion、Dropbox、Figma、Canva、Docusign 等合作插件，以及用 artifact 草稿和行内评论进行修订。权限部分说明默认的 Request Review 预设允许读写项目文件夹内文件，对文件夹外文件、敏感命令和连接应用的操作会先暂停询问；还介绍 /learn、/plan、/grill-me、/automation、/schedule、/btw 等斜杠命令和通过 Google Docs、Notion、PDF 或 Gmail 草稿分享评审的做法，并提示 Google Docs 插件直接写入实时文档而不产生 Suggesting 模式修订，建议先在 artifact 或新 tab 中起草。

**保留理由**：给出知识工作布局的开启条件、各界面区域差异、默认权限预设的边界、工作区插件连接方式及共享 Google Doc 的协作注意事项。

---

知识工作（Knowledge Work）入门

适用于：Antigravity App

Google Antigravity 的用途不止于编写代码。在桌面端 **Antigravity App** 中，你可以综合研究笔记、起草简报和备忘录、跨 Google Workspace 工作，并在聊天旁边审阅已完成的文档，而无需接触代码或开发者工具。

本指南带你度过第一天：设置更简洁的 **Knowledge Work** 工作区、导入文件和应用、像审阅文档一样审阅草稿，以及安全地与团队分享已完成的工作。想看看桌面 App 与其他使用界面（surface）相比如何？参见[选择使用界面（Choosing a surface）](https://antigravity.google/docs/learn/choosing-a-surface)。

* * *

## 设置 Knowledge Work 工作区

请确保你使用的是桌面端 **Antigravity App**。如果尚未安装，请下载并通过[入门（Get started）](https://antigravity.google/docs/getting-started)登录。

在保持最新的个人 Google 账号与 Antigravity App（`v2.30.0+`）上，可在设置过程中或随时在 Settings 中开启 **Knowledge Work**：

*   首次启动时，Antigravity 会询问什么最符合你的工作。选择 **Knowledge Work**、**Science**、**Design** 或 **Other** 会自动打开 **Knowledge Work** 布局。选择 **Knowledge Work** 还会在主页消息框上方添加三个可选的入门提示词（分别对应 Google Calendar、Google Drive 和 Google Slides）。点击其中一个会按需安装其对应的应用连接（在 Antigravity 中称为**插件（plugin）**），并填入一条可直接编辑的消息，但不会发送。
*   已经登录？打开左侧边栏底部的 **Settings**（或在 macOS 上按 Cmd + ,，在 Windows 和 Linux 上按 Ctrl + ,），选择 **General** > **Interface Layout**，然后选择 **Knowledge Work**。打开的和新建的对话会立即更新，无需重启。你也可以在 **Settings** > **Appearance** 下切换浅色和深色主题。

在 Antigravity App 中开启 Knowledge Work 的两种方式：在首次启动的角色选择器中选择 Knowledge Work（流程 1），或之后在 Settings > General > Interface Layout 下切换（流程 2）。

使用商业或企业账号？

角色选择器和 **Knowledge Work** 布局仅适用于个人 Google 账号（Free、Google AI Plus、Google AI Pro 和 Google AI Ultra）。商业账号和 [Gemini Enterprise](https://antigravity.google/docs/enterprise) 账号始终使用 **Software Engineering** 布局，因此 Settings 中不会出现 **Interface Layout**。有关 Google Workspace 账号的详情，参见 [Google Workspace 账号](https://antigravity.google/docs/workspace)。

即使在默认布局下，本指南中的每个习惯用法也完全相同（只是侧边栏文件树显示的是 **Workspace** 而不是 **Folders**）。

### 同一个助手，更简洁的工作区

**Knowledge Work** 运行与 **Software Engineering** 完全相同的 Antigravity 助手、隐私控制、已保存偏好和已连接应用。切换布局只是隐藏开发者面板，让屏幕专注于写作、研究和成品：

| 区域 | 在 Knowledge Work 中看到的内容 |
| --- | --- |
| **项目与侧边栏** | 直接在本地文件夹中工作，没有代码跟踪菜单或 IDE 交接按钮。 |
| **对话线程** | 在 Antigravity 工作时显示简短的实时进度行，回复准备好后清除。权限提示使用通俗易懂的摘要。 |
| **概览与侧边面板** | 在聊天产生输出前保持隐藏，之后将你的工作分组为 **Documents**、**Artifacts**（Antigravity 为你创建的草稿）、**Links**、**Uploads** 和 **Background Tasks**，并提供一个 **Files** 链接，用于打开项目的 **Folders** 树。 |
| **设置与插件** | 突出显示已安装的 **Plugins**，已保存的偏好和指令在后台静默运行，并将开发者选项收在 **Advanced Settings** 下。 |

![Google Antigravity 中同一段 Q4 发布规划对话的并排对比：左侧的 Knowledge Work 布局专注于简洁的回复、工件和简化的概览（Overview）面板，右侧的 Software Engineering 布局则显示工具调用、内联文件 diff、Review、Terminal 和 Files](images/img-01-d1efff.png)

完整的面板细分说明请参见[界面布局设置（Interface layout settings）](https://antigravity.google/docs/settings#interface-layout)和[侧边面板（Side panel）](https://antigravity.google/docs/side-panel)。

* * *

## 导入你的文件和工具

当 Antigravity 直接读取你的真实文件，而不是聊天中粘贴的简短摘要时，它会给出敏锐得多的答案。

### 不建项目开始，或打开本地文件夹

| 选项 | 最适合 | 如何开始 |
| --- | --- | --- |
| **无项目（No Project）** | 快速的独立问题、头脑风暴，或总结你拖入聊天的几个小文件。 | 直接从主页屏幕开始输入。 |
| **文件夹项目（Folder project）** | 持续进行的工作、大型 ZIP 归档，或许多属于同一批次的文件，例如发布资料包、研究文件夹或季度评估。 | 打开主页消息框底部的项目菜单并选择 **New Project**，点击 **Add Folder**，在电脑上选择一个或多个普通文件夹，然后点击 **Create**。 |

项目只是你电脑上的一组普通文件夹，拥有自己保存的聊天和权限。聊天附件有大小和文件数量限制（例如超过 20 MB 的 ZIP 归档），因此请将更大的资料包解压到普通文件夹中，改为打开**文件夹项目（Folder project）**。在 Windows 上，将项目文件夹放在较短的路径中（如 `Documents\LaunchReview`），以避免 Windows 文件名长度限制。深入了解请参见[项目（Projects）](https://antigravity.google/docs/projects)。

### 将 PDF、文档和电子表格带入聊天

*   将 PDF、文档、电子表格或图片拖放到消息框中，或点击 **Add Context**（**+**）（或输入 `@`）选择项目文件夹内的文件。
*   PDF 会在侧边面板的内置 **PDF 查看器（PDF viewer）**中打开，你可以在其中搜索文本、高亮段落，并点击 **Comment** 或 **Quote** 就特定数字或段落提问。
*   为了不改动原始笔记和模板，请让 Antigravity 将其草稿放入**工件（artifact）**（聊天旁边简洁的草稿窗格）中，或保存一个带新版本号的副本。

所有附件快捷方式请参见[提及与引用（Mentions and quoting）](https://antigravity.google/docs/at-mentions)。

### 连接 Google Workspace 和合作伙伴工具

打开左侧边栏中的 **Plugins**（在 Software Engineering 布局中标记为 **Customizations**）并浏览 **Marketplace**（或在网上预览 [Google Workspace 插件](https://antigravity.google/docs/marketplace/?shelf=google-workspace#browse-marketplace-plugins)），以连接你已经在使用的工具：

*   官方 Google Workspace 插件可连接 **Google Docs**、**Google Drive**、**Google Sheets**、**Google Slides**、**Google Calendar** 和 **Gmail**。
*   合作伙伴插件可连接日常工具，例如 **Notion**、**Dropbox**、**Figma**、**Canva** 和 **Docusign**（[在 Marketplace 中浏览合作伙伴插件](https://antigravity.google/docs/marketplace/?source=partner#browse-marketplace-plugins)）。
*   每个 Google Workspace 应用在首次使用其插件时都会在你的浏览器中单独连接（可随时在 **Plugins** > **Installed** 下查看状态）。如果浏览器登录卡住，或工作场所策略阻止了连接，请跳过插件，改为导出 PDF 或本地文件。
*   连接 **Google Drive** 后，点击 **Add Context**（**+**）> **Drive**（或输入 `@drive:`）即可从消息框搜索 Drive 文件，或将 Docs、Sheets、Slides 或 Drive 链接粘贴到聊天中。

![Antigravity App 的 Customizations 视图，位于 Marketplace 标签页，显示 Notion 和 Google Workspace 插件](images/img-02-0d061d.png)

在 [Marketplace](https://antigravity.google/docs/marketplace) 中浏览完整目录。

* * *

## 日常草稿与审阅循环

与其在滚动的聊天线程中审阅长文档，不如把 Antigravity 当作在审阅面板中分享草稿的队友。

### 从大纲开始，并要求生成工件

让 Antigravity 将简报、备忘录、大纲或摘要放入[工件](https://antigravity.google/docs/artifacts)，这样草稿会在聊天旁边的简洁窗格中打开，而原始文件保持不变。

对于较大的多文件任务，先要求给出简短大纲、文件引用和假设列表，这样你可以在几秒内发现误解，而不用等一次漫长的运行结束。如果长时间运行偏离了方向，点击消息框中的红色方形停止按钮（**Cancel**）暂停，并以更小的步骤重新引导。将进度保存到工件也能保护你的工作：如果运行因错误而停止，你最后保存的草稿仍保留在 **Overview** > **Artifacts**（或项目文件夹）下，以便你干净地继续。

### 留下内联评论，而不是重写提示词

要直接在草稿上标注特定行，请执行以下操作：

1.  在文本工件（如简报、大纲或计划）中高亮任意句子、标题或表格行（侧边面板中的 PDF 也支持评论）。
2.  点击 **Comment**，输入你的备注，然后点击 **Add Comment**。
3.  按需排队任意多条评论，然后发送一条简短消息，例如 `Apply my comments`，让 Antigravity 一次修订所有标记的位置。

要对普通聊天回复做快速追问，高亮该短语并在选择弹出菜单中点击 **Quote**。

![在 Knowledge Work 侧边面板中打开的 Q3 发布准备简报工件，超出预算的渠道风险已高亮，内联评论框已打开并准备点击 Add Comment](images/img-03-5cb01a.png)

### 了解批准涵盖的范围并保护原始文件

Antigravity 默认以 **Request Review** 启动（可在 **Settings** > **General** > **Global Permissions** > **Permission preset** 中，或消息框旁的权限选择器中调整）。在 **Request Review** 下，Antigravity 可以无需暂停地读取和编辑你打开的项目文件夹中的文件，而在触达该文件夹之外的文件、运行敏感命令，或在已连接应用中创建、编辑、共享、发送或删除之前，会以通俗易懂的摘要暂停询问。只读的 Google Workspace 查询在个人 Google 账号上自动运行，而更改会单独询问。

由于 Antigravity 在被要求时会直接编辑活动文件夹中的文件，请先要求生成**工件**或使用带新版本号的文件名，以保护原始模板和早期草稿。

当消息框上方出现批准卡片时，在允许之前请先检查它请求的内容。已连接的第三方应用仍可能显示技术性工具名称或文件名。如果提示看起来陌生，或要求读取你未预料到的敏感配置或密码文件，请拒绝并让 Antigravity 先解释它需要什么。在批准卡片打开期间发送的消息会排在 **Queued Messages** 下，直到你回答该卡片。

深入了解请参见[权限与无人值守运行（Permissions and unattended runs）](https://antigravity.google/docs/learn/permissions-and-unattended-runs)和[权限（Permissions）](https://antigravity.google/docs/permissions)。

* * *

## 知识工作的实用斜杠命令

斜杠命令（Slash commands）是以正斜杠（`/`）开头的内置快捷方式。像普通消息一样直接将它们输入消息框，或随时输入 `/` 打开可搜索的菜单，这样你永远不需要记住命令名称。

### 用 `/learn` 保存一次你的标准

与其在每个新聊天中重复你的写作标准和文件安全习惯，不如用 [`/learn`](https://antigravity.google/docs/commands/learn) 保存一次（点击 **Open in App** 在 Antigravity 中预填消息框，然后按 Enter 发送）：

```prompt
/learn Always write new briefs and long drafts as an artifact first. Never overwrite my original files or templates (save a new version instead), and never edit a shared Google Doc or send an email without asking me first.
```

`/learn` 绝不会悄悄更改你的设置：它会在工件面板中写出一份简短提案，以便你先审阅、评论并批准。使用 `/learn` 保存的偏好和指令会在未来的聊天中自动在后台运行，尽管 **Plugins** > **Installed** 只列出插件。

### 先用 `/plan` 审阅分步计划

在 Antigravity 构建大型交付物、综合一个大文件夹或重新整理文件之前，请先用 [`/plan`](https://antigravity.google/docs/plan) 开始（点击 **Open in App** 或 **Copy prompt**，然后在发送前替换方括号中的占位符）：

```prompt
/plan Read the files in this folder and outline how you will assemble a <document type, such as a quarterly brief or project plan> for <audience> before drafting anything.
```

Antigravity 读取你的文件但不编辑它们，在工件面板中打开结构化计划，然后等待你添加内联评论或点击 **Proceed**。

### 用 `/grill-me` 明确模糊的简报

当你对战略备忘录、发布简报或给领导层的建议只有一个粗略想法，并希望在起草前帮助发现缺失的决策时，请先用 [`/grill-me`](https://antigravity.google/docs/commands/grill-me) 开始：

```prompt
/grill-me Help me scope a Q3 customer onboarding launch brief for our leadership team before you write the first draft.
```

Antigravity 先读取你的工作区文件，然后在消息框上方的卡片中一次一个问题地访谈你（先给出推荐答案，外加一个 **Other (write your answer)** 选项）。在一条消息中组合 `/plan /grill-me`，可将你的回答转成一份书面计划，供你在起草前批准。

### 更多日常快捷方式

| 命令 | 作用 | 适用场景 |
| --- | --- | --- |
| [`/automation`](https://antigravity.google/docs/commands/automation) | 设置由 **Automations** 标签页管理的循环后台任务。 | 每周文件夹汇总或晨间简报，保存为工件或 Gmail 草稿（绝不会自动发送邮件）。 |
| [`/schedule`](https://antigravity.google/docs/commands/schedule) | 稍后在当前打开的对话中唤醒 Antigravity，一次或按计划执行。 | 在当前对话中设置提醒或跟进，同时保留当前对话历史。 |
| [`/btw`](https://antigravity.google/docs/commands/btw) | 在侧边面板中打开一个快捷的 **Side Question** 标签页，而不打断正在进行的工作或弄乱主聊天。 | 在 Antigravity 完成较长草稿时核对数字、日期或源文件。 |

工作时有关于 Antigravity 设置或功能的问题？在聊天中询问 [`/antigravity-guide`](https://antigravity.google/docs/commands/antigravity-guide) 获取来自官方文档的回答，或在[斜杠命令概览（Slash commands overview）](https://antigravity.google/docs/slash-commands)中浏览所有快捷方式。

* * *

## 协作并分享工作以供审阅

你的 Antigravity 对话和工件保持在工作区私有（没有公开的「分享此聊天」链接）。当草稿准备好接受反馈时，请以审阅者已经在使用的格式或共享工具交付。

### 从 Antigravity 分享简报、文章或交付物

| 团队如何审阅 | 从 Antigravity 最快交付方式 | 需要了解什么 |
| --- | --- | --- |
| **Google Docs 评论** | 安装 [Google Docs 插件](https://antigravity.google/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) 并在聊天中让 Antigravity 根据你的草稿创建一个新的 Google Doc。 | 将标题、列表、链接、表格和图片转换为可直接分享的 Google Doc（默认无分页；要打印可在 Docs 的 **File** > **Page setup** 下切换）。在聊天中请求是直接路径，因为工件菜单中没有一键「Open in Google Docs」按钮。 |
| **Notion 工作区** | 从 Marketplace 安装 **Notion** 插件，并让 Antigravity 将草稿发布到 Notion 页面。 | 将已完成的简报直接放入团队现有的工作区。 |
| **PDF 或本地文件（无需插件）** | 点击工件面板右上角的 **More actions**（**⋮**），选择 **Export as PDF**、**Export Artifact** 或 **Copy**。 | **Export as PDF**（在文本工件上）会打开打印对话框，可直接保存为格式化的 PDF。**Export Artifact** 保存本地副本，**Copy** 复制纯 Markdown 文本以粘贴到别处。 |
| **利益相关者邮件** | 安装 **Gmail** 插件，并让 Antigravity 将审阅摘要保存为 **Gmail draft**。 | 草稿绝不会自动发送，包括来自计划自动化的草稿。在 Gmail 中检查措辞和收件人，然后自行发送。 |

文本工件（**Export as PDF**）和 **Google Docs** 提供最整洁的格式化交付。如果你改为让 Antigravity 创建本地 Word（`.docx`）或 Excel（`.xlsx`）文件，请在分享前自行从 **Overview** > **Files** 或 **Documents** 打开，以核实版式和数字。

![Q3 发布准备简报上的工件标题栏 More actions 菜单已打开，显示 Copy、Export Artifact 和 Export as PDF](images/img-04-68c4bc.png)

### 与队友安全地编辑共享 Google Docs

通过 Google Docs 插件所做的更新会直接写入实时文档（不会插入 Google Docs 的 Suggesting 模式修订），而原地重写整份文档可能会使未解决的评论孤立，或破坏智能芯片（smart chips）。

使用四个习惯来保护每个人的工作：

*   先阅读文档及其未结束的讨论。将 Google Doc 链接粘贴到聊天中（或用 **Add Context**（**+**）> **Drive** 附加），并让 Antigravity 在提出修改前总结未解决的评论和同事的建议。
*   在工件中私下起草修订。让 Antigravity 将提议的更新写为本地**工件**，以便你在触碰共享文件之前完善它。
*   将较大的重写放入 Doc 内的新标签页。让 Antigravity 添加一个**新标签页**（同一 Google Doc 内的独立页面标签页，例如 _“Proposed Q3 update”_），以便队友比较更改而不干扰实时文本或评论。
*   保持直接实时编辑的范围较小，或使用评论。将直接编辑限制在没有评论的章节。队友正在辩论文本的地方，改为让 Antigravity 添加或回复**评论（comment）**。（当 Doc 有未解决的评论或建议时，Google Docs 插件会先暂停确认。）

在共享文档上试试这个审阅优先的提示词（发送前替换 `<paste Google Doc link>`）：

```prompt
Read this shared launch brief <paste Google Doc link>, including all open comments and suggestions. Summarize the open feedback in chat, then draft a tighter timeline section as a local artifact so I can review it before we touch the Doc.
```

用 `/learn` 将此习惯保存一次，让 Antigravity 始终在工件或新标签页中起草共享文档编辑，并在更改共享设置前确认。

### 与团队分享可重复的工作流

当简报模板、检查清单或审阅习惯每周开始为你节省时间时，运行 [`/learn`](https://antigravity.google/docs/commands/learn) 将其保存为共享项目文件夹内可复用的**规则（rule）**或**技能（skill）**，这样打开该文件夹的队友会自动获得相同的指引。要将工作流和已连接应用打包，以便队友一步安装，请参见[扩展 Antigravity（Extending Antigravity）](https://antigravity.google/docs/learn/extending-antigravity)。

* * *

## 接下来尝试什么

准备好不动真实公司文件而完整体验草稿、内联评论和分享循环了吗？使用可下载的示例文件夹尝试下面的 10 到 15 分钟演练。

*   **Knowledge Work 指南** · [从杂乱文件中起草发布简报](https://antigravity.google/docs/learn/draft-a-launch-brief/)：使用内联草稿评论和可直接分享的交付方式，将包含笔记和数字的示例文件夹变成经过润色的高管简报。
*   **Workflows** · [扩展 Antigravity](https://antigravity.google/docs/learn/extending-antigravity/)：决定何时内置工具已经足够，何时添加技能、已连接应用或可分享插件。
*   **Workflows** · [权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs/)：调整批准级别，并设置聊天内提醒（/schedule）或循环后台任务（/automation）。
*   **Workflows** · [远程工作](https://antigravity.google/docs/learn/working-remotely/)：通过 Remote Control 从手机查看你的桌面聊天，或在 Remote Agents 中使用 Google Drive 运行云端会话。
