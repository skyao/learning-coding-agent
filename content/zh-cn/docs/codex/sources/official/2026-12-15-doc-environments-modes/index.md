---
title: "Codex 文档：Codex 运行环境"
linkTitle: "Codex 运行环境"
date: 2026-12-15
originalTitle: "Codex environments"
sourceUrl: "https://learn.chatgpt.com/docs/environments/modes"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文末尾的 Illustration 行按文字说明保留，未配图。已翻译。

**内容摘要**：在 ChatGPT 桌面 app 中打开 Codex 并新建 chat 时，需选择运行位置：Local 直接在当前项目目录工作，Worktree 在 Git worktree 中隔离改动，Cloud 在独立工作区运行远程任务。原文说明 Local 和 Worktree 对话都在本机运行，可用 Work in 选择 This computer 或 Cloud；也可在网页或手机上开始和继续 cloud 任务。创建环境要在网页或桌面 app 新建任务，选 Work in > Cloud，打开 Select environment 并选择 Create environment，Codex 会检查所选仓库并帮助准备和测试其设置后再发布。每个 Cloud 任务有独立的工作文件，本机的本地文件、运行进程、浏览器登录和 VPN 访问不会自动转移到 cloud 任务。

**保留理由**：该页是 Codex 官方对 Local、Worktree、Cloud 三种环境模式的说明，给出环境创建、共享和 cloud 任务隔离边界的一手描述。

---

Codex 运行环境

在 ChatGPT 桌面应用（desktop app）中，打开 ChatGPT 下拉菜单并选择 **Codex**。
开始 Codex 聊天时，选择它的运行位置：

- **本地（Local）**：直接在当前项目目录中工作。
- **工作树（Worktree）**：在 Git worktree 中隔离改动。[了解更多](https://learn.chatgpt.com/docs/environments/git-worktrees)。
- **云端（Cloud）**：在独立工作区中运行远程任务。有关选择环境的帮助，请参阅[云端环境（Cloud environments）](https://learn.chatgpt.com/docs/environments/cloud-environments)。

**本地** 和 **工作树** 聊天都在你的计算机上运行。
使用 **工作位置（Work in）** 选择 **此计算机（This computer）** 或 **云端**。对于本地 Git 项目，单独的 **工作树** 控件让你可以把改动与当前检出（checkout）隔离开来。

如果默认环境可用，选择它即可开始，而无需选择仓库。你也可以选择已发布的环境。在企业工作区中，选择已发布的环境，或向管理员申请共享环境的访问权限。共享访问让你可以使用该环境；它并不授予编辑该环境的权限。

你也可以在网页或移动端开始和继续云端任务。在移动端，打开 **Codex** 并选择一个可用的环境。

要创建环境，请在网页或桌面应用中开始一个新任务。
选择 **工作位置** > **云端**，打开 **选择环境（Select environment）**，然后选择 **创建环境（Create environment）**。Codex 会检查你选择的仓库，并在你发布之前帮助准备和测试其设置。

在桌面应用中，如果项目仓库托管在 GitHub.com 且你已连接 GitHub 账号，默认环境可以自动使用该项目的仓库。这种自动项目设置不包含 GitLab 仓库。向正在运行的任务添加仓库（包括在移动端）与这种自动项目设置是分开的。请参阅[云端环境](https://learn.chatgpt.com/docs/environments/cloud-environments#start-a-task-in-codex-cloud)。

每个云端任务都有自己独立的工作文件。在桌面应用中，当你向运行在默认环境中的任务添加仓库时，该变更只适用于当前任务。要在多个任务之间复用一套设置，请创建一个可复用环境。任务中的文件变更不会更新已发布的环境。如果你有权限编辑该环境，要更改它未来任务的起点，请更新并重新发布该环境的设置。

云端任务使用其云端环境中可用的文件和服务。你计算机上的本地文件、运行中的进程、浏览器登录状态和 VPN 访问权限不会自动转移给它。

更多术语请参阅 [Codex 概念](https://learn.chatgpt.com/docs/prompting)。

> 插图：桌面端输入框（composer），「工作位置」菜单展开到「此计算机」和「云端」，另有一个单独的「工作树」选项
