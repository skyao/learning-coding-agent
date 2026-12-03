---
title: "Pi 1.2.0 版本说明"
linkTitle: "1.2.0 版本说明"
date: 2026-10-12
originalTitle: "v1.2.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.2.0"
altUrls: ["https://pi.dev/changelog/releases/1.2.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.2.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.2.0 的新功能有：OpenRouter 按密钥列出可用模型（含该密钥的上下文大小、最大输出与价格，并可离线使用）、为 `settings.json`、`models.json`、键位与主题发布配置 schema（`https://pi.dev/schemas/*.schema.json`）、`PI_CLIPBOARD_OSC52=1` 用 OSC 52 把复制内容送到远程客户端剪贴板、codemode 工具声明以 `@` 标签展示整数、范围、默认值等输入约束，以及 `before_agent_start` 对 `pi.sendMessage(..., { triggerTurn: true })` 触发的运行也生效。破坏性变更有四项：主题 schema 迁到 `theme.schema.json` 且启动时即校验，需更新引用、把可复用颜色放入 `vars` 并移除不支持的元数据；`BeforeAgentStartEvent` 变为按 `messageType` 区分的联合类型，只处理用户提示的处理器须检查 `event.messageType === "user"`；运行启动期间会话视为忙碌，`ctx.isIdle()` 为 false，`pi.sendUserMessage()` 需要 `deliverAs`；`pi mcp list --json` 改为报告 `resources: true`。另有工具定义新增 `reachesTools`、命名空间新增 `aliases`，`serializeConversation()` 不再包含 thinking 块以避免摘要请求超出上下文，修复了额外系统提示段在首次工具调用后被移除而两次破坏 prompt cache 的问题，以及 `-p` 模式遇到输出被截断时退出码改为 1。

**保留理由**：展示扩展事件生命周期与并发语义的破坏性调整、工具间可达性声明、compaction 序列化策略以及 prompt cache 稳定性修复。

---

### 新功能

- **按密钥的 OpenRouter 模型列表**：使用 OpenRouter 密钥时，Pi 只列出该密钥可以使用的模型，并显示该密钥的上下文大小、最大输出和价格，包括在 `models.json` 中设置的区域端点。见 [OpenRouter](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/providers.md#openrouter)。
- **已发布的配置 schema**：在 `settings.json`、`models.json`、键位绑定和主题中添加 `$schema`，以获得编辑器校验和补全。见 [Settings](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/settings.md)、[Models](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/models.md)、[Keybindings](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/keybindings.md) 和 [Themes](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/themes.md)。
- **剪贴板复制可跨越远程会话**：当 Pi 无法检测到远程会话时（例如从另一台机器接入的 multiplexer），`PI_CLIPBOARD_OSC52=1` 会把复制的文本发送到远程客户端的剪贴板。见 [Pi Process Configuration](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/environment-variables.md#pi-process-configuration)。
- **Codemode 改进**：工具声明会显示输入约束，例如整数、最小值/最大值和默认值，codemode 行会显示已用时间和总时间。见 [Codemode](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/codemode.md)。
- **扩展触发的运行也走 `before_agent_start`**：由 `pi.sendMessage(..., { triggerTurn: true })` 启动的运行会经过与提示词相同的设置流程。见 [Events and concurrency](https://github.com/earendil-works/pi/blob/v1.2.0/packages/coding-agent/docs/extensions.md#events-and-concurrency)。

### 破坏性变更

- 在 `https://pi.dev/schemas/*.schema.json` 发布了为 models、settings、键位绑定和主题生成的配置 schema。主题 schema 移到 `https://pi.dev/schemas/theme.schema.json`；启动时加载的主题现在会获得与之后重新加载时相同的 schema 校验。请更新主题的 `$schema` 引用，把可复用的颜色定义在 `vars` 下，并移除不支持的元数据（[#9880](https://github.com/earendil-works/pi/pull/9880)、[#10751](https://github.com/earendil-works/pi/pull/10751) 由 [@christianklotz](https://github.com/christianklotz)）
- 更改了 `before_agent_start`，使其在空闲时由 `pi.sendMessage(..., { triggerTurn: true })` 启动的运行中也会触发。`BeforeAgentStartEvent` 现在按 `messageType` 成为联合类型：`"user"` 事件带有 `prompt` 和 `images`，`"custom"` 事件带有启动的 `message` 且没有 `prompt`。处理器返回的消息会加入两种运行；待处理的 `deliverAs: "nextTurn"` 消息会随 custom-message 运行一起投递。只应作用于用户提示词的处理器必须检查 `event.messageType === "user"`（[#10267](https://github.com/earendil-works/pi/issues/10267)、[#5581](https://github.com/earendil-works/pi/issues/5581)、[#10739](https://github.com/earendil-works/pi/pull/10739) 由 [@davidbrai](https://github.com/davidbrai)）
- 更改了会话，使其在运行启动期间计为忙碌，包括在 `before_agent_start` 处理器执行期间：`ctx.isIdle()` 为 false，`pi.sendMessage()` 会排队进入正在启动的运行，而不是启动第二个因「Agent is already processing」（译注：意为「智能体正在处理中」）而失败的运行，`pi.sendUserMessage()` 需要 `deliverAs`，期间请求的中止会在运行启动后中止该运行（[#10739](https://github.com/earendil-works/pi/pull/10739) 由 [@davidbrai](https://github.com/davidbrai)）
- 更改了 `pi mcp list --json`，对提供资源的服务器报告 `resources: true`，而不再报告 `resources` 和 `resourceTemplates` 的计数；Pi 在连接时不再列出资源（[#10526](https://github.com/earendil-works/pi/issues/10526)）

### 新增

- 在工具定义中新增 `reachesTools`，使能触达其他工具的工具（例如 `codemode` 和 `tool_search`）可以声明一次调用可能触达哪些工具；MCP 扩展用它来等待调用所需的服务器，并决定替换后的 `codemode` 或 `tool_search` 工具能否触达 MCP 工具
- 为工具命名空间新增 `aliases`；codemode 的 `describeNamespace()` 和 `searchTools()` 的 `namespace` 选项会匹配它们，MCP 命名空间使用服务器名
- 新增按密钥的 OpenRouter 模型列表：使用 OpenRouter 密钥时，Pi 只列出该密钥可以使用的聊天模型，并显示该密钥的上下文大小、最大输出和价格，包括作为 base URL 设置在 `models.json` 中的 guardrails 和区域端点。该列表会被保存，并在离线时使用（[#10353](https://github.com/earendil-works/pi/issues/10353)、[#10672](https://github.com/earendil-works/pi/pull/10672) 由 [@davidbrai](https://github.com/davidbrai)）
- 新增 `PI_CLIPBOARD_OSC52=1`，在写入本地剪贴板之后用 OSC 52 把复制的文本发送到终端，这样当 Pi 无法检测到远程会话时（例如从另一台机器接入的 multiplexer 或远程 IDE 守护进程），复制的内容能到达远程客户端的剪贴板（[#10826](https://github.com/earendil-works/pi/issues/10826)、[#10835](https://github.com/earendil-works/pi/issues/10835)、[#10114](https://github.com/earendil-works/pi/issues/10114)）
- 在 codemode 工具行中新增脚本运行时的已用时间，以及完成后的总时间，与 bash 行类似（[#10708](https://github.com/earendil-works/pi/issues/10708)）

### 变更

- 更改了 `showHardwareCursor` 设置，使其只使用终端光标，而不再同时绘制 Pi 的反色光标
- 更改了 codemode 工具声明，将整数、最小值/最大值、长度、pattern 和默认值等输入约束以 `@` 标签显示在属性注释上，这样脚本无需工具在描述中重复这些约束就能看到它们（[#10707](https://github.com/earendil-works/pi/issues/10707)）
- 更改了 MCP 工具的 codemode 声明，明确写出结果类型（`content`、`structuredContent`、`isError`），而不再引用 `CallToolResult<T>`——`describeTool()`、`searchTools()` 和 `ALL_TOOLS` 显示它时并没有定义它；codemode 描述不再包含共享的 MCP 类型
- 更改了 `serializeConversation()`（用于压缩、分支摘要、bug 报告），使其省略 thinking 块；重放的 thinking 往往不在当前上下文中，因此包含它可能使摘要请求比它所摘要的上下文更大而失败

### 修复

- 修复了 codemode 忽略不是脚本第一行的 `// @options:` 行的问题，该问题会导致脚本在没有所请求的 `timeout_ms` 的情况下运行；现在调用会在脚本运行前以错误失败（[#10631](https://github.com/earendil-works/pi/issues/10631)）
- 修复了 Mistral 流在请求超时后于生成中途（例如长时间的 thinking 期间）被中止的问题；超时现在只适用于等待响应头（[#10609](https://github.com/earendil-works/pi/issues/10609)）
- 修复了嵌套在主仓库内的 git worktree 中符号链接的 `AGENTS.md` 导致不加载任何项目上下文文件的问题（[#10681](https://github.com/earendil-works/pi/issues/10681)）
- 修复了 code mode 工具描述声称每次失败的调用都会 reject 的问题；声明了输出 schema 的工具在失败时也会以其值 resolve（例如退出码非零的 `bash`）
- 修复了由 `pi.sendMessage(..., { triggerTurn: true })` 启动的运行在首次工具调用后移除 `before_agent_start` 中添加的系统提示词段落的问题，该问题会在运行中途改变提示词，并在每次运行中两次破坏 provider 的提示词缓存（[#10267](https://github.com/earendil-works/pi/issues/10267)、[#10739](https://github.com/earendil-works/pi/pull/10739) 由 [@davidbrai](https://github.com/davidbrai)）
- 修复了 codemode 在脚本包含大量 `text()` 调用后阻塞进程数秒到数分钟的问题；拼接输出项原本是二次复杂度（[#10678](https://github.com/earendil-works/pi/issues/10678)）
- 修复了打印模式（`-p`）在最终响应因模型的输出 token 上限被截断时以 0 退出且不警告的问题；现在它会打印部分文本，向 stderr 写一条警告，并以 1 退出（[#10799](https://github.com/earendil-works/pi/issues/10799)）
- 修复了 `pi mcp login --help` 和 CLI 文档将 `--timeout` 描述为仅限制等待浏览器的问题；它限制整个登录过程（[#10636](https://github.com/earendil-works/pi/issues/10636)）
- 修复了 `extensions`、`skills`、`prompts` 和 `themes` 设置中 `!pattern`、`+path` 和 `-path` 条目的 `~` 不会展开的问题，导致像 `!~/skills/pdf` 这样的条目什么都匹配不到（[#10765](https://github.com/earendil-works/pi/issues/10765)）
- 修复了带有资源的 MCP 服务器在列出每个资源之前不注册任何工具的问题；Pi 在连接时不再列出资源，因此 `/mcp` 和 `pi mcp list` 会显示服务器提供资源，而不是对资源计数（[#10526](https://github.com/earendil-works/pi/issues/10526)）
- 修复了当服务器返回不是对象的结构化内容（数组、`null` 或原始值，MCP 2026-07-28 允许这些）时 MCP 工具调用失败的问题；没有输出 schema 的 MCP 工具，其 codemode 声明现在把 `structuredContent` 类型标为 `unknown` 而不是对象（[#10416](https://github.com/earendil-works/pi/issues/10416)）
- 修复了在 Windows 上读取或写入 `auth.json` 时，如果上一个锁文件夹仍在被删除，会以 `EPERM` 失败的问题；Pi 现在会短暂重试后再报告错误（[#10801](https://github.com/earendil-works/pi/issues/10801)）
- 修复了 `openrouter/auto` 等 OpenRouter 路由器模型显示每 100 万 token 成本为 -$1,000,000 的问题；OpenRouter 的负占位价格现在视为 0（[#10672](https://github.com/earendil-works/pi/pull/10672) 由 [@davidbrai](https://github.com/davidbrai)）
- 修复了当 provider 因语法大小、工具数量或联合类型限制而拒绝严格工具集时 Anthropic 请求失败的问题；Pi 现在会用非严格的 preferred tools 重试一次（[#10409](https://github.com/earendil-works/pi/issues/10409)）
- 修复了「The upstream provider returned an error」未被作为瞬时 provider 错误重试的问题（[#10842](https://github.com/earendil-works/pi/issues/10842)）
- 修复了获得焦点的全屏覆盖层阻止用鼠标滚轮滚动转录的问题（[#10769](https://github.com/earendil-works/pi/issues/10769)）
- 修复了分片的终端颜色回复把十六进制值泄漏到提示词中并打开外部编辑器的问题（相关报告：[#10256](https://github.com/earendil-works/pi/issues/10256)、[#10657](https://github.com/earendil-works/pi/issues/10657)）
- 修复了自 1.1.0 起内联图片在 Herdr 中不渲染的问题（[#10774](https://github.com/earendil-works/pi/pull/10774) 由 [@ogulcancelik](https://github.com/ogulcancelik)）
- 修复了命名带 Shift 符号（例如 `+` 或 `ctrl++`）的键位绑定在 Kitty 键盘协议或 modifyOtherKeys 下不匹配的问题（[#9880](https://github.com/earendil-works/pi/pull/9880) 由 [@christianklotz](https://github.com/christianklotz)）
- 修复了嵌入自定义编辑器的压缩状态指示器使用默认的柔和颜色，而不是像工作指示器那样使用编辑器边框或思考等级颜色的问题（[#10809](https://github.com/earendil-works/pi/issues/10809)、[#10810](https://github.com/earendil-works/pi/pull/10810) 由 [@Jay-Madden](https://github.com/Jay-Madden)）
- 修复了在等待 OAuth 刷新期间被取消或超时的 MCP 工具调用在刷新完成后仍被发送到服务器的问题（[#10598](https://github.com/earendil-works/pi/issues/10598)）
- 修复了 MCP OAuth 登录接受带有 `iss` 参数的授权响应的问题，该参数因未发现授权服务器元数据而无法校验；登录现在会以 issuer 不匹配失败。由 [@AizenvoltPrime](https://github.com/AizenvoltPrime) 报告
- 修复了在 Node 24 或 26 上通过 `node --watch` 运行 Pi 时 codemode 因桥接损坏错误而失败的问题（[#10725](https://github.com/earendil-works/pi/issues/10725)）

### 移除

- 移除了未发布的实验性 server、client 和 plugin 栈（`src/experimental`、`src/cli/experimental`）及其仅源码的 `./client` 和 `./experimental/plugin` 导出；这些都不是已发布包的一部分。它所使用的 `@earendil-works/pi-client`、`@earendil-works/pi-protocol` 和 `@earendil-works/pi-server` 包已被移除，不再发布
- 移除了对 `@earendil-works/chord` 的依赖
