---
title: "Cursor 更新日志合辑（2026-03 至 2026-05）"
linkTitle: "更新日志 2026-03–05"
date: 2026-05-13
originalTitle: "Cursor Changelog"
sourceUrl: "https://cursor.com/changelog"
altUrls: ["https://cursor.com/changelog/3-4", "https://cursor.com/changelog/05-13-26", "https://cursor.com/changelog/microsoft-teams", "https://cursor.com/changelog/05-11-26", "https://cursor.com/changelog/05-07-26", "https://cursor.com/changelog/05-06-26", "https://cursor.com/changelog/05-04-26", "https://cursor.com/changelog/05-01-26", "https://cursor.com/changelog/04-30-26", "https://cursor.com/changelog/sdk-release", "https://cursor.com/changelog/04-24-26", "https://cursor.com/changelog/04-15-26", "https://cursor.com/changelog/04-14-26", "https://cursor.com/changelog/3-1", "https://cursor.com/changelog/04-08-26", "https://cursor.com/changelog/3-0", "https://cursor.com/changelog/03-25-26", "https://cursor.com/changelog/composer-2", "https://cursor.com/changelog/03-11-26", "https://cursor.com/changelog/03-05-26"]
author: "Cursor"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新, 产品形态]
products: [cursor]
dateNote: "更新日志合辑，共 20 条，覆盖 2026-03-05 至 2026-05-13；date 取区间最后一条的日期（2026-05-13）。"
---

{{< source-info >}}

**收录说明**：收集 cursor.com/changelog 在 2026-03-05 至 2026-05-13 的 20 个条目页，按日期倒序合并为一篇：每个条目保留原标题、原文标注的版本号和正文，各条目地址记在 altUrls；原文存为 original.md。条目中的 Mux 演示视频以占位行保留。

**内容摘要**：合辑收录 2026-03-05 至 2026-05-13 的 20 条更新日志。3.0（2026-04-02）推出以 Agents Window 为核心的新界面和 Design Mode，3.1–3.4 陆续加入平铺布局、语音输入、`/multitask` 与异步子代理、worktrees、多根工作区、PR Review 与拆分 PR、上下文用量明细及全屏标签页、紧凑聊天、云端代理开发环境。同期发布 Automations（2026-03-05）、Composer 2（2026-03-19）、自托管 Cloud Agents（2026-03-25）、Canvases（2026-04-15）、CLI Debug Mode 与 `/btw`（2026-04-14）、Cursor SDK（2026-04-29）、Cursor Security Review（2026-04-30），以及 Bugbot 能力升级和 Microsoft Teams 集成（2026-05-11）。

**保留理由**：按日期覆盖 Cursor 3.0 到 3.4 的版本演进，汇总该区间界面、云端代理、CLI、SDK 和 Bugbot 等方向的功能发布。

---

## 2026-05-13（3.4）· 全屏标签页与紧凑聊天

