---
title: "Pi 编程智能体评测：极简、可改造的 AI 编程 CLI"
linkTitle: "Glukhov 评测"
date: 2026-08-17
originalTitle: "Pi Coding Agent Review: Minimal, Hackable AI Coding CLI"
sourceUrl: "https://www.glukhov.org/ai-devtools/pi/pi-coding-agent-review/"
author: "Rost Glukhov"
publisher: "glukhov.org（Rost Glukhov 个人网站）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 安全]
products: [pi]
updatedAt: "2026-08-29"
dateNote: "date 与 updatedAt 取页面 article:published_time、dateModified。"
---

{{< source-info >}}

**收录说明**：个人技术网站的评测文章，含作者自己的上手过程与评分。直接下载网页，用 extract.py 抽取；删去「Page content」目录提示。原文存为 original.md。已翻译。

**内容摘要**：Rost Glukhov 的 Pi 评测，对应 Pi v0.84.2（2026 年 8 月 14 日发布），并指出 Pi 于 2026 年 5 月迁到 Earendil Works，新安装应使用 `@earendil-works` 包名而非旧的 `@mariozechner`。文章讲了安装（`npm install -g --ignore-scripts @earendil-works/pi-coding-agent`）、默认四个工具 `read`/`write`/`edit`/`bash`、扩展、skills 与 Pi 包、树状会话（`/tree`、`/fork`、`/clone`，JSONL 存储）。作者给出分项评分（架构 9/10、扩展性 10/10、安全默认 5/10、团队治理 6/10 等）和总评 8.4/10，并说明总评是主观结论，不是分项均值。主要负面是没有内置沙箱，文中列出 Gondolin、Docker、NVIDIA OpenShell 三种隔离方式，并说明 `PI_OFFLINE=1` 可关闭启动时的网络操作。

**保留理由**：已收资料中第三方的上手评测，带有评分表、对 Claude Code 和 OpenCode 的对照表，以及对安全模型（项目信任不是沙箱）和 Pi 包名迁移的外部观察，可与官方自述互相印证。

---

一个小巧、期待由你来塑造的编程智能体。

Pi Coding Agent 是一个极简的开源终端编程 harness，出厂只带四个默认工具，大部分行为留给扩展、skills 和你自己的工作流。

多数 AI 编程智能体正在变成更大的产品。它们加入规划模式、子智能体、权限层、IDE 集成、后台 worker，以及围绕模型越来越复杂的编排。Pi 几乎走了相反的路：默认智能体从四个基础工具起步——`read`、`write`、`edit` 和 `bash`——而大部分有意思的行为被有意留给扩展、skills、包和你自己的工作流。

![Pi 编程智能体：一个极简、可改造的终端 harness](images/img-01-1d6cca.jpg)

本评测对应 Pi v0.84.2（2026 年 8 月 14 日发布）。Mario Zechner 创建了这个项目；它在 2026 年 5 月迁到 Earendil Works，因此现在的包使用 `@earendil-works` 作用域，而不是更早的 `@mariozechner` 名称。Pi 变化很快，在团队里统一配置和扩展 API 之前，值得先核对版本。

需要留意的一点同样重要：Pi 给你的控制权比许多编程智能体多得多，相应地责任也更多。它不提供内置的安全沙箱，也没有开发者在使用 Claude Code 或类似工具之后可能期待的那种权限系统。下面我会讲快速上手、架构、模型支持、扩展、会话模型、安全影响，以及我认为 Pi 在现代 AI 编程工具中的位置。

