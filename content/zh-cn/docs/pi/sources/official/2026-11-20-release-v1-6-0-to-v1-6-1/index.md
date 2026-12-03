---
title: "Pi 1.6.0–1.6.1 版本说明"
linkTitle: "1.6.0–1.6.1 版本说明"
date: 2026-11-20
originalTitle: "v1.6.0, v1.6.1"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.6.0"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.6.1", "https://pi.dev/changelog/releases/1.6.0", "https://pi.dev/changelog/releases/1.6.1"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
updatedAt: "v1.6.1（2026-11-25）"
dateNote: "date 取 v1.6.0 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.6.0、v1.6.1 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.6.0 的新功能是 GPT-6.2 Astra 与 GPT-6.2 Sol，在 `openai`、`azure`、`openai-codex` 上可用，两者拒绝 `none` 与 `minimal` 推理强度因而没有 `off` 思考级别，GPT-6.2 Sol 成为这三个 provider 的默认模型。其破坏性变更是扩展组件的 `render()` 现在返回 `readonly string[]`，`Container` 在子组件未变时返回同一缓存数组，原地修改渲染输出的扩展须先复制。其他变更包括 find 工具的路径模式改为相对搜索目录（`src/*.ts` 不再匹配 `pkg/src/a.ts`，需用 `**/src/*.ts`）、Anthropic 消息线程对任何 baseUrl 在 api.anthropic.com 的 provider 默认开启、llama.cpp 扩展默认端口改为 9931、新增 OpenAI 丢弃推理项时的会话提示，以及更新 `undici` 修复安全公告。v1.6.1 新增 codemode `models.classify()` 可调用的 GitHub Copilot `gpt-6-luna-decisions` 与 Radius 决策模型，结果含 `responseId`；破坏性变更是 `showCacheMissNotices` 被拆为 `notices.cacheMisses`、`notices.cacheWarming`、`notices.compactionCosts`、`notices.reasoningDrops` 四项（旧值自动迁移，`getShowCacheMissNotices()` 等 API 移除）；还新增 `blockedKind`、bash 工具的 `full_output_error`，`after_provider_response` 对 4xx/5xx 与重试也触发，并修复了 Codex 上思考级别变更与 GPT-6.2 系统提示的缓存命中问题。

**保留理由**：记录了 prompt cache 失效的可观测性设计、扩展渲染契约、find/grep 工具语义、工具输出截断落盘失败的反馈，以及 provider 响应钩子的扩展点。

---

### v1.6.0（2026-11-20）

来源：https://github.com/earendil-works/pi/releases/tag/v1.6.0

#### 新功能

