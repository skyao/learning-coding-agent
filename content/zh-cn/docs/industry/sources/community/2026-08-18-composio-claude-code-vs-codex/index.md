---
title: "Claude Code 与 Codex：两者各用 100 多小时后的体会（2026）"
linkTitle: "Claude Code 对比 Codex"
date: 2026-08-18
originalTitle: "Claude Code vs Codex: What I Learned After 100+ Hours With Both (2026)"
sourceUrl: "https://composio.dev/content/claude-code-vs-openai-codex"
author: "Prathit Joshi"
publisher: "Composio（博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [实测评测, Agent 循环, 上下文工程, 开放与价格]
products: [claude-code, codex]
dateNote: "date 取页面 JSON-LD 的 datePublished；原文称内容截至 2026 年 6 月。"
---

{{< source-info >}}

**收录说明**：工具集成服务商 Composio 的博客，作者 Prathit Joshi；文中推广 Composio 的 MCP 集成，基准一节用的是 Composio 自己的评测集。直接下载网页，用 extract.py 抽取；删去署名行、分类标签。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者称两者都用了几个月，以截至 2026 年 6 月的状态，从 harness、模型、功能、指令遵循与 skills、定价、生态、UX、基准几方面比较。文首总结表把 harness、指令遵循与 skills 判给 Claude Code，模型、功能、定价判给 Codex，UX 视个人而定。Harness 一节认为两者核心循环几乎相同，差别在上下文管理：Claude Code 把大的工具输出存进文件，Codex 对大输出保留头尾、丢掉中间；作者举了一次 26 小时、约 570K token 的会话压缩到约 10K 后仍记得此前修复的例子。基准一节在 Composio Golden Eval 的 47 个用例上，Fable 5 + Claude Code 通过 47 个，GPT-5.6 Sol high + Codex 通过 45 个；同用 DeepSeek V4 Flash 时两者都通过 16/30，Claude Code 中位耗时 122.7 秒、成本 3.116 美元，Codex 为 245.0 秒、1.294 美元。

**保留理由**：第三方并排对比两个 harness 的上下文处理、规则文件与 skills 路径等差异，并给出同一模型下的 harness 基准数据。

---

我曾是 Cursor Agent 的忠实粉丝；遗憾的是，我的使用量已经降到 0。我所有的编程工作都交给了两位顶级选手：Claude Code 和 Codex。它们最初是基于终端的界面，但此后已可在云端、手机上以及作为桌面应用使用。

我花了数百小时交付生产代码，并做了大量开源贡献。

我和很多仍在为日常使用该选 Codex 还是 Claude Code 而犹豫的开发者聊过。毕竟，每月 200 美元的投入有点多，你不会想为买错而后悔。

鉴于过去几个月我广泛使用了两者，我决定写这篇博客比较这两个编程运行框架。这样你就能清楚了解它们的差异，以及该选哪一个。

我基于以下方面进行比较：

- 运行框架工程
- 模型性能
- 相关功能
- 指令遵循、skills
- 生态系统
- 以及定价。

以下所有内容均截至 2026 年 6 月；模型能力随时可能变化。

那么，开始吧。

![Claude Code 终端](images/img-00-uyjdek.png)![Codex 终端](images/img-02-d82648.avif)

## 太长不看（TL;DR）

| 部分 | 胜者 | 原因 |
| --- | --- | --- |
| 运行框架 | Claude Code | 在冗长、工具密集的会话中更好地保持上下文。当工具产出大量输出时，它会把完整输出保存到文件，而不是截断 |
| 模型 | 使用 GPT 5.6 Sol 的 Codex | Fable 5 更聪明，但由于用量限制往往消耗得更快。GPT 5.6 Sol 成本效益相当好，性能几乎相同 |
| 功能 | Codex | Codex 让我能把任务发到云端，/review 可按需快速进行代码审查 |
| 指令遵循 + skills | Claude Code | Codex 遵循指令稍微更可靠，但 Claude 有更多针对其模型专门化的 skills |
| 定价 | Codex | 仅用 20 美元计划就不那么容易触顶。OpenAI 也趋向于放宽 Codex 限制，而 Anthropic 的智能体政策近几个月一直在变 |
| 用户体验 | 主观 | 对我来说，Claude Code CLI 在简洁性和可扩展性上胜出。但 Codex macOS 应用比 Claude AI 干净、精致得多 |

