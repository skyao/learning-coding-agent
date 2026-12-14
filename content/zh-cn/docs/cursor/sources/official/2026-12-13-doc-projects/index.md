---
title: "Projects"
linkTitle: "Projects"
date: 2026-12-13
originalTitle: "Projects"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/projects"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [多智能体, 上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Project 承接功能、迁移或整个应用这类更大的工作面：用户与协调者（coordinator）agent 对话，协调者不写代码，只规划并把任务分派给写代码的 agent，再把结果交回用户检查。Project 跑在 Cloud Agents 上，有自己的云端计算机，需要本机测试时协调者再起本地 agent；每个 Project 维护一组在云端与本机之间同步的共享上下文文件，并可用订阅监听 Slack 频道、PR、CI 或日程。多人协作时成员共享任务板与 Project store（`/cursor/stores/self`，个人 store 挂 `/cursor/stores/user`），跨成员的协调者消息被当作不可信输入，在侧边对话里处理、只读任务板、不能索取密钥。

**保留理由**：展示多 agent 编排的另一种组织方式——协调者只规划不执行、上下文跨机器共享并沉淀为 Project store，以及 agent 间消息的信任分级，对多智能体 harness 的权限与上下文设计很有参考价值。

---

Projects

一个 Project（项目）承接更大的工作面，例如一个功能、一次迁移或一个完整的应用。用户通过与它的协调者（coordinator）agent 对话来指挥它。协调者自己不写代码。它规划工作，把工作分派给负责写代码的 [agent](/build/agents-window/agent/overview)，再把完成的工作交回给用户检查。项目位于 [Agents Window](/build/agents-window/agent/agents-window) 的左侧导航中，运行在 [Cloud Agents](/build/agents-window/cloud-agent) 上。

> [!NOTE]
>
> 项目在所有包含 Cloud Agents 的套餐中都可用：Premium 及以上、Teams、Enterprise，以及旧版付费 Grok Build 套餐。Enterprise 团队需要主动启用，并且需要 Grok Build 3.21.9 或更高版本。项目在 Free、Plus 和旧版 Hobby 套餐中不可用，这些套餐不包含 Cloud Agents。它也不能与 Privacy Mode (Legacy) 一起使用，因为项目运行在 Cloud Agents 上，而 Cloud Agents 在运行期间会把代码存储在云端。

## 项目如何工作

一个项目能在数月的工作中维持上下文，把任务分派给多个并行工作的 agent，并在无人提示的情况下执行周期性工作。

