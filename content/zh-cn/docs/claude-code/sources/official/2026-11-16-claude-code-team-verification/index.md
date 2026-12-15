---
title: "Claude Code 团队如何看待验证"
linkTitle: "Claude Code 团队的验证"
date: 2026-11-16
originalTitle: "How the Claude Code team thinks about verification"
sourceUrl: "https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/"
author: "Addy Osmani"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 协作流程]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本，图片下载到 images/。原文存为 original.md。

**内容摘要**：Claude Code 团队约 90% 的代码由 Claude 编写和评审，文章指出验证循环是让 agent 承担更多工作的基础，有了它可并行运行数十或数百个 Claude。内部测试中，在结构化文件生成任务上用独立评分器对照评分标准检查 Claude 的工作，相比标准提示循环任务成功率最高提升 10 分。文章推荐三类测试：端到端测试（最难被糊弄、有明确的完成标准和具体故障定位）、属性测试（用 fast-check、Hypothesis、proptest 等生成大量输入验证不变量）和差分测试（对同一输入比较新旧系统，适用于大规模迁移）。团队做法包括通过 verify skill 实际运行应用、检查三轮仍失败就交给人工、维护 39 项可靠性检查清单（Claude 读取 diff 后通常只检查 3 到 10 项）、单一评审者多轮评审且从基础分支读取 `REVIEW.md`、为提交闸门设置 off、observe、enforce 三种模式（会话中两次被拦后下一次放行）。文中还给出评审器评估方法（基于事故与回退案例、测试集与调参集分开）以及把漏检转化为规则的两种做法：至少重复出现在 2 个 PR 且可由 diff 识别的模式需经三个 agent 尝试反驳并由人批准，或让三个 bug 查找器重放已知事故相关 PR，至少两个找到才算可检测。

**保留理由**：系统整理了 Claude Code 团队内部验证流程、三类测试的选择、评审器评估方法和提交闸门等官方资料中少见的具体做法与数据。

---

Claude Code 团队如何看待验证

端到端测试、属性测试和差分测试如何让编程智能体用证据验证自己的工作，以及 Claude Code 团队如何让验证器保持诚实。