#### 总结

Codex 在我每天处理的事情上胜出：稳定性、委派，以及相同词元量下更多的使用。当你投入精力做设置、在长会话中使用运行框架并打造优秀的 skills 生态时，Claude Code 胜出。Codex 最终以三比二获胜，但两者都值得装着。

相关阅读：[OpenCode vs Claude Code](https://composio.dev/content/claude-code-vs-open-code)

## 1 . 运行框架工程：Claude Code vs. Codex

运行框架是把模型变成编程智能体的东西。两者的核心循环几乎相同：

```
while needs_follow_up:
    1. Gather conversation history
    2. Send to LLM with tools
    3. Process response:
       - If tool calls → execute them, add results, continue
       - If just text → done with this turn
```

![image.png](images/img-03-f5a1f2.avif)

所以循环并不是它们的差异所在。决定运行框架好坏的，是那些不体面的东西：上下文管理、截断、沙箱和错误处理。

|  | Claude Code | Codex |
| --- | --- | --- |
| 大型工具输出 | 超过一定限度后，把大输出保存到文件，而不是截短（25K 词元，最多 500K 字符） | 头部/尾部截断，中间完全丢弃 |
| 轮次之间的上下文 | 压缩后重新加载 [CLAUDE.md](http://claude.md/) | 只发送发生变化的内容 |
| 沙箱 | 权限门控与操作系统级 | 权限门控与操作系统级 |

我注意到，两者最大的差别出现在 MCP 工具返回大响应时。Codex 截掉中间，我就丢失了那里面的内容；Claude 保留整个响应并从中提取。但真正让我认可 Claude 上下文处理的，是一次压缩。

![image.png](images/img-04-c04d56.avif)

真实例子：我在一个 macOS 应用里有一个 26 小时的会话，其中两个浮动面板埋在一个更大的构建里。

早期，Opus 遇到一个已知的 macOS bug：无边框面板不接受按键输入，除非覆盖某个特定属性。它用自定义子类正确修复了第一个面板，却漏掉了第二个面板上的同样修复。

到那时，会话大约有 570K 词元。我运行了 `/compact`，把它压缩到约 10K，然后去睡觉。

八小时后我回来，试着在第二个面板里输入，什么也没发生。我发了一句：「你到底建了什么鬼？」

五秒后，没有再读任何一个文件，Opus 就解释了确切的问题：面板是无边框且不激活的，那个属性默认为 false，而它设置的标志依赖于覆盖该属性，「而我从未这么做。」

这句话就是重点。

这是关于它自己一天前工作的一个反事实陈述，跨越了一夜的间隔和 57 比 1 的上下文压缩。它没有从头重新推导这个 bug。它记得自己在第一个面板上解决过同样的问题，却漏掉了第二个。

九十秒后，交付的修复本质上与 24 小时前交付的是同一个子类，只是为新面板改了名。

这就是差别。工程记忆经受住了压缩。

Codex 对我来说做不到这一点。中间部分消失了，架构记忆也随之消失。

#### 胜者：Claude Code

Claude 更好地处理上下文、大输出和长会话记忆。Codex 的沙箱更好，但对我实际构建时的那种冗长、工具密集的会话，Claude 胜出。

## 2 . 模型：Fable 5 vs GPT 5.6 Sol High

Claude Fable 5 和 GPT‑5.6 Sol High 都是强大的智能体模型，但各有优势。Fable 侧重可靠性。Sol High 侧重速度、词元使用和成本。

为了看看哪一个在真实用例中表现最好，我们在 Composio Golden Eval 基准上让两者正面对决。

它包含 47 个用例，横跨多个应用和工作流类别，包括软件开发、问题跟踪、客户支持、CRM、分析、沟通和生产力。

阅读我们对 [Fable vs GPT-5.6 Sol](https://composio.dev/content/gpt-vs-fable) 的完整比较，查看完整基准结果。

| 指标 | Fable 5 + Claude Code | GPT‑5.6 Sol high + Codex |
| --- | --- | --- |
| 通过场景数 | 47/47 | 45/47 |
| 成功率 | 100% | 95.7% |
| 平均运行时词元数 | 276,957 | 223,779 |
| 平均智能体耗时 | 84.4s | 79.6s |

Fable 完成了全部 47 个工作流，而 Sol high 完成了 45 个。当任务要求精确的最终结果时，Fable 更可靠。

Sol high 使用的运行时词元少约 19%，完成速度快约 6%。它的工具调用多约 27%，因此常采用更迭代的流程。

在 DeepSwe 上成本差异更大。两个模型都达到 69% 的通过率。Fable High 成本：每任务 $9.18；Sol High 成本：每任务 $3.47。

在相同通过率下，Sol High 还使用了 28,000 个输出词元和 37 个步骤。Fable High 使用了 57,000 个输出词元和 59 个步骤。

当一个错误操作可能造成严重问题时，用 Fable。对于编程、调研、抽取以及可以重试失败运行的高量智能体任务，用 Sol high。

#### 胜者：GPT 5.6 Sol

对大多数工作而言，GPT‑5.6 Sol high 在性能、速度和成本之间提供了最佳平衡。当可靠性比成本更重要时，Claude Fable 5 仍是更安全的选择。

## 3 . 功能比较：Claude Code vs Codex

我去找了人们日常真正会用的东西。

两组日常功能几乎一一对应：

|  | Claude Code | Codex |
| --- | --- | --- |
| 项目规则文件 | [CLAUDE.md](http://claude.md/)，每次会话开始时读取 | [AGENTS.md](http://agents.md/)，带分层覆盖（全局、仓库根、逐目录） |
| 斜杠命令 | 已并入 skills，/command 和 skill 是同一件事 | 控制实时会话：/model、/plan、/compact |
| 循环内代码审查 | 通过子智能体 | /review，只读审查器，把发现作为自己的一轮呈现 |
| 条件上下文 | Skills 仅在任务匹配时加载 | Skills + /goal，在整个会话中保持一个目标 |
| 上下文隔离 | 子智能体各有自己的窗口，Explore 智能体用于代码库问答 | 按项目为模型/沙箱/审批组合提供 Profiles |
| 确定性 | Hooks：写入前扫描密钥，保存时运行 Prettier，编辑后类型检查 | 审批/沙箱模型，从只读到工作区写入 |
| 委派 | Agent View、claude --bg、Slack 中的 Claude Code | codex cloud / codex cloud exec，这一组里最顺滑的 |

大多数说 Claude 无视指令的人，其实只是 [CLAUDE.md](http://claude.md/) 太单薄。而且这一切变化很快。Slack 交接已经处于过渡中，我非常期待看到 Claude Code 接下来把 Slack 集成带向何方。

### 值得借鉴的冷门功能

关于 Codex：

- **Best-of-N 运行。** 给 codex cloud exec 加上 --attempts（1–4），它就会为同一任务生成不止一个解法。对付棘手 bug 很好用，让它试三次再挑最好的。
- **在 PR 评论中 @codex**，把一项改动委派给云任务，例如 `@codex add this to AGENTS.md`。
- **浏览器自审。** Codex 会启动自己的浏览器，看看自己构建了什么，迭代，并把截图附到 PR 上。这是我所见过的智能体最接近人类检查自己前端工作的方式。

关于 Claude Code：

- **/team-onboarding**，我从没见过有人用它。它会读取你的 [CLAUDE.md](http://claude.md/)、skills、子智能体、hooks 和工作流，为新开发者写一份上手文档，内置功能，无需安装。
- **无头模式。** Claude -p 通过 stdin/stdout 运行单个非交互轮次，正是它把 Claude 接到 GitHub Actions、定时任务和 pre-commit hooks 上。大多数人从没打开过这个开关。

**胜者：Codex。** 两者都有很深的功能集，但 Codex 的边缘功能是我会伸手去用的。云端委派让我把工作交出去并继续推进，而 /review 是两者提供的循环内代码审查中最干净的。冷门功能也更领先。如果你投入精力，Claude 的可扩展性更深，但大多数日子我不构建自定义工作流；我委派并审查，而这正是 Codex 的赛道。

## 4 . 指令遵循与 skills

两者都是告诉智能体该如何行为的方式：常开规则和按需规则。

### 哪一个真正听话？

常开的指令文件对 Claude Code 是 `CLAUDE.md`，对 Codex 是 `AGENTS.md`。两者都在会话开始时冷读取，因为默认都没有持久记忆。

在 Opus 4.7 时代的大部分时间里，Codex 就是更服从。它会遵循好几页之前的指令，并待在你设定的边界内。Claude Code 更反复无常。它有时把一个问题当成分歧，然后跑去编辑你从未要求它碰的代码。人们会往提示词后追加「这只是一个问题，不要改代码」只是为了让它坐稳，这是有原因的。

我遇到的最糟糕版本是在 OpenClaw 上，它坏得足够频繁，以至于我保留 Claude Code 就是为了给它打补丁。有一次配置坏了，我把 Claude Code 指向那个文件让它修复。它删掉了整个 OpenClaw 安装，然后道歉。我让它修一个文件。它把整个东西都删了。

到 Opus 4.8，Claude 在长会话中不再那么容易漂移，并且可以在会话中途纠正，而不只是在开始时。它还加入了对话中途的系统消息，这意味着你可以在会话深处注入更新后的指令，而不必重述整个项目上下文。

是的，我仍然更偏爱 Opus 4.8 而非 Fable，因为它是多么优秀且全面的一款模型。

机制也不同。Claude 沿目录树向上查找父级上下文。Codex 从仓库根向下遍历并拼接指令，因此更深的文件覆盖更浅的文件。实践中，Codex 更容易知道哪条规则赢了。

两种情况都有两点帮助。写祈使句，而不是观察句。「绝不要使用内联 mock，要用 `src/test/factories`」比「我们一般避免内联 mock」更有效。并把文件控制在大约 200 行以内。臃肿的指令文件通常会降低遵循度，而不是提高。

### skills 如何比较？

Skills 是同一想法的条件版本。[SKILL.md](http://skill.md/) 文件保持休眠，仅在任务匹配时加载，因此它们能覆盖模型的通用默认行为，而不必常驻上下文。

Skills 是共享标准，因此你写的文件在两个工具里都能运行。差异在边缘处：

|  | Claude Code | Codex |
| --- | --- | --- |
| 发现路径 | .claude/skills/ | .agents/skills/ |
| 设置格式 | JSON | TOML |
| 扩展 | 上下文分叉、shell 预处理、工具门控 | openai.yaml 用于 UI 元数据 |
| 交叉兼容 | 能正常读取 Codex skills | 安全忽略 Claude 专有字段 |

#### 胜者：整体上是使用 Opus 4.8 的 Claude Code。

Codex 在长会话中遵循指令稍好一些，如果服从是唯一的维度，这一项我会给它。但对大多数人来说，skills 是更大的故事，而那是 Claude 的主场。

Anthropic 创建了 [Agent Skills](https://composio.dev/content/top-agent-skills) 标准并公开推出，和他们在 MCP 上的做法一样，而 Codex 是采纳了它，而不是参与设计它。

Codex 也能正常读取同样的文件，但当你去挑 skill 时，你是在 Claude 建的商店里购物。加上 4.8 弥合了大部分指令遵循差距，Claude 在这一合并部分略胜一筹。

## 5 . 定价与用量限制：Claude Code vs Codex

各档位对齐得几乎令人起疑：

| 计划 | Anthropic | OpenAI |
| --- | --- | --- |
| 入门 | Pro，$20 | Plus，$20 |
| 中档 | Max 5x，$100 | Pro 5x，$100 |
| 顶级 | Max 20x，$200 | Pro，$200 |

标价几乎不重要。你买的是每美元能换到的智能体时间，而这就是它们分道扬镳的地方：

|  | 入门（$20） | 中档（$100） |
| --- | --- | --- |
| Claude | Pro，约 45 条消息 / 5 小时，很快触顶 | Max 5x，约 225 条消息 / 5 小时 |
| Codex | Plus，很少让你考虑限制 | Pro 5x，约 150–750 条本地消息 / 5 小时 |

Codex 的数字是一个范围，因为 OpenAI 现在按词元用量计费，而不是按消息，所以重度会话消耗得更快，而更轻量的 Codex-mini 模型获得数倍的余量。我用的是完整模型的稳态数字，因为那才是与 Opus 的公平比较。

在 20 美元这个大多数人身处的下限，Plus 很少让我考虑限制。Claude Pro 用量消耗很快，有时在第一个小时内就用完，而 Opus 消耗额度的速度比 Sonnet 快 5 到 10 倍。

我对此并不哲学化。我构建了一个仪表盘，一个 Tauri 应用，实时监视我在 Claude Code、Codex、OpenCode 和 Gemini 上的花费，其中一个 CSS 变量就叫 money-green。那个仪表盘的结论是：Codex 从未触发过它。数月的会话和 Codex CLI 从未一次成为我不得不绕开的约束。

Anthropic 的成本是我专门造了工具去追踪的；Codex 的成本我从来不必考虑。在 100 美元档，两者瞄准同样的全天候用户，而消息数仍偏向 Codex。

两种情况下都值得知道：你 shell 里一个游离的 `ANTHROPIC_API_KEY` 会在你的订阅闲置时悄悄按 API 费率给 Claude Code 计费。

#### 胜者：Codex

在 20 美元档，Plus 在触顶前提供了远得多的实验空间。

模型在 API 层面的成本大致相同，所以这从来不是词元费率的问题；而是两家公司如何打包日常使用，而现在，Anthropic 在圈定用量，OpenAI 则在不断放宽。如果你是生活在 Claude Code 里的重度 Opus 用户，Claude Max 值这个价，但就每美元的实际价值而言，Codex 胜出。

## 6 . 生态系统：插件、MCP、Skills

两者都支持插件、MCP 和 Skills，而且连接方式几乎对称。Claude Code 通过 `claude mcp add` 在项目根目录的 `.mcp.json`（用户范围为 `~/.claude.json`）中注册 MCP 服务器；Codex 把它们保存在 `~/.codex/config.toml` 的 `[mcp_servers.<name>]` 表中。

无论哪种方式，你指向相同的连接器、使用相同的凭据，而且两者都说远程可流式 HTTP MCP，所以像 Composio 这样的托管端点接入其中一个的方式，与接入另一个完全相同。

在每个工具中安装同一个连接器只需一条命令。Claude Code：

```
claude mcp add --scope user --transport http composio <https://connect.composio.dev/mcp>
```

在会话中运行 `/mcp` 触发 OAuth 流程并确认已连接。Codex：

```
codex mcp add composio --url <https://connect.composio.dev/mcp>
codex mcp login composio
```

`login` 会打开相同的 OAuth 流程。相同的端点、相同的凭据，不会向任一配置写入 API 密钥。

它们真正分道扬镳的地方是 MCP。

Claude Code 把工具当作工作循环的一部分，而非事后补充。它会运行 `/mcp`，检查哪些工具可达，并在开始构建前读取工具 schema。这意味着它针对实际的响应结构来写代码，而不是猜测 API 可能返回什么。

连接器层本身并不偏向任何一个智能体。Skills 和 MCP 是共享标准，连接器在设计上就与智能体无关。模型和运行框架会不断变化。有用的部分是你接入它们的东西。

这正是 Composio 的用武之地。它通过 MCP 为智能体提供 GitHub、Slack、Gmail、Linear 等真实工具以及 1,000 多个其他集成，认证和词元处理都已管理好。你把智能体指向一个服务器，它就能开 pull request、发频道消息、提 issue，或跨应用工作，而无需你为每个 API 写包装。

智能体正变得越来越可互换。杠杆在于你连接到它的工具。

#### 胜者：平局

这是我不愿判给任何一方的部分。两者都能触达各处，都说 MCP，而且连接器层是刻意共享的。Claude Code 更原生地对待工具，这确实是优势，但它足够小、也足够依赖环境，以至于生态系统本身不足以成为二选一的理由；它是你不必抉择的那部分。

## 7 . 用户体验

Codex 应用（现已并入 ChatGPT 桌面应用）构建得非常好。它有一个智能体能非常轻松使用的浏览器，在测试和构建前端界面这类任务上表现出色；对调研也很棒。然而 Claude 桌面应用还有工作要做；存在前端故障，虽然它能合理运行，但不像 ChatGPT 桌面应用那样顺滑。Claude 的语音输入不太好，很多时候我用语音模式的对话会从前端消失，相比之下 ChatGPT 的语音模式非常好。

#### 胜者：平局

这是我不愿判给任何一方的部分。两者都能触达各处，都说 MCP，而且连接器层是刻意共享的。Claude Code 更原生地对待工具，这确实是优势，但它足够小、也足够依赖环境，以至于生态系统本身不足以成为二选一的理由；它是你不必抉择的那部分。

## 8 . 基准

基准通常把模型和运行框架当作一个整体来测试，很难看出运行框架起了多大作用。因此，我让 DeepSeek V4 Flash 在两个智能体运行框架上运行，同时保持任务和工具设置相同。

每个运行框架通过 Composio 的托管 MCP 路由器和元工具接收 30 个相同的、困难的多应用任务，每个任务限时 900 秒。Claude Code 和 Codex 都通过 OpenRouter 以最高推理强度运行，这给了我们一个干净的比较。

在此阅读完整报告：[Finding the best harness for DeepSeek V4 Flash](https://composio.dev/content/best-agent-harness-deepseek-v4-flash)

| 运行框架 | 通过 | 中位耗时 | 工具调用 | 估算成本 | 每次成功成本 |
| --- | --- | --- | --- | --- | --- |
| Claude Code | 16/30（53.3%） | 122.7s | 358 | $3.116 | $0.195 |
| Codex | 16/30（53.3%） | 245.0s | 448 | $1.294 | $0.081 |

结果质量完全相同：两者都通过了 30 个任务中的 16 个。它们达到这一分数的方式却大不相同。

Claude Code 的中位耗时约为一半，工具调用少 90 次。Codex 耗时更长、调用更多，但整个运行的成本低约 58%。Codex 成功完成一个任务约花八美分，Claude Code 约十九美分。

这种差异会迅速累积。当你坐在那里等智能体完成时，Claude 给你更快的反馈。Codex 在相同成功率下把预算拉得更远，这在你并行运行多个智能体或把长任务发到云端时很重要。

30 个场景中只有六个在两个运行框架上都能通过，所以这些确实是混乱的工具使用任务，涉及 GitHub、Gmail、Slack、Airtable、Google Calendar 和 Sheets 等应用。

#### 胜者：平局

Claude Code 在速度上胜出，Codex 在成本上胜出。它们最终得分相同，这印证了本次比较中更宏观的分野：Claude 的运行框架跑得更快，而 Codex 给你更多继续工作的空间。

## 那么该选哪一个

Codex，三部分比两部分。但这个比分低估了两者有多接近，而且哪些部分归谁，比数量更重要。

![](images/img-05-5ee1f2.avif)

Claude 赢的是那些只要你投入就会回报的东西。会话变长变乱时运行框架挺得住，而 skills 是它的主场，因为 Anthropic 制定了大家纷纷效仿的标准。写好一份 [CLAUDE.md](http://claude.md/)，建好 skills 文件夹，你就会得到回报。

Codex 赢的是我每天处理的事情。它很稳：我过几天回到一个仓库，它会从上次离开的地方接着做，而 Opus 对我来说做不到这一点——这周很犀利，下周就硬编码值。我实际使用的功能是委派某件事并审查它，两者在 Codex 上都更好。而且我在定价上晚得多才撞墙，而 Anthropic 一直在收紧你得到的东西。

Opus 在状态好的日子是更好的模型。我只是没法按需让它进入好状态，而这是个很大的问题。

## 选择 Claude Code，如果

- 你自己编写 skills 并构建自定义工作流；其可扩展性更深，会回报这份投入。
- 你长期处于冗长、工具密集的会话中，上下文管理和大型工具输出很重要。
- 你是重度 Opus 用户，生活在 Claude Code 里，从不碰外部工具；那正是 Max 值回票价的地方。
- 你想要 skills 生态、anthropics/skills 仓库、skill 创建器和市场，全都锚定在这里。
- 你从零开始项目，用 , `-dangerously-skip-permission,` 运行它，这是从想法到可运行代码最快的路径。

## 选择 Codex，如果

- 你希望它这周的表现和上周一样，无需照看，稳定胜过峰值聪明。
- 你的日常循环是委派并审查；Codex Cloud 和 /review 是两者最干净的版本。
- 你对 20 美元下限的价格敏感。Plus 在撞墙前给出远得多的余量。
- 你过几天回到仓库，需要智能体从上次离开的地方接着做。
- 你主要维护和扩展现有代码库，它能在不被指明查看何处的情况下跟踪系统中的相关改动。

所以这取决于你是什么样的开发者。我写这篇文章时原本预期 Claude 会赢。我用它用了很久，而它的可靠性正是让我改观的原因。

两者都装着。每次发布都可能翻转，这里的任何一部分都可能随下一次 Opus 或 Codex 更新而改变。但如果今天有人逼我卸载一个，那不会是 Codex。
