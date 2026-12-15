---
title: "Claude Ship：按代码托管划分的覆盖范围与免人工评审合并设置"
linkTitle: "Claude Ship 覆盖与合并设置"
date: 2026-11-25
originalTitle: "Claude Ship launches: where it works by code host, and the settings that let PRs merge without a human"
sourceUrl: "https://kortress.com/en/archive/claude-ship-code-hosts-human-review-gaps"
author: "고중범 (Ko Jung-beom)"
publisher: "Kortress"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全, 开放与价格]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去栏目日期行、目录、页尾同站推荐，一级标题降为普通文本，图表已下载到 images/。作者声明未在真实仓库启用 Claude Ship，覆盖范围与风险设置来自 2026-11-25 查阅的官方文档。原文存为 original.md。

**内容摘要**：Anthropic 于 2026 年 11 月 23 日发布 Claude Ship，包含已 GA 的 Code Review 和处于 beta 的 PR Steward、Claude Approvals，面向 Team 与 Enterprise 组织的 GitHub 仓库。文档梳理显示三个 agent 实际都只完整运行在 github.com，GitLab、Bitbucket、Azure DevOps 上的仓库只能用开发者本机的 /ship 命令。文档还列出若干可能让 PR 在无人工评审下合并的设置组合，并说明 Claude Approvals 政策与 GitHub 规则可能脱节。发布材料中 Anthropic 自报的指标是 6 月至 9 月合并 PR 数量翻倍以上、回滚 PR 比例下降超过 40%，另引用的 Qodo 2026 年 3 月评测中 Code Review 精确率 79%、召回率 52%、F1 62.7%；所有 agent 按 token 计入组织用量额度，无单次评审固定价格，Hacker News 帖在 11 月 25 日检查时有 88 分、33 条评论。

**保留理由**：把散落在四个组件官方文档中的代码托管支持条件、零人工评审合并的设置组合、计费条款与社区反应整理成对照表，这些边界和风险在发布公告里没有集中说明。

---

Claude Ship 发布：按代码托管平台划分的可用范围，以及让 PR 无需人工即可合并的设置

Anthropic 于 2026 年 11 月 23 日发布 Claude Ship。它捆绑了三个智能体（agents）：评审拉取请求（pull request，PR）的 Code Review；处理评审反馈和未通过检查的 PR Steward；以及根据团队编写的策略（policy）决定 PR 是否获批的 Claude Approvals。Code Review 已正式可用（generally available），另外两个处于 beta 阶段。它以 Claude Team 和 Enterprise 套餐的组织为对象，适用于 GitHub 仓库。

从头到尾通读文档，有两点比发布公告更清楚。第一，三个智能体全部运行的地方实际上只有 github.com；位于 GitLab、Bitbucket 或 Azure DevOps 上的仓库只能使用在开发者本机运行的 `/ship` 命令的一部分。第二，取决于其策略与 GitHub 设置如何组合，Claude Approvals 可能为一种情况打开通道：除了作者之外没有人看过该 PR，它却能合并；文档自己就列出了这些情况。

本文介绍每个智能体做什么、我们根据文档整理出的代码托管平台覆盖范围、可能取消人工评审的设置、已公布的成效数据和计费模式、Hacker News 上的反应，以及韩国的开发团队在启用前应当检查的事项。

## 每个智能体负责什么

打开 PR 后，开发者通常要等待评审，回到旧代码处理意见，再等下一轮评审，然后找人批准。Anthropic 的发布公告把 Claude Ship 定位为接管后半段工作。这些工作由三个智能体分担。

| 智能体 | 负责什么 | 状态 |
| --- | --- | --- |
| Code Review | 多个智能体阅读改动和周边代码，验证候选发现（finding），并按严重程度发布行内评论。它既不批准也不阻止合并 | 正式可用（Generally available） |
| PR Steward | 为未通过的检查、合并冲突以及来自人和评审机器人的反馈推送提交。设计上不批准也不合并 | 公开测试版（Public beta） |
| Claude Approvals | 读取 `.claude/approvals.yml` 策略，并添加一项检查，报告还有谁需要批准。在策略允许的地方，Claude 会发布批准评审 | 公开测试版（Public beta） |

Code Review 提供三个评审级别：Quick、Standard 和 Deep，可按仓库分别设置。文档说它仅根据 diff 和周边代码工作，不构建也不运行任何东西。只有在测试运行时才暴露的 bug 仍由 CI 负责。

