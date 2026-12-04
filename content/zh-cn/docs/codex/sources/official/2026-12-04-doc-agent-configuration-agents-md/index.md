---
title: "Codex 文档：用 AGENTS.md 自定义指令"
linkTitle: "AGENTS.md 指令"
date: 2026-12-04
originalTitle: "Custom instructions with AGENTS.md"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/agents-md"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Codex 在开始工作前读取 `AGENTS.md`，把全局指导与项目级覆盖分层叠加。发现顺序为：先读 Codex home（默认 `~/.codex`）下的 `AGENTS.override.md` 或 `AGENTS.md`，再从项目根目录逐级走到当前工作目录，每层依次检查 `AGENTS.override.md`、`AGENTS.md` 和回退文件名，最后从根向下拼接，离当前目录越近的内容越靠后、优先级越高。合并内容达到 `project_doc_max_bytes`（默认 32 KiB）后停止添加。页面还介绍通过 `project_doc_fallback_filenames` 自定义回退文件名、在 `AGENTS.md` 中加入 `## Code Review Rules` 供 GitHub 代码评审使用，以及核对加载情况和排查问题的方法。

**保留理由**：AGENTS.md 发现与合并规则的官方一手说明，可作为上下文工程中项目指令机制的依据。
