---
title: "面向长时间应用开发的 harness 设计"
linkTitle: "长时应用开发的 harness"
date: 2026-03-24
originalTitle: "Harness design for long-running application development"
sourceUrl: "https://www.anthropic.com/engineering/harness-design-long-running-apps"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 多智能体, 实测评测]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。已翻译。

**内容摘要**：文章先指出长任务的两种失败：上下文填满后失去连贯、出现「context anxiety」，以及 agent 对自己的产出过度自评。作者借鉴 GAN，把生成与评估分成不同 agent，先在前端设计上用四项评分标准（设计质量、原创性、工艺、功能）加 Playwright MCP 验证，再扩展为 planner、generator、evaluator 三 agent 的全栈架构，并在每个 sprint 前让生成者与评估者协商 sprint contract。用 Opus 4.5 生成复古游戏制作器：单 agent 20 分钟、$9，完整 harness 6 小时、$200，成本超过 20 倍但成品可玩。Opus 4.6 发布后去掉 sprint 结构，把评估改为末尾单次；用于 DAW 应用的运行约 3 小时 50 分钟、$124.70。结论是 harness 中每个组件都编码了对模型不能做什么的假设，随模型升级应重新检验。

**保留理由**：给出多 agent harness（planner/generator/evaluator、sprint contract、基于文件的 agent 通信）的具体结构，以及随模型版本裁剪 harness 的成本与效果数据。

---

面向长时间应用开发的 harness 设计

过去几个月里，我一直在处理两个相互关联的问题：让 Claude 产出高质量的前端设计，以及让它无需人工干预就构建完整应用。这项工作的起点是此前在[前端设计技能](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)和[长时间运行的编程 agent harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)上的努力，我和同事通过提示词工程（prompt engineering）和 harness 设计把 Claude 的表现提升到远高于基线——但两者最终都碰到了天花板。

