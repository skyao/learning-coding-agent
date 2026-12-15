---
title: "DeepSeek Harness vs Claude Code：12 次运行花费不到 10 美分"
linkTitle: "dsh vs Claude Code"
date: 2026-11-30
originalTitle: "DeepSeek Harness vs Claude Code: 12 Runs, Under 10 Cents"
sourceUrl: "https://spectrumailab.com/blog/deepseek-harness-vs-claude-code-2026"
author: "Paras Tiwari"
publisher: "Spectrum AI Labs（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型, 开放与价格, 安全]
products: [deepseek-harness, claude-code]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-11-30）。"
---

{{< source-info >}}

**收录说明**：个人博客 Spectrum AI Labs 的对比实测。作者在同一台 Linux 服务器上让 dsh 0.2.2-rc.5 与 Claude Code 2.1.310 都接 DeepSeek 的 deepseek-flash（max effort），对两个小任务各跑三次共 12 次，用隐藏检查评分并比较费用，另记录 Claude Code 自带费用读数偏高的问题。直接下载网页，用 extract.py 抽取；删去页尾作者卡片与订阅推广；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者于 2026-11-30 在同一 DeepSeek 模型 deepseek-flash（max effort）上对比 DSH 0.2.2-rc.5 与 Claude Code 2.1.310，两个任务各跑三次，共 12 次。两边全部通过 33/33 个隐藏检查；按作者用 DeepSeek 非高峰列表价重算，DSH 每个任务成本 $0.0054 至 $0.0123，Claude Code 为 $0.0057 至 $0.0111，总成本分别 $0.0437 与 $0.0506。Claude Code 自身的 `total_cost_usd` 读数为 $0.2388 至 $0.5132，比重算值高 42 至 48 倍，因为其按未知模型的 $5/$25/$0.50 每百万 token 价格估算。日志显示 DSH 的 shell 命令在 Landlock 下部分执行，Claude Code 使用 `--dangerously-skip-permissions`；Anthropic 文档称 Claude Code 不支持路由到非 Claude 模型。

**保留理由**：提供了 DSH 0.2.2-rc.5 与 Claude Code 对比的实测成本、隐藏测试结果以及 Claude Code 成本读数偏差的原因分析，是已有资料缺少的成本与跨工具使用证据。

---

DeepSeek Harness vs Claude Code：12 次运行，花费不到 10 美分

作者：Paras Tiwari，Spectrum AI Labs — 2026 年 11 月 30 日

要点速览

我在同一个 DeepSeek 模型 deepseek-flash（max effort）上，让 DeepSeek Harness 和 Claude Code 对两个小型编程任务共运行 12 次。两个工具都通过了全部 33 项隐藏检查中的 33 项（33/33）。一个任务在 harness 上的花费为 $0.0054 至 $0.0123，在 Claude Code 上为 $0.0057 至 $0.0111，均按 DeepSeek 非高峰时段的列表价由我计算，因此每个工具仅三次运行，我无法判定谁在成本上胜出。对于相同的 token，Claude Code 自带的成本读数高出 42 至 48 倍。这里用的是 Claude Code 运行 DeepSeek 模型，而非 Claude 模型，Anthropic 的文档称这种配置不受支持。

