---
title: "Pi 1.5.0–1.5.2 版本说明"
linkTitle: "1.5.0–1.5.2 版本说明"
date: 2026-11-02
originalTitle: "v1.5.0, v1.5.1, v1.5.2"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.5.0"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.5.1", "https://github.com/earendil-works/pi/releases/tag/v1.5.2", "https://pi.dev/changelog/releases/1.5.0", "https://pi.dev/changelog/releases/1.5.1", "https://pi.dev/changelog/releases/1.5.2"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
updatedAt: "v1.5.2（2026-11-10）"
dateNote: "date 取 v1.5.0 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.5.0、v1.5.1、v1.5.2 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.5.0 的新功能有：扩展包更新后在下次启动显示更新日志（`pi.changelogPath`、`collapseChangelog`）、大型工具调用增量解析与渲染复用带来的更快流式输出、`PI_SELF_UPDATE_COMMAND`/`selfUpdateCommand` 自定义自更新、GPT-6.1 Terra。其破坏性变更是工具参数校验改用 `@earendil-works/pi-schema`：TypeBox 中超出 JSON Schema 的特性（`Type.Refine()`、`Type.BigInt()`、`Type.Undefined()`、codecs、`Format.Set()`）不再生效，纯 JSON Schema 工具（含 MCP 工具）获得与 TypeBox 工具相同的类型转换，校验失败信息格式随之改变。MCP OAuth 默认改用 `oauth.clientRegistration: "auto"`（支持则用 CIMD，否则动态注册），系统提示被精简，并移除原生 OS `sandbox/` 扩展示例，改推 Gondolin 示例或容器化指南。v1.5.1 的新功能有 `pi auth login/logout <provider>`、`cacheWarming` 默认改为 `"idle"`（空闲时最多 30 分钟保持缓存预热）、Anthropic 消息线程（只发送新消息、上下文变化时回退完整请求）、Mermaid 图表增强、GitHub Copilot 的 Microsoft-Decision-1 分类器；破坏性变更两项：自定义 `GrepOperations.readFile` 不再被调用（grep 改由 ripgrep 提供上下文行，远程搜索须覆盖 `execute()`），以及禁用所有工具时 OpenAI 兼容模型不再发送 `"tools": []`，需要时设 `compat.requiresToolsWithToolHistory: true`；另新增 Claude Fable 5.2 并把 anthropic 默认模型改为 Claude Opus 5.5。v1.5.2 在会话工作目录已不存在时提供 `Continue`、`Fork`、`Cancel` 选择。

**保留理由**：覆盖工具参数校验体系迁移、MCP OAuth 注册策略、prompt cache 预热与 Anthropic 消息线程、沙箱方案取舍，以及会话目录丢失时的恢复策略。

---

### v1.5.0（2026-11-02）

来源：https://github.com/earendil-works/pi/releases/tag/v1.5.0

#### 新功能

