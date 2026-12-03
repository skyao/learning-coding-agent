---
title: "DeepSeek Harness 评测：Agent 循环与插件架构"
linkTitle: "DeepInfra 评测"
date: 2026-09-09
originalTitle: "DeepSeek Harness Review: Agent Loop & Plugin Architecture"
sourceUrl: "https://deepinfra.com/blog/deepseek-harness-review"
author: "Stefan Fidanov"
publisher: "DeepInfra（博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 扩展机制, 模型, 多智能体]
products: [deepseek-harness]
dateNote: "date 取页面内嵌数据中的发布时间 2026-09-09T16:26:19Z；页面另有 2026-11-17 的时间戳，未标明含义，未作为 updatedAt。"
---

{{< source-info >}}

**收录说明**：推理服务商 DeepInfra 的博客文章，作者把 dsh 接到 DeepInfra 的 OpenAI 兼容 API 上实测，文中有自家服务的接入步骤，属厂商围绕自身业务写的评测（按 source-types.md「软文与厂商自述」归 community/）。直接下载网页，用 extract.py 抽取后按标题与「Getting Started」一节截取正文，删去站点导航、相关文章与页脚；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：DeepInfra 博客作者测试 dsh 0.1.1-rc.2，介绍其“一切皆插件”的交换点（会话持久化、子进程执行器、shell、子 Agent 等均有多个实现），并说明把 dsh 接到 DeepInfra 的 OpenAI 兼容端点的步骤：自定义 provider 填 base URL 与 openai-completions 协议，推理模型需在 settings.yaml 里设 `supportsDeveloperRole: false`、`maxTokensField: max_tokens` 等 compat 项，`apiKeyEnv` 从启动进程的环境变量解析，V4-Pro 曾返回 429 engine_overloaded 而 Flash 正常。文中比较 DeepInfra 与 DeepSeek 官方价格（DeepSeek 自 2026-08-16 起按峰谷计费），并说明 dsh 的 subagent-claude-code、subagent-codex、subagent-acp 子 Agent provider 与 hooks-claude-code、hooks-codex 钩子桥（子 Agent 为冷启动，inheritsParentContext 为 false）。实测中作者用 Standard 模式、Workspace Write、V4-Flash 做了一个语音笔记工具：首轮 6 分 23 秒、39 步、44 次工具调用、约 3 美分，产出 330 行 bash；安装后遇到应用覆盖设置和全局 paste_method 的问题，第二轮 7 分钟、7 美分。文末称 dsh 不适合生产，并给出与 opencode、Claude Code 的对照表。

**保留理由**：同批资料中仅此篇记录了接入非 DeepSeek 的第三方 OpenAI 兼容端点时的 compat 配置与报错排查，以及 Claude Code/Codex 子 Agent provider 与钩子桥的使用细节；还有一次含失败过程的任务实测与费用。

---

DeepSeek Harness 评测：Agent 循环与插件架构

发布于 2026.09.09，作者 Stefan Fidanov

![DeepSeek Harness 评测：Agent 循环与插件架构](images/img-01-b0f901.jpg)

DeepSeek Harness 于 8 月 13 日发布，读起来像是一个 Claude Code 的竞争者。这种定位在翻看源码约十分钟后便站不住了。仓库里带着名为 subagent-claude-code 和 subagent-codex 的委派后端，还有能读取你早已为 Claude Code 写好的 hooks.json 的钩子桥接。DeepSeek 构建了一个可以把工作交给竞争智能体并收集结果的运行时，而且整套东西与模型无关，这意味着真正有趣的问题是：你在它下面放哪个开放权重模型。

我们安装了它，把它指向 DeepInfra，并走过了顺风顺水的那条路。

## DeepSeek 发布了什么

