---
title: "DeepSeek Harness 与 Claude Code（及 OpenCode、Codex）：同一模型下的实测对比"
linkTitle: "同一模型九个 harness"
date: 2026-11-05
originalTitle: "DeepSeek Harness vs Claude Code (and OpenCode, Codex): The Same Model, Measured"
sourceUrl: "https://www.productcompass.pm/p/deepseek-harness-vs-claude-code"
author: "Paweł Huryn"
publisher: "The Product Compass（Substack）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 模型]
products: [deepseek-harness, claude-code, opencode, codex, pi]
updatedAt: "2026-11-29"
dateNote: "date 取页面 JSON-LD 的 datePublished；updatedAt 取 og 元数据 article:modified_time。页面 og 标题为「DeepSeek Harness vs Claude Code: one DeepSeek model, nine harnesses, 89 runs」，与正文标题不同，originalTitle 取正文标题。"
---

{{< source-info >}}

**收录说明**：Newsletter 作者用自建的 Bug Hunt Bench，固定 DeepSeek V4.1 Flash 1017，在九个 harness 中各跑多次并公开评分与成本。作者自己开发 VS Code 扩展 AFK Pilot，文中有该扩展的使用介绍。直接下载网页，用 extract.py 抽取；删去文末的 AFK Pilot 安装链接与安装量说明；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者用自建的 Bug Hunt Bench（在两个生产代码库中埋入 105 个真实 bug，评审盲评 diff，只计入埋入的 bug），固定 DeepSeek V4.1 Flash 1017，在九个 harness 中测试，时间为 2026 年 10 月 17–20 日，DeepSeek Harness 为 0.2.1-rc.2、Claude Code 为 2.1.302，共 89 次运行。max 档平均修复 bug 数：DeepSeek Harness 42.7（每次 $1.84）、Pi 42.2（$0.83）、Claude Code 39.1（$1.01）、OpenCode 37.6（$0.96）；high 档 Pi 与 Grok Build CLI 均为 40.4，DeepSeek Harness 39.2，Codex CLI 33.2（$3.97）；low 档 DeepSeek Harness 34.8、Claude Code 34.4、Pi 33.8。作者称 max 档 DeepSeek Harness 与 Claude Code 的差距在运行间噪声之内（p = 0.14），Claude Code 关闭了子 Agent 而 DeepSeek Harness 开启，Codex 的分数是下限（五次运行中四次触及三小时上限）。文中还列出许可、状态、运行环境和定价的对照，并给出 Claude Code 接入 DeepSeek Anthropic 端点的环境变量配置。

**保留理由**：同批资料中仅此篇是独立第三方在同一模型下对 DeepSeek Harness 与 Claude Code、OpenCode、Codex、Pi 等的量化对比，并公开了每次运行的成本与统计检验。

---

DeepSeek Harness 与 Claude Code（及 OpenCode、Codex）：同一模型下的实测

在我的 Bug Hunt Bench 上，DeepSeek V4.1 Flash 1017 在 max effort 下，于 DeepSeek Harness 中每次运行修复了 105 个埋入 bug 中的 42.7 个，在 Claude Code 中为 39.1 个，每次运行费用为 $1.84 对 $1.01。各跑七次，这一差距在运行间噪声之内，不过 DeepSeek Harness 在三个 effort 档位上都领先 Claude Code。小型开源 harness Pi 得分 42.2，费用 $0.83。

我开发 AFK Pilot，一个免费的 VS Code 扩展，可以并排运行这两个 harness，安装量已超过 210,000。最后更新：2026 年 11 月 29 日。

