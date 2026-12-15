---
title: "Codex 文档：高级配置"
linkTitle: "高级配置"
date: 2026-12-15
originalTitle: "Advanced Configuration"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-advanced"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 安全, 扩展机制, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文保留了页面中的 <a id> 锚点及两个 <CodeSampleNote> 组件标签；notifications 部分存有各语言代码块。待翻译。

**内容摘要**：本页汇集 Codex 高级配置：先说明这些示例用于 Local computer access with Work Cloud 时的政策范围与限制，再介绍 Profile 文件（--profile 叠加 ~/.codex/profile-name.config.toml；0.134.0 起不再读取 config.toml 中的 [profiles.profile-name] 和顶层 profile 选择器）、CLI 一次性的 --config 覆盖、CODEX_HOME 下的配置与状态文件位置。还涵盖项目级 .codex/config.toml 及其中被忽略的键、hooks.json 或内联 [hooks]、项目根标记、自定义模型提供方（含 Amazon Bedrock、Google Cloud Vertex AI）、OSS 本地提供方、Azure 与数据驻留配置。之后说明审批策略与沙箱、shell_environment_policy、MCP、OpenTelemetry 日志与指标目录、反馈控制、通知脚本（notify）、历史记录、可点击引用、AGENTS.md 发现、Desktop 自定义文件处理程序和 TUI 选项。

**保留理由**：给出 Profile、项目配置限制、自定义模型提供方、遥测指标目录和通知脚本等多组高级配置细节及版本迁移说明，是基础配置页之外的深入参考。