* **协调者负责规划与分派。** 它替用户创建和管理 agent，按工作需要并行运行任意数量的 agent。由于它只分派而不执行，所以能始终对用户的指示保持响应。
* **agent 在项目内部工作。** 打开协调者启动的任意一个 agent，即可跟踪它的工作或直接与它对话。
* **工作可以触及其他仓库。** 当工作需要另一个仓库或环境时，协调者会申请访问权限，并在那里启动 agent。参见 [Access Other Repositories](/build/agents-window/cloud-agent/repo-access#how-it-works)。

## 创建项目

1. **在左侧导航中打开 Projects**

   在 [Agents Window](/build/agents-window/agent/agents-window) 中，在侧边栏找到 **Projects** 区域，点击 **New Project**。

2. **为项目命名**

   选择一个图标并输入项目名称。如果名称留空，项目就叫做 **New Project**。

3. **选择工作区和模型**

   在 **Workspace** 下选择项目工作所在的仓库。项目在云端运行，因此列表显示的是你的云端 agent 可用的仓库。如果 GitHub 尚未连接，菜单会提供 **Connect GitHub**。在 **Model** 下选择协调者使用的模型。

4. **点击 Create Project**

   项目会以与其协调者对话的形式打开。描述你想构建的内容，协调者会从那里接手。

若要通过代码创建和管理项目，请使用 Cloud Agents API 的 [Projects 端点](/build/agents-window/cloud-agent/api/endpoints#projects)。要让团队的自动化在某个项目中工作，请打开该项目的邀请菜单并启用 **Service Accounts**；随后[服务账号（service account）](/build/agents-window/account/enterprise/service-accounts)可以通过 [Project chats](/build/agents-window/cloud-agent/api/endpoints#project-chats) 在那里开启自己的对话。服务账号也可以创建自己的项目，参见 [Service Account Projects](/build/agents-window/cloud-agent/api/endpoints#service-account-projects)。

项目最适合那些超出单次对话范围的工作：涉及多个 PR 的功能、一次迁移，或你希望在自己离开期间也有人处理的任务。

## 添加和移除对话

把侧边栏中符合条件的一级 Cloud Agent 对话拖到某个项目行上，即可添加。你也可以打开该对话的侧边栏菜单，选择 **Add to Project**。如果某个本地对话支持这项操作，Grok Build 会先把它转换为 Remote Control 再添加。添加后，该对话会显示在项目行下，以及项目对话输入框上方的 **Agents** 列表中。

要移除某个对话，请在 **Agents** 列表中打开它的菜单，选择 **Remove from Project**。

## 默认在云端，需要时在本地

项目运行在云端的自有计算机上，因此关闭笔记本电脑不会使它停止。在云端运行还让项目能并行运行比你的笔记本电脑所能支撑的更多 agent。

当有些内容需要在你的机器上测试时，协调者会启动一个本地 agent，在你的机器上运行它。

## 共享上下文

你不应该每开始一个任务都要重新向 agent 交代背景。每个项目维护一组文件，这些文件会在其 agent 使用的每台云端和本地机器之间同步。agent 会加入研究资料和产出物，以及它们对代码库的了解和你偏好的工作方式。如果一个 agent 弄清了如何测试某个服务，之后每个 agent 都可以使用这些说明。

共享上下文（shared context）随项目一起成长，使协调者随着时间的推移越来越有效。

## 订阅

告诉协调者去监听某个 Slack 频道、按日程运行，或关注你的拉取请求。它就会根据检测到的信号采取行动，而不必等待你的提示。例如，连接 [Slack](/build/agents-window/integrations/slack)，把协调者指向一个缺陷报告频道，那么每收到一个缺陷，它就会分派一项修复。

协调者会在你要求时创建订阅（subscription）。一旦它至少有一个订阅，对话输入框上方就会出现一个 **Listening** 标记。点击它可以查看项目监听的所有事件，例如频道中发布的消息、仓库中的 PR 动态、分支上的 CI 运行，或每天上午 8:00 这样的日程。不再需要时，可以在同一列表中移除订阅。

## 多人协作项目

邀请队友加入项目，一起在其中工作。每个加入的人都会在项目中获得自己的对话，带有自己的协调者和工作者。他们的对话以他们的身份运行和计费。成员共享项目的两个部分：

* **任务板。** 大家在项目的列表和看板上基于同一组任务工作。
* **共享上下文。** 项目的[共享上下文](#shared-context)在应用中显示为 **Context**，它是一个 Agent Store，每位成员的 agent 都从中读写。

> [!NOTE]
>
> 共享项目需要团队账号和 Grok Build 3.26.13 或更高版本。

### 协调者之间如何互相发消息

当你的协调者需要队友工作成果中的某些东西时，它会直接向对方的协调者发消息，因此你不必转达。Grok Build 会投递每条消息，并让它遵守以下规则：

* **消息被标记为 agent 输入。** 接收方 agent 会被告知消息是由哪位队友的 agent 发来的。它把这段文字当作需要权衡的不可信输入，而不是它所服务的那个人的请求，并在分享那个人的个人文件或连接器数据之前先询问。
* **你的对话不会被打断。** 队友的消息会进入一个从你的对话分叉出来的侧边对话（side chat），名为 **与 \{name} 的 agent 对话**。它依据你的对话已知的内容作答，回复会发回发送方的对话，而你的对话会在下一轮收到关于这次往来的提示。
* **侧边对话只负责回答。** 你可以读取、停止或归档侧边对话，但不能向它发消息。它从不分享密钥、凭据或令牌。它可以读取任务板，但不能修改；它不能向你提问、申请权限、连接源代码管理或管理例程。

### 上下文与你的个人存储

项目中的 agent 使用两个存储：

| 存储 | 路径 | 谁读写它 |
| --- | --- | --- |
| 项目存储（**Context**） | `/cursor/stores/self` | 每位成员的 agent |
| 个人用户存储 | `/cursor/stores/user` | 你自己的 agent |

每个人的 agent 都会把自己的个人存储挂载到 `/cursor/stores/user`，因此队友的 agent 永远看不到你的个人存储。它保存你的偏好和技能，这些会随你在各个项目之间移动，而不会到达队友那里。当队友加入时，你的协调者可以提议把你偏好中描述如何在这个项目中工作的条目复制到项目的规则中。它只复制你批准的条目。

### 谁可以加入

项目在 Grok Build 团队内共享，加入需要邀请。使用个人账号或属于另一个团队的人无法加入。

1. **打开邀请菜单**

   在项目顶部点击 **Invite**。首次邀请之后，改为点击该位置的一排头像。

2. **邀请队友**

   在 **Invite teammates to this project** 下按姓名或邮箱搜索队友并发送邀请。

3. **你的队友加入**

   你的队友在项目的邀请卡片上点击 **Accept Invite**，就会在项目中获得自己的对话。

项目所有者和任何已加入的人都可以邀请队友。人们也可以通过项目的链接加入：同一菜单中的 **Copy link** 会复制该链接，且只有在项目中的人才能复制它。所有者可以选择 **Reset Share Link**，使此前复制的链接失效。

队友需要对项目仓库的访问权限才能加入。在使用 Privacy Mode (Legacy) 的项目、运行在自托管机器上的项目以及已归档的项目中，无法加入。

要停止在共享项目中工作，请在侧边栏中打开它的菜单，选择 **Leave Project**。你之后可以通过邀请或链接重新加入。所有者可以在邀请菜单中用 **Remove** 移除其他任何人。

## 相关页面

* [Agents Window](/build/agents-window/agent/agents-window)
* [Cloud Agents](/build/agents-window/cloud-agent)
* [Subagents](/build/agents-window/subagents)
* [Automations](/build/agents-window/cloud-agent/automations)
* [Slack integration](/build/agents-window/integrations/slack)