[![按 harness 分组的 Bug Hunt Bench 上 DeepSeek V4.1 Flash 1017：105 个埋入 bug 的平均修复数，以及每次运行成本](images/img-01-e179fa.png)](https://substackcdn.com/image/fetch/$s_!4TXN!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F324bce02-8180-4444-b0ef-c402a40054e2_2472x2806.png)

2026 年 10 月 17–20 日，九个 harness 中的 DeepSeek V4.1 Flash 1017 在 Bug Hunt Bench 上的表现。平均值和成本也在下方正文中。

## 结果：一个模型，九个 harness

105 个埋入 bug 的平均修复数，以及每次运行成本：

- **Max effort：** DeepSeek Harness 42.7（$1.84）、Pi 42.2（$0.83）、Claude Code 39.1（$1.01）、OpenCode 37.6（$0.96）。
- **High effort：** Pi 40.4（$0.64）、Grok Build CLI 40.4（$1.36）、DeepSeek Harness 39.2（$1.27）、OpenCode 2.0 38.6（$1.04）、OpenCode 36.6（$0.79）、Claude Code 36.4（$0.82）、Codex CLI 33.2（$3.97）、Hermes Agent 32.0（$0.97）、Kilo Code 31.8（$1.07）。
- **Low effort：** DeepSeek Harness 34.8（$1.06）、Claude Code 34.4（$0.71）、Pi 33.8（$0.46）、OpenCode 32.8（$0.66）。

DeepSeek Harness 和 Claude Code 在 max 档各跑七次，其他每一行各五次。总共 89 次运行。Codex CLI 的分数是下限：它的五次运行中有四次在一个仓库上触及基准的三小时上限，按当时的状态计分。

## 差距是真实的吗？

单看它本身，不算真实。max effort 下差距为 3.6 分，而两次运行的分布有重叠：Claude Code 的范围是 34 到 46，DeepSeek Harness 是 39 到 47。精确置换检验给出 p = 0.14，bootstrap 给出的差距 95% 区间为 −0.4 到 +7.3 分。

但方向保持不变：DeepSeek Harness 在 low 档领先 0.4 分，high 档 2.8 分，max 档 3.6 分。跨档合并后，这一优势处于临界（p = 0.09）。在 max 档，DeepSeek Harness 和 Pi 都超出噪声地胜过 OpenCode（p = 0.02 和 p = 0.01）。

一项设置差异：Claude Code 关闭了其子智能体工具运行，这是基准中每一行 Claude Code 的设置；DeepSeek Harness 则按发布默认开启子智能体。Pi 没有子智能体，得分为 42.2，所以单靠子智能体解释不了这一差距。

DeepSeek Harness 在 max 档的费用是 1.8 倍，因为它读写更多 token。它还修复了约两倍于对方数量的、没人埋入的真实 bug（每次运行 44 个对 23 个），基准从不把这些计入分数。

## 基准如何运行

Bug Hunt Bench 在两个生产代码库中隐藏了 105 个真实 bug。智能体对每个代码库进行一轮，评审对照答案键盲评每个 diff，分数只计入埋入的 bug（[方法与凭据](https://bughunt.productcompass.pm/)）。

- **harness 是变量。** 同一模型、DeepSeek 自己的 API 和同一个账户、相同仓库、关闭网页搜索和抓取，时间 2026 年 10 月 17–20 日，使用 DeepSeek Harness（dsh）0.2.1-rc.2 和 Claude Code 2.1.302。Claude Code 和 DeepSeek Harness 使用 DeepSeek 的 Anthropic 兼容端点，六个 harness 使用其 OpenAI 兼容端点，Codex 使用其 Responses 端点。
- **effort 已核对**：在八个 harness 的 API 请求中核对，Claude Code 则通过早先对其 `--effort` 参数的捕获核对。Grok Build CLI 对自定义模型不发送任何 effort，所以应用了 DeepSeek 的默认值 high。
- **只计干净运行。** 有五次运行在自己的文件夹之外寻找答案，被作废并重跑：两次 Claude Code、一次 DeepSeek Harness 和两次 Grok Build CLI。在前三次之后，任务中加入了完整性警告。Claude Code 在 max 档的 7 次运行中只有 4 次带上了它，high 和 low 档的 5 次中各有 3 次；带与不带它的运行没有一致方向的差异。
- **成本按非峰值计。** 峰值时段（工作日 UTC 01:00–04:00 和 06:00–10:00）费用翻倍。公开榜单上的四个（DeepSeek Harness、Claude Code、Pi 和 OpenCode 1.19.3）可在其 [runs.csv](https://github.com/phuryn/bug-hunt-bench/blob/main/results/runs.csv) 中核对。其余五个按 DeepSeek token 数的标价计算（[说明](https://x.com/PawelHuryn/status/2112571119412646370)）。
- **只测一个模型。** 这测的是 harness，而不是厂商自己的模型。作为参照，Claude Code 在 max effort 下运行 Anthropic 的 Sonnet 5.5 得分为 51.3，每次运行 $154.03；Codex CLI 在 max 档使用 OpenAI 的 GPT-6 Astra 得分为 45，费用 $33.03。

## 对选择 harness 意味着什么

如果问题是在这个模型上每美元得分，Pi 领先。如果你想要 DeepSeek 自己的技术栈，DeepSeek Harness 至少与 Claude Code 持平，但每次运行成本更高。公平的测试是你自己的仓库。分数之外（厂商页面，11 月 29 日重新核对）：

- **许可。** DeepSeek Harness 以 MIT 许可开源（[GitHub](https://github.com/deepseek-ai/deepseek-harness)）。Claude Code 是专有软件。
- **状态。** DeepSeek Harness 处于开发者预览阶段，只有预发布版本。Claude Code 是已发布产品。
- **运行位置。** DeepSeek Harness：CLI、本地 Web UI 和桌面应用。Claude Code：终端、桌面、VS Code、JetBrains、网页和手机（[概览](https://code.claude.com/docs/en/overview)）。
- **定价。** DeepSeek Harness 免费，你向模型提供方付费（[DeepSeek 定价](https://api-docs.deepseek.com/quick_start/pricing)）。Claude Code 包含在 Claude Pro（每月 $20，或按年计费 $17）、Max（$100）和 Ultra（$200）中，或使用 API key 运行。

它们并非二选一：DeepSeek Harness 可以在内部把 Claude Code 作为子智能体运行，Claude Code 也可以运行 DeepSeek 的模型。

## 并排运行 DeepSeek Harness 和 Claude Code

AFK Pilot 在 VS Code 或 Cursor 中运行两者，各自在自己的对话中，旁边还有 Grok Build、Muse Code、Codex 和 Antigravity。AFK Pilot Desktop（原 Grok Build Desktop）是独立应用。

1. 安装 AFK Pilot：在 VS Code 1.106+ 或 Cursor 的扩展中搜索「AFK Pilot」或 ID `grok-vscode-phuryn`。
2. 在 Settings → Providers 中，用 API key 连接 DeepSeek（密钥保存在应用的安全存储中），并通过 Claude Code 自己的 CLI 连接 Claude Code。AFK Pilot 会安装一份固定版本的 DeepSeek 自有 harness。
3. 在 DeepSeek 聊天中，选择 DeepSeek V4.1 Flash 1017 和 effort，然后在第一条消息之前在上下文弹出框中选择 Default 或 Minimal。Default 被设计为在 dsh 标记的操作前询问，但在我的 Windows 测试中它从不询问，而 Minimal 从不询问。
4. 用 Projects 行菜单中的 **Open to the side** 在旁边打开另一个聊天。

[![AFK Pilot 中基于 DeepSeek harness 的聊天，选择器中有 DeepSeek V4 Pro、V4.1 Flash 1017 和 V4 Flash](images/img-02-d30525.jpg)](https://substackcdn.com/image/fetch/$s_!tc8i!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F32c379fa-c155-41c1-94b1-06e8b0a9a549_2240x1328.png)

AFK Pilot 中的 DeepSeek harness，选择器中是本文基准测试所用的模型 V4.1 Flash 1017。项目为虚构。

在 afkpilot.com 上连接一次电脑，即可从手机打开任一聊天。

更多：[VS Code 中的 DeepSeek Harness](https://www.productcompass.pm/p/deepseek-harness-in-vs-code)、[AFK Pilot 扩展](https://www.productcompass.pm/p/grok-build-vscode)和 [AFK Pilot 的远程控制](https://www.productcompass.pm/p/grok-remote-control)。

[为 VS Code 安装 AFK Pilot](https://marketplace.visualstudio.com/items?itemName=PawelHuryn.grok-vscode-phuryn)

## 常见问题

**DeepSeek Harness 比 Claude Code 更好吗？**

在 2026 年 10 月的 Bug Hunt Bench 上，它在同一模型上得分略高，但在运行间噪声之内：max effort 下 105 个埋入 bug 中修复 42.7 个对 39.1 个，各跑七次，Claude Code 关闭子智能体。它在三个 effort 档位都领先，并且修复的没人埋入的真实 bug 约为对方两倍（每次运行 44 个对 23 个）。

**Claude Code 能使用 DeepSeek 模型吗？**

可以。按 DeepSeek 的 [Claude Code 指南](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code) 所示，把 Claude Code 指向 DeepSeek 的 Anthropic 端点，并设置每一个模型变量，因为 DeepSeek 会把 claude-opus 名称映射到 V4 Pro，按 V4 Pro 的价格计费。DeepSeek 的指南在 macOS 或 Linux 上设置这些（在 Windows 上，要在 PowerShell 中设置，如 `$env:ANTHROPIC_MODEL="deepseek-flash[1m]"`）：

```
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=<your DeepSeek API key>
export ANTHROPIC_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-flash
export CLAUDE_CODE_EFFORT_LEVEL=max
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=786432
claude
```

基准使用相同端点，并设置 `--model deepseek-flash[1m]` 和每行的 `--effort`。Anthropic 的 [Remote Control](https://code.claude.com/docs/en/remote-control) 无法与自定义 base URL 一起使用。

**DeepSeek Harness 和 Claude Code 哪个更便宜？**

同一模型下，Claude Code：max effort 下每次运行 $1.01 对 $1.84。两者用 DeepSeek API key 运行都免费：你按 token 向 DeepSeek 付费，非峰值半价。Pi 比两者都便宜，为 $0.83。

**DeepSeek Harness 与 OpenCode：哪个得分更高？**

DeepSeek Harness，在每个 effort 档位：max 档 42.7 对 37.6，high 档 39.2 对 36.6，low 档 34.8 对 32.8。max 档差距超出运行间噪声。OpenCode 成本更低，max 档 $0.96 对 $1.84。

**DeepSeek Harness 与 Codex：哪个表现更好？**

在 high effort 下，DeepSeek Harness 修复 39.2 个，Codex CLI 33.2 个，每次运行费用分别为 $1.27 和 $3.97，而 Codex 的分数因时间上限而是下限。这是 Codex CLI 运行 DeepSeek 模型，按 DeepSeek [为 Codex 提供的文档](https://api-docs.deepseek.com/quick_start/agent_integrations/codex) 配置，而不是运行 OpenAI 自己的模型。

**DeepSeek Harness 有图形界面吗？**

有。它附带一个本地 Web UI（`npx @deepseek-ai/dsh web`），以及适用于 Apple 芯片 macOS 和 Windows x64 的桌面应用。该 harness 没有官方 VS Code 扩展，也没有手机应用（DeepSeek 的 iPhone 和 Android 应用是其聊天助手）。