- **GPT-6.2 Astra 与 GPT-6.2 Sol**：两个模型都可在 `openai`、`azure` 和 `openai-codex` 提供方（provider）上使用，GPT-6.2 Sol 现在是这三者的默认模型。见 [Providers](https://github.com/earendil-works/pi/blob/v1.6.0/packages/coding-agent/docs/providers.md)。

#### 破坏性变更

- 扩展组件：`render()` 现在返回 `readonly string[]`，`Container` 在子组件未变时返回同一个缓存数组。原地修改渲染输出的扩展，包括 `Container` 子类中的 `super.render()` 或内嵌组件的输出，必须先复制一份（[#9549](https://github.com/earendil-works/pi/issues/9549)）

#### 新增

- 在 `openai`、`azure` 和 `openai-codex` 提供方中新增 GPT-6.2 Astra 与 GPT-6.2 Sol。两者都拒绝 `none` 和 `minimal` 推理强度（reasoning effort），因此 `off` 思考级别不可用。Azure 以 1.05M 上下文窗口提供它们；Codex 提供 GPT-6.2 Sol 时为 500K，提供 GPT-6.2 Astra 时为 272K
- 在 Qwen Token Plan Individual 提供方中新增 `qwen4-max-preview`（[#12259](https://github.com/earendil-works/pi/issues/12259)）
- 在 Qwen Token Plan Individual 提供方中新增 `deepseek-v4.1-flash` 和 `deepseek-v4.1-flash-1017`，以及按套餐区分的密钥变量 `QWEN_TOKEN_PLAN_TEAM_API_KEY`、`QWEN_TOKEN_PLAN_TEAM_CN_API_KEY`、`QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY` 和 `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY`；共享的 `QWEN_TOKEN_PLAN_API_KEY` 和 `QWEN_TOKEN_PLAN_CN_API_KEY` 仍然有效（[#11773](https://github.com/earendil-works/pi/issues/11773)）
- 当 OpenAI 从请求中丢弃推理项时，新增一条会话记录提示，例如在 GPT-6.2 上压缩之后出现 `OpenAI dropped 2 reasoning items: prefix_mismatch (details in session)`。与 Anthropic 思考提示一样，它在 `showCacheMissNotices` 打开时显示，且仅在丢弃的项多于上一次响应时显示。两种提示现在都会说明原因

#### 变更

- Qwen Token Plan 提供方现在使用当前的网关（国际站 `token-plan.maas.qwencloudapi.com`，中国站 `token-plan.maas.qianwenaiapi.com`），`qwen-token-plan` 和 `qwen-token-plan-cn` 更名为 "Qwen Token Plan Team" 和 "Qwen Token Plan Team CN"。提供方 ID 未变，旧的 `aliyuncs.com` 主机仍然可用（[#11773](https://github.com/earendil-works/pi/issues/11773)）
- 因安全公告 GHSA-mqg3-3v4r-cm32、GHSA-7xg3-fphp-28hg、GHSA-5rm8-gv32-r954、GHSA-9v6h-8rgp-m69f、GHSA-3g9m-rv3r-w5w2 和 GHSA-r4pc-4jcp-7pqc，将 `undici` 更新到 8.12.4（[#12200](https://github.com/earendil-works/pi/issues/12200)）
- `openai`、`azure` 和 `openai-codex` 提供方的默认模型现在是 GPT-6.2 Sol（`gpt-6.2-sol`），不再是 GPT-6.1 Sol，价格相同
- find 工具的路径模式现在相对于搜索目录，与 grep 的 `glob` 一致：`src/*.ts` 能找到 `src/a.ts`，但不再能找到 `pkg/src/a.ts`；要在任意深度匹配请用 `**/src/*.ts`。不含 `/` 的模式仍然匹配任意深度的文件名（[#12066](https://github.com/earendil-works/pi/issues/12066)）
- llama.cpp 扩展现在默认连接 `http://127.0.0.1:9931`，即当前 llama-server 的默认端口，而不再是 8080 端口（[#12001](https://github.com/earendil-works/pi/pull/12001)，由 [@julien-c](https://github.com/julien-c) 提交）
- 现在对任何 baseUrl 在 api.anthropic.com 的提供方都默认开启 Anthropic 消息线程，而不再只限于 `anthropic` 提供方（[#11987](https://github.com/earendil-works/pi/issues/11987)）
- 退出时打印的 resume 命令现在单独一行，位于 `To resume this session:` 之后，因此可以三击选中（[#12237](https://github.com/earendil-works/pi/issues/12237)）

#### 修复

- 修复 `read` 会记录一条「当前模型不支持图像」的备注、而该备注在切换到视觉模型后又被作为过期文本回放给模型的问题。对于没有图像输入的模型，图像仍会在每次请求时替换为占位符，读取结果现在只在 TUI 中显示该警告，折叠时也显示（[#12131](https://github.com/earendil-works/pi/issues/12131)）
- 修复当扩展在 `session_start` 时只停用自己的工具（pi-web-access 和 pi-subagents 在 `toolActivation: "auto"` 模式下就是这样）时，由 `tool_search` 加载的 MCP 工具在 resume 和 `/reload` 时被丢弃的问题（[#11996](https://github.com/earendil-works/pi/issues/11996)）
- 修复独立二进制无法解析入口点在 `package.json` 的 `main` 或 `exports` 中声明的扩展 npm 依赖（例如 `shiki`、`yaml`、`graceful-fs`）的问题，包括从其他依赖内部发起的导入（[#12012](https://github.com/earendil-works/pi/issues/12012)）
- 修复 find 工具对以 `./` 开头的模式（例如 `./src/*.ts`）返回无结果的问题（[#12020](https://github.com/earendil-works/pi/issues/12020)）
- 修复在打开文件期间取消 `read` 工具调用时，pi 因未捕获的 `AbortError` 退出的问题（[#11956](https://github.com/earendil-works/pi/issues/11956)）
- 修复会话选择器在跳过不是会话的 `.jsonl` 文件后取消加载时，pi 因未捕获的 `AbortError` 退出的问题，并修复这类文件一直保持打开的问题（[#11956](https://github.com/earendil-works/pi/issues/11956)）
- 修复 GitHub CLI 启动失败时 `/share` 导致 pi 崩溃的问题
- 修复 Windows 托管安装上执行 `pi update` 时，如果 PATH 中较旧的系统 Node.js 排在安装器自带的独立 Node.js 之前，会报 "Could not verify managed Pi" 而失败的问题（[#12048](https://github.com/earendil-works/pi/issues/12048)）
- 修复 `/export` 生成的 HTML 在自定义工具输出的链接周围显示原始终端超链接转义码的问题；链接现在可以点击（[#12003](https://github.com/earendil-works/pi/issues/12003)）
- 修复当输出以超过约 100KB 的单行结尾时（例如在压缩文件中的 `grep` 匹配），bash 工具返回空输出并带有类似 `[Showing lines 3-2 of 2]` 的页脚的问题；现在会显示该行的末尾（[#12062](https://github.com/earendil-works/pi/issues/12062)）
- 修复内容为 "Connection closed." 的提供方错误不会触发自动重试的问题（[#12064](https://github.com/earendil-works/pi/issues/12064)）
- 修复删除或重命名会话后列表重新加载时，`/resume` 有时会选中一个无关会话的问题（[#12106](https://github.com/earendil-works/pi/issues/12106)）
- 修复 Groq 的 Qwen 模型报 `400 Unexpected message role` 失败的问题；OpenAI 之外的 OpenAI 兼容提供方现在会收到带 `system` 角色的系统消息（系统提示和对话中途的系统消息）（[#10741](https://github.com/earendil-works/pi/issues/10741)）
- 修复类似 `No models match pattern "github-copilot/nope"` 的 `enabledModels`/`--models` 警告会在每次 `/new`、`/resume` 和 `/fork` 时覆盖写入交互式 TUI，从而在全屏模式下留下残留行的问题。警告现在只在启动时显示一次，交互模式下显示在聊天中，其他模式下写到 stderr；RPC 模式不再为每次 `new_session`、`switch_session` 或 `fork` 重复写到 stderr（[#11264](https://github.com/earendil-works/pi/issues/11264)）
- 修复 find 工具会穿过搜索路径之上的文件夹来匹配路径模式的问题：项目位于 `~/src/app` 时，`src/**/*.ts` 会返回项目里所有 `.ts` 文件（[#12066](https://github.com/earendil-works/pi/issues/12066)）
- 修复渲染非常大的 edit diff 时 pi 因 `RangeError: Maximum call stack size exceeded` 崩溃的问题，例如编辑含有数兆字节单行的文件之后，以及之后每次 resume 该会话时（[#8036](https://github.com/earendil-works/pi/issues/8036)）
- 修复在一批工具调用期间按 Esc 会让尚未开始的调用在会话中没有结果的问题；它们现在会得到一个 "Operation aborted" 结果（[#9986](https://github.com/earendil-works/pi/issues/9986)）
- 修复无法解析的 `CHANGELOG.md`（pi 自身的或扩展包的）会在交互式 TUI 上打印 `Warning: Could not parse changelog` 的问题；现在不再显示变更日志说明（[#11264](https://github.com/earendil-works/pi/issues/11264)）
- 修复以下问题：用 `/new`、`/resume`、`/fork` 或 RPC 的 `new_session`、`switch_session`、`fork` 替换会话时发现的问题从不显示，例如项目扩展在 `/resume` 到另一个项目后加载失败，或设置变更后某个 `enabledModels` 模式匹配不到任何模型。交互模式现在在聊天中显示它们，print、JSON 和 RPC 模式写到 stderr；已经报告过的问题不会重复。SDK 宿主可以在启动时以及每次替换之后调用新的 `AgentSessionRuntime.takeUnreportedDiagnostics()`，每个诊断只获取一次
- 修复 RPC 的 `new_session`、`switch_session`、`fork` 和 `clone` 会为新会话运行两次扩展的 `session_start` 和 `resources_discover` 处理程序的问题。RPC 客户端现在还会收到 `session_start` 处理程序发出的事件，例如它们追加条目时的 `entry_appended`（[#10470](https://github.com/earendil-works/pi/issues/10470)）
- 修复扩展的 `pi.events` 处理程序抛出的异常会通过 `console.error` 打印到交互式 TUI 上的问题。现在它像其他扩展错误一样报告：交互模式下显示在聊天中，RPC 模式下作为 `extension_error`，print 模式下作为 `Extension error (...)`。会话已被替换后处理程序才失败的，其错误会被丢弃（[#11264](https://github.com/earendil-works/pi/issues/11264)）
- 修复当 SDK 宿主用 `bindExtensions({})` 绑定扩展时，`AgentSession.reload()` 在已经发出 `session_shutdown` 之后不再向扩展发出 `session_start` 的问题。在 `session_start` 中开始工作的扩展（例如连接服务器的 MCP 扩展）在 reload 之后仍然保持停止
- 修复 `--mode json` 在启动时以及扩展替换会话之后，丢弃扩展 `session_start` 处理程序发出的事件（例如它们追加条目时的 `entry_appended`）的问题
- 修复 `Could not restore model <provider>/<model>. Using <fallback>` 只在交互式启动时显示的问题。resume 或 fork 到模型已不存在或未登录的会话时会悄悄切换到另一个模型，而 print、JSON 和 RPC 模式从不显示该提示。现在所有模式都会报告，在启动时以及 `/resume`、`/fork` 和 RPC 的 `switch_session` 或 `fork` 之后
- 修复 pi 在 `/reload`、`/new`、`/resume` 和 `/fork` 期间安装或刷新包（包括临时 `-e git:` 和 `-e npm:` 包）时，git 和 npm 的输出（例如 `Cloning into ...` 或 `added 12 packages`）会绘制到交互式 TUI 上的问题。交互模式下现在会捕获它们的输出，安装失败时报告其末尾部分。在 TUI 启动之前，每次安装改为在 stderr 上宣布 `Installing <source>...`，而不是显示 git 和 npm 输出。git 和 ssh 在交互模式下不能再弹出提示：需要输入密码或口令的包会失败，并提示设置凭据助手或 ssh agent，或者从 shell 运行一次 `pi install <source>`。`pi install` 和 `pi update` 保留实时输出（[#11264](https://github.com/earendil-works/pi/issues/11264)）
- 修复长会话中的全屏滚动会在每次滚轮事件时重新渲染整个会话记录、吃满一个 CPU 核心的问题（[#9549](https://github.com/earendil-works/pi/issues/9549)）
- 修复 `/login`、`/logout`、`/scoped-models` 和 `/resume` 中的搜索会把高亮留在输入前滚动到的行上，导致按 Enter 选中的是落在该行的条目而不是最佳匹配的问题；现在查询会高亮最佳匹配，与 `/model` 一致（[#12245](https://github.com/earendil-works/pi/issues/12245)，[#12246](https://github.com/earendil-works/pi/pull/12246)，由 [@acmerfight](https://github.com/acmerfight) 提交）
- 修复退出 pi、`pi config` 以及 `--resume` 等启动选择器时会丢弃仍排在 stdout 中的终端输出（例如关闭鼠标跟踪和 Kitty 键盘上报的复位序列）的问题；否则 shell 可能把鼠标和按键报告当作文本打印出来。pi 现在在退出或继续之前最多等待一秒，让排队的输出写完（[#12133](https://github.com/earendil-works/pi/issues/12133)）
- 修复在搜索框中用 Left、Right、Home 或 End 移动光标时，高亮会跳回 `/login`、`/logout`、`/model`、`/scoped-models`、`/resume`、`/settings`、按模型设置中的模型选择器以及 `pi config` 的第一个条目的问题（[#12245](https://github.com/earendil-works/pi/issues/12245)）
- 修复 llama.cpp 决策分类器会忽略 llama.cpp 报告的图像输入（例如带 `mmproj` 的 Clef）的问题；`models.classify()` 现在会把它们的图像发送到 `/v1/systemone`（[#12282](https://github.com/earendil-works/pi/issues/12282)）
- 修复从 pi 外部发送 `kill -TSTP` 会让它停止却不恢复终端，导致 shell 提示符下鼠标跟踪和 Kitty 键盘协议仍开着、鼠标移动变成乱码输入的问题。pi 现在像 Ctrl+Z 一样挂起，并在 `fg` 后重绘（[#12283](https://github.com/earendil-works/pi/pull/12283)，由 [@haoqixu](https://github.com/haoqixu) 提交）
- 修复在 `openai-codex` 提供方上更改思考级别会使 GPT-6 模型的提示缓存失效的问题（[#12269](https://github.com/earendil-works/pi/issues/12269)）
- 修复未限定作用域的语法高亮文本会继承终端前景色，在对比度高的工具卡片上变得难以阅读的问题（[#11092](https://github.com/earendil-works/pi/issues/11092)）
- 修复在工具调用期间按 Esc 或提供方报错之后，`/copy` 会说 "No agent messages to copy yet." 的问题；现在会复制上一个回答。RPC 的 `get_last_assistant_text` 也跳过同样的消息（[#12119](https://github.com/earendil-works/pi/issues/12119)，[#12121](https://github.com/earendil-works/pi/pull/12121)，由 [@acmerfight](https://github.com/acmerfight) 提交）
- 修复 `pi.exec` 对被信号结束的命令（例如超时、中止或崩溃）报告退出码 0 的问题；现在像 shell 一样报告 128 加信号编号（SIGTERM 为 143，SIGKILL 为 137）（[#12088](https://github.com/earendil-works/pi/issues/12088)，[#12089](https://github.com/earendil-works/pi/pull/12089)，由 [@acmerfight](https://github.com/acmerfight) 提交）
- 修复 GitHub Copilot 的 Gemini 和 Kimi 模型（`gemini-4-argon`、`gemini-4-carbon`、`gemini-3.8-flash`、`kimi-k3`）忽略思考级别，以及 Copilot 用量总是报告 0 个推理 token 的问题（[#12110](https://github.com/earendil-works/pi/pull/12110)，由 [@DenielC1](https://github.com/DenielC1) 提交）
- 修复只报告 Node socket 错误码的提供方错误（例如 `read ECONNRESET`、`write EPIPE` 或 `connect ETIMEDOUT`）不会触发自动重试的问题（[#12128](https://github.com/earendil-works/pi/issues/12128)）
- 修复当工具 schema 含有不带 `type` 的节点（例如 `items: {}` 或 `Type.Unknown()`）时，OpenAI 会以 400 错误拒绝请求的问题；这类工具现在以非严格模式发送（[#12049](https://github.com/earendil-works/pi/issues/12049)）
- 修复 Mistral Large 4 的工具调用会停滞数分钟的问题；除非设置了 `compat.supportsStrictMode`，Mistral 模型不再收到严格工具（[#12148](https://github.com/earendil-works/pi/issues/12148)）
- 修复非严格的 Anthropic 工具 schema 没有告诉模型禁止额外参数的问题（[#12067](https://github.com/earendil-works/pi/issues/12067)）
- 修复 Responses API 上的 GitHub Copilot 模型（GPT、Grok、MAI-Code）会用空字符串或编造的值填补省略的可选工具参数的问题（[#12286](https://github.com/earendil-works/pi/issues/12286)）
- 修复 OpenAI Codex 的 WebSocket 60 分钟连接上限在流中途（例如长时间思考期间）触发时导致该轮失败的问题；现在会在新连接上重试请求（[#12124](https://github.com/earendil-works/pi/issues/12124)）
- 修复 `openai-codex` 提供方在 GPT-6.2 模型上系统提示几乎得不到提示缓存命中（prompt cache）的问题（[#12273](https://github.com/earendil-works/pi/issues/12273)）
- 修复 `openai-codex` 提供方忽略模型的 `maxTokens` 的问题
- 修复全屏模式下 Kitty 图像在窗口调整大小等完整重绘之后消失的问题（[#12010](https://github.com/earendil-works/pi/issues/12010)）
- 修复 Markdown 中多行内联图像之后的文本绘制到图像上的问题（[#12017](https://github.com/earendil-works/pi/issues/12017)）
- 修复 Kitty 和 iTerm2 图像会覆盖绘制在其上的浮层的问题（[#11584](https://github.com/earendil-works/pi/issues/11584)）
- 修复对绝对路径（`look at /tmp/fi`）的 Tab 路径菜单或斜杠命令参数菜单（`/open /tm`）按 Enter 时会提交提示而不是接受补全的问题（[#12309](https://github.com/earendil-works/pi/issues/12309)，[#12312](https://github.com/earendil-works/pi/pull/12312)，由 [@acmerfight](https://github.com/acmerfight) 提交）

#### 移除

- 从 Qwen Token Plan Team 提供方中移除已退役的 `deepseek-v3.2` 和 `deepseek-v4-flash`；请使用 `deepseek-v4-flash-0731` 或 `deepseek-v4.1-flash`（[#11773](https://github.com/earendil-works/pi/issues/11773)）

### v1.6.1（2026-11-25）

来源：https://github.com/earendil-works/pi/releases/tag/v1.6.1

#### 新功能

- **codemode 中的决策模型**：GitHub Copilot 的 `gpt-6-luna-decisions` 和 Radius 决策模型可以从 codemode 的 `models.classify()` 调用，结果包含提供方的 `responseId`。见 [Classify](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/codemode.md#classify)。
- **每条会话记录提示单独设置**：缓存未命中、缓存预热、压缩成本和推理丢弃各自在 `/settings` 的 Notices 下有独立设置。见 [Model and thinking](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/settings.md#model-and-thinking)。
- **给扩展用的对话框状态类型**：`ctx.ui.select()`、`ctx.ui.confirm()` 和 `ctx.ui.input()` 接受 `blockedKind`，因此支持程序状态的终端可以把对话框显示为权限请求、提问或登录。见 [Program Status Kind](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/extensions.md#program-status-kind)。

#### 破坏性变更

- 用每条会话记录提示一项设置取代 `showCacheMissNotices`：`notices.cacheMisses`、`notices.cacheWarming`、`notices.compactionCosts` 和 `notices.reasoningDrops`，在 `/settings` 的 Notices 下配置。已有的 `showCacheMissNotices` 值会迁移到全部四项。`SettingsManager.getShowCacheMissNotices()` 和 `setShowCacheMissNotices()` 已移除；请改用 `getNotices()` 和 `setNotice()`

#### 新增

- 在 `models.json` 中为 `google-generative-ai` 和 `google-vertex` 模型新增 `compat.supportsStrictMode`，使以不带版本号的 ID 提供的 Gemini 3+ 模型可以使用严格工具（[#12321](https://github.com/earendil-works/pi/issues/12321)）
- 为 `ctx.ui.select()`、`ctx.ui.confirm()` 和 `ctx.ui.input()` 新增 `blockedKind` 选项，用来设置对话框报告的被阻塞程序状态（OSC 7501）类型，例如为批准某个动作的选择框设置 `"permission"`。见 [Dialogs](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/extensions.md#program-status-kind)
- 在 bash 工具的结构化输出中新增 `full_output_error`，并在其 details、`BashResult` 和 `BashExecutionMessage` 中新增 `fullOutputError`，用于在截断输出无法保存到临时文件时给出原因。被截断且未保存文件的用户 bash 输出现在会在模型上下文和 TUI 中说明这一点（[#10585](https://github.com/earendil-works/pi/issues/10585)）
- 为 GitHub Copilot 新增 `gpt-6-luna-decisions` 决策模型，可从 codemode 的 `models.classify()` 以文本和图像调用（[#12395](https://github.com/earendil-works/pi/issues/12395)）
- 在 Radius 提供方上新增决策模型，可从 codemode 的 `models.classify()` 调用
- 在 codemode 的 `models.classify()` 结果中新增 `responseId`。OpenRouter 的 System One 用它填入生成 ID，其计费成本取代目录估算。见 [codemode](https://github.com/earendil-works/pi/blob/v1.6.1/packages/coding-agent/docs/codemode.md)

#### 变更

- 将默认 Mistral 模型从 `devstral-medium-latest` 改为 `mistral-medium-latest`，因为 Mistral 已退役 Devstral，模型目录也不再列出它
- `after_provider_response` 现在也会在 HTTP 错误响应（4xx/5xx）以及 OpenAI、Azure OpenAI、Anthropic 和 Google 模型的每次重试尝试时触发，与它对 OpenAI Codex、Mistral、Radius 和 Amazon Bedrock 已有的行为一致，使扩展可以读取被限流请求的状态码和 `retry-after`（[#12376](https://github.com/earendil-works/pi/issues/12376)）
- 首次设置现在显示彩色的 pi 标志，并且只询问分析（analytics）相关选项；主题默认使用系统主题，跟随终端的颜色

#### 修复

- 修复在 `google` 和 `google-vertex` 提供方上为 Gemini 4 Hydrogen 和 Neon 选择 `xhigh` 思考级别时报 `Unsupported Google thinking level mapping ... xhigh -> xhigh` 失败的问题（[#12184](https://github.com/earendil-works/pi/issues/12184)）
- 修复上次压缩之后条目非常多的会话（约 12 万条或更多）在构建上下文时因 `RangeError: Maximum call stack size exceeded` 加载失败的问题（[#12154](https://github.com/earendil-works/pi/issues/12154)）
- 修复在终端输入处理之外（例如在命令处理程序的 `await` 之后）调用 `ctx.ui.pasteToEditor()` 和 `ctx.ui.setEditorText()` 时编辑器不会重绘的问题（[#12295](https://github.com/earendil-works/pi/issues/12295)）
- 修复当输出以超过 50KB 的一行结尾、后面跟一个空行时，bash 工具返回 `(no output)` 的问题；现在会显示该行的末尾（[#12350](https://github.com/earendil-works/pi/issues/12350)）
- 修复 `/tree` 导航会在每次导航时把分支的提示再次加入上箭头历史的问题；已在历史中的提示现在会移到最近位置，而不是重复出现（[#12279](https://github.com/earendil-works/pi/issues/12279)）
- 修复在 Windows 上关闭控制台窗口或终端标签页会跳过 `session_shutdown`，并让 bash 工具启动的命令继续运行（例如 `bash -c "sleep 300"` 启动的 `sleep 300`）的问题。pi 现在在 Windows 上像在 POSIX 上一样处理 SIGHUP，并在退出前等待 `taskkill` 结束。在有 `!` 命令运行时用 Ctrl+D 或 `/quit` 退出，或在 `bash` 命令运行时结束 RPC 模式，在 Windows 上也不再让该命令继续运行
- 修复 `AuthStorage` 的合并重载测试在文件时间戳精度较低的系统上间歇性失败的问题（[#12190](https://github.com/earendil-works/pi/issues/12190)）
- 修复 models.json schema 和文档中关于 `thinkingLevelMap` 的说明暗示 pi 不支持 `xhigh` 和 `max` 思考级别的问题；现在说明它们是可选启用，且只在映射后提供，模型指南也解释了如何映射思考级别（[#12281](https://github.com/earendil-works/pi/issues/12281)）
- 修复比终端宽的 Mermaid 图表会毫无解释地回退到源代码的问题；现在会提示图表需要多少列（[#12324](https://github.com/earendil-works/pi/issues/12324)）
- 修复在 Wayland 上复制时，`wl-copy` 根据复制的文本猜出非文本 MIME 类型（例如对以 `def` 开头的文本猜成 `application/x-ruby`），导致 Klipper 等剪贴板管理器丢弃内容、复制静默失败的问题；pi 现在以 `text/plain` 复制（[#12446](https://github.com/earendil-works/pi/pull/12446)，由 [@ttempaa](https://github.com/ttempaa) 提交）
- 修复当 bash 工具或 `!` 命令无法写入其完整输出临时文件（例如 `/tmp` 已满、超出每用户配额或不可写）时 pi 崩溃的问题；两者现在都会保留截断的输出，并说明完整输出为何无法保存。打开外部编辑器和 `/share` 现在会报告这类失败而不是崩溃（[#10585](https://github.com/earendil-works/pi/issues/10585)）
- 修复当存储的 `auth.json` 密钥是失败的 `!command` 时，`/login` 仍把提供方显示为已配置，而请求却因 `No API key found` 失败的问题。`/login` 现在显示 `stored key did not resolve`，`getProviderAuthStatus()` 返回 `{ configured: false, source: "stored" }`，并且在 `/login` 中再次输入同样的 `!command` 会重新运行它，而不是复用缓存的失败结果（[#12164](https://github.com/earendil-works/pi/issues/12164)）
- 修复从 WSL 中运行 Windows 安装的 pi 时，`pi update` 会用 Linux 的 npm 重建该安装的问题；现在会停止并说明不支持从 WSL 运行 Windows 安装（[#12172](https://github.com/earendil-works/pi/issues/12172)）
- 修复在 Windows 的 Tabby 中右键粘贴会插入两次剪贴板内容的问题，因为 Tabby 自身也会在右键时粘贴（[#12406](https://github.com/earendil-works/pi/issues/12406)）
- 修复在交互模式启动之前显示的对话框（例如项目信任提示、缺少会话文件夹提示和首次设置）不报告 `blocked` 程序状态（OSC 7501）的问题。多行对话框标题的被阻塞消息现在只取第一行，例如用 `Trust project folder?` 而不是文件夹路径和说明。项目信任提示和首次设置报告 `kind=permission`（[#12439](https://github.com/earendil-works/pi/issues/12439)）
- 修复 GitHub Copilot 会列出账户无法使用的决策模型的问题，例如在不包含该模型的套餐账户上列出 `microsoft-decision-1`，而每次调用都以 HTTP 400 失败。在 `/login` 或下一次 token 刷新之后，只列出账户 Copilot 模型目录中的决策模型（[#12395](https://github.com/earendil-works/pi/issues/12395)）
- 修复 Windows 上的 bash 工具找不到安装在 Program Files 之外的 Git for Windows，转而通过 WSL 启动器 `System32\bash.exe` 运行命令的问题。pi 现在会向 `PATH` 上的 `git.exe` 询问其安装位置（`git var GIT_SHELL_PATH`，Git 2.47+），并优先使用它的 Git Bash，而不是 `PATH` 上的其他 `bash.exe`（[#12408](https://github.com/earendil-works/pi/issues/12408)）
- 修复 RPC 模式、会话加载和 llama.cpp 模型事件在每次收到数据块时都重新扫描不完整行，使大行（例如带图像的消息）耗时随其大小呈二次增长的问题。llama.cpp 模型事件现在还接受单独 CR 行尾和跨数据块拆分的 CRLF（[#12224](https://github.com/earendil-works/pi/issues/12224)）
- 修复在 ctrl+o 设为展开时，`!` 命令输出在压缩、`/reload`、`/resume` 或 `/tree` 之后又变回折叠状态的问题（[#12426](https://github.com/earendil-works/pi/issues/12426)，[#12427](https://github.com/earendil-works/pi/pull/12427)，由 [@acmerfight](https://github.com/acmerfight) 提交）
- 修复更多临时性提供方故障不会自动重试的问题：Cloudflare HTTP 525、网关的 "provider is temporarily unavailable" 和部分响应错误、流式传输期间 Anthropic 的 `api_error` 事件、OpenRouter 的空响应和不带输出的停止、以 `finish_reason: "error"` 结束的流，以及 "request rate increased too quickly" 限流（[#12206](https://github.com/earendil-works/pi/issues/12206)，[#12227](https://github.com/earendil-works/pi/issues/12227)，[#12240](https://github.com/earendil-works/pi/issues/12240)，[#12407](https://github.com/earendil-works/pi/issues/12407)）
- 修复代码在更长的标识符中包含 `request_too_large` 的无关请求错误（例如 `plugin_request_too_large`）会像上下文溢出一样触发压缩并重试的问题（[#12343](https://github.com/earendil-works/pi/issues/12343)，[#12438](https://github.com/earendil-works/pi/pull/12438)，由 [@muyiyr](https://github.com/muyiyr) 提交）
- 修复通过 GitHub Copilot 使用 Claude Sonnet 5.5、以及通过 Cloudflare AI Gateway 和 Vercel AI Gateway 使用 Claude Opus 5.5 和 Sonnet 5.5 时，思考级别设为 `off` 会报 HTTP 400 的问题；在这些模型上选择 `off` 现在会使用支持的最低级别（[#12429](https://github.com/earendil-works/pi/issues/12429)）
- 修复 ID 带前缀的 Gemini 3+ 模型（例如 `vendor-gemini-4-argon`）被当作旧版 Gemini 模型处理的问题：它们现在会获得严格工具、工具调用 ID 以及函数响应中的图像（[#12321](https://github.com/earendil-works/pi/issues/12321)）
- 修复 Google 的提示块被报告为不完整流并重试的问题；错误现在包含块原因和安全评级（[#12330](https://github.com/earendil-works/pi/issues/12330)）
- 修复 `openai-codex` 无论选择哪个思考级别都以 `medium` 开始 GPT-6 请求的问题（[#12361](https://github.com/earendil-works/pi/issues/12361)）
- 修复 OpenAI Codex WebSocket 连接过期后，GPT-6.2 会以 `prefix_mismatch` 丢弃先前推理的问题（[#12367](https://github.com/earendil-works/pi/issues/12367)）
- 修复使用 AWS SSO 配置时，Amazon Bedrock 请求在 `HTTPS_PROXY` 之后挂起的问题（[#12353](https://github.com/earendil-works/pi/issues/12353)）
- 修复在 Cloudflare Workers AI 的 GPT-OSS 120B 和 20B、Granite 4.0 H Micro 以及 Llama 3.3 70B Instruct FP8 Fast 上，工具调用不带文本之后出现 HTTP 400 的问题（[#12194](https://github.com/earendil-works/pi/issues/12194)）
- 修复带 Draft 7 元组的非严格 Anthropic 工具出现 HTTP 400 的问题（[#12212](https://github.com/earendil-works/pi/issues/12212)）
- 修复 OpenAI Decisions 用量丢弃缓存读取和写入 token 的问题（[#12264](https://github.com/earendil-works/pi/issues/12264)）
- 修复带 `fetchModels` 的扩展提供方进行模型查找时耗时随目录规模呈二次增长的问题，此前在约 1 万个模型时会让 pi 阻塞约一秒（[#12311](https://github.com/earendil-works/pi/issues/12311)）
- 修复模型列表仍在提供其提供方已关停的模型的问题：`openai` 和 `azure` 上的 `gpt-5-chat-latest`，Groq 的 `llama-3.1-8b-instant`、`llama-3.3-70b-versatile` 和 `qwen/qwen3.6-27b`，以及未文档化的 `mistral-medium-3.5`（[#12202](https://github.com/earendil-works/pi/issues/12202)）
- 修复数字前有未闭合 `$`（例如 `+$50`）时，段落其余部分的 Markdown 会渲染成原始文本的问题（[#12389](https://github.com/earendil-works/pi/issues/12389)，由 [@wuhaoyujerry](https://github.com/wuhaoyujerry) 提交）
- 修复在支持 OSC 8 超链接的终端中渲染与数兆字节长行相连的裸 URL 会耗尽堆内存的问题（[#12416](https://github.com/earendil-works/pi/issues/12416)）
- 修复向把请求 ID 回显为字符串的服务器发出的 MCP 请求会超时，以及大型 MCP Streamable HTTP 事件会让 pi 阻塞数秒的问题（[#12205](https://github.com/earendil-works/pi/issues/12205)，[#12224](https://github.com/earendil-works/pi/issues/12224)）
