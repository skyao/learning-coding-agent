---
title: "OpenAI Codex 评测 2026：日常使用后的更新"
linkTitle: "Codex 一年后回访评测"
date: 2026-03-02
originalTitle: "OpenAI Codex Review 2026 — Updated from Daily Use"
sourceUrl: "https://zackproser.com/blog/openai-codex-review-2026"
author: "Zachary Proser"
publisher: "zackproser.com（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [实测评测, 运行环境, 协作流程]
products: [codex]
dateNote: "页面不显示日期；date 取页面内嵌数据的 date 字段。"
---

{{< source-info >}}

**收录说明**：Zachary Proser 的个人博客，是他 2025 年评测（另收为「OpenAI Codex 评测：2025 年值得用吗？」）的回访；页内有语音输入工具的推广。直接下载网页，用 extract.py 抽取；删去目录、文末语音工具推广、相关阅读、作者简介与评论区。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者称已把 Codex 用作个人和 WorkOS 工作的核心工具：每天早上先排入 4-5 个维护类任务，估计成功率从约 40-60% 升到 85-90%，难的架构工作再用 Cursor 或 Claude Code。他列出的改进有：错误信息清楚了、可以向已有分支推送后续提交并多轮对话、代码更贴合项目上下文，以及提交任务后给出 2-4 种实现供选择的预览迭代。仍不满意的是不能自选模型。沙箱网络访问已可配置为仅包管理器、完全联网、指定域名、完全断网四档。

**保留理由**：同一作者一年后的对照，给出日常使用者对成功率、多轮分支更新和沙箱网络配置变化的一手描述。

---

![2026 年的 Codex——在近一年的日常使用后显著改进](images/img-01-eec51f.webp)

将近一年后，承诺真的在兑现了

## 目录

