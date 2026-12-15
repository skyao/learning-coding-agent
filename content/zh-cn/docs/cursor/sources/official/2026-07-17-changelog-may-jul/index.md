---
title: "Cursor 更新日志合辑（2026-05 至 2026-07）"
linkTitle: "更新日志 2026-05–07"
date: 2026-07-17
originalTitle: "Cursor Changelog"
sourceUrl: "https://cursor.com/changelog"
altUrls: ["https://cursor.com/changelog/slack-improvements", "https://cursor.com/changelog/side-chat", "https://cursor.com/changelog/team-marketplace-updates", "https://cursor.com/changelog/ios-mobile-app", "https://cursor.com/changelog/customize", "https://cursor.com/changelog/06-18-26", "https://cursor.com/changelog/cloud-in-agents-window", "https://cursor.com/changelog/bugbot-updates-june-2026", "https://cursor.com/changelog/design-mode-improvements", "https://cursor.com/changelog/sdk-updates-jun-2026", "https://cursor.com/changelog/canvas-improvements", "https://cursor.com/changelog/enterprise-organizations", "https://cursor.com/changelog/auto-review", "https://cursor.com/changelog/shared-canvases", "https://cursor.com/changelog/05-20-26", "https://cursor.com/changelog/05-19-26", "https://cursor.com/changelog/composer-2-5"]
author: "Cursor"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新, 扩展机制]
products: [cursor]
dateNote: "更新日志合辑，共 17 条，覆盖 2026-05-18 至 2026-07-17；date 取区间最后一条的日期（2026-07-17）。"
---

{{< source-info >}}

**收录说明**：收集 cursor.com/changelog 在 2026-05-18 至 2026-07-17 的 17 个条目页，按日期倒序合并为一篇：每个条目保留原标题、原文标注的版本号和正文，各条目地址记在 altUrls；原文存为 original.md。条目中的 Mux 演示视频以占位行保留。

**内容摘要**：合辑收录 2026-05-18 至 2026-07-17 的 17 条更新日志。区间包含 Composer 2.5（2026-05-18）、Cursor in Jira（2026-05-19）、3.5（2026-05-20，Shared Canvases 与 `/loop`）、3.6（2026-05-29）Auto-review、3.7 的画布与 Design Mode 改进、上下文用量报告、云环境设置和 `/in-cloud` 云子代理，以及 3.8（2026-06-18）Automations、3.9 Customize 页面与 iOS 应用、3.10 Team Marketplaces、3.11（2026-07-10）Side chats 与对话搜索和 2026-07-17 Slack 集成改进。同期还有 Enterprise Organizations（2026-06-03）、Bugbot 性能升级（2026-06-10）和 Cursor SDK 的自定义工具、自定义存储与嵌套子代理（2026-06-04）。

**保留理由**：记录 Cursor 3.5 到 3.11 的版本更新，覆盖模型、运行模式、Automations、移动端、扩展市场与 SDK 的阶段性变化。

---

## 2026-07-17· Cursor in Slack 的改进

Cursor in Slack 现在会在开始前分享计划，可在多仓库环境中运行，并能跨频道（channel）和线程（thread）工作。

### 交互改进

Cursor 现在会在开始前先以计划作为回应，因此你可以尽早介入并调整方向。在工作过程中，它会更新状态，让你能跟随每一步。

