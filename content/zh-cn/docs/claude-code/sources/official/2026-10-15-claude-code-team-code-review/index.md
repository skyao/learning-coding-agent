---
title: "Claude Code 团队如何进行代码评审"
linkTitle: "团队如何做代码评审"
date: 2026-10-15
originalTitle: "How the Claude Code team does code review"
sourceUrl: "https://claude.dev/blog/solving-code-review-at-anthropic/"
author: "Addy Osmani, Morgan Westlee Lunt, Qing Wang"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 多智能体, 安全]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本，图片下载到 images/。原文存为 original.md。

**内容摘要**：文章介绍 Claude Code 团队在 Claude 编写约 90% 代码的情况下如何做代码评审；从 6 月到 9 月，Claude Code 代码库合并的 PR 增加一倍多，而需回退的 PR 占比下降超过 40%。Anthropic 单仓库每日落地的改动从当年 5 月的约 2,500 次增至 9 月的 30,000 次以上；团队将评审前移到提交 PR 之前，并设置逐层自动化检查。每层依次为提交前验证、每个 PR 的 Claude AI 评审（先由多个 agent 找 bug，再由独立一组投票验证发现，并标记 Important、Nit 或 Pre-existing）、可阻塞合并的安全评审、必需的 CI 检查、按风险分档的人工批准（低风险无需、中风险一人、高风险两人，且只有受信任作者能走较轻的路径）、合并队列与特性开关灰度发布、快速检测与回滚。研究预览发布时，内部获得实质性评审意见的 PR 占比从 16% 升至 54%；团队还通过把事故转化为评估集、按评审意见的处理方式衡量噪声、限制评审轮次等方式让评审收敛。收敛改造后，一轮评审加修复即通过的 PR 从 65% 升至 78%，需五轮以上的从 8.9% 降至 1.5%，平均通过所需评审轮次从 2.08 降至 1.32。

**保留理由**：详细披露 Claude Code 团队的多层评审流程、风险分档规则和评审收敛改造前后的量化数据，并说明内部尚未实现的能力。

---
