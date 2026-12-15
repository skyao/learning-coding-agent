---
title: "解剖 OpenCode：开源编程智能体的完整架构分析"
linkTitle: "架构分析"
date: 2026-04-09
originalTitle: "Dissecting OpenCode: A Complete Architecture Analysis of an Open-Source AI Coding Agent"
sourceUrl: "https://zengineer.blog/blog/tech/opencode-architecture-deep-dive-en/"
altUrls: []
author: "LJ"
publisher: "zengineer.blog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 多智能体, 上下文工程]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；原文有中英两版，收英文版。删去文首语言切换与文末相关文章。分析针对 V1 时期的代码。

**内容摘要**：2026 年 4 月 9 日发布，基于逐层阅读 OpenCode 源码的架构分析。技术栈为 Bun 运行时、Turborepo、SolidJS、Vercel AI SDK v5、Drizzle + SQLite、Zod v4、Tauri v2；TUI 与 HTTP Server 运行在不同线程，经 RPC 通信、事件由 GlobalBus 转发。系统有 6 个内置智能体（build、plan、general、explore、compaction、title），差异来自权限规则集而非提示词，plan 直接不暴露写工具，智能体之间通过 task 工具递归委派，每层受各自规则集约束。工具层有 22 个以上内置工具，edit 工具按从严格到宽松 9 层匹配回退，工具按模型能力过滤（GPT 系用 apply_patch，其他用 edit 与 write）。核心循环是 `src/session/prompt.ts` 的 `SessionPrompt.loop()`，连续 3 次相同工具加相同输入触发 doom loop 警告，上下文过长由 compaction 智能体压缩历史；配置支持 7 层来源合并，bash 权限用 BashArity 细分（git 为 2，npm run 为 3）。

**保留理由**：逐层拆到具体文件、函数与常量（`SessionPrompt.loop()`、9 层 edit 回退、BashArity、7 层配置合并、64MB 缓存的 WAL），这类实现级细节官方文档与其他已收文章都没有。

---

解剖 OpenCode：开源 AI 编程智能体的完整架构分析

---

AI 编程智能体（AI Coding Agent）正在重新定义软件工程工作流。Claude Code、Cursor、Windsurf、Codex——这些工具都面临一个共同的核心问题：如何让 LLM 安全且有效地在真实代码库上操作。

这个问题远比表面看起来复杂。你需要一个能理解多个 AI Provider 的抽象层、精确的文件编辑策略、防止智能体失控运行的权限系统、管理长对话的记忆机制，以及把这一切串联起来的事件驱动架构。