本版本为 [智能体窗口（Agents Window）](https://cursor.com/docs/agent/agents-window) 带来了使用体验上的改进。

### 全屏标签页

全屏会最大化右侧面板，让你专注于单个标签页。

文件、变更、画布（canvases）、PR、浏览器和终端都可以展开以填满整个工作区。这会用浮动的提示词栏取代智能体聊天。

[视频：演示（Mux 播放 ID WqmKCTnMhK5pNy74YyZBGV00wahZjTZEO91l2reeTpkI）](https://stream.mux.com/WqmKCTnMhK5pNy74YyZBGV00wahZjTZEO91l2reeTpkI.m3u8)

点击面板标题栏中的展开/收起按钮、使用命令面板，或按下 `Cmd/Ctrl+Shift+M` 均可进入和退出全屏。

### 紧凑聊天回复

紧凑聊天以更紧凑的视图呈现你的智能体会话，让你能更快地阅读对话线程，同时不丢失重要上下文。

[视频：演示（Mux 播放 ID GG8qGJyndjv3Jj74JQ02MHBvFy02I4wg9mo1WnJiHvulo）](https://stream.mux.com/GG8qGJyndjv3Jj74JQ02MHBvFy02I4wg9mo1WnJiHvulo.m3u8)

自定义工具调用密度，以控制每个回复中显示多少智能体工具活动：

- 紧凑（Compact）：显示简洁的结果，仅包含最少的工具轨迹
- 均衡（Balanced）：包含重要的中间步骤
- 详细（Detailed）：提供近乎完整的逐步上下文

#### 改进（8）↓↑

- 通过添加更清晰的评审状态、更好的评审者/线程可见性以及更可预测的 PR 标签页操作，改进了 PR 标签页。
- 改进了长聊天的滚动使其更流畅，在提示词输入中加入了更好的撤销分组，并改善了流式输出时的行为。
- 为后台/恢复的任务添加了更清晰的状态文本。
- 添加了更清晰的环境/仓库选择，并在切换上下文时提供更好的持久化。
- 改进了 MCP 认证令牌生命周期处理。
- 移除了嘈杂的应用内终端通知，并改进了快捷键行为。
- 澄清了模型选择器中的模型命名和选择行为，并添加了更强的回退处理。
- 改进了搜索和导航，使其在大型工作区中更快、更可靠。

#### 缺陷修复（9）↓↑

- 修复了影响分支查找、标题栏状态和 diff 加载的 PR 标签页缺陷。
- 修复了后台任务可靠性问题，例如恢复失败、中断边界情况，以及恢复的子代理状态范围不正确。
- 修复了阻碍设置的云端智能体（cloud agents）缺陷、状态合并/持久化缺陷，以及多仓库标识问题。
- 修复了 MCP/OAuth 可靠性缺陷，例如瞬态 401/过期令牌情况和大令牌处理边界情况。
- 修复了斜杠菜单与审批回归相关的边界情况、提问流程问题以及粘贴分块处理问题。
- 修复了模态窗口中的键盘快捷键缺陷、vim/emacs 光标样式泄漏以及其他按键处理问题。
- 修复了钩子调用/路径长度问题以及与 Git 提示词相关的回归。
- 修复了模型路由不匹配、代理请求体规范化以及思考分块转发问题。
- 修复了 webhook 认证/主机名解析、GHES 安装持久化以及镜像仓库行为。

## 2026-05-13（3.4）· 云端智能体的开发环境

要把工程任务从头到尾完成，智能体需要一个类似你笔记本电脑上配置的开发环境：克隆好的仓库、已安装的依赖、内部工具链的凭据，以及构建系统的访问权限。

[视频：演示（Mux 播放 ID xdTgNoKyeBGVSnlRRcytvlv2ZOFoofJFmDBr01pW3jOQ）](https://stream.mux.com/xdTgNoKyeBGVSnlRRcytvlv2ZOFoofJFmDBr01pW3jOQ.m3u8)

本版本为团队引入了用于为智能体配置开发环境的新工具。Cursor 也可以使用这些工具为你设置和维护环境。两者结合，让团队更容易在你完全可控的开发环境中运行成批的并行智能体（parallelized agents），端到端地处理任务。

### 多仓库环境

云端智能体和自动化（automations）现在支持多仓库环境（multi-repo environments），这建立在我们于[多根工作区（multi-root workspaces）](https://cursor.com/changelog/04-24-26#multi-root-workspaces-in-agents-window)方面的工作之上。你可以为智能体配置一个包含其工作所需全部仓库的单一环境，并在多个会话间复用。

[视频：演示（Mux 播放 ID 5RdKy3yJP02IrgsvSqfNm4Zyi2r02LCUDpYUgY4ey5VLk）](https://stream.mux.com/5RdKy3yJP02IrgsvSqfNm4Zyi2r02LCUDpYUgY4ey5VLk.m3u8)

### 环境配置即代码

为了更轻松地更改、调试和审查环境定义，我们改进了基于 Dockerfile 的配置。

这包括对构建密钥（build secrets）的支持，让你可以轻松地直接从 Dockerfile 安全访问私有软件包仓库（package registries）。构建密钥的作用域限定在构建步骤，不会传入运行中智能体的环境。

![环境配置即代码](images/img-01-44ab5a.png)

我们还升级了层缓存（layer caching），这样当你更改 Dockerfile 时，只会重建镜像中发生更新的层。命中缓存的构建运行速度提升 70%。

### 改进的智能体主导环境设置

在 Cursor 配置你的环境时，它会向你提问、标出缺失的凭据，并验证你的环境是否设置正确。

![改进的智能体设置](images/img-02-4bc80e.png)

Cursor 会始终显示你的智能体运行的环境版本。如果你的环境配置失败，它会默认使用带有清晰警告标志的基础镜像，这样你的云端智能体可以继续运行，而不是立即失败。

### 环境治理与安全控制

现在每个开发环境都有自己的版本历史，用户可以查看和回滚。管理员还可以将回滚权限限制为仅管理员可用。审计日志会记录团队成员对环境采取的每一项操作，让安全团队能够全面了解谁更改了什么。

出口（Egress）和密钥（secrets）现在可以在开发环境级别设置作用域。为某个环境配置的密钥无法从任何其他环境访问。

[视频：演示（Mux 播放 ID kKiREtXuXw4znqql8QDItOf01abz56QLNfNL7svGXLXM）](https://stream.mux.com/kKiREtXuXw4znqql8QDItOf01abz56QLNfNL7svGXLXM.m3u8)

在我们的[公告](https://cursor.com/blog/cloud-agent-development-environments)和[文档](https://cursor.com/docs/cloud-agent/setup)中了解更多关于智能体开发环境的信息。

## 2026-05-11· 在 Microsoft Teams 中使用 Cursor

Cursor 现在可以在 Microsoft Teams 中使用。

在任何 Teams 频道中提及 @Cursor，即可将任务委派给[云端智能体](https://cursor.com/docs/cloud-agent)，或从 Cursor 拉取信息到 Teams。

[视频：演示（Mux 播放 ID TfyuhEPVOHhiRWgSJhsxVoEqW1Q5pLq01VeBShOx2S6s）](https://stream.mux.com/TfyuhEPVOHhiRWgSJhsxVoEqW1Q5pLq01VeBShOx2S6s.m3u8)

Cursor 会根据你的提示词和最近的智能体活动自动选择合适的仓库和模型。它会在实施解决方案并创建供团队评审的 PR 之前读取整个线程以获取上下文。

在 [Cursor 仪表盘](https://cursor.com/dashboard/integrations#integrations)中安装该集成即可开始使用。更多信息请参阅我们的[文档](https://cursor.com/docs/integrations/microsoft-teams)。

## 2026-05-11· Bugbot 投入级别

Teams 管理员和 Individual 套餐用户现在可以自定义 Bugbot 进行 PR 评审时使用的投入级别（effort level），共有三种配置：

- **默认（Default）：** Bugbot 继续使用与目前相同的投入级别。针对效率和速度进行了优化。
- **高（High）：** Bugbot 会花更多时间进行推理。评审成本更高、耗时更长，但可能会发现更多缺陷。
- **自定义（Custom）：** 用自然语言描述 Bugbot 何时应使用默认或高投入。Cursor 会根据你的说明动态设置投入级别。

客户必须使用按用量计费（usage-based billing）才能自定义 Bugbot 的投入级别。更多信息请参阅我们的[文档](https://cursor.com/docs/bugbot#effort-levels)，并前往你的 [Bugbot 仪表盘](https://cursor.com/dashboard/bugbot#effort-levels)开始使用。

[视频：演示（Mux 播放 ID BaK6x9qICE02O5ZmTspe00e6ekw95ttc00vEuuXutCUoyI）](https://stream.mux.com/BaK6x9qICE02O5ZmTspe00e6ekw95ttc00vEuuXutCUoyI.m3u8)

#### Bugbot 改进↓↑

- 在默认投入下，Bugbot 平均每次运行发现 0.7 个缺陷。这些缺陷中有超过 79% 在合并时被用户解决。
- 在高投入下，Bugbot 平均每次运行发现 0.95 个缺陷。

## 2026-05-07（3.3）· PR 评审、并行执行计划与拆分 PR

本版本引入了新的 PR 评审体验、通过并行智能体更快地执行计划，以及针对常见工作流的新快捷操作胶囊（quick-action pills）。

### PR 评审

Cursor 3 现已提供新的 PR 评审体验。在一个地方完成从创建 PR 到合并的全过程。

- 评审（Reviews）标签页现在显示行内评审线程和 PR 顶层评论。
- 提交（Commits）标签页为你提供 PR 提交历史的聚焦视图。
- 变更（Changes）标签页通过文件树和变更选择器（changes picker）让导航更大的 PR 更容易。

你可以看到评审者状态和待处理评审横幅等有用上下文，快捷操作胶囊让你能更快地采取下一步操作。

[视频：演示（Mux 播放 ID PqXuAw00n1VNzGAEacCR6xNGEclQRIJ9KeuiRZgCZXMg）](https://stream.mux.com/PqXuAw00n1VNzGAEacCR6xNGEclQRIJ9KeuiRZgCZXMg.m3u8)

### 从计划并行构建

Cursor 现在可以通过在多个任务间多任务处理来更快地执行计划，而不是逐一处理。

点击「并行构建」（Build in Parallel），让它识别计划中相互独立的部分，并使用异步子代理（async subagents）同时运行它们。Cursor 会在需要时保持依赖步骤的顺序。

[视频：演示（Mux 播放 ID 9ql1Yd2SqYscIq1YLrCiXfxvYbPttWyImozrKqSNmlY）](https://stream.mux.com/9ql1Yd2SqYscIq1YLrCiXfxvYbPttWyImozrKqSNmlY.m3u8)

### 将变更拆分为 PR

在 Cursor 中多任务处理时，你现在可以使用内置的快捷操作将变更拆分为 PR。

它会使用聊天上下文来识别逻辑切片（logical slices），默认创建独立的 PR（除非需要保持依赖关系），创建备份快照，并提出拆分计划供你批准。

[视频：演示（Mux 播放 ID gR933Bg3KIVFKu02tHOt00lcYzEvCN2LXuDsEKlTg7eVI）](https://stream.mux.com/gR933Bg3KIVFKu02tHOt00lcYzEvCN2LXuDsEKlTg7eVI.m3u8)

### 将技能固定为快捷操作

你现在可以将最常用的技能（skills）固定为快捷操作胶囊，以便更快访问。

[视频：演示（Mux 播放 ID YWKMAD33KVj01ASZQXeDvogLOSlvJ8xjzzNLyLjUria00）](https://stream.mux.com/YWKMAD33KVj01ASZQXeDvogLOSlvJ8xjzzNLyLjUria00.m3u8)

#### 改进（6）↓↑

- 添加了在设置中控制 Explore 子代理行为的能力：为 Explore 子代理选择特定运行模型，继承与父智能体相同的模型，或完全禁用 Explore 子代理。
- 添加了对子代理配置使用通用模型名称的支持（即设置 `model: opus`，让子代理始终使用最新的 Opus 模型）。
- `/multitask` 现在在编辑器中可用，可运行异步子代理来并行处理你的请求，而不是将它们加入队列。
- 改进了提示词输入的撤销分组，让撤销/重做在编辑过程中感觉更自然。
- 改进了长聊天处理，减少了跳变和其他意外行为。
- 让 MCP 连接行为更可预测，并在重新认证时显式清理过期令牌。

#### 缺陷修复（5）↓↑

- 修复了智能体窗口中的终端交互缺陷，包括编辑快捷键问题和审批/覆盖层边界情况。
- 修复了若干斜杠菜单和输入审批回归。
- 修复了 MCP 认证边界情况，包括瞬态 401 处理和过期凭据行为。
- 修复了多仓库环境选择和缓存问题。
- 修复了各种可能降低可靠性的云端智能体计时和水合（hydration）边界情况。

## 2026-05-06（3.3）· 上下文用量明细

你现在可以查看智能体的[上下文用量（context usage）](https://cursor.com/docs/agent/prompting#context-usage)明细。

使用这些统计数据来诊断上下文问题，并改进你在规则（rules）、技能、MCP 和子代理方面的设置。

[视频：演示（Mux 播放 ID jMEERy8pyoiiCtGZZWM8z2wD6vtunKyMZ02j3SHMb02ho）](https://stream.mux.com/jMEERy8pyoiiCtGZZWM8z2wD6vtunKyMZ02j3SHMb02ho.m3u8)

## 2026-05-04· 模型控制、支出管理与用量分析

本版本为 Enterprise 管理员引入了更新：新的模型控制系统、更新后的支出管理，以及更详细的用量分析。

### 模型访问控制

管理员现在可以在模型和提供商级别设置更细粒度的允许列表或阻止列表（allow or blocklists）。出于速度和上下文窗口大小的考虑，你可以阻止整个提供商或特定模型配置。

企业还可以选择默认阻止新的提供商或模型版本。

拥有现有阻止列表的客户需要在 6 月 1 日前迁移到新系统。管理员应前往 Cursor 仪表盘中的[团队模型设置](https://cursor.com/dashboard/team-settings/models)开始使用。

### 软支出限额与智能警报

管理员现在可以设置软限额（soft limits）而不是硬限额（hard limits），以避免阻止用户。Cursor 还可以监控用量，并在用户达到其软限额或硬限额的 50%、80% 和 100% 时自动向用户发送警报。

这能让用户保持高效，同时让管理员和用户都能了解消耗模式。

前往 Cursor 仪表盘中的[支出管理设置](https://cursor.com/dashboard/spending)开始使用。

### 更新的用量分析标签页

管理员现在可以按特定用户筛选用量，或按产品界面（clients、Cloud Agents、automations、Bugbot 和 Security Review）细分用量。

前往 Cursor 仪表盘中的[用量分析标签页](https://cursor.com/dashboard/usage)开始使用。

## 2026-05-01· 团队市场（Team Marketplace）更新

管理员现在可以创建[团队市场](https://cursor.com/docs/plugins#team-marketplaces)，而无需先连接仓库。直接在团队市场设置中添加、移除和配置第一方插件（plugins）的安装行为。

[视频：演示（Mux 播放 ID fXRtfPkiakT6Xi01BSY57Vno6KvSEhkorcTvgnjUO02WM）](https://stream.mux.com/fXRtfPkiakT6Xi01BSY57Vno6KvSEhkorcTvgnjUO02WM.m3u8)

插件打包了 MCP 服务器、技能、子代理、规则和钩子（hooks）等能力，用自定义功能扩展智能体。每个插件可以通过以下三种方式之一分发：

1. 默认关闭（Default Off）：用户可以自行发现并选择启用
2. 默认开启（Default On）：用户默认获得已安装的插件，但可以选择退出
3. 必需（Required）：用户始终拥有该插件，且无法卸载

前往 [Cursor 仪表盘](https://cursor.com/dashboard/plugins#team-marketplaces)开始使用。

## 2026-04-30· Cursor Security Review

[Cursor Security Review](https://cursor.com/docs/security-review) 现在已在 Teams 和 Enterprise 套餐上提供 beta 版。你可以运行两类常驻安全智能体（always-on security agents）：安全评审器（Security Reviewer）和漏洞扫描器（Vulnerability Scanner）。

### 安全评审器

安全评审器会检查每个 PR 的安全漏洞、认证回归、隐私与数据处理风险、智能体工具自动批准，以及提示词注入攻击。它会在确切的 diff 位置留下行内评论，附带严重程度和修复建议。

![安全评审器在拉取请求 diff 上留下行内评论。](images/img-03-79bed5.png)

### 漏洞扫描器

漏洞扫描器会对你的代码库运行定时扫描，检查已知漏洞、过时依赖和配置问题。你可以配置它把发现结果更新发送到 Slack。

![Cursor 中的漏洞扫描器发现结果与定时扫描。](images/img-04-cdb663.png)

---

通过调整触发器、添加你自己的指令、为它们提供自定义工具以及选择输出如何共享，来定制由 Cursor 管理的安全智能体。例如，你可以为现有的 SAST、SCA 和密钥扫描器接入 MCP 服务器，让 Cursor 在评审中加以使用。

我们还持续改进驱动 Cursor Security Review 的运行时、运行框架（harness）和模型，以提供强大的开箱即用体验。

安全智能体从你现有的用量池中扣减。管理员可以在 [Cursor 仪表盘](https://cursor.com/dashboard/security-review)中启用 Security Review 开始使用。

## 2026-04-29· 使用 Cursor SDK 构建可编程智能体

我们推出 Cursor SDK，让你可以使用驱动 Cursor 的同一套运行时、运行框架和模型来构建智能体。

在 Cursor 桌面应用、CLI 和 Web 应用中运行的智能体现在只需几行 TypeScript 即可访问。你可以在自己的机器上运行，也可以在 Cursor 云端的专用 VM 上运行，并使用任意前沿模型。

[视频：演示（Mux 播放 ID 6GD01JjCvJuWP01F92i9GFd00t01CArHGZtTwmCkFmg1ZSU）](https://stream.mux.com/6GD01JjCvJuWP01F92i9GFd00t01CArHGZtTwmCkFmg1ZSU.m3u8)

运行 `npm install @cursor/sdk` 即可开始使用。你也可以使用 Cursor 原生的 `/sdk` 技能来帮助你开始构建。

```
import { Agent } from "@cursor/sdk";

const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2.5" },
  local: { cwd: process.cwd() },
});

const run = await agent.send("Summarize what this repository does");

for await (const event of run.stream()) {
  console.log(event);
}
```

我们构建了几个示例项目，你可以从[公共仓库](https://github.com/cursor/cookbook)访问它们。Fork 并扩展它们以适用于你自己的用例。

Cursor SDK 现已在公开测试版（public beta）中向所有用户提供，并按标准的基于 token 的消耗定价计费。更多信息请参阅我们的[公告](https://cursor.com/blog/typescript-sdk)和[文档](https://cursor.com/docs/sdk/typescript)。

#### 云端智能体 API 更新↓↑

- 围绕持久智能体（durable agents）和按提示词运行（per-prompt runs）重构了 API，因此后续追问、状态、流式输出和取消现在都以运行为作用域（run-scoped）。
- 添加了一流的运行流式传输（run streaming），支持 SSE 事件、通过 `Last-Event-ID` 重连，以及更清晰的终止状态。
- 添加了显式的智能体生命周期控制：归档（archive）、取消归档（unarchive）和永久删除。
- 统一了 v1 响应和错误形态，包括结构化错误码、`items` 列表响应，以及独立的 `agent` / `run` 对象。

## 2026-04-24（3.2）· 多任务、工作树（worktrees）与多根工作区

本版本引入了使用异步子代理进行多任务处理的新方式、改进的工作树体验，以及用于跨仓库变更的多根工作区。

### 在智能体窗口中多任务

使用 `/multitask`，Cursor 会运行异步子代理来并行处理你的请求，而不是将它们加入队列。它还会将较大的任务分解成较小的块，交给一群异步子代理同时处理。

如果你队列中已经有消息，你可以让 Cursor 对它们进行多任务处理，而不是等待当前运行结束。

[视频：演示（Mux 播放 ID q1B8NpXVks6xict94K15h512Q72hJRR00V44EYZZqLr00）](https://stream.mux.com/q1B8NpXVks6xict94K15h512Q72hJRR00V44EYZZqLr00.m3u8)

### 智能体窗口中的工作树

我们在[智能体窗口](https://cursor.com/docs/agent/agents-window)中添加了新的、改进的[工作树](https://cursor.com/docs/configuration/worktrees)。

在不同分支上于后台运行隔离的任务。当你准备好测试变更时，一键将任意分支移动到本地前台。

[视频：演示（Mux 播放 ID 12of3ZTtihHpIqJuXydw3XwpqWiAWItVhB763CSV029M）](https://stream.mux.com/12of3ZTtihHpIqJuXydw3XwpqWiAWItVhB763CSV029M.m3u8)

### 智能体窗口中的多根工作区

单个智能体会话现在可以针对一个由多个文件夹组成的可复用工作区。

这使 Cursor 能够进行跨前端、后端和共享库的跨仓库变更，而无需在每次于仓库之间移动时重新指定智能体目标。

[视频：演示（Mux 播放 ID UcKbFb5xFvtWParxTWkB3qUU402SOMa00ENtl8yppXcOU）](https://stream.mux.com/UcKbFb5xFvtWParxTWkB3qUU402SOMa00ENtl8yppXcOU.m3u8)

## 2026-04-15· 画布

Cursor 现在可以通过创建交互式[画布](https://cursor.com/docs/agent/tools/canvas)来回应。

这些可视化可以包括仪表盘和使用第一方组件（如表格、盒子、图表和图形）构建的自定义界面，以及现有的 Cursor 组件（如 diff 和待办事项列表）。

[视频：演示（Mux 播放 ID kMGs01X6Ar00THbfjzAzFC0237Det00efN1v9wiTJl5eFtE）](https://stream.mux.com/kMGs01X6Ar00THbfjzAzFC0237Det00efN1v9wiTJl5eFtE.m3u8)

在[智能体窗口](https://cursor.com/docs/agent/agents-window)中，画布是持久化的制品（artifacts），位于侧边面板中，与终端、浏览器和源代码管理并列。

在 [Cursor 3.1](https://cursor.com/download) 中，于智能体窗口或编辑器中试用。更多信息请参阅我们的[公告](https://cursor.com/blog/canvas)。

## 2026-04-14· CLI 调试模式与 /btw 支持

我们对 Cursor CLI 发布了使用体验改进，让在终端中使用智能体更令人愉快。

### CLI 中的调试模式

使用 `/debug` 来查找根本原因并修复难以复现或理解的棘手缺陷。在[调试模式](https://cursor.com/docs/agent/debug-mode)中，Cursor 会生成假设、添加日志语句，并利用运行时信息在做出有针对性的修复之前精确定位问题。

[视频：演示（Mux 播放 ID 9SCgRyiC1XJFn79uPc9d7HEj1aJsXqbyiZkVslSBeds）](https://stream.mux.com/9SCgRyiC1XJFn79uPc9d7HEj1aJsXqbyiZkVslSBeds.m3u8)

### CLI 中对 /btw 的支持

提出一个简短的附带问题，而不会让智能体的主任务偏离方向。`/btw` 让你可以在不停止当前运行的情况下，就 Cursor 正在进行的变更获得澄清。

[视频：演示（Mux 播放 ID KWDDXdjNC00FYNGMYujRmOE9SJDBlX02zalko8602qzIkM）](https://stream.mux.com/KWDDXdjNC00FYNGMYujRmOE9SJDBlX02zalko8602qzIkM.m3u8)

### CLI 中的配置菜单

`/config` 在 CLI 内打开交互式设置面板，你可以在其中查看和更改行为，例如模型选择、默认值、运行时偏好等。

[视频：演示（Mux 播放 ID M8O9j9lYwyvNbEABwR01UVMealOeimq2fzRXLGIKTIyk）](https://stream.mux.com/M8O9j9lYwyvNbEABwR01UVMealOeimq2fzRXLGIKTIyk.m3u8)

你还可以让 Cursor 使用 `/update-cli-config` 技能为你应用配置更改。

### CLI 中的自定义状态栏

使用 /statusline 自定义状态栏，以展示你关心的会话和运行时信号，包括当前模式、分支、环境、活动任务提示或其他会话元数据。

[视频：演示（Mux 播放 ID qqToM7vHXiT00VqmBgLnlYNriS451t8ct6lkGqt00wSN00）](https://stream.mux.com/qqToM7vHXiT00VqmBgLnlYNriS451t8ct6lkGqt00wSN00.m3u8)

#### CLI 改进↓↑

- 可以从任何位置触发模型选择器，无需先清空提示词即可切换模型。
- 如果 Cursor 检测到你连续三次启用了自动运行（auto-run），它现在会主动建议开启该功能，以帮助避免无休止的审批循环。
- AskQuestion 工具和调试模式现在能更顺畅地处理纯文本回复。
- 现在支持从剪贴板粘贴图片，包括在某些没有原生粘贴支持的终端中使用 `Ctrl+V`。
- 页脚现在显示你的工作目录、工作树和当前分支。

#### CLI 缺陷修复↓↑

- 你现在可以使用 `Ctrl+Z` 可靠地将 CLI 发送到后台。
- 自动运行现在可在调试模式和计划模式（Plan Mode）等其他模式中工作。
- 修复了退出 CLI 后后台 shell 进程可能继续运行的问题。
- 修复了斜杠命令的处理和匹配。
- 修复了 `Cmd+Delete`、Vim 键位绑定以及 `Ctrl` 修饰键组合的键盘处理。

## 2026-04-13（3.1）· 智能体窗口中的平铺布局与升级的语音输入

本版本作为 Cursor 3 的一部分，为我们的智能体窗口界面带来了改进。

### 平铺布局

将当前视图拆分为多个窗格，以并行运行和管理多个智能体。平铺布局让你更容易多任务处理并比较不同智能体的输出，而无需在标签页之间跳转。

展开窗格以专注于某个对话，将智能体拖入平铺块中，并使用键位绑定快速导航和组织。你的设置也会跨会话保留。

[视频：演示（Mux 播放 ID 027nRU502XA01jiuaShIJv9SjB9ocpmkPALLCtzphZ6b00w）](https://stream.mux.com/027nRU502XA01jiuaShIJv9SjB9ocpmkPALLCtzphZ6b00w.m3u8)

### 升级的语音输入

通过语音输入进行听写更可靠、更准确。它会录制你的完整语音片段，并使用批处理 STT（batch STT）进行转写，以获得更高质量的语音转文本。

你可以按住 `Ctrl+M` 说话，我们还在录制时向 UI 添加了控件，例如波形、计时器以及取消和确认按钮。

[视频：演示（Mux 播放 ID jUyRBbGL27c6PcDq4q29LJ88qK01pe5kCA3kvB1SdZus）](https://stream.mux.com/jUyRBbGL27c6PcDq4q29LJ88qK01pe5kCA3kvB1SdZus.m3u8)

### 空状态下的分支选择

以前，从空状态启动智能体通常默认使用你的当前分支。现在你可以先搜索并选择分支，然后直接针对该分支启动云端智能体。

这减少了切换分支的额外步骤，并减少了在错误分支上意外运行的情况。

[视频：演示（Mux 播放 ID zOTMpKVJh5fIPnKQO01Spx01tNaDDzdycDSUskkVu6EYM）](https://stream.mux.com/zOTMpKVJh5fIPnKQO01Spx01tNaDDzdycDSUskkVu6EYM.m3u8)

### 从 diff 跳转到文件

从 diff 直接跳转到文件中的确切行。到达那里后，你可以使用编辑器的全部能力：手动进行更改、使用 Tab、转到定义等。

[视频：演示（Mux 播放 ID Fv1TxwmQPtHUfXLUyhm4Sj2YGYSRcfttBKDmd8rHzNg）](https://stream.mux.com/Fv1TxwmQPtHUfXLUyhm4Sj2YGYSRcfttBKDmd8rHzNg.m3u8)

### 搜索文件时的过滤器

在「在文件中搜索」（Search in Files）中使用包含/排除过滤器，将代码搜索范围限定到特定的文件集。

![](images/img-05-43e60e.png)

#### 智能体窗口改进↓↑

- 语音输入处理时，提示词按钮现在会保持原位。
- 计划标签页现在获得与文件相同的文档行为：支持可靠加载、脏状态跟踪（dirty tracking）、计划变更时重新加载，以及保存、复制和导出 Markdown 的能力。
- 新的智能体会话现在默认在你首选的项目目标中启动。
- 文件标签页名称现在在当前智能体可见的标签页范围内解析，而不是试图在所有其他智能体的标签页中全局唯一。
- `Cmd-K` 现在显示更少、更相关的智能体结果，上限为最近的匹配集合（即，与你的查询匹配且来自最近子集的条目）。
- 在 macOS 上，文本现在使用抗锯齿渲染，字符边缘更锐利。
- 设计模式（Design Mode）现在允许你使用键盘支持在元素树中导航（上、下和横向），以便在评论前挑选 UI 元素。
- 智能体窗口现在会避免昂贵的更新和获取，除非确实需要。
- 关闭标签页现在更不容易让文件树出现故障，恢复也更快。
- 限制了本地 diff 获取，以减少 SCM 视图中的 CPU/网络峰值和卡顿。
- 文件树现在对变更的响应更可靠，更不容易闪烁、过期或遗漏更新。
- 扩展事件（例如文件变更、诊断更新）现在以每个工作区为作用域，减少了跨项目干扰。
- 在长聊天中按回车发送后续消息以前会卡住超过一秒，现在感觉是即时的。
- 大型编辑现在流式传输更平滑，丢帧减少了约 87%。

#### 智能体窗口缺陷修复↓↑

- 修复了滚动长对话时曾经卡顿的缺陷。现在即使在大线程中也很流畅。
- 修复了充满 diff 或代码块的智能体对话会闪烁和冻结的缺陷。

## 2026-04-08· Bugbot 学习规则与 MCP 支持

本版本为 Bugbot 带来更新，包括实时自我改进的能力、MCP 支持、Bugbot Autofix 的改进，以及迄今为止最高的解决率。

### Bugbot 学习规则

Bugbot 现在可以从拉取请求上的反馈中学习，并将这些信号转化为改进未来评审的[学习规则（learned rules）](https://cursor.com/docs/bugbot#learned-rules)。

它会查看对 Bugbot 评论的反馈和回复，以及人类评审者的评论，来创建候选规则。Bugbot 会自动提升那些积累信号的规则，并禁用那些不再有用的规则。

![Bugbot 学习规则](images/img-06-8d55d9.png)

在我们的[公告](https://cursor.com/blog/bugbot-learning)中阅读更多关于学习规则的内容，或在 [Bugbot 仪表盘](https://cursor.com/dashboard/bugbot/repository-rules)中管理学习。

### Bugbot MCP 支持

让 Bugbot 访问 [MCP 服务器](https://cursor.com/docs/bugbot#mcp-support)，以在代码评审期间获得额外上下文。在 Teams 和 Enterprise 套餐上，你可以在 [Bugbot 仪表盘](https://cursor.com/dashboard/bugbot)中向 Bugbot 添加工具。

![Bugbot MCP 支持](images/img-07-e26ccb.png)

#### Bugbot 改进（6）↓↑

- Bugbot 的解决率现在为 78%。
- 添加了「全部修复」（Fix All）操作，可在一次操作中应用多个 Bugbot 修复。
- 重新设计了 Bugbot 设置，并将个人设置和团队设置拆分到更清晰的分区中。
- Bugbot Autofix 仅在发现结果足够重要、值得修复时运行。
- Bugbot Autofix 现在仅使用相关规则，减少提示中的噪声。
- 改进了 PR 上 Bugbot Autofix CI 检查的可靠性。
- 简化了 GitHub PR 中 Bugbot 检查进度消息。

#### Bugbot 缺陷修复（2）↓↑

- 修复了来自非活动团队的过期隐私模式状态可能错误阻止 Bugbot Autofix 的缺陷。
- 修复了导致 Bugbot 运行时间超出预期的基础设施问题。

## 2026-04-02（3.0）· 新的 Cursor 界面

Cursor 3 现已可用。

### 智能体窗口

新的 Cursor 界面允许你在仓库和环境之间并行运行许多智能体：本地、工作树中、云端以及远程 SSH。

它更简单、更强大，并以智能体为中心，同时保留开发环境的深度。

[视频：演示（Mux 播放 ID sZQK9gk9ZNqZLeRjCH02QlzVCEeBY5ktQLgkPTmLRjtU）](https://stream.mux.com/sZQK9gk9ZNqZLeRjCH02QlzVCEeBY5ktQLgkPTmLRjtU.m3u8)

要试用[智能体窗口](https://cursor.com/docs/agent/agents-window)，请升级 Cursor 并输入 `Cmd+Shift+P -> Agents Window`。

你可以随时切换回 IDE，或者让两者同时打开。

在我们的[公告](https://cursor.com/blog/cursor-3)中阅读更多。

### 设计模式

在智能体窗口中，你可以使用设计模式直接在浏览器中标注和定位 UI 元素。

这让你能给出更精确的反馈，并通过将智能体指向你所指界面的确切部分来更快迭代。

[视频：演示（Mux 播放 ID UMJM00fBs7Y4V2V3LFiwrKHVjjZlZKKpMr2TnfxNp4pI）](https://stream.mux.com/UMJM00fBs7Y4V2V3LFiwrKHVjjZlZKKpMr2TnfxNp4pI.m3u8)

键盘快捷键包括：

- ⌘ + Shift + D 切换到设计模式
- Shift + 拖动选择区域
- ⌘ + L 将元素添加到聊天
- ⌥ + 点击将元素添加到输入框

### 编辑器中的智能体标签页

智能体标签页让你可以并排或以网格形式同时查看多个聊天。

![](images/img-08-238c17.png)

#### 编辑器（4）↓↑

- 添加了新命令 `/worktree`，用于创建单独的 git 工作树，使变更在隔离环境中进行。
- 添加了新命令 `/best-of-n`，可跨多个模型并行运行同一任务（每个模型在其自己隔离的工作树中），然后比较结果。
- 弃用了以前在编辑器中选择工作树和 best-of-n 的方式。
- 从编辑器中移除了云端智能体。

#### 插件与 MCP（2）↓↑

- MCP Apps 现在支持结构化内容，从而支持更丰富的工具输出。
- 第三方插件导入现在对 Enterprise 而言在未设置时默认为**关闭**，同时保留管理员显式覆盖。

#### 企业版与 Teams（3）↓↑

- 添加了目录组名称，使审计日志无需查找 ID 即可直接阅读。
- 添加了针对云端智能体的团队级管理员设置，将创建、编辑和删除团队密钥限制为仅管理员可操作。
- 添加了 Enterprise 管理员控制项，可为整个团队禁用「由 Cursor 制作」（Made with Cursor）的代码署名。每用户设置仍可通过 Cursor Settings > Agent > Attribution 使用。

#### 其他改进（10）↓↑

- 大文件 diff 渲染现在快得多、更平滑，内存占用也更少。
- 智能体现在更擅长监控长时间运行的任务。
- 添加了 `Await` 工具，让智能体等待后台 shell 命令和子代理完成，或等待特定输出（例如「Ready」或「Error」）。
- 缩减了浏览器自动化工具的暴露范围，并收紧子代理使其仅使用浏览器工具，帮助它更专注于任务。还改进了浏览器指令以减少错误循环，并添加了基于截图的坐标点击作为 DOM 交互不可靠时的回退方案。
- 计划现在与对话记录一起包含在共享聊天中。
- 添加了缓存以改善 Explorer 子代理的启动时间。
- 过去的聊天记录现在会直接出现在 @ 提及搜索结果中。
- 添加了「滚动到底部」按钮，在智能体面板内容溢出时显示。
- 标签栏现在可在最大化的聊天布局中占满全部可用宽度。
- 将早期访问（Early Access）发布轨道整合到 Nightly 之后。

#### 缺陷修复（8）↓↑

- 修复了网络访问控制中文本框的行为，使按下 `Enter` 可以可靠地在输入末尾添加换行符。
- 修复了钩子加载问题，使多根工作区从所有工作区文件夹读取项目钩子文件，而不是只读取第一个。
- 修复了一个 Markdown 解析缺陷，此前带括号的 HTTP(S) 链接可能被误读为引用。
- 修复了待办事项卡片的可见性，防止它们在所有待办事项完成后消失。
- 修复了智能体在编辑操作后队列中的提示词未自动恢复的问题。
- 修复了已禁用但仍可选择的模型的选择器行为：移除误导性的「不允许」样式，并在用户选择模型时自动启用它。
- 修复了一个缺陷：在流式传输仍在进行时，展开/折叠思考块（thinking blocks）不起作用。
- 修复了一个缺陷：Shift+Enter 换行没有被当作多行内容处理，导致提示词输入框可能停留在错误状态。

## 2026-03-25· 自托管云端智能体

Cursor 现在支持[自托管云端智能体](https://cursor.com/docs/cloud-agent/self-hosted)，将你的代码和工具执行完全保留在你自己的网络中。

你的代码库、构建输出和密钥都保留在你基础设施内的内部机器上，而智能体在本地处理工具调用。

![在你自己的基础设施内运行的工作进程上使用 Cursor 的智能体体验](images/img-09-f45720.png)

自托管云端智能体提供与 Cursor 托管的云端智能体相同的能力，包括隔离的 VM、完整的开发环境、多模型运行框架（multi-model harnesses）、插件等。

今天就在你的 [Cursor 仪表盘](https://cursor.com/dashboard/cloud-agents#self-hosted)中启用自托管云端智能体来试用。更多信息请参阅我们的[公告](https://cursor.com/blog/self-hosted-cloud-agents)。

## 2026-03-19· Composer 2

[Composer 2](https://cursor.com/blog/composer-2) 现已在 Cursor 中可用：具备前沿水平的编码性能，在挑战性编码任务上取得[强劲结果](https://cursor.com/blog/cursorbench)。

![Composer 2 在 CursorBench 上的效率与质量](images/img-10-ecb1fc.png)![Composer 2 在 CursorBench 上的效率与质量](images/img-11-be14d1.png)

- **标准（Standard）：** 输入 $0.50/M，输出 $2.50/M tokens
- **快速（Fast）**（默认）：输入 $1.50/M，输出 $7.50/M tokens

在我们的[公告](https://cursor.com/blog/composer-2)中阅读更多。

## 2026-03-11· Cursor Marketplace 上的新插件

我们新增了来自 Atlassian、Datadog、GitLab、Glean、Hugging Face、monday.com 和 PlanetScale 等合作伙伴的 30 多个新[插件](https://cursor.com/docs/plugins)。Cursor 现在可以从你更多的技术栈中读取、写入并执行操作。

[视频：演示（Mux 播放 ID BgLo6ax8WgEcy4PMq5Ong1uoQwnZVwqUiIUYmnc02XHo）](https://stream.mux.com/BgLo6ax8WgEcy4PMq5Ong1uoQwnZVwqUiIUYmnc02XHo.m3u8)

大多数插件包含 MCP，云端智能体可以在手动启动或通过[自动化](https://cursor.com/docs/cloud-agent/automations)自动触发时使用它们。

在 [cursor.com/marketplace](https://cursor.com/marketplace) 试用新插件，或在我们的[公告](https://cursor.com/blog/new-plugins)中阅读更多。

## 2026-03-05· 自动化

Cursor 现在支持[自动化](https://cursor.com/docs/cloud-agent/automations)，用于构建始终在线、根据你定义的触发器和指令运行的智能体。

[视频：演示（Mux 播放 ID 00QMZHDmPVrg00wxQglgnYXlXZ639VpcYzMR1g314vvvs）](https://stream.mux.com/00QMZHDmPVrg00wxQglgnYXlXZ639VpcYzMR1g314vvvs.m3u8)

自动化按计划运行，或由来自 Slack、Linear、GitHub、PagerDuty 和 webhook 的事件触发。

当被调用时，智能体会启动一个云端沙箱，并使用你配置的 MCP 和模型按照你的指令执行。智能体还可以使用记忆工具（memory tool），让它们从过去的运行中学习，并通过重复而改进。

在 [cursor.com/automations](https://cursor.com/automations) 创建自动化，或从[模板](https://cursor.com/marketplace#automations)开始。在我们的[公告](https://cursor.com/blog/automations)中阅读更多。
