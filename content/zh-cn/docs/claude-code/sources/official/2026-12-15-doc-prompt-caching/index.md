---
title: "文档：Claude Code 如何使用提示缓存（Prompt Caching）"
linkTitle: "Prompt Caching 缓存机制"
date: 2026-12-15
originalTitle: "How Claude Code uses prompt caching"
sourceUrl: "https://code.claude.com/docs/en/prompt-caching"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 开放与价格]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Code 每次请求会重发 system prompt、项目上下文、历史消息和工具结果，API 按请求开头的精确前缀复用已处理内容，只处理新增部分，缓存重读按 cached token rate 计费。请求按 system prompt（核心指令和工具定义）、project context（CLAUDE.md、auto memory、unscoped rules）和 conversation 分层；切换模型、改变 effort level、开关 fast mode、增删 MCP server 或 plugin、compact、累积大量图片以及升级 Claude Code 可能使缓存失效，而编辑仓库文件、修改 CLAUDE.md、切换权限模式或输出样式、调用 skill 与 command、运行 /recap、/rewind 和派发 subagent 会保留缓存。缓存位于服务端，TTL 有五分钟和 one-hour 两档，计划内 Claude 订阅的主对话默认 one-hour，可用 promptCacheTtl、subagentPromptCacheTtl、CLAUDE_CODE_PROMPT_CACHE_TTL 等控制（需 v2.1.242 或更高）；缓存作用域实际是单机单目录，可用 /usage、statusline、OpenTelemetry 检查命中，Subagent 从自己的前缀建立独立缓存而 fork 继承父缓存，workflow fan-out 默认等待同前缀 agent 最多 5 秒，也可以用 DISABLE_PROMPT_CACHING 系列环境变量关闭缓存。

**保留理由**：解释了 prompt caching 的前缀匹配与请求分层、导致缓存失效或保留的具体操作、TTL 默认值与配置优先级，以及命中率排查和关闭缓存的方法。

---

Claude Code 如何使用提示缓存

> 了解为什么在 Claude Code 中切换模型会触发一次缓慢的未缓存轮次、`/compact` 的开销来自哪里，以及如何检查你的提示缓存命中率。

