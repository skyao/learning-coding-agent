---
title: "面向知识工作的 Antigravity"
linkTitle: "知识工作版界面"
date: 2026-11-09
originalTitle: "Google Antigravity for Knowledge Work"
sourceUrl: "https://antigravity.google/blog/antigravity-for-knowledge-work/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 推出面向知识工作的新用户体验：App 提供 Knowledge Work 与 Software Engineering 两种界面布局，运行同一个 agent 并保留对前沿模型、本地文件、插件、skills、rules、自定义 agent 和 MCP 的完整访问。官方称 Google 内部已有数万名非软件工程岗位员工每周使用 Antigravity；新用户首次登录可按 Software Engineering、Knowledge Work、Data & Analytics、Science、Design 选择角色，自动定制布局、起始提示和推荐插件。用户可在 Settings > General > Interface Layout 切换，默认对现有用户为 Software Engineering，切换即时生效无需重启。Knowledge Work 布局创建基于文件夹的项目和 No Project 对话而不提示 Git worktree，隐藏分支选择和 IDE 交接按钮，简化工具调用显示、权限提示与侧栏，并将 Terminal、Workspaces 等开发者控制折叠进 Advanced Settings。

**保留理由**：记录 Knowledge Work 布局与 Software Engineering 布局在界面和 Git/终端元素上的具体差异，以及角色化 onboarding 和切换路径。

---

Google Antigravity 面向知识工作

随着 Google Antigravity 的采用规模不断扩大，我们看到人们把 Antigravity 用于远超代码的领域。除了软件工程之外，越来越多的日常会话聚焦于深度研究、数据分析、起草文档和演示文稿、原型设计，以及自动化日常流程。我们在 Google 内部也看到了完全相同的需求拉动：在软件工程之外，成千上万的 Google 员工（Googlers，分布在销售、财务、法务、产品、设计、研究、市场和运营岗位）现在每周与工程师一样依赖 Antigravity 完成工作。

## 以软件开发为核心，为每一种角色而构建

我们的业务是帮助世界通过产品和研究交付价值。无论你在做什么，底层的逻辑和系统最终都需要被构建出来，而这需要软件开发。这就是为什么软件开发是、并将继续是 Antigravity 所赋能事物的核心。

但真正*交付价值*从来不是孤立发生的。它需要每一个角色——工程、产品、设计、数据、科学、运营和市场推广——用共同的语言、共享的上下文和相互理解来协作。而在复杂软件工程中锻造出的完全相同的智能体能力（多步推理、直接在本地文件夹和已连接工具上工作、编排子 agent（subagent）和插件，以及在丰富的产物上迭代），也正是让一个 agent 对严谨的知识工作真正有用的东西。

支持知识工作不应该意味着让非开发者去使用一个被削弱的体验，也不应该意味着仅仅为了与 agent 协作就强迫所有人去应付 Git 工作树（worktree）、终端面板和逐行的代码差异。这就是为什么 Antigravity 在设计时就考虑到了每一位从事知识工作的人，也是为什么今天我们在 Google Antigravity 中推出**全新的 Knowledge Work 用户体验**，以同时支持软件工程和更广泛的知识工作。

## 同一个 Antigravity agent，按你的工作方式量身定制

虽然 Antigravity 的默认 UI 是围绕仓库、终端和代码差异构建的，但你现在可以在 Antigravity App 的两种界面布局之间选择：**Knowledge Work** 和 **Software Engineering**。两种布局运行完全相同的 Antigravity agent，都可以完整访问前沿模型、本地文件、[插件](https://antigravity.google/docs/marketplace)、[skills](https://antigravity.google/docs/skills)、[rules](https://antigravity.google/docs/rules)、[自定义 agent](https://antigravity.google/docs/subagents) 和 [MCP 服务器](https://antigravity.google/docs/mcp)，因此这些视觉变化让 Antigravity 对专业的知识工作更易上手、更直观，同时不放弃任何底层能力。

![同一段 Q4 发布规划对话在 Google Antigravity 中的并排对比：左侧的 Knowledge Work 布局专注于简洁的回复、artifact 和 Folders，右侧的 Software Engineering 布局显示工具调用、行内文件差异、Review、Terminal 和 Files](images/img-01-d1efff.png)

除了界面布局之外，我们还为新用户推出了更新后的[基于角色的引导流程（role-based onboarding flow）](https://antigravity.google/docs/getting-started)。首次登录时，你可以选择最符合你工作的描述（选项包括 **Software Engineering**、**Knowledge Work**、**Data & Analytics**、**Science** 或 **Design**），以开箱即用地自动调整你的起始界面布局、起始提示和推荐插件。

![Antigravity App 首次启动时的角色选择界面，询问「What best describes your work?」并选中了 Knowledge Work](images/img-02-bfff5e.png)

## 如何切换

- 在 Google Antigravity 中，打开 **Settings** > **General** > **Interface Layout**（macOS 上为 `Cmd+,`，Windows 和 Linux 上为 `Ctrl+,`）。
- 选择 **Knowledge Work** 或 **Software Engineering**（现有用户的默认选项）。

切换会立即在已打开和新建的对话中生效，无需重启。

![在 Google Antigravity 中在 Knowledge Work 与 Software Engineering 之间切换。](images/img-03-0c6456.jpg)

在 Google Antigravity 中在 Knowledge Work 与 Software Engineering 之间切换。

## Knowledge Work 布局有哪些变化

- **精简的项目与侧边栏：** 直接创建基于文件夹的[项目](https://antigravity.google/docs/projects)和独立的 **No Project** 对话，无需 Git 工作树提示，并隐藏 Git 分支选择器和 IDE 交接按钮。
- **更简洁的对话线程与批准：** 用一条在回合结束后清除的实时进度行替代可展开的工具调用组、内联代码差异（+/- 行数）和子 agent 卡片，让注意力留在回复和 artifact 上，并在[权限提示](https://antigravity.google/docs/permissions)中呈现通俗语言摘要。
- **以输出为中心的 Overview 与 Side Panel：** 在对话产生输出之前保持收起，移除 **Review** 和 **Terminal**，将 **Files** 树重命名为 **Folders**，并聚焦于 **Documents**、**Artifacts**、**Links**、**Uploads** 和 **Background Tasks**（当 UI 插件或 MCP Apps 处于活动状态时保留 **Plugins**）。
- **简化的 Customizations 与 Settings：** 在 **Installed** 标签页中突出显示已安装的 **Plugins**（同时已配置的 skills、rules、自定义 agent 和 MCP 服务器继续在后台运行），并将开发者控制项（**Terminal**、**Workspaces** 和详细权限规则）收纳到 **Advanced Settings** 之下。

完整的分解说明请阅读[文档](https://antigravity.google/docs/settings#interface-layout)。

## 仅仅是开始

虽然编程和软件工程仍然是 Antigravity 的核心，也是我们构建的核心，但我们能察觉用户正在以新的方式推动这个平台，我们希望在自己的用户在的地方与他们相遇。量身定制的布局只是一个开始。敬请期待更多更新，让 Antigravity 成为适合每一种知识工作的安全、一流的平台。
