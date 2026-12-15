---
title: "推出 Claude Ship"
linkTitle: "Claude Ship 发布"
date: 2026-11-23
originalTitle: "Introducing Claude Ship"
sourceUrl: "https://claude.com/resources/articles/introducing-claude-ship"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [发布, 协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：Anthropic 宣布推出 Claude Ship（beta），目标是让 PR 打开后的评审、修复和审批也跟上写代码的速度。Claude Ship 由已正式可用的 Code Review 和两个 beta agent——PR Steward 与 Claude Approvals 组成：Code Review 多角度审查 PR 并验证发现，PR Steward 处理失败的 CI、合并冲突和评审反馈但不批准或合并，Claude Approvals 按团队写在仓库中的策略文件决定批准。开发者可在 Claude Code 中用 `/ship` 让 Claude 推送、建 PR、评审并跟进；管理员可按仓库启用，并为各仓库设置评审级别（Quick、Standard、Deep）和支出上限，建议先在 observe 模式运行审批策略。Claude Ship 面向 Claude Team 和 Enterprise 套餐的 GitHub 仓库，按 token 计费，不适用于启用零数据保留、HIPAA 配置或客户管理加密密钥的组织；符合条件的 Claude Enterprise 组织可在 2027 年 1 月 15 日前申领至少 10,000 美元的 Claude Ship 额度，领取后 30 天内使用。

**保留理由**：官方发布公告，给出 Claude Ship 的产品构成、适用套餐、计费方式、限制条件和额度申领的时间线。

---
