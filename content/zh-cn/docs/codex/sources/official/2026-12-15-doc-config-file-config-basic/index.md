---
title: "Codex 文档：配置基础"
linkTitle: "配置基础"
date: 2026-12-15
originalTitle: "Config basics"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-basic"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 模型, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：本页说明 Codex 配置文件的读取位置与优先级：个人默认值在 ~/.codex/config.toml，项目可用 .codex/config.toml 覆盖，且出于安全只信任项目时才加载项目 .codex/ 层。配置优先级从高到低依次为 CLI 参数与 --config、项目配置、Profile 文件、用户配置、云托管 config.toml 默认值、系统配置（Unix 上为 /etc/codex/config.toml）和内置默认值；受管机器还可用 requirements.toml 强制约束。页面列出常用配置项，包括默认模型、审批策略、沙箱级别、命名权限配置文件、Windows 沙箱、网页搜索模式（cached/indexed/live/disabled）、推理强度、TUI 键位、命令环境变量和日志目录。最后介绍 [features] 特性开关表及在配置或 CLI 中启用、禁用功能的方法。

**保留理由**：提供 Codex 配置文件位置、配置优先级等基础规则，以及常用配置项和特性开关的默认值，是理解后续配置页和实际修改配置的入口。
