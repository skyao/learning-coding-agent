---
title: "计划命令（/plan）"
linkTitle: "计划命令（/plan）"
date: 2026-12-16
originalTitle: "Plan (/plan)"
sourceUrl: "https://antigravity.google/docs/plan/"
altUrls: ["https://antigravity.google/docs/plan.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/plan 命令适用于 Antigravity App、Antigravity CLI、多个 IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）和 Antigravity IDE，在直接进入代码执行前先做结构化规划、代码库探索和需求发现。工作流包括无副作用的探索、需求不明确时通过交互式提问和结构化选项澄清、生成 Implementation Plan artifact，以及由用户添加行内评论、调整任务或点击 Proceed 后开始实现，并在每个里程碑用测试验证。可在 /plan 后加具体任务，也可不带参数启动开放式发现会话，App 会检查当前活动文件和近期对话历史后提问，CLI 则在终端界面渲染结构化计划。文档还给出规划与推理命令对比表：/plan 侧重需求发现与可审查计划，/grill-me 用于苏格拉底式设计访谈，/swarm 用于并行看板协调，三者所有套餐可用；/boost 做多智能体深度推理，/teamwork 用于协作 agent 团队，二者需付费套餐。适用场景包括复杂重构、模糊需求、高风险改动和需要先对齐策略的协作。

**保留理由**：给出 /plan 的多阶段工作流、两种调用方式与适用场景，并用表格对比 /plan、/grill-me、/boost、/swarm、/teamwork 的侧重点、适用任务和套餐限制。
