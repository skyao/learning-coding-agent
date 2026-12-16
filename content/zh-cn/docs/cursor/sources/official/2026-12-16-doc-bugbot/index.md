---
title: "Bugbot 代码审查"
linkTitle: "Bugbot"
date: 2026-12-16
originalTitle: "Bugbot"
sourceUrl: "https://docs.grok.com/build/agents-window/bugbot"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 扩展机制, 开放与价格, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Bugbot 审查 PR 并识别缺陷、安全问题和代码质量问题，默认在每次 PR 更新时自动审查，也可在 PR 评论 `cursor review` 或 `bugbot run` 手动触发（机器人账号或 GitHub App 发布的命令会被忽略），并会读取已有 PR 评论避免重复建议。超过默认审查大小限制（按改动行数和 diff 字符数计算）的 PR 会被跳过并提示拆分且不计审查用量，`.gitattributes` 中标记 `linguist-generated` 的文件不计入该限制，机器人账号开的 PR 审查数量按团队有默认上限。仓库可用 `.cursor/config/bugbot.yaml` 配置 triggers（drafts、frequency 取 everyPush 或 oncePerPr）、review（effort 取 low/default/high/smart、smartPrompt、incremental）、prSummary（mode 取 disabled/description/comment、riskScore）和 autofix（mode 取 disabled/newBranch/existingBranch），文件从 PR 的 base 分支读取、超过 64 KB 会被忽略，优先级为 PR 作者个人覆盖高于配置文件、配置文件高于团队和组织设置。审查规则由 Team Rules、`.cursor/BUGBOT.md` 及其嵌套/链接文件、学习规则和手动规则合并，单条规则截断于 30,000 字符、合并上限 100,000 字符，评论 `bugbot run verbose=true` 或 `cursor review verbose=true` 可查看所用规则及截断/省略情况。GitHub 上检查名为 `Cursor Bugbot`，发现问题默认结论为 `neutral`，不产生 `skipped` 结论；Autofix 可关闭或推送到新分支/现有分支（Commit to Existing Branch 每个 PR 最多 3 次尝试），需有可用额度且启用存储，按 Cloud Agent 费率计费，`/bugbot/review` API 限每团队每分钟 30 次请求、dry-run 额外限每分钟 10 次且 dry-run 仍持久化发现并按正常审查计费；Bugbot 使用 usage-based billing，定价随 2026 年 5 月定价更新调整。

**保留理由**：记录 Bugbot 的触发与限制、YAML 配置文件及优先级、规则字符上限与检查状态、Autofix 模式与计费，以及 API 速率和版本门槛。
