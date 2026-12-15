---
title: "用 Claude Code 交付 PR 后续工作的实用指南"
linkTitle: "PR 后续工作指南"
date: 2026-11-24
originalTitle: "A practical guide to shipping with Claude Code"
sourceUrl: "https://claude.dev/blog/the-work-after-you-open-a-pr/"
author: "Addy Osmani"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 功能更新]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文章介绍打开 pull request 后如何用 Claude Code 的 `/ship` 等命令接手后续工作。Claude Ship 由三个 agent 组成：已正式可用的 Code Review，以及 beta 的 PR Steward 和 Claude Approvals；`/code-review`、`/ship`、`/steward` 可在个人会话中手动运行。`/ship` 会提交待处理改动（不提交疑似密钥的文件及 `CLAUDE.md`、`REVIEW.md`、`.claude/`、`.github/` 等规则文件）、推送并创建 PR、执行代码评审，并最长监视 PR 七天以处理失败的检查、冲突和评审意见，对同一问题最多推送 3 次后上报。监视以用户身份在本机运行并消耗用户的套餐额度，需要登录 GitHub CLI，关闭笔记本即停止，作者提醒只在自己信任所有可合并到基础分支者的仓库上本地运行监视。文章还建议把重复出现的规则写入 `CLAUDE.md`、`REVIEW.md`、`.claude/skills/verify/SKILL.md` 和 `.claude/skills/steward/SKILL.md`，并给出团队先在 observe 模式下配置 `.claude/approvals.yml` 审批策略、再转为强制执行的步骤。

**保留理由**：提供 Claude Ship 发布后个人仓库如何配置 `/ship`、规则文件和审批策略的实操细节，包括本地监视限制、安全边界和 observe 模式过渡步骤。

---