在 Claude Code 团队，我们的绝大多数代码（约 90%）由 Claude 编写和[评审](https://claude.dev/blog/solving-code-review-at-anthropic/)。在这样的规模下，如何让智能体用证据验证自己的工作就变得极其重要。

验证循环（verification loops）是让你能把更多工作委托给 Claude 的基石。没有它，你实际上一次只能运行一两个 Claude，因为你必须亲自检查所有内容。有了它，你可以并行运行几十甚至几百个 Claude。

这是因为给智能体提供[验证其输出的方法](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills)是提高质量的有效途径。在围绕结构化文件生成（structured file generation）的内部测试中，让独立的评分器（grader）对照评分标准（rubric）检查 Claude 的工作，相比标准的提示循环（prompting loop）将[任务成功率提高了最多 10 分](https://claude.com/blog/claude-managed-agents)，最难的问题上提升最大。

曾经验证成本很高的事情（测试、基准测试、规格说明、真正的端到端运行），现在让智能体来做成本很低。像代码一样，智能体可以快速生成测试、基准测试和规格说明。而且一旦生成，这些测试和基准测试作为软件运行，因此可以频繁运行，而不消耗太多额外的 token。

你还可以用验证结果来改进智能体在该任务上的表现，从而闭合验证循环（close the verification loop）。例如，如果某个智能体反复无法通过一项检查日志中是否包含用户数据的测试，你可以创建一个 hook，或者在 CLAUDE.md 中写一条更明确的规则，以避免将来再出问题。这（基本）能防止问题再次发生。

那么，如果验证对于高速产出高质量代码至为关键，你应该使用哪些类型的测试，又该如何在整条流水线中应用它们？本文回答这些问题，并分享 [Claude Code](https://claude.com/product/claude-code) 团队所用的流程。

## 并非所有测试生而平等：值得投入的 3 类测试

无论选择哪种测试类型，都有几种失败模式需要避免。

如果你的测试不稳定（flaky），你实际上是在训练智能体重跑测试，而不是修复失败的代码。如果测试很慢，智能体每批所做的测试就会更少，这会让定位问题变得困难。较重的测试最好在你提交更改之前运行。

现在，以下是我认为最值得投入的三种测试类型。

### 端到端测试（E2E tests）

如果你只能专注于一种测试类型，就选端到端。这类测试描述真实的用户流程，例如把商品加入购物车、结账，然后转到确认页面。

端到端测试如此有效的原因在于它们很难被糊弄——要么整个功能可用，要么不可用。它们还有明确的完成标准，并能具体地告诉你哪里坏了。

![单元测试失败与端到端测试失败的对比。左侧：checkout.test.ts 只显示「FAIL checkout.test.ts / Error: Timeout after 30s」，配文「盲打。没有步骤，没有追踪记录。」右侧：checkout.spec.ts 显示步骤追踪（注册、将商品加入购物车、结账失败、未到达确认页面）、shop.example/checkout 的截图（显示「支付表单加载失败」且「Place order」按钮被禁用），以及「哪一步失败：结账：「Place order」按钮一直处于禁用状态，因为支付表单从未加载」，配文「截图、追踪记录，以及对失败步骤的描述。」](images/img-01-2afbbb.png)

*单元测试可能只显示「Error: Timeout after 30 seconds」，而端到端测试可以展示一张截图，并说明哪里坏了。*

虽然单元测试更快、也更稳定，但有可能测试通过了，功能却仍然坏了。这是因为智能体和测试都没有理解完整任务。

使用端到端测试时，让智能体在真实运行的系统上拥有「手和眼睛」是有效的做法。你可以使用一个 skill，借助 [CDP](https://chromedevtools.github.io/devtools-protocol/)、模拟器或 API harness 等工具来启动、驱动并检查应用。

功能地图（feature map）可以作为智能体的指南和评分标准，因为它通常会从用户视角列出功能，并描述路径、键盘快捷键、选择器和预期结果。

### 属性测试（Property tests）：不会打破的约束

很多测试基于你认为可能出错的地方。属性测试关注人们容易忽略的边界情况，而这正是智能体常常失败的地方。

你先写一条你认为不可能失败的断言，然后使用测试库（JS/TS 用 [fast-check](https://fast-check.dev/)，Python 用 [Hypothesis](https://hypothesis.readthedocs.io/en/latest/)，Rust 用 [proptest](https://proptest-rs.github.io/proptest/) 等）生成数千个输入，试图证明它不成立。

几乎每个软件项目中都有许多属性，比如：

- **往返编码（Round-trip encoding）**：「如果编码 X 再解码回来，得到的还是 X。」这也适用于解析和序列化。
- **不变量（Invariants）**：必须始终成立的事情，例如「账户余额永远不会变成负数。」
- **幂等性（Idempotency）**：把一个操作（迁移、归一化、重试）执行两次与执行一次效果相同。
- **等价性（Equivalence）**：优化后的代码产生与朴素但正确的代码相同的结果。

属性测试库是让智能体保持诚实的好方法，因为它使用的边界情况不是带着编写原始代码的智能体同样的偏见创造出来的。它们在重写代码时尤其有用，因为此时规格说明已经偏离生产行为，不再是可靠的验证来源。

### 差分测试（Differential tests）：旧系统即标准答案

差分测试对于预期功能保持不变的[大规模迁移](https://claude.com/resources/articles/ai-code-migration)（large-scale migration）场景特别有效。在这类测试中，你用相同的输入分别运行旧系统和新系统，看结果是否不同。如果不同，说明存在需要修复的 bug 或破坏性变更。

差分测试的关键是使用随机生成的输入或生产流量的样本。你还需要归一化空白等无关因素，并维护一份已批准变更的清单，用于新环境应当与旧环境不同的情况。

## Claude Code 团队如何看待验证

我们之前写过 [Anthropic 如何做代码评审](https://claude.dev/blog/solving-code-review-at-anthropic/)，但本文希望更深入地介绍我们如何验证自己的工作。

### 验证意味着实际运行改动

端到端地运行应用比测试更重要。你不会没在模拟器里试过就发布一项 iOS 改动，对 Claude 也是如此。

Claude 可以像人类或 QA 工程师那样测试整个应用。要求它在 Web 改动中使用 [Claude Chrome 扩展](https://claude.com/claude-in-chrome)，在移动端使用 iOS 或 Android MCP，在桌面端使用 computer use，或者对后端工作在本机运行服务。

要把如何启动模拟器或运行应用固化成规则，可以[创建一个名为 verify 的 skill](https://claude.dev/blog/lessons-from-building-claude-code-how-we-use-skills/)。把它放在仓库的 .claude/skills/ 文件夹里，尽量靠近相关代码，并按需添加多个。Claude 知道在提交更改前使用 verify skill。

然后投入精力让你的 verify skill 快速且可靠。让 Claude 对它反复迭代并做压力测试。这是你的冒烟测试 harness，所以你要让它坚如磐石。

当你给 Claude 一种端到端冒烟测试其改动的方法时，你会得到好得多的结果。你会看到它像人类一样迭代并更快地发现真实错误。Anthropic 几乎所有的改动都是这样测试的。

### 失败的测试需要人来处理

没有人能阅读每一项改动，所以我们把失败作为判断哪些需要人来介入的一种方式。Claude 运行检查并[尝试修复任何失败项](https://claude.dev/blog/the-work-after-you-open-a-pr/)。如果一项检查在三轮之后仍然失败，Claude 会停下来并引入人工。

### 代码所有者编写自己的检查

拥有代码的人为代码编写检查，并不断改进它们，直到它们标出所有者会标出的问题。当一项检查拉来评审者时，它应当说明原因，这样评审者就不必自己从 diff 中推断。

### 可靠性检查由 diff 触发

我们维护一份包含 39 项的可靠性检查清单，每一项都有一个可从 diff 中读出的触发条件、一项检查，以及它背后的事故或 PR。其中一项是「--resume 能加载旧对话记录」。当会话存储或消息类型发生变化时，我们会问新字段是否能安全加载，因为更早的对话记录里不会有该字段。

Claude 读取 diff，只检查触发条件匹配的项——通常是 3 到 10 项——这样就不必有人去记住过去的故障。

### 一个评审者，多轮评审

我们不靠叠加更多评审者来改进评审。在主评审者之上再加一个更贵的第二评审者，往往比调优主评审者更差。相反，我们有一份 [REVIEW.md](https://code.claude.com/docs/en/code-review-customize)，说明评审者应当关注这段代码的哪些方面。

我们还认为评审和验证的各轮应当相互积累。我们让每一轮都参考之前轮次的上下文和过去的失败，而不是从头重新检查所有内容。这样更便宜，也能发现更多问题。

### 改动不能修改自己的检查

如果一项改动可以修改评判它的检查，那这项检查就是坏的。Code Review 从基础分支或默认分支读取 REVIEW.md 文件，[绝不从拉取请求的改动中读取](https://code.claude.com/docs/en/code-review-customize)。Claude Code 团队确保把关改动的规则位于改动无法修改的分支上。

Claude Code 团队还把评审与提交绑定。如果有人在评审进行时推送，评审结果就不再有用。对过期提交的通过评审毫无意义。

团队还会先运行成本低的检查。如果智能体在本地测试之前就推送，它就在本可以自己发现 bug 的情况下浪费了共享的评审和 CI 时间。在我们的团队，Claude 在打开拉取请求之前会运行测试、构建和 linter。你可以用一个在 Claude 完成时运行测试的 [hook](https://code.claude.com/docs/en/hooks)，或者以测试套件通过为目标的 [/goal](https://code.claude.com/docs/en/goal) 来强制这一点。

### 新闸门从 observe 模式开始

在我们自己的仓库里，我们给每个提交打上它是如何被验证的标记。标记甚至包括 "none"，这样我们可以查询未被验证的提交。

我们还创建了一个提交闸门（commit gate），如果会话中没有包含 /code-review 或 /verify，它就可以阻止提交。我们为它设置了 off、observe 和 enforce 三种模式。

observe 模式会记录本来会被阻止的内容，以便我们审查任何误报并确保没有人受影响。

enforce 模式会阻止提交。任何提交都可以在提交信息中说明为什么没有被验证。如果会话中提交已经被阻止两次，下一次将被放行，以免 Claude 卡住——Claude Code 并不完美。

### 用真正重要的东西测试你的检查

Claude Code 团队还定期评审评审者。我们追踪有多少已合并的改动被回退、有多少改动在合并前被维护者拒绝，以及一组规模匹配且一直保持干净的改动。

这也可以通过正式的评估来做。在我们的[代码评审文章](https://claude.dev/blog/solving-code-review-at-anthropic/)中，我们描述了 Code Review 团队如何基于过去的事故和回退建立评估。他们为每个示例把仓库重建到评审时的状态，并提供一句话的答案要点说明 bug 是什么。只有正确描述所问 bug 的发现才能得分。他们用已合并且稳定的改动作为对照，以防过度标记。他们的调参集与他们用来评估系统的固定测试集是分开的。

他们还分别评估了原始发现、验证后和最终评审的召回率（recall rate）。这样他们能看出系统是否在丢失已经发现的 bug。任何把所有这些当作一个端到端分数的评估都无法捕捉这种细微差别。

除了有效性，我们关心的另一个维度是这个改动有多重要。好的评审者会抓住大多数技术上正确的问题，但人们关心的是某个 bug 是必须修复（must-fix）、应当修复（should-fix）还是小问题（nit）。

Code Review 正是这个思路，它会将问题标记为[「重要（Important）」、「小问题（Nit）」或「原有问题（Pre-existing）」](https://code.claude.com/docs/en/code-review-pull-requests)。「原有问题（pre-existing）」标签意味着评审者不应让作者为本来就存在的 bug 负责。

最后，Claude Code 团队会把召回率调到这样一个临界点：再提升就会过拟合评估集，而不是真正发现 bug。

### 把漏检变成规则

在 Claude Code 仓库中，我们有两种把漏检案例变成规则的方法。第一种是从人工代码评审意见和 PR 回退中提取模式，以识别常见问题。这些模式必须至少出现在两个 PR 中，并且能从 diff 中识别出来，才会被视为潜在规则。三个智能体会尝试反驳它们，然后由人在 PR 中评审并批准。

第二种方法是让三个 bug 查找器（bug finder）重放一个与已知事故关联的 PR。如果至少两个找到了该 bug，它就是一个可检测的 bug。如果这个 bug 在很小的 diff 上被漏掉，这就是一个值得写入 REVIEW.md 规则的缺口。

不稳定的测试也得到同样处理。Claude 不能跳过它们、加 sleep 或一直重试直到通过。如果找不到根本原因，它会删除该测试并写下原因。

规则也需要清理。测试套件、验证步骤和 .md 文件如果你放任不管，只会不断增长，所以我们会定期整理。

## 好的测试，好的结果

我们发现，给你的智能体一种通过强反馈循环验证其工作的方法，会带来决定性的差别。像对待任何其他系统一样对待你的验证层。让它们远离所评判的改动，用对你真正重要的 bug 来给它们打分，并在它们漏检时记下教训，使其不会发生超过一次，同时精简这些教训，让它们始终值得运行。

这样做之后，你的工作就从阅读每一个 diff 转变为定义什么算「完成」并审查证据，而这正是让你能同时运行许多 Claude 的原因。