PR Steward 在 Anthropic 一侧受到限制。其安全页说明，在 Anthropic 托管的环境中，Anthropic 的服务会拒绝 PR Steward 会话以 GitHub App 身份提出的以下请求：批准 PR、更改分支保护、删除分支或推送标签。合并、启用自动合并（auto-merge）和强制推送则交由 GitHub 的分支规则处理。对于这些操作会运行两项检查（权限规则和模型判断），文档自己也指出，换一种写法写出的命令可以通过这两项检查。因此文档建议通过分支规则强制要求评审，并让 Claude GitHub App 远离任何豁免列表（bypass list）。

个人开发者可以通过 Claude Code 中的 `/ship` 命令获得类似流程。在不是 fork 的 github.com 仓库中，它会提交并推送改动、打开 PR、用 `/code-review` 评审，然后持续处理未通过的检查和评审意见，文档称之为「监视（watch）」。合并由开发者完成。也有例外：在公开仓库中，它不会提交你尚未提交的改动；在私有仓库中，如果存在文件名暗示包含密钥的文件（例如 `.env`），它不会提交或推送任何内容。它需要 Claude Code v2.1.330 或更高版本，对于 GitHub 仓库还需要 GitHub CLI 2.63 或更高版本。原生 Windows 上不会启动监视。

## 覆盖范围取决于仓库所在位置

发布公告只说「GitHub 上的仓库」，但每个组件的文档设定了不同的范围。我们从四个组件的页面中提取代码托管平台条件，并把它们排成一张对照表。

![图 1. 从 Claude Code 文档中 Code Review、PR Steward、Claude Approvals 和 /ship 页面提取的代码托管平台条件，由 Kortress 整理。「文档未提及（Not in docs）」表示该页面没有提到该托管平台，并不确认在那里会失败。「不支持（Not supported）」表示文档只列出 GitHub 托管平台。只有 Claude Approvals 文档明确提到 GHE Cloud（不含数据驻留），而 /ship 文档只写「GitHub Enterprise」，没有区分 Server 与 ghe.com。](images/img-01-6036ed.svg)

github.com 上的仓库可以使用全部四项。Claude Approvals 文档说它适用于 github.com，包括 GitHub Enterprise Cloud。自托管的 GitHub Enterprise Server 只在 Code Review 和 PR Steward 的文档中出现（通过 443 端口连接时）；Claude Approvals 文档没有提到它。带数据驻留的 GHE Cloud（ghe.com）只在 Code Review 文档中被提到。

GitLab、Bitbucket 和 Azure DevOps 不在三个智能体文档所述的范围之内。剩下的是开发者本机上的 `/ship` 和 `/steward`。此时开发者必须先推送分支并打开合并请求（merge request）；随后 `/ship` 会评审改动并监视该分支最多七天。该监视需要 Claude Code v2.1.331 或更高版本以及 git 2.38 或更高版本。根据文档，Claude 可以使用 git 登录状态解决冲突、合入他人的推送并推送自己的提交，但在这些托管平台上没有可用于回复评论、重新运行检查或读取 CI 日志的命令。

数据设置也会增加条件。三个智能体均不向启用了零数据保留（Zero Data Retention）、HIPAA 配置或客户管理的加密密钥（customer-managed encryption keys，CMEK）的组织提供。Claude Approvals 无法在启用 FERPA 或 Access Transparency 设置的情况下启动。文档没有说明任何地区限制。

## 让 PR 无需人工评审即可合并的设置

发布公告说 Claude Approvals「就像更聪明的 CODEOWNERS 文件」。策略设定每个路径需要多少个批准（席位，seats），以及 Claude 是批准（`claude: approves`）、只评论（`comments`）还是阻止（`blocks`）。问题在于，这项检查可能与其周围的 GitHub 设置脱节。文档「无需人工评审的合并（Merges without human review）」一节列出的情况如下。

| 设置 | 会发生什么 | 文档的建议 |
| --- | --- | --- |
| Claude Approvals 检查不是必需项 | 该检查不会阻止合并，在观察模式（observe mode）下通常也不会 | 在 GitHub 中把它设为必需检查 |
| `seats: 1` | 作者自己可以占满席位，因此不需要其他人查看 | 用 `from: [humans, "!pr/authors"]` 排除作者 |
| `seats: 0` | 机器人编写的 PR 可以没有一个人查看就合并 | 一条要求一名非作者人员的规则 |
| 规则中只有 `claude: approves` | 该值不会启动评审，因此 Claude 可以批准一个没有任何东西读过的改动 | 仅在 Code Review 通过时批准 |
| GitHub 要求一个批准 | Claude 的批准评审算作那一个 | 在 GitHub 中要求不超过一个批准，并通过席位要求更多 |
| 自动合并或合并队列 | 在不需要人工的策略下，改动可以没有任何人操作就合并 | 一条要求一名非作者的规则，加上必需检查 |

