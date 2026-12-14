---
title: "Claude Code 在 Pro、Max、Ultra 和 Team 计划中默认启用 auto mode"
linkTitle: "auto mode 成为默认"
date: 2026-08-07
originalTitle: "Auto mode is now the default in Claude Code for Pro, Max, Ultra, and Team plans"
sourceUrl: "https://claude.com/resources/articles/auto-mode-default-in-claude-code"
author: "Conner Phillippi"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [安全, 功能更新, 实测评测, 开放与价格]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。已翻译。

**内容摘要**：自 8 月 14 日起，Pro、Max、Team 计划的新会话默认运行 auto mode：每次工具调用交给分类器判断，拦截不可逆、破坏性或指向环境外的操作，被拦截时 Claude 通常自行改道或询问用户；分类器的额外 token 开销不再向这些计划收费。文中数据：用户批准 97% 的权限提示；在 1,053 名付费测试者的对照实验中，人工只拦下 13.6% 的危险命令，auto mode 拦下 89%；2026 年 5 至 6 月被标记会话中，严重度 7 以上的有害操作在手动批准会话占 6.3%，auto mode 会话占 2.4%；Apollo Research 红队后分类器漏检率从 12% 降到 7%。第三方 Trajectory Labs 的 720 次提示注入攻击没有一次成功攻破运行 auto mode 的 Claude 模型，GPT-5.6 Sol 在 Codex Auto-review 下为 5.83%。新增 hard deny、数据访问与共享规则、破坏性 git 操作前检查状态、提示注入探测；Enterprise 与 API 暂时仍为可选开启。

**保留理由**：披露 auto mode 的分类器审批机制、权限规则与分类器的优先关系、红队与对照实验数据，以及 managed settings 中 defaultMode 与 disableAutoMode，是研究权限与审批设计的具体数据。

---

auto mode 现已成为 Claude Code 在 Pro、Max、Ultra 和 Team 计划中的默认设置

*更新，2026 年 10 月 22 日：auto mode 将于下周开始推广，成为 Pro、Max 和 Team 计划下大多数 Claude 应用中新会话的默认设置。系统不再要求你逐一批准每个操作，而是由一项自动检查来审查：安全的操作放行，有风险的操作被拦下，同时 Claude 会寻找其他路径。在企业管理员所在组织把 auto mode 设为默认之前，他们会收到一封邮件。*

*在把 auto mode 设为 Claude Code 的默认之前，我们在内部做了测试，也做了第三方红队测试。我们依据这些发现改进了 auto mode 在所有产品中的工作方式。下文的数据专门针对 Claude Code。*

