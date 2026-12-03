---
title: "Pi 0.99.0 版本说明"
linkTitle: "0.99.0 版本说明"
date: 2026-09-29
originalTitle: "v0.99.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v0.99.0"
altUrls: ["https://pi.dev/changelog/releases/0.99.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v0.99.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v0.99.0 的新功能有五项：Codemode 与 MCP（内置扩展，`codemode` 工具在 QuickJS 沙箱中运行模型写的 JavaScript 并调用 Pi 的工具，另有 `tool_search`）、跟随终端调色板的 `system` 主题（成为默认）、`/login openai` 的 Sign in with ChatGPT、实验性的虚拟模型（`pi.registerVirtualModel()`）、分类器模型（Jev 分类器，以及任意 llama.cpp 模型）。其余新增包括扩展工具 API（`exposure`、`namespace`、`ctx.executeTool()` 等）、`defaultTools` 的 `+name`/`-name` 写法、Claude Sonnet 5.5 支持（自适应思考、1M 上下文窗口）。变更包括构建改用 TypeScript 7.0 和 ES2024 目标、`--no-extensions` 同时禁用内置扩展、`bash` 与 `powershell` 结构化结果最多保留 1 MiB 输出。另有大量修复，多项标为继承自上游。

**保留理由**：版本说明提供 Codemode、MCP、虚拟模型进入核心的具体日期（2026-09-29）与落地细节，可与「你们说过不做 MCP」的解释对照。

---

### 新功能

- **Codemode 与 MCP** — 连接 MCP 服务器，让模型运行可并行调用工具的 JavaScript。参见 [MCP 服务器](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/mcp.md) 和 [启用 codemode](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/cli.md#enable-codemode)。
- **system 主题** — Pi 的颜色现在默认来自终端自身的调色板。参见 [使用终端的颜色](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/themes.md#use-your-terminals-colors)。
- **Sign in with ChatGPT** — 通过 `/login openai` 在 OpenAI 提供方上使用 ChatGPT 订阅。参见 [交互式认证](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/providers.md#authenticate-interactively)。
- **虚拟模型** — 扩展可以把每个请求路由到不同的物理模型。参见 [虚拟模型](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/virtual-models.md)。
- **分类器模型** — 在 codemode 脚本中运行 Jev 分类器，或将任意 llama.cpp 模型用作分类器。参见 [codemode 如何工作](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/cli.md#how-codemode-works) 和 [分类](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/llama-cpp.md#classification)。

### 新增

- 新增 codemode、tool search 和 MCP 支持，作为内置扩展。`codemode` 工具在 QuickJS 沙箱中运行模型编写的 JavaScript，可调用 pi 的工具；通过 `defaultTools` 或 `--tools` 启用，用 `codemode.mode` 和 `codemode.inlineBudget` 配置。`tool_search` 查找未向模型声明的工具并将其声明出来。通过 stdio 或可流式 HTTP（streamable HTTP）、带 OAuth 的 MCP 服务器来自 `mcp.json`（全局，或在项目受信任后按项目）或 `pi.registerMcpServer()`，并通过 `/mcp` 和 `pi mcp add|remove|list|login|logout` 管理。参见 [MCP 服务器](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/mcp.md) 和 [启用 codemode](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/cli.md#enable-codemode)（[#10040](https://github.com/earendil-works/pi/issues/10040)）。
- 新增用于编排工具的扩展工具 API：`exposure`（`direct`、`model-only`、`codemode`、`deferred` 或 `hidden`）、`namespace`、`annotations`、带 `structuredContent` 的 `outputSchema`、`isError` 结果、`prepareLoadout()`，以及用于嵌套工具调用的 `ctx.executeTool()`；嵌套调用发出带 `parentToolCallId` 的事件，并作为有界的 `nestedCalls` 记录在发起调用的工具结果上。参见 [工具暴露](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/extensions.md#tool-exposure)。
- 新增警告：当某个扩展注册了同名的工具、命令或标志并替换内置扩展时给出提示（[#10174](https://github.com/earendil-works/pi/pull/10174)，由 [@cristinaponcela](https://github.com/cristinaponcela) 提交）。
- 新增实验性的虚拟模型：扩展用 `pi.registerVirtualModel()` 注册它们，并为每个请求选择一个物理模型和思考级别。页脚显示被路由到的模型，`/session` 按物理模型列出成本，`examples/extensions/jev-router.ts` 使用 Jev 分类器进行路由。参见 [虚拟模型](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/virtual-models.md)。
- 在 `/login` 中为 OpenAI 提供方新增 Sign in with ChatGPT，用 ChatGPT 订阅配合 OpenAI API。Pi 在全局设置中为这次登录保存一个稳定的 `deviceId`，并在缺陷报告中省略它。
- 新增 `system` 主题，现为默认主题；它从终端报告的前景颜色、背景颜色和 ANSI 调色板推导 pi 的颜色，并在终端于浅色与深色之间切换时重建颜色。参见 [使用终端的颜色](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/themes.md#use-your-terminals-colors)。
- 为主题文件新增 `#rgb`、`oklch()` 和 `okhsl()` 颜色以及可选的 `appearance` 字段，并为扩展新增 `theme.style()`、`theme.colors` 和 `theme.appearance`。参见 [主题](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/themes.md) 和 [TUI](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/tui.md)。
- 为每个 llama.cpp 聊天模型新增分类器模型，依据下一个 token 的标签概率作答。参见 [分类](https://github.com/earendil-works/pi/blob/v0.99.0/packages/coding-agent/docs/llama-cpp.md#classification)。
- 在 OpenRouter、Cloudflare Workers AI、Vercel AI Gateway 和 OpenCode Zen 上新增继承自上游的 Jev 分类器模型。
- 新增 `fullscreenWheelScrollLines` 设置以及 `/settings` 中对应的条目，用于全屏鼠标滚轮滚动。默认值 `"auto"` 会在本地 macOS 终端之外加速快速滚轮（[#9758](https://github.com/earendil-works/pi/issues/9758)）。
- 为成功的 RPC `prompt`、`steer` 和 `follow_up` 响应、`AgentSession.steer()`/`followUp()` 以及 `RpcClient.prompt()`/`steer()`/`followUp()` 新增按输入区分的 disposition（处置结果）；`RpcClient.prompt()` 还接受 `streamingBehavior`（[#9098](https://github.com/earendil-works/pi/issues/9098)、[#9803](https://github.com/earendil-works/pi/issues/9803)）。
- 为 `ModelRuntime` 新增图像生成：`generateImages()`，其认证由运行时解析（存储的凭据、OAuth、运行时 API 密钥、`models.json` 头），另增 `getModelsOfType()`、`getModelOfType()`、`getAvailableOfType()`、`getAllModels()` 和 `getAllAvailable()`。OpenRouter 图像模型列在 `openrouter` 提供方下并共用其凭据；同一个上游 ID 可以分别有聊天条目和图像条目。不带模型列表的 `models.json` 提供方和扩展注册保留内置图像生成。扩展模型列表可以包含带操作实现的判别式聊天、图像和分类器条目；一旦提供，它们会在所有操作上取代提供方目录。面向聊天的读取（`getModels()`、`getAvailableSnapshot()`、模型选择器）不变。
- 为 `ModelRuntime` 新增分类器支持，包括 `classify()`、分类器模型访问器、运行时解析的认证，以及内置的 TypeSafe `jev-latest` 模型。
- 为 pi.dev 模型目录请求新增 `types=chat,image,classifier`，使远程刷新叠加所有受支持的模型类型；未知模型类型的条目会被忽略。
- 新增 `provider_stream_event` 扩展事件，用于在规范化之前观察已解析的提供方事件，并提供可选的 `/debug-provider` 示例查看器（[#9784](https://github.com/earendil-works/pi/issues/9784)、[#9901](https://github.com/earendil-works/pi/pull/9901)，由 [@davidbrai](https://github.com/davidbrai) 提交）。
- 为标记为 `display: false` 的自定义消息在 HTML 导出中新增显示/隐藏切换（`H`）。消息默认仍然隐藏，也可以从侧边栏显示（[#8896](https://github.com/earendil-works/pi/issues/8896)、[#10020](https://github.com/earendil-works/pi/pull/10020)，由 [@rwachtler](https://github.com/rwachtler) 提交）。
- 为 Anthropic 新增继承自上游的 Claude Sonnet 5.5 支持，具备自适应思考和 1M 上下文窗口。
- 在 `pi config` 中新增「内置」区域，可全局或按项目禁用内置的 `mcp`、`llama.cpp`、`codemode` 和 `tool-search` 扩展，并以 `-builtin:<name>` 的形式保存在 `extensions` 设置中。SDK 内联扩展通过 `builtin: true` 选择加入。
- 为 `defaultTools` 设置新增 `+name` 和 `-name` 条目，可在不重复默认值的情况下添加或移除工具，例如 `"defaultTools": ["+codemode"]`。这种形式的项目条目会叠加在用户设置之上。文档说明了如何在不使用 MCP 的情况下启用 `codemode`，以及如何在 codemode 脚本中使用 Jev 等分类器模型。
- 将 codemode `models.classify()` 调用的 token 用量和成本加入 codemode 工具结果，使其计入会话成本；codemode 结果会显示每次调用的成本。

### 变更

- 构建从 TypeScript 原生预览版切换到 TypeScript 7.0，目标为 ES2024，并用 Node 内置的类型剥离替代 `tsx` 以从源码运行（[#9965](https://github.com/earendil-works/pi/issues/9965)）。
- 从启动横幅中移除 `[Themes]` 区域。自定义主题仍可在 `/settings` 中使用，主题冲突仍会报告。
- 启动标题改为显示 pi 标志和版本，而不是应用名称。
- 内置的 `dark` 和 `light` 主题改为修订后的 pi 颜色，以 OKHSL 书写。
- 浅色/深色终端检测改为先使用报告的背景颜色，再使用终端的浅色/深色报告，最后使用 `COLORFGBG`。首次设置不再显示检测到的外观。
- 将继承自上游的 OpenAI Codex 提供方重命名为 "OpenAI Codex (legacy)"；OpenAI 提供方上的 Sign in with ChatGPT 取代了它。
- 修改继承自上游的终端检测，把 `TERM=*-direct` 视为真彩色。
- 内置扩展和工具在错误、诊断、RPC 源信息和缺陷报告中命名为 `builtin:<name>`（例如 `builtin:mcp` 和 `builtin:read`），而不再是 `<inline:name>` 和 `<builtin:name>`。它们的斜杠命令不再带有 `[t]` 自动补全标签。
- `--no-extensions` 也会禁用内置扩展，包括 llama.cpp 提供方。可用 `-e builtin:<name>` 显式加载一个，例如 `pi -ne -e builtin:mcp`。
- 没有自定义调用渲染器的工具调用（包括直接的 MCP 工具调用）现在会显示其参数：折叠时在标题行以 `key=value` 对显示，展开时每个参数一行 `key: value`。MCP 调用标题为 `server/tool`，其结果折叠为 5 行。
- `bash` 和 `powershell` 的结构化结果（codemode 脚本接收的结果）现在最多保留 1 MiB 输出，而不是面向模型的 2000 行或 50KB，并新增 `truncated` 和 `full_output_path`。更长的输出保留开头和结尾各 512 KiB。空输出为 `""`，而不是 `(no output)`。

### 修复

- 修复 X11 剪贴板文本在剪贴板所有者接受未声明的图像目标时被误判为图像的问题（[#9786](https://github.com/earendil-works/pi/issues/9786)）。
- 阻止受管理的 git 包自动安装 Pi 对等依赖，并为在 `dependencies` 中列出宿主提供模块的扩展包新增警告（[#9863](https://github.com/earendil-works/pi/issues/9863)）。
- 修复用 `-e` 加载的固定 git 扩展在 ref 变化后仍继续使用首次下载的提交的问题（[#9982](https://github.com/earendil-works/pi/issues/9982)）。
- 修复 `RpcClient` 在某个监听器处理事件时取消订阅会导致跳过下一个事件监听器、进而可能使 `collectEvents()` 之后的 `waitForIdle()` 超时的问题（[#9990](https://github.com/earendil-works/pi/issues/9990)）。
- 修复当模型为省略的 `offset` 和 `limit` 发送 `null` 时，整文件 `read` 调用被渲染为 `:1` 的问题（[#9996](https://github.com/earendil-works/pi/issues/9996)）。
- 修复在首次助手响应之前退出 pi 时新会话丢失的问题。现在会在发送第一条用户消息时创建会话文件（[#10000](https://github.com/earendil-works/pi/issues/10000)）。
- 修复未加载的 llama.cpp 自动加载预设用 GGUF 训练上下文覆盖已缓存的运行时上下文窗口的问题（[#10077](https://github.com/earendil-works/pi/issues/10077)、[#10158](https://github.com/earendil-works/pi/pull/10158)，由 [@cristinaponcela](https://github.com/cristinaponcela) 提交）。
- 修复自定义主题忽略 `terminal.trueColor` 和其他终端能力覆盖、以 256 色渲染的问题（[#9973](https://github.com/earendil-works/pi/issues/9973)、[#10039](https://github.com/earendil-works/pi/pull/10039)，由 [@christianklotz](https://github.com/christianklotz) 提交）。
- 修复粘贴在 Finder 中复制的文件时插入文件图标图像而不是文件路径的问题；路径在 bash 模式下会加引号（[#9999](https://github.com/earendil-works/pi/issues/9999)、[#10136](https://github.com/earendil-works/pi/pull/10136)，由 [@christianklotz](https://github.com/christianklotz) 提交）。
- 修复启动标题、已加载资源和聊天通知在主题更改后仍保留旧颜色的问题。
- 修复 Fireworks 默认模型指向已移除的 Kimi K2.6 模型的问题；现在默认为 Kimi K3。
- 修复 OpenCode Go 默认模型指向已移除的 Kimi K2.6 模型的问题；现在默认为 Kimi K3。
- 修复 Together 默认模型指向已移除的 Kimi K2.6 模型的问题；现在默认为 Kimi K3。
- 降低长会话流式传输和预览主题时的 CPU 占用：页脚缓存会话用量总计，折叠的 bash 结果缓存其预览，`sanitizeBinaryOutput()` 不再把输出拆成逐字符数组。
- 修复通过 `ctx.executeTool()` 调用的工具（例如从 codemode 脚本调用）的用量从会话成本中丢失的问题；现在它会加入发起调用的工具的结果用量。
- 修复当已加载的技能名称不包含 `skill` 中的字母时，继承自上游的 `/skill` 自动补全显示为空的问题（[#9944](https://github.com/earendil-works/pi/issues/9944)）。
- 修复在打开 `(`、`[`、`{`、`<` 或反引号等包装符后，继承自上游的路径补全和 `@` 补全不工作的问题。
- 修复使用 Kitty 图形协议的终端中继承自上游的图像被拉伸的问题（[#8938](https://github.com/earendil-works/pi/issues/8938)、[#9957](https://github.com/earendil-works/pi/pull/9957)，由 [@rwachtler](https://github.com/rwachtler) 提交）。
- 修复扩展在关闭期间关闭覆盖层时，继承自上游的 shell 光标在退出后仍保持隐藏的问题（[#10026](https://github.com/earendil-works/pi/issues/10026)）。
- 修复在 `/settings` 子菜单中点击鼠标将其关闭后，继承自上游的键盘输入丢失的问题。
- 修复通过 Vercel AI Gateway 写入的继承自上游的 Anthropic 1 小时缓存被按 5 分钟费率计价的问题（[#9210](https://github.com/earendil-works/pi/issues/9210)）。
- 修复在 OpenAI 兼容 API 上直接调用 `stream()`/`complete()` 时，继承自上游的模型级 `samplingParams` 被丢弃的问题（[#9506](https://github.com/earendil-works/pi/issues/9506)）。
- 修复继承自上游的 Mistral GLM 请求在空内容增量之后以 "Expected at most one leading ThinkChunk" 失败的问题（[#9674](https://github.com/earendil-works/pi/issues/9674)）。
- 修复继承自上游的 OpenAI Fast 模式请求按标准费率计价的问题（[#10034](https://github.com/earendil-works/pi/issues/10034)）。
- 修复继承自上游的 Mistral 推理模型忽略所请求思考级别的问题（[#9678](https://github.com/earendil-works/pi/issues/9678)）。
- 修复继承自上游的 OpenCode Zen 和 OpenCode Go `qwen3.8-flash` 思考在后续回合被当作纯文本重放的问题（[#10047](https://github.com/earendil-works/pi/issues/10047)）。
- 修复来自省略 `output_index` 的服务器（如 llama.cpp）的继承自上游 OpenAI Responses 流出现工具调用错乱的问题；这类流现在会以错误结束（[#9974](https://github.com/earendil-works/pi/issues/9974)）。
- 修复继承自上游的 Anthropic 和 OpenAI Codex 浏览器登录在提供方带着授权错误重定向后无限等待的问题，以及 Anthropic 登录在其回调端口被占用时失败的问题。
- 修复继承自上游的 GitHub Copilot Claude Opus 5.5 在上游模型元数据不完整时提供不支持的思考级别的问题。