[OpenCode](https://github.com/opencode-ai/opencode) 是一个开源 AI 编程智能体，提供 CLI/TUI、Web 和 Desktop 三种界面。它的源码是学习「如何从零构建生产级 AI Agent 系统」的优秀资源。本文基于对 OpenCode 源码的深度阅读，逐层解剖其架构，展示一个成熟的 AI 编程智能体内部是什么样子。

## 技术栈：现代但务实的选择

在深入架构之前，先看看 OpenCode 的技术选择。这些决定揭示了其设计哲学：

| 层 | 技术 | 设计意图 |
| --- | --- | --- |
| 运行时 | Bun | 启动速度、原生 SQLite 支持 |
| Monorepo | Turborepo | 多包协作 |
| UI | SolidJS | TUI 使用 @opentui/solid，Web 使用 Vite |
| AI SDK | Vercel AI SDK v5 | 为 25+ Provider 提供统一的流式接口 |
| ORM | Drizzle + SQLite | 轻量但类型安全的持久化 |
| 校验 | Zod v4 | 运行时 schema 校验 |
| 桌面端 | Tauri v2 | 轻量原生封装 |
| 类型检查 | tsgo | 实验性原生 TypeScript 编译器 |

几个值得注意的点：选择 Bun 而非 Node 主要是为了 `bun:sqlite` 原生绑定，去掉 better-sqlite3 之类的外部依赖。使用 SolidJS 而非 React 在 TUI 场景下很合理——细粒度响应式更新比 Virtual DOM diff 更合理。Vercel AI SDK v5 是整个 Provider 抽象的基石，我们稍后会展开说明。

## Monorepo 概览

```
packages/
├── opencode/     ← Core: CLI, TUI, Server, all business logic
├── app/          ← Web UI (SolidJS + Vite + Tailwind)
├── desktop/      ← Desktop app (Tauri v2, wraps app)
├── web/          ← Marketing/docs site (Astro + Starlight)
├── ui/           ← Shared SolidJS component library
├── sdk/js/       ← TypeScript SDK (auto-generated from OpenAPI spec)
├── plugin/       ← Plugin API
```

所有重要逻辑都在 `packages/opencode/src/` 中。这个包本身就是一个微型操作系统——有自己的 Agent 调度器、事件总线、权限系统、存储层和 HTTP Server。

## 启动流程：从命令行到 Agent 循环

理解一个系统最好的方式是追踪它的启动路径。

```
User inputs `opencode`
  │
  ├─ yargs parses command
  ├─ Middleware: log initialization, env vars, DB migration
  │
  └─ Default command: TuiThreadCommand
     │
     ├─ Spawns Worker Thread
     │   └─ Worker runs HTTP Server + event forwarding
     │
     ├─ Establishes RPC Client bridging main thread and Worker
     │
     └─ Starts SolidJS TUI rendering
```

这里有一个关键的架构决定：TUI 和 Server 运行在不同线程中。Worker 线程处理所有 I/O 密集型工作（LLM 流式输出、文件操作、MCP 连接），而 TUI 主线程只负责渲染和用户输入。它们通过 RPC 通信，事件通过 GlobalBus 从 Worker 转发到 TUI。

这种设计让 TUI 在 Agent 执行繁重工具调用时仍保持响应——在终端界面中，UI 卡顿尤其糟糕。

## Agent 系统：不只是提示词

OpenCode 定义了 6 个内置 Agent，每个都有清晰的职责边界：

| Agent | 角色 | 工具访问范围 |
| --- | --- | --- |
| build | 默认 Agent，负责构建和修改 | 几乎全部工具 |
| plan | 规划模式，只分析不行动 | 只读工具 + 规划文件编辑 |
| general | 通用子智能体 | 大多数工具 |
| explore | 快速代码探索 | 仅搜索相关工具 |
| compaction | 消息压缩（内部） | — |
| title | 标题生成（内部） | — |

每个 Agent 的核心差异不是提示词——而是权限规则集（Permission Ruleset），它决定 Agent 可以使用哪些工具。`plan` Agent 的巧妙之处在于：它不依赖提示词告诉 LLM「不要修改文件」——它只是从可用工具列表中移除写入类工具。LLM 看不到的工具，它就无法调用。

Agent 可以通过 `task` 工具相互委派。当 `build` Agent 需要搜索大量代码时，它可以启动一个 `explore` 子智能体在单独的 Session 中执行，然后把结果带回来。这种委派是递归的——子智能体也可以继续委派，但每一层都受各自权限规则集的约束。

### 动态组装系统提示词

不同的 Provider 和模型会收到不同的系统提示词：

```
Anthropic/Claude  → PROMPT_ANTHROPIC (includes todo support)
OpenAI GPT        → PROMPT_BEAST
GitHub Copilot    → PROMPT_CODEX
Google Gemini     → PROMPT_GEMINI
```

系统提示词会注入运行环境信息：工作目录、Git 状态、操作系统、当前日期。这些看似琐碎的上下文细节会显著影响 Agent 的行为质量——例如，知道自己位于 Git 仓库的哪个分支，能让 Agent 正确执行提交操作。

## 工具系统：Agent 的手和脚

工具是 Agent 与外部世界交互的唯一接口。OpenCode 的工具抽象设计得很优雅：

```
Tool.Info<Params, Metadata> = {
  id: string,
  init(ctx?) → {
    description: string,
    parameters: ZodType,          // Input schema defined with Zod
    execute(args, ctx) → {
      title: string,
      output: string,
      metadata: Metadata,         // Real-time UI update data
      attachments?: FilePart[],   // Images, PDFs, etc.
    }
  }
}
```

每个工具都是延迟初始化的——`init()` 只在首次使用时调用，因此启动速度不受工具数量影响。`metadata` 回调机制让工具能在执行期间实时更新 UI（例如 `bash` 工具流式输出命令执行进度），而不是只在完成时回报结果。

### 22+ 内置工具

核心文件操作：`bash`、`read`、`write`、`edit`、`apply_patch`

搜索与探索：`glob`、`grep`、`websearch`、`codesearch`、`webfetch`

智能体协作：`task`（委派子智能体）、`question`（询问用户）、`skill`（加载命令）

批处理与管理：`batch`（并行执行最多 25 个工具）、`todowrite`、`lsp`

### 模型感知的工具过滤

工具过滤逻辑会根据模型能力调整。例如 GPT 系列模型使用 `apply_patch`（一次应用多文件补丁），而其他模型使用 `edit` + `write`（逐文件精确编辑）。这不是任意偏好——而是因为不同模型在不同工具格式上的表现差异显著。

```
ToolRegistry.tools(model, agent)
  ├─ GPT series → apply_patch (not edit/write)
  ├─ Other models → edit/write (not apply_patch)
  └─ websearch/codesearch → require specific flag to enable
```

### Edit 工具：9 层回退匹配策略

`edit` 工具是工具系统中最精巧的部分。当 LLM 指定要替换的代码时，经常会有细微偏差——多一个空格、缺少缩进、转义字符不一致。OpenCode 依次使用 9 种不同的替换器，尽可能确保找到正确的匹配位置：

1. SimpleReplacer — 精确字符串匹配
2. LineTrimmedReplacer — 忽略行首行尾空白
3. BlockAnchorReplacer — 上下文锚点 + Levenshtein 距离
4. WhitespaceNormalizedReplacer — 规范化所有空白
5. IndentationFlexibleReplacer — 灵活的缩进匹配
6. EscapeNormalizedReplacer — 处理转义字符差异
7. TrimmedBoundaryReplacer — 边界裁剪
8. ContextAwareReplacer — 上下文感知匹配
9. MultiOccurrenceReplacer — 多处出现

这 9 种策略从严格到宽松排列。它先尝试精确匹配，失败后则逐步放宽条件。这解决了 AI 编程智能体的一个核心痛点：LLM 输出不是确定性的，但文件编辑必须精确。这种分层回退显著提高了 Agent 的编辑成功率，同时保持修改精度。

## 核心 Agent 循环：心脏跳动之处

整个系统中最重要的文件是 `src/session/prompt.ts` 中的 `SessionPrompt.loop()`。这是 Agent 的心跳——持续循环的周期，直到任务完成或被中断：

```
User input
  │
  ▼
SessionPrompt.prompt()
  ├─ Creates User Message
  │   ├─ Text prompt
  │   ├─ file:// URL → reads file
  │   ├─ data:// URL → base64 attachment
  │   └─ MCP resources
  │
  └─ SessionPrompt.loop()  ← Core loop
     │
     ├─ Resolves available tools (filtered by Agent + Model)
     ├─ Injects system reminders
     │
     ├─ LLM.stream() → Vercel AI SDK
     │   ├─ Assembles system prompt
     │   ├─ Formats conversation history
     │   └─ Starts streaming
     │
     ├─ Processes streaming events
     │   ├─ text-delta → updates text
     │   ├─ reasoning-delta → updates reasoning process
     │   ├─ tool-call → executes tool
     │   └─ finish-step → calculates cost, generates diff
     │
     └─ Checks completion condition
        ├─ No more tool calls → ends
        ├─ Needs compression → executes compaction
        └─ Continues to next loop iteration
```

每次循环迭代都是「LLM 思考 → 调用工具 → 得到结果 → 再思考」的周期。当 `finish !== "tool-calls"` 时循环终止——也就是说，当 LLM 决定不再调用任何工具时，任务就完成了。

### Doom Loop 检测

一个容易被忽视但至关重要的细节：处理器会跟踪工具调用历史。如果它检测到连续 3 次以上使用相同工具和相同输入，就会触发 doom loop 警告。这防止 Agent 陷入「尝试 → 失败 → 以完全相同的方式重试」的无限循环——这是每个 Agentic 系统都必须面对的问题。

### 消息压缩（Compaction）

长对话会超出模型的上下文窗口。OpenCode 的解决方案是在对话过长时使用专门的 `compaction` Agent 压缩历史消息。压缩后的内容以 `CompactionPart` 插入，替换原来的冗长历史。这让 Agent 能够处理任意长度的任务而不会因上下文限制而失败。

## Provider 系统：25+ 模型的统一抽象

OpenCode 支持超过 25 个 AI Provider——OpenAI、Anthropic、Google、Amazon Bedrock、GitHub Copilot、xAI、Mistral、Groq 等。这一切都建立在 Vercel AI SDK v5 的 `LanguageModelV2` 接口之上。

每个 Provider 都有特定的消息转换逻辑（`src/provider/transform.ts`），用于处理不同 API 之间的差异：

- Anthropic：过滤空字符串，清理空的文本/推理部分
- Mistral：强制工具调用 ID 为 9 个字符，修正消息顺序
- 缓存：为支持缓存的 Provider 标记系统消息和近期消息

默认温度值也因 Provider 而异——Qwen 使用 0.55，Claude 不设置（使用 API 默认值），Gemini 使用 1.0。这些细节决定了实际用户体验。

模型数据从 `models.dev` 获取，并带有三级回退机制：

1. 本地文件（`OPENCODE_MODELS_PATH`）
2. 编译时快照
3. 远程获取（每小时后台更新）

SDK 实例使用 xxHash32 缓存——相同的 provider + 设置组合只创建一个 SDK 实例，避免重复初始化开销。

## MCP 集成：扩展 Agent 的能力边界

[Model Context Protocol（MCP）](https://modelcontextprotocol.io/) 是连接 Agent 与外部工具服务器的标准协议。OpenCode 的 MCP 实现支持三种传输方式：

1. StreamableHTTPClientTransport — HTTP POST + SSE（优先尝试）
2. SSEClientTransport — 纯 SSE（回退）
3. Stdio — 标准输入/输出（本地工具）

MCP 工具会被转换为与内置工具相同的格式，因此 Agent 无法区分调用的是内置工具还是 MCP 工具。这种透明集成让可扩展性几乎不受限制——任何实现 MCP 协议的服务都可以被 Agent 使用。

OAuth 流程得到完全支持。当 MCP 服务器需要认证时，系统会显示认证 URL，引导用户完成授权，然后继续连接。

## 权限系统：信任但验证

让 AI 智能体在真实代码库上操作，安全性不能掉以轻心。OpenCode 的权限系统使用分层规则控制工具访问：

```
Evaluation order (later overrides earlier):
1. Default permissions
2. Agent-specific permissions
3. Session-specific permissions
4. Project-stored approval records
5. User settings
```

每条规则定义三种动作：`allow`、`deny`、`ask`（询问用户）。

Bash 工具有特殊的 `BashArity` 系统，为常见命令定义 token 数量，以实现更细粒度的控制。例如 `git` 的 arity 为 2，这意味着 `git push`（高风险）和 `git status`（低风险）可以有不同的权限规则。`npm run` 的 arity 为 3，允许分别控制 `npm run test` 与 `npm run deploy`。

这比简单的「允许/拒绝 bash」精细得多——它解决了一个真实问题：你希望 Agent 自由运行测试和检查 git 状态，但在推送代码或安装包之前先询问。

## 存储层：SQLite 的务实选择

整个系统的持久化都建立在 SQLite 之上，通过 Bun 的原生绑定和 Drizzle ORM 实现：

```
SessionTable ─┬─ MessageTable ─── PartTable
              ├─ TodoTable
              └─ PermissionTable
```

几个值得注意的设计选择：

WAL 模式 + 64MB 缓存：WAL（Write-Ahead Logging，预写日志）允许并发读写，搭配大缓存提升查询性能。

反规范化的 Part 表：`PartTable` 冗余存储 `session_id`——虽然它可以通过 `MessageTable` 推导出来，但直接存储它能让按 Session 查询 Part 显著更快。这是经典的「以空间换时间」权衡。

CASCADE 删除：所有外键都设置了级联删除。删除一个 Session 会自动清理所有关联的 Message、Part、Todo 和 Permission。

事务副作用系统：`Database.transaction()` 支持注册副作用，让事件发布等操作在事务提交后执行，避免出现事件已发布但事务最终回滚的不一致。

## 事件总线：事件驱动的神经系统

```
BusEvent.define(type, schema)  → Type-safe event definition
Bus.publish(def, props)        → Publish to current Instance + GlobalBus
Bus.subscribe(def, callback)   → Subscribe to specific events
```

事件从业务逻辑流向 UI 的路径：

```
Business Logic → Bus.publish()
  │
  ├─ Subscribers on current Instance
  │
  └─ GlobalBus → Worker Thread
     └─ RPC → TUI Process
        └─ SDKProvider → SyncProvider → UI re-renders
```

这种事件驱动架构意味着 UI 永远不需要轮询。任何状态变化——Session 创建、消息更新、工具执行进度、MCP 连接状态——都会通过事件立即推送给所有订阅者。

## 配置：七层设置合并

OpenCode 的配置系统支持 7 个来源，优先级从低到高：

1. 远程 `.well-known/opencode`（组织默认）
2. 全局 `~/.config/opencode/opencode.json`
3. `OPENCODE_CONFIG` 环境变量指定的文件
4. 项目 `./opencode.json`
5. `.opencode` 目录中的文件
6. `OPENCODE_CONFIG_CONTENT`（内联 JSON）
7. `/etc/opencode/opencode.json`（管理员，最高优先级）

配置格式使用 JSONC（带注释的 JSON），支持 `{env:VAR_NAME}` 环境变量替换和 `{file:path}` 文件内容引入。目录中的 `.md` 和 `.ts/.js` 文件会被动态扫描，自动加载为 Agent 定义、命令或插件。

## 代码风格：从约定看设计哲学

OpenCode 的代码约定反映了强烈的工程偏好：

- 命名空间导出：模块使用 `export namespace Foo { }` 而非顶层函数，保持清晰的模块边界
- 不解构：坚持使用点号表示法（`obj.prop`），保留对象的语义上下文
- const 优先于 let：使用三元运算符或提前返回而非重新赋值
- 不用 else：所有分支都用提前返回处理
- 避免 try/catch：偏好 `.catch()` 函数链式风格
- 避免 mock 测试：测试真实实现而非 mock

最后一点尤其值得深思。在一个如此依赖外部 API 的系统中，坚持不用 mock 意味着测试会面对真实的 LLM 调用和文件操作。这让测试更慢但更可靠——因为 mock 测试永远抓不住「Provider 的 API 响应格式变了」这样的真实世界问题。

## 结论：架构告诉了我们什么

回看 OpenCode 的整体架构，有几个设计决定尤其值得深思：

**分层回退胜过完美预测。** Edit 工具的 9 种匹配策略、Provider 的多级回退、配置的 7 层合并——都体现了同一个原则：在处理不确定性的系统中，优雅的回退比完美的预测更实用。

**约束就是安全。** Agent 的能力不由提示词定义，而由它能访问的工具定义。权限规则集从根本上约束了 Agent 的行动空间，比任何提示词工程都更可靠。

**事件驱动是黏合剂。** 在一个涉及 LLM 流式输出、工具执行、UI 更新和跨线程通信的系统中，事件总线是把一切绑定在一起的关键抽象。它让每个模块只需要知道「发生了什么」，而不需要知道「谁需要这个信息」。

**务实胜过炫技。** SQLite 胜过 PostgreSQL，Drizzle 胜过 Prisma，反规范化的 session\_id 胜过规范化的 JOIN——每个选择都偏向「这个场景下最简单有效的方案」，而不是「行业最佳实践」。

对于想理解 AI Agent 系统如何工作的开发者来说，OpenCode 的源码是最好的学习材料之一。它不是玩具项目——它是一个面对真实世界复杂性的生产级系统——而这种复杂性蕴含着最有价值的工程智慧。
