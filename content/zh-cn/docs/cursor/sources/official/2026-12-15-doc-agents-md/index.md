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
translation: 已翻译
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

AGENTS.md

本页介绍终端界面（Terminal UI）。关于 Agents Window，见 [Agents Window 中的规则](/build/agents-window/rules)。

项目规则是 Grok 在某个目录树的每个会话中加载到上下文的 Markdown 文件。把编码约定、构建和测试命令以及架构说明放进仓库根目录的 `AGENTS.md`，Grok 就会遵循它们，无需在每个会话中另行告知。

## 发现

Grok 按以下顺序加载规则，冲突时更深的文件优先：

1. `~/.grok/` 中的全局规则
2. 从仓库根目录逐级向下到工作目录的每个目录（在非 git 仓库中则仅工作目录）

在每个目录中，Grok 会读取 `AGENTS.md`、`Agents.md`、`AGENT.md`、`CLAUDE.md`、`Claude.md` 和 `CLAUDE.local.md` 中的任意一个，以及 `.grok/rules/` 目录中所有 `*.md` 文件。被 `.gitignore` 忽略的文件会被跳过，从而使 `CLAUDE.local.md` 这类个人覆盖文件不会进入共享上下文。

`.claude/rules/` 和 `.cursor/rules/` 为兼容而读取，但有一个值得了解的限制：Grok 只加载直接位于这些目录中的普通 `*.md` 文件，完全不加载 `.mdc` 文件。为 Grok Build 桌面应用编写的项目规则使用 `.mdc`，因此那套规则在这里不会产生任何规则。要带过来这些规则，请把它们以 `*.md` 复制到 `.grok/rules/`，或把内容移入 `AGENTS.md`。Grok 从这些目录加载的每条规则都会在每个会话中加载：`globs` 或 `alwaysApply` 之类的 frontmatter 会被剥离而不是应用，并且不会搜索嵌套的子目录。

嵌套的 `AGENTS.md` 作用于其子树，因此 monorepo 可以为每个包携带不同的约定：

```text
my-monorepo/
  AGENTS.md                # repo-wide rules
  packages/
    frontend/AGENTS.md     # "Use React. Prefer CSS modules."
    backend/AGENTS.md      # "Use Express. Follow REST conventions."
```

文件会完整加载，没有大小上限；简短、具体的指令比冗长的指令被更可靠地遵循。

## 会话规则

要在不编辑文件的情况下为单次运行添加规则，传入 `--rules`（Grok 会把文本追加到系统提示词末尾），或传入 `--system-prompt-override` 完全替换系统提示词：

```bash
grok --rules "Always use TypeScript. Prefer functional components."
```

## 验证

```bash
grok inspect
```

这会列出 Grok 找到的每个规则文件，及其路径和大约的 token 数。
