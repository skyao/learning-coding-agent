---
title: "Codex 文档：开发者命令"
linkTitle: "开发者命令"
date: 2026-12-15
originalTitle: "Developer commands"
sourceUrl: "https://learn.chatgpt.com/docs/developer-commands"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。Markdown 版里的交互式 ConfigTable 只有组件占位、没有表格数据，原文从 HTML 渲染结果抽取。"
---

{{< source-info >}}

**收录说明**：直接下载网页（浏览器标识），从渲染后的 HTML 抽取正文并存为 original.md；页面地址加 `.md` 的版本里交互式 `<ConfigTable>` 只有组件占位、没有表格数据，因此改从 HTML 渲染出的表格提取。删去页面导航、图标、按钮、脚本和移动端重复表格，表格保留为 Markdown 表格；唯一的一级标题降为普通文本，站内链接补为绝对地址并把 `/codex/` 路径改为规范的 `/docs/` 路径。待翻译。

**内容摘要**：本页是 Codex 开发者界面的命令与斜杠命令参考。页面开头说明 ChatGPT 网页版有自己的输入框命令菜单，不提供桌面应用或 CLI 的命令集，ChatGPT 桌面应用的命令和斜杠命令则分别见独立页面。主体说明本页收录所有已文档化的 Codex CLI 命令和 flag：CLI 默认值继承自 `~/.codex/config.toml`，`-c key=value` 可为本次调用覆盖配置；页面用带成熟度标签（Experimental、Beta、Stable、Deprecated）的表格列出全局 flags（如 `--add-dir`、`--sandbox`、`--approve-for-me`、`--remote`、`--worktree`）、命令总览（如 `codex`、`codex exec`、`codex app-server`、`codex review`、`codex sandbox`）及逐命令详情。页面还给出 flag 组合与安全建议、交互快捷键（如 `@` 选文件、`Ctrl`+`R` 历史搜索、`Ctrl`+`O` 复制最近回复、`Tab` 排队、`Enter` 注入指令、连按两次 `Escape` 编辑并 fork、`!` 执行 shell），以及 TUI 内置斜杠命令表和各命令的操作步骤。结尾介绍 VS Code 扩展命令的按键绑定方法、扩展命令表（如 `chatgpt.newChat`、`chatgpt.openSidebar`）及扩展内斜杠命令（如 `/cloud`、`/local`、`/reasoning`、`/status`）。

**保留理由**：把 Codex CLI 的全部命令与全局 flag（含成熟度、冲突与安全组合）、交互快捷键、内置斜杠命令操作说明，以及 VS Code 扩展命令 ID、默认键位和扩展内斜杠命令集中在一页，可作为跨终端与 IDE 界面的命令速查依据。
