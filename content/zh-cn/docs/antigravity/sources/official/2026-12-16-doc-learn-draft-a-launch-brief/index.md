---
title: "从杂乱文件中起草发布简报"
linkTitle: "起草发布简报"
date: 2026-12-16
originalTitle: "Draft a launch brief from messy files"
sourceUrl: "https://antigravity.google/docs/learn/draft-a-launch-brief/"
altUrls: ["https://antigravity.google/docs/learn/draft-a-launch-brief.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这是一篇面向 Antigravity App 的实操教程，教用户在约 10 到 15 分钟内把 interview notes、支持数据、PDF 议程和领导检查表等杂乱文件整理成一页 Q3 Launch Readiness Brief，练习包 brightleaf-q3-packet.zip（45 KB，4 个虚构文件）可下载且不含机密内容；Knowledge Work 布局面向个人 Google 账户，需 Antigravity App v2.30.0+，商业和 Gemini Enterprise 账户使用 Software Engineering 布局但步骤相同。教程分 4 个步骤加 1 个可选步骤：将文件夹作为项目打开，提示 Antigravity 读取 customer-interviews.txt、q3-feedback-and-budget.csv、q3-launch-agenda.pdf 和 exec-review-checklist.docx 生成 artifact 初稿并要求标注数字与引语来源，随后用 artifact 行内评论修改（例如把 Paid Social 超支提醒前移并把三大主题改成紧凑表格，同时把全文控制在 400 词以内）。示例数据包括 354 张支持工单、Mobile onboarding friction 142、Billing and plan confusion 98、Team and household sharing 78，以及 Paid Social 计划 $48,000、超出 $35,000 上限 $13,000，议程中还有 Aug 27 和 Sep 8 两位 TBD 负责人及三个开放日程问题。最后一步给出两条分享路径：安装 Google Docs 与 Gmail 插件后经审批卡片创建 Google Doc 和 Gmail 草稿，或用内置 Export as PDF 导出并让 agent 起草评审邮件；可选步骤用 /learn 保存写作与文件安全规则，或用 /automation 设置每周一 9am 的文件夹检查任务（启用前默认 Paused，无人值守时不批准的操作会被阻止，Gmail 不会自动发送）。

**保留理由**：提供可下载的虚构练习包和逐步提示词，展示 artifact 初稿、行内评论、插件与 PDF 两种分享路径，以及 /learn 和 /automation 的完整实操流程与故障排查表。

---

从杂乱文件中起草发布简报

适用于：Antigravity App

在约 10 到 15 分钟内，把装满访谈记录、支持数据、PDF 议程草稿和领导检查表的杂乱文件夹，整理成一页干净整洁的 **Q3 Launch Readiness Brief**。一切都在桌面端 **Antigravity App** 内使用普通文件夹和直白英文完成，并提供一个安全的虚构练习文件夹，因此你永远不必用机密工作文件做测试。

Brightleaf Q3 Launch Readiness Brief 演示：在知识工作（Knowledge Work）布局中打开可下载的示例文件夹，根据四个杂乱文件起草一份带引用的单页简报，应用行内评论，导出并检查最终 PDF 以供团队审阅，并用 /learn 保存你的长期规则。视频有声音。

可用性与前提条件

**知识工作（Knowledge Work）**布局面向使用最新版本 **Antigravity App**（`v2.30.0+`）的个人 Google 账户。商业账户和 Gemini Enterprise 账户使用**软件工程（Software Engineering）**布局，运行完全相同的助手，因此下面的每一步在那里同样适用。需要先帮助设置布局？请先阅读[知识工作入门](https://antigravity.google/docs/learn/knowledge-work/)或[界面布局](https://antigravity.google/docs/settings#interface-layout)。

第 4 步涵盖已连接的 **Google Workspace** 路径（**Google Docs** 和 **Gmail** 插件），以及无需任何插件的内置导出路径。

* * *

## 开始之前

| 要求 | 详情 |
| --- | --- |
| **格式** | 可下载的 ZIP 练习文件夹 + 4 个引导步骤（外加 1 个可选步骤） |
| **时间** | 10 到 15 分钟 |
| **Antigravity 形态** | [Antigravity App](https://antigravity.google/download)（推荐使用最新版本） |
| **练习文件** | [brightleaf-q3-packet.zip](https://antigravity.google/assets/docs/learn/brightleaf-q3-packet.zip)（45 KB，4 个虚构文件，用于示例发布评审，不含任何机密信息） |
| **插件** | 可选：  
**方案 A（Google Workspace）**：在左侧边栏的 **Plugins** > **Marketplace**（在软件工程布局中标记为 **Customizations**）中添加 [Google Docs](https://antigravity.google/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) 和 [Gmail](https://antigravity.google/docs/marketplace/?plugin=gmail#browse-marketplace-plugins) 插件。  
**方案 B（无插件）**：在第 4 步使用内置 PDF 导出。 |

## 你将制作什么

完成本演示后，你将得到：

*   一份从四个不匹配的源文件综合而成的单页 **Q3 Launch Readiness Brief**，位于[产物（artifact）](https://antigravity.google/docs/artifacts)中（聊天旁边的干净草稿窗格），同时你的原始文件保持不变。
*   通过行内产物评论应用针对性修改，而不是从头重写提示词。
*   一份可供队友审阅的交付物：要么是格式化的 Google Doc 配一封 Gmail 草稿，要么是适合打印的 PDF 配一封可直接复制的评审邮件。
*   可选的已保存写作规则（`/learn`）或每周重复检查（`/automation`），可在未来项目中复用。

`brightleaf-q3-packet` 里包含以下内容：

| 文件 | 内容 |
| --- | --- |
| `customer-interviews.txt` | 来自五次客户通话的杂乱笔记，包含粗略速记和两条相互矛盾的上手引语。 |
| `q3-feedback-and-budget.csv`（电子表格） | 按主题划分的支持工单数量（共 354 张工单）、修复工作量估算，以及 Q3 渠道预算（包括超出上限 $13,000 的 Paid Social）。 |
| `q3-launch-agenda.pdf` | 一页运营议程草稿，包含暂定日期、两个缺失的 `TBD` 负责人和三个开放问题。 |
| `exec-review-checklist.docx` | 领导层用于季度汇报的四部分模板。 |

* * *

## 逐步演练

### 第 1 步：在知识工作布局中打开示例文件夹

下载 [brightleaf-q3-packet.zip](https://antigravity.google/assets/docs/learn/brightleaf-q3-packet.zip) 并解压到一个普通文件夹（在 macOS 上双击 ZIP；在 Windows 上右键单击并选择 **Extract All…**，解压到例如 `Documents\brightleaf-q3-packet` 的文件夹中）。

在**知识工作（Knowledge Work）**布局中打开桌面端 **Antigravity App**（设置方法参见[知识工作入门](https://antigravity.google/docs/learn/knowledge-work/)），然后将解压后的文件夹连接为一个项目：

1.  打开 Home 消息框底部的项目菜单，选择 **New Project**。
2.  点击 **Add Folder**，选择解压后的 `brightleaf-q3-packet` 文件夹。
3.  点击 **Create**（参见 [Projects](https://antigravity.google/docs/projects)）。

Antigravity 会打开一个与 `brightleaf-q3-packet` 关联的新聊天，项目名称显示在消息框底部的项目菜单中，因此它可以直接读取全部四个文件，无需手动上传。要随时引入额外文件，可将其拖入消息框，或点击 **Add Context**（**+**）。

### 第 2 步：把杂乱笔记和数字变成初稿

要求 Antigravity 将全部四个文件综合为一个产物，让简报在聊天旁边的独立草稿窗格中打开，同时原始文件保持不变。

确保消息框底部的项目菜单中已选中 `brightleaf-q3-packet`。点击下面提示词上的 **Open in App**（或点击 **Copy prompt** 并粘贴到消息框）。**Open in App** 只会填充消息框而不会发送，因此请确认已选中 `brightleaf-q3-packet`，然后按 Enter：

```prompt
Read all four files in this folder (customer-interviews.txt, q3-feedback-and-budget.csv, q3-launch-agenda.pdf, and exec-review-checklist.docx). Draft a one-page Q3 Launch Readiness Brief as an artifact so my original files stay untouched.
- Follow the four-section structure in exec-review-checklist.docx.
- Summarize the top three customer themes with exact ticket counts from the spreadsheet (q3-feedback-and-budget.csv).
- Flag the over-budget channel and the open questions from the agenda.
- Write in plain English for a VP of Product who has five minutes before a meeting.
In parentheses, note which file each number or quote came from, and list any assumptions or missing details at the end so I can verify quickly.
```

![Antigravity App 在知识工作布局中显示已完成的第 2 步草稿，旁边是在内置 PDF 查看器中打开的 q3-launch-agenda.pdf，Folders 树中显示 brightleaf-q3-packet 的全部四个文件](images/img-01-2c00da.png)

Antigravity 完成起草后，聊天旁边会出现 **Overview** 面板，其中 **Artifacts** 下是你的简报，**Documents** 下是你的源文件，还有一个 **Files** 链接，可在侧面板的 **Folders** 树中打开全部四个练习文件（在较小屏幕上，点击聊天右上角的 **Toggle Overview Panel**）。

你可以随时在聊天和草稿旁检查任意源文件：点击 **Overview** > **Documents** 下的 `q3-launch-agenda.pdf`（或从 **Folders** 树中选择它），它会在内置 PDF 查看器中打开，你可以在其中高亮任意行并点击 **Quote** 来询问特定段落。

继续之前，用四项快速检查浏览一下你的简报草稿：

| 部分 | 检查要点 |
| --- | --- |
| **决策与结构** | `exec-review-checklist.docx` 中的全部四个部分都在，且能在两分钟内轻松扫读。 |
| **数字与预算标记** | 排名前三的客户主题引用了 `q3-feedback-and-budget.csv` 中的精确工单数（Mobile onboarding friction 142、Billing and plan confusion 98、Team and household sharing 78），并且 **Paid Social** 被标记为超出其 $35,000 上限 $13,000（计划 $48,000）。 |
| **来源与假设** | 每个数字和每条客户引语（包括 Priya N. 和 Sam K. 相互矛盾的上手观点）都注明来自四个文件中的哪一个，并在末尾列出假设或缺口。 |
| **开放问题与负责人** | 两个缺失的 `TBD` 负责人（Aug 27 封闭测试启动会和 Sep 8 支持更新）以及来自 `q3-launch-agenda.pdf` 的全部三个开放日程问题都被标出，而不是靠猜测。 |

### 第 3 步：用行内产物评论审阅并收紧

不必把摘录粘贴回聊天来解释需要改什么，直接标记产物即可：

1.  如果你的 **Q3 Launch Readiness Brief** 产物尚未在聊天旁打开，请从 **Overview** > **Artifacts** 中打开它。
2.  高亮预算风险下方超支的 **Paid Social** 列表项，在选中弹出菜单中点击 **Comment**，输入 `Move the Paid Social $13,000 over-cap warning right under the decision summary, and turn the top three customer themes into a compact 3-row table with Theme, Ticket Count, and Effort.`，然后点击 **Add Comment**。（你可以先在不同行上排队任意数量的行内评论，再发送后续消息。）
3.  在消息框中发送一条简短的后续消息：`Apply my comment and keep the full brief under 400 words.`

![知识工作侧面板中打开的 Q3 Launch Readiness Brief 产物，超预算的渠道风险已高亮，行内 Comment 框已打开并准备点击 Add Comment](images/img-02-5cb01a.png)

Antigravity 会读取你排队的反馈并就地更新产物。如果要在聊天回复中询问单个句子，请改为高亮它并点击 **Quote**（参见[提及与引用](https://antigravity.google/docs/at-mentions)）。

### 第 4 步：打包并分享以供团队审阅

使用下面的任一方式，把完成的简报转成你团队实际审阅的格式。如果你要更新现有的团队共享 Google Doc 而不是新建一个，请按照[与队友安全地共同编辑共享 Google Docs](https://antigravity.google/docs/learn/knowledge-work/#edit-shared-google-docs-safely-with-teammates)操作。

#### 方案 A：使用 Google Docs 和 Gmail 插件分享

如果你尚未添加 [Google Docs](https://antigravity.google/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) 和 [Gmail](https://antigravity.google/docs/marketplace/?plugin=gmail#browse-marketplace-plugins) 插件，请在左侧边栏的 **Plugins** > **Marketplace** 中安装它们（或浏览全部 [Google Workspace 插件](https://antigravity.google/docs/marketplace/?shelf=google-workspace#browse-marketplace-plugins)），然后返回你的对话。每个 Google Workspace 插件在首次使用时都会在浏览器中完成连接。

复制以下后续提示并粘贴到当前对话中：

```text
Create a new Google Doc titled "Brightleaf Q3 Launch Readiness Brief (Draft for Review)" from our finished artifact, keeping the headings and summary table intact. Then create a Gmail draft (do not send it) for my launch review group with a three-bullet summary, two specific questions for reviewers, and the link to the new Google Doc.
```

在 **Request Review** 下，Antigravity 在创建 Google Doc 和保存 Gmail 草稿之前会暂停，并在消息框上方显示用平实语言写成的审批卡片。批准每张卡片，然后在 Gmail 中检查草稿，添加你的真实收件人，并由你自己发送。

#### 方案 B：不安装插件分享（内置导出）

要使用内置产物控件打包相同的审阅交付物，请执行以下操作：

1.  在侧面板产物标题栏的右上角，点击 **More actions**（**⋮**）。
    
2.  选择 **Export as PDF** 打开打印对话框（标题和表格保持不变），然后选择 **Save as PDF**（你也可以使用 **Export Artifact** 保存本地副本，或用 **Copy** 将文本粘贴到别处）。
    
3.  复制以下后续提示并粘贴到当前对话中，以撰写一封配套说明：
    
    ```text
    Draft a short review email I can copy and paste into my email client. Include a three-bullet summary of the Q3 Launch Readiness Brief, two questions for the operations and marketing leads, and a placeholder line where I will attach the PDF. Put the email in a new artifact.
    ```
    

![Q3 Launch Readiness Brief 的产物标题栏 More actions 菜单已打开，显示 Copy、Export Artifact 和 Export as PDF](images/img-03-68c4bc.png)

邮件产物出现后，点击 **More actions**（**⋮**）> **Copy**，将其直接粘贴到你的邮件应用中。

### 第 5 步：保存你的偏好设置或设置每周检查（可选）

一旦某个工作流用起来顺手，就用内置斜杠命令把它变成可复用的快捷方式（参见[面向知识工作的实用斜杠命令](https://antigravity.google/docs/learn/knowledge-work/#helpful-slash-commands-for-knowledge-work)）。

#### 用 `/learn` 一次保存你所在角色的标准和安全规则

点击 **Open in App** 或 **Copy prompt**，用 [`/learn`](https://antigravity.google/docs/commands/learn) 保存你的简报格式和文件安全习惯：

```prompt
/learn Always draft executive briefs as an artifact first before touching shared Google Docs, never overwrite my original files or templates (save a new copy instead), lead with the decision needed, and create Gmail drafts instead of sending emails directly.
```

![由 /learn 生成的规则提案产物在知识工作侧面板中打开，保存前等待批准](images/img-04-a0fad3.png)

Antigravity 会在产物面板中打开一份简短的规则提案，并在保存任何内容之前等待你的批准。

#### 用 `/automation` 自动执行每周文件夹检查

如果你的团队每周都会把新笔记放进项目文件夹，请点击 **Open in App** 或 **Copy prompt** 设置每周一重复检查：

```prompt
/automation every Monday at 9am, check the brightleaf-q3-packet folder for new files, summarize what changed since last week, and save a Gmail draft for my review without sending it
```

如果你在第 4 步跳过了 Gmail 插件，请将 `save a Gmail draft for my review without sending it` 替换为 `write a new summary artifact`。

在 Antigravity App 的 Automations 标签页中设置并开启周期性任务。

Antigravity 会引导你确认日程和时区，提供一次快速试运行来限定权限范围，并将该任务保存在 **Automations** 标签页的 **Paused** 状态，直到你将其开启。在无人值守运行期间，未经批准的操作会被自动阻止，Gmail 邮件也绝不会自行发送。详情请参见[权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs/)和[自动执行命令（`/automation`）](https://antigravity.google/docs/commands/automation)。

* * *

## 为什么这个工作流有效

*   在产物中起草并带上行内来源引用，可以让原始文件夹和模板保持不变，同时让你在几秒内核实每个数字。
*   直接在草稿上留下行内评论，可以一次性修正具体段落或表格，而不是把修改意见埋在冗长的聊天记录里。
*   把起草和发送分开，可以在每次对外分享之前保留人工检查，无论你导出 PDF、创建 Google Doc，还是保存 Gmail 草稿。

* * *

## 改造成你自己的用法

把前两条后续提示中的任意一条复制并粘贴到你当前活跃的 `brightleaf-q3-packet` 对话中。对于第三条提示，请先创建一个指向你电脑上真实文件夹的新项目：

### 把简报变成幻灯片大纲（快速微调）

```text
Turn our Q3 Launch Readiness Brief into a 6-slide executive review deck outline as a new artifact. Give each slide one takeaway headline, three short bullets, speaker notes, and exact numbers pulled from q3-feedback-and-budget.csv.
```

如果你从 **Plugins** > **Marketplace** 连接了 [Google Slides](https://antigravity.google/docs/marketplace/?plugin=gslides#browse-marketplace-plugins) 插件，就可以继续要求 Antigravity 直接在 Google Slides 中制作幻灯片。

### 压力测试风险与利益相关者问题（快速微调）

```text
Act as a skeptical finance lead and operations manager reviewing our Q3 Launch Readiness Brief. List the five toughest questions they are likely to ask about the over-budget channel, missing owners, and timeline, along with short answers grounded only in our four folder files. Flag any question that our current files cannot answer yet.
```

### 在你自己的项目文件夹上运行相同工作流（你自己的文件）

创建一个指向真实文件夹的新项目（其中包含会议记录、客户反馈或供应商报价），然后点击 **Open in App** 或 **Copy prompt**，并在发送前替换方括号中的占位符：

```prompt
Read the files in this folder and draft a one-page <document type, such as project update or vendor comparison> as an artifact without editing my original files. Tailor it for <audience>, highlight the top three takeaways with supporting numbers or quotes, and list open questions or missing owners at the end.
```

* * *

## 故障排查

| 症状 | 正在发生什么以及如何修复 |
| --- | --- |
| 侧面板文件树显示 **Workspace** 而不是 **Folders**，或者 Settings 中没有 **Interface Layout** | **知识工作（Knowledge Work）**布局面向个人 Google 账户（`v2.30.0+`）。商业账户和 Gemini Enterprise 账户使用**软件工程（Software Engineering）**布局。本演练中的每一步工作方式都相同；凡本指南提到 **Folders** 的地方，请使用 **Workspace**。 |
| 聊天拒绝大型 ZIP 压缩包或一批文件 | 聊天附件有大小和文件数量限制。请将压缩包解压到普通的本地文件夹（在 Windows 上使用像 `Documents\ProjectName` 这样的短路径以避免文件名长度限制），并从 Home 消息框底部的项目菜单连接它（**New Project** > **Add Folder**）。 |
| 你的新消息位于 **Queued Messages** 下，Antigravity 没有回复 | 查看消息框上方是否有等待你回答的审批卡片，然后批准、拒绝或跳过它。如果提示显示不熟悉的技术名称，或要求读取你未预料到的敏感配置或密码文件，请拒绝并先让 Antigravity 解释它需要什么。 |
| 某个 Google Workspace 插件要求你再次登录，或者登录卡住 | 每个 Google Workspace 插件都独立于你的 Antigravity 主登录进行连接。打开 **Plugins** > **Installed** 检查或重新连接该插件，或直接改用**方案 B**（内置 PDF 导出），以免工作被阻塞。 |
| 产物的 **More actions**（**⋮**）菜单中没有 **Export as PDF** | **Export as PDF** 出现在文本类产物上，例如简报、计划和提纲。对于图片或其他格式，请使用 **Export Artifact** 或 **Copy**。 |
| 一次大型运行耗时过长、方向跑偏、因错误停止或生成的文件打不开 | 随时点击消息框中的红色方形停止按钮（**Cancel**）暂停，并用更小的步骤重新引导（对大型真实数据包，先要求给出简短提纲和假设列表）。在 **Overview** > **Artifacts** 或 **Overview** > **Files** 中查看你上次保存的草稿。如果你要求生成的是本地 Word（`.docx`）或 Excel（`.xlsx`）文件而不是 PDF 或 Google Doc，请在分享前自行打开检查版式和数字。 |
| Antigravity 在错误的文件夹中查找或跳过了你的某个文件 | 检查消息框底部项目菜单中的当前项目名称。要在下一轮指向特定文件，点击 **Add Context**（**+**）（或输入 `@`）并直接选择其名称（参见[提及与引用](https://antigravity.google/docs/at-mentions)）。 |

* * *

## 后续步骤

[

知识工作

知识工作入门

设置知识工作布局、连接日常工具，并养成与队友共同编辑共享 Google Docs 的安全习惯。

](https://antigravity.google/docs/learn/knowledge-work/)[

工作流

权限与无人值守运行

选择 Antigravity 可以不询问就执行的操作，并在启用循环 /automation 任务前检查权限。

](https://antigravity.google/docs/learn/permissions-and-unattended-runs/)[

工作流

扩展 Antigravity

把可重复的例行工作变成已保存的技能，连接 Marketplace 插件，并与团队分享配置。

](https://antigravity.google/docs/learn/extending-antigravity/)
