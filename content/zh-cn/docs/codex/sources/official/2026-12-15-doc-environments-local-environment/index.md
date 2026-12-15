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
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 协作流程, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的 feature-grid HTML 区块和 Illustration 文字行按抽取结果保留，未配图。待翻译。

**内容摘要**：Local environments 用于配置 worktree 的设置步骤和项目常用操作，仅在 ChatGPT 桌面 app 的 Codex 中可用，通过 ChatGPT 桌面 app 设置面板配置，配置存放在项目根目录的 .codex 文件夹并可提交到项目 Git 仓库与他人共享。Codex 在新 chat 开始时创建新 worktree 会自动运行 setup scripts，可用来安装依赖或运行构建，并可按 macOS、Windows 或 Linux 定义平台专用脚本覆盖默认值。Actions 用于定义启动开发服务器或运行测试套件等常用任务，显示在 ChatGPT 桌面 app 顶栏并在集成终端中运行，还可为每个 action 选择图标。桌面 app 提供内置 Git 工具：diff 面板显示当前 checkout 的改动并可添加行内评论供 Codex 处理，可暂存或回退单个 chunk 或整个文件、提交、推送分支并创建 pull request。

**保留理由**：该页说明 Codex 桌面 app 中本地环境的配置存放位置、worktree setup scripts 与 actions 机制，以及桌面端内置 Git 操作，是本地运行环境形态的一手文档。
