---
title: "Codex 文档：配置示例"
linkTitle: "配置示例"
date: 2026-12-15
originalTitle: "Sample Configuration"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-sample"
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

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：本页给出一份可作为起点的示例 config.toml，涵盖 Codex 从 config.toml 读取的大部分配置键，并附默认行为、推荐取值与简短注释。示例包含核心模型选择、推理与详细度、指令覆盖、通知、审批与沙箱、认证登录、项目文档与历史、多智能体、技能、shell 环境策略、沙箱网络设置、TUI、特性开关、记忆、hooks、MCP 服务器、模型提供方、应用与连接器、配置 Profile、项目信任级别、OpenTelemetry 和 Windows 沙箱。页面提示示例选用 GPT-6.1 Sol，需要登录账号或工作区有访问权限，否则应换成可用的模型；使用时可只把需要的键复制到 ~/.codex/config.toml 或项目级 .codex/config.toml 再调整。

**保留理由**：以带注释的完整示例展示 config.toml 各键的默认值与推荐写法，可作为配置实践和核对键默认值的参考。
