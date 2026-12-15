---
title: "PR 路由与审批（PR Routing & Approval）"
linkTitle: "PR 路由与审批"
date: 2026-12-15
originalTitle: "PR routing & approval"
sourceUrl: "https://docs.grok.com/build/agents-window/approval-agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：PR Routing & Approval 根据代码所有权和提交历史把 PR 分派给评审者，并在满足条件时批准低风险改动；它不替代完整代码评审，而是综合风险评分、审批策略文件、AI 评审结果和配置做决定。在 GitHub 上仅当有证据（来自 PR 目标分支的 CODEOWNERS 条目或近期改动该文件的提交）时才请求评审者，CODEOWNERS 团队不展开成员，无符合者则不请求。启用 Bugbot Review Context 或 Security Review Context 时会等待相关检查至多约 8 分钟，超时则不批准，有需人工处理的发现也不会批准；Use Risk Score 与 Maximum Risk Threshold 控制风险分类与可批准阈值。策略文件按目录和祖先目录查找严格名为 `APPROVAL_POLICY.md` 的文件，就近优先且祖先策略仍适用，路由文件为 `.cursor/approval-policies/ROUTING.md`；策略冲突时遵循更具体或更严格者，若 PR 修改策略文件则使用目标分支版本，无法确定时要求人工评审。仅支持 GitHub 与 Origin，触发器含 PR opened、pushed/updated、commented 和 GitHub 专属 PR stacked；Fail Check When Not Approved 默认关闭，开启后检查默认 30 分钟截止；Team 计划成员均可编辑，Enterprise 仅管理员可编辑。

**保留理由**：记录审批代理的评审者证据门槛、AI 评审等待 8 分钟超时、策略文件发现与优先级规则、检查超时和套餐权限差异。

---
