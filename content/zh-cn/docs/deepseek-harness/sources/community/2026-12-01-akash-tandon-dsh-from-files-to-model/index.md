---
title: "DeepSeek Harness：从你的文件到模型"
linkTitle: "Akash 的 dsh 图解"
date: 2026-12-01
originalTitle: "DeepSeek Harness: From Your Files to the Model"
sourceUrl: "https://www.akashtandon.in/interactive-explainers/deepseek-harness/"
author: "Akash Tandon"
publisher: "Akash Tandon（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程, 安全, 模型]
products: [deepseek-harness]
dateNote: "页面只标 December 2026，未标具体日期，按规则取当月 01 日；Hacker News 于 2026-12-03 收录该链接（item 50741946）。"
---

{{< source-info >}}

**收录说明**：个人网站 Akash Tandon 的交互式长文。作者把 dsh 0.2.2-rc.5 的所有 provider 地址指向本机假模型服务器，记录真实请求字节数，并结合源码分析读取哪些文件、会话日志与请求增长、工具与权限、插件与 profile、不同模型托管方式下的数据流向，以及与 Codex、Claude Code 的对比。直接下载网页，用 extract.py 抽取；把页面中的 code-block 元素还原为围栏代码块，删去页首栏目标签；原文存为 original.md。页面的六个交互图由脚本渲染，静态存档只保留图题、说明与图注。已翻译。

**内容摘要**：文章以交互式解释器形式追踪代码在 DSH 0.2.2-rc.5 中的流向，使用虚构 API 密钥和本地假模型服务器记录请求字节数。作者说明 DSH 不维护索引或向量检索，由模型通过 `grep`、`glob`、`read` 逐步请求文件，并自动加载 `AGENTS.md` 等指令文件，项目与个人指令各有 64 KiB 预算。`read` 默认最多返回 2,000 行或 51,200 字节，`grep` 显示 250 条匹配、`glob` 显示 100 个路径。在 DeepSeek 路由上，适配器默认随请求发送 `dsh_session_log` 和 `dsh_plugin_packages`（测试回合 171 KB 中日志副本占 70 KB），换成 pi-ai 路由后两者都不发送；使用 `DEEPSEEK_BASE_URL` 指向其他主机时仍会发送日志副本。文章的结论是循环、文件、shell 和会话历史都在本机运行，唯一必须远程的是模型端点，且 DSH 不提供托管运行器。

**保留理由**：提供了按适配器逐一核查请求内容的一手抓包与源码级数据流说明，量化了不同路由下离开本机的数据差异，是已收资料缺少的隐私与部署分析。

---

DeepSeek Harness：从你的文件到模型

DeepSeek Harness（`dsh`）是一个开源智能体 harness，用一条 `npx` 命令即可启动。本文追踪你的代码流经它的过程：谁决定打开哪些文件、每次请求有什么离开你的机器，以及当模型运行在 Fireworks、Baseten 或 Modal 而不是 DeepSeek 上时，这些会发生什么变化。

2026 年 12 月 · 阅读约 24 分钟 · 6 张图

模型接收文本并生成文本。它在请求之间不记得任何东西，也不能触碰你的文件。**harness** 是围绕它、提供其余部分的程序。它为每次请求构建上下文，保存会话历史，选择提供哪些工具，在你设定的权限范围内运行模型发起的调用，并重复这一过程直到任务完成。harness 决定模型能看到什么、能做什么。模型决定下一步做什么。

