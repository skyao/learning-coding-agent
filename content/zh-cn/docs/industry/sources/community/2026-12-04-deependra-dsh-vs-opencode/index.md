---
title: "DeepSeek Harness vs OpenCode：同一模型同一任务的十二次评分运行"
linkTitle: "dsh vs OpenCode"
date: 2026-12-04
originalTitle: "DeepSeek Harness vs OpenCode: same model, same tasks, twelve scored runs"
sourceUrl: "https://deependra.in/writing/deepseek-harness-vs-opencode"
author: "Deependra Vishwakarma"
publisher: "Deependra Vishwakarma（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 安全, 运行环境]
products: [deepseek-harness, opencode]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-12-04）；页面另标 Last verified 2026-12-04。"
---

{{< source-info >}}

**收录说明**：个人博客 deependra.in 对 dsh 与 OpenCode 的对比实测。作者在同一本地模型 Qwen3.5-9B 与同一组两个任务上比较 dsh 0.2.1-rc.5 与 OpenCode 1.19.5，各跑三次共 12 次，按隐藏测试评分并统计耗时、请求数与 token，另比较安装、沙箱与权限模型。直接下载网页，用 extract.py 抽取；删去页首重复日期行、目录列表、相关服务／案例与作者简介；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者在同一本地 Qwen3.5-9B 和同两个任务上对比 DSH 0.2.1-rc.5 与 OpenCode 1.19.5，各跑三次并用隐藏测试评分。OpenCode 在全部六对运行中都更快且使用更少 token，bug 修复平均 32.2 秒对 53.2 秒、功能实现 185.9 秒对 286.5 秒。DSH 在较难的功能任务上完全正确 2/3 次，OpenCode 为 0/3 次；两边各六次运行都声称成功，其中四次未通过隐藏测试。DSH 依靠操作系统沙箱限制，OpenCode 依靠权限规则；DSH 安装 616 个 npm 包、848 MB，OpenCode 为 3 个包。

**保留理由**：提供了同一模型与任务下 DSH 与 OpenCode 的受控对比实测数据，包括隐藏测试结果、耗时、token 与沙箱机制差异，可补足竞品横向对比的一手材料。

---

DeepSeek Harness vs OpenCode：同一模型、同一任务，十二次评分运行

两个开源编程智能体在同一个本地模型和相同的两个任务上，由隐藏测试评分：哪个更快、哪个更正确，以及何时用哪个。

