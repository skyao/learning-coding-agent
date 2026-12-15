---
title: "项目（Projects）"
linkTitle: "项目"
date: 2026-12-14
originalTitle: "Projects"
sourceUrl: "https://antigravity.google/docs/projects/"
altUrls: ["https://antigravity.google/docs/projects.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：项目用于组织多文件夹工作区配置、隔离的智能体设置和对话历史，在 Remote Agents 中则以外部 Resources 代替本地文件夹并支持 `/env-setup`。项目可包含一个或多个本地文件夹或 Git 检出，在 Antigravity App 中新建对话时可选 Local 模式或创建独立 Git worktree 的 New worktree 模式，Knowledge Work 布局（`v2.30.0+`）下不显示 worktree 选择器。项目拥有独立的设置和权限，创建时以 Inherit Global 开始，`v2.39.0+` 的 Request Review 预设让终端命令在沙箱内不提示、沙箱外需批准。CLI 默认在 `default-cli-project` 运行，支持 `--project`、`--new-project`、`/resume` 以及用 `/fork <project_id>` 把对话复制到另一项目。

**保留理由**：说明项目模型与旧 Workspace 模型在目录范围、设置与权限隔离上的差异，并给出本地与新 worktree 选择、预设版本差异和 CLI 项目相关命令。

---