- **扩展更新日志**：更新后，在下次全新启动时查看已安装扩展包中发生了什么变化。包作者可以选择变更日志路径，`collapseChangelog` 会压缩这些通知。参见[显示变更日志](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/packages.md#show-a-changelog)。
- **更快的流式输出**：大型工具调用会被增量解析，代码较多的回答和工具行会复用高亮和已渲染的 Markdown，而不是在每次更新时重复这项工作。参见[保持渲染响应迅速](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/tui.md#keep-rendering-responsive)。
- **自定义自更新命令**：使用 `PI_SELF_UPDATE_COMMAND` 或 `selfUpdateCommand`，通过包装脚本或其他包管理器更新 pi。参见[自定义更新命令](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/cli.md#custom-update-command)。
- **GPT-6.1 Terra**：可通过 OpenAI、Azure OpenAI Responses 和 OpenAI Codex 使用，支持工具搜索、对话中途更改思考级别，以及思考 `off`。Codex 提供 500K 上下文窗口。参见[模型](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/cli.md#models)。

#### 破坏性变更

- 工具参数校验改在 `@earendil-works/pi-schema` 上运行。JSON Schema 之外的 TypeBox 特性（`Type.Refine()`、`Type.BigInt()`、`Type.Undefined()`、codecs、`Format.Set()` 格式）不再应用于工具参数；参见[工具参数 schema 与 TypeBox](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/extensions.md#tool-parameter-schemas-and-typebox)。纯 JSON Schema 工具（包括 MCP 工具）现在获得与 TypeBox 工具相同的类型转换，例如转换数字字符串、把单个值包装成数组。模型看到的校验失败信息会列出 pi-schema 的消息（`- path: missing`、`- limit: expected number, got string`），而不是 TypeBox 的（`must have required properties path`、`must be number`）。

#### 新增

- 扩展包现在可以在更新后显示其变更日志。Pi 从包的 `package.json` 读取 `pi.changelogPath`，或读取包根目录的 `CHANGELOG.md`，并在下次全新启动时在「扩展更新」（Extension Updates）下显示比上次见到的版本更新的条目。`collapseChangelog` 设置将其压缩为每个包一行（[#5958](https://github.com/earendil-works/pi/issues/5958)、[#8790](https://github.com/earendil-works/pi/pull/8790)）
- `pi.exec()` 接受 `maxBuffer` 选项，限制 stdout 与 stderr 的合计输出；其结果带有 `truncated` 字段，在输出超过限制时为 true（[#11360](https://github.com/earendil-works/pi/issues/11360)）
- 设备码登录（例如 GitHub Copilot）现在会在你按 Enter 时打开验证页面并复制代码。提供商可以通过 `openBrowserOnConfirm: false` 或 `copyCodeOnConfirm: false` 关闭其中任一动作（[#9282](https://github.com/earendil-works/pi/issues/9282)、[#9301](https://github.com/earendil-works/pi/pull/9301)）
- `pi update` 可以通过包装脚本或其他包管理器更新 Pi。设置 `PI_SELF_UPDATE_COMMAND`（例如 `mise use -g npm:{packageName}@{version}`）或全局 `selfUpdateCommand` 设置；当 pi.dev 报告有更新的版本时，`pi update` 会运行它，并从该版本填充 `{packageName}`、`{version}` 和 `{installSpec}`。参见[自定义更新命令](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/cli.md#custom-update-command)（[#7756](https://github.com/earendil-works/pi/issues/7756)、[#5607](https://github.com/earendil-works/pi/issues/5607)）
- 扩展可以使用工具渲染上下文以及消息和条目渲染器选项中的 `keyText()` 和 `keyHint()` 来格式化用户配置的按键绑定。从 `@earendil-works/pi-coding-agent` 导入这些函数可能会解析到扩展自己那份包副本，它看不到 pi 的按键绑定，因此 `keyHint("app.tools.expand", "to expand")` 这类提示渲染时没有按键。文档现在推荐使用注入的函数（[#4748](https://github.com/earendil-works/pi/issues/4748)）
- 在 `MarkdownTransformContext` 中新增持久化的会话条目 `messageId` 和 ISO `timestamp`。它们在渲染已保存的条目时可用，在实时渲染时未定义（[#7952](https://github.com/earendil-works/pi/pull/7952)，由 [@vipentti](https://github.com/vipentti) 贡献）
- 为内联的 `ctx.ui.custom()` 组件新增 `blocked` 选项，使审批提示和其他自定义对话框可以报告 pi 正在等待用户输入。覆盖层（overlay）会忽略该选项。参见[自定义屏幕与覆盖层](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/tui.md#use-custom-screens-and-overlays)（[#11428](https://github.com/earendil-works/pi/issues/11428)）
- 新增 `Usage.cost.totalFromProvider`，用于在 SDK 和扩展的使用数据中区分账单总额与目录估算值；合并的使用数据只有在每一部分都由提供商报告时才标记为提供商报告（[#11178](https://github.com/earendil-works/pi/pull/11178)）
- 为来自 Radius 等 pi-messages 提供商的消息新增具体的 `responseModel` 元数据，包括请求虚拟模型时。参见 [AssistantMessage](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/message-types.md#assistantmessage)（[#11265](https://github.com/earendil-works/pi/pull/11265)）
- 为 OpenAI、Azure OpenAI Responses 和 OpenAI Codex 新增 GPT-6.1 Terra，支持工具搜索和对话中途更改思考级别。它支持思考 `off`；Codex 提供 500K 上下文窗口

#### 变更

- 扩展继续从 `@earendil-works/pi-ai` 导入 `Type`、`Static` 和 `TSchema`：Pi 会把该导入映射到 pi-ai 的 compat 入口加上它内置的 TypeBox——现在 pi-ai 本身不再重新导出 TypeBox——其中的 `StringEnum` 仍是 TypeBox 的 `TUnsafe<T>`。内置工具工厂（`createReadTool()` 等）返回 `TypeBoxAgentTool<typeof schema>`，这使 `params` 保持为 TypeBox 类型。
- 收紧系统提示
- 对于通过 pi.dev 安装器完成的安装，`pi update` 不再向 `npm ci` 传递 `--min-release-age=0`。发布用的 lockfile 固定了每个包，因此该标志没有效果，而阻止它的安全扫描器会中断更新（[#11262](https://github.com/earendil-works/pi/issues/11262)）
- 当模型名称包含 ID 中缺少的词语时，`/model` 和 `/scoped-models` 现在会在 ID 旁显示名称，例如 `models.json` 中被重命名的覆盖项（[#5916](https://github.com/earendil-works/pi/issues/5916)、[#11347](https://github.com/earendil-works/pi/pull/11347)）
- MCP OAuth 登录现在默认使用 pi 的 Client ID Metadata Document（当授权服务器对公共客户端支持它时），否则动态注册客户端，与 Codex、Claude Code 和 opencode 相同。之前注册的客户端在其重定向 URI 匹配时继续使用。新的默认值 `oauth.clientRegistration: "auto"` 在设置了 `clientName` 或非默认的 `callbackUrl` 时进行注册；`"dcr"` 始终注册。`pi mcp add --oauth-client-registration` 设置该模式（[#11426](https://github.com/earendil-works/pi/issues/11426)）
- 将默认 OpenAI 模型从 `gpt-5.5` 改为 `gpt-6.1-sol`，包括 ChatGPT 登录后未选择模型时（[#11442](https://github.com/earendil-works/pi/issues/11442)）
- 将内置模型目录更新到 models.dev v2。实时模型和仅图像模型不再作为聊天模型提供；更新后的 OpenAI 和 Google 聊天模型已包含在内

#### 修复

- 更新 glob 匹配，防止放大的 glob 模式造成拒绝服务。
- 修复已保存的「不信任」决定在不需要信任资源的项目中被忽略的问题，例如只有 `AGENTS.md` 的文件夹。pi 会自动信任此类项目，导致 `ctx.isProjectTrusted()` 返回 true，包命令也把它们当作受信任项目。现在 `trust.json` 中保存的决定优先；只有未保存决定时才应用自动信任（[#10947](https://github.com/earendil-works/pi/issues/10947)）
- 修复在发送 `ESC` + Return 的 Apple Terminal 配置中，`Shift+Enter` 排队一条后续消息而不是插入换行的问题。pi 现在会为该序列检查本地 Shift 键状态，正如它对普通 Return 所做的那样；不带 Shift 的 `Alt+Enter` 仍然排队一条后续消息（[#11559](https://github.com/earendil-works/pi/issues/11559)）
- 修复在常规 TUI 模式下运行时，Rex 和 iTerm2 中工作状态（OSC 7501）消失的问题。渲染的消息会向终端写入 OSC 133 提示符标记，终端会把它当作新的 shell 提示符；常规模式不再写入它们（[#11519](https://github.com/earendil-works/pi/issues/11519)）
- 修复 SDK 会话中的压缩、分支摘要和缺陷报告摘要把存储的 OAuth token 作为显式 API key 传回模型运行时的问题。对显式密钥与存储的 OAuth 区别对待的提供商认证，现在会像普通提示一样看到 OAuth 登录（[#11520](https://github.com/earendil-works/pi/issues/11520)）
- 修复当扩展以不同顺序设置相同的活动工具时（例如把 `pi.setActiveTools()` 列表反转）出现多余的系统提示更新（工具、规则）的问题。保持活动的工具现在保留其顺序，新激活的工具追加在后面（[#11495](https://github.com/earendil-works/pi/issues/11495)）
- 修复命令打印的输出超出字符串容量时 `pi.exec()` 以 `RangeError: Invalid string length` 使 pi 崩溃的问题。默认输出上限取 256 MiB 与运行时字符串限制中较小者；超过上限时，命令会被终止，结果带有 `truncated: true` 和非零退出码（[#11360](https://github.com/earendil-works/pi/issues/11360)）
- 修复超时或中止后命令忽略 SIGTERM 时 `pi.exec()` 永不返回的问题。pi 现在会按原意，在 5 秒后发送 SIGKILL
- 修复当通过符号链接到达智能体目录时（例如 `~/.pi` 链接到 dotfiles 仓库），`pi install` 和 `pi remove` 向 npm 的 `package-lock.json` 添加越来越深的嵌套条目的问题。pi 现在把解析后的真实路径传给 npm（[#11358](https://github.com/earendil-works/pi/issues/11358)）
- MCP 登录现在拒绝不是 `http:` 或 `https:` 的授权端点和其他 OAuth 元数据 URL。此前，恶意的 MCP 服务器可以提供 `file:` 或自定义协议 URL，pi 会将其传给平台 URL 处理程序。
- 自动下载 `fd` 和 `rg` 时，不再在没有预构建版本的 ARM32 及其他架构上获取 x86-64 二进制文件。pi 现在会发出警告，并建议用系统包管理器安装该工具（[#11209](https://github.com/earendil-works/pi/issues/11209)）
- 修复 `/model` 搜索把字母分散出现在条目较前部分的项排在真正匹配项之前的问题，例如搜索 `opus` 时把 `gpt-oss-120b` 和 `claude-sonnet-4.5` 列在 `claude-opus-4.1` 之前（[#11220](https://github.com/earendil-works/pi/issues/11220)、[#11296](https://github.com/earendil-works/pi/pull/11296)）
- 修复 `/resume` 搜索在会话消息和 ID 中任意位置匹配分散字母的问题，例如 `1024` 在会话 UUID 内部匹配。会话名称和工作目录仍进行模糊匹配；ID 和消息文本现在只按精确子串匹配（[#11220](https://github.com/earendil-works/pi/issues/11220)、[#11024](https://github.com/earendil-works/pi/issues/11024)、[#11296](https://github.com/earendil-works/pi/pull/11296)）
- 修复 HTML 导出对包含数千条条目的会话显示空白页的问题（[#11225](https://github.com/earendil-works/pi/issues/11225)、[#11293](https://github.com/earendil-works/pi/pull/11293)）
- 修复 HTML 导出不显示系统消息的问题：包括系统提示和工具，以及后续的区段更新（例如 `/reload` 之后）。`pi --export` 现在也包含系统提示和工具（[#11261](https://github.com/earendil-works/pi/issues/11261)、[#3464](https://github.com/earendil-works/pi/issues/3464)、[#11290](https://github.com/earendil-works/pi/pull/11290)）
- 修复在 macOS 上中止 bash 命令时有时会运行列表中的下一条命令（如 `long_step; next_step`）的问题。pi 现在会先停止进程组再将其杀死（[#11252](https://github.com/earendil-works/pi/issues/11252)、[#11289](https://github.com/earendil-works/pi/pull/11289)）
- 修复大型流式工具调用因每个增量都重新解析累积参数而占用过多 CPU 时间和内存的问题。提供商和智能体代理流现在每个增量只解析一次，语法工具不再为每个增量复制其全部输入，交互式工具渲染器每帧最多运行一次（[#9265](https://github.com/earendil-works/pi/issues/9265)）
- 修复登录对话框打开非 Web URL 的登录 URL，以及打印来自登录、设备码和信息 URL 的控制字符的问题，这些字符可能结束终端超链接并向终端发送转义序列
- 修复 `tui.select.pageUp` 和 `tui.select.pageDown` 在斜杠命令与文件自动补全、`/settings`，以及模型、作用域模型、登录、fork、`/mcp` 和 llama.cpp 选择器中被忽略的问题。在全屏模式下，PageUp/PageDown 现在移动打开的列表或自动补全菜单，而不是滚动对话记录；绑定到 Ctrl+V 的翻页键会翻页自动补全，而不是粘贴图片（[#7629](https://github.com/earendil-works/pi/issues/7629)，基于 [@muyiyr](https://github.com/muyiyr) 的 [#7680](https://github.com/earendil-works/pi/pull/7680)）
- 修复工具输出和 `!` 命令输出把带有 `<`、`=` 或 `>` 前缀的控制序列参数显示为文本的问题，例如鼠标报告 `ESC[<35;59;1M` 中的 `35;59;1M`，或终端回复 `ESC[>0;276;0c` 中的 `0;276;0c`。小键盘模式序列 `ESC=` 和 `ESC>` 之后的文本仍会保留（[#11377](https://github.com/earendil-works/pi/issues/11377)）
- 修复 `pi -e npm:<pkg>` 停留在首次下载版本的问题。现在每次启动和 `/reload` 时，如果注册表有更新的匹配版本，pi 会重新安装没有精确版本的 `-e` npm 包。`pi -e git:<repo>@<branch>` 同样会停留在首次检出，现在会获取并重置到该分支；已检出的提交哈希引用不会被获取。离线模式和检查失败时保留缓存副本（[#11375](https://github.com/earendil-works/pi/issues/11375)、[#11590](https://github.com/earendil-works/pi/pull/11590)）
- 修复 Windows 路径按大小写敏感方式比较的问题。当工作目录和主目录仅在盘符大小写上不同（`c:\Users\me` 与 `C:\Users\me`）时，`~/.agents/skills` 中的技能会被加载两次，分别作为项目技能和用户技能，并被报告为名称冲突。同样的不匹配还会重新询问已保存的项目信任，使自定义会话目录中的会话从 `--continue` 和 `/resume` 中隐藏，并使 `pi remove` 无法匹配已配置的本地包（[#10488](https://github.com/earendil-works/pi/issues/10488)）
- 修复主目录旁边路径显示为损坏的 `~` 前缀的问题，例如主目录为 `/home/me` 时，`/home/me2/project` 显示为 `~2/project`
- 修复 `pi mcp login -l` 和 `pi mcp logout -l` 以 `Unknown option --local.` 失败的问题，尽管 `pi mcp add` 和 `pi mcp remove` 接受 `-l`。使用 `-l` 时，它们现在要求服务器是项目服务器。未知选项现在按输入原样报告，拼错的服务器名会得到建议，例如 `Did you mean "gurker"?`（译注：意为「你是不是想输入 “gurker”？」）
- 修复 `pi update` 对仅位于 `PNPM_HOME` 下的安装（例如 `$PNPM_HOME/global-nub/` 下的包装脚本）提示 pnpm 的问题。pi 曾提示「未由全局 pnpm 安装管理」；现在只有当该包管理器拥有该安装时才会点名它（[#7756](https://github.com/earendil-works/pi/issues/7756)）
- 修复在 WSL 中工作目录较深时，粘贴、复制图片和为登录打开浏览器静默失败的问题。`powershell.exe` 和 `explorer.exe` 等 Windows 程序无法从 `\\wsl.localhost\...` 路径超过 260 个字符的目录启动；pi 现在从 `/` 启动这些辅助程序（[#11592](https://github.com/earendil-works/pi/issues/11592)）
- 修复外部编辑器静默失败的问题，例如编辑器命令错误，或 Windows 编辑器无法从较深的 WSL 目录启动。pi 现在会显示状态消息，例如 `External editor exited with code 1; prompt unchanged`（译注：意为「外部编辑器以代码 1 退出；提示未改变」）（[#11592](https://github.com/earendil-works/pi/issues/11592)）
- 修复 `tool_search` 和 codemode 的 `searchTools()` 把某个工具排在仅在其描述中提到该工具名称的工具之后的问题，例如搜索 `peekaboo app` 时把 `mcp__peekaboo__app` 排在第 14 位。匹配查询词更多的工具现在排在匹配更少的工具之前；查询词出现在工具名称中的得分高于其描述中任意次数的提及；整个名称都出现在查询中的工具获得大幅加分；过长的服务器说明不再降低该服务器工具的分数（[#11331](https://github.com/earendil-works/pi/issues/11331)）
- 修复 `tool_search` 和 codemode 的 `searchTools()` 对中文、日文、泰文及其他非 ASCII 查询找不到任何结果的问题，原因是分词器只保留 ASCII 字母和数字。现在任何文字系统的词语都能匹配，词与词之间没有空格的文本（如 `搜索记录`）会被切分成词，`café` 和 `cafe\u0301` 这类规范等价的文本也能匹配（[#10816](https://github.com/earendil-works/pi/issues/10816)、[#11037](https://github.com/earendil-works/pi/pull/11037)，由 [@haoqixu](https://github.com/haoqixu) 贡献）
- 修复在 Windows 上，当另一个 pi 会话打开了 git 扩展的原生模块或可执行文件时，`pi update` 以 `git clean -fdx failed with code 1` 停止的问题。Windows 无法删除此类文件，因此更新后新代码配着旧依赖。pi 现在会发出警告，仍然安装依赖，并在下次更新时重试清理（[#11597](https://github.com/earendil-works/pi/issues/11597)）
- 修复工具行和流式回答在每次重绘时重新高亮相同代码的问题。运行中的 codemode 行会在每次进度更新和计时器滴答时高亮整个脚本，完整的 `write` 行会在每次更新和展开切换时高亮整个文件，流式 `write` 会在每个增量时高亮前 50 行，流式回答会在每个增量时高亮每个先前的代码块。现在各行会复用上次的高亮，直到代码、主题或已加载的语法发生变化；助手消息在流式输出期间保留已渲染的 Markdown 块（[#10971](https://github.com/earendil-works/pi/issues/10971)）
- 修复调整尺寸后的照片即使 JPEG 小得多仍以数兆字节的 PNG 发送，导致大请求失败或超时的问题。图像缩放现在会先尝试较小的编码（[#11551](https://github.com/earendil-works/pi/issues/11551)）
- 修复当 npm 过期的注册表元数据使某个包停留在旧版本时，`pi update --extensions` 不警告就报告成功的问题。pi 现在会报告已安装版本和预期版本（[#11536](https://github.com/earendil-works/pi/issues/11536)）
- 修复技能校验警告即使没有名称冲突也被标记为 `[Skill conflicts]` 的问题。它们现在显示在 `[Skill warnings]` 下（[#11521](https://github.com/earendil-works/pi/issues/11521)）
- 修复 codemode 工具描述在每个请求中都包含完整联合类型和多行输出类型的问题。对象联合现在会概括其字段和判别符；其他多行类型会指向 `describeTool()` 以获取完整声明（[#11501](https://github.com/earendil-works/pi/issues/11501)）
- 修复退出全屏模式后模型作用域启动提示残留在 shell 中的问题。它现在出现在 pi 的全屏标题栏内（[#11508](https://github.com/earendil-works/pi/issues/11508)）
- 修复从已删除的工作目录启动时因未捕获的 `uv_cwd` 堆栈跟踪而崩溃的问题。pi 现在会要求用户切换到存在的目录（[#11509](https://github.com/earendil-works/pi/issues/11509)）
- 修复会话写入失败时在内存中留下磁盘上不存在的条目，导致后续条目指向缺失的父条目、恢复的会话丢失较早的历史和工具的问题（[#11460](https://github.com/earendil-works/pi/issues/11460)）
- 修复 `/tree` 分支摘要忽略会话思考级别的问题，这可能导致推理模型以不支持的 `none` 力度拒绝摘要请求（[#11444](https://github.com/earendil-works/pi/issues/11444)）
- 修复隐藏思考在隐藏思考标签为空时仍在回答和工具调用前添加空行的问题（[#11402](https://github.com/earendil-works/pi/issues/11402)）
- 修复包安装和移除时打印 npm 审计和资助建议的问题，其中包括可能把第二份 pi 装进包目录的 `npm audit fix` 说明（[#11409](https://github.com/earendil-works/pi/issues/11409)）
- 修复在对话框打开时替换扩展编辑器会隐藏对话框并使其无法回答的问题。新编辑器现在会在对话框关闭后出现（[#11431](https://github.com/earendil-works/pi/issues/11431)）
- 修复文件包含单独回车符时 `grep` 上下文行与 ripgrep 匹配行号错位的问题（[#11398](https://github.com/earendil-works/pi/issues/11398)）
- 修复 `--model <provider>/<id>` 对包含斜杠的提供商 ID（例如从 URL 派生的 llama.cpp 提供商 ID）失败的问题（[#11394](https://github.com/earendil-works/pi/issues/11394)）
- 修复在打开文件开销大的文件系统上会话 fork 缓慢的问题，做法是通过一个文件句柄写入 fork（[#11253](https://github.com/earendil-works/pi/issues/11253)）
- 修复 `pi.exec()` 破坏跨 stdout 或 stderr 块拆分的 UTF-8 字符的问题（[#11312](https://github.com/earendil-works/pi/issues/11312)）
- 修复命令无法启动（例如可执行文件缺失）时 `pi.exec()` 返回空 stderr 的问题。它现在会保留启动错误消息（[#11257](https://github.com/earendil-works/pi/pull/11257)，由 [@muyiyr](https://github.com/muyiyr) 贡献）
- 修复已配置的包安装失败导致启动崩溃的问题。pi 现在会跳过该包，报告扩展警告，并在下次启动或 `/reload` 时重试；显式的安装和更新命令仍以非零退出码失败（[#11304](https://github.com/earendil-works/pi/pull/11304)，由 [@Lincoln504](https://github.com/Lincoln504) 贡献）
- 修复 todo 扩展示例在工具调用参数校验失败时使 TUI 崩溃的问题（[#8057](https://github.com/earendil-works/pi/pull/8057)，由 [@cyzlmh](https://github.com/cyzlmh) 贡献）
- 因安全公告，将 `undici` 更新到 8.12.3，将 Gondolin 扩展示例更新到 0.14.0
- 修复 OpenRouter 成本总计在 Chat Completions 和 Anthropic Messages 中使用目录估算值而非报告账单的问题。BYOK 总计包括 OpenRouter 费用和报告的上游成本；各组成部分的成本仍为目录估算值（[#9980](https://github.com/earendil-works/pi/issues/9980)）
- 修复 OpenCode Zen 和 OpenCode Go 请求使用共享端点而不是其协议特定的 OpenAI、Anthropic、Google 和 System One 端点的问题（[#11434](https://github.com/earendil-works/pi/pull/11434)，由 [@vimtor](https://github.com/vimtor) 贡献）
- 修复 Zhipu/Z.ai 的使用量上限错误（代码 `1308`）被当作临时 HTTP 429 错误处理，导致自动重试在用量上限重置前无法成功的问题（[#11537](https://github.com/earendil-works/pi/issues/11537)）
- 修复 LiteLLM 的 `ContextWindowExceededError` 未被识别为上下文溢出的问题（[#11492](https://github.com/earendil-works/pi/issues/11492)）
- 修复 Gemini 工具 schema 发送不支持的 `const` 关键字的问题。它们现在被转换为单值 `enum` schema，同时不重写默认值、示例或枚举值中的字面数据，也不丢失名为 `__proto__` 的属性（[#11308](https://github.com/earendil-works/pi/issues/11308)）
- 修复 faux 提供商把模拟的缓存写入 token 同时计为输入和缓存写入的问题
- 修复 Orca 终端对内联图片回退为文本的问题。Orca 现在被识别为支持真彩色和超链接，并在其声明 `ORCA_IMAGE_PROTOCOL=kitty` 时支持 Kitty 图片（[#9329](https://github.com/earendil-works/pi/pull/9329)，由 [@XRX193](https://github.com/XRX193) 贡献）
- 修复裸 Markdown URL 吞掉后续中日韩标点和文本的问题；显式 Markdown 链接和尖括号自动链接不变（[#10934](https://github.com/earendil-works/pi/pull/10934)，由 [@haoqixu](https://github.com/haoqixu) 贡献）
- 修复 Kitty 协议的 F1–F12 快捷键（包括带修饰键的功能键）未被识别，以及 F13+ 和其他功能键向编辑器插入不可见私用区字符的问题（[#11419](https://github.com/earendil-works/pi/issues/11419)、[#11345](https://github.com/earendil-works/pi/issues/11345)）
- 修复带内边距或颜色的框内 Kitty 图片在首行滚动到全屏视口上方时消失的问题。现在部分可见的图片会被正确裁剪，包括在其他文本旁边时
- 修复深层嵌套的 Markdown 引用块产生指数级数量的行，在边框耗尽可用宽度后挂起或使渲染崩溃的问题（[#11272](https://github.com/earendil-works/pi/issues/11272)）
- 修复系统更新后跟一个空回复或仅推理的助手回复时，Claude 会话以 `role 'system' must precede an 'assistant' message` 失败的问题（[#11091](https://github.com/earendil-works/pi/issues/11091)）
- 修复在其组织把力度限制在 `high` 以下的账户上，Claude 对话中途更改思考级别以 `Invalid effort level` 失败的问题（[#10063](https://github.com/earendil-works/pi/issues/10063)）
- 修复 Kimi K3.1 Pro 模型在 Kimi Coding、Moonshot 和 OpenCode Go 上使用 Kimi K2 请求设置的问题。它们现在发送正确的推理力度、保留先前的思考、接受对话中途添加的工具，并使用 K3 系列定价
- 修复长期缓存保留发送不支持的 `prompt_cache_retention` 参数时 OpenCode DeepSeek V4.1 Flash 请求失败的问题
- 修复从调用过工具的其他模型切换过来后，GPT-5.4 和 GPT-5.5 以 `Missing namespace for function_call` 失败的问题（[#11415](https://github.com/earendil-works/pi/issues/11415)）
- 修复首选严格工具超出提供商的严格工具限制时 Bedrock Claude 请求失败的问题。现在请求会以首选工具非严格模式重试一次，同时保持必需工具严格（[#11416](https://github.com/earendil-works/pi/issues/11416)）
- 修复 OpenRouter 的 `~anthropic/claude-*-latest` 别名在工具调用后通过使用 Anthropic Messages API 丢失先前思考的问题（[#9534](https://github.com/earendil-works/pi/issues/9534)）
- 修复包含控制字符的终端标题能够注入终端转义序列，以及 pi-messages 流接受无效内容块索引的问题
- 修复全屏双击选择在 `~`、`.`、`\` 和 `+` 处拆分路径和 token 的问题；单词字符现在与 iTerm2 的默认值一致（[#10980](https://github.com/earendil-works/pi/issues/10980)）
- 修复宽于内容区域的显示公式被换行拆散的问题；现在会回退为原始 LaTeX（[#11483](https://github.com/earendil-works/pi/issues/11483)）
- 修复恰好结束于换行宽度的带样式单词在下一行添加前导空格，以及删除线渗入换行行内边距的问题（[#10925](https://github.com/earendil-works/pi/issues/10925)）
- 修复 `/tree` 分支摘要包含失败的助手回复以及已被上下文编辑隐藏或替换的原始内容的问题。摘要现在遵循与实时请求和压缩相同的上下文编辑（[#11602](https://github.com/earendil-works/pi/issues/11602)）

#### 移除

- 移除原生 OS `sandbox/` 扩展示例及其依赖。请使用 [Gondolin 示例](https://github.com/earendil-works/pi/tree/v1.5.0/packages/coding-agent/examples/extensions/gondolin/) 或[容器化指南](https://github.com/earendil-works/pi/blob/v1.5.0/packages/coding-agent/docs/containerization.md)。

### v1.5.1（2026-11-09）

来源：https://github.com/earendil-works/pi/releases/tag/v1.5.1

#### 新功能

- **Shell 登录与登出**：使用 `pi auth login <provider>` 和 `pi auth logout <provider>`，无需启动会话，支持 API key 和无浏览器登录选项。参见[凭据命令](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/cli.md#credential-commands)。
- **空闲提示缓存预热**：当预期刷新能收回成本时，符合条件的缓存现在会在两次运行之间最多保持预热 30 分钟。参见 [`cacheWarming`](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/settings.md#model-and-thinking)。
- **Anthropic 消息线程**：请求只发送新消息，由服务器延续对话；当较早的上下文变化时回退为完整请求。参见 [Anthropic 兼容性](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/models-configuration.md#anthropic-messages)。
- **更丰富的 Mermaid 图表**：饼图、作者定义的样式、受支持终端上的可点击标签，以及展开的分支和压缩摘要中的图表。参见[显示设置](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/settings.md#terminal-and-display) 和 [Markdown 转换器](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/extensions.md#piregistermarkdowntransformertransformer-options)。
- **GitHub Copilot 分类器**：通过 codemode 的 `models.classify()` 调用 Microsoft-Decision-1，获得带类型的决策和概率。参见[使用分类器模型](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/models.md#use-classifier-models)。
- **包更新摘要**：`pi update --extensions` 报告每个包的 npm 版本或 git 提交变化，并区分未变、跳过和带警告的更新。参见[更新 Pi 或包](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/cli.md#update-pi-or-packages)。

#### 破坏性变更

- 自定义 `GrepOperations.readFile` 回调不再为上下文行调用。该字段仍作为可选和已弃用字段接受，以便现有集成仍能编译。grep 工具现在从 ripgrep 获取上下文行，不再自行读取匹配文件。要搜索远程系统，请覆盖 grep 的 `execute()`；参见[远程执行](https://github.com/earendil-works/pi/blob/v1.5.1/packages/coding-agent/docs/extensions.md#remote-execution)（[#9276](https://github.com/earendil-works/pi/issues/9276)）
- 在已使用过工具的会话中禁用所有工具时，OpenAI 兼容模型不再发送 `"tools": []`；该字段会被省略。这修复了 vLLM 0.20+（包括在 LiteLLM 之后）的 400 错误（`tools must not be an empty array`）。如果你的代理在历史包含工具调用后要求 `tools`，例如 Anthropic 前面的旧版 LiteLLM，请在该模型的 `models.json` 中设置 `compat.requiresToolsWithToolHistory: true`（[#11843](https://github.com/earendil-works/pi/issues/11843)）

#### 新增

- `pi update` 现在列出每个更新的包及其 npm 版本或 git 提交变化，例如 `npm:foo 1.2.0 -> 1.3.0`，并在没有变化时打印 `Packages are already up to date`。当没有变化但有更新打印了警告时（例如 npm 在解析到过期注册表元数据后仍安装了旧版本），它改为打印 `No packages were updated, see the warnings above`；在离线模式下打印 `Skipped package updates (offline mode)`。`PackageManager.update()` 把每个变化的包报告为新的 `result` 进度事件，其 `message` 包含该行（[#11707](https://github.com/earendil-works/pi/pull/11707)、[#11711](https://github.com/earendil-works/pi/pull/11711)）
- Anthropic 会话现在使用消息线程：每个请求只发送新消息，服务器从上一回复继续；当对话发生变化时（例如压缩后或工具列表变化后）回退为完整请求。对 `api.anthropic.com` 上的 `anthropic` 提供商默认开启；在 `models.json` 中设置 `compat.supportsMessageThreads`，可为转发 `thread` 字段的网关启用，或将其关闭。缓存预热不会触碰会话线程（[#11545](https://github.com/earendil-works/pi/pull/11545)）
- `pi.registerMarkdownTransformer()` 接受可选的 `{ messageTypes }`，用于选择转换器运行的 Markdown 界面。除了用户、助手和思考 Markdown，转换器现在可以选择 `custom`（自定义消息和技能块）、`summary`（分支和压缩摘要）和 `changelog`（What's New、`/changelog`、扩展更新通知和可用更新提示）。不提供选项时，转换器像以前一样在用户、助手和思考 Markdown 上运行。内置 Mermaid 渲染器现在还会在展开的分支和压缩摘要中绘制图表
- `pi auth login <provider>` 从 shell 登录提供商，无需启动会话，例如 `pi auth login radius`。它在浏览器中用账户登录然后退出；`--api-key` 改为保存 API key，`--no-browser` 改用设备码或复制代码登录。登录 Radius 还会配置 Radius MCP 服务器。`pi auth logout <provider>` 删除存储的凭据，类似 `/logout`
- `ctx.ui.custom()` 覆盖层现在遵循 `blocked` 选项：pi 从覆盖层显示起到它调用 `done()` 为止报告程序阻塞状态（OSC 7501），包括在它通过 `setHidden()` 隐藏期间。关闭一个覆盖层会保持其他打开的问题处于阻塞状态（[#11816](https://github.com/earendil-works/pi/issues/11816)）
- 新增 `qwen-token-plan-individual-cn` 提供商，对应中国端点上的 Qwen Token Plan Individual，使用 `QWEN_TOKEN_PLAN_CN_API_KEY`（[#7989](https://github.com/earendil-works/pi/pull/7989)，由 [@bigoldcat123](https://github.com/bigoldcat123) 贡献）
- 新增通过 GitHub Copilot 使用 Microsoft-Decision-1 分类器的支持，包括 codemode 的 `models.classify()`（[#11679](https://github.com/earendil-works/pi/pull/11679)，由 [@Marvae](https://github.com/Marvae) 贡献）
- 新增 `compat.promptCacheKeyMode`（`"auto"`、`"enabled"` 或 `"disabled"`），用于为兼容代理启用提示缓存键，或为拒绝它们的端点省略缓存键。使用 pi 时在 `models.json` 中设置（[#9442](https://github.com/earendil-works/pi/pull/9442)，由 [@dannote](https://github.com/dannote) 贡献）
- 新增 `compat.requiresNonNullAssistantContent`，用于在仅包含工具调用的助手消息中要求空字符串而不是 `null` 的 OpenAI 兼容端点。使用 pi 时在 `models.json` 中设置（[#8118](https://github.com/earendil-works/pi/pull/8118)，由 [@gaoyk19](https://github.com/gaoyk19) 贡献）
- 在读取和写入视图中为 Dart、Nix、Groovy 和 Gradle 文件新增语法高亮（[#11643](https://github.com/earendil-works/pi/issues/11643)）
- 将 GLM 5.3 加入 Qwen Token Plan Individual 模型允许列表（[#11658](https://github.com/earendil-works/pi/issues/11658)）
- 为 `anthropic` 提供商新增 Claude Fable 5.2（`claude-fable-5-2`）（每百万输入/输出 token $8/$40，1M 上下文，128K 输出）。与 Fable 5.1 一样，它使用按消息的力度和对话中途的系统消息；其安全分类器在任何输出前拒绝的请求，会通过服务器端回退由 Claude Opus 5 回答，并按 Opus 5 的价格计费。其他提供商上的 Claude Fable 5.2 和 Mythos 5.2（例如 OpenRouter 的 `anthropic/claude-fable-5.2`）获得相同的按消息力度支持

#### 变更

- `anthropic` 提供商的默认模型现在是 Claude Opus 5.5（`claude-opus-5-5`），而不是 Claude Opus 4.8
- 默认模型迁移到价格相同或更低的新模型：`amazon-bedrock` 为 Claude Opus 5.5，`azure` 为 GPT-6.1 Sol，`google` 和 `google-vertex` 为 Gemini 4 Argon，`vercel-ai-gateway` 为 GLM 5.3，`baseten` 为 GLM 5.3，`minimax` 和 `minimax-cn` 为 MiniMax-M3，`qwen-token-plan` 和 `qwen-token-plan-cn` 为 Qwen3.8 Max，`opencode-go` 为 Kimi K3.1 Pro，`moonshotai`、`moonshotai-cn`、`huggingface`、`opencode`、`openrouter`、`cloudflare-workers-ai` 和 `cloudflare-ai-gateway` 为 Kimi K2.7 Code，而不是 Kimi K2.6
- `cacheWarming` 现在默认是 `"idle"` 而不是 `"streaming"`：pi 还会在两次智能体运行之间让符合条件的提示缓存最多保持预热 30 分钟，但仅在预期刷新能收回成本时。要恢复以前的行为，请在全局设置中设置 `"cacheWarming": "streaming"`
- 连续的缓存预热现在显示为一行 `Cache warmed: $<total>`，带累计成本，而不是每次预热一行
- OpenAI Codex 提供商在 `/login` 和模型选择器中再次显示为「OpenAI Codex」，而不是「OpenAI Codex (legacy)」
- `/login` 和 `/logout` 的提供商列表以及 `/login <provider>` 的补全现在先显示首选合作伙伴 Radius 和 OpenRouter，然后按字母顺序显示所有其他提供商。在提供商列表中，合作伙伴用 `✦` 标记，选中的 Radius 行以 Radius 标志的颜色闪烁，选中的 OpenRouter 行以 OpenRouter 的品牌色发光（深色主题上为青柠色，浅色主题上为紫色）
- 升级终端 Mermaid 渲染以支持更多图表类型，包括饼图、作者定义的样式，以及支持超链接的终端上的可点击标签（[#8158](https://github.com/earendil-works/pi/pull/8158)，由 [@xl0](https://github.com/xl0) 贡献）

#### 修复

- 修复 grep 工具的 `glob` 从 pi 启动所在的文件夹而不是从 `path` 匹配的问题：使用 `path: "repo"`、`glob: "migrations/main/*.js"` 时，即使 `repo/migrations/main/a.js` 存在，也返回 `No matches found`。现在 glob 相对于 `path`，与 grep 打印结果的路径形式相同，`path` 是符号链接时也是如此。前导 `./`（`./src/*.ts`）会被忽略，而不是匹配不到任何内容（[#11807](https://github.com/earendil-works/pi/issues/11807)、[#10998](https://github.com/earendil-works/pi/issues/10998)）
- 修复提示模板参数丢弃撇号并合并单词的问题：单词内的撇号（如 `doesn't`）不再开启引号；没有配对结束的引号会作为文本保留；`"..."` 内的 `\"`（或 `'...'` 内的 `\'`）产生字面引号（[#11861](https://github.com/earendil-works/pi/issues/11861)）
- 修复当命令已经退出但它启动的后台进程持续写入其输出直到超时时，bash 工具只报告 `Command timed out` 的问题。错误现在还会报告 shell 的退出码以及退出时间（[#11613](https://github.com/earendil-works/pi/issues/11613)）
- 引导（steering）和后续消息中的图片，包括流式期间的 `prompt()`，现在会像空闲提示中的图片一样调整尺寸，而不是以完整尺寸发送和保存（[#11738](https://github.com/earendil-works/pi/issues/11738)）
- MCP 连接的 token 刷新失败不再注册 OAuth 客户端，也不再替换正在进行中的登录的 PKCE 验证器（这曾使该登录失败）。MCP 登录现在即使回环回调端口改变，也用已存储的客户端刷新已存储的 token，而不是注册新客户端并打开浏览器。`/mcp` 中的 Ctrl+C 和 `pi mcp login` 的 `--timeout` 现在也会在它最多等待 25 秒以等待另一个 pi 进程的 token 刷新期间停止登录；因该等待之外的其他原因失败的刷新锁现在会使登录失败，而不是打开浏览器。
- 修复 `pi mcp list` 把配置为 `"auth": { "provider": "<provider>" }` 的 MCP 服务器（例如 Radius）报告为需要登录的问题，尽管提供商已登录：shell 命令没有发送 token。它现在发送提供商的 `/login` token，并在过期时刷新。对于这些服务器，登录提示会写 `/login <provider>` 而不是 `pi mcp login`，`pi mcp login` 和 `pi mcp logout` 会指向 `/login` 和 `/logout`，而不是以「不使用 OAuth」失败
- 修复 RPC 模式在空闲时忽略扩展的 `ctx.shutdown()`（例如来自计时器）的问题：进程会继续运行，直到客户端发送另一条命令。pi 现在空闲时会立即关闭；由扩展命令请求的关闭会等到该命令的 `prompt` 响应写入之后（[#11599](https://github.com/earendil-works/pi/issues/11599)）
- 修复当已安装包的版本带有预发布后缀（如 `0.1.5-20261020.7`）时，变更日志说明在每次全新启动时重复的问题：保存的版本被读成 `0.1.0`，因此 `0.1.1` 到 `0.1.5` 的说明每次都被视为新内容。不带 `major.minor.patch` 的已保存版本现在不显示说明，并由已安装版本替换，而不是显示整个变更日志（[#11703](https://github.com/earendil-works/pi/issues/11703)）
- 修复当 stdin 关闭与 SIGTERM 同时到达时（Paseo 和 systemd 等进程管理器会这样做），RPC 模式切断关闭清理（例如待处理的 MCP token 刷新）的问题。Pi 丢失了刷新后的 token，MCP 服务器撤销了登录。关闭一旦开始，stdin EOF 或单个信号不再中断它；第二个信号仍会立即退出。打印模式同样不再因最终清理期间到达的信号而终止（[#11599](https://github.com/earendil-works/pi/issues/11599)）
- 修复设置 `context` 时 grep 工具把每个匹配文件读入内存、在大文件上耗尽内存的问题；上下文现在来自 ripgrep，这也修复了 UTF-16 文件和匹配行中的单独 CR，并且当恰好存在 `limit` 个匹配时不再显示匹配上限提示（[#9276](https://github.com/earendil-works/pi/issues/9276)、[#11423](https://github.com/earendil-works/pi/issues/11423)）
- 修复 find 工具在恰好有 `limit` 个文件匹配时报告结果上限，以及 find 和 ls 中 `limit: 0` 返回所有结果或空列表的问题；小于 1 的限制现在表示 1（[#7121](https://github.com/earendil-works/pi/issues/7121)）
- 修复 grep 匹配行、codemode 输出、工具结果的压缩摘要以及 MCP 错误和服务器摘要截断时把 emoji 或其他非 BMP 字符切成两半、在文本中留下无效孤立代理项的问题（[#7121](https://github.com/earendil-works/pi/issues/7121)）
- 修复 Windows 上 find 工具对带 Windows 分隔符的模式（如 `src\**\*.ts`）返回无结果，以及对所有路径模式（如 `src/**/*.ts`）在 fd 10.5.1 下返回无结果的问题（pi 现在会下载 fd）。Windows 路径模式现在在所有 fd 版本下以相同方式匹配：`src/**/*.ts` 也会找到 `src/` 直接下的文件，`src/*.ts` 不再找到子目录中的文件（[#9262](https://github.com/earendil-works/pi/issues/9262)）
- 修复 read 工具把整个文件载入内存、即使使用 `offset`/`limit` 也会在大文件上耗尽内存的问题；它现在流式读取文件，只保留显示的行。自定义 `ReadOperations` 也可以通过提供新的可选 `createReadStream` 来流式读取（[#9654](https://github.com/earendil-works/pi/issues/9654)）
- 修复在 pi 刷新过期 token 期间被停止后（例如 RPC 客户端在启动后立即停止 pi，而后台目录刷新正在运行），`openai` 和 `anthropic` 等 OAuth 登录以 `invalid_grant` 失败的问题。token 端点已经替换了刷新 token，但 pi 在保存新 token 之前退出。退出时，pi 现在会等待正在进行的 token 刷新被保存（[#11692](https://github.com/earendil-works/pi/issues/11692)）
- 修复当活动模型是另一个模型时，Ctrl+P 不切换到作用域内唯一的模型（或唯一可用的模型）的问题；它曾显示「作用域内只有一个模型」。从作用域外的模型向前循环现在也会选择第一个作用域内模型，而不是跳过它（[#11806](https://github.com/earendil-works/pi/issues/11806)）
- 修复当扩展打开了多个 `ctx.ui.custom({ overlay: true })` 时，`/reload` 和会话切换会在屏幕上留下扩展覆盖层的问题：只有最上层的覆盖层被移除，其他覆盖层仍保持焦点和输入，尽管打开它们的扩展已经不存在。所有扩展覆盖层（包括隐藏的）现在都会被移除和处置；pi 自己的覆盖层保持打开
- 修复成功完成浏览器登录后 `/mcp` 登录仍停留在「正在连接…」数分钟、Ctrl+C 无反应的问题：pi 在等待浏览器断开到 OAuth 回调端口的未使用连接。回调服务器现在在关闭时会关闭剩余连接（[#11311](https://github.com/earendil-works/pi/issues/11311)）
- 修复反复读取图片后 pi 中止（`zsh: abort`）的问题，该问题在 macOS arm64、Node 24.16 上报告。每次图片缩放都会启动一个工作线程，pi 没有等待它停止，因此下一次缩放在前一个仍在关闭时启动了新线程。该崩溃很可能是这种重叠触发的 Node 缺陷，在 Linux 上无法复现；图片缩放现在会等待前一个工作线程停止，每张图片增加约 15 ms（[#10695](https://github.com/earendil-works/pi/issues/10695)）
- 修复 `tool_search` 和 `searchTools()` 无法通过本地 `$ref` 背后的属性名和描述找到工具的问题，例如把模型放在 `$defs` 中的 MCP 输入 schema。被引用的定义只读取一次，因此递归 schema 不会循环，没有任何引用的定义不会进入搜索文本（[#11803](https://github.com/earendil-works/pi/issues/11803)）
- 修复 codemode 中工具的 `resolves to` 摘要遗漏本地 `$ref` 背后的字段名的问题，例如对把模型放在 `$defs` 中的 MCP 输出 schema，显示 `structuredContent?` 而不是 `structuredContent?: { results }`（[#11803](https://github.com/earendil-works/pi/issues/11803)）
- 修复当任何可调用工具（如 MCP 工具）的 schema 中有格式错误的百分号转义 `$ref`（`#/$defs/%E0`）时，所有 codemode 脚本都以 `URI malformed` 失败的问题，即使脚本不调用该工具。该参数现在在工具声明中渲染为 `unknown`（[#11803](https://github.com/earendil-works/pi/issues/11803)）
- 修复 `ctrl+o` 无法展开或折叠智能体工作时运行的 `!` 和 `!!` 命令输出的问题。新的 `!`/`!!` 输出现在以当前展开状态开始，当引导或后续消息排队时输出不再消失，并且智能体完成时它移入聊天，而不是等到下一条提交的消息（[#11875](https://github.com/earendil-works/pi/issues/11875)）
- 修复 `/tree` 导航到 `/thinking` 更改之前后，恢复会话会恢复旧思考级别的问题。与模型一样，实时思考级别现在会随下一次提示记录在新分支上（[#11451](https://github.com/earendil-works/pi/issues/11451)）
- 修复全屏模式内联图片在 Orca 中只显示第一行，而常规模式完整显示的问题。全屏现在在所有终端上都在 Kitty 图片覆盖的行之后绘制它们，正如它对 WezTerm 已经做的那样（[#11835](https://github.com/earendil-works/pi/issues/11835)）
- 修复 edit 工具在混合 CRLF/LF 或单独 CR 行尾的文件中重写未改动行的行尾，以及在文件已经写入后在大文件上耗尽内存的问题；diff 现在只覆盖改动的行及其周围内容，并在写入前计算（[#8544](https://github.com/earendil-works/pi/issues/8544)）
- 修复当 npm 或 Node.js 打印任何警告时（例如未知 `.npmrc` 键产生的 `npm warn Unknown user config`），Windows 安装器（`irm https://pi.dev/install.ps1 | iex`）在 Windows PowerShell 5.1 中以 `NativeCommandError` 中止的问题。它在迁移 npm 安装时、动作菜单之前失败，以及托管安装期间失败。无效的 `managed-install.json` 也会中止安装器，而不是被报告（[#11944](https://github.com/earendil-works/pi/issues/11944)）
- 修复当提供商的登录已过期时，`pi update --models` 以 `Could not refresh model catalogs: openai: OAuth refresh failed for openai: ... invalid_grant` 失败的问题。目录来自 pi.dev 的内置提供商（如 `openai`）不再为目录刷新而刷新其 OAuth token。对于用登录来列出模型的提供商（如 Radius 和 OpenRouter），token 刷新失败现在会打印警告，指出提供商和 `pi auth login <provider>`，其他目录仍会刷新；该命令只在其他错误（如网络故障）时失败
- 修复在 Windows PowerShell 5.1 下，当原生命令成功但其 stderr 被重定向时（如 `git push 2>&1 | Select-Object -Last 3`），powershell 工具报告 `Command exited with code 1` 的问题。Windows PowerShell 5.1 会把该 stderr 变成错误记录；此类命令现在报告 PowerShell 7 所报告的退出码（[#8842](https://github.com/earendil-works/pi/issues/8842)）
- 修复用 Backspace 删除粘贴标记会损坏后续短标记（如 `[paste #2]`），导致提交的是标记文本而不是其粘贴内容的问题（[#11923](https://github.com/earendil-works/pi/issues/11923)）
- 修复被报告为「回复开始后即被截断」的断开的提供商流未触发自动重试的问题（[#11879](https://github.com/earendil-works/pi/issues/11879)）
- 修复子代理扩展示例在启动编译后的 pi 二进制文件时，把 Bun 的 Windows 虚拟入口路径作为提示的一部分传入的问题（[#11865](https://github.com/earendil-works/pi/issues/11865)）
- 修复当后台目录刷新或搜索结果到达时，模型选择器和 llama.cpp Hugging Face 搜索移动选择的问题（[#9109](https://github.com/earendil-works/pi/issues/9109)）
- 修复内部光标标记泄漏到终端输出的问题，包括有多个标记或内容被水平裁剪时（[#9441](https://github.com/earendil-works/pi/pull/9441)，由 [@muyiyr](https://github.com/muyiyr) 贡献）
- 修复子代理扩展示例把运行中的任务显示为已完成、丢失子进程失败诊断信息，以及中止时无法停止子进程的问题。智能体发现和信任检查现在使用每个任务的工作目录，单个和链式结果会被截断而不丢失完整工具详情（[#8250](https://github.com/earendil-works/pi/pull/8250)，由 [@terrorobe](https://github.com/terrorobe) 贡献）
- 修复切换编辑器、打开自定义 UI 或恢复排队消息时，大段粘贴文本被字面粘贴标记替换的问题（[#10146](https://github.com/earendil-works/pi/pull/10146)，由 [@w-winter](https://github.com/w-winter) 贡献）
- 修复在异步输入钩子、认证或分支摘要期间，提示和会话树导航重叠、可能安装错误对话上下文的问题（[#9155](https://github.com/earendil-works/pi/pull/9155)，由 [@acmerfight](https://github.com/acmerfight) 贡献）
- 修复 Claude Sonnet 5 请求发送不支持的 temperature 参数的问题（[#7961](https://github.com/earendil-works/pi/pull/7961)，由 [@jingtao-wisdomgraph](https://github.com/jingtao-wisdomgraph) 贡献）
- 修复通过符号链接路径加载的扩展无法解析其依赖的问题，做法是在导入入口文件之前解析其真实路径（[#8112](https://github.com/earendil-works/pi/pull/8112)，由 [@cad0p](https://github.com/cad0p) 贡献）
- 修复 plan-mode 扩展示例在思考块中缺少完成标记和常见完成短语、丢弃格式化或过长的计划步骤，以及发送额外模型轮次来确认完成的问题（[#7950](https://github.com/earendil-works/pi/pull/7950)，由 [@giannisCKS](https://github.com/giannisCKS) 贡献）
- 修复 OpenAI Responses 请求发送 `session_id` 而不是文档所述的 `session-id` 亲和性头的问题（[#11639](https://github.com/earendil-works/pi/issues/11639)）
- 修复已投递的仅图片引导和后续消息仍留在待处理队列中的问题（[#8612](https://github.com/earendil-works/pi/pull/8612)，由 [@wutongyuonce](https://github.com/wutongyuonce) 贡献）
- 修复在惰性提供商加载或认证期间的取消被报告为错误而不是中止的问题（[#8635](https://github.com/earendil-works/pi/pull/8635)，由 [@Mallikarjun-0](https://github.com/Mallikarjun-0) 贡献）
- 修复会话运行时处置在活动工具完成中止并记录其结果之前就拆除扩展的问题（[#9126](https://github.com/earendil-works/pi/pull/9126)，由 [@acmerfight](https://github.com/acmerfight) 贡献）
- 修复会话树搜索光标未显示或未为输入法定位置的问题（[#9157](https://github.com/earendil-works/pi/pull/9157)，由 [@Perlence](https://github.com/Perlence) 贡献）
- 修复 SDK 和 RPC 重载在响应或压缩仍在运行时替换扩展的问题；重载现在会要求调用方等待（[#9222](https://github.com/earendil-works/pi/pull/9222)，由 [@acmerfight](https://github.com/acmerfight) 贡献）
- 修复当更改在行首插入文本时，渲染的编辑 diff 丢失共享缩进的问题（[#9274](https://github.com/earendil-works/pi/pull/9274)，由 [@dannote](https://github.com/dannote) 贡献）
- 修复当较早的输出块已被丢弃时，`!` 和 `!!` 命令省略截断通知和完整输出文件链接的问题（[#10165](https://github.com/earendil-works/pi/pull/10165)，由 [@acmerfight](https://github.com/acmerfight) 贡献）
- 修复扩展选择对话框增长超出终端高度的问题；它们现在显示最多十个选项的滚动窗口（[#11072](https://github.com/earendil-works/pi/pull/11072)，由 [@DivineDominion](https://github.com/DivineDominion) 贡献）
- 修复 `pi config` 忽略 `keybindings.json` 中自定义按键绑定的问题（[#11651](https://github.com/earendil-works/pi/issues/11651)）
- 修复通过符号链接指向同一 `auth.json` 的并发 OAuth 刷新问题，做法是在解析后的文件上共享锁（[#11655](https://github.com/earendil-works/pi/issues/11655)）
- 修复提供商连接错误把底层原因（如连接被拒绝或证书错误）隐藏在通用消息之后的问题（[#11695](https://github.com/earendil-works/pi/issues/11695)）
- 修复 Ctrl+V 在 Windows 和 WSL 上无法粘贴剪贴板图片或文本的问题；Ctrl+V 和 Alt+V 现在都是那里的默认粘贴快捷键（[#11765](https://github.com/earendil-works/pi/issues/11765)）
- 修复 llama.cpp 连接错误遗漏服务器 URL 和底层网络错误的问题（[#11745](https://github.com/earendil-works/pi/issues/11745)）
- 修复当 `TERM_PROGRAM` 未设置时 Alacritty 超链接未启用的问题；检测现在还会使用 `TERM` 和 `ALACRITTY_WINDOW_ID`（[#11767](https://github.com/earendil-works/pi/issues/11767)）
- 修复 OpenAI Codex SSE 重试在每次退避后保留中止监听器、导致反复重试时监听器堆积的问题（[#11708](https://github.com/earendil-works/pi/issues/11708)）
- Azure OpenAI 模型现在保留 OpenAI 的长上下文价格档，因此超过 272K 输入 token 的请求按 Azure 的长上下文费率计费（[#11948](https://github.com/earendil-works/pi/issues/11948)）
- 修复 Claude 因超出其严格工具限制而拒绝 `strict: "prefer"` 工具后，Anthropic 和 Bedrock 在每个请求中再次严格发送这些工具、每轮浪费一次被拒绝请求（400）的问题。具有相同 `sessionId` 的后续请求现在立即以非严格方式发送这些工具，直到 `cleanupSessionResources(sessionId)`（[#11626](https://github.com/earendil-works/pi/issues/11626)）
- 修复 `Type.BigInt()` 和 `Type.Undefined()` 参数的工具参数被拒绝的问题：它们按 TypeBox 的方式转换（`"42"` 和 `42` 转成 `42n`，`null` 转成 `undefined`），因为 pi-schema 现在支持这两种类型。`Type.Void()` 仍然拒绝每个 JSON 参数。
- 修复 Azure GPT-6 Astra、Luna、Sol、GPT-6.1 Sol 和 GPT-6.1 Terra 使用 272K 上下文窗口而不是 Azure Foundry 部署它们时所用的 1,050,000 token 的问题（[#11742](https://github.com/earendil-works/pi/issues/11742)）
- 修复 OpenRouter 对输出上限接近上下文窗口的模型（如 DeepSeek flash）以 400（`This endpoint's maximum context length is ...`）拒绝请求的问题。OpenRouter 用自己的分词器计算输入，可能比提供商的计算高几个百分点，而 pi 只留了 4,096 token 余量。pi 随后把 400 当作上下文溢出并压缩会话，即使在窗口约 20% 时也如此。默认输出上限现在留出估计输入的 15% 不用，在接近满窗口时最多请求 32,768 个输出 token（[#10497](https://github.com/earendil-works/pi/issues/10497)）
- 修复 Anthropic 非严格工具 schema 丢弃根级 `$defs` 和 `definitions`、导致属性 `$ref` 指向空的问题。Claude 随后为此类工具（在 MCP 服务器中常见）产生错误参数，例如用 JSON 字符串代替对象，一些 Anthropic 兼容网关则直接拒绝该请求（[#9557](https://github.com/earendil-works/pi/issues/9557)）
- 修复当工具列表、系统提示或较早历史变化后，OpenCode Go Claude Haiku 5.5 以 400（`Invalid signature in thinking block ... bound to a different conversation`）失败、导致会话每次重试都失败的问题。OpenCode Go 和 Zen 的 Claude 5.5 模型、Opus 5 和 Fable 5.1 现在使用按消息的力度并发送 `thinking.block_binding: drop_block`，与 Anthropic 提供商相同（[#10954](https://github.com/earendil-works/pi/issues/10954)）
- 修复 Markdown 把 HTML 注释（`<!-- ... -->`）显示为可见文本的问题（[#11710](https://github.com/earendil-works/pi/issues/11710)）
- 修复 codemode 的 `console.*` 输出和抛出的非 Error 值把 `NaN`、`Infinity` 和 `-Infinity` 打印为 `null` 的问题（[#11901](https://github.com/earendil-works/pi/issues/11901)）
- 修复大型 MCP stdio 消息在块到达时被反复复制和扫描、导致工具响应缓慢的问题（[#11761](https://github.com/earendil-works/pi/issues/11761)）
- 修复 MCP Streamable HTTP SSE 回复使用仅 CR 行尾时以「流在未返回响应的情况下结束」失败的问题（[#11764](https://github.com/earendil-works/pi/issues/11764)）
- 修复超大的 MCP SSE 响应在消息大小限制拒绝后仍保持 HTTP 连接打开的问题（[#11729](https://github.com/earendil-works/pi/issues/11729)）
- 修复在 POSIX 上，当服务器主进程已经退出时，MCP stdio 服务器子进程在断开连接或 pi 退出后仍然存活的问题（[#11721](https://github.com/earendil-works/pi/issues/11721)）
- 修复 MCP Streamable HTTP 的 JSON 回复绕过消息大小限制，以及 HTTP 错误缓冲整个响应体的问题。超大的回复和超过前 8 KiB 的错误体内容现在会被取消（[#11335](https://github.com/earendil-works/pi/issues/11335)）
- 修复当 schema 把本地 `$ref` 与相对根 `$id`（如 `schemas/tool.json`）组合时，有效工具参数被拒绝的问题（[#11697](https://github.com/earendil-works/pi/issues/11697)）
- 修复 find 工具在父目录查找期间被取消时启动未跟踪的 `fd` 进程的问题（[#11974](https://github.com/earendil-works/pi/pull/11974)，由 [@petrroll](https://github.com/petrroll) 贡献）

### v1.5.2（2026-11-10）

来源：https://github.com/earendil-works/pi/releases/tag/v1.5.2

#### 新功能

- **Fork 文件夹已消失的会话**：当会话的原始文件夹被移动或删除时，你现在可以把它 fork 到当前文件夹，而不是只能继续，这样以后的恢复不再询问。参见[继续或切换会话](https://github.com/earendil-works/pi/blob/v1.5.2/packages/coding-agent/docs/sessions.md#continue-or-switch-sessions)。

#### 变更

- 当会话的工作目录不再存在时（例如项目文件夹被重命名后），交互模式现在提供 `Continue`、`Fork` 或 `Cancel`，而不是只能继续。`Continue` 像以前一样在当前目录运行会话，不存储该选择；`Fork` 把它作为带有新 ID 的新会话复制到当前目录，类似 `--fork`，因此下次恢复不再询问。这适用于启动时（`--session`、`--resume`）、`/resume`、`/import`，以及来自扩展的 `ctx.switchSession()`（[#11975](https://github.com/earendil-works/pi/pull/11975)，由 [@petrroll](https://github.com/petrroll) 贡献，修复 [#11060](https://github.com/earendil-works/pi/issues/11060)）

#### 修复

- 修复 `/import` 工作目录已不存在的会话时在会话目录留下副本，以及继续它时留下具有相同 ID 的第二个副本（`s.jsonl` 和 `s-1.jsonl`）的问题；失败的副本现在会被删除（[#11975](https://github.com/earendil-works/pi/pull/11975)，由 [@petrroll](https://github.com/petrroll) 贡献，修复 [#11060](https://github.com/earendil-works/pi/issues/11060)）
- 修复 Anthropic OAuth 请求报告过时的 Claude Code 版本的问题