为了突破，我寻找了一些新的 AI 工程方法，要求它们在两个颇为不同的领域中都成立：一个由主观品味界定，另一个由可验证的正确性和可用性界定。受[生成对抗网络](https://en.wikipedia.org/wiki/Generative_adversarial_network)（Generative Adversarial Network，GAN）启发，我设计了一种由 **生成者（generator）** agent 和 **评估者（evaluator）** agent 组成的多 agent 结构。要构建一个既能可靠打分、又有品味的评估者，首先得开发一套评分标准，把「这个设计好吗？」这类主观判断变成具体、可打分的指标。

随后我把这些方法应用到长时间自主编程，沿用了此前 harness 工作中的两条经验：把构建过程分解成可处理的块，以及用结构化产物在会话之间交接上下文。最终形成的是一个三 agent 架构——规划者（planner）、生成者和评估者——它在长达数小时的自主编程会话中产出了丰富的全栈应用。

## 朴素实现为何不够

我们此前已经说明，harness 设计对长时间 agent 编程的有效性有很大影响。在早先的一次[实验](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)中，我们用一个初始化 agent 把产品规格（spec）分解成任务列表，再用一个编程 agent 逐个实现功能，然后交接产物以跨会话携带上下文。更广泛的开发者社区也得出了类似见解，例如「[Ralph Wiggum](https://ghuntley.com/ralph/)」方法用 hook 或脚本让 agent 持续处于迭代循环中。

但有些问题依然顽固。对于更复杂的任务，agent 仍会随时间推移跑偏。在拆解这个问题时，我们观察到 agent 执行这类任务时有两种常见失败模式。

第一，随着上下文窗口被填满，模型在冗长任务上容易失去连贯性（见我们关于[上下文工程](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)的文章）。有些模型还会表现出「上下文焦虑」（context anxiety），即在接近它们自认为的上下文上限时，提前开始收尾工作。上下文重置——完全清空上下文窗口并启动一个全新的 agent，再配合结构化交接来携带上一个 agent 的状态和后续步骤——可以同时解决这两个问题。

这与压缩（compaction）不同：压缩是在原位总结对话的较早部分，让同一个 agent 在缩短的历史上继续工作。压缩保留了连续性，但没有给 agent 一个全新的开始，因此上下文焦虑可能依然存在。重置提供全新的开始，代价是交接产物必须包含足够的状态，让下一个 agent 能干净地接手工作。在此前的测试中，我们发现 Claude Sonnet 4.5 表现出的上下文焦虑足够强烈，仅靠压缩不足以支撑出色的长任务表现，因此上下文重置成为 harness 设计中不可或缺的部分。这解决了核心问题，但给每次 harness 运行增加了编排复杂性、token 开销和延迟。

第二个问题我们此前没有处理，那就是自我评估。当被要求评估自己产出的工作时，agent 往往会自信地夸赞，即使对人类观察者来说质量明显平庸。这个问题在像设计这样主观的任务上尤为突出，因为不存在等同于可验证软件测试的二元检查。布局是精致还是平庸是判断问题，而 agent 给自己的作品打分时总是偏向正面。

不过，即使在有可验证结果的任务上，agent 有时也会表现出妨碍其完成任务的糟糕判断。把做事的 agent 与评判的 agent 分开，被证明是解决这个问题的有力杠杆。这种分离本身并不能立刻消除那种宽容；评估者仍然是 LLM，天然倾向于对 LLM 生成的输出宽容。但把独立的评估者调校成怀疑的态度，远比让生成者对自己的作品挑剔要可行得多；而一旦存在这种外部反馈，生成者就有了具体的迭代依据。

## 前端设计：让主观质量可以打分

我从前端设计入手实验，因为那里的自我评估问题最明显。没有任何干预时，Claude 通常倾向于安全、可预测的布局，技术上可用，但视觉上平淡无奇。

有两个洞见塑造了我为前端设计搭建的 harness。第一，美学虽然无法完全归结为一个分数——个人品味也总会不同——但可以通过编码了设计原则与偏好的评分标准来改进。「这个设计美吗？」很难稳定回答，但「它是否遵循了我们关于好设计的原则？」给了 Claude 具体的打分依据。第二，通过把前端生成与前端评分分开，我们可以形成一个反馈回路，推动生成者产出更强的结果。

基于这一点，我写了四项评分标准，在提示词中同时交给生成者和评估者 agent：

- **设计质量（Design quality）：** 设计是否像一个连贯的整体，而不是零散部件的拼凑？这里做得好，意味着色彩、字体排印、布局、图像和其他细节组合出鲜明的氛围与识别度。
- **原创性（Originality）：** 是否有自定义决策的迹象，还是模板布局、库默认样式和 AI 生成套路？人类设计师应当能看出有意的创意选择。未经修改的现成组件——或紫色渐变配白色卡片这类 AI 生成的典型痕迹——在此项不合格。
- **工艺（Craft）：** 技术执行：字体层级、间距一致性、色彩和谐、对比度。这是能力检查而非创意检查。大多数合理的实现在默认情况下都能做好；不合格意味着基本功有缺陷。
- **功能性（Functionality）：** 与美学无关的可用性。用户能否理解界面做什么、找到主要操作，并在不靠猜测的情况下完成任务？

我把设计质量和原创性的权重放在工艺和功能性之上。Claude 默认在工艺和功能性上得分已经不错，因为所需的技术能力对模型来说往往自然具备。但在设计和原创性上，Claude 常常产出最多只能算平淡的结果。这些标准明确惩罚高度通用的「AI 垃圾」（AI slop）套路，而更重地加权设计和原创性，则推动模型承担更多美学风险。

我用带有详细分数拆解的少样本示例来校准评估者。这确保评估者的判断与我的偏好一致，并减少跨迭代的分数漂移。

我在 [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) 上搭建了这个循环，这让编排保持简单。生成者 agent 首先根据用户提示词创建一个 HTML/CSS/JS 前端。我给评估者配置了 Playwright MCP，让它能直接与运行中的页面交互，然后为每项标准打分并写出详细批评。实践中，评估者会自行浏览页面，截图并仔细研究实现，然后给出评估。这些反馈回流给生成者，作为下一轮迭代的输入。每次生成我运行 5 到 15 轮迭代，每一轮通常会推动生成者朝着更有辨识度的方向走，以回应评估者的批评。由于评估者是主动浏览页面，而不是给静态截图打分，每个周期都要花真实的挂钟时间。整轮运行最长达到四小时。我还指示生成者在每次评估后做一个策略决定：如果分数走势良好，就打磨当前方向；如果这个方向行不通，就转向完全不同的美学。

在各次运行中，评估者的评分随着迭代提升，随后趋于平稳，仍有提升空间。有些生成过程逐步精进，另一些则在迭代之间出现剧烈的美学转向。

这些标准的措辞以我未完全预料到的方式影响了生成者。加入「最好的设计是博物馆级的」这类说法，把设计推向某种特定的视觉趋同，说明与标准相伴的提示词直接塑造了输出的性格。

虽然分数总体上随迭代提升，但趋势并不总是干净的线性关系。后期的实现整体上往往更好，但我经常看到自己更喜欢中间某一轮而不是最后一轮的情况。实现复杂度也倾向于在轮次间上升，因为生成者会为回应评估者反馈而采用更宏大的方案。即使在第一轮，输出也明显好于完全不加提示的基线，说明这些标准和相关语言本身就在任何评估者反馈带来进一步改进之前，把模型引离了通用默认值。

有一个值得注意的例子：我让模型为一个荷兰艺术博物馆创建网站。到第九轮迭代时，它为一座虚构博物馆产出了一个干净、深色主题的落地页。页面视觉上很精致，但基本符合我的预期。然后在第十个周期，它完全抛弃了原有方案，把网站重新构想为一种空间体验：一个用 CSS 透视渲染的棋盘格地板 3D 房间，画作以自由位置挂在墙上，画廊房间之间靠门洞导航，而不是滚动或点击。这是一种我从未在单次生成中见过的创意飞跃。

[视频：生成结果演示（荷兰艺术博物馆网站）](https://assets.claude.com/9877febd34432f7f582aecd0023b951223605c6a.mp4)

[](https://assets.claude.com/9877febd34432f7f582aecd0023b951223605c6a.mp4)

## 扩展到全栈编程

带着这些发现，我把这种受 GAN 启发的模式应用到全栈开发。生成者—评估者循环自然对应到软件开发生命周期，其中代码审查和 QA 与设计评估者承担相同的结构性角色。

### 架构

在早先的[长时间运行 harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)中，我们通过一个初始化 agent、一个逐个实现功能的编程 agent，以及会话之间的上下文重置，解决了连贯的多会话编程。上下文重置是一个关键解锁：该 harness 使用的是 Sonnet 4.5，它表现出前面提到的「上下文焦虑」倾向。搭出一个能很好跨上下文重置工作的 harness，是让模型持续专注于任务的关键。Opus 4.5 基本自行消除了这种行为，因此我能够把这个 harness 中的上下文重置完全去掉。各 agent 在整个构建过程中作为一个连续会话运行，由 [Claude Agent SDK](https://platform.claude.com/docs/en/agent-sdk/overview) 的自动压缩处理上下文增长。

在这项工作中，我以原 harness 为基础，构建了一个三 agent 系统，每个 agent 针对我在此前运行中观察到的某个具体缺口。该系统包含以下 agent 角色：

**规划者（Planner）：** 我们此前的长时间运行 harness 要求用户预先提供详细规格。我想把这一步自动化，于是创建了一个规划者 agent，它接收一两句到四句的简单提示词，将其扩展为完整的产品规格。我提示它要胸怀大志地规划范围，并把重点放在产品上下文和高层技术设计上，而不是详细的技术实现。这种强调源于一个担忧：如果规划者试图预先规定细粒度的技术细节并出了错，规格中的错误会级联到下游实现。似乎更聪明的做法是约束 agent 要交付的成果，让它们在工作中自己找出路径。我还让规划者寻找把 AI 功能编织进产品规格的机会。（示例见文末附录。）

**生成者（Generator）：** 早先 harness 中一次做一个功能的做法在范围管理上效果很好。我在这里采用了类似的模型，指示生成者在 sprint 中工作，每次从规格中取一个功能。每个 sprint 都用 React、Vite、FastAPI 和 SQLite（后来是 PostgreSQL）技术栈实现应用，并指示生成者在每个 sprint 结束时自评，然后再交给 QA。它还有 git 用于版本控制。

**评估者（Evaluator）：** 早先 harness 产出的应用往往看起来很出彩，但真正使用时仍有真实缺陷。为了抓住这些，评估者使用 Playwright MCP，像用户那样点击运行中的应用，测试 UI 功能、API 端点和数据库状态。然后它根据发现的缺陷和一套仿照前端实验的标准为每个 sprint 打分，这些标准在此调整为覆盖产品深度、功能性、视觉设计和代码质量。每项标准都有硬性阈值，任何一项低于阈值，该 sprint 就失败，生成者会收到关于哪里出错的详细反馈。

在每个 sprint 之前，生成者和评估者协商一份 sprint 契约：在写任何代码之前，就先就「这个工作块做到什么算完成」达成一致。之所以有这一步，是因为产品规格有意保持在高层次，我希望有一个环节来弥合用户故事与可测试实现之间的差距。生成者提出它将构建什么以及如何验证成功，评估者审查该提案，以确保生成者在构建正确的东西。双方反复迭代直到达成一致。

沟通通过文件完成：一个 agent 写文件，另一个 agent 读取它，并在该文件内作答，或用一个新文件回答、再由前一个 agent 读取。然后生成者依照约定的契约进行构建，再把工作交给 QA。这样既让工作忠实于规格，又不会过早过度规定实现。

### 运行 harness

这个 harness 的第一个版本，我用了 Claude Opus 4.5，把用户提示词分别跑在完整 harness 和单 agent 系统上作对比。之所以用 Opus 4.5，是因为我开始这些实验时它是我们最强的编程模型。

我写了下面这个提示词来生成一个复古电子游戏制作器：

> *Create a 2D retro game maker with features including a level editor, sprite editor, entity behaviors, and a playable test mode.*（译注：意为「创建一个 2D 复古游戏制作器，功能包括关卡编辑器、精灵编辑器、实体行为和可玩的测试模式。」）

下表展示了 harness 类型、运行时长和总成本。

| Harness | 时长 | 成本 |
| :- | :- | :- |
| Solo | 20 min | $9 |
| 完整 harness | 6 hr | $200 |

这个 harness 的成本高出 20 倍以上，但输出质量的差别立刻就能看出来。

我期待的界面是：能构建一个关卡及其组成部分（精灵、实体、瓦片布局），然后点播放来实际游玩该关卡。我先打开 solo 运行的输出，初始应用看起来符合这些预期。

然而在我点击浏览时，问题开始浮现。布局浪费空间，固定高度的面板让视口大部分空着。工作流很僵硬。尝试填充关卡时，它提示我先创建精灵和实体，但 UI 中没有任何东西引导我按这个顺序操作。更关键的是，游戏本身是坏的。我的实体出现在屏幕上，但没有任何东西响应输入。深入代码后发现，实体定义与游戏运行时之间的连接断掉了，而界面上没有任何迹象表明问题在哪。

![](images/img-01-c9206f.webp)

打开 solo harness 所创建应用时的初始界面。

![](images/img-02-2efcc8.webp)

在 solo harness 生成的精灵编辑器中创建精灵

![](images/img-03-c353f6.webp)

尝试游玩我创建的关卡但失败了

评估 solo 运行之后，我把注意力转向 harness 运行。这次运行从同一句提示词开始，但规划者这一步把它扩展成一份 16 个功能的规格，分布在十个 sprint 中。它远远超出了 solo 运行所尝试的范围。除了核心编辑器和游玩模式，规格还要求精灵动画系统、行为模板、音效与音乐、AI 辅助的精灵生成器和关卡设计器，以及带可分享链接的游戏导出。我把我们的[前端设计技能](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md)交给了规划者，它读取并用于在规格中为应用创建一套视觉设计语言。每个 sprint，生成者和评估者都会协商一份契约，界定该 sprint 的具体实现细节，以及用于验证完成的可测试行为。

这个应用立刻显得比 solo 运行更精致、更流畅。画布使用完整视口，面板尺寸合理，界面有一致的视觉识别，并延续了规格中的设计方向。solo 运行中我看到的一些笨拙之处确实还在——工作流仍未清楚表明你应该在尝试填充关卡之前先构建精灵和实体，我只能自己摸索出来。这读起来像是基础模型产品直觉上的缺口，而不是 harness 被设计来解决的问题，不过它确实提示了 harness 内部针对性迭代可以进一步改进输出质量的地方。

在各个编辑器中操作时，新运行相对 solo 的优势变得更明显。精灵编辑器更丰富、功能更完整，工具面板更清爽，取色器更好，缩放控件更易用。

因为我让规划者在规格中编织 AI 功能，这个应用还内置了 Claude 集成，让我能通过提示词生成游戏的不同部分。这明显加快了工作流。

![](images/img-04-47165f.webp)

初始界面：在用完整 harness 构建的应用中创建新游戏

![](images/img-05-483f14.webp)

精灵编辑器感觉更清爽、更易用

![](images/img-06-ecc127.webp)

使用内置 AI 功能生成关卡

![](images/img-07-1d61f7.webp)

使用内置 AI 功能生成关卡

![](images/img-08-d764aa.webp)

游玩我生成的游戏

最大的差别在游玩模式。我确实能移动我的实体并游玩游戏。物理有些粗糙——我的角色跳上平台后最终与平台重叠，直觉上感觉不对——但核心功能是有效的，而 solo 运行没能做到。移动了一会儿之后，我确实遇到了 AI 构建游戏关卡的一些局限。有一堵大墙我跳不过去，于是卡住了。这说明还有一些常识性改进和边界情况，harness 可以处理以进一步改进应用。

通读日志可以清楚看到，评估者让实现始终符合规格。每个 sprint，它都会走查 sprint 契约的测试标准，并通过 Playwright 操作运行中的应用，对任何偏离预期行为的地方提交缺陷。契约很细——仅 Sprint 3 就有 27 条标准覆盖关卡编辑器——评估者的发现足够具体，无需额外调查就能采取行动。下表展示了我们的评估者发现的几个问题示例：

| 契约标准 | 评估者发现 |
| :- | :- |
| 矩形填充工具允许点击拖拽，用选中的瓦片填充矩形区域 | **FAIL** — 该工具只在拖拽起点/终点放置瓦片，而不是填充整个区域。`fillRectangle` 函数存在，但没有在 mouseUp 时被正确触发。 |
| 用户可以选择并删除已放置的实体生成点 | **FAIL** — `LevelEditor.tsx:892` 处的 Delete 按键处理器要求同时设置 `selection` 和 `selectedEntityId`，但点击实体只会设置 `selectedEntityId`。条件应为 `selection \|\| (selectedEntityId && activeLayer === 'entity')`。 |
| 用户可以通过 API 重新排序动画帧 | **FAIL** — `PUT /frames/reorder` 路由定义在 `/{frame_id}` 路由之后。FastAPI 把 'r`eorder`' 当作 frame\_id 整数并返回 422：「unable to parse string as an integer.」（译注：意为「无法把字符串解析为整数。」） |

让评估者达到这个水平需要下功夫。开箱即用的 Claude 是个糟糕的 QA agent。在早期运行中，我看着它识别出真实问题，然后说服自己这些问题不算大事，照样批准了工作。它还倾向于表面测试，而不是探查边界情况，因此更隐蔽的缺陷经常漏过。调校循环是：读评估者的日志，找到它的判断与我不同的例子，然后更新 QA 提示词来解决这些问题。经过好几轮这样的开发循环，评估者的打分方式才让我觉得合理。即便如此，harness 的输出仍显示出模型 QA 能力的局限：小的布局问题、在某些地方感觉不直观的交互，以及评估者没有彻底操作过的更深层嵌套功能中未被发现的缺陷。通过进一步调校，显然还有更多验证空间可以争取。但与 solo 运行中应用的核心功能根本不能用相比，这次的提升是显而易见的。

### 迭代 harness

第一组 harness 结果令人鼓舞，但它也笨重、缓慢且昂贵。合乎逻辑的下一步是找到简化 harness 而不降低性能的办法。这部分出于常识，部分源于一条更普遍的原则：harness 中的每个组件都编码了对模型无法独立完成什么的假设，而这些假设值得做压力测试，既因为它们可能不正确，也因为随着模型进步它们会很快过时。我们的博客文章[构建有效的 agent](https://www.anthropic.com/research/building-effective-agents)把这一基本思想表述为「找到尽可能简单的方案，只在需要时才增加复杂度」，这是一个对任何维护 agent harness 的人都反复出现的模式。

在我第一次尝试简化时，我把 harness 大幅削减，并试了几个有创意的新想法，但没能复现原版的性能。也变得难以分辨 harness 设计中哪些部分真正在承重，以及以何种方式承重。基于那次经验，我转向更有条理的方法：每次移除一个组件，并审视它对最终结果的影响。

在我进行这些迭代周期时，我们还发布了 Opus 4.6，这为降低 harness 复杂度提供了进一步动力。有充分理由预期 4.6 需要的脚手架比 4.5 少。用我们[发布博客](https://www.anthropic.com/news/claude-opus-4-6)的话说：「[Opus 4.6] 规划得更仔细，能更长时间维持 agent 任务，在更大的代码库中更可靠地运作，并有更好的代码审查和调试能力来发现自己的错误。」它在长上下文检索上也有大幅改进。这些都是 harness 当初为补足而构建的能力。

### 去掉 sprint 结构

我从完全去掉 sprint 结构开始。sprint 结构曾帮助把工作分解成块，让模型连贯地工作。鉴于 Opus 4.6 的改进，有充分理由相信模型可以原生处理这项工作，无需这类分解。

我保留了规划者和评估者，因为两者都继续带来明显价值。没有规划者，生成者的范围会缩水：拿到原始提示词，它会不先规划工作就开始构建，最终造出的应用功能不如规划者规划得丰富。

去掉 sprint 结构后，我把评估者改成在运行末尾做单次评估，而不是每个 sprint 打分。由于模型能力强了很多，评估者在某些运行中的承重程度发生了变化，其有用性取决于任务相对于模型能可靠独立完成的范围落在哪里。在 4.5 上，这条边界很近：我们的构建处在生成者单独能做好的边缘，评估者在整个构建中抓到了有意义的问题。在 4.6 上，模型的原始能力提升了，边界向外移动。过去需要评估者检查才能连贯实现的任务，现在往往已落在生成者能独立做好的范围内，对于这个范围内的任务，评估者成了不必要的开销。但对于构建中仍处于生成者能力边缘的部分，评估者继续带来实实在在的提升。

实际含义是，评估者不是一个固定的是或否决定。当任务超出当前模型能可靠独立完成的范围时，它值得这份成本。

在结构简化的同时，我还增加了提示词来改进 harness 把 AI 功能构建进每个应用的方式，具体是让生成者构建一个能通过工具驱动应用自身功能的合格 agent。这花了真正的迭代，因为相关知识足够新，Claude 的训练数据对它的覆盖很薄。但经过足够的调校，生成者能正确地构建 agent 了。

### 更新后 harness 的结果

为了检验更新后的 harness，我用下面的提示词生成一个数字音频工作站（DAW），这是一个用于作曲、录音和混音的音乐制作程序：

> *Build a fully featured DAW in the browser using the Web Audio API.*（译注：意为「用 Web Audio API 在浏览器中构建一个功能齐全的 DAW。」）

这次运行仍然漫长且昂贵，大约 4 小时，token 成本 $124。

大部分时间花在构建者上，它在没有 Opus 4.5 所需的那套 sprint 分解的情况下，连贯运行了两个多小时。

| Agent 与阶段 | 时长 | 成本 |
| :- | :- | :- |
| 规划者 | 4.7 min | $0.46 |
| 构建（第 1 轮） | 2 hr 7 min | $71.08 |
| QA（第 1 轮） | 8.8 min | $3.24 |
| 构建（第 2 轮） | 1 hr 2 min | $36.89 |
| QA（第 2 轮） | 6.8 min | $3.09 |
| 构建（第 3 轮） | 10.9 min | $5.88 |
| QA（第 3 轮） | 9.6 min | $4.06 |
| **V2 harness 总计** | **3 hr 50 min** | **$124.70** |

与之前的 harness 一样，规划者把单行提示词扩展成了完整规格。从日志中可以看到，生成者模型很好地规划了应用和 agent 设计，把 agent 接好，并在交给 QA 之前做了测试。

话虽如此，QA agent 仍然抓到了真实缺口。它在第一轮反馈中指出：

> 这是一个很强的应用，设计还原度出色，AI agent 扎实，后端也不错。主要失败点是功能完整性——虽然应用看起来很出彩且 AI 集成运作良好，但有若干核心 DAW 功能只是展示性的，缺乏交互深度：片段不能在时间线上拖拽/移动，没有乐器 UI 面板（合成器旋钮、鼓垫），也没有可视化效果编辑器（EQ 曲线、压缩器表）。这些不是边缘情况——它们是让 DAW 可用的核心交互，而规格明确要求了它们。

在第二轮反馈中，它再次抓到了几处功能缺口：

> 剩余缺口：
> - 音频录制仍是占位实现（按钮能切换，但没有麦克风采集）
> - 边缘拖拽调整片段大小和片段拆分未实现
> - 效果可视化是数字滑块，不是图形化的（没有 EQ 曲线）

生成者自行其是时仍容易漏掉细节或把功能做成占位实现，而 QA 仍在抓出这些最后一公里的问题交给生成者修复方面增加了价值。

根据提示词，我期待的是一个能创建旋律、和声和鼓点模式、把它们编排成一首歌，并在过程中得到集成 agent 帮助的程序。下面的视频展示了结果。

[视频：生成结果演示（音乐制作应用）](https://assets.claude.com/555910f9adb3938734940224e7a6f4c7cbbbd8f2.mp4)

[](https://assets.claude.com/555910f9adb3938734940224e7a6f4c7cbbbd8f2.mp4)

这个应用远算不上专业的音乐制作程序，agent 的歌曲创作能力显然也还有很多改进空间。此外，Claude 实际上听不到声音，这使得 QA 反馈回路在音乐品味方面效果较差。

但最终的应用具备了功能型音乐制作程序的所有核心部件：在浏览器中运行的编曲视图、混音器和走带控制。除此之外，我能够完全通过提示词拼出一小段歌曲：agent 设定速度和调性，铺下旋律，构建鼓轨，调整混音电平，并加上混响。歌曲创作的核心原语都在，agent 可以自主驱动它们，用工具端到端地做出一个简单的作品。可以说它还没达到完美音准——但它正在接近。

## 接下来是什么

随着模型持续改进，我们大致可以预期它们能工作更长时间、处理更复杂的任务。在某些情况下，这意味着围绕模型的脚手架随时间变得不那么重要，开发者可以等下一个模型，看某些问题自行解决。另一方面，模型越好，开发 harness 的空间就越大，去完成超出模型基线能力的复杂任务。

基于这一点，有几条来自这项工作的经验值得沿用。始终好的做法是：拿你正在针对的模型做实验，阅读它在真实问题上的轨迹，并调校其表现以达到你想要的结果。处理更复杂的任务时，有时通过分解任务、为问题的每个方面应用专门的 agent，就能获得提升空间。而当新模型发布时，通行的好做法是重新审视 harness，剥掉不再对性能承重的部分，并添加新部分以实现此前不可能达到的更强能力。

从这项工作中，我的信念是：有趣的 harness 组合空间不会随着模型改进而缩小。相反，它会移动，而 AI 工程师的有趣工作就是不断寻找下一个新颖的组合。

## 附录

规划者 agent 生成的示例计划。

```
RetroForge - 2D Retro Game Maker

Overview
RetroForge is a web-based creative studio for designing and building 2D retro-style video games. It combines the nostalgic charm of classic 8-bit and 16-bit game aesthetics with modern, intuitive editing tools—enabling anyone from hobbyist creators to indie developers to bring their game ideas to life without writing traditional code.

The platform provides four integrated creative modules: a tile-based Level Editor for designing game worlds, a pixel-art Sprite Editor for crafting visual assets, a visual Entity Behavior system for defining game logic, and an instant Playable Test Mode for real-time gameplay testing. By weaving AI assistance throughout (powered by Claude), RetroForge accelerates the creative process—helping users generate sprites, design levels, and configure behaviors through natural language interaction.

RetroForge targets creators who love retro gaming aesthetics but want modern conveniences. Whether recreating the platformers, RPGs, or action games of their childhood, or inventing entirely new experiences within retro constraints, users can prototype rapidly, iterate visually, and share their creations with others.

Features
1. Project Dashboard & Management
The Project Dashboard is the home base for all creative work in RetroForge. Users need a clear, organized way to manage their game projects—creating new ones, returning to works-in-progress, and understanding what each project contains at a glance.

User Stories: As a user, I want to:

- Create a new game project with a name and description, so that I can begin designing my game
- See all my existing projects displayed as visual cards showing the project name, last modified date, and a thumbnail preview, so that I can quickly find and continue my work
- Open any project to enter the full game editor workspace, so that I can work on my game
- Delete projects I no longer need, with a confirmation dialog to prevent accidents, so that I can keep my workspace organized
- Duplicate an existing project as a starting point for a new game, so that I can reuse my previous work

Project Data Model: Each project contains:

Project metadata (name, description, created/modified timestamps)
Canvas settings (resolution: e.g., 256x224, 320x240, or 160x144)
Tile size configuration (8x8, 16x16, or 32x32 pixels)
Color palette selection 
All associated sprites, tilesets, levels, and entity definitions

...
```

## 致谢

特别感谢 Mike Krieger、Michael Agaby、Justin Young、Jeremy Hadfield、David Hershey、Julius Tarng、Xiaoyi Zhang、Barry Zhang、Orowa Sidker、Michael Tingley、Ibrahim Madha、Martina Long 和 Canyon Robbins 对这项工作的贡献。

也感谢 Jake Eaton、Alyssa Leonard 和 Stef Sequeira 帮助打磨这篇文章。
