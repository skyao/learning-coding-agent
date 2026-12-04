---
title: "Codex 文档：长时间运行的工作"
linkTitle: "长时间运行"
date: 2026-12-04
originalTitle: "Long-running work"
sourceUrl: "https://learn.chatgpt.com/docs/long-running-work"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 多智能体]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：对多步骤任务，应给出明确结果、约束和完成标准，并把相关工作放在同一对话里。在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中输入 `/goal` 启动 Goal mode，目标文本既是首条提示也是完成标准；目标写法包含 Outcome、Constraints、Verification 三要素，并给出 JavaScript 迁移到 TypeScript 的示例。桌面应用的进度行可暂停、恢复、编辑或清除目标；启动目标不会扩大权限，仍受沙箱与审批策略约束。并行对话各有独立上下文，应避免两个对话改同一批文件，可用 worktrees 隔离，本地长时间任务可开启 **Prevent sleep while running**。

**保留理由**：Goal mode 的官方用法说明，提供长任务如何定义完成标准、控制与并行的做法，是其他篇没有的。
