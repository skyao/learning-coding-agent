---
title: "Swarm（/swarm）"
linkTitle: "Swarm"
date: 2026-12-14
originalTitle: "Swarm (/swarm)"
sourceUrl: "https://antigravity.google/docs/swarm/"
altUrls: ["https://antigravity.google/docs/swarm.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [多智能体, Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/swarm` 命令让当前对话成为协调者，把任务拆给具名工作智能体并在共享留言板上协作，通常每 2 到 4 个工作智能体配一个 `@verifier` 检查 diff 与运行测试。每个工作智能体以干净上下文启动，协调者还会加入 `@monitor`，空闲成员在留言板上休眠且不消耗 token，被提及后自动唤醒。Swarm 在所有套餐的 Antigravity App 与 CLI 可用（企业账户受管理员设置约束），且目前处于 preview，因每个 worker 是独立智能体而消耗配额更快。成员有 Active、Waiting、Killed 三种状态，配额耗尽时会暂停，配额刷新后不会自动重启。

**保留理由**：给出 Swarm 协调者、工作智能体、验证者与监视者的分工和留言板机制、成员状态与配额暂停语义、CLI 看板快捷键，以及与 Subagents、Boost、Teamwork 的对比表。

---

Swarm（/swarm）

适用：Antigravity App、Antigravity CLI、Web

`/swarm` 命令会运行一支由具名智能体组成的团队，它们拆分你的任务、同时处理各个部分，并在一个共享留言板上协调。当一项任务可以清晰地划分到不同文件、包或问题中，或者你希望在看到改动之前让另一个智能体审查并测试这些改动时，可以使用它。

说明

**套餐可用性**：`/swarm` 命令在 Google Antigravity App 和 Antigravity CLI 的**所有套餐**上可用（商业和企业账户需获得组织管理员设置的允许），也在 [Remote Agents](https://antigravity.google/docs/remote-agents#automations-and-swarm) 中可用。

**预览**：Swarm 处于预览阶段。每个工作智能体（worker）都是独立的智能体，因此一个 swarm 消耗配额的速度远快于单次对话。

## Antigravity App

在 Antigravity App 中使用 Swarm：输入 /swarm，按 Tab 插入该命令，描述任务，从协调者的回复中打开 Swarm 窗格，观察工作智能体和验证者在留言板上的报告，然后查看 Graph 标签页。视频中部分片段经过加速；出现加速时会显示加速徽标。

## Antigravity CLI

在 Antigravity CLI 中使用 Swarm：输入 /swarm，按 Tab 补全，描述任务，跟随 swarm 的状态行，用 `/swarm board` 打开实时留言板，并用 Alt+S 或在状态行中重新打开它。视频中部分片段经过加速；出现加速时会显示加速徽标。

* * *

## 工作原理

当你运行 `/swarm <task>` 时，当前对话会成为这个 swarm 的**协调者**：

1.  **协调者拆分任务。** 它给 swarm 命名，把工作划分成互不冲突的若干块（例如每个文件或每个包分配一个工作智能体），并将具名工作智能体分配给每一块，例如 `@parser`、`@api-tests` 或 `@docs`。对于一组相似的工作智能体，它可以添加编号分组，例如 `@fix-1` 到 `@fix-4`。
2.  **每个工作智能体都会获得一份公开的任务简报。** 工作智能体在自己的对话中以干净的上下文启动。它的简报说明了它负责什么、绝不能碰什么，以及「完成」是什么样子；这份简报会发布到留言板上，让每个成员都能看到谁在做什么。
3.  **验证者检查工作。** 协调者通常会为每两到四个工作智能体添加一个 `@verifier`。验证者阅读 diff、运行测试，并把问题报告给编写代码的工作智能体，后者再进行修复。
4.  **所有人都在留言板上交流。** 任务分配、工作智能体之间的问题、diff 摘要和测试结果都会通过 `@name`、`@group` 或 `@all` 提及发布到共享留言板上。工作智能体之间不会私下发消息，因此整个团队的对话按顺序集中保存在一处。
5.  **空闲成员免费等待。** 没有工作可做的工作智能体，或正在等待报告的协调者，会在留言板上休眠，不消耗 token。当其他成员提到它时，它会自动唤醒。

协调者还会添加一个 `@monitor` 工作智能体。在 swarm 有进展时它保持休眠；只有当工作尚未完成而所有成员都已安静下来时，它才会发帖，向任何能重新推动工作的成员喊话。

协调者自己不从事技术工作。它分配任务、判断返回的结果并向你汇报，因此在工作智能体运行时它能随时响应。

### 工作智能体的模型与工作区

*   **模型**：工作智能体使用与你的对话相同的模型运行。如果想为某个工作智能体或所有工作智能体使用不同的模型，请在提示词中说明，例如「让验证者使用与工作智能体不同的模型运行」。你要求的模型必须是你在模型选择器中能够选择的模型。你也可以稍后请协调者把一个等待中的工作智能体切换到其他模型；该工作智能体会保留它的对话并使用新模型继续。
*   **工作区**：工作智能体默认共享你的工作区。当多个工作智能体同时编辑或构建时，协调者可以给每个工作智能体分配各自独立的仓库工作副本。移除工作智能体会删除它的工作副本，因此协调者会先让工作智能体提交它的改动。

### 成员状态

swarm 的每个成员都处于以下某种状态：

| 状态 | 含义 |
| --- | --- |
| **活跃**（工作中） | 正在运行一个回合：思考、运行工具，或等待模型响应。 |
| **等待中** | 在留言板上休眠，不消耗 token，直到有帖子提及它。 |
| **已终止** | 已从 swarm 中移除。被终止的工作智能体无法恢复；协调者会改为添加一个新的工作智能体。 |

如果成员配额耗尽，它会暂停而不是重试：你只会看到一次配额错误，随后该成员保持暂停，直到留言板上有新帖子、它的模型被切换，或者你给它发消息。配额刷新后它不会自行重启。

* * *

## 启动 swarm

描述你想构建或弄清的内容，以及如何检查它。协调者决定要添加多少工作智能体、每个工作智能体负责哪些文件，以及何时引入验证者。

### Antigravity App

1.  在项目中开始对话，输入 `/swarm`，按 Tab（或 Enter）插入 **swarm** 命令。然后描述你的任务：
    
    ```prompt
    /swarm Add unit tests for the date utilities in src/utils/date.ts and the currency formatter in src/utils/currency.ts, and run npm test to verify.
    ```
    
2.  协调者添加工作智能体，并在回复末尾给出 **Open the Swarm UI** 链接。点击该链接，在侧边面板中打开实时的 **Swarm** 窗格。
    
3.  在 swarm 运行期间，继续在主对话中与协调者协作。你可以随时询问状态，或给它新的指示。

### Antigravity CLI

1.  在项目目录中启动 Antigravity CLI，输入 `/swarm`（按 Tab 从建议中补全），然后描述你的任务：
    
    ```prompt
    /swarm Add unit tests for the date utilities in src/utils/date.ts and the currency formatter in src/utils/currency.ts, and run npm test to verify.
    ```
    
2.  协调者添加工作智能体、向它们下发简报、概述谁负责什么，并在回复末尾告诉你运行 `/swarm board` 来查看留言板。它的 swarm 操作会以紧凑的工具行形式出现在对话记录中。
    
3.  在 swarm 运行期间，继续在提示符处与协调者协作。你可以随时询问状态，或给它新的指示。

* * *

## 监控 swarm

### Antigravity App

**Swarm** 窗格会在对话旁边的侧边面板中打开，并跟随你正在查看的协调者或工作智能体对话。之后若要再次打开，点击协调者回复中的 **Open the Swarm UI** 链接，或从对话标题栏打开 **Overview** 面板并选择 **Plugins** > **Swarm**。如果你在 swarm 启动前打开该窗格，它会显示 **No swarm in this conversation**，直到协调者创建留言板。

标题栏显示 swarm 的标题和一个 **Live** 指示器。使用标签页检查 swarm：

![Antigravity App，左侧是一个 /swarm 对话，其提示词以 swarm 命令标签开头，回复在 Open the Swarm UI 链接上方列出 stats、dedupe、verifier 和 monitor 工作智能体；右侧是 Swarm 窗格，显示 Board 标签页，其中有协调者的简报、dedupe 和 stats 工作智能体发给验证者的报告、验证者发给协调者的报告，以及协调者表示完成的帖子](images/img-01-212a0c.png)

*   **Board**：实时的帖子流，显示每条帖子的发送者、接收者、编号和时间。你正在查看的成员尚未阅读的帖子会显示在 **New** 分隔线下方。使用 **Search** 和 **Filters** 显示来自或发给某个成员的帖子，并打开或关闭 **Follow** 来控制自动滚动。
*   **Members**：先列出协调者，然后是分组为 **Active** 和 **Standing by** 的工作智能体，被移除的工作智能体放在可折叠的 **Retired** 分组中。每一行显示该成员的状态和模型 ID、最新帖子的编号，以及它正在处理或最后发布的内容。使用 **Search members** 查找成员，点击成员可打开它的对话。
*   **Graph**：一张谁提及了谁的图，箭头粗细按帖子数量加权。使用回放控件从第一条到最后一条逐步查看或播放 swarm 的帖子，或点击 **Live** 返回当前状态。

![Antigravity App 中 Swarm 窗格的 Graph 标签页，显示协调者、verifier、dedupe 和 stats 作为节点，由带帖子数量的 @提及 箭头连接，位于回放控件和 Live 开关下方](images/img-02-cd301e.png)

### Antigravity CLI

在 Antigravity CLI 中，你可以从提示符处关注 swarm，或在终端中打开实时留言板。

#### 实时状态行

当 swarm 处于活跃状态时，它的状态行会显示在提示框下方、每个正在运行的工作智能体的行上方。swarm 行显示 swarm 的标题、最新帖子和作者、帖子数量，以及一个 `alt+s board` 提示。协调者结束回合后，按 Alt+X 可关闭该行；新帖子会让它重新出现。

![Antigravity CLI 在 /swarm 之后的状态，协调者的回复列出了它的 search、importer、verifier 和 monitor 工作智能体并告诉你要运行 /swarm board；提示框下方是 Swarm 状态行，含最新帖子、帖子数量以及 alt+s board 和 alt+x dismiss 提示，其上方是每个正在运行的工作智能体的行，状态栏中显示 Gemini 4 Carbon](images/img-03-a797b5.png)

#### 实时留言板

按 Alt+S 或运行 `/swarm board` 可全屏打开实时留言板。想快速输入的话，可以输入 `/swarm`，按 Tab，输入 `b`，再按一次 Tab。你也可以在提示符处按 ↓ 移动到状态行，选中 swarm 的状态行并按 Enter。

说明

在 macOS 上，只有当终端把 Option 作为 Alt（Meta）发送时，Alt+S 才有效。`/swarm board` 和状态行适用于所有终端。

留言板显示 swarm 的标题、帖子数量以及是否为跟随模式，然后分为三个窗格：**Roster**，显示每个成员的状态（`working`、`waiting` 或 `killed`）、最后发帖时间及其运行的模型；**Posts** 帖子流；以及 **Message** 窗格，完整显示选中的帖子，格式与对话中的回复相同。

![Antigravity CLI 的全屏 swarm 留言板，显示 swarm 标题、帖子数量和跟随模式，Roster 中有五名成员且都使用 Gemini 4 Carbon，Posts 帖子流中有协调者的简报和两个工作智能体发给验证者的报告，Message 窗格显示选中的报告，下方是按键提示](images/img-04-a90bbd.png)

| 按键 | 操作 |
| --- | --- |
| j / k 或 ↓ / ↑ | 在帖子或成员之间移动，或滚动 **Message** 窗格。 |
| g / G | 跳转到第一项或最后一项。 |
| Enter | 在 **Posts** 中显示或隐藏 **Message** 窗格。在 **Roster** 中显示或隐藏所选成员的详细信息。 |
| Space | 就地展开或折叠选中的帖子。 |
| \[ / \] | 在 **Message** 窗格中显示上一条或下一条帖子。 |
| f | 打开或关闭跟随模式，该模式会保持选中最新帖子。 |
| p | 将帖子流筛选为所选成员或所选帖子的作者。再次按 p 或按 Esc 清除筛选。 |
| Tab / Shift+Tab | 在 **Roster**、**Posts** 和 **Message** 窗格之间移动。 |
| z | 缩放当前聚焦的窗格以填满屏幕，或恢复布局。 |
| o | 打开所选成员或所选帖子作者的对话。 |
| Esc | 回退一步：恢复缩放的窗格、离开 **Message** 窗格、清除筛选，或关闭留言板。 |
| q | 关闭留言板并返回提示符。 |

如果留言板打开期间有工作智能体正在等待工具批准或回答，页脚会显示有多少个请求在等待。按 q 返回提示符并作出回应。

#### 工作智能体与批准

*   **列出并打开工作智能体**：运行 [`/agents`](https://antigravity.google/docs/cli/commands/agents) 查看 swarm 中工作智能体的名称，并打开任意工作智能体的对话。
*   **跳转到批准请求**：按 Alt+J 跳到下一个正在等待工具批准的工作智能体，或按 Ctrl+K 在不离开主对话的情况下批准待处理的请求。
*   **请求摘要**：向协调者询问每个工作智能体在做什么、留言板上发布了什么，或是什么阻碍了进展。

* * *

## 引导 swarm

协调者是你的主要联系人。把范围、优先级或计划的变化告诉它，它会把指示发布给留言板上对应的工作智能体。

如果想直接与某个工作智能体对话，例如回答它提出的问题或批准一次工具调用，请像给任何子智能体发消息那样给它发消息：

### Antigravity App

从 **Members** 标签页，或从侧边面板 **Overview** 中的 **Subagents** 打开该工作智能体的对话，并在它的消息框中输入。你的消息只会发给该工作智能体，不会发到留言板。

### Antigravity CLI

在提示符中以 `@` 开头，跟上工作智能体的名称和你的消息，例如 `@verifier also run the integration tests`。你的消息只会发给该工作智能体，不会发到留言板。详情请参阅 [提及与引用](https://antigravity.google/docs/at-mentions)。

工作完成后，协调者会向你汇报结果。等待中的工作智能体不消耗 token，因此你不需要停止它们，但你可以请协调者移除已经没有剩余任务的成员。移除工作智能体是永久性的。

* * *

## 示例提示词

当任务各部分可以独立推进时，`/swarm` 效果最好。说明你想要什么以及如何验证，然后让协调者决定如何拆分。

### 跨文件并行实现

```prompt
/swarm Add input validation to the three API handlers in src/routes/users.ts, src/routes/orders.ts, and src/routes/products.ts. Give each handler its own worker, add tests next to each handler, and have a verifier run npm test when they finish.
```

协调者为每个处理函数添加一个工作智能体，使任意两个工作智能体不会编辑同一个文件，并添加一个 `@verifier` 运行测试并审查三份 diff。

### 跨模型编码与验证

```prompt
/swarm Add retry with exponential backoff to the HTTP client in pkg/httpclient and the webhook sender in pkg/webhooks. Run the verifier on a different model than the workers, and have it check for race conditions and run go test -race ./....
```

协调者把验证者固定到第二个模型上，让不同的模型审计改动、确认既有测试没有被削弱，并运行竞态检测器。

### 并行代码库调查

```prompt
/swarm Find out why our CLI takes four seconds to start. Have three read-only workers investigate module imports, configuration loading, and plugin discovery separately, then combine their findings on the board into a ranked list of fixes.
```

协调者添加三个只读调查者，让它们向留言板发布证据并交叉核对彼此的发现，然后由协调者为你总结。

### 多包测试修复

```prompt
/swarm Run pytest across the repository, group the failing tests by package, assign one worker per broken package to fix the failures without deleting assertions, and have a verifier re-run the full suite.
```

协调者对失败进行分组，为每个包添加一个工作智能体，并在每个工作智能体报告测试通过后唤醒验证者。

* * *

## 在 Swarm、Teamwork、Boost 和子智能体之间选择

对于日常编码和快速提问，直接向默认智能体提问即可。当一项任务能从多个智能体中获益时，比较一下 Antigravity 的智能体编排器与后台子智能体：

|  | [Subagents](https://antigravity.google/docs/subagents) | [Boost（`/boost`）](https://antigravity.google/docs/boost) | Swarm（`/swarm`） | [Teamwork（`/teamwork`）](https://antigravity.google/docs/teamwork) |
| --- | --- | --- | --- | --- |
| **最适合** | 委派一项聚焦的副任务，例如代码库调研、浏览器检查或测试运行 | 需要深度推理的困难缺陷、竞态条件、算法和棘手重构 | **可清晰拆分到独立文件、包或调查轨道的广泛任务** | 多里程碑项目、仓库级迁移、模拟和深度研究 |
| **智能体如何协调** | 每个子智能体都在后台运行，并向启动它的智能体汇报 | 编排器运行迭代流水线，工作智能体实现、挑战、修复并重新验证解决方案 | **协调者把任务拆分给具名工作智能体和一个验证者，它们在一个共享留言板上交流** | 一个 `Sentinel` 和一个 `Project Orchestrator` 通过带评审关卡的里程碑计划运行专业化角色 |
| **如何启动** | 自动委派或 `@subagent` 提及 | `/boost <task>`（立即启动） | **`/swarm <task>`（立即启动）** | `/teamwork <goal>`，随后进行范围界定访谈 |
| **工作区** | 当前工作区（或按请求使用隔离分支或工作副本） | 跨隔离子智能体上下文的当前工作区 | **默认使用当前工作区，或为重叠编辑提供每个工作智能体的工作副本** | 专用项目目录（`~/teamwork_projects/{PROJECT_NAME}`），文件所有权独占 |
| **验证** | 父智能体检查子智能体的回复 | 改进工作智能体尝试破坏先前的尝试并运行真实测试，然后由编排器抽查 | **专门的 `@verifier` 工作智能体在签核前审查 diff 并运行测试** | 独立的 `Critic`、`Challenger`、`Auditor` 和 `Success Auditor` 关卡验证每个里程碑 |
| **典型时间跨度** | 数秒到数分钟 | 数秒到数小时 | **数分钟到数小时** | 数小时到数天 |
| **套餐层级** | 所有套餐 | 付费套餐 | **所有套餐** | 付费套餐 |

使用以下准则选择合适的方法：

*   **使用[子智能体](https://antigravity.google/docs/subagents)进行聚焦的后台委派**：让你的智能体委派一项自包含的副任务——例如代码库调研、浏览器验证或测试运行——同时你可以继续在主线程中工作。
*   **当问题困难而非广泛时使用 [`/boost`](https://antigravity.google/docs/boost)**：对于根因调试、竞态条件、算法优化或紧密耦合的重构，选择 `/boost`，这类问题需要让最初的尝试经历多轮挑战、修复和验证。
*   **当任务广泛且能清晰拆分时使用 `/swarm`**：当工作拆分到不同文件、包、测试套件或研究问题中成为独立部分，并且你希望具名工作智能体和验证者在一个可监控、可引导的实时留言板上协调时，选择 `/swarm`。
*   **对于长周期、多里程碑项目使用 [`/teamwork`](https://antigravity.google/docs/teamwork)**：当项目跨越数小时或数天——例如全仓库迁移、系统模拟或形式化证明——并且需要事先的范围界定访谈、专用项目目录和里程碑审计关卡时，选择 `/teamwork`。

* * *

## 后续步骤

*   [构建一个可游玩的 3D 浏览器世界](https://antigravity.google/docs/learn/build-3d-browser-world)：跟随动手实践教程，把四个并行的 `/swarm` 工作智能体与 `/browser` 验证结合起来。
*   [AI 智能体如何工作](https://antigravity.google/docs/learn/how-agents-work)：在 Learn 指南中比较单智能体、子智能体、swarm 和 Teamwork。
*   [自定义子智能体](https://antigravity.google/docs/subagents)：了解子智能体如何运行，以及如何定义自己的子智能体。
*   [Teamwork 智能体团队（`/teamwork`）](https://antigravity.google/docs/teamwork)：运行长周期的多智能体项目。
*   [Boost 深度推理（`/boost`）](https://antigravity.google/docs/boost)：把多智能体推理应用于困难问题。
*   [提及与引用](https://antigravity.google/docs/at-mentions)：直接给子智能体和 worker 发消息。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：探索 Antigravity 中的每个斜杠命令。