- [真正的考验：日常生产使用](#the-real-test-daily-production-use)
  - [WorkOS：同时管理多个项目](#workos-managing-multiple-projects-simultaneously)
  - [个人项目：在成熟的代码库上开发功能](#personal-projects-feature-development-on-established-codebases)
- [实际改进了什么](#whats-actually-improved)
  - [错误处理与稳定性](#error-handling-and-stability)
  - [多轮对话与分支更新](#multi-turn-conversations-and-branch-updates)
  - [代码质量与上下文感知](#code-quality-and-contextual-awareness)
  - [预览迭代系统](#the-preview-iteration-system)
- [仍然让我不满的地方](#what-still-frustrates-me)
  - [模型选择不透明](#model-selection-opacity)
  - [网络连通性——大幅改善](#network-connectivity--much-improved)
- [元改进：Codex 用 Codex 的使用数据训练自己](#the-meta-improvement-codex-training-on-codex-usage)
- [它真的改变了我的工作流吗？](#has-it-actually-changed-my-workflow)
- [结论](#bottom-line)
- [用你的声音加速 Codex（以及所有其他编码 agent）](#speed-up-codex-and-every-other-coding-agent-with-your-voice)
- [相关阅读](#related-reading)

## 真正的考验：日常生产使用

当我在 2025 年 5 月写下[最初的评测](https://zackproser.com/blog/openai-codex-review)时，Codex 让人觉得有前途，但边缘还很粗糙。它能可靠处理的任务种类有限，错误处理很差，多轮对话经常跑偏。

快进到 2026 年 3 月，我在个人生活和 WorkOS 工作中都把 Codex 当作开发工作流的核心部分。差别并不微妙——是天壤之别。

![Codex 工作区，显示聊天界面、代码 diff 和任务侧边栏](images/img-02-f54764.webp)

### WorkOS：同时管理多个项目

在 WorkOS，我在 Applied AI 团队，维护着几个部署在 Cloudflare 和 Vercel 上的全栈 JavaScript 应用。正是在这里，Codex 真正给我的工作流带来了变革。

我现在的晨间例行公事，是先把分散在我们各个代码库中的维护任务批量排好。在投入任何手动工作之前，我会排队 4-5 个 Codex 任务：

- 「修复用户引导流程校验中的 TypeScript 错误」
- 「更新 webhooks 端点以处理新的事件 schema」
- 「给管理后台的 React 组件加上更好的错误边界」
- 「把旧的认证中间件迁移到我们新的会话管理」

这些是那种成熟的代码库任务，以前会吃掉我上午 30-40% 的时间。现在 Codex 在我去拿咖啡的时候就把它们处理了。对于范围明确的维护工作，成功率从大约 40-60% 跃升到感觉有 85-90%。

然后我转向用 Cursor 或 Claude Code 做深度专注的工作，处理更难的架构问题。这种两层做法——Codex 干 SDLC 的杂活，专用编码工具处理复杂功能——彻底改变了我对待开发的方式。

### 个人项目：在成熟的代码库上开发功能

这才是 Codex 真正带来变革的地方。当你有一个成熟、具备既定模式、约定和架构的代码库时，Codex 擅长一致地扩展这些模式。

![给成熟的个人项目添加功能](images/img-03-a58654.webp)

对于我的作品集网站，我现在可以让 Codex：

- 「为访谈文章添加一个新的博客文章模板，带结构化元数据」
- 「创建一个与现有设计系统相匹配的阅读进度指示器组件」
- 「为博客索引页实现基于标签的筛选」

它理解现有的 Next.js 结构，遵循我的组件模式，尊重我已经在用的 Tailwind 类，甚至保持我偏好命名导出而非默认导出的习惯。

在你已经在写作的应用里试试 Wispr Flow。你可以免费开始，如果你订阅，我可能会获得佣金。[查看 Wispr Flow](https://ref.wisprflow.ai/zack-proser)

## 实际改进了什么

### 错误处理与稳定性

还记得我[最初评测](https://zackproser.com/blog/openai-codex-review)里那些神秘的失败吗？它们基本上消失了。现在任务失败时，Codex 会给出清晰的错误信息，而且常常建议修复办法：

![2026 年好得多的错误处理](images/img-04-a82614.webp)

稳定性的差别是最显著的改进。以前会静默失败或给出晦涩信息的任务，现在要么成功完成，要么带着可操作的反馈失败。

![Codex 多 agent 工作区，带项目导航和并发任务](images/img-05-0198fc.webp)

### 多轮对话与分支更新

迭代已有 PR 的工作流被彻底改造了。你现在可以：

- 可靠地向已有分支推送后续提交
- 就实现细节来回对话
- 请求具体的改动，而不必开新任务

![多轮对话现在顺畅而可靠](images/img-06-59453e.webp)

这让较大的重构变得容易管理得多。我最近用 Codex 在多个文件中迁移了一套复杂的认证系统，多轮细化的过程真的奏效了。

### 代码质量与上下文感知

生成的代码质量显著提升。Codex 现在会：

- 更一致地遵循现有的代码风格和模式
- 处理我没有明确提到的边界情况
- 在实现过程中建议性能优化
- 在跨文件时更好地保持 TypeScript 类型的一致性

![Codex skills 与自动化配置面板](images/img-07-7aba5c.webp)

### 预览迭代系统

最有趣的新功能之一是预览系统。当你提交一个任务时，Codex 现在会生成 2-4 种不同的实现方案，让你选择执行哪一种。

这真的很有用。对于最近的一个 API 端点，这些变体包括：

- 一个专注于速度的最小实现
- 一个带全面错误处理的更健壮版本
- 一个优先考虑向后兼容的方案
- 一个针对未来可扩展性优化的版本

感觉就像有多个资深开发者提出方案，然后你为具体的场景挑选最好的那一个。

如果 Granola 适合你的会议，我的链接给新用户头三个月免费。有人注册时我可能会获得佣金。[查看 Granola](https://go.granola.ai/zack-proser)

## 仍然让我不满的地方

### 模型选择不透明

你仍然不能选择由哪个模型来处理你的任务。Codex 在内部根据任务复杂度、仓库大小，可能还有我不知情的其他因素来做选择。

作为一个理解不同模型规模和能力之间取舍的人，这种控制权的缺失很烦人。有时我想把 GPT-5.2 用在复杂的架构决策上——那是他们最重的思考和推理模型——而有时我只是需要 Codex 生成一个简单的 CRUD 界面，用更小更快的模型就够了。

这个系统显然在做明智的决定——复杂任务得到更强的模型，简单任务得到更快的执行——但在我有特定要求时，我希望能有覆盖的选项。

### 网络连通性——大幅改善

这是我最初评测中的一大痛点，但 OpenAI 已基本解决了它。你现在可以用细粒度的控制来配置 Codex 沙箱的网络访问：

- **仅包管理器**——允许出站访问 npm、PyPI 和其他已知的软件仓库
- **完全联网**——为集成测试和 API 调用开放出站访问
- **指定域名**——把你项目需要的特定站点加入允许列表
- **无访问**——像以前一样完全沙箱化

这是巨大的改进。安装依赖、运行集成测试、在开发期间获取外部 API——现在都能做到，取决于你的安全偏好。

在你已经在写作的应用里试试 Wispr Flow。你可以免费开始，如果你订阅，我可能会获得佣金。[查看 Wispr Flow](https://ref.wisprflow.ai/zack-proser)

## 元改进：Codex 用 Codex 的使用数据训练自己

OpenAI 声称他们在用 Codex 本身来改进 Codex，现在证据无可否认。改进曲线陡峭而一致，这种程度暗示着系统化、自动化的精炼，而不只是定期的模型更新。

2025 年年中会可靠失败的那些任务，现在例行成功。更重要的是，失败模式已经从「神秘的崩溃」变成了「这种做法行不通，试试那个」。

## 它真的改变了我的工作流吗？

是的，改变很大。

**晨间例行公事：** 我现在大多数编码会话都以排队 3-5 个 Codex 任务开始，然后才投入任何手动工作。等我喝完咖啡、看完消息，通常已有 2-3 个完成的 PR 等着审阅。

**功能开发：** 对于成熟的代码库，我勾勒出架构，让 Codex 处理实现细节。这对遵循现有模式的 CRUD 操作、API 端点和 UI 组件尤其有效。

**维护任务：** 每个项目里都堆积着令人生畏的小修复和改进积压？Codex 现在处理其中的大部分。依赖更新、文档修复、测试覆盖率提升——都是发出去就不管的活。

**WorkOS 的影响：** 我们的功能交付速度有了可衡量的提升。不是因为 Codex 在取代开发者，而是因为它承担了以前要占去开发时间 30-40% 的实现杂活。

如果你想看我把这一切如何组合成一个完整的工作流——包括在一天开始时把风险较低的维护和 SDLC 任务交给 Codex，然后用 Cursor 或 Claude Code 这样的 IDE 做深度专注的工作——看看我的 DevSecCon 主题演讲：

## 结论

[我最初的评测](https://zackproser.com/blog/openai-codex-review)曾谨慎乐观，但最终对 Codex 能否胜任严肃的开发工作持怀疑态度。这种怀疑已被日常使用彻底推翻。

2026 年的 Codex 已成为生产就绪的基础设施，从根本上改变了我构建软件的方式。改进之大，让我无法想象回到没有 Codex 的工作流。

它已经跨过了从有趣的实验到不可或缺的工具的门槛。

如果你还在犹豫要不要试试 Codex，别再等了。今天存在的工具与一年前我评测的那个有着本质不同，而从发展轨迹看，未来还会有迅速改进。
