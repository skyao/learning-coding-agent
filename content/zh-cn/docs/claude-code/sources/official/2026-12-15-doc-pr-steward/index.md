---
title: "文档：PR Steward"
linkTitle: "PR Steward"
date: 2026-12-15
originalTitle: "PR Steward"
sourceUrl: "https://code.claude.com/docs/en/pr-steward"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：PR Steward 是团队开放 GitHub pull request 上的 agent，会向分支推送提交以处理评审反馈、尝试修复失败检查和解决合并冲突，让团队开完 PR 后即可继续下一项变更；它处于 public beta，面向 Team 和 Enterprise 计划，启用需 Claude 组织 Owner。它在云会话中工作，在 PR 上推送提交和回复评论而无需先询问；仓库设置为 On 时，它在 PR 打开、重新打开、草稿转为 ready，或对尚未启动过的开放 PR 首次有新推送时启动，并跳过草稿、来自 fork 的 PR 和没有写权限者打开的 PR。PR Steward 设计为不批准或合并 PR，审批要求应靠分支保护；在单个 PR 上停止需移除 claude-pr-steward-watching 标签或评论 @claude stop。它修复失败检查、合并冲突、评审意见、评审 bot 发现（Code Review 标为 Important 的发现，其他 bot 为 lint 发现和 bug）以及 Claude Approvals 检查中可由提交解决的问题；与以用户身份运行并计入个人用量的 auto-fix、/steward 不同，PR Steward 以 Claude GitHub App 身份行动并向组织计费，用量按 token 计入 usage credits，在 Owner 设置前没有自身支出上限。

**保留理由**：说明 PR Steward 的触发条件、修复范围、与 auto-fix 及 /steward 的区别、可用计划和计费方式。
