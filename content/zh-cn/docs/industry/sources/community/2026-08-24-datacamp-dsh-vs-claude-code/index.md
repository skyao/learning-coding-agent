---
title: "DeepSeek Harness 与 Claude Code：同一模型下有什么不同"
linkTitle: "DataCamp：dsh 对 Claude Code"
date: 2026-08-24
originalTitle: "DeepSeek Harness vs. Claude Code: What Changes With the Same Model?"
sourceUrl: "https://www.datacamp.com/blog/deepseek-harness-vs-claude-code"
author: "Khalid Abdelaty"
publisher: "DataCamp（博客）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 扩展机制, 安全]
products: [deepseek-harness, claude-code]
reprintUrl: "https://web.archive.org/web/20260911113920id_/https://www.datacamp.com/blog/deepseek-harness-vs-claude-code"
dateNote: "date 取页面 JSON-LD 的 datePublished（2026-08-24T15:00:00Z）。原站拒绝自动访问（403），依据 Internet Archive 2026-09-11 11:39:20（UTC）的快照存档。"
---

{{< source-info >}}

**收录说明**：在线教育平台 DataCamp 的博客，作者在 Windows 上用同一个模型、同一仓库和提示词分别运行 DeepSeek Harness 与 Claude Code，并比较两者的架构、权限与成本。原站对直接下载返回 403，经用户 2026-12-01 同意改用 Internet Archive 快照；快照的静态 HTML 不含正文，从页面内嵌的 __NEXT_DATA__ 数据按顺序取出正文、图片与 FAQ 块重建后抽取，删去目录、课程推广、作者简介和课程轮播；两段 Wistia 嵌入视频改为占位链接；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者在 Windows 上用同一个模型 Claude Sonnet 5，让 DeepSeek Harness 和 Claude Code 修复同一个 TypeScript 小库中的一行错误，十个测试里有三个失败。两者产出的补丁逐字节相同，原测试集均通过；Claude Code 报告用时 55.0 秒，Harness 为 125.4 秒。Harness 的 `workspace-write` 沙箱在 Windows 上无法启动，Web UI 三次请求批准，作者授予了 `danger-full-access`；Claude Code 使用 `accept-edits`。成本方面，Harness 这次运行按 Anthropic API 标价约 0.11 美元，Claude Code 显示 0.349 美元（使用订阅凭据），文中说二者来自不同计费系统，不能直接比较。作者还对比了两者的架构，并说明只做了一次计时试验，结论只是一个 Windows 案例。

**保留理由**：提供同一模型下两个 harness 的对照实测，包括补丁、用时、权限批准次数和成本，已收的基准资料多为不同模型或多 harness 打分，没有与 Claude Code 在同一模型下的单任务对照。另有对两者扩展单元、会话日志和模型支持范围的并列表格。

---

