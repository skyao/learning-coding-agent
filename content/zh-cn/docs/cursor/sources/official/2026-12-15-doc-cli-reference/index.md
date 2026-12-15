---
title: "CLI 参考"
linkTitle: "CLI 参考"
date: 2026-12-15
originalTitle: "CLI reference"
sourceUrl: "https://docs.grok.com/build/cli/reference"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：无参数运行 `grok` 启动交互式 TUI，页面列出常用子命令与参数。子命令覆盖登录登出（含 `--device-auth`）、`grok inspect`、`models`、`mcp`、`plugin` 及 marketplace、`sessions`、`export`/`import`（从 Claude Code 导入会话）、`memory clear`、`worktree`、`dashboard`、`agent stdio`、`wrap`、`update`（含 `--legacy-stable` 回退旧版）、`version`、`completions`、`setup`。常用参数包括 `--cwd`、`-r`/`-c`/`-s`、`--fork-session`、`-w`/`--ref`、`-m`/`--effort`、`--always-approve`（别名 `--yolo`）、`--allow`/`--deny`、`--sandbox`、`--rules`、`--system-prompt-override`、`--tools`/`--disallowed-tools`、`--max-turns` 及若干功能开关。与 Claude Code 重叠的参数名（如 `--allowedTools`、`--dangerously-skip-permissions` 等）也作为别名接受。

**保留理由**：集中列出 Grok Build CLI 的子命令与常用标志，便于对照其他 CLI 产品的命令设计。

---