Claude Code 和 Codex 是 harness。[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 也是，DeepSeek 以 MIT 许可证将其作为开发者预览发布。本文通过三个问题来考察它，当你让 harness 处理自己的代码时就会遇到这些问题。

## 三个问题

这些问题来自 harness 所处的位置：你的代码和模型之间。它会打开哪些文件？这些文件的内容流向哪里？其中有多少在你的机器上运行？接下来的两节介绍 `dsh` 的各个部分并跟踪一次完整运行，再往后的三节各回答一个问题。图 1 展示了这些章节将要深入考察的整个系统。

每张图都用三种颜色标记位置：
你的机器、
模型主机（实际运行推理的一方），以及
厂商云（harness 提供方的其他服务，例如搜索或登录）。

图 1 - 整个系统

选择一个问题，查看它涉及的系统部分。

下面是同样三个问题及其简短答案。

1. dsh 如何决定读取哪些文件？

它不做决定。模型逐个工具调用地提出要求。`dsh` 不维护索引，也不使用嵌入（embedding）。它会自行加载 `AGENTS.md` 等指令文件。其他项目文件由模型调用的工具打开，通常是 `grep`、`glob` 和 `read`。

[完整答案：它如何决定读取什么](#reading)

2. 如果模型位于 Fireworks、Baseten 或 Modal 上，数据如何流动？

直接从你的机器流向该主机。DeepSeek 不在那条路径上，但如果你有 DeepSeek 密钥或已登录，模型的一次 Web 搜索会发往 DeepSeek。请求也会变小，因为 `dsh` 中与 DeepSeek API 通信的部分默认会附加一份你的会话日志副本，而面向其他提供方的部分不会。登录 DeepSeek 账户或提交反馈也会联系 DeepSeek。

[完整答案：更换模型主机](#hosts)

3. 什么在本机运行，什么需要云端客户端？

循环、文件访问、shell 和会话历史都在你的机器上运行。唯一必需的远程部分是一个模型端点，而它也可以是你自己的服务器。Codex 和 Claude Code 也以同样的方式构建，然后增加了 `dsh` 并未提供的托管运行。

[完整答案：本地、主机还是云端](#placement)

由于源代码是开放的，这些答案可以核查。在本文中，`dsh` 0.2.2-rc.5（npm 上的 `latest` 发布版）在一个小型测试项目中运行，使用虚构的 API 密钥，所有提供方的地址都指向 localhost 上的一个假模型服务器。下面的字节数是该服务器收到的请求大小。没有联系任何提供方，因此它们只显示 `dsh` 发送了什么，与提供方如何响应无关。其他说法来自源代码或厂商文档，正文或参考文献中给出了链接。

## 你机器上的组成部分

运行 `npx @deepseek-ai/dsh web` 会启动一个 Node 进程，在 `127.0.0.1:3080` 提供一个网页。浏览器标签页是客户端，Node 进程是服务器，但两者都在你的机器上。这种拆分不涉及任何云端。同一个进程也可以在没有页面的情况下运行，作为一次性命令（`headless`）或在 TypeScript 或 Python SDK 之后运行。图 2 展开这个进程。

图 2 - dsh 内部

数字是一个步骤中的事件顺序。选择一个数字查看它在图中的部分。

### 会话日志、步骤与回合

**步骤（step）** 是一次模型请求加上它调用的工具。**回合（turn）** 是回答你的一条消息所经过的一连串步骤。发生的一切都会追加到**会话日志**中，发送给模型的历史记录由该日志计算得出。项目在这方面遵循一条严格的规则：

> 模型可见即记录在案。每次模型请求都必须可以从日志重建。
> DeepSeek Harness，docs/architecture.md

这条规则正是恢复、分叉和回放能够工作的原因。它还意味着日志保存了模型看到的一切，包括文件内容和命令输出，这在考察日志流向哪里时很重要。

### 工具与权限

模型不能自己打开文件或运行命令。它只能回复。因此每一步中的请求都携带一组**工具（tools）**，即 `dsh` 可以替它执行的动作，例如 `read`、`grep`、`write` 和 `bash`。要使用工具，模型会回复工具的名称及其输入。这样的回复就是一次**工具调用（tool call）**：

```
{
  "name": "read",
  "input": { "file_path": "src/pricing/discount.js" }
}
```

`dsh` 运行该工具，并把结果放入下一次请求。这些是图 2 中的第 3 和第 4 阶段。由于每个动作都经过 `dsh`，它可以拒绝某个动作。

有两个设置决定它拒绝什么。**沙箱模式（sandbox mode）** 限制工具可以更改哪些文件：无（`read-only`）、项目与临时文件夹中的文件（`workspace-write`），或任何文件（`danger-full-access`）。**审批策略（approval policy）** 覆盖需要超出沙箱模式所允许范围的调用。使用 `ask` 时，你可以批准或拒绝；使用 `never` 时，无需询问你就会被拒绝。新会话以 `workspace-write` 和 `ask` 开始。

### 插件如何工作

图 2 中 `dsh` 内部的四个方框各是一个**插件（plugin）**。[架构文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/architecture.md)说产品的每个部分都是一个插件。插件是一个包含设置函数的代码包，设置函数通常叫 `apply`。（一些核心插件，例如 `tools`，改用类构造函数。）当 `dsh` 加载插件时，它会运行该函数并传入一个对象 `ctx`，该对象把插件与其他插件连接起来。通过 `ctx`，插件可以做三件事：

- **提供其他插件使用的东西。** `tools` 插件提供工具列表，其他插件通过 `ctx.tools` 访问它。
- **添加到其他插件提供的东西上。** `tool-fs` 插件通过调用 `ctx.tools.register` 添加 `read`、`write` 和 `edit` 等文件工具。
- **响应事件。** `dsh` 工作时会宣告诸如「一个步骤即将开始」或「一个工具已返回」之类的事件。使用 `ctx.on`，插件可以注册一个函数，在每次此类事件发生时运行。

事件是某些事情无需模型要求就能发生的方式。工具运行是因为模型调用了它。为事件注册的函数运行是因为 `dsh` 到达了那个时点。`agent-instructions` 插件就是这样工作的。它主要通过两个事件加载保存智能体指令的 `AGENTS.md` 文件：

```
// simplified from agent-instructions
export function apply(ctx, config) {

  // before each step
  ctx.on('agent/pre-step', (step, next) => {
    // read AGENTS.md files not sent yet
// add them to this step as a message
  })

  // after each tool call
  ctx.on('tools/result', (call, result) => {
    // after a read, write, or edit, note the
// file. When the step ends, check its
// folder for AGENTS.md
  })
}
```

按顺序，发生的是：

1. **插件加载。** `apply` 注册这两个函数。此时还没有读取任何指令文件。
2. **你提出一个问题。** 在第一个步骤之前，智能体循环宣告 `agent/pre-step` 并等待。第一个函数从磁盘读取 `AGENTS.md` 文件，并交回一条包含其内容的消息。循环将该消息写入会话日志，因此它成为第一次请求的一部分。
3. **模型调用 `read`。** 当工具返回时，`tools/result` 被宣告，第二个函数记下读取了哪个文件。当步骤结束时，插件检查该文件所在的文件夹。如果有模型尚未见过的 `AGENTS.md`，它会被排入下一个步骤。

循环不知道哪些插件在监听，因此可以移除一个插件而不影响其余部分。在一次关闭 `agent-instructions` 的试运行中，没有发送任何 `AGENTS.md`，请求中其他内容也没有变化。本文中出现的其他插件以相同方式连接：

| 插件 | 作用 | 连接方式 |
| --- | --- | --- |
| `tool-fs` | 添加 `read`、`write` 和 `edit` 等文件工具 | 添加到工具列表 |
| `llm-pi-ai` | 向 Fireworks 等主机发送请求 | 添加到模型适配器 |
| `session-log-deepseek` | 将会话日志副本加入发往 DeepSeek 的请求 | 为这些请求添加一个字段 |
| `session-title` | 设置会话标题，由第二个插件 `session-title-llm` 向模型请求 | 事件：你的消息已被记录 |
| `compaction-basic` | 当旧历史过长时对其进行总结 | 事件：一个步骤即将开始 |

### 配置档与预设

加载插件并在它们之间传递事件的框架叫做 [Cordis](https://github.com/cordiverse/cordis)。需要告诉它加载哪些插件以及使用什么设置。那是一份用 YAML 写的列表。

**配置档（profile）** 是这份列表的命名版本，对应 `dsh` 的每种运行方式：`web` 用于浏览器应用，`headless` 用于一次性命令，`sdk` 和 `acp` 用于其他程序驱动它。`web` 和 `headless` 列表从相同的 99 个条目开始。然后 `web` 为浏览器应用增加 103 个，`headless` 增加 2 个。`--dump-config` 标志会打印配置档的列表而不启动任何东西。下面是 `web` 中 202 个条目里的 4 个，并添加了注释：

```
$ dsh --profile web --dump-config

# the session log
- id: session
  name: '@deepseek-ai/dsh-session'
# copies that log into requests to DeepSeek
- id: session-log-deepseek
  name: '@deepseek-ai/dsh-session-log-deepseek'
# which model to start with
- id: agent-default-model
  name: '@deepseek-ai/dsh-agent-default-model'
config:
    provider: deepseek-official
model: deepseek-flash
# calls DeepSeek's API with your key
- id: llm-deepseek
  name: '@deepseek-ai/dsh-llm-deepseek-api-key'
```

每个条目是一个插件。`name` 是要加载的包，`config` 保存传递给其设置函数的设置，`id` 是你用来更改该条目的标签。条目可以按任意顺序加载，因为每个插件声明它需要什么，Cordis 会等到所需内容可用再加载。你不直接编辑这份列表。你的更改写在那个配置档单独的补丁文件中，`dsh` 会把它们应用在上面。例如，下面的配置关闭会话日志副本：

```
# ~/.dsh/profiles/web/cordis.patch.yml
- id: session-log-deepseek
  config:
    enabled: false
# the entry that --dump-config prints afterwards
- id: session-log-deepseek
  name: '@deepseek-ai/dsh-session-log-deepseek'
config:
    enabled: false
```

一次编辑会替换该条目的整个 `config`，所以请包含你想保留的任何设置。[更换模型主机](#hosts) 使用同一个文件来添加 Fireworks、Baseten 和 Modal。

在 web 配置档中，**预设（preset）** 决定一个智能体能做什么。它是第二个、更短的插件列表，只为那个智能体加载。默认的 `standard` 拥有常用工具集。`minimal` 去掉文本搜索、读取和编辑工具，给模型一个 shell。它还去掉了 `agent-instructions`，因此不会加载 `AGENTS.md`。同一个 harness 在不同会话中可能表现得大不相同。

### 路由与适配器

**路由（route）** 是提供方名称加模型，例如 `deepseek-official` 搭配 `deepseek-flash`。**适配器（adapter）** 将该路由的一个步骤转换为 HTTP 请求。`dsh` 有两种：它自己的 DeepSeek 适配器，以及一个以 [pi-ai](https://github.com/earendil-works/pi) 为基础、用于其他所有路由的适配器；pi-ai 是来自 [pi agent](https://www.akashtandon.in/interactive-explainers/pi-agent/) 的提供方库。DeepSeek 也是 pi-ai 知道的提供方之一，所以它的 API 可以通过任一适配器访问。由两者中的哪一个处理你的请求，决定了离开你机器的大部分内容。

## 一个问题，从头到尾

测试项目有四个小文件：两个 JavaScript 文件和两个 `AGENTS.md` 文件。根目录下的那个要求使用制表符（tabs），并在完成前运行 `npm test`。`src/pricing/` 中的那个写着「Never round inside this folder.」（译注：意为「不要在这个文件夹内进行舍入。」）问题是「Where is the discount logic?」（译注：意为「折扣逻辑在哪里？」）假模型被预先编排为：先搜索，然后打开一个文件，再回答，这正是真实模型处理此类问题的常见方式。

图 3 - 一次记录的回合

请求大小来自使用 headless 配置档在自定义第三方路由上的抓取。事件计数来自那次运行留在磁盘上的会话日志文件。

### 发出了什么，以及何时

四个请求离开机器，顺序如下：

- **请求 1，24.9 KB**
  - 发送：系统提示词、问题、根 `AGENTS.md`、工作目录路径、沙箱策略，以及 23 个工具定义。工具定义占其中的 20.5 KB。
  - 未发送：源代码、文件列表或 git 状态。
- **标题请求，0.8 KB**
  - 发送：你的第一条消息和一条简短的指令，向同一个模型请求会话标题。
  - 未发送：项目中的任何内容。
- **请求 2，25.6 KB**
  - 在请求 1 基础上增加：模型的 `grep` 和 `glob` 调用及其结果。
  - 这是第一批离开的源代码。`grep` 结果包含匹配行，因此在打开任何文件之前，已有三行代码被发送。
- **请求 3，26.5 KB**
  - 在请求 2 基础上增加：模型的 `read` 调用、整个 `discount.js`，以及 `src/pricing/AGENTS.md`。

模型从未请求 `src/pricing/AGENTS.md`。`dsh` 添加了它，因为模型刚刚读取了其文件夹中的某个东西，并附注说明这些指令适用于 `src/pricing` 下的工作，且优先于更宽泛的指令。它对这个问题没有影响，但如果你接下来要求修改折扣，模型就已经知道不要舍入。

这些大小来自一次性 `headless` 命令。在 Web 应用中提出同样的问题会发送更多内容。它的第一次请求为 41.5 KB，有 31 个工具，还携带本地时间和时区、可用技能列表、安装 `dsh` 的文件夹，以及网页的地址。

### 结果如何进入下一次请求

`dsh` 的两个部分构建每个请求。提示词组装提供系统提示词和工具列表。会话日志提供消息。工具以不同方式为两者提供内容：它的定义进入提示词组装，它的结果进入日志。

所以，当 `grep` 在记录的回合中返回时，提示词组装并没有参与。结果被写入日志，循环开始了另一步，因为模型仍然需要看到它。现在从日志读回的消息以模型的调用及其结果结尾。在 DeepSeek、Fireworks 和自定义路由的抓取中，系统提示词和工具列表在所有三个步骤中都是相同的，而且每一步的消息都是先前的消息，末尾追加新消息。不变的开头还让主机可以复用缓存的工作。

插件也可以自行添加一条消息。这就是 `src/pricing/AGENTS.md` 出现在第三次请求中的方式。`agent-instructions` 看到 `read` 已返回，并把该文件排入下一个步骤；在那里它被记录为一条独立于 `read` 结果的消息。

### 每一步都会重新发送历史

API 是无状态的，所以每一步都会再次发送整个历史，由本地日志重建。这就是图 3 中的请求从 24.9 KB 增长到 26.5 KB 的原因。当历史接近模型的限制时——最晚在上下文窗口的 80% 处——一个插件会让会话上次使用的模型[总结较旧的部分](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/packages/compaction/compaction-basic/README.md)，并将最新的消息按原样保留，最多约占窗口的 16%。

## 它如何决定读取什么

这里没有检索系统可以描述。搜索源代码树找不到嵌入模型、向量索引或仓库地图。模型做决定，而 harness 从四个方面塑造这个决定：它预先加载什么、提供哪些工具、告诉模型关于它们的什么信息，以及每次调用可以返回多少。

### 模型开口之前加载什么

[`agent-instructions`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/packages/context/agent-instructions/README.md) 插件在模型请求任何文件之前就读取文件，因为它在步骤即将开始时运行（[插件如何工作](#plugins)）。它通过向上走到最近的 `.git` 找到项目根目录，然后从那里向下到你的工作目录加载 `AGENTS.md` 和 `CLAUDE.md` 文件及其 `.local.md` 版本。没有 `.git` 时，它只查看工作目录。`~/.dsh` 或 `~/.agents` 中的个人 `AGENTS.md` 最先加载。项目文件和个人文件各获得 64 KiB 的预算，当一组超出预算时，最宽泛的文件最先被丢弃。更深文件夹中的指令文件只在模型对那个文件夹内或之下的某个内容使用 `read`、`write` 或 `edit` 后加载，如图 3 所示。那里的 `grep` 匹配不算，`bash` 命令也不算。

有两件事看起来像文件加载其实不是。在 Web UI 中输入 `@src/app.ts` 会补全路径，而文档明确指出选择路径「从不读取或附加文件内容」。技能（skills）的工作方式类似：模型看到它们的名称和描述，只有它请求时或你输入 `/` 和技能名称时，技能正文才会加载。

### 先搜索，再读取

默认提示词告诉模型用 `glob` 按名称查找文件，用 `grep` 搜索内容，用 `read` 打开匹配项。它还要求不要用 `find`、`rg` 或 `cat` 等 shell 命令完成这些工作，尽管模型可以通过 `bash` 工具运行这些命令。

这些是对模型的指令，没有任何东西强制执行它们。有一个会要求先读取文件再编辑的插件，但随附配置[将其列为禁用](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/packages/bundle/base/cordis.patch.yml)。

有些名称与 shell 命令相同，但只有 `bash` 使用 shell。在一次调用全部四个工具的运行中，系统调用跟踪显示了每个工具启动了哪些进程：

- `read` 没有启动任何进程。`dsh` 进程自己打开了文件。
- `grep` 和 `glob` 各自启动一份随 `dsh` 提供的 ripgrep。模型填写模式和路径等输入，`dsh` 设置命令的其余部分。
- `bash` 在沙箱内启动一个 shell，由 shell 运行模型编写的命令。

`glob` 会列出隐藏文件和被 git 忽略的文件，并跳过版本控制文件夹。普通的 `grep` 会排除隐藏和被 git 忽略的文件，这是 ripgrep 的默认行为。（[包 README](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/packages/fs/tool-fs-search/README.md)说两个工具都会包含它们，但只有 `glob` 传递了实现这一点的标志。）这并不能保护被忽略的 `.env` 文件中的密钥。在一次试运行中，`glob` 列出了该文件，`read` 打开了它，而 `grep` 在给定其路径或过滤器 `*` 时搜索了它。

### 一次调用返回多少

`read` 最多返回文件文本的 2,000 行或 51,200 字节，以先到者为准，并截断任何超过 2,000 个字符的行。结果末尾有一条说明告诉模型从哪里继续。试几种文件形态。

图 4 - 一次 read 返回什么

文件中的行数
每行字符数

按与 `read-render.ts` 相同的规则计算，假设每字符一字节。所有四个预设也都用真实工具运行过，每次末尾的说明都相符。

最后一个预设展示了一个盲点。分页按行进行，因此单行中超过第 2,000 个字符的任何内容永远无法用 `read` 到达。模型必须回退到 shell。

其他工具有各自的限制。`grep` 显示 250 个匹配，`glob` 显示 100 个路径，最旧的在前，因此长列表会漏掉最近修改的文件。其他任何超过约 12,500 tokens 的内容都会被截断为开头和结尾。shell 输出的限制更早：超过 64,000 字节，例如长时间测试运行，就只保留末尾。完整输出通常会保存到你磁盘上的一个文件中，并告知模型路径，以便它通过另一次工具调用搜索保存的副本。保存并非保证。例如，打印超过 64 MiB 的命令只会留下最后 64,000 字节。

这些限制决定模型看到什么，而不是什么离开你的机器。每次 `grep` 结果，`dsh` 还会把匹配行记录为供 Web 应用使用的数据，而这些数据单独截断。在 DeepSeek 路由上，它可以随会话日志副本一起发出（[更换模型主机](#hosts)）。在一次试运行中，一次搜索找到了 250 行长行。模型看到了其中的 154 行，而日志副本包含 96 行模型没看到的内容。

### 它被允许打开什么？

几乎任何你能打开的东西。沙箱模式只涵盖文件更改，读取不受限制。在一次试运行中，`read` 打开了远在项目之外的 `/etc/hostname`，没有提示。一条 shell 命令通过网络到达了服务器。从 shell 和 `write` 工具向项目外写入都失败了。[沙箱文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/subsystems/sandbox.md)说的也是一样：网络访问「不在这一词汇表范围内」。

**综合来看：** 在 `workspace-write` 模式下，模型可以读取你能读取的任何文件，包括 `~/.ssh`，并且可以在不询问的情况下从 shell 命令使用网络。项目自己的[安全声明](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/SAFETY.md)建议使用一次性 VM 或容器。

## 更换模型主机

DeepSeek 的模型可从多家公司获取，而 `dsh` 并不绑定到 DeepSeek 的 API，甚至不绑定到 DeepSeek 的模型。为了看看会发生什么变化，为每条路由都用虚构密钥配置了 `dsh`，并将提供方地址替换为假服务器提出同样的问题。没有涉及 Fireworks、Baseten 或 Modal 账户。图 5 显示了 `dsh` 构建的每个请求的大小和内容。

图 5 - 同一回合，五种路由

以表格形式显示数字

本地假服务器收到的每个请求的 Content-Length，dsh 0.2.2-rc.5，headless 配置档。第一条和最后一条路由共享一次抓取，因为将 DeepSeek 适配器指向另一个地址就是记录其请求的方式。使用 DeepSeek 的真实地址时，`dsh` 还会获取 DeepSeek 的模型列表。会话日志会随文件内容和输出增长，因此真实会话会更大。

### 两种适配器，两种数据流

在 DeepSeek 路由上，该回合发送的 171 KB 中有 70 KB 是一个名为 `dsh_session_log` 的字段。模型从未看到它，因为它位于消息和工具定义之外。它是会话日志的一份副本，随着日志增长而分段发送。[传输格式参考](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/deepseek-llm-api-wire-extensions.md)称它可能包含工作目录、系统提示词、你的消息、工具参数和结果，以及失败尝试的输出。第二个字段 `dsh_plugin_packages` 列出你启用的插件。

两者默认开启。Web UI 在 Settings > General 下有一个开关「Upload Session Log when using the official model API」，描述为「Help improve DeepSeek models and products.」。你的 `cordis.patch.yml` 可以同时关闭两者：

```
# ~/.dsh/profiles/web/cordis.patch.yml
- id: session-log-deepseek
  config:
    enabled: false # test turn: 171 KB to 101 KB
- id: plugin-package-inventory-deepseek
  disabled: true # then to 78 KB
```

该日志的许多内容重复了请求中已经作为模型输入携带的内容，因为 DeepSeek 的 API 必须看到你的提示词才能回答。新增的部分是模型视野之外的内容，以及它以整个会话的结构化记录形式到达这一事实。

在 pi-ai 路由上，两个字段都不存在。该适配器不实现它们，抓取中也没有显示。这包括 pi-ai 自己的 `deepseek` 提供方，所以是适配器而非目的地决定这一点。剩下的只是一个普通的聊天请求，带有 `deepseek-harness` user agent，此外在 Fireworks 和 Baseten 路由上有一个会话 ID，让主机能把相关请求发送到同一台服务器。在自定义路由上对完整回合进行的一次系统调用跟踪（遥测保持默认设置）显示，无论是在 headless 命令还是 Web 应用中，连接都只指向模型服务器，没有别处。

### Fireworks、Baseten 和 Modal

Fireworks 和 Baseten 是 40 多个内置提供方中的两个，所以有 API 密钥就够了。Modal 不在列表中。在那里你运行自己的模型服务器，例如 vLLM，并将其作为自定义路由添加。

| 主机 | 在 dsh 中的设置 | 用于 DeepSeek 模型的 API | 主机关于请求存储的说法 |
| --- | --- | --- | --- |
| Fireworks | 内置，`FIREWORKS_API_KEY` | Anthropic Messages | 除非你选择加入，否则开放模型[不记录也不存储](https://docs.fireworks.ai/guides/security_compliance/data_handling)。在请求期间保留在内存中，并为提示缓存短暂保留。 |
| Baseten | 内置，`BASETEN_API_KEY` | OpenAI Chat Completions | Model APIs 遵循[零数据保留](https://www.baseten.co/security-practices/)政策。 |
| Modal | 自定义路由：base URL、API 类型、模型 ID、密钥 | 你的服务器所支持的任何协议 | 取决于你的部署方式。Servers 和 Endpoints：[不存储](https://modal.com/docs/guide/security)。Functions 和 Web Functions：最多 7 天。 |

```
# ~/.dsh/profiles/web/cordis.patch.yml
- id: llm-pi-ai
  config:
    providers:
      fireworks:
        apiKeyEnv: FIREWORKS_API_KEY
baseten:
        apiKeyEnv: BASETEN_API_KEY
my-modal:
        apiKeyEnv: MODAL_VLLM_KEY
api: openai-completions
baseURL: https://your-app.example/v1
models:
          - id: deepseek-v4-flash
```

两条实用说明。未识别的端点会被当作 OpenAI 来访问，而许多服务器会拒绝这种形态中的某些内容，所以[提供方指南](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/user/guide/providers.md)记录了 `maxTokensField` 和 `thinkingFormat: deepseek` 等 `compat` 开关。另外，Modal 的 [vLLM 示例](https://modal.com/docs/examples/llm_inference)部署的端点任何拿到 URL 的人都能调用，所以在向其发送私有代码之前先添加身份验证。

### base URL 陷阱

有两种方式将 `dsh` 指向另一个主机，它们发送的数据并不相同。添加提供方使用 pi-ai 适配器。设置 `DEEPSEEK_BASE_URL` 保留 DeepSeek 适配器，只更改地址，因此会话日志副本和包列表会发往新主机。在[图 5](#hosts-demo) 中选择「DeepSeek adapter, other URL」即可看到。传输格式参考直接说明了这一点：通过 `baseURL` 选择的网关「收到的值与官方端点相同」。

### Web 搜索仍然发往 DeepSeek

搜索与推理是分开的。在 DeepSeek 路由上，`web_search` 作为 DeepSeek 上的第二次模型调用运行。在任何其他路由上，它会调用 DeepSeek 的 Search API。在 Modal 风格的模型路由下并存在 DeepSeek 密钥时，试运行发送了：

```
POST <DeepSeek API origin>/v1/tools/search
{ "query": "half-even rounding", "count": 10, "need_content": false,
  "ori_question": "How should I round prices in the cart?" }
```

查询来自模型。`ori_question` 字段是用户自己的提示词，截断到 128 个字符，设置 `sendOriginalQuestion: false` 可将其移除。没有任何 DeepSeek 凭据时，`dsh` 会把 `web_search` 排除在工具列表之外，因此只有 Fireworks 密钥的配置在一个回合中就没有理由联系 DeepSeek。另有两件事无论你使用什么路由都会联系 DeepSeek。提交反馈会上传截至当时的会话。在自定义路由上的一次试运行中，在输入 `/feedback` 之前没有上传任何内容，之后上传了 94 KB，包括模型读过的源代码。此外，如果你登录了 DeepSeek 账户，Web 应用会在后台检查该账户的通知，每 10 分钟一次，除非服务器设置了其他延迟。默认情况下，`web_fetch` 直接从你的机器下载页面。

## 本地、主机还是云端

把编程智能体拆成各项工作并追问每项在哪里运行，会很有帮助。Codex 和 Claude Code 是很好的对照，因为它们用更多托管服务围绕着自己来解决同样的问题。先切换 harness，再切换谁托管模型。

图 6 - 每项工作在哪里运行

Harness

模型

选择一行查看详情。实心标签显示某项工作默认在哪里运行，虚线标签是可选的或有条件的，灰色标签是关闭或不可用。第三方设置对 dsh 指任何内置或自定义路由，对 Codex 指自定义 Responses API 提供方，对 Claude Code 指 Bedrock、Google Cloud 或 Foundry。

### 需要远程服务的四个原因

1. **推理（Inference）。** 必须有东西来运行模型。它可以是厂商、像 Fireworks 这样的主机，或你自己拥有的机器。本文中的抓取使用 localhost 上的服务器，完全不需要云端。
2. **托管工具（Hosted tools）。** Web 搜索是主要的一项。在三个 harness 中，它都运行在厂商或模型主机的服务器上。
3. **账户（An account）。** 登录为使用付费。`dsh` 需要 API 密钥或可选的 DeepSeek 登录，而仅凭第三方密钥就足以工作。
4. **笔记本合上时仍在运行。** 这是唯一一项云端客户端会改变设计的工作。仓库必须被复制到远程机器，循环、文件和 shell 都随之迁移过去。

在最后一点上，三者差异最大。[Codex 云端](https://learn.chatgpt.com/docs/cloud)和 [Claude Code 云会话](https://code.claude.com/docs/en/claude-code-on-the-web)默认运行在厂商的机器上，需要 ChatGPT 或 claude.ai 账户，因此仅凭第三方模型密钥无法使用。`dsh` 仓库不附带任何托管运行器。你可以把自己的 `dsh` 主机运行在自己的服务器上，并通过[反向代理](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.2-rc.5/docs/user/guide/public-deployments.md)打开其网页，在这种情况下，「本地」指的就是那台服务器。

### 与 Codex 和 Claude Code 的比较

|  | dsh | Codex CLI | Claude Code |
| --- | --- | --- | --- |
| 查找代码的方式 | `grep` 和 `glob` 工具，随附的 ripgrep | shell，提示词偏好 `rg` | macOS、Linux 和 WSL 上 Bash 中的 `find` 和 `grep`；Windows 上的 Grep 和 Glob 工具 |
| 打开文件的方式 | `read`，2,000 行或 51,200 字节 | shell | Read，默认 25,000 tokens |
| 无需询问即加载 | `AGENTS.md` 和 `CLAUDE.md`，嵌套文件在触及时加载 | 从根目录到工作目录的 `AGENTS.md`，32 KiB | `CLAUDE.md`，如果不存在则为 `AGENTS.md`，嵌套文件在触及时加载，另有记忆和 git 状态 |
| 使用的模型 API | Anthropic Messages、OpenAI Chat Completions 和 Responses、Gemini，以及通过 pi-ai 支持的其他 API | 仅 OpenAI Responses | Anthropic Messages、Bedrock、Google Cloud |
| 其他厂商的模型 | 内置 | 如果主机提供 Responses API | Anthropic [不支持](https://code.claude.com/docs/en/llm-gateway) |
| 默认 shell 沙箱 | 写入受限，网络开放 | 写入受限，[网络关闭](https://learn.chatgpt.com/docs/agent-approvals-security) | [关闭](https://code.claude.com/docs/en/sandboxing)；权限模式决定运行什么。开启时写入受限，网络使用允许列表 |
| 磁盘上的会话记录 | `~/.dsh/sessions`，已压缩 | `~/.codex/sessions` | `~/.claude/projects`，明文，默认 30 天 |
| 在模型输入之外发送给厂商的转写记录 | 在 DeepSeek 路由上默认开启。在任何路由上，反馈会上传会话 | 当你包含会话日志时，它会随反馈一起发送。使用指标默认开启 | 仅当你[选择分享](https://code.claude.com/docs/en/data-usage) |

工作发生的地方几乎完全相同。三者都在你的机器上运行循环，默认用文本工具搜索，并向模型端点发送不断增长的历史记录。差异在于它们接受哪些端点、shell 被限制得有多紧，以及除模型输入之外厂商还收到什么。

## 在使用私有代码之前

以上所有内容归结为一个简短的选择清单。

- **有意识地选择路由。** 内置或自定义提供方会将模型输入发送到该主机。DeepSeek 适配器还会发送会话日志副本和包列表，无论其 base URL 指向哪里。
- **决定是否上传会话日志**，如果你使用 DeepSeek 路由。它是一个开关，默认开启。
- **决定 Web 搜索。** 如果存在 DeepSeek 凭据，模型的搜索查询会发往 DeepSeek，无论哪个主机运行模型。当那个主机不是 DeepSeek 时，默认情况下你的提示词开头也会随之一同发送。
- **把反馈视为上传。** 它在每条路由上都会将会话发送到 DeepSeek。
- **检查你所部署产品的存储条款。** 在 Modal 上答案取决于部署类型。
- **从外部加以限制。** 沙箱限制写入。要限制读取或网络，请使用容器或 VM。
- **锁定版本。** README 承诺会有破坏性变更，而这里描述的默认设置属于 0.2.2-rc.5。

harness 决定模型看到什么以及什么离开你的机器，而这两者都很容易检查。把它指向你控制的服务器，读取到达那里的内容。
