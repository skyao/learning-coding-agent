---
title: "终端主题配置（Theming）"
linkTitle: "终端主题配置"
date: 2026-12-16
originalTitle: "Theming"
sourceUrl: "https://docs.grok.com/build/features/theming"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在终端 UI 中运行 `/theme`（别名 `/t`）可打开带实时预览的主题选择器，运行 `/theme <name>` 可直接切换，也可在 `~/.grok/config.toml` 的 `[ui]` 下设置 `theme`。内置主题包括默认的 GrokNight（`groknight`、`dark`）、GrokDay、TokyoNight、RosePineMoon 和 OscuraMidnight，其中后三种需要 truecolor 终端。不支持 truecolor 的终端会把主题量化到可用调色板，并在选择器中隐藏仅支持 truecolor 的条目。设置 `theme = "auto"`（别名 `"system"`）可跟随系统明暗外观并在数秒内生效；`/compact-mode` 可减小内边距并持久化选择，更细的外观设置位于 `~/.grok/pager.toml`。

**保留理由**：记录了主题切换命令、内置主题名单、truecolor 要求以及自动跟随系统外观的配置项和覆盖键。
