---
title: "我们如何用 Codex 在 28 天内构建 Sora for Android"
linkTitle: "用 Codex 28 天做 Sora Android"
date: 2025-12-12
originalTitle: "How we used Codex to build Sora for Android in 28 days"
sourceUrl: "https://openai.com/index/shipping-sora-for-android-with-codex/"
author: "Patrick Hum, RJ Marsan"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 多智能体, 协作流程]
products: [codex]
dateNote: "date 取页面显示的日期 December 12, 2025。"
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本，链接里的「⁠(opens in a new window)」删去；保留文末的作者与致谢等小节。原文开头标注：截至 2026-04-26，Sora 产品已不再提供（第 8 行）；正文中的 AGENTS.md 代码块按原样保存，内含页面行号。待翻译。

**内容摘要**：OpenAI 团队使用 Codex，在 2025 年 10 月 8 日至 11 月 5 日的 28 天内将 Sora 的 Android 生产应用从原型做到全球发布，消耗约 50 亿 token，使用的是早期版本的 GPT‑5.1‑Codex 模型。团队由四名工程师组成，先在 18 天内向员工发布内部构建，再在 10 天后公开发布；应用崩溃率（crash-free rate）为 99.9%，团队估计约 85% 的代码由 Codex 编写。Sora Android 应用发布当天登上 Play Store 第 1 名，Android 用户在前 24 小时生成了超过 100 万个视频。文章把 Codex 当作新入职的高级工程师来使用，强调通过大量 AGENTS.md 文件传递上下文、由人做架构和关键取舍、先与 Codex 规划再分步编码，并在项目高峰期并行运行多个 Codex 会话。团队发现开发瓶颈从写代码转向做决策、给反馈和集成变更，并总结 AI 辅助开发并未降低对严谨性的要求。

**保留理由**：提供用 Codex 构建生产级 Android 应用的完整案例与量化数据（28 天、约 50 亿 token、约 85% 代码由 Codex 编写），并总结 AGENTS.md、先规划后编码、并行会话等具体协作方式及人类工程师的角色。
