---
title: "改进版本控制体验"
linkTitle: "VCS 与终端面板"
date: 2026-08-24
originalTitle: "Improving the version control experience"
sourceUrl: "https://antigravity.google/blog/vcs-and-terminal/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [协作流程, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：在 Antigravity 2.0 右侧面板加入 Git 版本控制（VCS）控件和嵌入式终端标签页。侧边栏不只显示 Agent Edits（编辑工具产生的改动），还显示相对当前分支的所有改动，包括 Python 脚本、外部文本编辑器或 Bash 脚本对文件造成的修改。面板提供 Agent Edits、Uncommitted、Branch 视图切换，支持 split/unified diff 与 diff 搜索、暂存与取消暂存、提交（含自动生成提交信息预览），以及直接执行 Git 操作。嵌入式终端可用于运行测试、linter、构建工具和包管理等命令。

**保留理由**：说明 VCS 面板对非 agent 修改与相对 origin/main 分支差异的覆盖方式，以及交互细节和嵌入式终端。

---

改进版本控制体验

与 AI 编码助手协作时，可审查性和信任至关重要。你需要确切知道工作区中发生了什么改动、如何改动，以及你的仓库当前处于什么状态。

我们以前需要在 Antigravity 2.0、终端以及同时运行的任何独立版本控制系统 GUI 之间切换。在这次更新中，我们直接在 Antigravity 右侧面板中引入了 **Git 版本控制系统（Version Control System，VCS）控件**，为你提供一流的使用版本控制操作的 UI。我们还添加了一个终端标签页，这样你想要运行的任何其他命令都只需点击一下，你能够保持工作流，而不必切换应用。

## 具体改了什么？

我们更新了智能体侧边栏，现在不仅显示 Agent Edits（通过编辑工具所做的更改），还显示针对你当前分支所做的任何更改。这些包括 Python 脚本修改你的文件、在单独的文本编辑器中编辑，以及 Bash 脚本编辑文件产生的副作用等。

当侧边面板只跟踪智能体工具编辑时，你的 UI 会与工作目录不同步。你最终会不断切回终端运行 `git status` 和 `git diff`。我们通过在 Antigravity 2.0 中添加 VCS diff 跟踪器并额外提供终端标签页来简化这一点。让你更灵活地跟踪对仓库的更改，并根据需要启动命令行工具。

## 交互体验：试用 VCS 侧边面板

直接在这个交互式模拟中测试工作流：

- **切换视图**：在左上角，使用顶部的下拉菜单在 **Agent Edits**、**Uncommitted** 和 **Branch** 之间切换，查看 Antigravity 如何对更改进行分类。
- **检查 diff**：在右侧边栏中，点击修改过的文件，在 `...` 菜单中切换 **分栏（Split）与统一（Unified）diff**，或使用搜索工具搜索 diff。
- **使用终端**：在左上角，点击活动栏中的**终端图标**，运行诸如 `git status` 或 `go test ./...` 的命令。
- **暂存并提交**：点击**提交（Commit）**打开提交对话框，并预览自动生成的提交信息。

审查（Review）

暂存并提交所有更改

切换侧边栏

0/0

Agent Edits，2 个文件

终端

添加终端 ⌃⇧`

### 创建提交

将更改提交到 feat/conway-toroidal-grid

包含所有工作区更改

✓已将所有更改暂存并提交到分支

交互式预览：这是功能的演示性模拟；实际产品中的外观和布局会略有不同。

## Antigravity 侧边面板的新内容

通过位于**右侧面板**的新 VCS 集成，Antigravity 直接连接到你的 Git 工作树。你获得一个单一、统一的视图，查看分支和工作区中的所有更改。

### 审查窗格中的 VCS 集成

查看你当前工作目录真实、基于 VCS 的 diff。面板反映你的分支相对于 `origin/main` 的更改，以及工作区中的任何未提交更改，无论它们是由智能体还是其他工具做出的。以 Git 原生的精度审查这些更改。侧边栏为你的**已暂存更改**提供专用视图，使审查已暂存并准备好下一次提交的内容变得轻而易举。根据你的仓库状态，直接从 UI 执行相关 Git 操作：

- **暂存和取消暂存更改**：直接从列表中选中并暂存修改过的文件。
- **提交**：编写你的提交信息并直接从侧边栏提交更改，无需切换上下文。

### 用于其他所有事情的嵌入式终端

直接嵌入 Antigravity 2.0 的终端让你可以使用更多以前需要切换才能使用的命令行工具。现在，你可以通过让开发工具在终端中一键可达来保持专注。使用终端运行测试、linter、构建工具、执行包管理，以及任何你需要使用的其他命令行工具。

## 总结与下一步

虽然对 Git 工作树的完整可见性解决了一个重大的可见性缺口，但真正的好处是在 Antigravity 2.0 内端到端完成开发循环。通过将工作树 diff、嵌入式终端和直接 Git 操作结合在右侧面板中，你可以检查智能体正在做的更改、运行命令并推送提交，而无需切换上下文。

我们很想知道你如何使用新的 VCS 控件！在日常工作流中试用侧边面板，并在 **[X（@antigravity）](https://x.com/antigravity)** 上告诉我们你的想法。
