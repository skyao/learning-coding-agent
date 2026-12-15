---
title: "Codex 文档：构建 skills"
linkTitle: "构建 Skills"
date: 2026-12-04
originalTitle: "Build skills"
sourceUrl: "https://learn.chatgpt.com/docs/build-skills"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增 Codex CLI 0.176.0 起初始 skill 列表默认省略 description 的说明（可设 omit_skill_descriptions = false），补充初始列表上下文预算（默认模型窗口 2% 或 8,000 字符，可用 skills.max_context_tokens 调至最多 10,000 tokens），另有 ChatGPT Work 改为 ChatGPT 等措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面补充独立的 skills 可在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中使用，打包在 plugins 中的 skills 还可在网页、桌面和移动端 ChatGPT 使用。Skills 采用渐进披露；从 Codex CLI 0.176.0 起，默认不在模型的初始技能列表中包含技能描述，而 0.175.0 的初始列表包含名称、位置和描述；如需恢复描述，可在 `~/.codex/config.toml` 的 `[features]` 下设置 `omit_skill_descriptions = false` 并重启 Codex。初始技能列表默认最多使用模型上下文窗口的 2%（上下文窗口未知时为 8,000 字符），可通过 `skills.max_context_tokens` 设置最高 10,000 token 的自定义上限；超限时先缩短描述，再省略部分技能并给出警告，该限制不适用于选中后读取的 `SKILL.md` 指令。其他既有内容仍包括显式与隐式激活、skill 目录结构、加载位置、创建与安装方式，以及 `agents/openai.yaml` 元数据和 `allow_implicit_invocation` 配置。

**保留理由**：补充了 Codex CLI 0.176.0 技能初始列表默认省略描述、恢复配置和上下文预算的官方变化说明。
