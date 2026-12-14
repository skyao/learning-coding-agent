---
title: "长时运行 agent 研究预览扩大"
linkTitle: "长时 agent 预览"
date: 2026-02-12
originalTitle: "Expanding our long-running agents research preview"
sourceUrl: "https://cursor.com/blog/long-running-agents"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [多智能体, 运行环境]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：Cursor 宣布长时间运行 agent 的研究预览向所有 Ultra、Teams 和 Enterprise 用户开放，入口是 cursor.com/agents；这套 harness 来自此前从零构建浏览器的研究。文中给出预览期例子：构建与开源工具集成的聊天平台运行 36 小时，基于现有 Web 应用实现移动应用 30 小时，重构认证与 RBAC 系统 25 小时。做法上强调先提出计划并等待批准，以及用计划加多个 agent 互相检查来把任务做完；结果上称长时间运行 agent 产出的 PR 明显更大，合并率与其他 agent 相当。文末引用参与者证言，包括一个 52 小时、产出 15.1 万行代码 PR 的案例，并列出 Cursor 内部已合并的用途：视频渲染器迁移到 Rust、沙箱网络策略代理（上万行 PR）、Cursor CLI 的 sudo 支持。

**保留理由**：研究预览落地为产品的时间点证据，含三类任务的运行时长、合并率与 PR 规模的关系，以及内部生产用途清单。

---

扩大我们的长时间运行 agent 研究预览

Cursor 的长时间运行 agent 研究预览现已在 [cursor.com/agents](https://cursor.com/agents) 向所有 Ultra、Teams 和 Enterprise 用户开放。

长时间运行 agent 是我们研究 agent 在更有雄心的项目上自主工作的成果，包括我们上个月分享的[关于 Cursor 如何构建一个 Web 浏览器](https://cursor.com/blog/scaling-agents)的工作。

在那次实验中，我们看到前沿模型在长跨度任务上以可预测的方式失败。我们通过创建一个定制 harness 来应对这些限制，使 agent 能承担更难的工作并坚持到完成。

我们上周作为[研究预览](https://cursor.com/blog/self-driving-codebases)的一部分发布了这套 harness 的一个版本。结果显示，**长时间运行 agent 产出的 PR 明显更大，合并率与其他 agent 相当。**

![长时间运行 agent 产出的 PR 明显更大，合并率相当](images/img-01-6643df.png)![长时间运行 agent 产出的 PR 明显更大，合并率相当](images/img-02-02fd4f.png)

在与研究预览参与者的交流中，我们听说长时间运行 agent 成功完成了一系列此前 agent 无法企及的任务。研究预览中的几个示例运行包括：

- 构建一个与现有开源工具集成的全新聊天平台（运行时长：36 小时）
- 基于现有 Web 应用实现一个移动应用（运行时长：30 小时）
- 重构一个认证与 RBAC 系统（运行时长：25 小时）

### 让模型更有能力

成功完成困难任务需要前沿智能和合适的 harness。通过与每个前沿模型合作并为每个模型构建定制 harness，我们处于独特的位置，可以构建利用不同模型优势的最佳脚手架。我们发现有几条通用原则能帮助我们获得更好的表现。

**先规划再执行**

直接与模型迭代时，紧密的提示—响应循环能让你监控 agent，并在需要时把它引回正轨。当 agent 离开去自主处理更大的任务时，一个稍有偏差的假设到结束时可能变成完全错误的方案。

Cursor 中的长时间运行 agent 会提出计划并等待批准，而不是立即跳入执行，因为它们认识到前期对齐能减少后续跟进的需要。

**把任务做完**

前沿模型能写出很棒的代码，但常常忘记任务的大局、搞不清自己在做什么，或者停在部分完成。

长时间运行 agent 使用计划，并让多个不同的 agent 互相检查工作，以便在更大、更复杂的任务上坚持到底。

### 迄今为止的发现

研究预览的初期参与者用长时间运行 agent 实现大型功能、重构复杂系统、修复棘手 bug、全面改进性能，并创建高覆盖率测试。

> 我交付了两次架构大改。对于「我不知道这是否可能，但我很好奇想看看」这类工作，它是一个不可思议的工具。我可以并行运行五个，从创建 Mac 窗口管理器到把 CEF 塞进 Tauri，什么都做。

Theo Browne

CEO，T3 Chat

agent 通常运行超过一天，产出的 PR 只需最少的后续工作即可合并。用户可以走开、专注于其他工作、合上笔记本，回来时拿到可用的方案。

> 我原计划这个项目要花一整个季度才能完成。用 Cursor 长时间运行 agent，时间线压缩到了仅仅几天。而且我还能做两三个额外的项目。我可以启动一个 52 小时的任务，完全不用照看，回来时拿到一个 15.1 万行代码的大 PR。

Zack Jackson

Infra Architect，Rspack

与同步 agent 相比，长时间运行 agent 的方法更彻底，写出的代码更接近生产可用。

> 新 harness 的神奇之处在于让同一个模型做出生产级的东西。我在本地和用长时间运行 agent 分别测试了同一个修 bug 提示词，两者都用 Codex 5.3。本地 agent 修得相当快，但长时间运行的那个走得更远，去发现边界情况、修复类似问题，并创建高覆盖率测试。

Tejas Haveri

CTO，DevAccel-Labs

### 在 Cursor 内部使用长时间运行 agent

过去一个月，我们一直在内部测试长时间运行 agent 的极限。我们用它们做实验，看能把它们推到多远，也把它们用于 Cursor 自身的生产工作。以下是我们交给长时间运行 agent、此后已合并的几个任务。

**视频渲染器优化**

我们让一个 agent 优化一个性能正成为部署瓶颈的视频渲染器。它完成了向 Rust 的完整迁移并实现了自定义 kernel，完全从原始逻辑出发，复现出完全相同的视觉输出。

**沙箱代码的策略驱动网络访问**

我们需要由 JSON 驱动的网络策略控制，以及为沙箱进程提供的本地 HTTP 代理。代理需要在各种协议下都正确、一致地执行策略，并在失败时保持安全，不放过应被阻断的流量。长时间运行 agent 创建了一个一万行的 PR，我们用大型测试套件对它运行时问题极少。后续工作主要是我们最初的请求中没有指定的改动。

**Cursor CLI 中的 sudo 支持**

有些任务一旦碰到 sudo 就会让 CLI agent 崩溃，尤其是与系统管理或运维相关的任务。我们让一个长时间运行 agent 实现安全的 sudo 密码提示，这需要把多个子系统拼接起来，并对 Unix 的认证流程进行推理。它交付了一个可用的实现，Cursor CLI 现在正在使用。

### 迈向自驾驶代码库

Cursor 中的长时间运行 agent 是[迈向自驾驶代码库（self-driving codebases）](https://cursor.com/blog/self-driving-codebases)道路上的一个早期里程碑，在那条路上，agent 能以更少的人工干预处理更多工作。现在已可以把更大的任务委派出去，几小时或几天后回来拿到可用的方案。

我们正在改进长时间运行 agent 之间的协作，使它们能把更大的项目拆成并行工作流，以更少的人工干预承担更有雄心的项目。

我们也在开发新工具来处理如今产生的代码量。随着代码生成成本持续下降，我们将需要新的方法来把代码安全地部署到生产环境。

今天就到 [cursor.com/agents](https://cursor.com/agents) 试用长时间运行 agent。