## Pi Coding Agent 是什么？
最好把 Pi 理解为智能体 harness，而不是一个成品化、有明确主张的编程环境。这个区分很重要：编程模型负责回答提示，而智能体 harness 决定模型看到什么上下文、能调用哪些工具、工具结果如何返回、会话如何持久化，以及轮次之间发生什么。Pi 几乎让所有这些层都可访问，这也是它位于 [AI 开发者工具](https://www.glukhov.org/ai-devtools/ "Explore the modern AI developer tools ecosystem: AI coding assistants, GitHub Copilot, Claude Code, OpenCode, DevOps automation, GitOps, VS Code workflows, GitHub Actions, and programming language trends.") 领域「自己搭工具包」那一端、而不在开箱即用的编程产品之列的原因。

| 方面 | 我的评分 | 理由 |
| --- | --- | --- |
| 架构 | 9/10 | 核心小，扩展点异常清晰 |
| 模型灵活性 | 9/10 | 提供商支持广，模型切换容易 |
| 可扩展性 | 10/10 | TypeScript 扩展可以改动工具、事件、上下文和 UI |
| 会话处理 | 9/10 | 树状会话让试验异常自然 |
| 初始可用性 | 8/10 | 容易开始，但进阶使用要求技术自信 |
| 安全默认值 | 5/10 | 没有内置沙箱，也没有全面的权限边界 |
| 团队治理 | 6/10 | 可以自行搭建，但很多东西是有意不内置的 |

使用 Pi 最强的理由并不是它的功能比竞争产品多——并不是。理由是 Pi 暴露了更多智能体本身。这使它特别吸引资深开发者、平台工程师、AI 工具团队，以及那些已经到达这样一个阶段的人：其编程智能体的限制来自 harness，而不是底层模型。Pi 对另一类人则不那么有说服力：他们想安装一个智能体、批准几个安全的默认值，然后就再也不去想它的架构。只有当你重视极简主义带来的控制力时，它的极简才是有产出的。

### Pi 实际给了你什么
默认面向模型的工具集有意保持很小：

```
read
write
edit
bash
```

此外还有 `grep`、`find` 和 `ls` 等只读工具，最近的 Pi 版本允许配置初始的内置工具选择。

默认配置看起来稀疏，而这正是重点。每多一个工具，模型要做的决策就多一个，系统提示会扩张，也多了另一个可能需要调试的行为面。Pi 改为从一个能力足够的原语集合起步，等你工作流确实需要时再加入专门工具。

这套理念延伸得比工具更远。Pi 有意不把内置子智能体或强制性的规划模式做成产品核心；这些行为可以通过扩展或安装包来实现。这让 Pi 开箱时没那么方便，但让开发者对这些机制的实现方式有更多控制。如果你习惯 Claude Code 的内置子智能体，[Claude Code 子智能体指南](https://www.glukhov.org/ai-devtools/claude-code/claude-code-subagents/ "How Claude Code subagents work: isolated context, model routing, .claude/agents setup, the Explore-Plan-Execute workflow, and mistakes to avoid.") 可以作为你需要重新实现哪些能力的参考。我觉得这种做法略让人耳目一新：Pi 不假装运行 AI 编程智能体只有一种正确方式。

## 如何安装 Pi Coding Agent 并开始会话
从 `@earendil-works` 作用域安装当前的包。较早的教程可能仍显示 2026 年 5 月迁移之前的 `@mariozechner` 包；这些名称对全新安装来说已经过时。

这个名字还与 `oh-my-pi` 冲突，后者是 Oh My Opencode harness 的社区分支。那个项目与本编程智能体无关；如果你找错了 Pi，[Oh My Opencode 评测](https://www.glukhov.org/ai-devtools/opencode/oh-my-opencode-experience/ "Real hands-on Oh My Opencode experience plus community benchmarks. Learn when Ultrawork beats vanilla OpenCode, when it doesn't, and how to avoid the billing surprises that caught users off guard.") 解释了这个分支。

### 安装与认证
1. 用 npm 全局安装 Pi：

   ```
   npm install -g --ignore-scripts @earendil-works/pi-coding-agent
   ```

   `--ignore-scripts` 在安装期间禁用依赖的生命周期脚本。普通的 npm 安装中 Pi 不需要这些脚本，跳过它们可以降低一种常见的供应链风险。
2. 验证安装：

   ```
   pi --version
   ```
3. 进入一个项目并启动：

   ```
   cd /path/to/project
   pi
   ```

Pi 需要能运行 bash 的环境。在 Windows 上，请使用 WSL 或 Git Bash，而不是 `cmd.exe`。

Pi 既支持交互式的订阅认证，也支持基于 API key 的提供商。在 Pi 内部，最简单的途径是：

```
/login
```

认证之后，用下面的命令选择模型：

```
/model
```

你也可以通过环境变量提供提供商凭据。例如：

```
export ANTHROPIC_API_KEY="your-api-key"
pi
```

Pi 目前支持一大批模型提供商，包括 OpenAI、Anthropic、Google、Azure OpenAI、Amazon Bedrock、NVIDIA NIM、DeepSeek、Mistral、Groq、Cerebras、Cloudflare、xAI、OpenRouter 等若干家。同时也支持用于本地模型的 `llama.cpp` router：[llama.cpp 快速上手](https://www.glukhov.org/llm-hosting/llama-cpp/ "Install llama.cpp, run GGUF models with llama-cli, and serve OpenAI-compatible APIs using llama-server. Key flags, examples, and tuning tips with a short commands cheatsheet.") 介绍了如何用兼容 OpenAI 的 API 提供 GGUF 模型，[LLM 托管指南](https://www.glukhov.org/llm-hosting/ "Complete guide to LLM hosting in 2026. Compare Ollama, llama.cpp, vLLM, TGI, Docker Model Runner, LocalAI and cloud providers. Learn cost, performance, and infrastructure trade-offs.") 梳理了周边的本地、自托管和云端运行时，方便你把这条路线与 Ollama、vLLM 或托管提供商作比较。使用受支持 API 的自定义提供商可以通过 `~/.pi/agent/models.json` 加入，自定义 API 或 OAuth 流程则可以用扩展接上。

这种多提供商设计是 Pi 的实用优势之一。模型和编程 harness 是两个独立的变量：用 Pi，你可以在基本保持同一套工具和会话环境的情况下更换模型，这让模型之间的比较比拿完全不同的编程产品作对比有意义得多。

### 从一次受控的首个会话开始
我不会把第一次 Pi 提示设成「重构我的应用」。先从让它检查而不是修改开始：

```
pi --tools read,grep,find,ls -p "Inspect this repository. Explain its architecture, identify the main entry points, and list the commands you would run before making a change. Do not modify files."
```

我在一个已有仓库上运行那条只读提示时，有用的结果并不是一篇聪明的架构文章，而是模型是否说出了真实的入口点，以及我在申请写权限之前实际会运行的命令。这样你能看到所选模型如何在你的目录树中导航，而不会立刻通过常规工具集给它一条写入路径。

对于交互式工作，我还会先创建一个一次性的 Git 分支：

```
git switch -c ai/pi-evaluation
pi
```

Pi 可以修改工作目录中的文件，也可以通过 `bash` 执行 shell 命令，所以在评估它时，Git 仍然是最简单的实用回滚层之一。如果你想要一个不会持久化的测试会话，`pi --no-session` 以临时模式运行。

项目指令放在 `AGENTS.md` 里。一个有用的起始文件可能长这样：

```
# Project Instructions

- Read the existing implementation before modifying files.
- Keep changes narrowly scoped to the requested task.
- Run `npm test` after code changes.
- Run `npm run lint` before declaring the task complete.
- Do not modify database migrations unless explicitly requested.
- Do not access production infrastructure.
- Explain any destructive command before running it.
```

Pi 在遍历项目目录时也认得 `CLAUDE.md`，而 `AGENTS.override.md` 可以为某个目录覆盖常规的项目指令。

然后给它一个具体的任务：

```
Read the authentication module and its tests.

Find one maintainability problem that can be fixed without changing public behaviour. Explain the proposed change first, then implement it and run the relevant tests.
```

这比让它生成一个新的玩具应用是更好的智能体评估。已有代码迫使智能体去发现约束、保持行为、选择相关文件并验证自己的工作。

## 为什么 Pi Coding Agent 是可编辑的 harness
Pi 最重要的架构理念是：编程智能体本身应当保持可编辑。扩展系统使用 TypeScript 模块，可以注册工具、订阅生命周期事件、拦截工具调用、注入或转换上下文、添加命令，并修改终端界面。项目本地扩展还可以用 `/reload` 重新加载，这让对 harness 的试验变得异常即时。

简化之后，Pi 长这样：

flowchart TD
U[Developer] --> P[Pi Agent Harness]
P --> M[Selected LLM Provider]
M --> P
P --> R[read]
P --> W[write]
P --> E[edit]
P --> B[bash]
X[TypeScript Extensions] --> P
S[Skills] --> P
C[Project Context] --> P
PKG[Pi Packages] --> P
R --> FS[Project Workspace]
W --> FS
E --> FS
B --> OS[Shell and Toolchain]

这张图简单，是因为 Pi 在努力让控制平面保持简单。这给了你一个不寻常的选项：当智能体缺少某项能力时，你不一定非要等 Pi 的维护者加上它——你可以自己加入这个行为。扩展可以创建新的可由模型调用的工具、检查拟议的 `bash` 调用并拦截符合你自己策略的命令、在某一轮之前插入动态项目信息、改变压缩行为，或者在终端界面里暴露一个自定义命令。这比修改系统提示的扩展面深得多。

MCP 集成没有被当作 Pi 极简核心中强制的内置部分。它可以通过同一套可扩展性模型加入，这与更宏观的设计一致：专门的集成位于小型默认 harness 之上，而不是永久地把它撑大。

同一套 harness 也可以在交互式终端之外复用。Pi 附带一个 SDK，用于把智能体会话嵌入 Node.js 应用；还有一种 RPC 模式（`pi --mode rpc`），通过 stdin/stdout 传输 JSON，供非 Node 宿主、IDE 和自定义 UI 使用。

### 四工具的理念比看上去更严肃
我最初把编程智能体的工具分成两组。第一组是原语：读文件、改文件、执行命令。第二组是便利设施：仓库搜索、测试运行器、issue 跟踪器、浏览器工具、部署工具、数据库助手、代码智能和专门的规划器。Pi 让原语层保持小，并让便利层保持可选。

这有一种架构上的优势。做 Kubernetes 基础设施的团队可以搭出一个与维护 TypeScript monorepo 的团队非常不同的 Pi，而两个团队都不必在同一个默认智能体里背上对方的工具。正是在这里，Pi 不再像精简版的 Claude Code 替代品，而开始像一个用来构建你自己的编程智能体的框架。

代价是维护。一旦你依赖自定义扩展，它们的行为就成了你开发者平台的一部分：你需要审查它们、给它们定版本，并随 Pi 的演进而偶尔更新。这就是隐藏的 Pi 税——你获得了智能体的所有权，而所有权带来维护。

### Skills 和包让定制保持模块化
并非每个自定义行为都需要变成扩展。Pi 支持 skills，把指令、脚本和参考资料围绕某项能力打包。skills 使用渐进披露：Pi 可以把可用的 skill 告知模型，但只在需要该能力时才加载完整指令。这对部署审查、数据库迁移、发布准备或特定框架的代码审查等工作流很有用；智能体不用把成页的指令永久注入每次对话，而是可以按需加载专门的指引。如果你已经构建过 Claude Skills，这套机制会似曾相识——SKILL.md 的目录布局与触发调优见 [面向开发者的 Claude Skills 与 SKILL.md](https://www.glukhov.org/ai-devtools/claude-code/claude-skills-for-developers/ "Build reliable Claude Skills with SKILL.md: IDE compatibility across VS Code, JetBrains, and Cursor, folder layout, trigger tuning, agent-safe scripts, and testing.")。

Pi Packages 更进一步，把扩展、skills、提示模板和主题打包在一起。包可以从 npm 或 Git 仓库安装，也可以固定到特定版本：

```
pi install npm:@foo/pi-tools@1.2.3
pi list
```

包模型很强大，但要把包更多地当作可执行的开发者工具，而不是无害的提示合集。Pi 扩展能以 Pi 进程的权限执行代码，skill 也可以指示模型执行代码，所以安装一个未知的包，应该和安装一个未知的开发依赖抱有基本相同的怀疑。

## Pi Coding Agent 中的会话树
许多编程助手把一次对话当作大体线性的记录。Pi 把会话存成树，这意味着你可以回到更早的某个点，尝试另一种做法，并在会话里保留两条路径，而不是毁掉一段历史或堆出一堆互不相关的聊天。

主要命令都很直接：

```
/resume
/tree
/fork
/clone
/compact
```

`/tree` 让你在当前会话树中导航。`/fork` 从更早的用户消息创建一个新会话，而 `/clone` 把当前活动分支复制成一个独立会话。在命令行上，`pi -c` 继续最近的会话，`pi -r` 浏览过去的会话。

我第一次在调试而不是全新项目提示中使用 Pi 时，这个区别变得很明显。我让它沿着一个缓存层假设去追一个失败的集成测试，然后从选定那个理论的消息处分叉，在事务隔离上开了第二条分支。失败的调查留在那里供对照，既没有污染新路径，也不必重开一个聊天。这是对调试实际工作方式的一种有用呈现：常常同时存在多种看似合理的解释。

Pi 把会话持久化为 JSONL，并能在对话接近模型限制时自动压缩较早的上下文；在分支之间移动时也可以对分支做摘要。我会把这点排在若干更显眼的编程智能体功能之上：良好的上下文管理通常比界面上多一个按钮更重要。

### 上下文工程是一等能力
Pi 还让定制到达模型的内容成为可能。扩展可以在轮次之前注入信息、改动历史并参与压缩。默认的压缩系统会概括较早的材料，同时保留最近的对话，但这套机制可以被替换或定制。

对进阶团队来说，这打开了一些有意思的可能。大型 monorepo 可以只针对智能体当前触碰的文件注入归属信息。后端项目可以在数据库文件进入上下文时呈现 schema 元数据。长期运行的迁移智能体可以在对话之外维护结构化状态，而不是反复让模型重新发现它。这就是我认为 Pi 真正的长期优势：编程智能体的质量越来越受上下文工程、工具设计和编排的约束，而不是原始模型智能，而 Pi 让开发者异常直接地访问这些层。

## Pi Coding Agent 的安全：没有内置沙箱
这篇评测中最重要的负面点很简单：Pi 不提供内置的安全沙箱。默认情况下，Pi 以启动它的用户和进程的权限运行。它的工具可以在该操作系统上下文中读取和修改可访问的文件，并执行 shell 命令。

Pi 确实有项目信任，但项目信任不是沙箱。项目信任控制是否加载项目本地的 Pi 设置、扩展、skills、提示和类似资源。一旦你在某个项目中工作，它并不围绕模型指挥的工具调用建立文件系统、网络、进程或凭据边界。我其实很欣赏 Pi 文档明确说明了这一区别：一个弱化的伪沙箱可能比没有沙箱更危险，因为用户可能信任一个并不真正存在的边界。Pi 反而期望有意义的隔离来自容器、虚拟机、micro-VM 或其他受策略控制的运行时。

对于一次性的个人项目，你可能会认为 Git 和常规操作系统权限就够了。对于不受信任的仓库、无人值守的智能体、存有生产凭据的工作站，或处理外部提供内容的智能体，我会使用更强的隔离。Pi 文档描述了三种模式：

| 模式 | 隔离了什么 | 凭据在哪里 | 何时使用 |
| --- | --- | --- | --- |
| [Gondolin](https://github.com/earendil-works/gondolin) 扩展 | 本地 Linux micro-VM 中的内置工具和 `!` 命令；`pi` 进程留在宿主机上 | 提供商认证可以留在宿主机上 | 当你希望 TUI 和密钥留在宿主机时的本地隔离 |
| 纯 Docker | 整个 `pi` 进程 | 除非你做代理，否则 API key 会进入容器 | 对整只智能体做简单的本地隔离 |
| [NVIDIA OpenShell](https://docs.nvidia.com/openshell/about/overview) | 整个 `pi` 进程处于受策略控制的沙箱内 | 网关可以把原始模型密钥留在沙箱之外 | 对文件系统、网络和凭据施以本地或远程策略 |

重要的边界不只是源目录。一个能运行 shell 命令的智能体可能接触 SSH 配置、云凭据、包注册表、本地服务、浏览器状态，以及该进程可及的任何其他东西。因此生产级配置需要把文件系统挂载、环境变量、网络访问和凭据放在一起考虑。我偏好的评估模式是：

flowchart TD
H[Host] --> T[Terminal and Git]
H --> SB[Sandbox]
SB --> P[Pi]
SB --> RC[Repository copy]
SB --> BT[Build tools]
SB --> MC[Minimum provider credentials]

把真实仓库以读写方式挂载进容器，仍然允许智能体修改那个仓库；容器只有在挂载、凭据、能力和网络访问确实受到约束时才帮得上忙。Gondolin 有一个相关的注意事项：自定义扩展工具仍然在宿主机上运行，除非它们也委托进 VM。

还有一个值得记住的安全面：扩展和包。第三方扩展是在智能体环境内部运行的代码。安装前审查它，固定重要的依赖，不要把公共包画廊当作隐式的安全审查。

在一台你在意的机器上运行 Pi 之前，做两项实用检查：

```
# Confirm the version you actually have
pi --version

# Disable startup network operations (update checks and install telemetry)
export PI_OFFLINE=1
pi
```

`PI_OFFLINE=1` 关闭所有启动时的网络操作，包括更新检查、包更新检查和安装/更新遥测。如果你想分得更细，`PI_SKIP_VERSION_CHECK=1` 只关掉版本检查，`PI_TELEMETRY=0` 关闭安装/更新遥测但保留更新检查。

这套安全模型是我在把 Pi 作为未受管理的默认工具交给大型工程组织之前会犹豫的主要原因。Pi 提供了搭建强健环境所需的部件，但它有意把其中很大一部分留给你。

## Pi Coding Agent 对比 Claude Code 和 OpenCode
按理念而不是按功能数量来比较，Pi 才最说得通。在终端智能体中，[OpenHands](https://www.glukhov.org/ai-devtools/openhands/ "OpenHands QuickStart for developers. Install the CLI, configure your LLM API key, learn core command-line flags and safety modes, and run practical examples in interactive and headless workflows.") 是更近的兄弟：它也跑在 CLI 上，但它自带沙箱和更大的内置工作流，而不是让你自己去组装。[Claude Code](https://www.glukhov.org/ai-devtools/claude-code/ "A practical Claude Code guide: install, quickstart commands, settings.json, permissions, pricing, and running fully local backends via Ollama or llama.cpp.") 有越来越精细的内置权限、hooks 和子智能体。[OpenCode](https://www.glukhov.org/ai-devtools/opencode/ "A practical OpenCode quickstart for developers: install and verify, connect models/providers, run CLI workflows, use the server + JS SDK, and keep a short cheatsheet.") 暴露可配置的 allow、ask 和 deny 规则，以及内置的 agent 或 subagent 概念；它的 [CLI 实践指南](https://www.glukhov.org/ai-devtools/opencode/opencode-cli-in-practice/ "A practical guide to OpenCode from the command line: opencode run, scripting, CI automation, agents, permissions, local models, and real failure modes.") 从命令行更深入地讲了正是这些权限和智能体边界。Pi 从栈的更低位起步。

| 能力 | Pi | Claude Code | OpenCode |
| --- | --- | --- | --- |
| 核心思路 | 极简的可扩展 harness | 有明确主张的编程智能体产品 | 可配置的编程智能体 |
| 默认编程工具 | 小的原语集合 | 更大的集成工具面 | 集成工具面 |
| 权限系统 | 不是核心安全边界 | 内置的权限模式与规则 | 内置的 allow、ask、deny 规则 |
| 内置子智能体 | 没有，通过定制加入 | 带工具白名单的隔离子智能体 | 内置的主智能体和子智能体 |
| 自定义生命周期行为 | TypeScript 扩展与事件 | hooks、插件和 `settings.json` | agent 与工具配置 |
| 会话分支 | 带 `/fork` 和 `/clone` 的树状会话 | 线性会话加子智能体工作流 | 会话连续性加内置智能体 |
| 最适合 | 构建自己智能体工作流的开发者 | 想要更强内置能力的开发者 | 想要可配置智能体与集成策略的开发者 |

这就是为什么把 Pi 叫作「Claude Code 克隆」会错过有意思的部分。如果你对 Claude Code 的工作流满意，Pi 并不会自动改进它：Claude Code 给你更多的安全和智能体编排行为，而不用你自己拼这些部件。当你想改变产品底下的那些假设时，Pi 才有意思。也许你想在 Anthropic、OpenAI 和本地模型上使用同一套 harness。也许你的组织有自己的沙箱。也许你需要一个在每一轮之前注入内部架构元数据的工具。也许你希望压缩产出结构化的工程状态，而不是通用的对话摘要。那就是 Pi 的地盘。

OpenCode 可以说在理念上更接近，因为它也提供大量配置。即便在那里，Pi 仍更像一套构建 harness 本身的工具包，而 OpenCode 暴露更多现成的 agent 和 permission 概念。

这里没有普适的赢家。对许多开发者来说，Claude Code 有主张的默认值是优势。对另一些人来说，OpenCode 可能提供更好的中间地带。当「我希望我的编程智能体以不同方式工作」比「我希望我的编程智能体再多一个功能」更重要时，Pi 就是我会去考察的选项。

## 你应该用 Pi Coding Agent 吗？
Pi Coding Agent 是技术上更有意思的编程智能体之一，因为它拒绝把 harness 藏起来。默认实现有意保持小，但扩展 API、skills、包、提供商层、SDK、RPC 模式和会话树，让它实际的有效面远大于四个默认工具所暗示的。

我最强烈推荐 Pi 给那些喜欢构建自己工具的资深开发者。它对 AI 平台工作、实验性的编程智能体研究、专门的工程工作流，以及已经有安全执行基础设施的团队特别有吸引力。它也对那些想在不每次更换整个编程环境的情况下比较模型的开发者有用。对初学者，以及期望安装后立刻得到企业式策略控制的组织，我会更谨慎。

缺失的沙箱改变了 Pi 的部署方式，尤其是当允许智能体无人值守运行，或它可能遇到不受信任的指令时。把 Pi 当作一个强大的本地开发者进程，而不是安全边界：对于不受信任的仓库、无人值守的运行，或含有宝贵凭据的环境，使用操作系统、容器、VM 或基于策略的沙箱，并且只暴露任务所需的资源。

我的总体评分是 **8.4/10**。这是编辑判断，而不是上表的平均值，对合适的用户来说它很容易更高。Pi 最大的弱点和最大的强项是同一件事：它不替你把智能体做完。

你应该从 Claude Code 切换过来吗？不会自动切换。当 Claude Code 的内置权限、子智能体、hooks 和工作流契合你现有的工作方式时，就用 Claude Code。当你想更广泛地掌控 harness、提供商选择、上下文构建和工具架构时，再评估 Pi。对进阶开发者，我甚至不会假设这个选择必须是排他的：Claude Code 可以继续做精致的日常主力，而 Pi 成为可编程的智能体实验室。经过足够的定制之后，那个实验室可能会变成你真正更喜欢的工具。

### 许可与成本
Pi 本身是开源的，以 MIT 许可证发布。这并不让模型推理免费：你的实际成本取决于模型提供商、API 用量、受支持的订阅认证、本地算力，以及你选择运行的任何沙箱基础设施。

## 参考资料
- Pi Coding Agent 仓库：<https://github.com/earendil-works/pi>
- Pi 网站与安装器：<https://pi.dev>
- npm 包：<https://www.npmjs.com/package/@earendil-works/pi-coding-agent>
- Gondolin micro-VM：<https://github.com/earendil-works/gondolin>
- NVIDIA OpenShell：<https://docs.nvidia.com/openshell/about/overview>
- 许可证：MIT