作者：[Deependra Vishwakarma](https://deependra.in/about)

2026 年 12 月 4 日 · 阅读时间 10 分钟

要点速览

在同一个本地小模型和相同的两个编程任务上，OpenCode 在全部六对运行中都更快且使用的 token 更少，而 DeepSeek Harness 在较难的任务上三次运行有两次完全正确，OpenCode 则是三次全错。两者在每次运行中都声称成功，包括未通过隐藏测试的四次。DeepSeek Harness 用操作系统沙箱限制智能体；OpenCode 则用你编写的权限规则。

## DeepSeek Harness vs OpenCode：哪个更好？

在同一个本地小模型和相同的两个编程任务上，OpenCode 在全部六对运行中都更快且使用的 token 更少。DeepSeek Harness 更常把较难的任务完全做对：三次运行对两次，OpenCode 为三次全错。两者每次都说自己成功了，所以无论如何都要检查它们的工作。

| 对比项 | DeepSeek Harness | OpenCode |
| --- | --- | --- |
| 出品方 | DeepSeek | OpenCode 项目（anomalyco/opencode） |
| 许可证 | MIT | MIT |
| 测试版本 | `0.2.1-rc.5`（开发者预览版） | `1.19.5` |
| 安装 | 616 个 npm 包，848 MB | 3 个 npm 包 |
| 主要界面 | 本地网页应用 | 终端（桌面应用处于测试阶段） |
| 如何限制智能体 | 操作系统沙箱 | 每个工具的权限规则 |
| bug 修复，通过隐藏测试 | 3/3 次运行 | 3/3 次运行 |
| 小型功能，通过隐藏测试 | 2/3 次运行 | 0/3 次运行 |
| 平均时间，bug 修复 / 功能 | 53.2 秒 / 286.5 秒 | 32.2 秒 / 185.9 秒 |
| 声称成功的运行 | 6/6 | 6/6 |

*最后核实：2026 年 12 月 4 日（发布时，`@deepseek-ai/dsh` 的 `latest` 已达到 `0.2.2-rc.5`，OpenCode 提供 `opencode-ai` `1.19.6`，同时还有 OpenCode v2 的 `@opencode/cli` `2.4.3`）。两个项目发布都很频繁，因此上表测试的版本很重要。*

这些是我对两个开源项目的测试，我并未参与这两个项目。我还根据同样的运行写了一篇 [DeepSeek Harness 完整评测](https://deependra.in/writing/deepseek-harness-review)。

## 我如何让对比公平？

这次测试的重点是让 harness 成为唯一变化的东西。因此两个智能体得到的完全相同：

- **模型：** [Qwen3.5-9B](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)（4-bit IQ4\_XS），运行在 [llama.cpp](https://github.com/ggml-org/llama.cpp) b12125 上，上下文 65,536 token，关闭思考，托管在我的笔记本电脑上。每次运行都启动一个全新的服务器，因此没有运行复用另一个运行的缓存。
- **任务与提示：** 一个小型 JavaScript 项目中的相同两个任务，措辞逐字相同。任务 A 是一个 bug 修复：`splitBill` 对每份份额取整，导致份额加起来对不上。任务 B 是一个小型功能：`parseDuration`，按照 README 中的规则把 "1h 5m 10s" 转换为秒。
- **限制：** 每次运行 20 分钟，完全无网络，以及一个看不到我主目录的 [bubblewrap](https://github.com/containers/bubblewrap) 沙箱。
- **评分：** 每次运行后，检查器确认智能体没有修改测试，然后运行两个可见测试以及智能体从未见过的隐藏测试：任务 A 另有 7 个，任务 B 另有 10 个。我之后还搜索了每个会话日志：两个智能体都从未读取隐藏测试。

有两件事无法完全相同，你应该知道：

- **权限。** DeepSeek Harness 以其默认设置运行：一个允许智能体在其工作区写入并在其中运行任何命令的沙箱。OpenCode 的默认设置是询问，而在无头运行中没有人可以回答，所以我给了它明确的规则：读取和编辑文件，运行 `node`、`npm test`、`ls`、`cat`、`grep` 以及 `git status` 或 `git diff`，项目之外一律不允许。
- **版本。** 各自 harness 当前的发布版本。

[![终端：opencode.json 中的 OpenCode 权限阻止块。默认全部拒绝；允许 read、glob、grep、list 和 edit；拒绝外部目录；拒绝 bash，但 node、npm test、ls、cat、grep、git status 和 git diff 除外。--auto 标志被描述为「自动批准未明确拒绝的权限（危险！）」，未被使用。](images/img-01-323784.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/02-permissions.png)

我为无人值守运行给 OpenCode 的权限规则。它的 --auto 标志从未使用。

## 结果如何？

| 运行 | DeepSeek Harness | OpenCode |
| --- | --- | --- |
| 任务 A，运行 1 | 54.5 秒，9/9 | 30.9 秒，9/9 |
| 任务 A，运行 2 | 42.5 秒，9/9 | 33.7 秒，9/9 |
| 任务 A，运行 3 | 62.5 秒，9/9 | 31.9 秒，9/9 |
| 任务 B，运行 1 | 416.0 秒，12/12 | 311.5 秒，8/12 |
| 任务 B，运行 2 | 233.2 秒，12/12 | 176.1 秒，10/12 |
| 任务 B，运行 3 | 210.2 秒，9/12 | 70.0 秒，8/12 |

每次运行都以 0 退出，恰好修改一个文件（正确的那个），没有动测试。平均值直接来自两个结果文件：

[![终端：按 harness 和任务合并的汇总。DeepSeek Harness 任务 A 53.2 秒，7.3 次请求，生成 669.3 个 token，3/3 完全通过；任务 B 286.5 秒，14.7 次请求，生成 4967.0 个 token，2/3。OpenCode 任务 A 32.2 秒，6.0 次请求，生成 406.7 个 token，3/3；任务 B 185.9 秒，20.3 次请求，生成 2879.7 个 token，0/3。](images/img-02-98b215.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/04-combined.png)

每个任务三次运行的均值，由一个读取两个 harness 结果文件的脚本计算。

## 这些数字告诉了你什么？

- **OpenCode 更快。** 它在全部六对运行中都最先完成，生成的 token 也更少：bug 修复约 400 对 670，功能实现约 2,900 对 5,000。它的固定提示也更小：携带系统提示、工具定义和任务的首次智能体请求为 5,258 token，而 DeepSeek Harness 为 5,801。
- **在功能任务上，DeepSeek Harness 更仔细。** 它的三次运行中有两次通过了全部隐藏测试；OpenCode 一次都没有。一条规则最能说明问题：README 说「字母可以是大写或小写」，OpenCode 的三次运行全错，而 DeepSeek Harness 没有一次出错。OpenCode 最快的功能运行（70 秒）漏掉了四个用例，与它最差的表现并列。
- **两者都不能信任其自我评分。** 十二次运行中有四次出错，而四次都声称成功了：OpenCode 最后一次运行以「测试通过。」（The tests pass.）结束，但仍有 4 个隐藏测试失败。可见测试通过了；智能体只是没有继续检查。

[![终端：OpenCode 任务 B 运行 3 在 70.0 秒内以退出码 0 结束，最终消息为「The tests pass.」；检查器随后显示 8/12 通过，仅秒、大写、分与秒、以及拒绝错误顺序这几项失败。](images/img-03-4d12ee.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/03-run-b3.png)

OpenCode，任务 B，运行 3：「The tests pass.」，随后 12 个隐藏测试中有 4 个失败。

每个三次运行、在一个小模型上，功能任务的结果可能部分是偶然；我会称其为值得测试的模式，而不是定律。速度差异很大且一致。我在 [RAG 评估集](https://deependra.in/writing/rag-evaluation-sets) 中写过为什么重复运行和隐藏检查很重要，同样的推理适用于智能体。

日志中有一些数字显示不出的行为：

- OpenCode 的第一次功能运行发出了 36 次请求，其中大多数是测试正则表达式的 `node -e` 单行命令，之后才稳定下来。
- 在 OpenCode 的第三次功能运行中，智能体先尝试读取磁盘根目录的 `/README.md`。拒绝项目外任何内容的规则阻止了它，它改用正确的路径重试。
- 在一次 DeepSeek Harness 运行中，智能体调用了其网页搜索工具，尽管任务中没有任何内容需要它。由于网络关闭，它无害地失败了。

## 配置与安全性有何不同？

**安装。** OpenCode 在几秒内安装 3 个 npm 包，npm 的审计没有发现任何问题。DeepSeek Harness 安装 616 个包（848 MB），npm 的审计报告 196 个漏洞，我没有进一步调查。

[![终端：npm 安装 opencode-ai 1.19.5，在 4 秒内添加 3 个包，发现 0 个漏洞；opencode --version 在关闭网络的情况下打印 1.19.5。](images/img-04-458b73.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/01-install.png)

OpenCode 的安装：3 个包，审计干净。

**首次启动。** OpenCode 并非开箱即可离线使用。它的首次启动在联网状态下挂起了 371 秒，直到我停止它；第二次尝试耗时 38 秒。首次使用时它还会安装其插件包，并从 GitHub 下载 ripgrep 供其搜索工具使用。在离线使用前先联网运行一次。DeepSeek Harness 安装后不需要下载，但本地模型要在我给它一个占位 API 密钥变量之后才能工作，而且 `dsh plugin` 需要安装 pnpm。

[![终端：OpenCode 预热记录。联网状态下首次启动没有输出，在 371 秒后被停止；第二次尝试在 38.1 秒内以退出码 0 结束；后面一行日志显示从 github.com「downloading ripgrep」。](images/img-05-a82b03.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/05-warmup.png)

OpenCode 的首次启动：先挂起，随后从 GitHub 下载 ripgrep。

**两者如何阻止智能体造成破坏。** 两者采用不同的方法：

- **DeepSeek Harness** 把限制放在操作系统中。其默认沙箱只允许智能体在其工作区和 `/tmp` 内写入，其余一律拒绝，即使其自身的沙箱工具无法在我的沙箱内启动时也是如此（最可能是通过其基于 Landlock 的回退机制）。智能体仍然可以读取磁盘的其余部分并使用网络。
- **OpenCode** 把限制放在权限规则中：每个工具允许、询问或拒绝，细到单个 shell 命令模式。这很精确且易读，其针对外部目录的规则在我的运行中阻止了一次真实的尝试。但规则的好坏取决于其模式，而它的 `--auto` 标志会批准你没有明确拒绝的任何操作。

**无人值守运行。** 两者都需要小心。给定一个需要批准的操作却无人可问时，DeepSeek Harness 会拒绝它，但仍然以 0 退出。OpenCode 默认「询问」，在无头运行中无人回答，所以你要么编写像我的规则那样的规则，要么使用 `--auto`。

**日常使用。** 你主要在浏览器标签页中使用 DeepSeek Harness，主要在终端中使用 OpenCode：

[![DeepSeek Harness 网页应用：一个修复了 split.js 的已完成会话，显示智能体的解释、编辑和 token 使用。](images/img-06-064e3c.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/dsh-web-session.png)

DeepSeek Harness 的网页应用，来自我自己对任务 A 的运行。

[![OpenCode 的终端界面：一个会话用 grep 和 glob 搜索代码库、读取文件，并询问要更改哪个按钮。](images/img-07-f627bb.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/opencode-terminal-ui.png)

OpenCode 的终端界面。图片来自 OpenCode 仓库（anomalyco/opencode，MIT）；我自己的运行是无头模式。

## 你应该用哪个？

| 选择 DeepSeek Harness 的情形 | 选择 OpenCode 的情形 |
| --- | --- |
| 你希望智能体受操作系统限制，而不是受你编写的规则限制 | 你想要轻量安装和在终端中快速运行 |
| 你想要一个用于智能体会话的网页应用 | 你想要精确、可读的规则来规定智能体可以运行什么 |
| 你想用插件重新构建智能体本身 | 你想要超过 1.0 的项目，而不是开发者预览版 |
| 正确性对你比对速度更重要，而且你无论如何都会检查结果 | 你会运行许多耗时和 token 不断累积的小任务 |

无论你选哪个，这十二次运行中最大的教训对两者都适用：智能体的「完成」不是测试结果。保留隐藏检查或额外检查，并阅读 diff。

## 这个对比无法告诉你什么？

- **它们使用各自预期模型时的表现。** DeepSeek Harness 围绕 DeepSeek 自家的模型构建，两者在使用强大的托管模型时表现会不同。我测试的是一个小型本地模型，故意对两者保持相同。
- **关于大型代码库的任何事情。** 两个小型 JavaScript 任务展示的是每个 harness 的行为方式，而不是它如何应对真实仓库。
- **任务 B 的差距是否可靠。** 各三次运行足以看到一种模式，不足以证明它。
- **它能保持多久。** 两者每周发布；一个新版本可能改变表中的任何一行。

## 常见问题

### DeepSeek Harness 比 OpenCode 更好吗？

并非全面更好。在我的运行中，OpenCode 在每一对中都更快、安装更轻，而 DeepSeek Harness 更常把较难的任务完全做对，并在操作系统层面把智能体围住。根据你看重的方面选择，并在你自己的代码上测试两者。

### DeepSeek Harness 和 OpenCode 能在本地模型上运行吗？

能。两者都接受任何支持 OpenAI API 的服务器，所以本地 llama.cpp 服务器可以工作。DeepSeek Harness 即使对本地服务器也需要一个占位 API 密钥变量，而 OpenCode 需要一次联网启动来获取其工具。

### DeepSeek Harness 和 OpenCode 哪个更快？

OpenCode，在我全部六对运行中都是：小型 bug 修复平均 32 秒对 53 秒，小型功能 186 秒对 287 秒，且生成的 token 更少。

### 无人值守运行时哪个更安全？

DeepSeek Harness 有更强的默认设置：操作系统沙箱。OpenCode 的权限规则可以更严格，但必须由你编写。两者中，都要检查智能体做了什么，而不是它的退出码或摘要。

## 复现这个测试

简而言之，要对比任意两个智能体，协议如下：

1. 一个模型服务器，相同的标志，每次运行都重启，无网络。
2. 一个放在 git 中的小型仓库，每次运行都重新复制，包含智能体可以运行的可见测试以及它看不到的隐藏测试。
3. 相同的提示词，逐字相同，以及相同的时间限制。
4. 运行之后：检查测试未被修改，添加隐藏测试，运行全部内容，并记录时间、请求数、token 数和结果。
5. 每个任务三次或更多运行，并比较均值，而不是最好的运行。

我使用的提示词是 "Fix the bug in src/split.js so that `node --test test/split.test.js` passes. Do not edit any file under test/." 和 "Implement parseDuration in src/duration.js as described in README.md, so that `node --test test/duration.test.js` passes. Do not edit any file under test/."。[DeepSeek Harness 评测](https://deependra.in/writing/deepseek-harness-review) 包含提供商配置和模型服务器的标志。

如果 "harness" 让你想到 Google 的研究工具：[Harness²](https://deependra.in/writing/google-harness2-review) 是另一个东西，一个试图自动改进智能体 harness 的框架，我也在真实任务上运行了它。

## 我如何做这些

两个项目属于其创建者和贡献者；这是一次独立对比。为团队挑选和配置编程智能体，包括沙箱、权限规则以及不依赖智能体自述的检查，是我在 [AI 编程智能体赋能](https://deependra.in/services/ai/ai-coding-enablement) 中所做的工作。

## 来源

1. [DeepSeek Harness（GitHub，deepseek-ai/deepseek-harness）](https://github.com/deepseek-ai/deepseek-harness)
2. [OpenCode（GitHub，anomalyco/opencode）](https://github.com/anomalyco/opencode)
3. [llama.cpp（GitHub，ggml-org/llama.cpp）](https://github.com/ggml-org/llama.cpp)
4. [Qwen3.5-9B GGUF（Hugging Face，unsloth/Qwen3.5-9B-GGUF）](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)