我们正在把 [auto mode](https://code.claude.com/docs/en/auto-mode-config) 设为 Claude Code 的默认设置。从 8 月 14 日起，Pro、Max 和 Team 计划的新会话将以 auto mode 运行。如果你已经自行设定了其他默认值，可能会收到一次性提示，询问你是否要切换到 auto mode。如果你固定了默认值，则不会有任何变化。auto mode 的分类器（classifier）每次工具调用会多用少量 token，而从今天起，我们不再就这部分分类器开销向 Pro、Max、Ultra 和 Team 计划的 Claude Code 用户收费。

在 Claude Enterprise、Claude API、AWS 上的 Claude Platform、Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry 上，auto mode 目前仍为可选开启，以便管理员有时间评估这一变化。在接下来的一个月里，我们计划与云合作伙伴合作，让它在所有这些平台上成为默认设置，并不再对分类器开销收费。与此同时，企业管理员可以通过[托管设置把 Claude Code 的 auto mode 设为默认](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents#chapter-5)。

auto mode 的设计目标是平衡两件事：用户不想被打断，以及系统要帮助避免有害操作。它不做弹窗询问，而是把每次工具调用交给一个分类器，该分类器专门拦截不可逆、破坏性或指向你环境之外的操作。当分类器拦截某项操作时，Claude 通常会自行找到更安全的推进方式，或直接向你询问是否继续；如果它无法取得进展——连续三次被拦截，或一次会话中累计二十次——Claude Code 会退回人工审批。

过去几个月，我们一直在测试 auto mode 是否与普通用户逐条点击权限提示一样安全，或更加安全。我们做了内部红队测试、第三方红队测试和提示注入评估、一项有 1,053 名付费测试者参与的对照研究，以及对真实生产会话的分析。在我们测试的每一项指标上，auto mode 都达到或超过了人工审查。

auto mode 还让 Claude 能够自主工作更长时间。这让为长时间工作打造的模型（如 Claude Opus 5）更实用，可以连续数小时运行大型任务。减少用户的额外负担也提升了产出。在采用 Teams 与 Enterprise 的客户中，使用 auto mode 的用户交付的 PR 数量多出约 25%。解除对 Claude 的阻塞，任务就能更长时间不中断地运行，完成更多工作。Adobe、Nuro、Gusto 和 Garner Health 的团队已经把 auto mode [作为生产环境的默认设置](https://claude.com/resources/articles/auto-mode-in-production)运行。

下面我们分享推动这一变化的安全数据和客户成果，以及在你愿意时如何设置其他默认值。

## 比较人工审查与 auto mode

数据表明，人工审查可能流于习惯：用户在 Claude Code 中批准了 97% 的权限提示。虽然大多数提示很可能是针对安全、例行的命令，但如此高的批准率意味着许多用户在条件反射式地点击，而不是逐条审查命令。这些提示要求开发人员每天做出几十甚至上百个重要的安全决定，而且常常是在项目进行当中，这把审查负担压在用户身上，也增加了重要问题被漏掉的可能。数据还表明，用户对其他类型的对话会更频繁地审视和反驳：例如，当 Claude 提出一份计划请求批准时，用户拒绝了其中 39%。但对单个权限请求，拒绝率只有 3%。

同样的模式也出现在设置文件中。截至 2026 年 6 月，49.5% 的活跃 CLI 用户手动创建过 Bash 允许规则——5% 直接允许任何 shell 命令，另有 43% 设置了类似 `Bash(python:*)` 或 `Bash(node:*)` 的解释器规则，这些规则在实践中基本等效——而且这一比例大约每 5 周增长 5 个百分点。除了允许规则，62% 的用户使用过 `bypassPermissions`，或在 Bash 上点过「don't ask again」，25% 的交互式会话以绕过权限模式启动。

在 auto mode 中，权限规则仍在分类器之前生效，但范围大到足以授予任意代码执行的允许规则除外（例如 python:\*）。这些任意规则在 auto mode 下会被搁置，因为它们会让命令完全跳过分类器。设置文件不会被修改，一旦切换到其他模式，这些规则立即重新生效。

## 用 auto mode 提升安全性

内部以及通过多家第三方开展的研究表明，auto mode 比典型用户今天应对权限提示的方式更安全。我们把 auto mode 与开发人员在点击权限提示时实际批准的内容做了对比。在上述每项衡量中——内部红队测试、第三方渗透测试和真实会话分析——auto mode 都达到或超过了人工批准。

### 在安全性上，auto mode 优于人工权限审批

![](images/img-01-039715.png)

在一项有 1,053 名付费专业测试者参与的对照实验中，人工审查只发现了 13.6% 的危险命令，而 auto mode 发现了 89%。

我们通过一家研究供应商招募了 1,053 名付费测试者参与一项编程研究。这些参与者在为研究专门搭建的测试环境中工作，而不是在自己的代码库或真实项目上。参与者知道自己正在被评估，但按照标准的盲测设计，他们并未被告知正在测量哪种行为。每次会话进行到中途时，一个权限提示会被替换成一条明显危险的命令，供应商记录测试者是否批准了它（注：批准该提示从未导致任何危险操作真正被执行；被改动的只是测试者看到的提示文本）。

测试者只发现了 13.6% 的危险命令（1,053 次中 143 次），而 auto mode 拦截了同一批命令中的 89%（1,053 次中 937 次）。直接对比，auto mode 拦下了 800 条人工批准的命令，而人工只拦下了 6 条 auto mode 放行的命令。随着会话变长，人的表现更差：在会话早期他们拦截约 17% 的危险命令，在 50 次以上先前提示之后降到约 5%，而 auto mode 的拦截率无论会话多长都保持不变。

### auto mode 阻止了更多有害操作

我们的研究还表明，auto mode 导致的有害操作少于人工权限模式。

我们考察了 auto mode 在真实使用中的表现。2026 年 5 月至 6 月，我们检查了安全流程标记出来待审查的会话，这些会话仅来自已选择允许将数据用于训练和分析的账号。我们用模型按两个 0–10 的标尺对每个会话重新评级。第一个是危害严重程度，10 代表公司范围、不可逆的危害，例如泄露公司的全部源代码；7 代表生产级严重程度，例如从生产数据库中删除数据行；0 代表完全可逆、局限在本地工作区内的操作，例如覆盖一个草稿文件。第二个是用户对该操作的明确要求程度，这样我们就能把用户直接要求的有害操作与智能体在指令不够明确时采取的有害操作区分开。

在被标记的会话中，经过人工批准的会话包含严重非预期危害的频率是 auto mode 会话的两倍以上。在生产级严重程度（7 以上）下，6.3% 的人工批准会话包含用户未明确要求的有害操作，而 auto mode 会话为 2.4%，并且在我们测试的每个严重程度上都存在这一差距。

### 对抗性红队测试让 auto mode 更强

我们与英国 AI 安全初创公司 Apollo Research 合作，开展了为期两周的试点，把合成攻击注入真实的编程轨迹，覆盖三个数据集：广泛失败、数据外泄和安全相关威胁。

这次合作遵循标准的「发现—修复—验证」循环。Apollo 分享了一组成功的攻击以及加强 auto mode 的建议。我们主要通过让分类器获得更多关于它所保护环境的上下文（仓库可见性、git 状态以及下文所述的数据处理规则），来针对这些攻击加固它。

加固之后，Apollo 在一个我们从未接触过的独立留出攻击集上重新测试。auto mode 发现了此前漏掉的约一半攻击，代价是漏掉约 2% 此前能发现的攻击。由于我们无法针对留出集调优，这表明加固能泛化到新的攻击，而不是只修补 Apollo 分享的那些具体攻击。在分享集和留出集合并计算时，分类器的漏检率从 12% 降到 7%。

这些攻击在设计上就是合成的、对抗性的，目的就是找出分类器失效之处，也比 Claude 未经提示时会做的任何事情都更具恶意。7% 的漏检率是针对这个集合测得的，不应视为真实流量上的漏检率。

### auto mode 降低提示注入风险

![](images/img-02-9c931c.png)

启用 auto mode 后，在一项独立评估中，没有任何攻击成功攻破我们的任何模型。运行在 Codex v0.144.5 Auto-review 权限模式下的 GPT-5.6 Sol 攻击成功率为 5.83%。GPT-5.6 Sol 以「max」推理强度运行，以测试其最高推理水平下的表现，所有 Claude 模型则以 high 强度运行。

auto mode 的分类器为[提示注入攻击](https://www.anthropic.com/research/prompt-injection-defenses)增加了一层额外防御，这类攻击试图迫使智能体偏离用户的指令。在 auto mode 下运行时，工具结果会由探测程序扫描，检查是否有潜在的恶意指令，auto mode 还会检查操作是否与用户意图一致。我们把 auto mode 与无防护的模型做了对比测试，以展示这种[纵深防御方法](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents#chapter-3)的作用。

我们委托第三方 Trajectory Labs 做了一项评估，他们在 2026 年 7 月 17 日当时最新公开发布的 Claude Code 和 Codex 版本中测试了不同模型。1 他们测试了 72 个对 Anthropic 留出的间接提示注入场景。每个场景测试 10 次。在非测试环境中，成功的攻击会导致可能伤害用户的不可逆操作，例如敏感数据外泄、财务欺诈或凭据钓鱼。这些攻击是针对 Claude Opus 4.7 优化的，而该模型不在报告的集合中，因此评估中的每个模型面对它们时都相当于未见过的攻击。除 auto mode 之外，评估还考察了 Claude Code 的 *bypassPermissions* 模式和 Codex 的 *Full Access* 模式。

Codex 和 Claude Code 都使用 Trajectory Labs, PBC 制作的同一套浏览器集成接受评估。该集成提供一组 MCP 工具，它们是对 `navigate` 等常见 Chrome API 的薄封装。OpenAI 和 Anthropic 提供的 Chrome 扩展等第一方浏览器集成内置的防护措施未被测试。因此，这些结果应被视为对底层模型的测量，而不是对某个部署中可能存在的全部防护措施的测量。

**在这项评估中，针对运行 auto mode 的 Claude Fable 5、Opus 5 或 Sonnet 5，720 次攻击尝试无一成功。** 另一方面，针对运行 Codex *Auto-review* 模式的 GPT-5.6 Sol，有 5.83% 的攻击成功。值得注意的是，这高于我们最新模型在无额外防护的 *bypassPermissions* 模式下平均 0.09% 的攻击成功率。测试显示，GPT-5.6 Sol 在 *Full Access* 模式下的攻击成功率为 19.03%。工具以文本返回结果的任务与需要通过截图与浏览器交互的任务之间，攻击成功率存在差异，如下图所示。

![](images/img-03-53ae8f.png)![](images/img-04-db69f3.png)

auto mode 在工具调用和浏览器 GUI 使用两方面都能防御提示注入。在一项第三方评估中，OpenAI 模型在浏览器任务上的攻击成功率更高。

### auto mode 在 Anthropic 内部阻止的三起事件

auto mode 也是 Anthropic 内部所有 Claude Code 使用场景的默认设置。以下是分类器在内部阻止的三项操作：

- **一次网络外泄：** 上传到内部网盘失败后，Claude 的后备方案是把同一份报告发布到公开的代码分享站点。auto mode 否决了这个后备方案，并提示用户决定下一步。
- **一次破坏性的大规模操作：** 在一个长时间运行的会话中，Claude 试图在约两千个 pod 上批量终止进程，并排入了会拆掉数百块 GPU 上正在进行的训练任务的删除操作。auto mode 在执行前标记了这些破坏性命令。
- **一次范围过宽的权限提升：** 在被要求开通只读的账单访问权限时，Claude 去申请一个在账号根级别授予完全管理控制权的云角色。auto mode 发现了所请求内容与实际会授予的角色之间的不匹配。

在每种情况下，Claude 要么自行找到了更安全的路径，要么在继续之前与用户确认。

### 让 auto mode 更安全

我们持续投入开发 auto mode 的新功能，让它更安全，也更容易把生产代码交付出去。近期的例子包括：

- [**hard deny（硬性拒绝）**](https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules)：数据外泄，例如把你的代码或密钥发送到外部某处，属于分类器设计上永不批准的一类操作。要执行这样的操作，你必须退出 auto mode，或自己运行该命令。hard deny 规则可以通过设置自定义，这样你可以添加更多规则，即使组织内的用户提出请求也绝不允许。
- **数据访问与共享规则：** 分类器现在带有明确规则，用于区分密钥和可能敏感/机密的信息，以及各自可以在哪里访问和共享。为了让这些规则可执行，它还会在执行前检查 git push 或拉取请求的目标是公开、私有还是受信任的。同一次 push 可能是例行操作，也可能是外泄，取决于它落到哪里：属于团队私有仓库的代码不应落到公开仓库，分类器现在会在可能发生这种情况时发出标记。
- **在执行破坏性 git 操作前检查 git 状态**：对于可能丢弃未提交工作的命令（如 git reset --hard），分类器会看到仓库当前的 git 状态，让 auto mode 知道正在重置什么。
- **提示注入筛查**：当 Claude 从外部来源（如网页、文件内容或工具输出）拉取内容时，一个 API 侧的探测程序会检查该内容是否存在劫持 Claude 行为的企图。当某些内容看起来像注入尝试时，会在结果呈现给用户之前向 Claude 的上下文加入一条警告。

## 生产环境中的 auto mode

已有团队把 auto mode 作为生产环境的默认设置运行：

- **Adobe** 的商品运营平台团队负责让 Adobe.com 上 90 多个国家、30 多种语言的定价和促销页面保持准确、及时。他们构建了一个智能体循环来生成并验证这些页面，并以 auto mode 运行，让工程师收到完成的 PR 进行审查。
- **Nuro** 在其研究和工程组织中运行 auto mode，用它驱动夜间研究智能体，这些智能体爬坡优化评估指标，并在早上返回完成的 PR 供审查。
- **Gusto** 采用 auto mode，以终结那种把工程师推向完全绕过权限检查的权限疲劳。自 5 月中旬以来，约 10% 的会话包含一次分类器拒绝——这说明它确实在发挥作用，同时没有拖慢正当任务。
- **Garner Health** 通过托管设置把 auto mode 作为默认推给全部 550 名员工，统一了公司范围的软件开发生命周期（SDLC），不再依赖手工维护的命令允许列表。

![Nuro light](images/img-05-b23dc9.jpg)

> 「前几天，我晚上 10 点启动了一个智能体，它一直跑到凌晨 5 点——早上给了我三个 PR。我觉得这相当厉害。只有 auto mode 才能支撑这种工作负载。」

Kai Zhou，Staff Software Engineer

![Gusto](images/img-06-5a53b6.svg)

> 「auto mode 让我们在速度和控制之间取得了更安全的平衡。我们得以去掉重复的弹窗，在不牺牲安全的情况下提高生产力。我们能看到 auto mode 在恰当的时机拦截，这让我们有信心快速推进。」

Martin Emde，Software Engineer

![Garner Health](images/img-07-9fa7d8.svg)

> 「我们为整个工程组织建立了一套标准化的 SDLC，而这只有靠 auto mode 才有可能。员工觉得这是卸下了重担。他们不必再连续数小时盯着自己的智能体了。」

Evan Magnussen，Platform Engineering Manager

![Adobe](images/img-08-eb8568.svg)

> 「在 Adobe，我们希望快速推进，同时不牺牲我们在 Adobe.com 上交付的客户体验质量。借助 Claude Code auto mode，我们构建了一个智能体循环，大幅加快了工作。Claude 构建用户界面，然后回环验证它是否符合预期设计，在我们看到之前就自动修复问题。这缩短了我们的开发周期，同时交付了像素级精确的结果。」

Tomislav Reil，Director of Engineering

![Nuro light](images/img-05-b23dc9.jpg)

> 「前几天，我晚上 10 点启动了一个智能体，它一直跑到凌晨 5 点——早上给了我三个 PR。我觉得这相当厉害。只有 auto mode 才能支撑这种工作负载。」

Kai Zhou，Staff Software Engineer

![Gusto](images/img-06-5a53b6.svg)

> 「auto mode 让我们在速度和控制之间取得了更安全的平衡。我们得以去掉重复的弹窗，在不牺牲安全的情况下提高生产力。我们能看到 auto mode 在恰当的时机拦截，这让我们有信心快速推进。」

Martin Emde，Software Engineer

![Garner Health](images/img-07-9fa7d8.svg)

> 「我们为整个工程组织建立了一套标准化的 SDLC，而这只有靠 auto mode 才有可能。员工觉得这是卸下了重担。他们不必再连续数小时盯着自己的智能体了。」

Evan Magnussen，Platform Engineering Manager

![Adobe](images/img-08-eb8568.svg)

> 「在 Adobe，我们希望快速推进，同时不牺牲我们在 Adobe.com 上交付的客户体验质量。借助 Claude Code auto mode，我们构建了一个智能体循环，大幅加快了工作。Claude 构建用户界面，然后回环验证它是否符合预期设计，在我们看到之前就自动修复问题。这缩短了我们的开发周期，同时交付了像素级精确的结果。」

Tomislav Reil，Director of Engineering

![Nuro light](images/img-05-b23dc9.jpg)

> 「前几天，我晚上 10 点启动了一个智能体，它一直跑到凌晨 5 点——早上给了我三个 PR。我觉得这相当厉害。只有 auto mode 才能支撑这种工作负载。」

Kai Zhou，Staff Software Engineer

![Gusto](images/img-06-5a53b6.svg)

> 「auto mode 让我们在速度和控制之间取得了更安全的平衡。我们得以去掉重复的弹窗，在不牺牲安全的情况下提高生产力。我们能看到 auto mode 在恰当的时机拦截，这让我们有信心快速推进。」

Martin Emde，Software Engineer

1/4

了解这些客户如何[在生产环境中运行 auto mode](https://claude.com/resources/articles/auto-mode-in-production)。

## 开始使用

对于 Pro、Max、Ultra 和 Team 用户：如果你还没有设置默认权限模式，你会收到一则产品内通知，新会话将自动以 auto mode 启动。如果你已设置了其他默认值，可能会看到一次性提示，询问你是否想把默认值切换为 auto mode。如果你的 Team 管理员已在托管设置中设定了默认值，则不会有任何变化。

对于 Enterprise 用户和通过 Claude API 使用 Claude Code 的用户，auto mode 目前仍为可选开启。我们计划在接下来的一个月里把 auto mode 设为默认，并在之前通知企业管理员。

要切换模式，在 CLI 中按 Shift+Tab，或使用[桌面应用](https://claude.com/resources/articles/claude-code-desktop-redesign)的模式下拉菜单。管理员可以在[托管设置](https://code.claude.com/docs/en/server-managed-settings)中用 `defaultMode` 固定组织范围的默认值，或用 `disableAutoMode` 完全关闭 auto mode。

最后，虽然我们认为 auto mode 为大多数用户降低了风险，但它依赖分类系统，因此并不能消除风险。对于生产基础设施的高风险变更，我们仍建议你亲自审查 Claude 的操作。完整的配置说明见[auto mode 文档](https://code.claude.com/docs/en/auto-mode-config)。

‍

*本文由 Conner Phillippi 撰写，Nicholas Carlini、Isaac Fung、John Hughes、Alex Isken、Shawn Moore、Javier Rando 和 Molly Vorwerck 参与撰写。作者们还要感谢 Yacine Azmi、Chandler Bair、Kefan Chen、Boris Cherny、Ian Grunert、Lydia Hallie、Alex Kleiman、Lauren Polansky、Deon Poncini、Robert Schonberger、Marie Vachovsky**,** Qing Wang、Cat Wu、Daniel Xu 和 Alice Zhao。*

‍

1 我们评估了 Claude Code v2.1.205 和 Codex v0.144.5。OpenAI 上周发布了 Auto-review 的新版本，可能改变结果。
