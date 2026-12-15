---
title: "Claude Code 团队如何看待验证"
linkTitle: "Claude Code 团队的验证"
date: 2026-11-16
originalTitle: "How the Claude Code team thinks about verification"
sourceUrl: "https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"
author: "Addy Osmani"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 协作流程]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本，图片下载到 images/。原文存为 original.md。

**内容摘要**：Claude Code 团队约 90% 的代码由 Claude 编写和评审，文章指出验证循环是让 agent 承担更多工作的基础，有了它可并行运行数十或数百个 Claude。内部测试中，在结构化文件生成任务上用独立评分器对照评分标准检查 Claude 的工作，相比标准提示循环任务成功率最高提升 10 分。文章推荐三类测试：端到端测试（最难被糊弄、有明确的完成标准和具体故障定位）、属性测试（用 fast-check、Hypothesis、proptest 等生成大量输入验证不变量）和差分测试（对同一输入比较新旧系统，适用于大规模迁移）。团队做法包括通过 verify skill 实际运行应用、检查三轮仍失败就交给人工、维护 39 项可靠性检查清单（Claude 读取 diff 后通常只检查 3 到 10 项）、单一评审者多轮评审且从基础分支读取 `REVIEW.md`、为提交闸门设置 off、observe、enforce 三种模式（会话中两次被拦后下一次放行）。文中还给出评审器评估方法（基于事故与回退案例、测试集与调参集分开）以及把漏检转化为规则的两种做法：至少重复出现在 2 个 PR 且可由 diff 识别的模式需经三个 agent 尝试反驳并由人批准，或让三个 bug 查找器重放已知事故相关 PR，至少两个找到才算可检测。

**保留理由**：系统整理了 Claude Code 团队内部验证流程、三类测试的选择、评审器评估方法和提交闸门等官方资料中少见的具体做法与数据。

---