文档还指出，机器用户（由脚本或智能体驱动的用户账户）可以算作一个人；没有规则覆盖的文件会产生中性结果，GitHub 将其视为通过；读取分类器（classifier）答案的条件可能被 PR 自身的文本所左右。直接推送到默认分支完全不会触发检查，因此文档说要在那里要求使用 pull request。

发布公告说 Claude「如果策略允许，可以自行批准常规改动」。结合上面那份列表来看，这句话描述的是一种能力；保障措施在于团队的策略和 GitHub 配置。Anthropic 自己建议从观察模式开始，只有在该检查的决定与评审者的决定一致后才强制执行。

## 已公布的成效数据

Claude Ship 没有公开的基准测试（benchmark）。公告只给出一个由 Anthropic 自己衡量的数字：在 Claude 的评审只是更广泛流程其中一环的 Claude Code 团队，6 月到 9 月合并的 PR 增加了一倍多，而回滚的 PR 占比下降了超过 40%。

这是供应商在衡量自己的团队。基准的 PR 数量以及同一时期发生的其他变化（模型升级、人员数量）都没有公布，公告也没有单独列出 Code Review 的贡献。文中引用了两位客户方的工程高管，但没有给出数字。

我们找到的唯一一项外部测量来自一家竞争对手。销售 AI 代码评审工具的 Qodo 在 2026 年 3 月发布了一项基准测试，向八个开源仓库的 100 个 PR 中注入了 580 个问题。在这项测试中，Code Review 的精确率（precision）为 79%、召回率（recall）为 52%、F1 为 62.7%，而 Qodo 的扩展配置为精确率 79%、召回率 71%、F1 74.7%。换句话说，它标记出的问题通常是对的，但只找出了大约一半的植入问题。测量者是直接竞争对手，而且这些数字早于 Claude Ship 发布。搜索结果中有其他公司的对比表，但我们无法从原始页面确认其测试条件，因此没有收录。

## 计费方式

三个智能体都按 token 计入组织的用量额度（usage credits），与套餐包含的用量分开计算。Code Review 文档说没有固定的单次评审价格。费用随评审级别、改动大小、周边代码的复杂度以及需要验证的候选问题数量而变化，评审频率则遵循每个仓库的设置。从管理页面添加的仓库初始设置为「每次推送后（After every push）」，这会使费用随推送次数成倍增加。

Claude Approvals 没有基础费用，但策略触发的 Code Review 和分类器运行会计费，文档明确规定观察模式也计费。PR Steward 在管理员设置之前没有自身的支出上限。运行 `/ship` 算作常规 Claude Code 用量。Anthropic 向符合条件且已付费的 Enterprise 组织提供 10,000 美元至 50,000 美元的 Claude Ship credits，具体取决于活跃的 Claude Code 席位数，须在 2027 年 1 月 15 日前领取，并在领取后 30 天内使用。根据条款，Team 套餐、通过经销商计费的组织以及已领取早前免费 Code Review 优惠的组织不在此列，且 `/ship` 用量不涵盖在内。

## Hacker News 上的反应

