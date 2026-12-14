---
title: "解剖 OpenCode：开源编程智能体的完整架构分析"
linkTitle: "架构分析"
date: 2026-04-09
originalTitle: "Dissecting OpenCode: A Complete Architecture Analysis of an Open-Source AI Coding Agent"
sourceUrl: "https://zengineer.blog/blog/tech/opencode-architecture-deep-dive-en/"
altUrls: []
author: "LJ"
publisher: "zengineer.blog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 多智能体, 上下文工程]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；原文有中英两版，收英文版。删去文首语言切换与文末相关文章。分析针对 V1 时期的代码。

**内容摘要**：2026 年 4 月 9 日发布，基于逐层阅读 OpenCode 源码的架构分析。技术栈为 Bun 运行时、Turborepo、SolidJS、Vercel AI SDK v5、Drizzle + SQLite、Zod v4、Tauri v2；TUI 与 HTTP Server 运行在不同线程，经 RPC 通信、事件由 GlobalBus 转发。系统有 6 个内置智能体（build、plan、general、explore、compaction、title），差异来自权限规则集而非提示词，plan 直接不暴露写工具，智能体之间通过 task 工具递归委派，每层受各自规则集约束。工具层有 22 个以上内置工具，edit 工具按从严格到宽松 9 层匹配回退，工具按模型能力过滤（GPT 系用 apply_patch，其他用 edit 与 write）。核心循环是 `src/session/prompt.ts` 的 `SessionPrompt.loop()`，连续 3 次相同工具加相同输入触发 doom loop 警告，上下文过长由 compaction 智能体压缩历史；配置支持 7 层来源合并，bash 权限用 BashArity 细分（git 为 2，npm run 为 3）。

**保留理由**：逐层拆到具体文件、函数与常量（`SessionPrompt.loop()`、9 层 edit 回退、BashArity、7 层配置合并、64MB 缓存的 WAL），这类实现级细节官方文档与其他已收文章都没有。

---
