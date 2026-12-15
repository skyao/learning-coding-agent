---
title: "Codex 文档：记忆"
linkTitle: "记忆"
date: 2026-12-04
originalTitle: "Memories"
sourceUrl: "https://learn.chatgpt.com/docs/customization/memories"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：Web 端记忆说明由 ChatGPT Work 改述为「On the web, ChatGPT uses」；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Memories 让 ChatGPT 和 Codex 把早期工作中的有用上下文带入后续工作；ChatGPT 网页版使用 ChatGPT memory，本地 Codex 客户端则使用独立的本地记忆存储与控制。本地 Codex 记忆默认关闭，可在桌面应用 Settings > Personalization 中开启，或在 `config.toml` 中设置 `[features] memories = true`。启用后 Codex 会跳过活跃或短暂的会话，对生成的记忆字段做密钥脱敏，并在后台更新，记忆文件存放在 Codex home 下的 `memories_v2/`（已有 `memories/` 时仍沿用旧目录）。可用 `/memories` 控制单个聊天，并通过 `memories.generate_memories`、`memories.use_memories` 等设置项调整；页面建议必须遵守的团队规则仍放在 `AGENTS.md`。

**保留理由**：官方对本地记忆的生成时机、存储位置、控制开关与配置项的说明，是上下文工程中记忆机制的一手依据。
