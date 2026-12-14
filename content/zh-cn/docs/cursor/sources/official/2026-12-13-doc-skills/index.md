---
title: "Agent Skills"
linkTitle: "Agent Skills"
date: 2026-12-13
originalTitle: "Agent skills"
sourceUrl: "https://docs.grok.com/build/agents-window/skills"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Agent Skills 是可移植、可版本控制的文件包，用来教 agent 完成领域任务，可附带脚本、模板与参考资料并按需加载以节省上下文。Grok Build 启动时从 skill 目录自动发现 skill，agent 自行判断相关性；也可在聊天里用 `/` 手动调用（只作用一条消息），或用 `Option+Enter` / `Alt+Enter` 变成整场会话生效的 Custom Mode。项目级读 `.agents/skills/` 与 `.cursor/skills/`，用户级读 `~/.agents/skills/` 与 `~/.cursor/skills/`，并兼容 `.claude/skills/`、`.codex/skills/`。每个 skill 是含 `SKILL.md` 的文件夹，frontmatter 必填 `name`（须与父文件夹同名）与 `description`，可选 `paths`、`disable-model-invocation` 等字段。

**保留理由**：说明 skill 的发现顺序、生效范围与渐进加载方式，以及「自动判断 vs 显式调用 vs 常驻模式」三种进入上下文的途径，是理解其扩展点与上下文成本的关键一页。
