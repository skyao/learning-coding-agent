---
title: "Vim 编辑模式"
linkTitle: "Vim 编辑模式"
date: 2026-12-16
originalTitle: "Vim editor mode"
sourceUrl: "https://antigravity.google/docs/cli/vim-editor-mode/"
altUrls: ["https://antigravity.google/docs/cli/vim-editor-mode.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity CLI 的 Vim 编辑模式为提示词框、/diff 评论编辑器和 artifact 评审评论编辑器提供模态 Vim 键位，默认关闭。可在 /settings 面板或 ~/.gemini/antigravity-cli/settings.json 中把 editorMode 设为 vim，并用 vimInsertFirst 控制新提示是否以 INSERT 模式开始；该设置不同于选择外部编辑器的 editor 设置。页面列出模式切换、光标移动、单键编辑、操作符、文本对象、可视选择和计数前缀（上限 9999）的完整键位，并说明 Enter、Ctrl+S、Ctrl+Enter 和 ZZ 在不同模式下的提交行为。只有三条提交/换行动作可在 ~/.gemini/antigravity-cli/keybindings.json 中重映射，自定义状态栏可通过 JSON 负载中的 vim.mode 字段显示当前模式。

**保留理由**：提供 CLI 内嵌 Vim 模式的完整键位表、行为差异、配置键、不可重映射限制和状态栏集成方式。