DeepSeek Harness，也就是 PATH 上的 `dsh`，是一个以 MIT 许可发布、目前处于开发者预览阶段的开源智能体运行时。它构建在插件框架 [Cordis](https://github.com/cordiverse/cordis) 之上，README 声称一切皆插件：模型适配器、工具注册表、会话日志，以及智能体循环本身。

但「一切」到底指什么？架构定义了一些具名的交换点，每个交换点都有多个已发布的实现，你在配置里选择它们，而不是在代码里。`ctx.sessionPersistence` 有 JSONL 和 SQLite 两种后端。`ctx.subprocess` 有一个本地执行器和一个 E2B 沙箱执行器。`ctx.shell` 有 bash、沙箱化的 bash 和 PowerShell。`ctx.subagents` 有六个 provider，这部分我们后面再回来讲。

实际后果是，dsh 与其说是产品，不如说是底盘。你不是在 DeepSeek 的工具实现和别人的工具实现之间做选择，你是在选择组合哪些实现，而这里的「插件」可以替换智能体循环，也就是大多数智能体框架当作承重墙的那一块。

在基于它构建之前，有一件事要知道。开发者预览的警告不是套话：README 警告会有破坏兼容性的变更，而这里测试的版本是 0.1.1-rc.2。

## 安装 DeepSeek Harness：npx 还是源码

官方宣传的路径是一条命令：

```
npx @deepseek-ai/dsh web

copy
```

它会在 http://127.0.0.1:3080 启动 Web UI 并打开浏览器。传入 –no-open 可以跳过浏览器，当你通过 SSH 运行时就需要这样。

这条命令会长时间停在那里没有任何输出，同时 npm 在解析和下载整棵依赖树。它看起来像是卡住了。第一次运行时它并没有卡住，但没有任何进度提示告诉你这一点，而中途杀掉它，你就得从头重新下载。如果你更愿意看着事情发生，那就走源码路径：

```
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web

copy
```

`pnpm run build` 准备仓库产物，`pnpm dsh web` 针对这些产物运行，不再重新构建。它总体上更耗时，但它全程都会告诉你它在做什么，对于一个预览阶段的项目，这个取舍我们还会再做一次。源码检出还给了你 docs/ 目录，而仓库里的文档比营销网站上的文档好得多。

## 把 DeepSeek Harness 指向 DeepInfra

开箱即用时，这个 harness 需要一个 DeepSeek API key。打开 **设置 → 模型（Settings → Models）**，DeepSeek 卡片会接受一个，以只写方式存放在 `$DSH\_HOME/.credentials.yaml` 中，设置里只保留一个凭据引用。

![](images/img-02-c76d6d.webp)

那张卡片下面的两个按钮就是全部要点。**添加提供方（Add provider）** 从已安装的目录（Anthropic、OpenAI、Bedrock、Azure 等）里选择，端点和模型列表都是预配置好的。任何其他端点都走 **添加自定义提供方（Add a custom provider）**，它需要一个小写的 provider ID、一个 base URL、一个 API 协议、一个凭据，以及至少一个模型。对 DeepInfra 来说就是：

| **字段** | **值** |
| --- | --- |
| Provider ID | deepinfra |
| Base URL | https://api.deepinfra.com/v1/openai |
| API protocol | openai-completions |
| API key | 你的 DeepInfra token |

![](images/img-03-5c16ec.webp)

表单会给你一条警告，而它很容易被点过去：provider ID 是永久的，因为会话、模型默认值和凭据引用都指向它。改名意味着创建一个新 provider 并删除旧的，这会让每个已保存会话里的模型默认值变成孤儿。第一次就选好你想要的名字。

key 和 base URL 填好之后，**获取可用模型（Fetch available models）** 会查询端点并列出它找到的模型，你在选择器里挑选想要的。表单在这里注明了一件容易忽略的事：你选择的模型只控制选择器里显示什么，未列出的模型 ID 仍然可以直接发送。你不必为了使用目录里的某一个模型而把整个目录都列举出来。这跟[把任何 OpenAI 兼容的智能体指向 DeepInfra](https://deepinfra.com/blog/use-openclaw-deepinfra-setup-provider-workflows) 是同一种 base URL 替换，这正是「人人都已经会说的一种协议」的好处。

### 决定它能否跑通的那部分

这里是配置结束、实际工作开始的地方。harness 文档对此说得很直白：一个网关可以在一个可访问的地址上持有一个有效的 key，却仍然拒绝每一个请求。适配器从端点 URL 推断请求形状，所以一个它不认识的地址会被当作 OpenAI 本身来对待，而大多数 OpenAI 兼容网关至少会拒绝一样 OpenAI 接受的东西。

两个设置能解释大多数失败。一个声明了推理能力的模型会把它的系统提示词放在 `role: "developer"` 下，并把输出上限作为 `max_completion_tokens`，而很多网关两者都拒绝。这两项都没有表单字段，所以要在 `$DSH\_HOME/settings.yaml` 里的路由上修正它们：

```
llm-pi-ai:
  providers:
    deepinfra:
      apiKeyEnv: DEEPINFRA_API_TOKEN
      api: openai-completions
      baseURL: https://api.deepinfra.com/v1/openai
      compat:
        supportsDeveloperRole: false
        maxTokensField: max_tokens
      models:
        - id: deepseek-ai/DeepSeek-V4-Pro-0813
        - id: deepseek-ai/DeepSeek-V4-Flash-0731
          compat:
            thinkingFormat: deepseek

copy
```

路由的 compat 块是它下面各模型的默认值，模型自己的块逐字段优先，所以一个推理模型可以被修正，而不用把整条路由重述一遍。这比听起来更重要。Atlas Cloud 追踪过一次运行，它比同类运行多花了 2.8 倍时间（422 秒对 153 秒），原因是推理方言被误判，这是同一类问题：端点能用，请求形状不对，而只有你的账单会告诉你。

`apiKeyEnv` 是一个引用，不是值，所以这个文件里不会落入任何密钥。它从启动 dsh 的那个进程的环境里解析。在一个 shell 里 export 变量、从另一个 shell 启动 harness，路由就会以 MISSING\_CREDENTIAL 失败，而 key 本身完全有效。

还有两个值得知道的开关。你手工输入的模型会被当作纯文本模型，因为没有什么能去问端点它接受哪些模态，所以视觉模型需要在同一份 YAML 里给它加上 `input: [text, image]`。而 `defaultInput` 设置的是整条路由的兜底，而不是每个模型的。

### 调试之前先检查

按这个顺序做两项检查，可以消除一整类困惑。第一，在 harness 之外直接打端点：

```
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["DEEPINFRA_API_TOKEN"],
    base_url="https://api.deepinfra.com/v1/openai",
)

resp = client.chat.completions.create(
    model="deepseek-ai/DeepSeek-V4-Pro-0813",
    messages=[{"role": "user", "content": "Reply with the word ready."}],
)

print(resp.choices[0].message.content)

copy
```

如果它打印出来了而 harness 仍然失败，那问题就是请求形状，上面的 compat 块就是你要修的地方。

第二，运行 harness 本身。headless profile 回答一个任务然后退出，这是最快的端到端检查：

```
dsh --profile headless "Reply with exactly the word ready and nothing else."

copy
```

先把 `agent-default-model` 设成这条路由，否则它会对着 DeepSeek 官方 provider 启动，对你的配置什么也说明不了：

```
agent-default-model:
  provider: deepinfra
  model: deepseek-ai/DeepSeek-V4-Flash-0731

copy
```

失败出现时要仔细读失败模式。401 是凭据问题，400 且提到 developer 或 max\_completion\_tokens 是请求形状问题，会把你送回 compat 去改，而 429 说 engine\_overloaded 两者都不是。429 是 provider 侧的容量问题，V4-Pro 返回了它，而同一 key、同一路由上的 Flash 第一次就回答了。

### 在它下面放哪个模型

这个 harness 与模型无关，所以这更像是一个成本决定而不是兼容性决定，这里的推理和[为任何智能体工作负载挑模型](https://deepinfra.com/blog/best-models-openclaw-agentic-workloads)时一样：让模型匹配步骤，而不是匹配工具。DeepInfra 上的 DeepSeek 家族：

| **模型** | **上下文** | **输入 / 1M** | **输出 / 1M** | **量化** |
| --- | --- | --- | --- | --- |
| [DeepSeek-V4-Pro-0813](https://deepinfra.com/deepseek-ai/DeepSeek-V4-Pro-0813) | 1M | $1.30 | $2.60 | fp8 |
| [DeepSeek-V4-Flash-0731](https://deepinfra.com/deepseek-ai/DeepSeek-V4-Flash-0731) | 1M | $0.08 | $0.18 | fp8 |
| [DeepSeek-V3.2](https://deepinfra.com/deepseek-ai/DeepSeek-V3.2) | 163K | $0.26 | $0.38 | fp4 |

价差主要在输出上，而智能体循环是输出密集型的。主循环用 Pro，机械性子任务用 Flash，在输出侧就是 14 倍的差距，这就是[把智能体工作跨模型路由](https://deepinfra.com/blog/openclaw-cost-optimization-cut-api-costs-90-percent)换来的逐步切换。同一个端点、同一个 key，一行 YAML。

### 它比直接用 Deepseek 更便宜吗？

有时候是，这取决于哪个模型以及一天中的什么时间。

DeepSeek 在 2026 年 8 月 16 日转向高峰与低谷计费。[他们公布的价格](https://api-docs.deepseek.com/quick_start/pricing)把高峰时段定在 UTC 01:00 到 04:00 和 06:00 到 10:00，其余时间按半价计费。DeepInfra 全天按一个统一价计费。

| **每 1M tokens** | **DeepInfra（统一价）** | **DeepSeek 高峰** | **DeepSeek 低谷** |
| --- | --- | --- | --- |
| V4-Pro 输入 | $1.30 | $1.32 | $0.66 |
| V4-Pro 缓存输入 | $0.10 | $0.044 | $0.022 |
| V4-Pro 输出 | $2.60 | $3.96 | $1.98 |
| V4-Flash 输入 | $0.08 | $0.44 | $0.22 |
| V4-Flash 缓存输入 | $0.016 | $0.014 | $0.007 |
| V4-Flash 输出 | $0.18 | $1.32 | $0.66 |

![](images/img-04-61cf84.webp)

在 Flash 上这没有悬念。DeepInfra 的输出价格是 DeepSeek 低谷价的三分之一、高峰价的七分之一，所以在一天中的任何时刻，把智能体循环的机械步骤放在这里都更便宜。在 Pro 上，诚实的答案就变了：DeepSeek 的低谷输出价 $1.98 低于 $2.60，而高峰只占 24 小时里的 7 个小时。

有三点可以反驳 Pro 上的这个结论。统一计费是可预测的，而按计划运行的智能体没办法选择自己落在 UTC 01:00 的哪一边。DeepInfra 的 flex 层按 0.8 倍计费，把同一次 Pro 运行压到每百万输出 tokens $2.08。而且同一个 key 和 base URL 还能触达 Qwen、Kimi、GLM 和 Llama，这对一个以「逐步换模型」为前提的 harness 很重要。

通常能定下这件事的论据根本不是价格。一个指向私有仓库的编码智能体会把你的源代码发给你配置的任何端点。DeepInfra 运行在美国数据中心的裸金属基础设施上，并实行零保留政策，对很多团队来说，在按 token 算账开始之前，这就已经把问题决定了。

## 走一遍 Web UI

![](images/img-05-9cba28.webp)

如果你用过任何智能体产品，你一分钟内就能熟悉它。**轨迹视图（Trajectory view）** 按来源暴露只追加的会话日志，所以你检查的是原始上下文，而不是清理过的聊天渲染。

提示词框上方是一个模式选择器。Standard 是完整的编码智能体。Minimal 缩减到两个工具：持久 bash 和 str\_replace\_editor。Creator 增加了运行时检查功能，用来编写你自己的预设。PTC 通过 Code Mode SDK 暴露同样的工具，于是模型写一个 TypeScript 程序来组合多步操作，而不是每次工具调用都往返一趟。

旁边是沙箱选择器，提供只读（Read Only）、工作区写入（Workspace Write）和完全访问（Full access）。Workspace Write 是合理的默认值，而它做的事比名字暗示的要少。它把智能体能**写**的范围限制在你打开的文件夹里。读则完全不受限制，所以处于该模式的智能体能打开你的账户能打开的任何文件。在本文后面的构建里，它的第一个动作就是从我的 Obsidian 仓库里读了一条笔记，远在项目文件夹之外，而且没有询问。

### 浏览器的问题

如果你的反应是「它带了一个本地 Web 服务器，而你在浏览器标签页里写代码，这是退步」，你并不孤单。仓库里曾经有一个 TUI 包，在发布前一周被撤掉了。

答案是 profile，而它埋在 apps/cli/README.md 里。一个 profile 是在你自己的覆盖层之下的、按顺序堆叠的插件包补丁层，位于 `$DSH\_HOME/profiles/`：

| **命令** | **作用** |
| --- | --- |
| dsh web | –profile web 的别名，浏览器 UI |
| dsh –profile headless “job” | 一个新建的持久会话，打印最终答案，退出 |
| dsh –profile tui | 终端 UI，通过 dsh plugin 安装的树外包 |

headless profile 不监听任何端口，是一种为 CI 和脚本设计的运行即退出形态：

```
dsh --profile headless "run the test suite and fix any failing assertions"

copy
```

因为一个 profile 是补丁层的堆叠而不是一个配置文件，组合出来的结果值得在启动前检查一下。两个 flag 都会打印这棵树然后退出：

```
dsh --profile web --dump-config

copy
```

web 和 headless 会在第一次使用时从随附模板自动初始化。其他任何 profile 都通过 `dsh plugin` 创建，它会转发到 profile 目录里的 pnpm，而社区 TUI 插件已经填补了被撤掉的那个包留下的空缺。这就是插件架构在按其应有的方式运作：厂商移除的一个模式在一周内被生态替代，不需要 fork。

## Claude Code 和 Codex 在它里面运行

dsh 在两个地方与其他编码智能体相遇。第一个是 `ctx.subagents` 和它的六个 provider。其中两个是 subagent-claude-code 和 subagent-codex，它们把实际工作委派给 Anthropic 的 Claude Code 和 OpenAI 的 Codex。第三个 subagent-acp 使用 Agent Client Protocol，所以任何实现了 ACP 的东西都能以同样方式被寻址。

这些 provider 不会去你的 PATH 上找 claude 或 codex 二进制。每个包固定自己的依赖（一个是官方 Claude Agent SDK，另一个是 @openai/codex），并启动随它一起发布的平台载荷。subagent-claude-code 的 README 明确说，该 provider「不检查 PATH，不实现平台选择，也不回退到宿主机的 claude」。安装插件就会把 CLI 一起带来。你只需要提供登录。

认证保持原生：Claude Code 会读取相对于父会话工作目录的常规用户、项目和本地设置，而 harness 既不复制这些文件，也不创建登录状态。所以被委派的智能体以你的身份、用你的账户、在你现有的配置下运行，dsh 只覆盖一样东西。

![](images/img-06-3c7648.webp)

那一样覆盖就是 `permissionMode`。两个 provider 都是可选的 profile 包，它们注册一个休眠的 provider，在你把它装进 profile 并重启之前不启动任何进程：

```
dsh plugin --profile web add @deepseek-ai/dsh-subagent-claude-code

copy
```

然后在你自己的补丁层 `$DSH\_HOME/profiles/<name>/cordis.patch.yml` 里设置策略：

```
- id: subagent-claude-code
  config:
    permissionMode: plan

copy
```

这些模式从 dontAsk（拒绝任何未获授权的事）经过 acceptEdits 和 auto，一直到 bypassPermissions（设置 SDK 的危险确认 flag 并完全跳过权限检查）。plan 是委派场景中有意思的那个：它以原生规划模式运行 Claude Code，拒绝执行批准，把 ExitPlanMode 放进 SDK 的禁用工具里，使原生设置无法预先批准跳回执行，并把完成的计划作为答案返回。你得到了昂贵模型的判断力，却没有把文件系统交给它。

还有一个要在设计时考虑的性质：该 provider 报告 `inheritsParentContext: false`。被委派的智能体收到一个独立的文本任务和父会话的工作目录，别的什么都没有。每次委派都是冷启动，所以任务文本必须携带子智能体需要的一切，而一次委派的成本就是在更昂贵的模型里重建上下文的成本。

第二个地方是钩子桥接。hooks-claude-code 和 hooks-codex 运行你现有的 hooks.json，harness 会读取 AGENTS.md 和 CLAUDE.md 作为上下文。它还作为客户端使用 MCP（我们的 [MCP 服务器解释](https://deepinfra.com/blog/mcp-servers-explained)讲了那意味着什么）。把这些加起来，从现有 Claude Code 配置迁移过来的成本接近于零。

所以你应该把 dsh、Claude Code 和 Codex 当作三个产品，它们竞争你机器上的同一个位置，而这笔算术是一个采购决定。仓库却把其中两个当作可调用的子程序。你可以通过 DeepInfra 用开放权重模型跑外层循环，每百万输出 tokens $2.60，把前沿模型真正值回票价的两类任务委派给 Claude Code，并让整件事的会话日志都留在一个轨迹里。这种安排的经济性与单独使用任一工具都不同。

## 构建一个真实的东西

我有一条笔记，开头是「让我为技术文章做笔记的流程更轻松」，然后在四次错误的尝试中游荡，最后才落到有用的地方。我把这条笔记原封不动地交给 harness，并给了四个约束：Handy 已经是语音转文字层，笔记放进我的 Obsidian 仓库，工具里任何地方都不许有 LLM，不许花钱。然后是一条比其余都重要的指令。

*在你写代码之前，告诉我你打算怎样把文本从 Handy 弄进一个 markdown 文件，以及你为了弄清楚这一点读了什么。*

Standard 模式，Workspace Write，DeepInfra 路由上的 V4-Flash。它跑了 6 分 23 秒，跨 39 步、44 次工具调用，花了三美分。

它的第一个动作是按绝对路径读取 vault 里的那条笔记，远在工作区之外，没有批准提示。SandboxMode 管的是写入效果，所以 workspace-write 围住的是智能体能改什么，而它能看什么则完全敞开。

然后它去搜索，查询里已经带上了 `external_script_path`，并带回了我漏掉的东西。Handy 暴露了一个外部脚本粘贴方法，而设置 UI 把它藏了起来：

```
// src/components/settings/PasteMethod.tsx
// External script is only available on Linux
if (osType === "linux") {
  options.push({ value: "external_script", label: "External script" })
}

copy
```

它背后的 Rust 分发没有平台门控，所以只要把键直接写进 settings\_store.json，它在 macOS 上也能工作。它生成了一个正好做这件事的 configure.sh。这是真正的研究，来自一个每百万输出 tokens 值十八美分的模型。

它停了两次来问，给出多选选项：目的地应该如何决定，以及追加应该如何与新文件区分。两个都是正确的问题。

然后它交付了跨六个文件的 330 行 bash。不是 Python，这是我以前见过的情况：给 DeepSeek 一个不指定语言的编码任务，它会伸手去拿 shell。它最终落到的分发逻辑：

```
case "$MODE_VALUE" in
  append)
    printf '%s\n' "$TEXT" >> "$APPEND_FILE" || { _log "ERROR append failed"; exit 1; }
    ;;
  new)
    NEW_FILE="$NOTES_DIR/$(date '+%Y-%m')/$(date '+%Y-%m-%d-%H%M').md"
    mkdir -p "$(dirname "$NEW_FILE")" || { _log "ERROR mkdir failed"; exit 1; }
    printf '# Voice note %s\n\n%s\n' "$(date '+%B %e, %Y  %H:%M')" "$TEXT" > "$NEW_FILE"
    ;;
esac

copy
```

足够干净。空白被修剪，空的转录被丢弃，错误被记录而不是抛出。

第一次安装它什么也没做。configure.sh 在注释里警告必须先退出 Handy，然后并不强制执行，于是正在运行的应用八秒后把它的存储刷到上面，改动无声地消失了。

正确地安装它反而更糟。`paste_method` 是一个单一的全局设置，所以把它指向一个脚本，就会把每一次转录都送到那里。我下一次普通听写落进了捕获文件，根本没有到达任何应用。这个构建里没有 pbcopy，没有 osascript，没有回到前台应用的路径，它的 README 也从未提到这个取舍。这个工具靠破坏听写来捕获笔记。

所以它找到了埋在前端源码里、被我读过去了的平台门控，却漏掉了它正在打开的那个设置的后果。

于是我告诉它什么坏了、我想要什么，包括第二个热键，让普通听写不受影响。它回到 Rust，弄明白了两件事：第二个绑定在注册时会被跳过，除非启用了后处理；而 save\_entry 会在粘贴发生之前把哪个绑定触发记录为 post\_process\_requested。于是它启用后处理但不选择提示词，注册热键的同时不调用任何 API，然后读取最新的历史行来决定是追加还是粘贴过去。这个答案不是我给它的。

七分钟，七美分。第二轮花的钱是第一轮的两倍多，尽管上下文被缓存了，因为随着会话增长，缓存读取增加了一倍多。智能体花费跟踪的是累积的上下文，而不是任务大小。

它能用了。两个热键，两种模式，都对照日志验证过。

## DeepSeek Harness 对比 opencode 和 Claude Code

这三个工具不是面向同一个人的。

|  | **DeepSeek Harness** | **opencode** | **Claude Code** |
| --- | --- | --- | --- |
| 许可 | MIT | MIT | 专有 |
| 界面 | 浏览器 UI、headless、社区 TUI | 终端原生 | 终端原生 |
| 模型 | 任意，通过插件适配器 | 任意 | 仅 Anthropic |
| 成熟度 | 开发者预览，rc 阶段 | 成熟 | 成熟 |
| 扩展模型 | 每一层都可替换 | 插件与 LSP | 钩子、MCP、子智能体 |
| 运行其他智能体 | Claude Code、Codex、ACP | 否 | 否 |

[opencode 是我们以前覆盖过的那个](https://deepinfra.com/blog/claude-code-alternative)，它仍然是更好的日常主力：终端原生、与模型无关，而且成熟到它的粗糙之处都是已知的。Claude Code 在绝对意义上仍然是更好的编码智能体，也是获得一个编码智能体最昂贵的方式，而且被绑在单一厂商的模型上。

我原以为本地服务和浏览器标签页相对于终端是退步，但它们把成本赚了回来。每一个设置都是一个可以点击的地方。粘贴方法、沙箱模式、智能体预设、provider 表单，所有东西都摆在你面前，而不是藏在一次文档搜索后面。Claude Code 有一些设置我至今仍是偶遇，通常是在调试别的东西的时候。能这样轻松浏览设置，让一个预览阶段的工具变得平易近人。

dsh 有而两者都没有的是那些交换点。本文开头列出的所有东西，一直到替换智能体循环本身，在这里是一次配置改动，在其他任何地方都是一次 fork。这值不值得引入一个预览阶段的依赖，完全取决于你是在智能体之上构建，还是只是在用一个智能体。

## 谁应该运行 DeepSeek Harness

测试的版本是一个 rc，README 警告有破坏性变更，而上面那个构建里的两个 bug 是预览软件里常见的那类。但一条散乱的灵感笔记和两次提示词产出了一个能用的工具。没有人要求它做 UI，它也没有做。就交给它的东西来评判，这是个好结果。

**在以下情况运行它**：你在构建智能体基础设施而不是消费它；你想要一份能读的审计轨迹；或者你想要一个运行时，能调用你现有的智能体，同时把大部分 token 的账单记在开放权重模型上。

**暂时跳过它，如果**：你需要一个稳定的依赖；你想要一个无需组装、终端优先的工作流；或者你正赶着截止日期交付东西。如果你想要的是一个不需要你的笔记本电脑醒着就能运行的智能体，[托管智能体](https://deepinfra.com/blog/hosted-agents)比在你维护的机器上搭一个 headless profile 路径更短。

## DeepSeek Harness 评测：常见问题

### Deepseek Harness 可以用于生产环境吗？

不可以。固定版本，因为插件配置可能在各个 release candidate 之间变化。记住沙箱覆盖的是文件系统，而不是网络或进程表。而且因为一次运行可以干净地退出而输出却是坏的，你的审查步骤不能是「它报告成功了吗」，而这正是大多数智能体工作流建立在之上的习惯。

### Deepseek Harness 能用于非 Deepseek 端点吗？

能。添加一个带 base URL 和 openai-completions 协议的自定义 provider，任何 OpenAI 兼容网关都能用。预期需要在 `$DSH\_HOME/settings.yaml` 里为推理模型设置 compat 开关，因为适配器从 URL 猜测请求形状。

### DeepSeek Harness 能使用 Claude Code 或 Codex 吗？

能。它自带 subagent-claude-code 和 subagent-codex provider，把任务委派给各自的产品，还有运行你现有 hooks.json 的钩子桥接。每个插件都固定并自带自己的 CLI，而不是使用你 PATH 上的那个；两者在你把它们装进 profile 之前都是休眠的；认证对每个产品保持原生。

### 我必须使用浏览器 UI 吗？

不必。`dsh –profile headless "job"` 运行一个会话然后退出，这是对 CI 友好的形态，而社区 TUI profile 通过 `dsh plugin` 安装。浏览器是默认选项，而不是唯一选项。

### Dsh 与 Linux 的 dsh 命令有关吗？

没有。Linux 的 dsh 是一个用于在多台主机上运行命令的分布式 shell。DeepSeek 的 dsh 与它无关，如果你两个都装了，它们会在你的 PATH 上冲突。

### 一次运行实际要花多少钱？

比标价暗示的更多，因为智能体每一轮都会重放它的上下文。最重要的杠杆是哪个模型处理哪一步：用 V4-Pro 跑外层循环、把机械性子任务委派给 V4-Flash，能把输出账单改变一个数量级以上，而在这个 harness 上，这只是 settings.yaml 里按模型的一行，而不是重写。

## 开始使用

这里提到的每个模型都运行在 DeepInfra 的 OpenAI 兼容 API 上，所以把 dsh 指向它就是一次 base URL 加一个 key。浏览[模型目录](https://deepinfra.com/models)了解价格和上下文窗口，或者读 [API 文档](https://deepinfra.com/docs)了解端点细节。

正在用智能体运行时和它下面的开放权重模型构建东西？告诉我们什么坏了。通过 [feedback@deepinfra.com](mailto:feedback@deepinfra.com) 联系我们，加入 [DeepInfra Discord](https://discord.gg/deepinfra)，或者在 X 上 [@DeepInfra](https://x.com/DeepInfra) 找到我们。
