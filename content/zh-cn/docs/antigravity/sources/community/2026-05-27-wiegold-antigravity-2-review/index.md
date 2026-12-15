---
title: "Google Antigravity 2.0 评测：我实测了 Gemini 3.5 Flash"
linkTitle: "Antigravity 2.0"
date: 2026-05-27
originalTitle: "Google Antigravity 2.0 Review: I Tested Gemini 3.5 Flash"
sourceUrl: "https://thomas-wiegold.com/blog/google-antigravity-review-i-tested-gemini-3-5-flash/"
altUrls: []
author: "Thomas Wiegold"
publisher: "thomas-wiegold.com"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [实测评测, 开放与价格, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去网站导航、作者栏与页尾订阅/推荐。原文存为 original.md，已翻译。

**内容摘要**：作者在 Antigravity 2.0 于 2026 年 5 月 19 日 I/O 发布后一周进行测试，完成两个落地页和半个扑克终端应用后即耗尽 token，约两个半真实任务，是作者用过的编码工具中最快耗尽 token 的一次。他观察到 2.0 将原先单一应用拆为五个产品：独立桌面应用、原 IDE、Go 编写的 CLI、SDK 和可在 Gemini API 调用的 Managed Agents API；默认模型为 Gemini 3.5 Flash，API ID 为 gemini-3.5-flash。悉尼咖啡烘焙店落地页一次生成、速度快、结构干净、动画不错，但视觉风格像 2017 年模板；流行文化服饰店落地页设计出色，接近作者用 Claude Code 设计工具产出的基准，说明输出质量随提示而波动。定价为每百万输入 token 1.50 美元、输出 9.00 美元，表面比 Gemini 3.1 Pro 便宜约 25%；但 Artificial Analysis 的 Intelligence Index 基准在 Gemini 3.5 Flash 上花费 1,552 美元，是前代 Flash 同套测试的 5.5 倍，比 Gemini 3.1 Pro 贵 74%，因平均每任务 49 个 agentic 轮次高于 Gemini 3.1 Pro 的 23 轮。在 Artificial Analysis 更广的 Intelligence Index 上 Flash 约排第 7 到第 8，落后 GPT-5.5 与 Claude Opus 4.7；SWE-Bench Pro 上 Opus 4.7 以 64.3% 对 55.1% 领先；桌面应用功能单薄，还有付费 Pro 订阅无法完成 OAuth 认证的反馈，作者结论是不会切换。

**保留理由**：提供首发一周的 Gemini 3.5 Flash 实测样本、token 消耗速度、Artificial Analysis 成本换算和 SWE-Bench Pro 对比数据，是资料中少见的 Antigravity 2.0 独立实测。

---

Google Antigravity 2.0 评测：我实测了 Gemini 3.5 Flash

我已经数不清今年安装了多少 AI 编码工具，用两次，然后悄悄卸载。所以当 Google 在 I/O 上推出 Antigravity 2.0 时，我的第一反应不是兴奋，而是一声疲惫的叹息。但我还是测试了它，这篇 Google Antigravity 2.0 评测就是最后得出的结果：两个落地页、半个扑克应用，然后撞上了一堵墙。

我想在一开始就诚实说明这一点。我没有和这东西进行长时间的运行。在耗尽 token 之前，我大约完成了两个半真实任务，这比我用任何编码工具耗尽 token 的速度都快。这是一次短暂的测试，我会告诉你它在哪里限制了我能做出的断言。但以它自己的方式，这也是整篇评测中最有用的数据点。稍后会详细说明。

剧透：它很快。它也比发布幻灯片所暗示的更复杂、更昂贵。

## Antigravity 2.0 究竟是什么（以及为什么它现在变成了两个应用）

快速重置一下认知，因为这次发布周围的命名确实令人困惑。

Google Antigravity 最初于 2025 年 11 月作为一个单一应用出现：一个基于大幅修改的 VS Code 分支构建的智能体编码 IDE。在同一个应用里有三个协同工作的界面。有编辑器（Editor），一个用于实际阅读和调整代码的完整 IDE。有智能体管理器（Agent Manager），一个指挥中心仪表盘，你可以在其中启动智能体、观察它们工作，并审查它们生成的计划和产物。还有浏览器（Browser），一个由智能体控制的浏览器实例，智能体可以驱动它来测试网页和提取数据。

2026 年 5 月 19 日在 I/O 上发布的 [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2-0) 把这个单一应用拆散了。它不再是一个产品，而是五个：一个独立桌面应用、原来的 IDE、一个基于 Go 的 CLI、一个 SDK，以及一个可以直接从 Gemini API 调用的 Managed Agents API。现在每一个都是单独的下载项。

最重要的拆分是桌面应用与 IDE 之间的区别。Antigravity 2.0，这个旗舰桌面应用，基本上就是旧的智能体管理器被提升为自己的程序。它完全没有代码编辑器。它存在的唯一目的就是启动、监控和编排智能体，并行运行它们，并调度后台任务。与此同时，Antigravity IDE 是原来的基于 VS Code 的编辑器，仍然可用，而且是 Google 实际推荐给动手型开发者的那个。预期的工作流程是双持：在桌面应用中编排智能体，当你想自己碰代码时再进入 IDE。

Google 的理由是，他们已经证明以智能体为先的界面可行，数百万开发者采用了它，所以现在要把这两项工作分离成单独的工具。他们甚至说过，长期计划是彻底把智能体管理器从 IDE 中剥离出去，留下一个纯粹由智能体驱动的编辑器。你是否希望你的工具被这样拆开是个品味问题。我不太接受在以前一个窗口就能完成的地方运行两个窗口，但我理解这个逻辑。

在这一切之下默认运行的模型是 Gemini 3.5 Flash。是的，是「Gemini 3.5 Flash」，不是「Flash 3.5」。API ID 是 `gemini-3.5-flash`，并且[它在发布第一天就已正式可用](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/)，没有预览后缀，没有等待名单。如果你看到有人写「Flash 3.5」，他们只是把词序颠倒了。这是小事，但它能告诉你某人是否真的读了公告。

## 它实际能做什么，以及如何比较

这里真正的想法，也就是整个平台所围绕的东西，是多智能体编排（multi-agent orchestration）。你描述一个任务，一个管理器智能体将其分解为子任务，多个专业化智能体并行工作：一个编写代码，另一个运行终端命令，第三个在浏览器中测试，它们在一个循环中互相验证对方的工作，直到任务通过其检查。除此之外，你还能获得定时任务，即你给智能体定时的指令让它在后台运行，以及用于简短提示的语音输入。这与 Claude Code 或 Codex 的工作方式确实不同，后者让单个智能体按顺序处理任务。

作为一名 Go 开发者，我承认[基于 Go 的 CLI](https://antigravity.google/product/antigravity-cli) 比桌面应用更吸引我的注意。它是 Gemini CLI 的直接继任者，是其功能的超集，并且有一个 `antigravity migrate --from-gemini-cli` 命令可以把你的旧配置迁移过来。它可以与你已经在用的任何编辑器配合工作，Vim、Neovim、JetBrains，随便什么，所以你不必为了获得智能体框架而被迫使用 Google 的应用。

顺便说一句，那个迁移不是可选的。现有的 Gemini CLI 正在面向消费者退役。AI Pro、AI Ultra 和免费层级用户的访问将于 2026 年 6 月 18 日结束，只有 Enterprise Code Assist 会保留它。如果你的脚本或流水线依赖旧的 CLI，那是一个日历条目，而不是「某天再说」。

那么这与 Claude Code 和 Codex 相比如何？并行多智能体模型是唯一真正的差异化优势，在合适的那类工作上，把任务扇出确实比一个一个地磨过去更快。Antigravity 输在代码质量上。Google 没有发布任何 Antigravity 对 Claude Code 的基准测试，所以这依赖第三方评测，但独立评测的结论出奇地一致：Antigravity 在速度和广度（桌面应用加 CLI 加 SDK）上胜出，Claude Code 在原始代码质量上仍然领先，Codex 则介于两者之间。我会在结论中给出实际的基准测试数字，但这个排名不会让任何用过这三者的人感到惊讶。快速和并行很棒，但它和正确并不是一回事。

## 为什么我在安装之前就持怀疑态度

让我坦白说明我的偏见，因为它塑造了后面的一切。

Google 有一个你会真正迷失其中的产品墓地。我被烧伤过太多次，以至于在 Google 的任何开发者工具在野外存活几年之前，我不再相信它的寿命。围绕 Google 可能悄悄关停的东西构建你的日常工作流程，本身就是一种技术债，而且是那种不会出现在任何基准测试中的技术债。

也不只是抽象的历史记录。去年 11 月发布时我用过最初的 Antigravity。印象不深。我试过 Jules，Google 更早的编码智能体。印象也不深。所以我带着完全预期写一篇礼貌的「它还行，但是」文章然后继续过日子的心态，进入了这篇 Google Antigravity 2.0 评测。

我告诉你这些是为了让你知道你在读什么样的评测者。不是追逐联盟佣金的炒作账号。也不是反射性的 Google 黑子。只是一个有十五年多经验、订阅太多、对浪费我时间的工具容忍度极低的开发者。一个怀疑者给它公平的机会，仍然是一次公平的机会。

## 上手：构建两个落地页

判断编码智能体最快的方式是给它真实的工作，所以我跳过了玩具提示，从零开始构建了两个落地页。

### 悉尼咖啡烘焙店网站

首先是一个虚构的悉尼咖啡烘焙店的落地页。Antigravity 2.0 一次就搞定了。而且它确实很快，那种你眨一下眼就已经有一个可用页面摆在你面前的速度。从技术上讲，输出很扎实：结构干净、标记合理，还有一些我甚至没要求的漂亮动画效果。没有什么我会羞于发布其骨架的东西。

但视觉风格感觉过时了。不是坏掉，也不完全是丑陋，只是落后了五到十年。它看起来像 2017 年的一个合格模板。间距有点太紧，排版有点太保守，色彩选择有点太企业图库风。如果你今天把这个交给客户，他们会礼貌地要求「更有现代感一点的东西」，而他们完全有理由这么做。模型知道如何构建页面。它只是似乎不知道现在是什么年份。

### 流行文化服饰店

然后我试了一个流行文化主题的服饰店。不同的简报，更大胆、更俏皮，那种你实际上希望页面上有一些个性的东西。这个确实让我印象深刻。设计足够好，以至于我发现自己想着我真的会在那里购物，这几乎是我对 AI 生成前端从未有过的反应。（作为对比，我从 [Claude Code 及其设计工具](https://thomas-wiegold.com/blog/claude-code-frontend-design-plugin/) 获得的设计输出一直是我的基准，而这个在合适的简报上离它并不远。）

所以这是诚实的结论。来自 Gemini 3.5 Flash 的输出质量是真实的，但不一致。给它一个大胆、现代、有主见的简报，它会大放异彩。给它一个「专业默认」的简报，它会伸手去拿一些陈旧的东西。在把它用于任何面向客户的东西之前，这值得知道，因为在页面渲染出来之前，你无法预测会得到哪个版本。

## 它在哪里崩掉：token 限制和桌面应用

这是我的测试结束的地方。我是说，结束了。

在两个落地页和一个只建了一半的扑克终端应用之后，我用完了 token。配额耗尽。我真的无法完成测试我本应评测的东西，这是一种特殊且略带荒谬的挫败感。三个真实任务。那就是全部运行。

而且我不是异类。研究大声地支持这一点。在 Google 自己的开发者论坛上，人们报告[一个完整的每日配额在单个琐碎提示上就被烧光](https://discuss.ai.google.dev/t/im-done-with-antigravity/145455)。一位用户说，仅仅是请求一个 `AGENTS.md` 文件就吃掉了全部额度。其他人描述了一个从 Flash 到 Pro 的升级循环：智能体在任务中途悄悄把自己升级到更贵的 Pro 模型，并在几天内耗尽一周的 Pro 配额。如果你曾经看着用量仪表转个不停却不知道为什么，你会立刻认出这种感觉。

桌面应用本身呢？简陋。我一直等着找到那个让它在有意义程度上区别于我用过的每一个其他编码智能体应用的功能，结果没找到。它是一个套着窗口的智能体运行器。功能上没问题，当然，但「功能上没问题」不是切换的理由，而且在十五年的工具更替之后，我学会了怀疑任何发布时看起来如此普通的东西。一个 2.0 发布应该感觉像一款自信的产品。这个感觉像一个改了名字的 1.0。

我个人没有遇到 OAuth 问题，但我不提它们就是对你的失职，因为它们在发布时到处都是。多名开发者报告付费 Pro 订阅无法在桌面应用上完成身份验证，OAuth 重定向根本没有完成。应用在免费账户上运行正常，然后在付费账户上坏掉，这几乎是发布时最糟糕的故障模式。人们付了 Google 钱，却得到了更差的体验。

## 没人预先提到的定价陷阱

这是实际改变我想法的部分，所以请继续听我说。

从表面上看，Gemini 3.5 Flash 的定价看起来合理。每百万输入 token 1.50 美元，每百万输出 token 9.00 美元，比 Gemini 3.1 Pro 每个 token 便宜大约 25%。还算便宜。还算 Flash。那种你扫一眼不加思考就翻过去的数字。

然后 [Artificial Analysis](https://artificialanalysis.ai/articles/gemini-3-5-flash-everything-you-need-to-know) 认真算了账，故事就崩了。在 Gemini 3.5 Flash 上运行他们的 Intelligence Index 基准测试套件花费了 1,552 美元。这是前代 Flash 模型运行完全相同套件成本的 5.5 倍。而且它比理应更贵的 Gemini 3.1 Pro 还贵 74%。

再读一遍，因为我不得不读了一遍。那个「便宜」的模型运行成本比贵的那个更高。

为什么会这样？冗长程度和轮次数量。[The Decoder](https://the-decoder.com/googles-gemini-3-5-flash-follows-anthropic-and-openai-in-making-newer-ai-models-significantly-pricier/) 总结了同样的数据，指出 Flash 每个任务平均 49 个智能体轮次，比测试过的任何其他模型都多。Gemini 3.1 Pro 完成同样的工作需要 23 轮。那些额外的每一轮都是 token，而推理 token 按输出费率计费。模型很快，但它没完没了地健谈，当你按字付钱时，健谈很快就会变得昂贵。这与我评测 [DeepSeek V4](https://thomas-wiegold.com/blog/deepseek-v4-review/) 时指出的是同一种定价蔓延模式，只是这次它藏在一个被营销为预算选项的模型里面。

这是我的诚实解读。Flash 层级模型的全部意义就是「便宜且快速」。如果 Flash 如此吞噬 token，那么这个承诺中便宜的那一半就只是被打破了。而如果它不便宜，把它加入你的技术栈的主要理由就基本蒸发了。仅凭速度无法支付月底的 API 账单。你可以通过更严格的提示挽回其中一部分，而且良好的提示纪律在这里比以往任何时候都重要，但你不应该为了达到它宣传的价格而与模型搏斗。

## 你应该切换吗？我的 Google Antigravity 2.0 评测结论

首先让我在真正应得的地方给予肯定。

Google 发布的基准测试站得住脚。当独立测试者重新运行它们时，分数[匹配到小数位](https://www.digitalapplied.com/blog/gemini-3-5-flash-5-day-benchmarks-independent-eval-roundup)。没有基准测试造假，没有创造性解读。Gemini 3.5 Flash 确实在 Google 选择放在幻灯片上的大多数测试中击败了 Gemini 3.1 Pro。

问题在于「选择放在幻灯片上」这个短语。在 Artificial Analysis 更广泛的 Intelligence Index 上，Flash 总体排名大约第 7 到第 8，落后于 GPT-5.5 和 Claude Opus 4.7。而在 SWE-Bench Pro，这个最接近真实世界重构工作的基准测试上，Opus 4.7 以 64.3% 对 55.1% 舒适领先。快速且聪明，是的。前沿领先，不是。「赢得 Google 挑选的基准测试」和「普遍赢得基准测试」之间的差距，就是整篇评测的一句话总结。

所以我会切换吗？不会。而且老实说，这真的不是因为发布错误，Google 大概会修补那些。

我已经在用 Claude、ChatGPT、[OpenCode](https://thomas-wiegold.com/blog/opencode-go-review/) 和 Cursor。那是四个订阅、四个我很熟悉的工具，坦白说已经比我所需要的更多。要让 Antigravity 2.0 赢得第五个位置，它必须做到那四个做不到的事，而即使配额允许我进行这次短暂运行，我也无法告诉你那件事是什么。并行多智能体编排是最接近的候选，但当 token 成本如此不可预测时，它不值得第五张账单。我对其他[光鲜的新模型发布](https://thomas-wiegold.com/blog/minimax-m-2-7-review-is-it-worth-the-hype/)也说过同样的话，它们带着比实质更多的炒作到来。

谁可能真的适合它？一个没有现成智能体编码技术栈、想要快速搭建骨架并且不介意一些粗糙边缘的人。如果你从零开始，免费公开预览是一个合理的了解机会，除了时间不花你什么。如果你已经有信任的工具，Antigravity 2.0 不会增加任何你缺少的东西。

结尾附上一个公平的免责声明：这是发布后一周。我无法在实践中充分压力测试定价，因为，嗯，我为了尝试而用完了 token。Google 说过 Gemini 3.5 Pro 会在 2026 年 6 月左右到来，那是我会认真重新审视这一切的时间点。在那之前，我保留我的四个订阅，跳过第五个。
