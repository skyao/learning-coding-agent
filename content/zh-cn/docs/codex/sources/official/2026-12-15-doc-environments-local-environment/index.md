---
title: "Codex 文档：本地环境"
linkTitle: "本地环境"
date: 2026-12-15
originalTitle: "Local environments"
sourceUrl: "https://learn.chatgpt.com/docs/environments/local-environment"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 协作流程, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的 feature-grid HTML 区块和 Illustration 文字行按抽取结果保留，未配图。已翻译。

**内容摘要**：Local environments 用于配置 worktree 的设置步骤和项目常用操作，仅在 ChatGPT 桌面 app 的 Codex 中可用，通过 ChatGPT 桌面 app 设置面板配置，配置存放在项目根目录的 .codex 文件夹并可提交到项目 Git 仓库与他人共享。Codex 在新 chat 开始时创建新 worktree 会自动运行 setup scripts，可用来安装依赖或运行构建，并可按 macOS、Windows 或 Linux 定义平台专用脚本覆盖默认值。Actions 用于定义启动开发服务器或运行测试套件等常用任务，显示在 ChatGPT 桌面 app 顶栏并在集成终端中运行，还可为每个 action 选择图标。桌面 app 提供内置 Git 工具：diff 面板显示当前 checkout 的改动并可添加行内评论供 Codex 处理，可暂存或回退单个 chunk 或整个文件、提交、推送分支并创建 pull request。

**保留理由**：该页说明 Codex 桌面 app 中本地环境的配置存放位置、worktree setup scripts 与 actions 机制，以及桌面端内置 Git 操作，是本地运行环境形态的一手文档。

---

本地环境

本地环境（Local environments）让你可以为工作树（worktree）配置设置步骤，也可以为项目配置常用操作。

本地环境仅在 ChatGPT 桌面应用中的 Codex 里可用。
  在配置或使用本地环境之前，请先选择 **Codex**。

你通过 [ChatGPT 桌面应用设置](codex://settings)面板配置本地环境。你可以把生成的文件提交到项目的 Git 仓库中，以便与他人共享。

Codex 将这份配置存储在你项目根目录的 `.codex` 文件夹中。如果你的仓库包含多个项目，请打开包含共享 `.codex` 文件夹的那个项目目录。

## 设置脚本

由于工作树运行在与本地对话不同的目录中，你的项目可能尚未完全设置好，可能缺少依赖项或未纳入仓库的文件。当 Codex 在新对话开始时创建新工作树，设置脚本（setup scripts）会自动运行。

使用此脚本运行配置环境所需的任何命令，例如安装依赖或运行构建过程。

例如，对于 TypeScript 项目，你可能希望用设置脚本安装依赖并做一次初始构建：

```bash
npm install
npm run build
```

如果你的设置是特定于平台的，请为 macOS、Windows 或 Linux 定义设置脚本以覆盖默认值。

## 操作（Actions）

<section class="feature-grid">

使用操作来定义常见任务，例如启动应用的开发服务器或运行测试套件。这些操作会出现在 ChatGPT 桌面应用的顶栏中，便于快速访问。操作在应用的[集成终端](https://learn.chatgpt.com/docs/integrated-terminal)中运行。

操作有助于免去反复输入常见命令，例如为项目触发构建或启动开发服务器。对于一次性的快速调试，你可以直接使用集成终端。

  

> 插图：ChatGPT 桌面应用设置中显示的项目操作列表

</section>

例如，对于 Node.js 项目，你可以创建一个名为「Run」的操作，其中包含以下脚本：

```bash
npm start
```

如果你的操作中的命令是特定于平台的，请为 macOS、Windows 和 Linux 定义平台专用脚本。

为了区分你的操作，请为每个操作选择一个图标。

## 使用内置 Git 工具

在 Codex 中，ChatGPT 桌面应用为每个本地项目和工作树提供常用的 Git 控件。差异（diff）面板显示当前检出（checkout）中的改动，并允许你添加行内评论供 Codex 处理。你可以暂存或回退单个改动块（chunk）、暂存或回退整个文件、提交变更、推送分支，并创建拉取请求，而无需离开应用。

对于应用中未提供的 Git 操作，请使用[集成终端](https://learn.chatgpt.com/docs/integrated-terminal)。为了把并发变更与你的本地检出隔离开，请在[工作树](https://learn.chatgpt.com/docs/environments/git-worktrees)中启动任务。

> 插图：Codex 环境摘要面板
