---
title: "侧边面板与总览面板"
linkTitle: "侧边面板与总览面板"
date: 2026-12-15
originalTitle: "Side panel and Overview panel"
sourceUrl: "https://antigravity.google/docs/side-panel/"
altUrls: ["https://antigravity.google/docs/side-panel.md"]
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

**内容摘要**：Antigravity App 的侧边面板在对话旁用独立标签页打开 artifacts、文件、diff、终端、子 agent 对话和网页；右侧的 Overview 面板列出对话目前已产生的成果。Overview 顶部列出 Review（含增删行数）、Files、Terminal、Plugins，下方分组列出 Subagents、Background Tasks、Goals、Documents、Artifacts、Links、Pull Requests 等，每节最多显示 4 项，点 See all 展开其余。面板默认开启，可用 Cmd+Option+O（macOS）或 Ctrl+Alt+O（Windows/Linux）切换，侧边面板快捷键为 Cmd+Shift+B / Ctrl+Shift+B。Knowledge Work 布局（v2.30.0+）下 Overview 在对话产生输出前保持隐藏，并省略 Review、Terminal 行和 Customize Sections 菜单。还支持标签页管理、分栏（Split Right/Down）及多项快捷键。

**保留理由**：提供 Antigravity App 侧边面板与 Overview 面板的分区结构、可见性变化与快捷键对照，是了解桌面端工作区如何组织 artifacts、终端和子 agent 资料的唯一页面。

---

侧边面板与总览面板

适用平台：Antigravity App

在 Antigravity App 中，侧边面板在对话旁展示你的工作内容。产物、文件、差异、终端、子 agent 对话和网页各自在独立的标签页中打开。**总览（Overview）**面板列出对话到目前为止产生的内容，让你一键打开其中任意一项。

## 总览面板

每个对话的右上角都有一个**总览**面板。在此示例中，agent 规划并添加了一个 API 端点，因此面板显示启动器行以及 agent 创建的两个产物：

![Antigravity App 中的一个对话，agent 在其中规划并添加了 GET /v1/bookmarks/ 端点。右上角的总览面板显示审查、文件、终端和插件行，以及列出 Walkthrough 和 Implementation Plan 的产物分区](images/img-01-11a3b2.png)

要显示或隐藏面板，点击对话右上角的**切换总览面板（Toggle Overview Panel）**，或 macOS 按 Cmd+Option+O、Windows 和 Linux 按 Ctrl+Alt+O。面板默认打开，Antigravity 会记住你对每个对话的选择。

当对话旁空间不足时（例如在小窗口中打开了侧边面板），总览面板会隐藏。点击**切换总览面板**可在对话上方打开它，按 Esc 或点击其外部即可再次关闭。

注意

