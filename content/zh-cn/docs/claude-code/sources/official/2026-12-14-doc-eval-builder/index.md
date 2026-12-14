---
title: "文档：用 /eval-builder 测试和调优代码评审"
linkTitle: "文档：/eval-builder"
date: 2026-12-14
originalTitle: "Test and tune code review with /eval-builder"
sourceUrl: "https://code.claude.com/docs/en/eval-builder"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [协作流程, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期；2026-12-02 的文档索引（llms.txt）中还没有这一页。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 .md）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：`/eval-builder` 用仓库的 Git 历史构建代码评审的测试集：找出「引入了后来被修复的 bug」的旧 PR，让 `/code-review` 按合并时的状态重跑，看它能抓到哪些 bug；对漏掉的 bug 在根目录 `REVIEW.md` 加规则后再测。它也能测试 Claude Approvals 的自定义分类器：改分类器文件后重跑即可。测试集保存在 `.claude/code-review/eval/`，可提交给团队共用，再次运行会复用已保存的测试集。该命令处于公开 beta，需要 Claude 订阅（不支持 API key）、Claude Code v2.1.346 或更高、保持 telemetry 开启、包含 bug 修复或回滚的完整 Git 克隆，代码评审 eval 还要用 Opus 5 之外的模型来运行和评分；启用 HIPAA 的组织不可用。eval 计入用量。

**保留理由**：记录把代码评审本身纳入评测（用历史 bug 回放）、用 `REVIEW.md` 调优的闭环，以及 beta 的版本与环境条件。
