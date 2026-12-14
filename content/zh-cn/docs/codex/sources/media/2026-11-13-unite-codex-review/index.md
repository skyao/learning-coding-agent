---
title: "OpenAI Codex 评测：我扔给它的每个 bug 都修好了"
linkTitle: "Unite.AI 的 Codex 评测"
date: 2026-11-13
originalTitle: "OpenAI Codex Review: It Fixed Every Bug I Threw at It"
sourceUrl: "https://www.unite.ai/openai-codex-review/"
author: "Janine Heinrichs"
publisher: "Unite.AI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [实测评测, 产品形态, 开放与价格]
products: [codex]
dateNote: "date 取页面 article:published_time。"
---

{{< source-info >}}

**收录说明**：Unite.AI「AI Tools 101」栏目的评测，作者 Janine Heinrichs 自述是对其早先 Codex 评测的更新，用 ChatGPT 桌面应用（Plus 计划）做三项实际任务。直接下载网页，用 extract.py 抽取；删去栏目链接、头像与署名、站方披露声明、页尾作者简介与「Discover More」推荐；页首「Key Points」要点框照录。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者在 Mac 的 ChatGPT 桌面应用中用 Plus 计划、GPT-6.1 Sol（Medium 推理）做了三项测试：一次提示生成发票应用（6 分 21 秒，税额与总计正确）；从含糊的缺陷报告中修复自己埋入的 9 个 bug（7 分 56 秒全部修复，但结束摘要漏提其中一个）；查四家工具定价并用 Numbers 建表。文中写到 2026 年 7 月 Codex 应用并入重新设计的 ChatGPT 桌面应用，新对话默认在云端运行。主要短板是 Codex 无法在浏览器中打开自己构建的应用来验证，computer use 在授予 Mac 隐私权限前失败两次。文末与 Claude Code 等工具比较，并列出 Free 计划只能用 GPT-6 Luna 等计划限制。

**保留理由**：第三方对并入 ChatGPT 桌面应用、GPT-6 系列时期的 Codex 的上手实测，记录了耗时、权限问题与计划限额。

---

**要点**

- Codex 在没有追加任何提示的情况下，修复了一份含糊报告中埋入的全部九个 bug。
- Codex 无法在浏览器中打开自己构建的应用，因此用户必须自行验证结果。
- 在更新 Mac 隐私设置授予访问权限之前，电脑操作（computer use）失败了两次。

你可能需要做一个简单工具、修一个跑不起来的 bug，或者终于把拖了一周的对比表做出来。这些都不难，只是会吃掉一个下午的琐碎工作；如果你不会写代码，那就根本做不完。

