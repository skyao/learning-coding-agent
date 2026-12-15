---
title: "Claude Code 现已支持 artifacts"
linkTitle: "支持 artifacts"
date: 2026-06-18
originalTitle: "Claude Code now supports artifacts"
sourceUrl: "https://claude.com/resources/articles/artifacts-in-claude-code"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”。页面中的 YouTube 嵌入未出现在抽取结果里，已从 HTML 找出并按所在位置补为视频链接占位行。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：Claude Code 开始支持 artifacts，可将会话中的工作进度转成实时、可分享的交互式网页，例如 PR 讲解、系统说明、仪表盘和发布清单，并随会话推进自动更新。Artifact 基于会话完整上下文（代码库、连接器和对话）构建，发布更新时同一链接原地刷新并保留版本历史，还有画廊用于浏览和管理。每个 artifact 默认仅作者可见，可从页面分享给团队或组织，但只有经过认证的组织成员可查看，不能设为公开；管理员可通过组织级开关、基于角色的范围、保留策略和合规 API 管理访问。该功能以 beta 提供给 Claude Team 和 Enterprise 组织，在 Claude Code CLI 和桌面应用中使用，生成的页面可在任意浏览器查看。

**保留理由**：介绍 artifacts 的功能形式、会话上下文来源、版本与分享机制，以及仅限组织内可见的权限和合规管理方式。

---

Claude Code 现已支持 artifacts（制品）

*将进行中的工作预览为实时、可交互的网页——基于完整会话上下文构建，并可与团队分享。*

从今天起，Claude Code 可以把工作进度捕获为[制品（artifact）](https://claude.com/features/artifacts)，将 Claude Code 的工作转化为实时、可分享的可视化页面——包括 PR 讲解（PR walkthroughs）、系统说明、仪表盘和发布清单——并会随着会话推进自动更新。

[Claude Code](https://claude.com/product/claude-code) 会话的范围可以从调查故障到重构服务，再到分析数月的数据。制品会把工作转化为任何人都能打开和探索的网页，比如拉取请求（pull request）讲解、可筛选和排序的仪表盘，甚至是一份随着工作完成自动填写的发布清单。制品让协作处理共同工作更容易，因此团队可以把更多时间花在构建上，花更少时间汇报状态更新。

[视频：Claude Code artifacts 演示](https://www.youtube.com/watch?v=m7TJqx8CYG8)

## **基于会话上下文构建**

Claude Code 使用你会话的完整上下文来构建制品，包括你的代码库、连接器（connectors）以及对话本身。单个故障页面可以汇集代码中失败的测试及其背后的函数、已连接监控工具中的错误峰值，以及你刚刚运行的会话中的根因推理。借助制品，你不需要接通数据源或搭建基础设施。你只需要请求一个页面，Claude Code 就会基于已有内容构建它。

## **原地更新的实时页面**

当 Claude Code 更新制品时，已打开的页面会原地刷新，队友会在发布的那一刻看到更新。每次发布都会在同一个链接上生成新版本，并带有版本历史，因此你可以随时恢复；画廊（gallery）让你可以浏览和管理你创建的所有制品。

根据我们的内部测试，最常见的用例之一是调试。这些场景通常类似这样：一位工程师在站会前启动故障调查。Claude Code 梳理日志并发布一个制品：时间线、可疑提交和错误率图表。她从页面标题栏把链接分享给团队。到站会开始时，随着调查推进，Claude 已经重新发布了两次，纳入最新信息。借助制品，团队成员和利益相关者不必再「给我们讲讲智能体发现了什么」，因为他们都在以相同的上下文查看同一个视图。

## **对组织私有**

每个制品默认对其作者私有。准备好后，你可以直接从页面与队友和组织分享。制品仅可由你组织中经过认证的成员查看，不能设为公开。管理员通过组织级开关和基于角色的范围限制（role-based scoping）管理访问权限，设置保留策略，并通过[合规 API（compliance API）](https://claude.com/resources/articles/compliance-api-cowork-and-claude-code)获得组织范围的可见性。

## **开始使用**

向你的会话请求一个制品——或者直接请求一些可视化内容，下面是按角色列出的一些想法：

- **法务 / 开源**：对每个依赖项进行许可证审计，直接从仓库中标记 copyleft。*「构建一个制品，列出每个第三方依赖及其许可证，标记任何 copyleft 依赖。」*
- **隐私**：绘制数据流图，展示个人数据在代码中何处被收集、存储和记录。*「追踪我们在代码库中触碰个人数据的位置，生成一个用于隐私评审的制品。」*
- **安全**：将发现结果链接到确切的行，让修复方式清晰无歧义。*「为本次评审中的认证发现构建一个制品，每项都链接到对应代码。」*
- **FinOps / 平台财务**：从你的基础设施即代码（infrastructure-as-code）中映射云资源和成本驱动因素。*「把我们的 Terraform 云资源映射成制品，按服务分组，并标出主要成本驱动因素。」*
- **软件工程师**：评审者能够真正跟上的 PR 或缺陷讲解，提取自 diff 及其周围的代码。「制作一个讲解此 PR 的制品——diff、推理过程以及我测试过的内容。」
- **设计师与前端工程师**：一个界面的若干 UX 方向，每个都基于你真实的组件构建，这样你选中的方案可以直接交付。「给我一个包含此注册表单 5 个 UX 变体的制品，使用我们的组件库构建。」
- **资深工程师与架构师**：一个服务实际上如何组合在一起的地图，从真实的导入图（import graph）绘制，而不是白板上。「根据代码把支付服务的组合方式映射成一个制品。」
- **SRE 与值班人员**：一个随着你调查不断增长的故障页面，最终成为事后复盘文档。「把这个故障变成一个制品——时间线、可疑提交、来自我们监控的错误峰值——并在我处理过程中重新发布。」
- **工程经理**：一个展示实际交付内容的页面，基于已合并的 PR 构建。「根据本周我团队合并的 PR 构建一个制品，按项目分组。」

Claude Code 会构建页面并给你一个链接。在浏览器或桌面应用中打开它，从标题栏分享——更新会自动发布到同一个 URL。

## **可用性**

制品以测试版（beta）向 Claude Team 和 Enterprise 组织提供，可在 Claude Code CLI 和桌面应用中使用，生成的页面可在任意浏览器中查看。

***[立即开始使用](http://code.claude.com/docs/en/artifacts) Claude Code。***
