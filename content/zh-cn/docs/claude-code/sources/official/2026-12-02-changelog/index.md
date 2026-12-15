---
title: "Claude Code 更新日志（0.2.21–2.1.347）"
linkTitle: "更新日志（至 2.1.347）"
date: 2026-12-14
originalTitle: "Changelog"
sourceUrl: "https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md"
altUrls: ["https://code.claude.com/docs/en/changelog"]
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [功能更新]
products: [claude-code]
updatedAt: "2.1.347（2026-12-14）"
dateNote: "更新日志整篇作为一页，date 取最新条目 2.1.347 的 npm 发布日期。原文的版本标题不带日期，各版本日期可从 npm registry（@anthropic-ai/claude-code 的 time 字段）查到，459 个版本中有 8 个查不到。"
---

{{< source-info >}}

**收录说明**：直接下载仓库根目录 `CHANGELOG.md` 的原始文件（约 166 万字符，459 个版本），原文存为 original.md，只把开头的一级标题降为普通文本。文档站 changelog 页注明由这份文件生成，内容相同。按用户 2026-12-02 的决定，更新日志不逐版本收、不全文翻译（`translation` 记为「不需要」），以后有大特性的版本由分析一侧按需引用。

**内容摘要**：日志从 0.2.21 记到 2.1.347，每个版本一节，列新增功能和修复，不带日期。按 npm 发布日期，1.0.0（2025-05-22）与 Claude 4 同日发布，2.0.0（2025-09-29）推出原生 VS Code 扩展、`/rewind`，并把 Claude Code SDK 改名为 Claude Agent SDK，2.1.0 发布于 2026-01-07。hooks（1.0.38）、自定义 subagents（1.0.60）、plugins（2.0.12）、skills（2.0.20）、BashTool sandbox（2.0.24）、agent teams（2.1.32）、dynamic workflows（2.1.154）、Claude Mods（2.1.287）、Code Mode（2.1.323）这些扩展与多智能体机制，都在日志里记了首次出现的版本。2.1.339–2.1.347（12-07 至 12-14）还记录了 Remote Control、Code Mode 的 `/background` 与 `/fork`、托管的 `lockedEffortLevel`、`customHeadersHelper`、沙箱默认不读已保存的登录凭证、`/workflows` 恢复失败的工作流，以及 2.1.347 的 `/eval-builder`（beta）、防止误删家目录与系统目录的检查、MCP tasks 在 subagent/VS Code 中可用等。

**保留理由**：日志是 Claude Code 各项机制首次出现时间的一手依据，可以用来核对官方文章和媒体报道里的时间线。2026-12-15 更新覆盖了 original.md，版本范围扩到 2.1.347。
