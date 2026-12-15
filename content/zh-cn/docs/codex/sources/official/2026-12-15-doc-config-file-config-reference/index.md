---
title: "Codex 文档：配置参考"
linkTitle: "配置参考"
date: 2026-12-15
originalTitle: "Configuration Reference"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-reference"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全, 模型]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文以 <ConfigTable> 组件源码形式保存两张配置键表（config.toml 与 requirements.toml），并保留若干 <a id> 锚点。待翻译。

**内容摘要**：本页是 Codex 配置文件的完整键位参考，先列出 Local computer access with Work Cloud 下的设置范围与兼容性限制、Agent Security 要求，以及策略优先级说明。主体分 config.toml 和 requirements.toml 两部分，以配置表列出各键的类型与说明：config.toml 涵盖模型、审批与沙箱、权限配置文件、MCP 服务器、多智能体角色、记忆、hooks、模型提供方、OTel、应用与连接器、Windows 沙箱等。config.toml 部分之后给出 JSON Schema 链接、VS Code/Cursor 的 #:schema 自动补全配置行，以及 experimental_instructions_file 更名为 model_instructions_file 的提示。requirements.toml 部分说明管理员强制配置的适用范围，并列出受管要求键。

**保留理由**：提供 config.toml 与 requirements.toml 全部配置键的类型和语义，可用于核对具体键名、默认值与受管限制。