该发布公告在 Hacker News 上的帖子于 11 月 25 日查看时有 88 分和 33 条评论（[讨论帖](https://news.ycombinator.com/item?id=50618513)）。反应中既有对自动批准的警惕，也有「我们早就自己做了这个」的声音。

在正面方面，用户 bob1029 说他们团队的大部分代码是用 OpenAI 模型编写的，而「用另一家供应商的模型来做代码评审这部分，看起来是相当好的职责分离」（[评论](https://news.ycombinator.com/item?id=50621722)）。用户 variety8675 说他们的团队已经用自定义工具稳定使用这种工作流，看到它被打包推出并不感到意外（[评论](https://news.ycombinator.com/item?id=50621298)）。

在批评方面，用户 grobelr 问「作者和批准者是同一家供应商的模型，这算不算第二双眼睛」（[评论](https://news.ycombinator.com/item?id=50636340)）。用户 viklove 认为，一个读取评审意见并推送修复的机器人对工程团队来说并不难构建，团队会构建不依赖特定模型的流水线以避免供应商锁定（vendor lock-in）（[评论](https://news.ycombinator.com/item?id=50623482)）。其他人指出了采用障碍：用户 unstatusthequo 惋惜它不向启用 Zero Data Retention 的组织提供（[评论](https://news.ycombinator.com/item?id=50626520)）；用户 sambucini 报告说，新的 `/ship` 命令覆盖了他们团队自己同名的技能（skill），而且显然没有办法只禁用这一命令（[评论](https://news.ycombinator.com/item?id=50625808)）。

我们在 Reddit 上没有发现实质性讨论。

## 韩国团队应当检查的事项

第一个问题是代码托管在哪里。在 github.com 上的团队可以试用全部三个智能体，但在自托管 GitLab 或 Bitbucket 上的团队只能使用个人开发者的 `/ship`，而且即便如此，在这些托管平台上也会失去回复评论和访问 CI 日志的能力。对这些团队来说，这次发布看起来不太像现在就该采用的东西，更像是用来对照他们目前自己在 GitLab CI 中运行 Claude Code 这一做法的参照点。

第二个是数据设置。金融或医疗等行业中需要 Zero Data Retention 或客户管理密钥的组织目前无法启用 Claude Ship。对他们来说，从自己的 CI 运行器通过 API 调用 Claude，似乎仍然是实现自动化评审的现实途径。

对于 github.com 上的团队，推出顺序似乎很重要。先在几个仓库上运行 Code Review，把评审设置为「创建 PR 后一次（Once after PR creation）」，以了解每次评审的平均成本；按文档建议以手动启动（`@claude steward`）方式开启 PR Steward；再以观察模式运行 Claude Approvals 收集其决定。在强制执行之前，对照每个仓库的设置逐项检查上表会更安全。在使用 `seats: 1` 或合并队列的仓库中，文档建议先添加一条要求一名非作者人员的规则。

使用共享技能的团队还应当检查名称冲突。PR Steward 和 `/steward` 会读取仓库中的 `.claude/skills/steward/SKILL.md` 作为指令；该技能文件格式是如何形成的，我们在[关于 Agent Skills 移交 AAIF 的文章](https://kortress.com/archive/agent-skills-aaif-donation-skill-md-check)中已有介绍。如果团队已经有名为 `ship` 或 `steward` 的技能，值得先测试一下 Hacker News 上报告的覆盖问题。

## 局限

| 项目 | 细节 |
| --- | --- |
| 未亲自运行 | 我们没有在真实仓库中启用 Claude Ship。覆盖范围和有风险的设置仅来自 2026 年 11 月 25 日查阅的官方文档 |
| 「文档未提及」的含义 | 在图 1 中，「文档未提及」表示该页面没有提到该托管平台，并不确认在那里会失败 |
| 性能数据 | 所示数字来自 Anthropic 自己和竞争对手 Qodo 的一项基准测试。其他对比表因无法核查其原始页面而未收录 |
| 成本 | 没有公布单次评审价格，因此我们没有计算成本。文档本身建议各组织通过试点测量平均值 |
| Beta | PR Steward 和 Claude Approvals 处于 beta 阶段，因此行为和文档可能变化 |
| 社区反应 | 引用的评论是发布后前两天内个别用户的观点 |

## 来源

- [推出 Claude Ship（Anthropic，2026-11-23）](https://claude.com/resources/articles/introducing-claude-ship)
- [Claude Ship 文档](https://code.claude.com/docs/en/claude-ship) · [Code Review](https://code.claude.com/docs/en/code-review) · [Code Review 成本](https://code.claude.com/docs/en/code-review-costs) · [PR Steward](https://code.claude.com/docs/en/pr-steward) · [PR Steward 可以访问什么](https://code.claude.com/docs/en/pr-steward-security)
- [Claude Approvals](https://code.claude.com/docs/en/approvals) · [Claude Approvals 与你的 GitHub 规则](https://code.claude.com/docs/en/approvals-github-rules) · [设置 Claude Approvals](https://code.claude.com/docs/en/approvals-setup) · [策略文件参考](https://code.claude.com/docs/en/approvals-policy)
- [/ship 与 /steward](https://code.claude.com/docs/en/ship-command)
- [Claude Ship 促销 credit 条款（Claude 帮助中心）](https://support.claude.com/en/articles/17603594-free-code-review-promotional-credits-for-claude-enterprise)
- [我们对 Claude 的代码评审工具做了基准测试（Qodo，2026-03-12）](https://dev.to/nnennandukwe/we-benchmarked-claudes-code-review-tool-heres-what-the-data-shows-35b9)
