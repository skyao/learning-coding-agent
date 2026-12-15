---
title: "Codex 文档：Fast 与 Ultrafast 模式"
linkTitle: "Fast 与 Ultrafast 模式"
date: 2026-12-15
originalTitle: "Fast and Ultrafast modes"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/speed"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 开放与价格]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：在 ChatGPT 和 Codex 中，Fast 与 Ultrafast 在同一模型上比 Standard 更快生成 token，但会消耗更多套餐额度或 credits。Fast 支持 GPT-6.3 Astra、Codex 中的 GPT-6.2 Sol 和 ChatGPT 中的 GPT-6.2 Sol Work，ChatGPT 登录时 Codex CLI 与 IDE 扩展也可用；Ultrafast 在 GPT-6.2 Astra 及支持的 Sol 版本上最高达到 Standard 的 4.5 倍，GPT-6 Astra 在 Codex 中最高 8 倍。Pro $200 只能用 Codex 的 GPT-6.2 Sol 开启 Ultrafast，Pro $500 两款模型均可用；Enterprise 和 Edu 需相应协议或套餐，且 Ultrafast 是默认关闭的独立权限。Codex CLI 用 `/fast` 或 `/ultrafast` 切换，API key 登录按 API token 费率计费；页面还记录 GPT-5.5 于 2026-10-14 从面向 ChatGPT 登录用户的 Codex 退役。

**保留理由**：官方对 Fast 与 Ultrafast 两种速度模式的适用模型、套餐与工作区权限、CLI 控制和计费边界的完整说明，是此前费率页面之外专门解释速度模式的资料。