这正是 OpenAI 想用 [Codex](https://chatgpt.com/codex/) 填补的空白。与一些 [AI 编程工具](https://www.unite.ai/best-ai-code-generators/)不同，它不只是给出代码建议。它会写文件、运行文件、测试文件，甚至能在后台点击你的其他应用来把活干完。

自从我第一次评测 Codex 以来，变化很大。它现在位于 ChatGPT 桌面应用内，运行在新的 GPT-6 系列模型上。因此，这次我不再带你逐个菜单走一遍，而是交给 Codex 三项真实任务，并评判它交回的结果。

在这篇 Codex 评测中，我会展示它的表现、让我印象深刻的地方，以及我认为它仍有不足的地方。文章最后，我会把它与我心中的前三个替代品（[Claude Code](https://claude.com/product/claude-code)、[Cursor](https://cursor.com/) 和 [Replit](https://www.unite.ai/goto/replit/)）做比较。读完后，你会知道哪款工具适合自己！

## 结论

在我三项测试中，Codex 都产出了真正可用的成果：一个能用的发票应用、全部九个埋入 bug 被修复，以及一张每个价格都正确的定价表格。薄弱之处在于检查自己的工作，因为它无法在浏览器中打开自己构建的应用。另外，电脑操作需要 Mac 权限。

## 优点与缺点

- 用一条提示在约六分钟内构建出一个可运行的发票应用。金额精确到分。
- 根据一份含糊的报告，找到并修复了我藏在测试应用里的全部九个 bug。
- 其表格中的全部 18 个价格都与官方定价页面一致。
- 告诉我它无法验证哪些内容。
- 把工作成果保存在你电脑上的文件夹中。
- 经你许可，可在 Numbers 和 Chrome 等应用的后台工作。
- 摘要让非开发者也能使用。
- 所有 ChatGPT 计划均包含，包括 Free。
- 可在 Mac、Windows、网页、iOS 和 Android 上使用。也可在你的终端或代码编辑器中使用。
- 除编程外，还能处理调研和表格。

- 三项测试中有两项我得自己核对结果，因为 Codex 无法在浏览器中测试它们。
- 在我更新 Mac 隐私设置之前，电脑操作失败了两次。
- Numbers 打不开时，它未经询问就切换到了 Excel。
- Free 计划只提供轻量的 GPT-6 Luna 模型。更多 GPT-6 Astra 用量需要 Pro。
- Plus 的限额很难预测。GPT-6.1 Sol 在五小时内可处理 15 到 160 条消息不等。
- 让 Codex 控制你电脑上的应用可能带来安全风险。
- Codex 与 Chat 和 Work 共用同一个应用，很容易被忽略。
- 它的摘要漏掉了它修复的一个 bug。

## 什么是 Codex？

Codex 是 [OpenAI](https://openai.com/) 用于软件工作的 AI 智能体。你描述想要什么，它读取你的文件、编写和编辑代码、运行命令、测试结果并回报。它[于 2025 年推出](https://openai.com/index/introducing-the-codex-app/)，最初是面向开发者的编程工具，但此后[成长为 ChatGPT 背后更大范围的引擎](https://openai.com/index/codex-for-knowledge-work/)，也是最广泛使用的 [AI 助手](https://www.unite.ai/10-best-ai-assistants/)之一。

### Codex 现在位于 ChatGPT 内部

最大的变化是 Codex 所在的位置。2026 年 7 月，OpenAI [把 Codex 应用并入了重新设计的 ChatGPT 桌面应用](https://openai.com/index/chatgpt-for-your-most-ambitious-work/)，同时加入了一个名为 ChatGPT Work 的新智能体。OpenAI 表示，每周有超过 500 万人使用 Codex。

我的桌面应用顶部有两个标签页：Chat 和 Work。你从电脑上附加项目文件夹后，编程就在 Work 中进行，而执行任务的智能体就是 Codex。

### 使用 Codex 时会发生什么

你选择一个文件夹，输入请求，Codex 就开始工作。它会显示运行日志和一份摘要，摘要带有指向其创建文件的链接，这些文件会在聊天旁边的预览窗格中打开。

新对话现在默认在云端运行，因此你可以在网页或应用中接着同一个对话继续。Codex 仍能访问你所连接电脑上的文件和应用程序。

### 背后的模型

在付费计划上，你可以选择模型和思考等级（Light 到 Extra High）。当前阵容是：

- [GPT-6.1 Sol](https://openai.com/index/introducing-gpt-6-1-sol/)：Plus 上 Codex 的默认模型，兼顾质量与速度。我在所有测试中都使用 Medium 等级。
- [GPT-6.1 Terra](https://openai.com/index/introducing-gpt-6-1-terra/)：2026 年 10 月 26 日发布的更快、更便宜的模型，专为视觉推理和电脑操作打造。
- GPT-6 Luna：轻量模型，也是我的 Free 账户唯一可用的模型。
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/)：顶级模型。Plus 获得少量额度（OpenAI 估计每五小时 [5–45 条消息](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-work-and-codex)），Pro 则多得多。

GPT-5.5（我最初评测时的模型）已于 [2026 年 10 月 14 日从 Codex 退役](https://dev.to/gabrielanhaia/codex-swapped-its-default-model-and-retired-gpt-55-in-15-days-did-your-evals-notice-df5)。

### 电脑操作

在桌面端，Codex 可以通过在后台点击和输入来操作你电脑上的其他应用（如 Chrome 或 Numbers）。

它第一次想要对某个应用使用这类访问权限时会询问：

- 本次对话允许
- 始终允许
- 拒绝

这个功能是产品中最令人印象深刻也最不可靠的部分，你会在我的测试中看到。它还扩大了智能体可以接触的范围，这也是[安全研究人员不断指出智能体攻击面问题](https://www.unite.ai/ai-agents-are-getting-smarter-and-their-attack-surface-is-getting-bigger/)的原因。

它也是最需要设置的功能。在聊天中批准每个应用还不够。你 Mac 的隐私设置也必须允许它，这是我在测试中发现的。它还让智能体可以访问更多东西，这也是[安全研究人员不断指出智能体攻击面问题](https://www.unite.ai/ai-agents-are-getting-smarter-and-their-attack-surface-is-getting-bigger/)的原因。

## Codex 最适合谁？

Codex 最适合以下人群：

- 自由职业者和小企业主只需描述自己的需求，就能构建有用的工具，例如发票生成器或客户跟踪器。不需要开发者。
- 处理旧项目的开发者可以把一份含糊的 bug 报告交给 Codex，让它找出并修复问题。它还会解释自己改了什么，这样他们不必自己翻代码。
- 有应用创意的创始人可以在几分钟内把它变成可运行的原型，然后通过聊天持续改进。这是[面向企业的 AI 工具](https://www.unite.ai/best-ai-tools-for-business/)节省时间的众多方式之一。
- 内容创作者和研究人员可以让 Codex 从官方来源查找信息，并整理成带图表和来源链接的表格。
- 已经为 ChatGPT 付费的团队可以无需额外付费试用 Codex，因此在花钱购买另一个 [AI 软件开发工具](https://www.unite.ai/7-best-ai-software-development-tools/)之前值得一试。
- 有重复性任务的 Mac 和 Windows 用户可以借助 Codex 在应用之间搬移信息，不过需要先授予正确的权限。

## Codex 主要功能

以下是我认为突出的主要功能：

- 项目文件夹：让 Codex 指向你电脑上的某个文件夹，它就会在那里读取、写入和运行文件。它产出的一切都留在你的机器上。
- 构建与测试：编写代码，然后对结果运行自己的自动化检查。
- 摘要：每项任务结束时都会总结它构建或更改了什么。
- 电脑操作：一旦你授予它使用各个应用的权限并配置好电脑设置，它就能在桌面应用和 Chrome 的后台工作。
- 内置浏览器与预览窗格：在聊天旁边打开网页和生成的文件（包括表格）。
- 带来源的互联网调研：搜索官方网站并引用所用页面。
- 云端任务：工作在 OpenAI 的服务器上继续，因此你可以在网页或 iOS 应用中接续。
- 模型与推理控制：选择 GPT-6.1 Sol、Terra、Luna 或 Astra（取决于计划），并把推理强度从 Light 设到 Extra High。
- 开发者工具：审阅并评论代码更改，选择保留或撤销哪些编辑，并跨多个代码仓库审阅更改。你还可以在 GitHub 上审阅 pull request，并从终端或代码编辑器使用 Codex。
- 插件与定时任务：连接 Slack、Google Drive 等工具，并运行周期性任务。

## 上手测试：Codex 产出了什么

我在 Mac 上的 ChatGPT 桌面应用中进行了三项测试，使用 Plus 计划、GPT-6.1 Sol 的 Medium 推理等级。

### 测试 1：用一条提示构建自由职业发票应用

第一项测试中，我跳过了常见的 [AI 网站构建器](https://www.unite.ai/best-ai-website-builders/)落地页，让 Codex 构建一个我真正能用的东西：

「帮我做一个自由职业时间跟踪和发票生成器，做成我能在浏览器里打开的网页应用。我是按小时向客户收费的自由撰稿人。」

我列出了六项要求：

1. 客户有小时费率。
2. 计时器和手动输入工时。
3. 客户有小时费率。
4. 计时器和手动输入工时。
5. 可编辑的条目。
6. 按日期范围生成发票，含 13% HST、PDF 下载和数据保存。

我还要求它能在手机上使用、在浏览器中自我测试，并告诉我哪些地方它没能弄好。

![让 Codex 构建一个自由职业时间跟踪和发票生成器网页应用。](images/img-01-8986a4.webp)

6 分 21 秒后，Codex 交付了「Billable」，一个 27 KB 的 HTML 文件，无需安装或账号。它甚至自己写了 PDF 生成器。

![用 Codex 构建的发票生成器。](images/img-02-a4272c.webp)

然后我实际用了起来。我添加了两个客户（其中一个费率是 $87.50/小时），运行计时器，记录了五条条目（其中一条是 10 月的，一条属于另一个客户），编辑了一条，删除了另一条，并为 11 月 1 日至 11 日生成了一张发票。

发票包含了正确的三条条目，排除了 10 月的工作和另一个客户的工时。算术也精确到分：

| 条目 | Codex 的结果 | 是否正确？ |
| --- | --- | --- |
| 3.25 h × $87.50 | $284.38 | ✅ |
| 1.333 h × $87.50 | $116.64 | ✅ |
| 计时器条目（4 秒） | $0.10 | ✅ |
| 小计 | $401.12 | ✅ |
| HST（13%） | $52.15 | ✅ |
| 总计（CAD） | $453.27 | ✅ |

PDF 下载下来是一页发票。

![Codex 创建的自由职业时间跟踪和发票生成器生成的发票 PDF。](images/img-03-3de171.webp)

在移动端，侧边栏变成了顶部菜单，没有横向滚动，按钮也容易点按。

![Codex 创建的自由职业时间跟踪和发票生成器的移动版。](images/img-04-84a4b8.webp)

#### 我的看法

如果我有客户并且按小时收费，作为自由职业者我会真的使用这个工具。第一次尝试一切就顺畅运行，而且它做出了我没要求的明智选择。每条时间条目都会保存当时收取的小时费率，所以如果你之后提高某个客户的费率，之前的工作不会受影响。

但它并不完美：

- Codex 承认它无法测试计时器、保存、下载或手机布局，因为「浏览器阻止了本地预览」。测试只能由我来做。
- 输入奇怪的数字时，工时会显示得很怪。我的 1.333 小时在发票上显示成「1.3331 h」。
- PDF 没有到期日或付款条款（我没要求，但真实发票需要这些）。
- 数据只保存在那一个浏览器中，没有备份或导出。

我会在加一条追加提示、补上付款条款和导出按钮之后使用它。

### 测试 2：根据含糊的 bug 报告查找并修复 bug

下一项测试中，我构建了一个小型预算跟踪应用，并故意加入了九个 bug。有些 bug 会让总计把数字当作文本拼接而不是相加，另一个会让删除按钮删错条目。甚至还有一个安全缺陷，允许通过支出名称执行代码。

然后我给 Codex 一份人们实际会发来的那种 bug 报告：「一直有人跟我说这个预算应用坏了。我不知道哪里出了问题。找出并修复你能找到的每一个 bug，测试你的修复，然后给我一份通俗的清单，说明哪里坏了、你改了什么。」

![授予 Codex 使用 Google Chrome 的权限。](images/img-05-53054e.webp)

Codex 工作了 7 分 56 秒。中途它请求使用 Google Chrome 的权限，以便测试应用，我允许了本次对话使用。

![Codex 为一个应用生成两列表格，列出哪里坏了、改了什么。](images/img-06-28bd65.webp)

它返回了一张两列表格，列出哪里坏了、改了什么，并称十一项自动化检查通过。我对照自己的 bug 清单做了检查：

| 埋入的 bug | 是否修复？ |
| --- | --- |
| 每次提交都会刷新页面，清空条目 | ✅（但摘要中未提及） |
| 金额被当作文本相加而非数字 | ✅ |
| 剩余余额计算方向反了 | ✅ |
| 收入为空时显示「NaN%」 | ✅ |
| 以一个名称保存，却从另一个名称加载 | ✅ |
| 删除操作删错了支出 | ✅ |
| 类似 $0.30000000000000004 的舍入误差 | ✅ |
| 支出名称可以执行代码（安全） | ✅ |
| 手机上的布局错乱 | ✅ |

前后对比一目了然。同样的三笔支出，坏掉的应用显示总支出为「$01450312.40156」，已花掉收入的 36,258%。修复后的版本显示 $1,918.40、剩余 $2,081.60，以及 48%。

![用 Codex 修复预算应用的前后对比。](images/img-07-6a1c3c.webp)

#### 我的看法

Codex 从一份几乎没提供信息的 bug 报告中修复了全部九个 bug，而且不需要任何追加提示。对于读不懂代码的人来说，这决定了是凑合用一个坏掉的应用，还是花钱请开发者来找问题。

不过，它的摘要只提到了九个 bug 中的八个（它修复了页面刷新的 bug 却没有说明），所以不要把它当作完整的审计。而且 Chrome 超时了，因此它无法在真实浏览器中检查自己的修复。

### 测试 3：调研价格并在 Numbers 中构建表格

最后一项测试，我让 Codex 查看 Codex、Claude Code、Cursor 和 Replit 的官方定价页面，然后在我 Mac 上打开 Numbers，构建一张对比表格。我要求每个计划一行、每个工具最便宜付费计划的柱状图，以及来源 URL，保存为「AI Coding Tool Pricing」。

Codex 调研了全部四个定价页面，然后请求使用 Numbers 的权限。我允许了。

结果：「Numbers 在你的 Mac 上打不开，所以我把工作簿保存成了 Excel 格式。」总共耗时 3 分 48 秒。

![Codex 中 AI Coding Tool Pricing 的 Excel 表格。](images/img-08-6252ac.webp)

表格本身很扎实：18 个具体计划，每个都有月价、一行内容摘要和来源 URL，还有一张由实时公式驱动的图表。我对照官方页面核对了每个价格，18 个全部正确。

![Codex 生成的 Excel 柱状图，展示最便宜的 AI 编程工具。](images/img-09-a35d0c.webp)

由于电脑操作此时已经失败了两次（测试 2 中的 Chrome 和这里的 Numbers），我检查了 Mac 的隐私设置，给了 ChatGPT 它要求的访问权限。然后我让 Codex 再试一次。

仅用 3 分 10 秒，它就在 Numbers 中打开了工作簿，确认全部 18 行、URL 和图表都正确迁移，并保存为原生 .numbers 文件。

![Codex 在 Numbers 中生成的 AI Coding Tool Pricing。](images/img-10-f58934.webp)

#### 我的看法

调研非常出色，这类跟踪表你本来可能得手工搭建，或者花钱买一个[分析与报表工具](https://www.unite.ai/ai-tools-for-embedded-analytics-and-reporting/)。全部 18 个价格都正确，尤其其中一些在过去一个月里变过，这比我预期的大多数初稿都好。

但人的判断仍然重要。图表把 ChatGPT Go（$8）和 Claude Pro（$20）当作各工具「最便宜的付费计划」来比较，技术上正确却有误导性。Go 只包含轻量的 Luna 模型。发表前我还会再核对几个计划描述。

电脑操作确实能工作，但需要一些大多数人不知道怎么做的设置。而且失败时，Codex 没有停下来询问。它切换到了 Excel 文件，事后才提到，没有解释 Numbers 为什么打不开或如何修复。

## 结果与输出质量

输出质量比我预期好。发票算术在六行上精确到分，bug 修复经得起我做的每一项检查，表格中的每个价格都与来源一致。三项产出都不需要修复。

它们真正需要的编辑关乎判断力，而非正确性：发票上的付款条款、对改动给出更详细的说明，以及更公平的图表比较。与此同时，速度稳定在每项任务约 3 到 8 分钟，除了批准应用访问之外无需任何手把手指导。

最大的弱点是测试。在两个构建或修复应用的测试中，Codex 都无法在浏览器中打开它来逐项点击。它的浏览器阻止了本地文件，而在我设置好 Mac 隐私权限之前 Chrome 超时了。它转而依赖自动化检查，并对此坦诚，但你仍然需要自己测试结果。

电脑操作需要的设置比我预期多。在聊天中批准每个应用还不够：我 Mac 的隐私设置也必须允许它。在此之前，Chrome 超时，Numbers 打不开。设置到位后，它顺利打开了 Numbers 并保存了文件。

## 如何使用 Codex

以下是一些对结果影响很大的做法：

1. 从 [chatgpt.com/codex](https://chatgpt.com/codex/) 下载 ChatGPT 桌面应用。我所有测试都使用 GPT-6.1 Sol，需要 Plus 或更高计划。Free 和 Go 只包含更轻量的 GPT-6 Luna 模型，结果可能不同。
2. 给 Codex 一个专用文件夹。Codex 可以读取、编辑和运行你附加的项目文件夹中的任何内容，所以不要把它指向整个「文稿」文件夹。
3. 先设置权限。对于电脑操作，在 Mac 的「隐私与安全性」设置中[授予 ChatGPT 辅助功能和屏幕录制权限](https://learn.chatgpt.com/docs/computer-use)。这本可以让我免于那几次失败的尝试。
4. 描述结果，而不是步骤。一点[提示词工程](https://www.unite.ai/prompt-engineering-courses/)会有帮助。列出你需要什么，并要求它告诉你哪些地方没能弄好。
5. 自己测试输出。Codex 的摘要很清晰，但不会列出每一处改动。在依赖它之前，打开它构建的东西试一试。

## 前三款 Codex 替代品

以下是我试过并愿意推荐的 Codex 最佳替代品。

### [Claude Code](https://claude.com/product/claude-code)

Claude Code 是 Anthropic 的编程智能体，也是 Codex 最接近的对手。它可以在终端、[VS Code 等 IDE](https://code.claude.com/docs/en/vs-code)、桌面端和网页上工作。它包含在 Claude Pro 中，Max 和 Ultra 计划会提高用量限额。

在我测试的档位（ChatGPT Plus 对 Claude Pro），两款工具价格相近，而且都捆绑在一个更广泛的 AI 助手中，该助手也能处理调研、表格和电脑操作。Codex 最便宜的付费计划是 ChatGPT Go，但它在桌面应用中只包含更轻量的 Luna 模型。

实际选择归结为你已经在为哪个助手付费。Pro 的用量限额按[五小时和每周窗口](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan#h_62ccc00135)重置，和 ChatGPT Plus 很像。

如果你的大部分工作都在现有代码库中，而且你已经在用 Claude，就选 Claude Code。否则，如果你想要一个订阅同时覆盖编程和日常任务，就选 Codex。

阅读我的 [Claude AI 评测](https://www.unite.ai/claude-ai-review/)，或访问 [Claude Code](https://claude.com/product/claude-code)！

### [Cursor](https://cursor.com/)

Cursor 是构建在 VS Code 之上的 AI 代码编辑器，把自动补全、多文件编辑和智能体内置到你写代码的地方。我最初测试它时，它在几秒内就用 Tailwind 和本地存储构建了一个习惯跟踪应用。

此后 Cursor 变化很大。[SpaceX 于 2026 年 8 月收购了 Cursor](https://cursor.com/blog/joining-spacex)，自 10 月起它通过「[The X Subscription](https://cursor.com/help/the-x-subscription/overview)」销售。Cursor Plus 只使用 Grok 和 Cursor 自有模型。Premium 增加云端智能体和 Bugbot 代码审查，但 Claude 和 GPT 模型按 API 费率单独计费。

差别在于控制力。Cursor 让你留在编辑器里，逐行审查更改。而当你更愿意把整个任务交出去、评判最终结果时，Codex 更合适，而且它不会为你计划内的 OpenAI 顶级模型额外收费。

阅读我的 [Cursor AI 评测](https://www.unite.ai/cursor-ai-review/)，或访问 [Cursor](https://cursor.com/)！

### [Replit](https://www.unite.ai/goto/replit/)

Replit 是一个在线工作区，[Replit Agent 4](https://replit.com/blog/introducing-agent-4-built-for-creativity) 可以通过聊天规划、构建、测试和发布应用。它会为你设置数据库，有一个用于设计稿和应用界面的可视化 [Design Canvas](https://docs.replit.com/design/canvas)，发布功能也内置于同一工作区。

Codex 也可以通过 [OpenAI 的 Sites 功能](https://learn.chatgpt.com/docs/sites)发布。但在我的测试中，它把应用保存成了电脑上的文件，我没有尝试发布。Replit 从一开始就围绕托管构建。

入门价格相近。不过，对于处理电脑上已有的文件与项目，Codex 是更好的选择；而对于想要在线运行的非开发者，Replit 更合适。

阅读我的 [Replit 评测](https://www.unite.ai/replit-ai-review/)，或访问 [Replit](https://www.unite.ai/goto/replit/)！

## Codex 评测：适合你的工具吗？

我原本预计 Codex 干活很快，但仍需要大量修复。结果比我想的好。Codex 构建了一个可用的发票应用，税额计算毫无差错；修复了我藏起来的全部九个 bug；在表格中把 18 个价格全部做对。这些产出都不需要修复。

最让我惊讶的是那些细小而周全的决策，比如把每条时间条目锁定在记录时的小时费率上，这样提高客户费率不会改变旧发票。这些是细心的开发者才会做的选择。

让我失望的是验证。Codex 很少能在浏览器中测试自己的工作，它忘了提及自己所做的其中一处修复，而且在我更改 Mac 隐私设置之前，电脑操作失败了两次。

如果你已经付费订阅 ChatGPT Plus，Codex 显然值得，尤其是你本来就在付费。自由职业者、企业主和小团队可以用它构建真正能用的工具。不过，长期在现有代码库中工作的开发者可能仍更偏爱 [Claude Code](https://claude.com/product/claude-code) 或 [Cursor](https://cursor.com/)，而任何想不碰文件就发布应用的人应该看看 [Replit](https://www.unite.ai/goto/replit/)。

感谢阅读我的 Codex 评测！希望它对你有帮助。如果你想自己试用 Codex，可以[免费注册](https://chatgpt.com/codex/)，看看它能为你构建什么。

## 常见问题

### Codex 免费吗？

是的，Codex 免费。ChatGPT 的 Free 计划包含 Codex，可在桌面应用中完成快速编程任务，但我的 Free 账户只提供轻量的 GPT-6 Luna 模型。Go 增加更多用量，Plus 则完全解锁 GPT-6.1 Sol 和 Terra。

### Codex 比 Claude Code 更好吗？

就「哪个更好」而言，Codex 和 Claude Code 都没有压倒性胜出。在我的测试中，Codex 擅长根据含糊指令构建新工具和修复 bug。它也能处理表格等非编程工作。而 Claude Code 更专注于在大型现有代码库中工作。如果你已经为其中一个付费，先试那一个。

### Codex 能使用我的电脑吗？

可以，在 Mac 和 Windows 桌面应用中，Codex 能使用你的电脑。它可以在后台操作 Chrome 和 Numbers 等应用，并且会为每个应用请求权限。在 Mac 上，你还需要在「系统设置」中授予 ChatGPT 辅助功能和屏幕录制权限。缺少这些权限时，它在我的测试中失败了。

### 使用 Codex 安全吗？

只要你留意使用，Codex 是安全的。它只在你批准的文件夹中工作，并且在使用你电脑上的每个应用之前都会询问。你可以在 OpenAI 的[审批与安全设置](https://developers.openai.com/codex/agent-approvals-security)中选择它在多大程度上无需询问即可行事。给它一个专用项目文件夹，并在用于重要事项之前审查它的更改。