在**知识工作（Knowledge Work）**[界面布局](https://antigravity.google/docs/settings#interface-layout)（`v2.30.0+`）中，**总览**面板在对话产生输出之前保持隐藏，省略**审查（Review）**和**终端（Terminal）**行以及**自定义分区（Customize Sections）**菜单，将**文件（Files）**侧边栏树标记为**文件夹（Folders）**，并聚焦于**文档（Documents）**、**产物（Artifacts）**、**链接（Links）**、**上传（Uploads）**和**后台任务（Background Tasks）**。

### 顶部的行

| 行 | 功能 |
| --- | --- |
| **审查（Review）** | 打开**审查**标签页，显示项目 Git 仓库中的变更。该行显示新增和删除的总行数。详情参见[审查变更（Review changes）](https://antigravity.google/docs/review-changes)。 |
| **文件（Files）** | 打开**打开文件（Open File）**标签页，显示项目的文件树。点击文件即可打开，或点击**打开文件**搜索文件。 |
| **终端（Terminal）** | 打开新的终端标签页。每次点击都会启动另一个终端。 |
| **插件（Plugins）** | 列出你已安装的[插件](https://antigravity.google/docs/plugins)和 [MCP Apps](https://antigravity.google/docs/mcp-apps)添加到侧边面板的视图。将鼠标指向该行即可查看。 |

### 分区

在顶部的行下方，面板将对话产生的内容分组为各个分区：

| 分区 | 列出的内容 |
| --- | --- |
| **子 agent（Subagents）** | agent 启动的[子 agent](https://antigravity.google/docs/subagents)。点击其中一个可在侧边面板中跟踪其对话。 |
| **后台任务（Background Tasks）** | 在后台运行的任务。点击其中一个可在标签页中打开。要停止正在运行的任务，将鼠标指向它并点击**取消任务（Cancel Task）**。 |
| **目标（Goals）** | 对话的目标，正在运行的目标排在最前。详情参见[目标（Goals）](https://antigravity.google/docs/commands/goal)。 |
| **文档（Documents）** | 来自对话的 PDF、Office 文件和 Google Workspace 链接。 |
| **产物（Artifacts）** | agent 创建的[产物](https://antigravity.google/docs/artifacts)，例如实施计划或演练说明。点击其中一个可在标签页中打开。 |
| **链接（Links）** | agent 作为产物分享的网页。点击其中一个可在[内置浏览器](https://antigravity.google/docs/browser)中打开。仅当 agent 保存了链接时才显示。 |
| **拉取请求（Pull Requests）** | 对话中关联的 GitHub 拉取请求，带有实时状态标签。 |
| **修改的文件（Modified Files）** | 发生变更的文件。点击其中一个可打开其差异。此分区默认隐藏。 |
| **上传（Uploads）** | 你附加到提示词中的文件（PDF 除外）。此分区默认隐藏。 |

没有内容的分区不会出现。每个分区最多显示四项；点击**查看全部（See all）**可显示其余项。在**子 agent**、**后台任务**和**目标**中，正在运行的项目始终显示，已完成的项目在你点击**查看全部**时出现。要折叠或展开分区，点击其标题。

### 选择显示哪些分区

点击**自定义分区（Customize Sections）**（面板右上角的三个点），然后点击某个分区以显示或隐藏它。对勾表示该分区已显示。你的选择适用于所有对话。

![自定义分区菜单在总览面板旁打开，子 agent、后台任务、目标、文档、产物和链接旁有对勾，修改的文件和上传旁没有对勾](images/img-02-b38c1b.png)

## 侧边面板中的标签页

当你打开产物、文件、差异、终端、子 agent 对话或网页时，它会在对话旁的侧边面板中作为标签页打开。要显示或隐藏侧边面板，点击窗口右上角的**切换侧边面板（Toggle Side Panel）**，或 macOS 按 Cmd+Shift+B、Windows 和 Linux 按 Ctrl+Shift+B。

通过搜索或文件树打开的文件会作为预览标签页打开，其名称以斜体显示。下一个打开的文件会替换它。要让文件保留在自己的标签页中，请双击该标签页。

### 打开新标签页

点击最后一个标签页后的**新标签页（New Tab）**（**+**），或 macOS 按 Cmd+T、Windows 和 Linux 按 Ctrl+T。新建标签页页面显示以下内容：

*   **搜索或输入 URL**：输入以搜索你打开的标签页、项目中的文件以及对话的子 agent、产物和后台任务。你也可以输入网址或搜索词，然后选择**打开（Open）**后接地址，或选择**搜索 Google（Search Google for）**后接搜索词，在[内置浏览器](https://antigravity.google/docs/browser#use-the-built-in-browser-manually)中打开页面。
*   **审查**、**打开文件**、**终端**和**浏览器**：打开审查标签页、搜索要打开的文件、启动终端，或打开浏览器标签页。**打开文件**会打开[命令面板](https://antigravity.google/docs/search#find-files)的**文件（Files）**类别。
*   对话的总览分区，例如**产物**。

![Antigravity App 的侧边面板，打开了 Walkthrough 和 bookmarks.js 标签页以及新建标签页页面。页面上有“搜索或输入 URL”框、审查、打开文件、终端和浏览器项，以及列出 Walkthrough 和 Implementation Plan 的产物分区，左侧是对话](images/img-03-5c1817.png)

### 管理标签页

*   **重新排列标签页**：将标签页拖动到新位置。
*   **切换标签页**：在所有平台上，按 Ctrl+Tab 切换到下一个标签页，按 Ctrl+Shift+Tab 切换到上一个标签页。
*   **关闭标签页**：将鼠标指向标签页并点击**X**，中键点击标签页，或 macOS 按 Cmd+W、Windows 和 Linux 按 Ctrl+W。关闭最后一个标签页时，侧边面板也会关闭。
*   **关闭多个标签页**：右键点击标签页，可关闭它、所有其他标签页，或它左侧或右侧的标签页。在**审查**标签页和插件添加的标签页上，还可以选择**固定标签页（Pin Tab）**。
*   **重新打开已关闭的标签页**：macOS 按 Cmd+Shift+T，Windows 和 Linux 按 Ctrl+Shift+T。标签页会在其先前位置和滚动点重新打开。再次按该快捷键可重新打开你之前关闭的标签页。
*   **刷新标签页**：点击产物或文件标题栏中的**刷新（Refresh）**，从磁盘重新加载其内容。
*   **切换从右到左文本**：在正文文件标签页（`.md` 和 `.txt`）上，可从标签页标题菜单按标签页切换从右到左（RTL）的文本方向。
*   **最大化侧边面板**：点击侧边面板右上角的**最大化窗格（Maximize Pane）**，或 macOS 按 Cmd+Shift+M、Windows 和 Linux 按 Ctrl+Shift+M。面板会滑到对话上方，底部会出现一个悬浮的输入框胶囊，让你无需离开最大化视图即可查看 agent 状态并发送后续提示。要回到并排视图，点击**恢复窗格（Restore Pane）**或再次按该快捷键。

## 分屏视图

要并排处理两个对话，请拆分窗口：

*   要在当前对话旁打开新对话，点击**更多操作（More actions）**（对话顶部的三个点），指向**拆分（Split）**，然后选择**向右拆分（Split Right）**或**向下拆分（Split Down）**。你也可以在 macOS 上按 Cmd+D（向右拆分）或 Cmd+Shift+D（向下拆分），或在 Windows 和 Linux 上按 Ctrl+D 或 Ctrl+Shift+D。
*   要在当前对话旁打开已有对话，在侧边栏中指向它，点击**更多选项（More options）**（三个点），指向**拆分**，然后选择**向右拆分**或**向下拆分**。
*   要在某个窗格中替换当前对话并启动新对话，请在该窗格的**更多操作**菜单中选择**拆分** > **替换为新对话（Replace with New）**。
*   要关闭窗格，点击窗格顶部的**从拆分中移除（Remove from Split）**（**X**）。

每个窗格都有自己的**切换总览面板**按钮。在窄窗格中，窗格顶部的工具栏仅在你指向窗格或窗格获得焦点时出现。

## 键盘快捷键

| 操作 | macOS | Windows 和 Linux |
| --- | --- | --- |
| 显示或隐藏总览面板 | Cmd+Option+O | Ctrl+Alt+O |
| 显示或隐藏侧边面板 | Cmd+Shift+B | Ctrl+Shift+B |
| 打开新标签页 | Cmd+T | Ctrl+T |
| 查找并打开文件 | Cmd+P | Ctrl+P |
| 关闭当前标签页 | Cmd+W | Ctrl+W |
| 重新打开上次关闭的标签页 | Cmd+Shift+T | Ctrl+Shift+T |
| 下一个或上一个标签页 | Ctrl+Tab 或 Ctrl+Shift+Tab | Ctrl+Tab 或 Ctrl+Shift+Tab |
| 最大化或恢复侧边面板 | Cmd+Shift+M | Ctrl+Shift+M |
| 向右拆分 | Cmd+D | Ctrl+D |
| 向下拆分 | Cmd+Shift+D | Ctrl+Shift+D |

要查看所有快捷键，请前往**设置** > **快捷键（Shortcuts）**。

## 相关页面

*   [审查变更（Review changes）](https://antigravity.google/docs/review-changes)：在**审查**标签页中审查 agent 的差异。
*   [产物（Artifacts）](https://antigravity.google/docs/artifacts)：阅读并评论在侧边面板中打开的计划和演练说明。
*   [搜索与命令面板（Search and command palette）](https://antigravity.google/docs/search)：查找对话、文件和命令。
*   [MCP Apps](https://antigravity.google/docs/mcp-apps)：从 MCP 服务器添加交互式 HTML 视图、侧边面板标签页和自定义文件查看器。
