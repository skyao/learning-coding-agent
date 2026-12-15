---
title: "Gemini 4 Carbon 与 /swarm"
linkTitle: "Carbon 与 /swarm"
date: 2026-11-10
originalTitle: "Gemini 4 Carbon and /swarm"
sourceUrl: "https://antigravity.google/blog/gemini-4-carbon-in-google-antigravity/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [模型, 多智能体, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 内推出 Gemini 4 Carbon，并预览 /swarm 多智能体编排。 /swarm 将 prompt 交给协调者、在隔离 git worktree 中并行工作的专门 worker 和对抗性 verifier，所有 agent 在共享的只追加消息板上协作，空闲时零 token 等待。Swarm UI 提供 Board feed、Members roster 和可交互的 Graph 时间线，/swarm board 或 CLI 中的 Alt+S 可打开全屏终端板。agent 可绑定不同模型；Gemini 4 Carbon 在 CursorBench 4.0 与 Perplexity 的 WANDR 排名第 1，Argon 仍适合大多数高级工程任务。Google 内部五周 dogfooding 中工程师用 swarms 处理跨包迁移、跨子系统根因调查和架构重设计；Google AI Ultra 订阅者可在 App、CLI 及 IDE 扩展中使用 Carbon，/swarm 在 App 与 CLI 预览推出。

**保留理由**：介绍 /swarm 的协调者-并行 worker-verifier、共享消息板与 worktree 隔离机制，以及 Carbon 的基准排名和内部用例。

---

Gemini 4 Carbon 与 /swarm

今天，我们在 Google Antigravity 中推出 [Gemini 4 Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)，并同时推出 [`/swarm`](https://antigravity.google/docs/swarm)（预览版），将我们最强的模型——面向长周期软件工程、知识工作、科学发现和网络安全——与原生多智能体团队编排配对。

## 用 `/swarm` 让 Gemini 4 Carbon 协同工作

与单个智能体协作对于范围明确的任务效果很好，但当一项变更跨越数十个文件和测试套件时就会失效。动态子智能体将其演进为一个主智能体派生出隔离的辅助智能体：在委托一次性任务方面很强大，但仍然受限于单个协调者上下文审查、综合和路由每一步。借助 `/swarm`，使用 Antigravity 变成了编排一个由专门智能体组成的协调系统，它们并行地规划、构建和验证。

`/swarm` 不使用上下文会退化的脆弱层级链路，而是把你的提示词传给一组智能体：一个协调者会在隔离的 git worktree 中启动专门的并行 worker，使编辑永不冲突；以及专门用于运行测试和质疑 diff 的对抗性验证者（verifier）。每个智能体都直接在共享的、只追加的消息板上协作，空闲时以零 token 成本停泊，在智能体需要输入时立即激活。

在编辑器中输入 /swarm，协调者启动并行 worker 和验证者，并向共享消息板发帖。

为了让多智能体执行保持透明，而不是一个不透明的黑盒，`/swarm` 在 Antigravity 的侧边窗格中随附内置的 Swarm UI（以及通过 [`/swarm board`](https://antigravity.google/docs/swarm#live-board) 或 CLI 中的 `Alt`+`S` 打开的实时全屏终端板）：

- **实时面板、成员名单与图谱回放：** 在 Board feed 实时观看你的智能体团队辩论权衡取舍，在 Members 名单中检查实时工具活动，或跳入任何智能体的轨迹来引导它，并拖动交互式 Graph 时间线查看团队如何从初始简报收敛到经过验证的代码。

在 Swarm 侧边窗格中点击浏览 Board feed、Members 名单和交互式 Graph 时间线。

- **使用 Gemini 4 Carbon 的规模合适的多模型团队：** 由于 swarm 中的智能体可以绑定到不同的模型，你可以将模型智能与每个角色匹配。虽然 Gemini 4 Argon 仍然是大多数高级工程和知识工作任务的理想选择，但 Carbon 专为深入探索、深度推理和使用更多 token 运行扩展验证循环而构建（在 [CursorBench 4.0](https://cursor.com/cursorbench) 和 [Perplexity 的 WANDR](https://www.perplexity.ai/hub/blog/wandr-benchmark-evaluating-research-agents-that-must-search-wide-and-deep) 上排名第 1）。这使得 Carbon 非常适合高杠杆的协调者、架构、网络安全审计和对抗性验证角色，而更轻量、更快的模型处理并行文件编辑和常规实现任务。

从 Members 名单将某个智能体绑定到 Gemini 4 Carbon，旁边是运行在 Gemini 4 Argon 上的 worker。

在 Google 内部，五周对 `/swarm` 的内部试用（dogfooding）中，Google 工程师运行 swarm 来处理棘手的多包迁移、跨子系统根因调查和复杂架构重设计。（友情提示：即使有零 token 的空闲等待和动态模型热切换，并行多智能体系统消耗配额的速度也比标准聊天快得多。）

## 开始使用

当你的雄心超出单次对话时，结合 Gemini 4 Carbon 的 `/swarm` 会把整个多智能体团队放到你的键盘前。从今天起，[Google AI Ultra 订阅者](https://one.google.com/about/google-ai-plans/)可以在 Antigravity App、Antigravity CLI 和 [Antigravity IDE 扩展](https://antigravity.google/docs/ide/extensions)中使用 Gemini 4 Carbon 构建，`/swarm` 今天开始在 Antigravity App 和 CLI 中推出预览版。企业可以在 [Gemini for business](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools-overview) 中访问 Gemini 4 Carbon；科学家和研究人员可以[申请](https://forms.gle/WvmBbPvRbpKG1BPn9)机会，通过 Antigravity 的最高用量层级免费使用 Argon 和 Carbon 6 个月。