提示缓存（prompt caching）让 Claude Code 更快、更具成本效益。没有缓存时，API 每一轮都会重新处理你的完整历史。有缓存时，它会复用已经处理过的内容，按[缓存 token 费率](https://platform.claude.com/docs/en/about-claude/pricing)对重读部分计费，并且只完整处理发生变化的部分。

Claude Code 会为你处理提示缓存，除非你[将其禁用](#disable-prompt-caching)。了解提示缓存的工作方式仍然有用，因为某些操作会使缓存失效，让下一次响应在重建缓存期间更慢、更昂贵。本页介绍这些操作是哪些、为什么有些设置要等到重启才生效，以及当用量看起来很高时如何检查缓存性能。

## 缓存的组成方式

你在 Claude Code 中每发送一条消息，它都会发起一个新的 API 请求。模型在请求之间不会记住任何东西，因此 Claude Code 会重新发送完整上下文：系统提示词、你的项目上下文、此前的每条消息和工具结果，以及你的新消息。新内容追加在末尾，这意味着每个请求的大部分内容都与前一个请求相同。提示缓存就是 API 避免重新处理未变化部分的方式。

API 通过将每个请求的开头（称为前缀（prefix））与它最近处理过的内容进行匹配来实现缓存。在一个正常轮次中，前缀就是上一个完整请求，只有最新一轮交互是新的。匹配是精确匹配，因此前缀中任何位置的改动都会导致其后的所有内容重新计算。不存在按文件或按分段的缓存。底层机制参见 API 参考中的[提示缓存如何工作](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#how-prompt-caching-works)。

![四个轮次显示为逐渐增长的水平条。每个轮次的请求包含上一轮次的所有内容，并在末尾追加最新一轮交互。在第二轮和第三轮，未变的前缀从缓存读取，只处理新的交互。在第四轮，系统提示词发生变化，因此前缀不再匹配，整个请求被重新处理并写入缓存。](images/img-01-fdde69.svg)

为了最大限度地利用前缀匹配，Claude Code 对每个请求排序，让轮次之间很少变化的内容排在前面：

| 层级 | 内容 | 何时变化 |
| - | - | - |
| 系统提示词 | 核心指令、工具定义 | 已加载的工具定义集合发生变化 |
| 项目上下文 | CLAUDE.md、自动记忆（auto memory）、未限定范围的规则（unscoped rules） | 会话开始，或执行 `/clear` 或 `/compact` 之后 |
| 对话 | 你的消息、Claude 的回复、工具结果 | 每一轮 |

对对话层的新增内容不会影响系统提示词和项目上下文的缓存。系统提示词的改动会使全部缓存失效，因为之后的所有内容现在都位于不同的前缀之后。第三列给出的是常见触发条件而非详尽列表，下文各节会介绍完整的一套。

前缀匹配规则解释了本页的大部分行为。例如，[Plan 模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)和[技能加载](https://code.claude.com/docs/en/skills.md)把它们的指令作为对话消息追加，因此已缓存的前缀保持不变。

有两个设置没有出现在分层表中，但同样影响哪些内容保持缓存：

* **模型**：每个模型有自己的缓存。即使内容完全相同，切换模型也会重新计算整个请求。见下文[切换模型](#switching-models)。
* **努力等级（effort level）**：在大多数模型上，每个努力等级有自己的缓存，因此在会话中途改变努力等级会重新计算整个请求。使用 API 密钥或 Claude 订阅时，在 Fable 5.1 及更高版本、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上默认缓存保持不变。见下文[改变努力等级](#changing-effort-level)。

> [!TIP]
>
> 在会话开始时选好模型和努力等级，然后把 `/compact` 留到任务之间的自然停顿处使用。你在任务中途做的改动越少，缓存命中率就越高。

### 缓存位于何处

缓存在服务端进行，位于为你的模型提供服务的任何基础设施中。具体位置取决于你的认证方式：

* **API 密钥、Claude 订阅或 [AWS 上的 Claude 平台](https://code.claude.com/docs/en/claude-platform-on-aws.md)**：缓存位于 Anthropic 的基础设施中，通过 [Claude API](https://platform.claude.com/docs) 访问
* **Amazon Bedrock 或 Google Cloud 的 Agent Platform**：缓存位于你的云服务商的服务基础设施中
* **Microsoft Foundry**：取决于部署的[托管选项（hosting option）](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry#hosting-options)。Hosted on Azure 部署在 Azure 基础设施上提供服务；Hosted on Anthropic 部署在 Anthropic 的基础设施上提供服务
* **自定义 `ANTHROPIC_BASE_URL` 或 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)**：缓存位于你的请求被转发到的任何地方，缓存是否生效取决于网关

Claude Code 还会在对话中途追加系统上下文，例如文件变更通知，并在每个提供商和连接上将该块标记为缓存，除非你设置了 [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/en/llm-gateway-protocol#disable-pre-release-capabilities)，在这种情况该块以不缓存方式发送。

在提供商自己的端点上，Amazon Bedrock 及其 [Mantle 端点](https://code.claude.com/docs/en/amazon-bedrock.md#use-the-mantle-endpoint)、Google Cloud 的 Agent Platform 以及 Microsoft Foundry 对块的缓存方式与 Claude API 相同。

当你的请求经过 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)、自定义 `ANTHROPIC_BASE_URL`，或云服务商的基础 URL 覆盖（如 [`ANTHROPIC_BEDROCK_BASE_URL`](https://code.claude.com/docs/en/env-vars)）时，哪些内容保持缓存取决于网关如何处理 Claude Code 发送的 [`cache_control` 标记](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#explicit-cache-breakpoints)：

* **原样转发**：该块和你的对话的缓存行为与在提供商自己的端点上相同。
* **以 `400` 错误拒绝带标记的请求并指明 `cache_control`**：Claude Code 会重新发送请求，把标记从该块移到你的最后一条对话消息上，并保持在那里直到 Claude Code 退出。该块按未缓存输入计费；你的对话保持缓存。
* **返回成功但移除标记**：你的整个对话历史每一轮都按未缓存输入计费。把块形式的系统内容转换为纯字符串的网关同样会丢弃该标记。

关于每个提供商存储和处理哪些内容，参见[数据使用](https://code.claude.com/docs/en/data-usage.md)。无论缓存位于何处，条目在一段时间不活动后都会过期，下文[缓存生存时间](#cache-lifetime)介绍 TTL 以及如何延长它。

## 使缓存失效的操作

这些操作可能导致下一次请求未命中部分或全部缓存。你会看到一次性的更慢、更昂贵的轮次，之后新的前缀会被缓存。一旦你知道它有代价，其中大多数在任务中途是可以避免的。切换模型可能让人感觉没有代价，直到你注意到随之而来的更慢轮次。

* [切换模型](#switching-models)
* [改变努力等级](#changing-effort-level)
* [开启快速模式](#turning-on-fast-mode)
* [连接或移除 MCP 服务器](#connecting-or-removing-an-mcp-server)
* [启用或禁用插件](#enabling-or-disabling-a-plugin)
* [拒绝整个工具](#denying-an-entire-tool)
* [压缩对话](#compacting-the-conversation)
* [累积大量图片](#accumulating-many-images)
* [升级 Claude Code](#upgrading-claude-code)

### 切换模型

每个模型有自己的缓存。使用 [`/model`](https://code.claude.com/docs/en/model-config#setting-your-model) 切换意味着下一次请求读取整个对话历史且没有任何缓存命中，即使内容完全相同。

当你在终端运行 `/model` 时，只有在缓存仍然热且新模型不是生成上一次响应的模型时，Claude Code 才会要求你确认切换。在 Claude Code 最近一次在此对话中发送请求或 Claude 最近一次回复之后，缓存会保持热状态一个[缓存 TTL](#cache-lifetime)。一旦这段时间过去，缓存已过期，因此 Claude Code 会不经询问直接切换。

在 v2.1.238 之前，Claude Code 不检查缓存 TTL，即使缓存已过期也会询问。

你也可以通过 [PreModelSwitch 钩子（hook）](https://code.claude.com/docs/en/hooks.md#premodelswitch-decision-control)要求此确认或跳过它。

[`opusplan` 模型设置](https://code.claude.com/docs/en/model-config#opusplan-model-setting)在 Plan 模式下解析为 Opus，在执行时解析为 Sonnet，因此每次切换 Plan 模式都是一次模型切换，并会启动一个全新的缓存。

Fable 模型、Opus 5.5、Sonnet 5.5 和 Opus 5 上的[自动模型回退](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)也是一次模型切换。当安全分类器将某个请求标记为属于有回退模型的类别，并且 Claude Code 在该模型上重新运行请求时，会话会在那里继续。

#### 设置模型的技能和命令

当技能或命令的 [`model` 值适用](https://code.claude.com/docs/en/skills#frontmatter-reference)且与会话当前模型不同时，该轮次就是一次模型切换。下一次请求读取整个对话历史且没有缓存命中。会话模型会在你下一次提示时恢复。使用 `context: fork` 时，该值会传给具有[自己的缓存](#subagents-and-the-cache)的[子代理（subagent）](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)。

### 改变努力等级

在大多数模型上，在会话中途改变[努力等级](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)意味着下一次请求读取整个对话历史且没有缓存命中。在缓存仍然热时，Claude Code 会先要求你确认此次改动。

使用 API 密钥或 Claude 订阅时，在 Fable 5.1 及更高版本、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上改变努力等级会保持缓存。Claude Code 会[应用新等级](https://code.claude.com/docs/en/model-config.md#when-a-new-effort-level-starts)而不询问。在 Amazon Bedrock、Google Cloud 的 Agent Platform 或 [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)上，或者当你设置了 [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS`](https://code.claude.com/docs/en/llm-gateway-protocol#disable-pre-release-capabilities) 或你的组织有 HIPAA 配置时，其行为与大多数模型相同。

在 v2.1.260 之前，在 Fable 5.1 上使用 API 密钥或 Claude 订阅改变努力等级也会使缓存失效。

### 开启快速模式

[快速模式（fast mode）](https://code.claude.com/docs/en/fast-mode.md)和标准速度保持独立的缓存，因此在你开启或关闭快速模式后，下一次请求无法使用另一种速度缓存的内容。第一次在对话中开启快速模式时，到目前为止的整个对话会按[快速模式定价](https://code.claude.com/docs/en/fast-mode.md#understand-the-cost-tradeoff)以[缓存写入](https://platform.claude.com/docs/en/about-claude/pricing#prompt-caching)计费。为了让这项成本较小，请在会话开始时开启。

* 如果你在 Claude 工作期间开启它，该轮次会以标准速度完成，费用计入你下一轮次的第一个请求。
* 如果运行 `/fast` 同时[切换了你的模型](https://code.claude.com/docs/en/fast-mode.md#toggle-fast-mode)，那次[模型切换](#switching-models)会在正在运行的轮次中从下一次请求起自行启动全新缓存。

此后每次切换都会对你要切换到的速度没有缓存的内容进行未缓存读取。Claude Code 自行进行的速度变更，例如遇到速率限制后[回退到标准速度](https://code.claude.com/docs/en/fast-mode.md#handle-rate-limits)以及之后返回快速模式，也算作切换。

### 连接或移除 MCP 服务器

工具定义位于系统提示词层，因此当请求中的工具定义集合在轮次之间发生变化时，缓存会失效。切换[顾问工具（advisor tool）](https://code.claude.com/docs/en/advisor.md)是一个例外：它的定义位于缓存断点之后，因此启用或禁用 `/advisor` 会保持已缓存前缀不变。[MCP 服务器](https://code.claude.com/docs/en/mcp.md)变更是否会产生上述影响，取决于[工具搜索（tool search）](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)是否延迟加载会话的 MCP 工具（在受支持的模型上这是默认行为）：

* **工具被延迟加载**：Claude Code 在整个对话中保留对话首个请求中的工具列表，因此在会话中途连接或断开服务器不会扰动任何已缓存的内容。在首个请求之后完成连接的服务器会以延迟定义的形式提供其工具，由 Claude 按需加载。
* **工具预先加载**：新增定义会使缓存失效，故意移除定义也会。这适用于工具搜索[关闭或不可用](https://code.claude.com/docs/en/mcp.md#configure-tool-search)的情况，例如在 Google Cloud 的 Agent Platform 上早于 Opus 4.5、Sonnet 4.5 和 Haiku 4.5 的模型上。

没有工具搜索时，会话中途的服务器变更是否使缓存失效取决于变更内容。对于每种变更，下表给出缓存是否保留以及下一次请求中的工具定义会发生什么。

| 会话中途的变更 | 缓存 | 下一次请求中的工具定义 |
| - | - | - |
| 服务器连接，或[动态工具更新](https://code.claude.com/docs/en/mcp.md#dynamic-tool-updates)添加工具 | 失效 | 新定义被添加 |
| 服务器未经你操作而掉线，例如 stdio 服务器的进程退出 | 保留 | 该服务器的定义保持不变 |
| 远程服务器在连接断开后[自动重连](https://code.claude.com/docs/en/mcp.md#automatic-reconnection) | 保留，除非在服务器重连期间发送的请求添加了 `WaitForMcpServers` 工具，那会使缓存失效一次 | 该服务器的定义保持不变。当对话尚未列出 `WaitForMcpServers` 时，在服务器重连期间发送的请求可以添加它，之后该工具会在对话的剩余部分保持列出 |
| 你故意移除工具，例如通过[拒绝规则](#denying-an-entire-tool)或在 `/mcp` 中禁用其服务器 | 失效 | 该定义被移除 |

当你恢复一个工具加载到前缀中的对话时，它的某个 MCP 服务器在首个请求发出时可能仍在连接。如果转录记录中记下了该服务器的工具定义，该请求会按记录包含它们，因此当服务器以相同的工具完成连接时请求不会改变。

### 启用或禁用插件

当你启用或禁用[插件](https://code.claude.com/docs/en/plugins/overview.md)时，变更的代价取决于插件提供哪些组件类型。以下各种情况涵盖每种组件类型、Claude Code 何时应用变更，以及当你在同一会话中再次禁用插件时会发生什么。

#### 保留缓存的插件组件

Claude Code 从不会因为插件的技能、命令、代理、钩子、监控器或主题而使缓存失效。它把这些内容追加到现有对话之后，因此下一次请求会为这些内容付费，同时仍从缓存读取其之前的所有内容。

#### 提供 MCP 服务器的插件

当你启用或禁用提供 [MCP 服务器](https://code.claude.com/docs/en/plugins/components.md#mcp-servers)的插件时，Claude Code 遵循与[连接或移除 MCP 服务器](#connecting-or-removing-an-mcp-server)时相同的规则。

#### 代码智能插件

当你启用[代码智能（code intelligence）插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)时，Claude 获得 [LSP 工具](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)。

#### 插件变更何时生效

你在 `/plugin` 菜单中所做的变更会经过 [`/reload-plugins`](https://code.claude.com/docs/en/plugins/cli-reference#reload-plugins)，Claude Code 会在你关闭菜单时为你运行它。任何代价都会在变更生效后的第一个轮次出现。Claude Code 也可以自行应用变更：

* 对于具有 `command` 来源的插件，Claude Code [可以自行重新加载该插件](https://code.claude.com/docs/en/plugins/loading.md#when-a-command-source-re-runs)。
* 当你[从 `/plugin` 界面安装插件](https://code.claude.com/docs/en/plugins/install#install-a-plugin)时，Claude Code 可以在安装期间激活它。安装摘要会告诉你是否已激活。
* 当你在 v2.1.246 或更高版本上[使用 `/cd` 移动会话](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)时，Claude Code 会作为移动的一部分应用新目录设置所启用的插件，而不显示 `/reload-plugins` 所带的完整重读警告。
* 在交互式会话中，当你在通过 `--plugin-dir` 传入的[插件目录](https://code.claude.com/docs/en/plugins/create.md#load-a-directory-or-archive-for-one-session)中添加或移除插件时，变更会立即生效。如果应用它会触发完整重读，Claude Code 会暂缓该变更并显示通知，提示运行 `/reload-plugins`。需要 Claude Code v2.1.265 或更高版本。

当 `/reload-plugins` 运行且重新加载会触发完整重读时，Claude Code 会显示警告并且不应用重新加载。运行 `/reload-plugins --force` 可强制应用。

`/reload-plugins` 也在没有交互式终端的会话中运行，例如桌面应用、Agent SDK 以及带 `-p` 的[非交互模式](https://code.claude.com/docs/en/headless.md)，条件是你直接在会话中输入它。需要 Claude Code v2.1.260 或更高版本。在这些会话中，重新加载会应用除[插件 MCP 服务器变更](https://code.claude.com/docs/en/plugins/cli-reference.md#reload-plugins)之外的所有内容。

#### 在同一会话中先启用再禁用的插件

当你禁用一个此前在会话中启用的插件时，Claude Code 会恢复之前的请求形态。如果该前缀仍在其[缓存生存时间](#cache-lifetime)内，下一次请求会读取旧的缓存条目而不是重建。

### 拒绝整个工具

如果你把 `Bash` 或 `WebFetch` 这样的裸工具名称添加为[拒绝规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)，那么从你的下一次请求开始，无论你是通过 `/permissions` 还是[直接编辑设置文件](https://code.claude.com/docs/en/settings.md#when-edits-take-effect)添加该规则，Claude 都无法调用该工具。这也包括你在轮次中途通过 `/permissions` 添加的规则。

当[工具搜索](https://code.claude.com/docs/en/mcp.md#scale-with-mcp-tool-search)处于活动状态时（在受支持的模型上这是默认值），请求中的工具定义不会改变，已缓存的前缀保持不变。当工具搜索不可用或被禁用时，Claude Code 会从下一次请求中移除该定义，使缓存失效，之后移除该规则也会如此。

只有匹配工具名称位置的拒绝规则才会以这种方式阻止工具：裸工具名称、等价的 `Bash(*)` 形式，或像 `"*"` 这样的[工具名称通配符](https://code.claude.com/docs/en/permissions.md#tool-name-wildcards)。只匹配 MCP 工具的通配符（如 `"mcp__*"`）也会以相同方式阻止这些工具。像 `Bash(rm *)` 这样的限定范围的拒绝规则，以及所有允许和询问规则，都不会改变 Claude 看到的工具。Claude Code 在 Claude 尝试调用时检查它们，从而保持前缀不变。

### 压缩对话

[压缩（compaction）](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)会用摘要替换你的消息历史。这会使对话层失效：下一次请求拥有一个与旧历史不共享前缀的、新的更短历史。

* **系统提示词**：当对话的提示词是当前版本时，下一次请求从缓存读取这一层。如果该提示词已过时，例如在你[恢复对话](#resuming-a-session)之后，Claude Code 会切换到当前提示词，下一次请求会一次性重建该层的缓存。
* **项目上下文**：Claude Code 从磁盘重新加载这一层。它与对话一起被缓存，因此在 `/compact` 或自动压缩之后，即使其文件未变，它的缓存也会被重建。

为了生成摘要，Claude Code 会发送一个单独的请求。该请求重复你的对话的系统提示词、工具和正在被摘要的历史。它以一条摘要指令结尾。在缓存仍热时，该请求从缓存读取你的前缀。因此，会话中途的 `/compact` 只花上下文大小所暗示的一小部分成本，并且大部分时间都用于生成摘要。

在超过[缓存生存时间](#cache-lifetime)的间隔之后，没有缓存可读，因此摘要请求会把那段历史作为未缓存输入重新处理。这就是为什么在你[恢复旧会话](https://code.claude.com/docs/en/sessions.md#resume-a-session)时 `/compact` 成本最高。在热缓存和冷缓存两种情况下，压缩后的轮次只为短得多的历史重建对话缓存，因此那一轮不是慢的部分。

> [!TIP]
>
> 当你丢弃的上下文是你不再需要的内容时，压缩对你有利。为了选择其开销发生的时机，请在你的工作的自然停顿处（例如任务之间）运行 `/compact`，而不是等待自动压缩在任务中途触发。如果你已经走上一条想完全放弃的路径，请改用 [`/rewind`](#rewinding-the-conversation) 回到更早的轮次。回退会截断回一个已经缓存的前缀，而不是像压缩那样建立一个新前缀。

如果你在对话处于[一小时 TTL](#which-ttl-each-request-gets)时让它长时间空闲，Claude Code 可以压缩它。要关闭空闲压缩，将 [`idleCompaction`](https://code.claude.com/docs/en/settings-reference#idlecompaction) 设置为 `false`，这需要 Claude Code v2.1.290 或更高版本。

### 累积大量图片

API 限制每个请求可以携带多少图片和 PDF。当前数字参见 API 文档中的[请求限制](https://platform.claude.com/docs/en/build-with-claude/vision#request-limits)。Claude Code 还限制请求中图片和 PDF 的总大小，因此大截图会比小截图在更少的图片数量时触及上限。

当下一次请求会超过任一限制时，Claude Code 会从发送内容中移除一批最旧的图片和 PDF，从而在它需要再次移除之前腾出更多空间。Claude 无法再看到被移除的图片。如果 Claude 需要再次使用其中一张，请重新分享它。

移除图片会改变承载它们的消息，因此下一次请求会从那些消息中最早的一条开始重新处理对话。由于 Claude Code 一次移除一批，你会看到每批一次更慢的轮次，而不是每张新截图都出现一次。

### 升级 Claude Code

新版本的 Claude Code 通常会更新系统提示词或工具定义，因此你在升级后启动的第一个对话会从头构建其缓存。[自动更新](https://code.claude.com/docs/en/setup.md#auto-updates)会在后台下载新版本，但会在下一次启动时应用，从不在会话中途应用，因此你会把它看作重启后第一次未缓存的轮次，而不是会话中途的意外。设置 `DISABLE_AUTOUPDATER=1` 可以控制升级何时应用。

> [!NOTE]
>
> 关于恢复你在升级前启动的对话的代价，参见[恢复会话](#resuming-a-session)。

## 保留缓存的操作

这些操作要么追加到对话末尾，要么完全不触碰请求。

* [编辑你仓库中的文件](#editing-files-in-your-repository)
* [在会话中途编辑 CLAUDE.md](#editing-claude-md-mid-session)
* [改变权限模式](#changing-permission-mode)
* [改变输出样式](#changing-output-style)
* [调用技能和命令](#invoking-skills-and-commands)
* [运行 `/recap`](#running-%2Frecap)
* [回退对话](#rewinding-the-conversation)
* [启动子代理](#subagents-and-the-cache)

### 编辑你仓库中的文件

当你编辑一个 Claude 已经读过的源文件时，已缓存的前缀保持不变，因为你的编辑不会改变对话中已有的副本。

### 在会话中途编辑 CLAUDE.md

当你在会话中途编辑项目根目录或用户级的 CLAUDE.md 时，已缓存的前缀保持不变。Claude Code 在会话开始时读取这些文件并保存在内存中。要重新加载它们，请运行 `/clear` 或 `/compact`，或重启 Claude Code。

[子目录中的嵌套 CLAUDE.md 文件](https://code.claude.com/docs/en/memory.md)和[带 `paths:` frontmatter 的规则](https://code.claude.com/docs/en/memory#path-specific-rules)稍后按需加载。在它加载之前由你自行编辑会生效。加载之后，该内容就成为对话历史的一部分，因此会话中途的编辑不会追溯性地改变它。

### 改变权限模式

在[权限模式](https://code.claude.com/docs/en/permission-modes.md)之间切换，例如从 Manual 切换到 accept edits，不会改变系统提示词或工具定义，因此模式变更是缓存安全的。例外是使用 [`opusplan`](https://code.claude.com/docs/en/model-config#opusplan-model-setting) 模型设置时的 Plan 模式，它会随你进入或离开 Plan 模式而在 Opus 和 Sonnet 之间切换模型。这使模式切换成为一次[模型切换](#switching-models)。

### 改变输出样式

当你在会话中途通过 [`/output-style`](https://code.claude.com/docs/en/output-styles#change-your-output-style)、`/config` 或 `outputStyle` 设置切换[输出样式](https://code.claude.com/docs/en/output-styles.md)时，Claude 会从你的下一条消息开始使用新样式。Claude Code 会把新样式的指令作为对话中的一条消息传递，因此该请求仍从缓存读取系统提示词和更早的对话。

在 v2.1.251 之前，会话中途切换样式会保留缓存，但要等你运行 `/clear` 或启动新会话才生效。

### 调用技能和命令

[技能](https://code.claude.com/docs/en/skills.md)和[命令](https://code.claude.com/docs/en/commands.md)在调用时把它们的指令作为用户消息注入。对话中更早的内容不会改变。其 [`model` 值适用](https://code.claude.com/docs/en/skills#frontmatter-reference)的技能或命令在该轮次可能构成一次[模型切换](#switching-models)。

### 运行 `/recap`

[`/recap`](https://code.claude.com/docs/en/interactive-mode#session-recap)生成用于在终端中显示的摘要。与 `/compact` 不同，它把摘要作为命令输出追加，而不是替换你的消息历史，因此已缓存的前缀保持不变。

### 回退对话

[`/rewind`](https://code.claude.com/docs/en/checkpointing)把你的对话截断回一个更早的轮次。剩余的历史与当时构建缓存所用的内容相同，系统提示词层和项目上下文层也没有变化，因此下一次请求命中较早的缓存条目。此后的每一轮都读取过该前缀，这使该条目保持热状态，即使原始轮次比 TTL 更早。

随对话一起恢复文件检查点对缓存没有单独影响。

## 恢复会话

当你[恢复会话](https://code.claude.com/docs/en/sessions.md#resume-a-session)时，Claude Code 会再次发送整个对话，请求会从缓存读取其前缀中未变化且仍在[缓存生存时间](#cache-lifetime)内的部分。本页顶部的分层表说明了每一层何时变化。

在 [Claude Code 升级](#upgrading-claude-code)之后，或恢复时使用不同的 [`--append-system-prompt`](https://code.claude.com/docs/en/cli-reference#system-prompt-flags) 文本，系统提示词会发生变化。默认情况下，恢复的对话保留它开始时使用的系统提示词，因此其历史仍位于相同的提示词之后，变更会在对话被压缩后或在新的对话中生效。[恢复对话中的系统提示词标志](https://code.claude.com/docs/en/cli-reference.md#system-prompt-flags-in-resumed-conversations)介绍了 Claude Code 改为在每次请求时重建提示词的情况。

## 缓存生存时间

已缓存的前缀在一段时间不活动后过期。每个命中缓存的请求都会重置计时器，因此只要你持续工作，缓存就保持热状态。在足够长的间隔之后，下一次请求会重新计算完整输入并重新建立缓存，这就是为什么离开后回来的第一轮会明显更慢。

生存时间（TTL，time to live）控制缓存能挺过多长的间隔。API 提供两种：五分钟 TTL 和[一小时 TTL](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#1-hour-cache-duration)，后者能让缓存挺过更长的休息时间，但[按更高的费率收取缓存写入费用](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#pricing)。较长的 TTL 在你让会话空闲后再回来时很有帮助，因为你避免了对过期前缀的重新处理开销。在从未空闲超过五分钟的短时工作中，它成本更高，因为适用更高的写入费率而较长的缓存生存时间未被利用。

### 每个请求获得哪个 TTL

Claude Code 按请求决定 TTL，每个请求落入两个固定分桶之一：

* **主对话**：你的交互式轮次、非交互式 `-p` 运行和 Agent SDK 轮次，以及 Claude Code 与它们内联运行的辅助请求
* **其他所有请求**：Claude Code 在该对话之外发起的请求，例如[子代理](https://code.claude.com/docs/en/sub-agents.md)、[工作流](https://code.claude.com/docs/en/workflows.md)、进程内[队友](https://code.claude.com/docs/en/agent-teams.md)、分支（fork）、压缩以及会话标题

除非你自己选择 TTL，否则 Claude Code 只在 Claude 订阅的计划包含用量内请求一小时 TTL。在那种情况下，它会为主对话请求一小时，外加一小组由 Anthropic 在服务端控制的辅助请求。下表给出两种计费方式下每个分桶的默认 TTL。

| 请求分桶 | Claude 订阅，在计划用量内 | 超过计划限额的用量额度、API 密钥或云服务商 |
| - | - | - |
| 主对话 | 一小时 | 五分钟 |
| 其他所有请求 | 五分钟，但由服务端控制的辅助请求为一小时 | 五分钟 |

一旦你超过计划的用量限额且 Claude Code 动用[用量额度（usage credits）](https://support.claude.com/en/articles/12429409-extra-usage-for-paid-claude-plans)，你就要为该用量付费，因此 Claude Code 把主对话降到五分钟 TTL，其缓存写入费率更低。要在那里保持一小时 TTL，请[自行选择 TTL](#choose-the-ttl-yourself)。

### 自行选择 TTL

你可以为任一分桶设置 TTL。每个控制项接受 `5m` 或 `1h`，Claude Code 会忽略任何其他值。

* **主对话**：[`promptCacheTtl`](https://code.claude.com/docs/en/settings-reference#promptcachettl) 设置，或 `CLAUDE_CODE_PROMPT_CACHE_TTL` [环境变量](https://code.claude.com/docs/en/env-vars.md)
* **其他所有请求**：[`subagentPromptCacheTtl`](https://code.claude.com/docs/en/settings-reference#subagentpromptcachettl) 设置，或 `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` 环境变量

两个设置和两个环境变量都需要 Claude Code v2.1.242 或更高版本。如果你用 API 密钥登录或使用云服务商，请把 `promptCacheTtl` 设为 `1h`，以给主对话一小时缓存。在你也为其他分桶选择 TTL 之前，其外的请求保持五分钟默认值。

当多个控制项适用时，Claude Code 按以下顺序取第一个匹配：

1. `FORCE_PROMPT_CACHING_5M=1`，为两个分桶强制五分钟
2. 该分桶的环境变量
3. 该分桶的设置
4. 对于子代理的请求，子代理 [`experimental` frontmatter 字段](https://code.claude.com/docs/en/sub-agents#supported-frontmatter-fields)中的 `cacheTtl` 值，需要 Claude Code v2.1.248 或更高版本。当你的 Claude 订阅正在使用用量额度时，Claude Code 会忽略其中的 `1h`
5. `ENABLE_PROMPT_CACHING_1H=1`，为两个分桶请求一小时
6. 请求所属分桶的[默认值](#which-ttl-each-request-gets)

当你在调试缓存行为、比较两种 TTL，或覆盖[托管设置（managed settings）](https://code.claude.com/docs/en/managed-settings.md)中设置的较长 TTL 时，设置 `FORCE_PROMPT_CACHING_5M=1`。

要确认你的主对话缓存写入使用了哪个 TTL，运行 `claude -p "hello" --output-format json` 并读取结果中的 `usage.cache_creation`。Claude Code 将一小时缓存写入报告在 `ephemeral_1h_input_tokens` 下，将五分钟缓存写入报告在 `ephemeral_5m_input_tokens` 下。

要通过网关或在 Amazon Bedrock 上获得一小时 TTL：

* **用 `ANTHROPIC_BASE_URL` 设置的 LLM 网关**：一小时请求的一部分在 `anthropic-beta` 头中传输，因此配置网关[原样转发该头](https://code.claude.com/docs/en/llm-gateway-protocol.md#request-headers)
* **[Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)**：请管理员在[网关策略](https://code.claude.com/docs/en/claude-apps-gateway-config.md#one-hour-prompt-cache)中请求一小时 TTL
* **Amazon Bedrock**：提示缓存支持、可缓存前缀的最小长度以及一小时 TTL 的可用性都因模型而异。如果缓存 token 数保持为零，请查看 Amazon Bedrock 文档中的[支持的模型、区域和限制](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html#prompt-caching-models)。

## 缓存作用域

在 Claude Code 中，缓存实际上限定在一台机器和一个目录内。系统提示词嵌入你的自动记忆路径，对话开头会公布工作目录、平台、shell 和操作系统版本。因此，位于不同目录的两个会话会构建不同的前缀，无法命中彼此的缓存。

* 你在同一目录中并行运行的会话构建匹配的前缀，可以读取彼此的缓存。
* 顺序运行的会话只有在启动时获取的 git 状态快照匹配时才共享前缀，因为每个对话还携带该快照中的分支和最近的提交。

底层的 API 缓存范围更广。缓存在组织之间相互隔离，在某些提供商上还[在组织的不同工作区之间隔离](https://platform.claude.com/docs/en/build-with-claude/prompt-caching#cache-storage-and-sharing)。在这些边界之内，两个请求只有在模型、[速度](#turning-on-fast-mode)和前缀都匹配时才共享缓存。

对于运行大量自动化进程的 Agent SDK 调用方，参见[改善跨用户和机器的提示缓存](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts.md#improve-prompt-caching-across-users-and-machines)，把自动记忆位置从系统提示词中移出。

## 检查缓存性能

缓存性能表现为 API 在每个响应中报告的两种 token 计数。实时观察它们最直接的方式是读取 `current_usage` 对象的[状态栏脚本（statusline script）](https://code.claude.com/docs/en/statusline.md)：

| 字段 | 含义 |
| - | - |
| `cache_creation_input_tokens` | 本轮写入缓存的 token，按缓存写入费率计费 |
| `cache_read_input_tokens` | 本轮从缓存提供的 token，按模型的[缓存 token 费率](https://platform.claude.com/docs/en/about-claude/pricing)计费，低于标准输入费率 |

读取与创建之比高意味着缓存工作良好。如果创建数一轮又一轮保持高位，说明你的前缀中有东西在变化。[使缓存失效的操作](#actions-that-invalidate-the-cache)一节列出了常见原因。

要获得每个会话的摘要，运行 `/usage`。在主对话的第一次响应之后，Claude Code 会在 Session 块中添加一行 [`Prompt cache (main)`](https://code.claude.com/docs/en/costs#prompt-cache-statistics)，显示该会话的命中率、未命中次数以及缓存当前是否热。状态栏脚本可以从 [`prompt_cache` 对象](https://code.claude.com/docs/en/statusline#prompt-cache-fields)读取相同的数字。两者都需要 Claude Code v2.1.251 或更高版本。

`Prompt cache (main)` 行还会在 Claude Code 能识别时指出上一次未命中的可能原因，例如 `likely cause: tool definitions changed`。可能原因文本需要 Claude Code v2.1.260 或更高版本。

要在组织范围内获得可见性，OpenTelemetry 导出器会按用户和会话报告缓存读取和创建 token。指标和事件属性参考参见[监控用量](https://code.claude.com/docs/en/monitoring-usage.md)。

### 在 VS Code 中检查提示缓存

在 [VS Code 扩展](https://code.claude.com/docs/en/vs-code.md)中，聊天面板的提示框会跟踪提示缓存还剩多少时间。

**提示缓存时钟**：提示框中的一个时钟图标估算对话的[提示缓存](#how-the-cache-is-organized)在过期前还剩多少时间。它从缓存的五分钟或一小时[生存时间](#cache-lifetime)开始倒计时，每个使用缓存的响应都会重新开始倒计时。除压缩外，[使缓存失效的操作](#actions-that-invalidate-the-cache)不会重置该时钟。

你在倒计时中看到剩余分钟数的位置取决于 **New Look** 设置：

* 关闭 [**New Look** 设置](https://code.claude.com/docs/en/vs-code-settings.md#turn-the-new-look-on-or-off)时，图标在倒计时期间显示剩余分钟数，例如 **12m**。
* 开启 **New Look** 设置时，图标在倒计时期间保持隐藏，因此将鼠标悬停在提示框中的模型名称上才能看到剩余分钟数。在你更改模型、努力等级、思考或快速模式之后，倒计时继续，但要等到下一次响应你才能看到分钟数。

当倒计时结束时，或对话刚被[压缩](#compacting-the-conversation)之后，你会看到图标不带分钟数，直到下一次响应。倒计时结束后，缓存可能已过期，因此对你下一条消息的响应在缓存重建期间可能更慢、更昂贵。如果五分钟生存时间持续在你的消息之间耗尽，参见[自行选择 TTL](#choose-the-ttl-yourself)。

## 子代理与缓存

[子代理](https://code.claude.com/docs/en/sub-agents.md)用自己独立的系统提示词和工具集开始自己的对话，与父对话分离。它的第一个请求不读取父对话的缓存，因为两个前缀不同，它会在自己的各轮次中预热自己的缓存。子代理不在主对话的 [TTL 分桶](#which-ttl-each-request-gets)内，因此即使在订阅上它们也获得五分钟，直到你[选择更长的时间](#choose-the-ttl-yourself)。

父对话的缓存不受影响。从父对话的角度看，子代理的调用和结果追加到对话中，保持父对话的前缀不变。

相比之下，[分支（fork）](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)精确继承父对话的系统提示词、工具和对话历史，因此其第一个请求会读取父对话的缓存。

其他请求也可以读取较早请求所缓存的前缀：

* **会话副本**：你[用 `/fork` 复制](https://code.claude.com/docs/en/agent-view#copy-the-session-with-%2Ffork)的会话在复制后的对话末尾以一条消息接收其隔离指令，因此原对话构建的缓存保持不变。
* **压缩**：[压缩对话](#compacting-the-conversation)中描述的摘要调用使用相同的前缀共享方式。
* **恢复的子代理**：当 Claude [恢复子代理](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)时，恢复运行的首个请求可以读取原始运行预热的缓存。
* **工作流扇出（workflow fan-out）**：在同前缀代理的[工作流扇出](https://code.claude.com/docs/en/workflows.md#prompt-caching-in-a-fan-out)中，Claude Code 默认把除第一个之外的所有代理最多保持 5 秒，以便它们的首个请求可以读取第一个代理缓存的前缀。

## 禁用提示缓存

在调试特定模型或提供商的缓存行为时，禁用缓存偶尔有用。要关闭它，把以下环境变量之一设为 `1`：

| 变量 | 效果 |
| - | - |
| `DISABLE_PROMPT_CACHING` | 对所有模型禁用 |
| `DISABLE_PROMPT_CACHING_HAIKU` | 对默认 Haiku 模型禁用 |
| `DISABLE_PROMPT_CACHING_SONNET` | 对默认 Sonnet 模型禁用 |
| `DISABLE_PROMPT_CACHING_OPUS` | 对默认 Opus 模型禁用 |
| `DISABLE_PROMPT_CACHING_FABLE` | 仅对 Fable 禁用 |

`DISABLE_PROMPT_CACHING_HAIKU` 变量适用于默认 Haiku 模型，即 `haiku` 别名解析到的模型。它会在该模型运行的任何地方禁用缓存，包括当它是你的主模型时的主对话。覆盖主对话需要 Claude Code v2.1.283 或更高版本。

你固定为其他 Haiku 版本作为主模型时，该模型保持缓存；设置 `DISABLE_PROMPT_CACHING` 才能为它禁用缓存。

`DISABLE_PROMPT_CACHING_SONNET` 和 `DISABLE_PROMPT_CACHING_OPUS` 各自适用于 `sonnet` 或 `opus` 别名解析到的模型。如果你把任何其他 Sonnet 或 Opus 模型 ID 设为主模型，该模型保持缓存。例如，当 `sonnet` 解析为 `claude-sonnet-5-5` 时，使用 `claude-sonnet-5` 的会话保持缓存。要为该模型禁用缓存，设置 `DISABLE_PROMPT_CACHING`。

要在组织范围内设置缓存策略，把以上任一变量或 [TTL 变量](#cache-lifetime)放入[托管设置](https://code.claude.com/docs/en/managed-settings.md)的 `env` 块中。正常使用时，保持缓存开启。

## 相关资源

* [从构建 Claude Code 中得到的经验：提示缓存就是一切](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything)：Plan 模式、延迟工具加载和压缩的设计理念
* [探索上下文窗口](https://code.claude.com/docs/en/context-window.md)：什么内容何时加载进上下文
* [减少 token 用量](https://code.claude.com/docs/en/costs.md#reduce-token-usage)：管理上下文大小的缓存之外的策略
* [跟踪和降低成本](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md)：面向 Agent SDK 调用方的缓存 token 跟踪与 TTL 配置
* [提示缓存](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)：底层 API 机制、断点与定价
