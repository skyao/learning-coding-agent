---
title: "AGENTS.md 项目规则（Terminal UI）"
linkTitle: "AGENTS.md"
date: 2026-12-15
originalTitle: "AGENTS.md"
sourceUrl: "https://docs.grok.com/build/features/project-rules"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：项目规则是 Grok 在每个会话中加载到上下文的 Markdown 文件，可在仓库根目录的 `AGENTS.md` 中放置编码约定、构建测试命令和架构说明。加载顺序为全局规则 `~/.grok/`，再从仓库根目录逐级向下到工作目录（非 git 仓库则仅工作目录），冲突时更深层文件优先；每个目录会读取 `AGENTS.md`、`Agents.md`、`AGENT.md`、`CLAUDE.md`、`Claude.md`、`CLAUDE.local.md` 以及 `.grok/rules/` 下所有 `*.md` 文件，被 `.gitignore` 忽略的文件跳过。`.claude/rules/` 和 `.cursor/rules/` 为兼容而读取，但只加载直接位于这些目录中的普通 `*.md` 文件，不加载 `.mdc` 文件，也不搜索嵌套子目录，且会剥离 frontmatter。嵌套 `AGENTS.md` 作用于其子树；单次运行可用 `--rules` 追加文本到系统提示或用 `--system-prompt-override` 完全替换系统提示，`grok inspect` 可列出找到的规则文件路径及近似 token 数。

**保留理由**：给出 AGENTS.md 及兼容规则文件的发现顺序、命名与 .mdc 限制、嵌套作用域、会话级参数和校验命令。

---
