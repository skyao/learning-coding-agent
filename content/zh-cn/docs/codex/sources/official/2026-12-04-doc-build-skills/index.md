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
collectedAt: 2026-12-04
tags: [扩展机制, 上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Skill 把指令、资源和可选脚本打包，使 ChatGPT 与 Codex 能可靠地遵循某个工作流，基于开放的 agent skills 标准；plugins 负责通过共享的插件目录分发 skills 和 connectors。Skills 采用渐进披露：先加载名称和描述，决定使用时再读取完整 `SKILL.md`，Codex 的初始列表默认最多占模型上下文窗口的 2%（上下文窗口未知时为 8,000 字符），`skills.max_context_tokens` 上限 10,000 tokens。激活方式有显式调用（Codex 中用 `$` 或 `/skills`）和按 `description` 隐式匹配。Codex 从仓库 `.agents/skills`、用户 `$HOME/.agents/skills`、`/etc/codex/skills` 和内置 SYSTEM 位置读取 skills，可用 `$skill-creator`、`$skill-installer` 创建与安装，并用 `agents/openai.yaml` 配置元数据与 `allow_implicit_invocation`。

**保留理由**：官方对 skill 目录结构、加载位置、上下文预算和分发方式的完整说明，是扩展机制中 skills 的一手依据。
