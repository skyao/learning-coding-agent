---
title: "实测 Claude Code 2.1.340：accept edits 的 mv 确认与 lockedEffortLevel"
linkTitle: "实测 2.1.340 的 mv 变更"
date: 2026-12-09
originalTitle: "Claude Code v2.1.340 の主要アップデート - accept edits モードの mv 確認と lockedEffortLevel 追加"
sourceUrl: "https://dev.classmethod.jp/articles/20261209-cc-updates-v2-1-340/"
author: "石川覚"
publisher: "Classmethod（DevelopersIO）"
language: ja
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [安全, 功能更新]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished（2026-12-09 UTC）。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去头图、标签列表和作者信息行，一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文章解读 Claude Code v2.1.340（2026-12-08 发布），该版本共 75 项变更：新增 8 项、修复 44 项、改进 9 项、变更 14 项。作者在 headless 的 `claude -p` 下用 accept edits 模式做了三组对照：不带许可规则时 `mv` 被拒绝并记入 `permission_denials`，加上 `--allowedTools "Bash(mv *)"` 后 `mv` 执行成功，同样条件下 `cp` 不需规则即可执行。作者指出，写作时（2026-12-09）官方权限模式文档仍把 `mv` 列为 accept edits 自动批准的命令。文章还列出同版本的其它破坏性变更：auto 模式在安全检查命中时即使有 `mcp__playwright__*` 之类的许可也会拦截 MCP 浏览器操作，frontmatter 超过 64 KB 的 skill、command、agent 不再加载，Self-hosted runner 改用 `managed-settings.json` 中的云提供商与登录命令，Gateway 则对 Claude Desktop 将于 12 月 17 日停止接受的设置发出启动警告。

**保留理由**：提供 accept edits 模式下 `mv` 行为的 headless 一手实测（含 `permission_denials` 输出与 `cp` 对照），并记录官方文档当时仍称 `mv` 自动批准这一不一致。