我在 2026 年 11 月 30 日（星期一）运行了 DeepSeek Harness 与 Claude Code 的对比测试，测试环境是我已经用来以私有网页聊天形式运行 DeepSeek Harness 的那台 Linux 服务器。两个工具都能驱动 DeepSeek 的模型，所以我想看看包裹在模型外面的程序是否会改变结果或账单。在这两个任务上，它两者都几乎没有改变。这个包裹程序叫做智能体 harness（agent harness），[我的 agent harness 解释文章](https://spectrumailab.com/blog/what-is-an-agent-harness-2026) 对比了这些运行中每个工具发送给模型的内容。

## 每个工具是什么

DeepSeek Harness 是 DeepSeek 自家的智能体运行器（agent runner），其命令为 `dsh`。GitHub 仓库创建于 2026 年 8 月 13 日，截至 11 月 30 日约有 289,000 颗星。代码采用 MIT 许可证。Claude Code 是 Anthropic 的产品，其仓库写着「保留所有权利」（All rights reserved），因此它不是开源软件。

智能体运行器是让模型能够读取你的文件、运行命令并编辑代码的程序。DeepSeek Harness 和 Claude Code 都是智能体运行器。harness 直接与 DeepSeek 通信，而 Claude Code 需要按 DeepSeek 文档进行配置，详见下文。

#### DeepSeek Harness 与 Claude Code 并排对比

|  | DeepSeek Harness | Claude Code |
| --- | --- | --- |
| 出品方 | DeepSeek | Anthropic |
| 许可证 | MIT | 保留所有权利，非开源 |
| 运行方式 | 网页 UI、无头模式、sdk、acp、桌面端 | 终端、VS Code 与 JetBrains 扩展、桌面应用、网页 |
| 付费方式 | 自己的 DeepSeek API 密钥或 DeepSeek 账户 | Claude 订阅或 Console 账户，或 API 按量计费 |
| 权限模式 | 只读（Read Only）、工作区写入（Workspace Write）、完全访问（Full access） | default、acceptEdits、plan、auto、dontAsk、bypassPermissions |
| 沙箱 | 在我的日志中，shell 命令在 Landlock 下运行 | Linux 上使用 Bubblewrap，默认关闭，仅覆盖 shell 命令 |
| 扩展方式 | 插件（「一切都是插件」） | 子智能体、插件、hooks 和 MCP |
| 成本读数 | 网页 UI 中每个回答下方显示估算值 | 本地按列表价计算出的美元数值 |
| 我测试的版本 | 0.2.2-rc.5，开发者预览版 | 2.1.310 |

来源：DeepSeek Harness 的 README、CLI README 和 SAFETY.md；code.claude.com 上的 Claude Code 文档；我自己的运行。核对日期：2026 年 11 月 30 日。

## 我如何运行这 12 个任务

测试前，我把 DeepSeek Harness 从 0.2.1-rc.5 升级到 0.2.2-rc.5，重启过程顺利。Claude Code 的版本是 2.1.310。两者使用同一台服务器、同一个 Linux 用户、同一个 DeepSeek 密钥和相同的书面指令。每个工具都有自己的文件夹：第一个任务是空文件夹，第二个任务是一个小型带 bug 项目的副本。

两者都可以不经询问就编辑和运行文件。harness 以无头模式在其常规沙箱下运行，Claude Code 则使用 `--dangerously-skip-permissions` 运行。两者都看不到评分检查。

任务一要求编写 `csvstats.py`，这是一个仅用标准库的 Python 工具，为 CSV 的数值列打印计数、均值、中位数、最小值和最大值，带有精确的输出规则和它自己的 unittest 测试。五项隐藏检查为其评分。

任务二是 `ledger.py`，一个小工具，带有四个植入的 bug 以及一个缺失的 `--by-category` 选项。日在前格式的日期被按月在前读取，金额因浮点数而漂移，重复的 id 被计算了两次，负号被打印在美元符号之后。README 描述了正确的行为，并说明不要修改它。六项隐藏检查为其评分。带 bug 的代码六项检查全部未通过，我写的参考修复则通过了全部六项。

我对每个工具的每个任务各运行三次。harness 和 Claude Code 在同一台机器上并排运行，因此时间数据比较粗略，我不作速度方面的结论。

harness 命令：

```
export DEEPSEEK_API_KEY=YOUR_DEEPSEEK_KEY
cd ~/job-folder
dsh --profile headless --patch flash-max.patch.yml "$(cat task.txt)"
```

补丁文件是我自己写的，只有几行，用来把 max effort 的 deepseek-flash 设为默认模型：

```
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: deepseek-official
    model: deepseek-flash
    reasoningEffort: max
```

Claude Code 的配置来自 DeepSeek 的集成页面，外加运行命令：

```
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=YOUR_DEEPSEEK_KEY
export ANTHROPIC_MODEL='deepseek-flash[1m]'
export ANTHROPIC_DEFAULT_OPUS_MODEL='deepseek-flash[1m]'
export ANTHROPIC_DEFAULT_SONNET_MODEL='deepseek-flash[1m]'
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-flash
export CLAUDE_CODE_EFFORT_LEVEL=max
cd ~/job-folder
claude -p "$(cat task.txt)" --output-format json --dangerously-skip-permissions
```

DeepSeek 的页面列出的设置比这些更多，我并没有全部设置。

我按 DeepSeek 非高峰时段 deepseek-flash 的列表价，对每百万 token 计价：缓存输入 $0.003，未缓存输入 $0.15，输出 $0.60。高峰价格是其两倍，高峰时段为工作日（中国法定节假日除外）01:00 至 04:00 和 06:00 至 10:00 UTC。全部 12 次运行都在非高峰时段进行，约在 13:30 至 14:00 UTC。harness 的 token 数取自其会话日志，Claude Code 的 token 数取自其 JSON 输出。这些是我的计算，不是账单。DeepSeek 的模型名称和价格见 [DeepSeek V4 指南](https://spectrumailab.com/blog/deepseek-v4-guide-release-date-benchmarks-features-2026)。

我没有测试的内容：DeepSeek-V4-Pro、任何 Claude 模型、大型仓库、Python 以外的语言、IDE 和桌面应用、智能体团队协作模式、高峰定价以及长会话。两个任务、每个三次运行只是小样本，并非基准测试。

## DeepSeek Harness vs Claude Code：全部 12 次运行

#### 每次运行的成本，两个工具使用同一模型

| 运行 | 检查（两者） | Harness | Claude Code | Claude Code 的数值 |
| --- | --- | --- | --- | --- |
| 任务 1，运行 1 | 5/5 | $0.0054 | $0.0070 | $0.2975 |
| 任务 1，运行 2 | 5/5 | $0.0077 | $0.0057 | $0.2388 |
| 任务 1，运行 3 | 5/5 | $0.0054 | $0.0082 | $0.3464 |
| 任务 2，运行 1 | 6/6 | $0.0072 | $0.0111 | $0.5132 |
| 任务 2，运行 2 | 6/6 | $0.0123 | $0.0094 | $0.4070 |
| 任务 2，运行 3 | 6/6 | $0.0057 | $0.0093 | $0.4435 |
| 总计 | 33/33 | $0.0437 | $0.0506 |  |
| 平均 |  | $0.0073 | $0.0084 |  |

来源：我于 2026 年 11 月 30 日进行的测试，deepseek-flash 使用 max effort。每次运行中两个工具都通过了相同的检查。harness 和 Claude Code 的成本是按 DeepSeek 非高峰列表价由我对 token 数计价的结果，不是账单数字。Claude Code 的数值是其自身 JSON 输出中的 total\_cost\_usd。总计和平均值由未四舍五入的成本计算得出。

每次运行都通过了全部隐藏检查及其自身测试。它们都没有改动 README。harness 的运行耗时 51 至 120 秒，Claude Code 为 42 至 85 秒，但两者在同一台机器上同时运行，因此我不会从中解读出任何结论。

![ledger 任务后的 DeepSeek Harness 网页 UI：智能体逐步回复，显示 Completed in 1m 4s、约 $0.0072 和 148K tokens、Workspace Write 模式、DeepSeek-V4.1-Flash 使用 Max](images/img-01-f0c7c5.avif)

DeepSeek Harness 网页 UI 中的任务 2 运行 1。UI 显示智能体用时 1m 4s。我的计时器包裹了整个命令，显示 67 秒。它还显示约 $0.0072 和 148K tokens。

在 6 对运行中，harness 在其中 4 对更便宜，Claude Code 在 2 对更便宜，两者的区间有重叠。在任务 2 上，相同的提示下，harness 一次运行花费 $0.0123，另一次花费 $0.0057。

我把这归因于模型决定采取的步骤数量。harness 每次运行记录了 4 至 14 条模型消息，Claude Code 记录了 5 至 14 轮，但这些不是同一单位，所以我不作比较。

Claude Code 在任务 1 的每次运行中都发送了约 11,900 个未缓存输入 token，而 harness 发送了 1,188 至 7,599 个。两边的大部分输入都是缓存命中，这在 DeepSeek 上很便宜。

Trajectory 标签页列出了每次工具调用及其参数。如果一次运行出了问题，这是我会首先检查的界面。

![ledger 任务的 DeepSeek Harness Trajectory 标签页，列出 read、bash、write 和 edit 工具调用及其参数、一行 landlock-run，以及智能体提到隐藏测试可能期望某种金额行为](images/img-02-b866da.avif)

同一次运行的 Trajectory 标签页：每次 read、bash、write 和 edit 调用，以及智能体自己的备注——隐藏测试可能期望某种金额行为。我把服务器文件夹路径做了模糊处理。

我的提示从未提到隐藏测试。智能体猜到它会被评分，并试图预测评分者想要什么。它仍然没有改动 README。

正在真实工作中运行编程智能体？获取一个实用配置，少浪费一些你的额度。

[获取 Claude Code 配置](https://spectrumailab.com/guides/claude-code-rules?cta_source=deepseek-harness-vs-claude-code-2026&cta_position=mid_article&cta_offer=claude-code-rules)

## Claude Code 自己的成本数值高出 42 至 48 倍

Claude Code 的 JSON 输出中有一个 `total_cost_usd` 字段。在这些运行中，它显示每个任务 $0.2388 至 $0.5132。我按相同 token 重新计价的结果是 $0.0057 至 $0.0111。

每次运行的比率分别为 42.5、42.0、42.3、46.1、43.5 和 47.8。我试图弄清楚它的数字从何而来，结果发现它与相同 token 按每百万输入 $5、每百万输出 $25 以及每百万缓存读取 $0.50 计价的结果相符。这是我的计算，而且在全部六次运行中都精确到美分相符。输出中的 `costBasis` 字段写着「unknown」。

Anthropic 的文档称 Claude Code 在本地根据 token 数按列表价计算该数值，且它是一个估算值。所以它并没有说谎。它只是不知道自己正在与 DeepSeek 对话。

把 Claude Code 指向 deepseek-flash 并相信它的读数，在非高峰价格下你会以为一个任务的成本是实际成本的 40 多倍。我会根据 token 数自己重新计价。[AI API 价格指数](https://spectrumailab.com/blog/ai-api-price-index-2026) 列出了其他主要模型的每 token 费率。

按照我的计价，全部 12 次运行合计约 $0.094。

## 安装和使用 DeepSeek Harness

DeepSeek Harness 的安装是 README 中的一行命令：`npx @deepseek-ai/dsh web`。服务器会打印一个以登录 token 结尾的 http://127.0.0.1:3080 链接，不带该 token 的纯地址会返回错误。你在设置 > 模型（Settings > Models）中添加 DeepSeek API 密钥，或用 DeepSeek 账户登录。在我的服务器上，服务会在日志中打印该登录链接，打开一次就能让我的浏览器保持登录状态。我的 [DeepSeek Harness 配置指南](https://spectrumailab.com/blog/deepseek-harness-setup-guide-2026) 逐步讲解了全新的 Windows 11 安装和服务器配置。

![DeepSeek Harness 网页 UI 起始界面，包含消息框及其下方的输入区控件](images/img-03-4d100e.avif)

DeepSeek Harness 网页 UI 的起始界面和消息框。

我在 11 月 5 日配置了它，此后它一直在全天候运行。测试之前我用得不多，4 个会话、29 条消息，总共约 $0.10。我知道这个数字，因为我写了一个小脚本，读取 harness 的会话日志并重新计算 token 的费用。

模型菜单中有 DeepSeek-V4.1-Flash 和 DeepSeek-V4-Pro、一个 Effort 设置，以及一个「启用智能体团队协作」（Enable agent teamwork）开关。测试前我的 29 条消息全部运行在 flash 上，所以我无法告诉你 V4-Pro 在 harness 中的表现。

![DeepSeek Harness 模型选择器，搜索框中输入了 deepseek，列出 DeepSeek-V4.1-Flash（已勾选）和 DeepSeek-V4-Pro，下方输入区显示 DeepSeek-V4.1-Flash 使用 Max](images/img-04-1782b0.avif)

模型选择器中的两个 DeepSeek 模型。下方输入区显示 effort 等级为 Max。

权限模式有只读（Read Only）、工作区写入（Workspace Write）和完全访问（Full access）。在激活模式下任何需要批准的操作，UI 都会先询问。我把它保持在 Workspace Write。

![DeepSeek Harness 权限菜单，包含 Read Only、Workspace Write 和 Full access](images/img-05-669032.avif)

输入区中的三种权限模式。

插件是整个设计的核心。标语是「一切都是插件」，它构建在插件内核 Cordis 之上。插件页面列出了 Subagent、Web search and fetch、Agent loop 和 Shell 等内置插件。实验性插件包括语音输入（Voice input）、自定义插件索引（Custom plugin indexes）、自动授权审查（Auto authorization review）、变更请求与 worktree（Change requests and worktrees）以及会话搜索（Session search）。我只看过列表，没有构建过插件。

![DeepSeek Harness 插件页面，显示内置插件 Subagent、Web search and fetch、Agent loop 和 Shell，以及包括 Voice input 和 Session search 在内的实验性插件](images/img-06-e9149d.avif)

插件页面，包含内置插件和实验性插件。

它也是一个早期版本。README 称其为开发者预览版，并警告会有破坏兼容性的变更，npm 的 latest 标签上最新的构建是 0.2.2-rc.5（11 月 18 日），是一个发布候选版本。还有更新的 alpha 构建，所以我不会称任何版本为稳定版。

## 让 Claude Code 使用 DeepSeek

DeepSeek 的文档介绍了如何让 Claude Code 使用 DeepSeek。你把 `ANTHROPIC_BASE_URL` 指向 DeepSeek 的 Anthropic 格式端点并设置模型名称，如上文设置所示。DeepSeek 还会把以 claude-opus 开头的名称映射到 deepseek-v4-pro，把 claude-sonnet 和 claude-haiku 名称映射到 deepseek-flash。我把它们全部覆盖为 flash，因此没有内容会在不声不响中被发往 V4-Pro。

它确实能工作。Claude Code 对 deepseek-flash[1m] 打印了 `[claude-code:unrecognized_model]`，随后每次都正常运行。

Anthropic 对其自身立场说得很清楚。其 LLM 网关页面称 Claude Code「不支持通过任何网关将 Claude Code 路由到非 Claude 模型」。这套配置来自 DeepSeek，而非 Anthropic，因此它不受支持。用来尝试一下没问题。但在把团队的日常工作流建立在其上之前，我会三思。如果你使用真正的 Claude 模型，[Claude Code 指南](https://spectrumailab.com/blog/claude-code-complete-guide-agentic-coding-2025) 介绍了常规配置。

## 安全性与沙箱

我不会说 DeepSeek Harness 是安全的。它的 SAFETY.md 称其「尚未经过安全审计」，并且沙箱、审批提示和权限控制「不能保证隔离」。

在我的服务器上，shell 命令在 Landlock 下运行，这是 Linux 内核的沙箱功能，日志显示 `landlock-run: partial enforcement (older Landlock ABI)`。我的内核只支持其中一部分。我在一个私有设置中，以独立的 Linux 用户运行 harness，无论沙箱做什么，我都希望这样。

Claude Code 的沙箱默认关闭，且仅覆盖 shell 命令。Anthropic 的权限表称 bypassPermissions（即 `--dangerously-skip-permissions` 开启的模式）仅适用于隔离的容器和虚拟机。我在这些运行中使用了它，运行在独立用户下的临时文件夹中。不要把它照搬到存有你真实文件的笔记本电脑上。

## 我会保留什么

我会保留 DeepSeek Harness 作为我常开的私有聊天工具。它采用 MIT 许可证，每个回答下方都显示成本，Trajectory 标签页让我能看到智能体实际做了什么。在 deepseek-flash 上，这 12 次运行没有给我理由去采用另一种方案所需的额外配置。

如果我使用 Claude 模型，Claude Code 仍然是我会打开的那个，因为 DeepSeek 的配置是不受支持的路径。对于编辑器中的工作，我还会想要它的 IDE 扩展，不过我在这里没有测试过。

我会改变的地方：每个任务更多次运行、比我这些小型测试文件夹更大的项目，以及一轮 V4-Pro 测试。每个三次运行无法解决成本之争，我宁愿如实说明，也不愿假装。

## 来源

- [GitHub 上的 DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（README、CLI README、网页 UI 用户指南和 SAFETY.md）
- [npm 上的 @deepseek-ai/dsh](https://www.npmjs.com/package/@deepseek-ai/dsh)
- [DeepSeek：Claude Code 集成](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code/)
- [DeepSeek API 定价](https://api-docs.deepseek.com/quick_start/pricing)
- [Claude Code 概述](https://code.claude.com/docs/en/overview) 和 [GitHub 上的 Claude Code](https://github.com/anthropics/claude-code)
- [Claude Code 权限模式](https://code.claude.com/docs/en/permission-modes)
- [Claude Code 无头模式](https://code.claude.com/docs/en/headless)
- [Claude Code 沙箱](https://code.claude.com/docs/en/sandboxing)
- [Claude Code 子智能体](https://code.claude.com/docs/en/sub-agents) 和 [插件](https://code.claude.com/docs/en/plugins)
- [Claude Code 成本](https://code.claude.com/docs/en/costs)
- [Claude Code LLM 网关](https://code.claude.com/docs/en/llm-gateway)

所有页面均于 2026 年 11 月 30 日核对。时间、成本和运行次数来自我自己的测试。

## 常见问题

### DeepSeek Harness 免费吗？

该软件在 MIT 许可证下可免费下载。模型不免费：DeepSeek 对模型收费，按 token 通过你自己的 API 密钥或通过你的 DeepSeek 账户计费。在我的测试中，一个小型编程任务在非高峰价格下约为半美分到 1.2 美分。

### 如何安装 DeepSeek Harness？

运行 npx @deepseek-ai/dsh web，它需要 Node.js 24.9 或更新版本，然后打开它打印的以登录 token 结尾的链接。接着在设置 > 模型下添加 DeepSeek API 密钥，或用 DeepSeek 账户登录。npm 的 latest 标签上的版本是 0.2.2-rc.5，为发布候选版本，README 称该项目为开发者预览版。此外还有无头、sdk、acp 和桌面模式。

### Claude Code 能使用 DeepSeek 吗？

能。DeepSeek 文档提供了一套配置，通过环境变量将 Claude Code 指向其位于 https://api.deepseek.com/anthropic 的 Anthropic 格式 API。我就这样用 deepseek-flash 运行了它。Claude Code 2.1.310 打印了未识别模型警告，随后正常工作。

### Anthropic 支持 Claude Code 配合 DeepSeek 使用吗？

不支持。Anthropic 的 LLM 网关页面称 Claude Code 不支持通过任何网关将其路由到非 Claude 模型。DeepSeek 的配置来自 DeepSeek 的文档，所以如果 Claude Code 的更新破坏了它，你应该去 DeepSeek 的文档中寻找修复方法。

### DeepSeek Harness 与配合 DeepSeek 使用的 Claude Code 哪个更便宜？

没有我会信赖的差距。harness 在我的六对运行中有四对更便宜，但同一个任务在 harness 上的成本从一次运行到另一次运行翻了一倍多。如果你要为 DeepSeek 上的 Claude Code 做预算，请根据其输出中的 token 数和 DeepSeek 的价格页面计算，而不是根据它自己的美元数值。

### 运行 DeepSeek Harness 安全吗？

它自己的 SAFETY.md 称其尚未经过安全审计，且其沙箱、审批提示和权限控制不能保证隔离。在我的服务器上，由于内核较旧，shell 沙箱只得到部分执行。我在独立的 Linux 用户下于私有设置中运行它，我也会建议任何人都这样做。

### AI 编程工具中的 harness 是什么？

harness 是包裹在模型外面的程序，它读取文件、运行命令、编辑代码并循环直到任务完成。模型决定做什么，harness 则让它能够访问文件、命令和工具。DeepSeek Harness 和 Claude Code 是两个 harness，在我的测试中两者驱动的是同一个模型。