[视频：演示（Mux 播放 ID G7M029yluJu7VAA5xnlClj1JSkWqZTIytpGAWTBSFLlE）](https://stream.mux.com/G7M029yluJu7VAA5xnlClj1JSkWqZTIytpGAWTBSFLlE.m3u8)

我们还改进了 Cursor 在 Slack 中回复的外观。消息内按钮已移除，替换为紧凑的页脚链接。表格、PR 和产物（artifact）现在渲染得更整洁。

### 多仓库环境支持

在 Slack 中，Cursor 现在可以启动到具名的多仓库环境，而不是单个默认仓库。如果你的前端、后端和共享代码位于不同的仓库，Cursor 会读取你的请求，并定位到能访问所有这些仓库的环境。

任务进行中，当 Cursor 需要当前环境之外的仓库时，它会用 **Switch repository（切换仓库）** 按钮提示你。点击它，选择仓库或环境，Cursor 就会从上次中断的地方继续。

### 跨频道工作流

Cursor 现在可以读取其他 Slack 频道和线程的消息，并向其发送消息。在任务期间，它可以从工作区其他位置拉取上下文，并把更新发回原始线程或相关频道。

在 [Slack 文档](https://cursor.com/docs/integrations/slack)中了解更多。

## 2026-07-10（3.11）· 侧边对话与对话搜索

本次发布通过以下功能让你更容易保持专注流畅：与主对话并行运行的侧边对话（side chat）、搜索智能体对话记录的能力，以及简化的项目和仓库选择器（picker）。

### 侧边对话

打开侧边对话来提问、探索想法或调查分支话题，而不会打断你的主智能体对话。使用 `/side`、`/btw`，或聊天面板顶部的加号按钮，创建一个拥有主对话上下文的新侧边对话。

[视频：演示（Mux 播放 ID 5IkbKCOVKY5RC64jxeoJA9up4GBrFzZyvNY9aU8DfUU）](https://stream.mux.com/5IkbKCOVKY5RC64jxeoJA9up4GBrFzZyvNY9aU8DfUU.m3u8)

每个侧边对话都是一个持久的完整智能体对话，你可以继续追问、稍后回看，并通过 @ 提及它，把上下文拉回主线程。

默认情况下，侧边对话专注于读取、搜索和回答。你可以用它们提出澄清性问题、在不承诺转向的情况下研究备选方案，并在主智能体继续运行时对某个决定做合理性检查。

### 对话搜索

搜索结果的覆盖范围不再局限于名称和 PR 编号，从而更快找到过去的智能体对话。在 [Agents Window](https://cursor.com/docs/agent/agents-window) 中，你可以从命令面板（Cmd+K）搜索智能体对话记录。Cursor 会构建本地搜索索引，让搜索可扩展到数千个对话并保持流畅性能。

[视频：演示（Mux 播放 ID PDpm5u01jR602rieY3iUTG80000i8r5bqtDLGIFRPq3vMOE）](https://stream.mux.com/PDpm5u01jR602rieY3iUTG80000i8r5bqtDLGIFRPq3vMOE.m3u8)

你还可以使用 Cmd+F 在现有对话内搜索。在匹配项之间跳转、查看匹配计数器，并在滚动浏览长对话记录时继续搜索。

### 重新设计的项目和仓库选择器

我们简化了项目和仓库选择器，并让它们更强大。以前会把你带到其他页面的工作流，现在可以在选择器内完成。例如，你可以创建项目并连接 GitHub、GitLab 或 Azure DevOps，而无需离开选择器。

![重新设计的项目和仓库选择器](images/img-01-4f2021.png)

搜索现在限定在你工作的位置——This Computer、Cloud 或特定远程机器——而不是一个全局搜索框。你还可以一键从「最近使用（Recents）」中移除项目。

### 新的云端智能体钩子

云端智能体已经支持围绕工具执行和文件/shell 工作的团队钩子（hook）。我们新增了钩子，让你能观察和控制智能体对话本身：提示词、回复、思考、子代理（subagent）、上下文压缩（compaction）和回合完成（turn completion）。查看[文档](https://cursor.com/docs/hooks#cloud-agent-support)中所有支持的钩子。

诸如 `beforeSubmitPrompt`、`afterAgentResponse`、`afterAgentThought`、`stop`、`subagentStart` 等新钩子，让你能更好地观察输出和推理、控制子代理，并与云端智能体构建自我纠正循环。

#### 选择器改进↓↑

- 改进仓库选择器的分组，选项位于 No Repo（无仓库）、On This Computer（此计算机）和 Cloud（云端）之下。
- 新增「Run on」选择器，显示你的智能体可以在哪里运行（Cloud、This Computer 或 Remote Machines），并可从那里深入选择相关选项（环境、本地选项等）。
- 分支选择器打开时显示默认分支和最近使用的分支，而不是冗长的平铺列表，其余分支可通过搜索查找。
- 移除了 Home 概念，无仓库工作成为明确的 No Repo 选项。
- 将所有远程选项——你的机器、团队资源池（team pools）和现有远程工作区——合并到一个可搜索的 Remote Machines 菜单中。
- 多仓库和多根目录选择变为 Cloud 和 This Computer 弹出菜单中的 Select Multiple 开关，取代了单独的 Set Up Workspace 构建器。
- 将搜索移到菜单顶部。
- 简化了页脚。
- 新增通过输入 `none` 或 `no repo` 找到 No Repo 选项的功能。
- 如果某个仓库仅存在于云端，选择器会建议在本地克隆它。
- 增加了更清晰的分区隔线。
- 为云端仓库添加了带小云朵标记的文件夹图标。
- 移除了分支列表中冗余的 `Current` 标签。

## 2026-06-30（3.10）· 团队市场中的 MCP 和组织

我们扩展了[团队市场](https://cursor.com/docs/plugins#team-marketplaces)，使其支持团队 MCP（Team MCP）和组织组（organization group）。

### 团队市场中的团队 MCP

管理员现在可以一次性配置团队 MCP 服务器，并将它们分发到云端智能体、智能体窗口（agents window）、IDE 和 CLI。

当管理员为云端智能体设置团队 MCP 服务器时，他们可以在 **Dashboard -> Plugins & MCPs** 中让这些相同的服务器在团队市场中可用。这使团队成员能够在本地安装已批准的集成，而无需自己配置服务器。

在[迁移现有团队 MCP](https://cursor.com/docs/plugins#migrate-existing-team-mcps)的文档中了解更多。

![团队 MCP 服务器](images/img-02-5605b3.png)

### 按组织组控制市场访问

团队市场现在除了团队级 SCIM 目录组之外，还支持[组织组](https://cursor.com/docs/enterprise/organization-groups)。

![市场组织组](images/img-03-b1bdfb.png)

在 **Dashboard -> Plugins & MCPs -> Team Marketplaces** 下，将市场访问限制到特定组织组。已经使用 SCIM 目录组的市场会保留该配置。

在 [Cursor 仪表板](https://cursor.com/dashboard/plugins#team-marketplaces)中开始使用。

## 2026-06-29（3.9）· Cursor iOS 移动应用

[Cursor for iOS](https://cursor.com/blog/ios-mobile-app) 现已在所有付费套餐中进入公开测试版。随时随地启动和管理持续在线的智能体。

### 移动端云端智能体

打开 Cursor 移动应用，选择一个仓库，像在桌面应用中一样启动智能体。选择任意前沿模型，用语音输入说出想法，并使用斜杠命令（slash command）引导 Cursor 朝正确方向前进。

[视频：演示（Mux 播放 ID k02evwO6uTUuoOpHEsBf1jXOKXVJjpMjwmEUNH73u4Ok）](https://stream.mux.com/k02evwO6uTUuoOpHEsBf1jXOKXVJjpMjwmEUNH73u4Ok.m3u8)

云端智能体在带有完整开发环境的隔离虚拟机中运行，以测试、验证和演示工作。将会话从本地移到云端，即使合上笔记本电脑也能让它们继续运行。

### 远程控制（Remote Control）

在 [Agents Window](https://cursor.com/docs/agent/agents-window) 中使用[远程控制](https://cursor.com/docs/cloud-agent/mobile#remote-control)，接管你在电脑上运行的智能体，并从手机继续指挥它。

![远程控制](images/img-04-5a2dbd.png)

你还可以开启一项设置让电脑保持唤醒，这样即使你离开桌面，机器也保持可连接。

在 Teams 和 Enterprise 套餐上，管理员必须从 [Cursor 仪表板](https://cursor.com/dashboard/cloud-agents#self-hosted)启用远程控制。

### 实时活动与推送通知

通过锁定屏幕上的实时活动（Live Activities）跟踪智能体状态。当智能体完成、需要输入或可供复核时，你会收到推送通知。

[视频：演示（Mux 播放 ID TMt8xmjagCV34mM2E6emVBIdej9rd21hx9SejUyOfc00）](https://stream.mux.com/TMt8xmjagCV34mM2E6emVBIdej9rd21hx9SejUyOfc00.m3u8)

### 产物与 SCM

在手机上查看演示、截图、日志和差异（diff）。留下后续指示，或直接从应用中合并 PR。

[视频：演示（Mux 播放 ID vyddUx02kZZ02ICVmUaO1J02RjmvSpUudh33OcvA6GKL4g）](https://stream.mux.com/vyddUx02kZZ02ICVmUaO1J02RjmvSpUudh33OcvA6GKL4g.m3u8)

[下载 Cursor for iOS](https://apps.apple.com/app/cursor/id6767085653)开始用手机构建。阅读我们的[公告](https://cursor.com/blog/ios-mobile-app)或[文档](https://cursor.com/docs/cloud-agent/mobile)了解更多。

## 2026-06-22（3.9）· 自定义 Cursor

插件（plugin）、技能（skill）和 MCP 让你按自己的工作流自定义 Cursor。新的自定义（Customize）页面将它们汇聚到一处。

你现在可以在用户、团队或工作区级别添加和管理插件、技能、MCP、子代理、规则、命令和钩子，甚至可以接入你自己的自定义 MCP。

### 市场排行榜

Cursor 现在会向你显示团队内最受欢迎的插件、技能和 MCP 排行榜。

在新的自定义页面中一键将任意一项添加到你的配置中，按你的工作流扩展 Cursor。

[视频：演示（Mux 播放 ID rj49SalEEl2ulJRGmTh49YBIwkzze6x003RiIl1tjX1M）](https://stream.mux.com/rj49SalEEl2ulJRGmTh49YBIwkzze6x003RiIl1tjX1M.m3u8)

### 插件画布

插件现在支持预构建的画布（canvas）：团队可以打开和复用的共享设置模板。

使用 Hex Canvas 构建数据可视化。

[视频：演示（Mux 播放 ID 7rqjJMDJpd602MAgostuzZn1nvokponLGkxNrw5W67aI）](https://stream.mux.com/7rqjJMDJpd602MAgostuzZn1nvokponLGkxNrw5W67aI.m3u8)

使用 Atlassian Canvas 实时查看你所有的议题（issue）、项目和文档。

[视频：演示（Mux 播放 ID I3GyngcFl8BbSlR4Uhr01hqpMiVvrGT2BXjsYZjos5PU）](https://stream.mux.com/I3GyngcFl8BbSlR4Uhr01hqpMiVvrGT2BXjsYZjos5PU.m3u8)

### 新的团队市场

[团队市场](https://cursor.com/docs/plugins#team-marketplaces)现在支持从 GitLab、BitBucket 或 Azure DevOps 导入插件仓库，让你轻松添加插件并分发给团队。

在我们的[文档](https://cursor.com/docs/customize-cursor)中了解更多。

## 2026-06-18（3.8）· Cursor Automations 的改进

Cursor Automations（自动化）通过持续在线的智能体自动执行重复任务，为你节省时间。本次发布引入了 **/automate** 技能、面向 GitHub 和 Slack 的新触发器，以及对 computer use（计算机使用）的支持。

### /automate 技能

使用 **/automate** 直接在你的本地智能体会话中创建自动化。

用平实的语言描述你想自动化的任务，Cursor 会为你配置触发器、指令和工具。

[视频：演示（Mux 播放 ID 3UhuvYSWyoretciRs529PNCPydthFi302c5yleSogNzk）](https://stream.mux.com/3UhuvYSWyoretciRs529PNCPydthFi302c5yleSogNzk.m3u8)

### 面向 Slack 的表情符号触发器

用指定的表情符号回应任意 Slack 消息，即可启动一个自动化。在 Cursor 内部，我们用这一方式直接从 Slack 触发特定自动化。

[视频：演示（Mux 播放 ID XQXNrnlQJ39K68eP1xR1pg1HtLtiCeRQhK7bABThTV4）](https://stream.mux.com/XQXNrnlQJ39K68eP1xR1pg1HtLtiCeRQhK7bABThTV4.m3u8)

### 新的 GitHub 触发器

自动化现在额外支持五种 GitHub 触发器：

- **Issue comment（议题评论）：** 当非 PR 的议题收到评论时
- **PR review comment（PR 评审评论）：** 当在拉取请求差异上留下行内评论时
- **PR review submitted（提交 PR 评审）：** 当提交一份 PR 评审时
- **Review thread updated（评审线程更新）：** 当拉取请求上的评审线程被标记为已解决或未解决时
- **Workflow run completed（工作流运行完成）：** 当 GitHub Actions 工作流在某个拉取请求或分支上运行完成时

我们在 [Cursor Marketplace](https://cursor.com/marketplace) 中新增了[分拣失败的 GitHub Actions](https://cursor.com/marketplace/automations/triage-github-workflow-failures)和[自动修复 PR 评审评论](https://cursor.com/marketplace/automations/autofix-pr-review-comments)模板，帮助你快速上手。

### 用于自动化的计算机使用工具

由自动化启动的云端智能体现在可以使用自己的计算机来制作工作的演示或产物（artifact）。

计算机使用（computer use）工具对每个自动化默认启用，你只需在指令中告诉智能体加入工作的演示。

要开始使用，请更新到最新版本的 Cursor。在我们的[文档](https://cursor.com/docs/cloud-agent/automations)中了解更多。

#### 改进（3）↓↑

- 自动化现在可以以未完成状态保存，因此你可以离开去设置 MCP 认证而不会丢失进度
- 自动化现在默认可以创建 PR，因此你不再需要在 UI 中指定该工具
- 你现在可以在 UI 中删除记忆文件，或提示你的自动化在运行时删除过时的记忆

## 2026-06-17（3.7）· 云端环境设置与 Agents Window 中的云端子代理

本次发布为 Cursor 桌面应用的 [Agents Window](https://cursor.com/docs/agent/agents-window) 中的[云端智能体](https://cursor.com/docs/cloud-agent)带来了更新。

### 云端环境设置

Cursor 现在可以在不到 10 分钟内帮你设置云端开发环境。你可以在共享终端会话中观看智能体的进度，它会处理安装依赖等设置任务。

你的环境会被保存为可复用的快照，因此未来的云端智能体可以更快启动，并能通过运行你的软件来测试改动。它可以在长时间跨度内迭代，直到输出得到验证。提交到 `.cursor/environment.json` 后，整个团队都能受益。

![云端环境设置](images/img-05-c736b6.png)

### 使用 /in-cloud 的云端子代理

使用 `/in-cloud` 在独立虚拟机中启动一个云端子代理，处理你接下来提交的任务。它运行在自己的虚拟机和分支上，因此你的本地工作区保持干净且响应迅速。

[视频：演示（Mux 播放 ID 4ZTyAo008b68KOgo6OijUvPmBHdHLN9d02n8wqlZMRekI）](https://stream.mux.com/4ZTyAo008b68KOgo6OijUvPmBHdHLN9d02n8wqlZMRekI.m3u8)

这对于隔离长时间运行或并行的工作特别有用，例如修复 CI、调查问题或探索代码库，同时你可以在本地继续工作。

你还可以点击快捷操作胶囊按钮或使用 `/babysit`，让云端子代理照看一个 PR。云端智能体会远程迭代，为你的 PR 做好合并准备，而不会占用本地会话。

云端子代理可以在后台运行而不打断父智能体，父智能体可以继续在本地或云端运行。

### 本地与云端之间的交接

更可靠地在本地计算机和云端之间移动智能体会话。你可以把长时间运行的工作从本机卸载出去，并想并行运行多少个云端智能体就运行多少个。把云端智能体拉回本地，亲自测试改动。

![本地与云端之间的交接](images/img-06-87d809.png)

## 2026-06-10· Bugbot 现在速度提升 3 倍以上、成本降低 22%，发现的 bug 多 10%

Bugbot 的平均评审时间现在是约 90 秒，从约 5 分钟下降。Bugbot 每次评审平均还能多发现 10% 的 bug——从 0.56 提升到 0.62——每次运行成本降低约 22%。

![Bugbot 现在速度提升 3 倍以上、成本降低 22%，每次评审多发现 10% 的 bug。](images/img-07-ff1fcd.png)![Bugbot 现在速度提升 3 倍以上、成本降低 22%，每次评审多发现 10% 的 bug。](images/img-08-4b3a41.png)

这些性能提升得益于我们在训练 Composer 2.5 方面取得的进展，Bugbot 现在由它驱动。Bugbot 会遵守模型阻止列表，速度和性能可能因你的配置而异。

### 推送前运行 Bugbot

你现在可以在推送代码前使用 `/review` 运行 [Bugbot](https://cursor.com/docs/bugbot#run-in-your-agent) 和[安全评审（Security Review）](https://cursor.com/docs/security-review#run-in-your-agent)。`/review` 会提示你选择要运行的智能体，也可以直接使用 `/review-bugbot` 和 `/review-security`。

`/review` 还会与 GitHub 和 GitLab 上的 Bugbot 同步。如果你运行了 `/review`，然后以相同的差异（diff）打开一个 PR，Bugbot 会识别出来，跳过评审，并留下评论说明它已经评审过该差异。

在 Cursor 3.7+ 和 [cursor.com/agents](https://cursor.com/agents) 上可用，CLI 支持即将推出。

[视频：演示（Mux 播放 ID pKigsAZyN4kUTQLa9fNtjvI39wrqWh00KpayOD4jrd8o）](https://stream.mux.com/pKigsAZyN4kUTQLa9fNtjvI39wrqWh00KpayOD4jrd8o.m3u8)

### 只评审 PR 中的新增内容

你现在可以配置 Bugbot 只评审自上次评审以来的新增内容，让反馈聚焦于你最新的更新。

在我们的[文档](https://cursor.com/docs/bugbot)中了解更多。

## 2026-06-05（3.7）· Design Mode 改进

借助 Cursor 浏览器中的 Design Mode（设计模式），你可以点击、绘制或用语音描述改动，帮助智能体更新你的 UI。

### 多选元素

在浏览器中同时点击两个或更多元素。Cursor 会看到所选元素、它们的代码、周围布局以及页面上的视觉关系。

[视频：演示（Mux 播放 ID Nt3PRe02XuixxdxNpiISlZVyNIf00CdsY00qBgrtVo43NQ）](https://stream.mux.com/Nt3PRe02XuixxdxNpiISlZVyNIf00CdsY00qBgrtVo43NQ.m3u8)

让智能体使一个元素与另一个匹配、删除重复内容，或一次调整一组组件。

### 语音输入

通过 Design Mode 覆盖层口述改动。智能体运行期间麦克风保持可用，因此你可以用语音排队下一个改动，而无需等待上一个完成。

[视频：演示（Mux 播放 ID rUjpbB00jg00fKieNpUF00BnOIek01KFSBE00zbxg4yJsLYo）](https://stream.mux.com/rUjpbB00jg00fKieNpUF00BnOIek01KFSBE00zbxg4yJsLYo.m3u8)

## 2026-06-04· Cursor SDK 的自定义存储、自定义工具与自动评审

我们在 [TypeScript](https://cursor.com/docs/sdk/typescript) 和 [Python](https://cursor.com/docs/sdk/python) SDK 中发布了一批新功能。你现在可以选择如何持久化智能体和运行的元数据，将自己的函数作为工具暴露给智能体，让本地工具调用经过自动评审（auto-review），以及将子代理嵌套到任意深度。本次发布还带来一组可靠性、性能和平台修复，使本地和云端 SDK 智能体更容易在生产脚本、CI 和自定义集成中运行。

### 自定义工具

你现在可以通过 `local.customTools` 传递函数定义，在 `Agent.create()` 时或每次 `send()` 时把自己的工具交给本地智能体。SDK 通过一个名为 `custom-user-tools` 的内置 MCP 服务器将它们暴露给智能体，因此模型调用你的代码时，走的是与其他任何 MCP 工具相同的路径和相同的权限门控（permission gate）。

在此之前，暴露自定义能力意味着要搭建自己的 stdio 或远程 HTTP MCP 服务器，并将其接入智能体。现在只需一个函数定义就够了。自定义工具对父智能体的每个子代理也都可见，因此你定义一次的工具在整个运行过程中都可用。

### 自动评审

默认情况下，本地 SDK 智能体会在不请求批准的情况下运行工具调用，因为无头运行中没有人参与环路。改为设置 `local.autoReview`，让这些调用经过[自动评审](https://cursor.com/docs/agent/security/run-modes)。分类器会决定哪些调用自动运行、哪些暂缓，而不是完全绕过评审。

你在 [`permissions.json`](https://cursor.com/docs/reference/permissions) 中用自然语言指令引导该分类器。`autoRun.allow_instructions` 字段描述倾向于允许的调用形态，`autoRun.block_instructions` 描述需要暂缓评审的调用。例如，你可以允许对构建产物进行只读检查，同时始终暂停删除等破坏性操作。

```
{
  "autoRun": {
    "allow_instructions": [
      "Read-only inspections of build artifacts under ./dist are fine."
    ],
    "block_instructions": [
      "Always pause delete operations so I get a chance to review them."
    ]
  }
}
```

### JSONL 与自定义存储

两个 SDK 都会持久化智能体和运行的元数据，因此你可以在进程重启后恢复智能体。到目前为止，该存储是 SQLite。现在你可以选择改用 JSONL 存储，它会写入一个纯文本、仅追加（append-only）的文件，你可以读取、做差异比较并纳入版本控制。`SqliteLocalAgentStore` 和 `JsonlLocalAgentStore` 都被直接导出。

如果这两个默认实现都不适合你的设置，实现公开的 `LocalAgentStore` 接口并通过 `local.store` 传入。可以构建内存存储用于短暂的 CI 运行，或在希望智能体状态与其余应用数据放在一起时用 Postgres 支撑持久化。Python SDK 通过桥接（bridge）暴露宿主、JSONL 和组合 JSONL 存储。

### 嵌套子代理

子代理现在可以生成自己的子代理，以此类推。一个评审者子代理可以委派给测试编写者，后者可以继续委派，每一层都保留自己的提示词和模型。无需开启任何开关；子代理会话会注册调用 `Task` 所需的执行器，因此对于任何定义了子代理的智能体，嵌套都会自动生效。

### 可靠性、性能和平台改进

本次发布还包括两个 SDK 中的一批改善易用性的修复。

#### 可靠性↓↑

- **运行关联（Run correlation）**：每次 `send()` 现在都带有一个平台生成的 `requestId`，在 `Run` 和 `RunResult` 上暴露，并持久化于内存、SQLite 和 JSONL 存储中。你可以将脚本或 CI 运行与后端日志、分析数据和支持线程关联起来，而无需从 `agentId` 推断。
- **本地运行上可靠的 `wait()`**：本地运行不再在最终结果写入之前就完成 `wait()`。数据补全（hydration）会持续刷新，直到运行达到最终状态，因此自动化能读取到完整结果。
- **销毁时的安全检查点（checkpoint）**：当根引用缺失但检查点 blob 仍然存在时，销毁本地智能体不再删除检查点数据。只有当确实没有需要保留的内容时，才会清空智能体目录。
- **基于 HTTP/1.1 的云端流式传输**：云端智能体会话现在能在某些代理、较旧 Node fetch 栈和特定 CI 镜像所使用的 HTTP/1.1 传输上正确流式传输。HTTP/2 行为不变。

#### 性能与打包↓↑

- **更轻量的导入**：导入 `@cursor/sdk` 不再急切加载完整的本地智能体栈。仅使用云端和仅使用类型的消费者在首次本地调用前都会跳过本地运行时成本，且 API 不变。首次本地调用支付一次导入成本，之后保持缓存。
- **自包含的 TypeScript 类型**：发布的 `.d.ts` 文件不再引用未发布的工作区包。这修复了 `skipLibCheck: false` 下的 `TS2305` 和 `TS2307` 错误，以及 `TurnEndedUpdate` 等流类型上静默变成 `any` 的问题。
- **捆绑的 ripgrep**：本地 shell 运行使用捆绑的平台 `rg` 二进制文件，不修改你的全局 `PATH`。在 Windows 上，将 ripgrep 前置到路径不再覆盖 `Path` 变量。

#### 模型↓↑

- **Composer 2 路由到 Composer 2.5**：仍固定使用已退役 `composer-2` slug 的 SDK 客户端会自动路由到 Composer 2.5，同时保留快速变体（fast variants），因此旧脚本可以继续运行。

#### Python SDK↓↑

- **工作区范围的 `list_runs`**：`Client`、`AsyncClient` 和 `Agent.list_runs` 接受可选的 `cwd`，桥接在缺省时回退到其启动工作区。这修复了桥接作为子进程运行时出现虚假「找不到智能体（agent not found）」结果的问题。
- **更清晰的未找到错误**：查找不在解析工作区中的智能体时，会返回清晰的未找到错误，而不是难以理解的内部错误。
- **0.1.6 发布与分析**：`cursor-sdk` 0.1.6 记录了 Buildkite 发布路径，并将 SDK 用量标记为 `sdk-python-`，以便更清晰地分析。

运行 `npm install @cursor/sdk` 或 `pip install cursor-sdk` 进行升级。固定 `composer-2` 的脚本会自动迁移到 Composer 2.5，并且 `requestId` 是对运行元数据 schema 的安全新增。完整细节见 [TypeScript](https://cursor.com/docs/sdk/typescript) 和 [Python](https://cursor.com/docs/sdk/python) 文档。

## 2026-06-04（3.7）· 画布 Design Mode 与上下文用量报告

借助[画布（canvas）](https://cursor.com/docs/agent/tools/canvas)，智能体可以创建交互式产物（artifact），如仪表板、报告和内部工具，你可以[与团队共享](https://cursor.com/changelog/shared-canvases#shared-canvases)。

本次发布引入了用于更快编辑画布的 Design Mode、理解上下文用量的新方式，以及其他易用性改进。

### 画布中的 Design Mode

Design Mode 现在可在画布中使用。

你可以像在浏览器中一样，直接在画布中选择并标注 UI 元素来引导 Cursor 的编辑。无需用文字描述改动，你可以指向它、提供反馈并更快迭代。

[视频：演示（Mux 播放 ID FS02MILQIBWsxh6E3lxAJnIYX36D7pSm00VFS24vpPXq00）](https://stream.mux.com/FS02MILQIBWsxh6E3lxAJnIYX36D7pSm00VFS24vpPXq00.m3u8)

### 画布中的上下文用量报告

Cursor 现在可以在画布中以交互式报告的形式展示你的智能体的[上下文用量](https://cursor.com/docs/agent/prompting#context-usage)。

上下文浏览器会细分 token 的去向，涵盖系统提示词、工具定义、规则、技能等。因为它是一个画布，你可以向智能体追问，它可以自定义报告来回答你的具体问题。

点击嵌入在画布中的 Debug with Agent 按钮，让 Cursor 在一个新对话中找出减少上下文用量的机会。

[视频：演示（Mux 播放 ID cGp5nxTz7gN00A4fCMT01a9GWfEh00W6jS9ayuYkAVN6aQ）](https://stream.mux.com/cGp5nxTz7gN00A4fCMT01a9GWfEh00W6jS9ayuYkAVN6aQ.m3u8)

#### 画布改进（4）↓↑

- 共享画布现在可以在浏览器中全屏打开，更方便向他人展示。
- 新增智能体在画布中嵌入按钮的能力，点击按钮时会运行特定提示词。
- 改进智能体修复画布类型错误的能力。
- 改进组件样式，并增加更多图表自定义功能。

## 2026-06-03· Cursor Enterprise 的组织

Enterprise 客户现在可以从一个地方管理多个 Cursor 团队，每个团队可设置不同的安全、治理、预算和功能控制。这些能力现已对所有 Enterprise 客户全面可用。

![Cursor Enterprise 组织架构：组织、团队和组](images/img-09-11d543.png)![Cursor Enterprise 组织架构：组织、团队和组](images/img-10-fe44ee.png)

### 组织（Organizations）

组织是公司身份、管理和成员关系的顶层容器。它让管理员能在一个地方查看和管理整个 Cursor 配置，包括跨每个团队的支出和 token 用量汇总。

[视频：演示（Mux 播放 ID bQ6f5u6CE1efmDaG1Tcr8mxQVpB7Fjp9LRu18RSkBv00）](https://stream.mux.com/bQ6f5u6CE1efmDaG1Tcr8mxQVpB7Fjp9LRu18RSkBv00.m3u8)

### 团队（Teams）

团队是部门、地区或子公司的运营单元。这就是管理员目前作为其 Cursor 组织（org）管理的内容。我们已将该单元移到组织之下，因此你可以运行多个团队，每个团队都有自己的安全、治理、支出和功能设置。

一个用户可以属于多个团队，并在每个团队中拥有不同的角色。对于现有客户，你现有的团队会被保留，并成为登录、路由和创建新团队的默认归属。

[视频：演示（Mux 播放 ID 8ZMdE1nKhXOOrJeJufcKM01shvKVyB6Fl01gG4651ZKjs）](https://stream.mux.com/8ZMdE1nKhXOOrJeJufcKM01shvKVyB6Fl01gG4651ZKjs.m3u8)

### 组（Groups）

组是轻量级的用户集合，可以跨团队或位于团队内部。它们让一组用户拥有单独的模型访问权限、支出限额和智能体权限，而无需建立全新的团队。当一个用户属于多个团队或组时，以最宽松的设置为准。

[视频：演示（Mux 播放 ID km2dPomKEBfjhy8xLY6xAnViBc2LObMesTz3NRtoToM）](https://stream.mux.com/km2dPomKEBfjhy8xLY6xAnViBc2LObMesTz3NRtoToM.m3u8)

在我们的[公告文章](https://cursor.com/blog/organizations)或[文档](https://cursor.com/docs/enterprise/organizations)中了解更多。

#### 改进（5）↓↑

- 多团队支持，用户可同时属于多个团队
- 组织级 IDP 管理
- 组织级用量分析，可下钻到每个团队
- 管理员可通过仪表板、[API](https://cursor.com/docs/account/organizations/organization-admin-api) 或 CSV 在团队之间移动用户
- 加入团队的新用户自动继承设置和权限

## 2026-05-29（3.6）· 自动评审运行模式

自动评审（Auto-review）是一种新的运行模式，让 Cursor 能在更少审批提示、更安全执行的情况下工作更长时间。

[视频：演示（Mux 播放 ID 01lr3ATEC31L9TdV6zigvWnckI4wT01ox2tGqYbaX3Sao）](https://stream.mux.com/01lr3ATEC31L9TdV6zigvWnckI4wT01ox2tGqYbaX3Sao.m3u8)

自动评审适用于 Shell、MCP 和 Fetch 工具调用。允许列表中的调用立即运行，可以沙箱化的调用在沙箱中运行。所有其他智能体动作都会交给分类器子代理，由它决定是允许该调用、尝试不同方法，还是请求你的批准。

在 **Settings > Cursor Settings > Agents > Approvals & Execution** 中配置你的运行模式。你也可以通过向分类器智能体提供自定义指令来引导它。

在我们的[文档](https://cursor.com/docs/agent/security/run-modes)中了解更多。

## 2026-05-20（3.5）· 共享画布与 /loop 技能

### 共享画布

你现在可以与队友共享 Cursor 中的画布。

画布是由智能体创建的交互式产物，例如报告、仪表板和自定义界面。无需共享完整对话线程，你可以共享一个指向画布实时快照的链接，让队友在浏览器中打开。

[视频：演示（Mux 播放 ID 002rY004FLBzwuAHKQp009IY021d02PtsRyB3zwyKrasDP2M）](https://stream.mux.com/002rY004FLBzwuAHKQp009IY021d02PtsRyB3zwyKrasDP2M.m3u8)

队友通过链接以只读访问方式打开共享画布。Cursor 仪表板中的 Shared Canvases 页面列出你已发布的画布，因此你可以管理自己的共享。共享画布在 Pro、Teams 和 Enterprise 套餐上可用。

在我们的[文档](https://cursor.com/docs/agent/tools/canvas#sharing-canvases)中了解更多。

### /loop 技能

使用 `/loop`，Cursor 可以按本地调度重复运行一个提示词，直到达到某个结果，或直到你停止它。如果你不指定固定间隔，智能体会决定何时唤醒或由什么事件唤醒。

使用 /loop 技能处理本地长时间运行的智能体。例如，你可以让它「每 5 分钟检查一次部署状态」或「继续开发这个功能直到测试通过」。

## 2026-05-20（3.5）· Cursor Automations 的改进

本次发布将 [Cursor Automations](https://cursor.com/docs/cloud-agent/automations) 带入 Agents Window，并引入配置多个附加仓库或不附加任何仓库的自动化的能力。

在接下来的 7 天内，所有新建自动化的智能体运行都享受 50% 折扣。

### Agents Window 中的自动化

除 cursor.com/automations 之外，Cursor Automations 现在也可在 [Agents Window](https://cursor.com/blog/cursor-3) 中使用。在与智能体相同的工作区中创建和管理你的自动化。

[视频：演示（Mux 播放 ID cI680291WMJi457Yi024NjTnnMITuhfa3QV7H9kyM8P68）](https://stream.mux.com/cI680291WMJi457Yi024NjTnnMITuhfa3QV7H9kyM8P68.m3u8)

### 多仓库自动化

许多工程工作跨越多个代码库。你现在可以将多个仓库附加到一个自动化，让智能体跨所有所需上下文进行推理，并跨仓库交付、测试和验证任务。

[视频：演示（Mux 播放 ID qISBtpEpp7QWkbids3IlPTmLA8Ft4xs5026PdOPI26TI）](https://stream.mux.com/qISBtpEpp7QWkbids3IlPTmLA8Ft4xs5026PdOPI26TI.m3u8)

### 无仓库自动化

许多有用的自动化与代码无关，智能体在这些场景中监控你的工具并对关键信号采取行动。你现在可以创建不附加仓库的自动化。

[视频：演示（Mux 播放 ID Q5DSOMETpMO11u4Ik01Bi008WRUsVHW7GEMJH19HIxvOE）](https://stream.mux.com/Q5DSOMETpMO11u4Ik01Bi008WRUsVHW7GEMJH19HIxvOE.m3u8)

我们在 [Cursor Marketplace](https://cursor.com/marketplace) 中为无仓库自动化新增了五个模板，帮助你快速上手：

- [**Slack 摘要智能体（Slack digest agent）**](https://cursor.com/marketplace/automations/slack-digest-agent)：每天早上总结未读私信（DM）和关键 Slack 频道，并按重要性排序
- [**产品分析智能体（Product analytics agent）**](https://cursor.com/marketplace/automations/product-analytics-agent)：每周提供来自 Databricks 等数据仓库的关键指标摘要
- [**产品 FAQ 智能体（Product FAQ agent）**](https://cursor.com/marketplace/automations/product-faq-agent)：关注某个 Slack 频道中的问题，并基于文档、代码库上下文和过往线程写出第一响应
- [**产品财务智能体（Product finance agent）**](https://cursor.com/marketplace/automations/product-finance-agent)：从 Stripe 等计费服务商拉取财务数据，用于经常性收入报告
- [**客户健康智能体（Customer health agent）**](https://cursor.com/marketplace/automations/customer-health-monitoring-agent)：监控 Granola、Slack 和 Databricks 等关键系统，并标记健康信号发生变化的账户

阅读我们的[文档](https://cursor.com/docs/cloud-agent/automations)了解更多。

## 2026-05-19· Jira 中的 Cursor

Cursor 现在可在 Jira 中使用。

将工作项（work item）分配给 Cursor，或在评论中提及 `@Cursor` 来启动一个[云端智能体](https://cursor.com/docs/cloud-agent)。Cursor 会使用工作项标题、描述、评论以及你团队的仓库设置来确定任务范围。

[视频：演示（Mux 播放 ID 9iixca73KMiQrMpHuFHwwBQAqGjBl0002NPoN4jSUJ2oo）](https://stream.mux.com/9iixca73KMiQrMpHuFHwwBQAqGjBl0002NPoN4jSUJ2oo.m3u8)

你可以让 Cursor 修复 bug、添加功能、更新测试，或调查工单中描述的问题。智能体完成后，Jira 会显示完成更新，并附上拉取请求的链接。

从 [Cursor 集成](https://cursor.com/dashboard/integrations#integrations)安装该集成。你需要 Cursor 管理员访问权限，以及启用 Rovo 的 Jira Commercial Cloud。在我们的[文档](https://cursor.com/docs/integrations/jira)中了解更多。

## 2026-05-18· Composer 2.5

[Composer 2.5](https://cursor.com/blog/composer-2-5) 现已在 Cursor 中可用。

它在智能和行为上相较 [Composer 2](https://cursor.com/blog/composer-2) 有实质性提升。它更擅长在长时间运行的任务上持续工作，更可靠地遵循复杂指令，合作体验也更愉快。

![Composer 2.5 基准测试结果](images/img-11-2e3f1d.png)![Composer 2.5 基准测试结果](images/img-12-c101d5.png)

- **Standard：** 每百万输入 token $0.50，每百万输出 token $2.50
- **Fast**（默认）：每百万输入 token $3.00，每百万输出 token $15.00

Composer 2.5 在首周提供双倍用量。完整细节见我们的[模型文档](https://cursor.com/docs/models/cursor-composer-2-5)。

在我们的[公告](https://cursor.com/blog/composer-2-5)中了解更多。