编程智能体之间的大多数比较都会变成速度、价格、工具数量或基准分数的竞赛。这种框架漏掉了区分这两个工具的关键问题：开发者能替换掉多少智能体运行时？

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 与 [Claude Code](https://www.datacamp.com/tutorial/claude-code) 在不同层次上回答这个问题。Harness 把模型适配器、存储、沙箱和智能体循环作为插件暴露出来。Claude Code 则把它内置的循环围绕 Claude 打包，并为工作流增加扩展点。在这里，这条边界比比较 DeepSeek 和 Claude 作为模型更重要。

我把同一个坏掉的仓库和同一个 Claude 模型交给两个工具，看看运行时改变了什么。一个个案研究无法给产品排名，但它说明了为什么 harness 不是一个背景细节。我会聚焦于模型选择、设置、验证、日志和成本上的差异。

## 摘要（TL;DR）

- 如果运行时是工作的一部分：Harness 把模型适配器、存储、沙箱和智能体循环作为可替换插件暴露出来，并支持多个模型提供商。
- 如果主要工作是应用代码：Claude Code 打包了更多运行时，并通过 Skills、hooks、MCP 及相关功能扩展其工作流。
- 同模型测试：两者产出的补丁逐字节相同，并都通过了原测试集。在这次 Windows 运行中，Claude Code 报告 55.0 秒；Harness 在三次批准提示后记录为 125.4 秒。
- 成本：DeepSeek Harness 本身没有许可费；模型用量由所选提供商计费，适用时还有基础设施成本。Claude Code 包含在付费 Claude 套餐中。
- 快速规则：日常应用工作从 Claude Code 开始。当更改或检查运行时是任务的一部分时，从 Harness 开始。

## DeepSeek Harness 与 Claude Code：快速对比

| 维度 | DeepSeek Harness | Claude Code |
| --- | --- | --- |
| 它是什么 | 带有可替换部件的智能体运行时 | 打包好的编程智能体 |
| 许可与状态 | MIT，开发者预览，无稳定版本 | 专有，生产级产品 |
| 模型 | DeepSeek、Anthropic、OpenAI、Bedrock、Vertex、Azure、本地 | Claude，直接或经 Bedrock 和 Vertex |
| 可替换的循环 | 可以，一个可覆盖的插件条目 | 不可以，扩展围绕它挂载 |
| 扩展单元 | Cordis 插件，任意运行时能力 | 捆绑 skills、hooks、agents、MCP 的插件 |
| 运行历史 | 只追加的类型化事件日志，可重放 | JSONL 记录、检查点、OpenTelemetry |
| 界面 | 本地 Web UI、headless CLI、Python SDK | 终端、IDE、桌面、Web、Slack、CI |
| 设置 | 需要提供商配置和对 profile 的熟悉 | 默认设置更低；权限、hooks、MCP 和项目配置可选 |

## 什么是 DeepSeek Harness？

DeepSeek Harness 是一个[目前处于开发者预览阶段的开源智能体 harness](https://deepseek.com/harness/en/)。它提供模型使用工具和上下文的运行时，也能运行来自 DeepSeek 以外提供商的模型。它的 README 警告说，更新可能会破坏现有设置。

如果你有兴趣试用，我建议从我们的 [DeepSeek Harness 教程](https://www.datacamp.com/tutorial/deepseek-harness)开始。

### DeepSeek Harness 如何工作

智能体循环是以插件形式实现的。Harness 使用 [Cordis](https://github.com/cordiverse/cordis) 来组合模型适配器、工具、会话、存储、沙箱和循环。

Cordis 让插件能够发现服务并交换事件。依赖变化会加载或卸载插件；热重载会清理过期的监听器和后台任务。

默认 profile 把循环显示为一项配置。`dsh --profile headless --dump-default-config` 包含这个条目：

```
- id: agent-loop
  name: '@deepseek-ai/dsh-agent-loop'
  config:
    agents: []
```

这个条目可以通过 `cordis.patch.yml` 替换，这说明循环本身不是固定的。

[视频：嵌入视频](https://fast.wistia.net/embed/iframe/sbvd2wq3sz)

插件面板，展示运行时的各个部分。视频由作者提供。

### 四种运行时模式

DeepSeek Harness 提供四种不同的运行时模式。

- **Standard**：完整的编程智能体模式
- **PTC**/**Code**：把多个工具调用组合到一个 TypeScript 程序里
- **Minimal**：只保留持久 bash 和 str\_replace\_editor
- **Creator**：用于检查和测试运行时

DeepSeek 的基准测试用的是 *Minimal* 模式。

## 什么是 Claude Code？

Claude Code 是 Anthropic 的专有编程智能体和智能体 harness，可用于本地或托管使用，覆盖终端、IDE、桌面、Web、Slack 和 CI。

CLI 在项目目录内以 `claude` 启动。该目录成为默认文件范围，会话从 `CLAUDE.md` 读取项目指令。用户可以稍后扩大文件访问范围或添加外部服务。

Anthropic 把这些界面呈现为访问 Claude Code 的方式。本地会话在你的机器上运行。云会话在托管环境或由你组织运营的服务器上运行。Remote Control 让浏览器可以操纵本地工作。

最好的起点是我们的 [Claude Code 教程](https://www.datacamp.com/tutorial/claude-code)和 [Claude Code 最佳实践指南](https://www.datacamp.com/tutorial/claude-code-best-practices)。

### 内置循环与扩展

[Anthropic 把 Claude Code 描述为围绕 Claude 的智能体 harness](https://code.claude.com/docs/en/how-claude-code-works)，具有重复的上下文、行动和验证循环。用户可以在运行过程中操纵它。

Claude Code 在本地存储会话，并在窗口填满时压缩更早的上下文。`CLAUDE.md` 和自动记忆在会话之间携带选定的指令和项目细节。子智能体使用单独的上下文窗口，并把摘要返回给父会话。

### Claude Code 的扩展层如何工作

Claude Code 支持多种扩展机制。`CLAUDE.md`、[skills](https://www.datacamp.com/tutorial/claude-skills)、[hoo](https://www.datacamp.com/tutorial/claude-code-hooks)[ks](https://www.datacamp.com/tutorial/claude-code-hooks)、[MCP](https://www.datacamp.com/tutorial/mcp-model-context-protocol)、[子智能体](https://code.claude.com/docs/en/sub-agents)、插件、Agent Teams 和 Agent SDK 都能扩展其工作流。

这些扩展围绕 Claude Code 的内置循环运作。Hooks 可以强制执行工具调用规则，而 Agent SDK 在代码中提供工具和上下文管理。

## DeepSeek Harness 与 Claude Code：架构与控制

DeepSeek Harness 把更底层的运行时部件暴露出来供替换。Claude Code 保持其内置循环固定，并支持围绕它的扩展。

### 可替换的运行时对打包好的智能体

DeepSeek Harness 把运行时视为可配置的基础设施：模型适配器、存储、沙箱和循环都可以通过 profile 条目替换。Claude Code 保持其内置循环固定，并围绕它扩展工作流。

DeepSeek Harness 可以用这个机制替换模型提供商或其他运行时部件。这里的「插件」一词范围也不同：

- Claude Code 的插件围绕循环捆绑功能。
- DeepSeek Harness 的插件可以定义运行时本身的部分。

### 模型支持与提供商选择

DeepSeek Harness 支持更多模型提供商。它运行 DeepSeek、Anthropic、OpenAI、云提供商以及兼容的本地端点。Claude Code 运行……嗯，Claude。换句话说，DeepSeek Harness 可以托管 Claude，但 Claude Code 不能托管 DeepSeek。

这就是我能在测试中固定模型的原因。拿 Harness 里的 DeepSeek 模型去比 Claude Code 里的 Claude，会同时改变两个变量。

提供商选择增加了凭据和端点设置，包括确切的模型 ID。Claude Code 控制模型家族和大多数请求行为。

更换提供商并不保证行为相同。模型可能支持不同的工具格式、上下文大小或推理控制。Harness 保留周围的插件设置，但提供商适配器仍必须匹配所选的端点。

### 会话日志与运行可追溯性

DeepSeek Harness 把提示词、上下文注入、工具调用和权限决定记录在只追加的事件流中。它的轨迹视图显示每条记录的来源，并支持恢复、分叉、搜索和重放。

Claude Code 存储 JSONL 记录，支持恢复和分叉，并发出 OpenTelemetry 追踪。

两者都暴露会话历史，但 DeepSeek Harness 把更多运行时路径放进了 UI。

[视频：嵌入视频](https://fast.wistia.net/embed/iframe/urvdfoey8i)

轨迹视图重建一次完整运行。视频由作者提供。

### 执行环境与权限

DeepSeek Harness 在 Linux 上使用 bubblewrap 或 Landlock，在 macOS 上使用 Seatbelt，在 Windows 上使用受 ACL 限制的 token。如果沙箱无法启动，Harness 会停止命令。Claude Code 提供[权限模式](https://code.claude.com/docs/en/permissions)以及 allow、ask、deny 规则。在这次运行中，Windows 沙箱影响了验证路径和计时。

访问标签不同，因此无法完全对齐两个设置。

- DeepSeek Harness 的权限预设包括 `read-only`、`workspace-write` 和 `danger-full-access`。
- Claude Code 把自动编辑、手动批准、规划和基于规则的命令访问分开。它还在编辑前对文件做快照，以便在没有 Git 的情况下回滚。

在终端和 VS Code 中当前的 Pro、Max 和 Team 会话里，[Auto mode](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) 是 Claude Code 内置的起始模式。一个分类器在后台审查操作。测试明确使用了 `acceptEdits`，所以它的权限行为反映的是测试配置，而不是当前默认值。

在比较批准次数时，这一区别很重要。

执行位置也不同。Harness 主要运行在托管其 Web UI 的机器或无头进程上。Claude Code 可以在本地、在 Anthropic 托管的云环境中，或在自托管基础设施上运行。Remote Control 增加了一个浏览器界面，而执行仍在本地。

## 实测 DeepSeek Harness 与 Claude Code

为了看这些运行时差异是否影响执行，我把同一个单行 TypeScript bug 交给了两个工具。如果你只想知道计时结果，这一节就是要读的。

### 测试设置：同一模型、同一仓库、同一提示词

我写了一个 TypeScript 习惯连续天数库，其中有一行错误。它通过四舍五入经过的毫秒数来计算日历天数。

- 23:50 完成一次，紧接着 00:10 完成一次，看起来像同一天。
- 08:00 完成一次，第二天 20:00 完成一次，看起来像漏了一天。

十个固定测试暴露出三个失败。

每个全新克隆都在计时运行前安装好依赖。两个智能体收到相同的指令，并使用 [Claude Sonnet 5](https://www.datacamp.com/blog/claude-sonnet-5)。仓库和提示词是固定的；工具、权限和沙箱行为仍各自属于对应产品。

权限配置并不对等。DeepSeek Harness 以 `workspace-write` 启动，但它的 Windows 沙箱无法启动。Web UI 请求批准，我三次授予了 `danger-full-access`。Claude Code 使用 `accept-edits`，并且只能通过 bash 运行测试命令。

这个窄任务只用到本地代码和测试。智能体需要找到并编辑一行错误，然后运行测试集。依赖在计时前已安装，尽管 Harness 选择再次运行 `npm install`。

### 测试结果：相同的补丁，不同的批准路径

Claude Code 报告 55.0 秒。它运行测试集，找到 bug，编辑一个源文件，然后重新运行测试。十项全部通过。

在这次 Windows 测试中，DeepSeek Harness 用了 125.4 秒。它找到了同一个未使用的 `daysBetween` 辅助函数，做了同样的编辑，并成功运行了原测试集。

两份 diff 逐字节相同：

```
-import { DAY_MS } from './dates.js';
+import { daysBetween } from './dates.js';
 
 function gapInDays(earlier: number, later: number): number {
-  return Math.round((later - earlier) / DAY_MS);
+  return daysBetween(earlier, later);
 }
```

批准路径和重复的 shell 工作是时间差距的大部分原因。

### 为什么 DeepSeek Harness 在 Windows 上更慢

DeepSeek Harness 的 `workspace-write` 沙箱在 Windows 上无法启动，所以 Web UI 三次请求更宽的权限模式。批准后，Harness 运行原测试集，编辑 `src/streak.ts`，再次运行测试集。十项测试全部通过。

这个结果说明不了 Harness 在 Linux 或 macOS 上的表现。因为两次运行使用相同的模型 ID，时间差距不可能来自模型家族的差异。不同的权限和工具路径仍然塑造了每次运行。

![Claude Code 与 DeepSeek Harness 的结果，显示相同的补丁和十项通过的测试](images/img-01-402fdb.avif)

两次运行都达到十项测试通过。图片由作者提供。

### 同模型测试隔离了什么

共享的模型 ID 并没有让请求变得相同。每个产品提供自己的系统提示词、工具描述、上下文和权限规则。其中任何一项都可能影响模型的下一次回复。

因此，这个设置比 DeepSeek 模型对 Claude 的对比更好地控制了模型家族，但它并没有隔离每一个变量。

我为每种配置也只跑了一次计时试验。在把计时或工具次数当作稳定的性能测量之前，需要以随机顺序重复运行。

## DeepSeek Harness 与 Claude Code：成本、基准与测试局限

一个 Windows 案例研究无法解决更广泛的性能或定价比较。它确实说明了为什么基准细节很重要。

### 基准的注意事项：DeepSeek 用的是 Minimal 模式

DeepSeek 公布的分数用的是 Minimal 模式，而不是这次对比中使用的 Standard 模式。使用另一个 harness 的独立测试报告了更低的结果。我没有复现那些测试。Minimal 模式的结果不能确立 Standard 模式的性能，也没有衡量 Claude Code。

### 成本：API 收费对 Claude 订阅

DeepSeek Harness 没有许可费，但模型和基础设施成本仍然适用。DeepSeek 的 API [采用高峰与非高峰定价](https://api-docs.deepseek.com/quick_start/pricing/)。Claude Code 包含在付费 Claude 套餐中。做预算前先看 [Anthropic 的定价页](https://claude.com/pricing)。

Harness 这次运行按 Anthropic API 标价约为 $0.11。Claude Code 在使用订阅凭据时显示 $0.349。因为这些数字来自不同的计费系统，它们不是直接的价格比较。

Claude 的个人套餐列出 Pro 每月 $20，Max 各档每月 $100 或 $200，而 DeepSeek Harness 没有对应的订阅；账单由模型提供商发出。本地模型免除 API 费用，但仍使用机器的算力资源。

团队还应在托管沙箱和自托管算力位于模型账单之外时把它们计入。这些成本不出现在 Harness 的许可里。

### 稳定性：开发者预览对生产级产品

测试期间 Harness 仍处于候选发布状态。团队应固定包版本，因为更新可能破坏 profile 或已保存的会话；Claude Code 已进入生产。

## DeepSeek Harness 与 Claude Code 的局限

两个系统都没有覆盖所有工作流。局限来自它们设计的不同部分。

### DeepSeek Harness 的局限

Harness 暴露了更多运行时部件，但也把更多设置和测试留给了用户：

- 项目仍处于开发者预览，更新可能破坏 profile 或已保存的会话
- 提供商凭据、模型 ID 和端点规则需要手动配置
- 在这个 Windows 案例研究中，它的 `workspace-write` 沙箱无法启动，需要三次 `danger-full-access` 批准
- 当前的 Python SDK 没有 Windows wheel

沙箱这个发现只适用于前面描述的 Windows 运行。我没有在 Linux 或 macOS 上重复测试。

[v0.1.0-rc.7 的发布说明](https://github.com/deepseek-ai/deepseek-harness/releases#release-dsh-v0.1.0-rc.7)提到持久 Bash 延迟的修复和 `node-pty` 升级，以支持更广泛的 PTY 兼容性。这使得这个观察既特定于版本，也特定于 Windows。

### Claude Code 的局限

Claude Code 处理更多运行时决定，但它的固定边界排除了一些实验：

- 它运行 Claude 模型，不为其他模型家族提供路径
- 它的内置会话循环没有作为可替换组件暴露出来
- Claude Code 需要付费访问或单独计费的 API 额度，两者都有用量限制
- 长会话可能压缩更早的上下文，所以持久规则应放在 `CLAUDE.md` 里

当任务需要另一个模型提供商或自定义循环时，这些局限最重要。

## DeepSeek Harness 与 Claude Code：你该选哪个？

先把模型名字放一边。你的任务是完成应用代码，还是改变执行工作的运行时？

如果运行时本身就是项目，选 DeepSeek Harness。它适合跨提供商测试、自定义循环或沙箱，以及依赖详细执行轨迹的工作。它的预发布状态也意味着你要为版本变化和配置测试负责。

如果你在现有代码库中工作，希望智能体以更少的运行时设置检查文件、编辑代码并运行项目检查，选 Claude Code。在这次 Windows 测试中，它运行原测试集时不需要 Harness 所需的三次完全访问批准。

如果这种分工反映了真实工作，就两个都用。团队可以用 Claude Code 做日常编程，用 Harness 做提示词、工具或智能体循环上的实验。

## 结语

两个工具都能检查仓库、编辑文件并运行命令。区分它们的是对运行时的所有权：Harness 把它的部件作为插件暴露出来，而 Claude Code 打包内置循环，让你围绕它扩展工作流。

如果必须基于这次测试选一个起点，我会从 Claude Code 开始做日常应用工作。当任务的理由是改变或检查运行时，我会从 Harness 开始。这是一个使用预发布 Harness 的 Windows 案例研究，不是永久的排名。

相近的对比，可以看我们关于 [Grok Build](https://www.datacamp.com/tutorial/grok-build-tutorial)、[Cursor](https://www.datacamp.com/blog/cursor-3)、[OpenCode](https://www.datacamp.com/blog/opencode-vs-claude-code)、[Codex](https://www.datacamp.com/blog/codex-vs-claude-code) 和其他 [Claude Code 替代品](https://www.datacamp.com/blog/claude-code-alternatives)的文章。

## DeepSeek Harness 与 Claude Code 常见问题

### DeepSeek Harness 能复用 Claude Code 的项目指令吗？

**能。Harness 会读取 `CLAUDE.md` 和 `AGENTS.md`，所以仓库指令可以沿用。Claude Code 的 Skills 仍然独立。**

### DeepSeek Harness 能把 Claude Code 或 Codex 作为子智能体运行吗？

**能。预发布构建包含 Claude Code 和 Codex 的可选子智能体提供商包。在依赖它们的配置前先固定 Harness 版本。**

### Claude Code 允许换用不同的模型吗？

不，它只运行 Claude。Harness 可以托管 Claude，但 Claude Code 不能托管 DeepSeek。

### 目前有哪些平台支持 DeepSeek Harness 的 Python SDK？

**当前的 wheel 支持 x64 或 arm64 的 Linux，以及近期的 arm64 macOS 版本。没有 Windows wheel，示例组合使用完整的文件系统访问。**

### Claude Code 有像 Harness 的 Python SDK 那样的平台限制吗？

不完全是。它没有原生 Windows 沙箱，所以在 Windows 上需要 WSL2 才能用 `/sandbox`，但 CLI 本身可以在 macOS、Linux 和 Windows 上运行。

### DeepSeek Harness 的 Code 模式能运行 Python 程序吗？

**用随附的后端不行。PTC（也叫 Code）模式能识别程序语言，但文档所述的代码运行时目前只提供 TypeScript 后端。**

### DeepSeek Harness 能运行本地模型吗？

**能。添加一个暴露 OpenAI 兼容端点的自定义提供商，例如本地 Ollama 或 vLLM 服务器，然后在 DeepSeek Harness 中注册模型 ID。**

