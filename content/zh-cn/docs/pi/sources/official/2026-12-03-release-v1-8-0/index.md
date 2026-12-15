---
title: "Pi 1.8.0 版本说明"
linkTitle: "1.8.0 版本说明"
date: 2026-12-03
originalTitle: "v1.8.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.8.0"
altUrls: ["https://pi.dev/changelog/releases/1.8.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载 Release v1.8.0 的说明正文；pi.dev/changelog 同版本页内容相同。保留原文章节标题、列表和链接。原文存为 original.md。已翻译。

**内容摘要**：Pi 1.8.0 新增对无状态 MCP `2026-07-28` 修订的支持（服务器拒绝 `initialize` 时自动使用，或在 `mcp.json` 设置 `"protocol": "2026-07-28"`）、`mcp.json` 的 JSON schema、`/model` 列出未加载的 llama.cpp 模型、codemode 图像生成支持只在 `POST /images` 提供的 OpenRouter 图像模型，以及扩展用 `pi.appendUsage()` 记录会话消息未携带的模型用量。破坏性变化有三项：Windows 上 Git Bash 等 `bash.exe` 的 `getShellConfig()` 现在返回 `commandTransport: "env"`，命令放进 `SHELL_COMMAND_ENV_VAR` 指定的环境变量；`SessionManager.open(path)` 未传 `sessionDir` 时新会话建在会话 cwd 的默认目录；OpenRouter 聊天补全图像 API 从 `openrouter-images` 改名为 `openrouter-chat-images`。新增还包括 OpenCode Go 与 OpenCode Zen 的决策模型（`jev-1.14`、`gemini-decision-1`、`gpt-6-luna-decision`，其中 Zen 的 `jev-1.13` 与 `jev-1.13-free` 支持图像）和 Baseten 的五个决策模型供 `models.classify()` / `ctx.modelRegistry.classify()` 使用。另更新 `cross-spawn` 到 7.1.2、`minimatch` 到 11.0.9 修复安全公告，并列出大量修复（终端键盘处理、会话目录误判、HTML 导出 `$` 丢失、各提供商重试等）。

**保留理由**：记录 1.8 在 MCP 无状态修订、Windows Git Bash 启动器契约与 OpenRouter 图像 API 命名上的破坏性变更，以及 `pi.appendUsage()` 进入扩展 API 的版本节点。

---

### 新功能

- **[MCP 2026-07-28](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions)：** Pi 与拒绝 `initialize` 的服务器使用无状态 MCP 修订版对话，或在设置 `"protocol": "2026-07-28"` 时与任何服务器对话。
- **[mcp.json schema](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#configure-servers)：** 向 `mcp.json` 添加 `"$schema": "https://pi.dev/schemas/mcp.schema.json"` 以获得编辑器验证和补全。
- **[`/model` 中未加载的 llama.cpp 模型](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/llama-cpp.md)：** 当路由器自动加载模型时，`/model` 列出 Hugging Face 缓存和 `--models-dir` 中的模型，而不仅是预设。
- **[OpenRouter `/images` 模型](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/codemode.md#generate-images)：** Codemode 图像生成支持仅在 `POST /images` 上提供的 OpenRouter 图像模型。
- **[`pi.appendUsage()`](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/extensions.md#piappendusagerecord)：** 扩展可以记录会话消息未携带的模型用量，例如子智能体的用量；页脚的成本和会话统计会计入它。

### 破坏性变更

- 在 Windows 上，`getShellConfig()` 对 Git Bash 和其他 `bash.exe` 返回 `commandTransport: "env"`，WSL 启动器除外：命令放在新的 `SHELL_COMMAND_ENV_VAR` 导出所命名的环境变量中，而不是放在 `args` 之后。通过 `getShellConfig()` 启动 shell 的扩展必须设置该变量；把命令追加到 `args` 会失败并报错（[#12340](https://github.com/earendil-works/pi/issues/12340)）
- 不带 `sessionDir` 的 `SessionManager.open(path)` 现在在会话 cwd 的默认目录中创建新会话（`/new`、`/fork`、`/clone`），而不是在打开文件的文件夹中。把文件夹作为 `sessionDir` 传入以保留旧行为。`usesDefaultSessionDir()` 现在表示是否给了自定义会话目录，而不是比较文件夹
- 把 OpenRouter 的 chat-completions 图像 API 从 `openrouter-images` 重命名为 `openrouter-chat-images`；`openrouter-images` 现在表示 OpenRouter 的 `POST /images` 端点。为 chat-completions 图像模型配置的 `"api": "openrouter-images"` 的自定义 `models.json` 条目必须改用 `openrouter-chat-images`。pi 1.7.0 保存在模型存储中的图像模型在加载时会迁移

### 新增

- 新增 `SessionManager.getCustomSessionDir()`，返回自定义会话目录（`--session-dir`、`PI_CODING_AGENT_SESSION_DIR` 或 `sessionDir` 设置），或对默认存储返回 `undefined`
- 新增 MCP `2026-07-28`，无状态修订版。Pi 仍以 `initialize` 开始每个连接，因此现有服务器像以前一样工作。拒绝 `initialize` 的服务器会用 `2026-07-28` 对话，并用 `subscriptions/listen` 跟踪它们的工具列表变化；在拒绝 `initialize` 后退出或拒绝 `server/discover` 的 stdio 服务器会再启动一次。`mcp.json` 中的 `"protocol": "2026-07-28"` 对同时支持两个修订版的服务器使用它。见[协议版本](https://github.com/earendil-works/pi/blob/v1.8.0/packages/coding-agent/docs/mcp.md#protocol-versions)。基于 [@dmmulroy](https://github.com/dmmulroy) 的 [#12479](https://github.com/earendil-works/pi/pull/12479)（[#10416](https://github.com/earendil-works/pi/issues/10416)）
- 新增 `pi.appendUsage()`，让扩展可以记录会话消息未携带的模型用量，例如子智能体的用量；页脚的成本和会话统计会计入它（[#12654](https://github.com/earendil-works/pi/issues/12654)，基于 [@brightsparc](https://github.com/brightsparc) 的 [introspection-org/pi#2](https://github.com/introspection-org/pi/pull/2)）
- 发布 `mcp.json` 的 JSON schema：添加 `"$schema": "https://pi.dev/schemas/mcp.schema.json"` 以获得编辑器验证和补全（[#12563](https://github.com/earendil-works/pi/issues/12563)）
- 通过新的 `openrouter-images` API，把仅在 `POST /images` 上提供的 OpenRouter 图像模型添加到 codemode 图像生成
- 添加来自 OpenCode Go（计入 Go 订阅账单）和 OpenCode Zen 的决策模型 `jev-1.14`、`gemini-decision-1` 和 `gpt-6-luna-decision`，用于 codemode 中的 `models.classify()` 和扩展中的 `ctx.modelRegistry.classify()`；Zen 的 `jev-1.13` 和 `jev-1.13-free` 现在也接受图像（[#12484](https://github.com/earendil-works/pi/issues/12484)）
- 添加 Baseten 的决策模型（bison-1、groundhog-1、elephant-1、mammoth-1、joey-1），用于 codemode 中的 `models.classify()` 和扩展中的 `ctx.modelRegistry.classify()`（[#12712](https://github.com/earendil-works/pi/issues/12712)）

### 变更

- 当路由器自动加载模型时，`/model` 现在列出 Hugging Face 缓存和 `--models-dir` 中未加载的 llama.cpp 模型，而不仅是预设；路由器在第一次请求时加载所选模型（[#12730](https://github.com/earendil-works/pi/pull/12730) 由 [@julien-c](https://github.com/julien-c) 提交）
- 把 `opencode` 默认模型从已移除的 `kimi-k2.7-code` 改为 `kimi-k3.1-pro`
- 为 GHSA-ghv9-86vm-4v8m（在 Windows 上通过 `cmd.exe` 启动批处理文件时的命令注入）将 `cross-spawn` 更新到 7.1.2。在 Windows 上，带有嵌入参数的 MCP `command`（例如 `"npx -y foo"`）现在会被整体引用为一条命令并失败，与 Linux 上已有的行为一致；请把参数放到 `args` 中（[#12729](https://github.com/earendil-works/pi/issues/12729)）
- 为 GHSA-cf2h-pxjq-68xw、GHSA-hqmv-qgp3-jx75 和 GHSA-c859-jr93-m5j4（长通配符模式编译缓慢以及模式缓存导致内存增长）将 `minimatch` 更新到 11.0.9。在 Windows 上，模型选择、包过滤器和 `find` 中会展开为超过 100,000 个模式的 glob 模式现在会失败并报错，而不是挂起

### 修复

- 修复了 `/login llama.cpp` 在其目录刷新完成之前报告未加载任何模型的问题；引导现在会等待刷新完成，并在有可用模型时指向 `/model`（[#12730](https://github.com/earendil-works/pi/pull/12730) 由 [@julien-c](https://github.com/julien-c) 提交）
- 修复了用另一个工作目录恢复的会话（例如在缺失 cwd 提示中选择「在当前 cwd 中继续」之后）被误认为存储在自定义 `--session-dir` 中的问题：`/new`、`/fork` 和 `/clone` 会保存到旧项目的文件夹，`/resume` 的 All 只列出那个文件夹，恢复提示会添加 `--session-dir`。此类会话的 `/clone` 和 `/fork` 也会回到缺失的 cwd。打开会话不再创建其会话目录；它会在写入第一个会话文件时创建。从会话目录外打开的会话（`pi --session <path>`）的恢复提示会给出该路径。基于 [@juanibiapina](https://github.com/juanibiapina) 的 [#11562](https://github.com/earendil-works/pi/pull/11562)
- 修复了在启动 shell 时不带 WSL 环境变量的终端中（例如从 systemd 用户服务启动）WSL 检测的问题：Windows 键位默认值（`alt+v` 图像粘贴、`ctrl+q` 后续消息）以及 `/mnt/<drive>` 下仓库的页脚分支轮询现在也在那里生效，因为所有 WSL 检查共享一个检测，回退到 `/proc/version`。
- 修复了 HTML 导出从会话成本中丢失 `$` 以及改变嵌入的 highlight.js 的问题，原因是插入文件中的 `$$` 和 `$&` 被展开为替换模式（[#12608](https://github.com/earendil-works/pi/issues/12608)，[@acmerfight](https://github.com/acmerfight) 的 [#12609](https://github.com/earendil-works/pi/pull/12609)）
- 修复了 codemode 的 `models.classify()` 和 `models.generateImages()` 不传递当前会话 ID 的问题
- 修复了预填充字段（`/model <term>` 和 `/login <provider>` 搜索、会话重命名、`/tree` 标签，以及带初始值的扩展输入对话框）打开时光标位于文本之前的问题，导致 `/model son` 之后输入 `net` 搜索的是 `netson`（[#12676](https://github.com/earendil-works/pi/issues/12676)，[@acmerfight](https://github.com/acmerfight) 的 [#12677](https://github.com/earendil-works/pi/pull/12677)）
- 修复了清空或预填充输入框的对话框中的撤销问题（例如 `/login` 步骤和 `/scoped-models` 搜索），它之前会跳过已清空或预填充的值并恢复旧文本，且下一次删除或粘贴会与更改前的文本混合
- 修复了 `/tree` 分支摘要遗漏所选用户或自定义消息的问题，该消息会离开上下文并回到编辑器，因此摘要从未说明被放弃的分支被要求做什么。`session_before_tree` 处理器现在在 `preparation.entriesToSummarize` 中收到该消息，`preparation.commonAncestorId` 是其父级（[#12576](https://github.com/earendil-works/pi/issues/12576)，[@acmerfight](https://github.com/acmerfight) 的 [#12577](https://github.com/earendil-works/pi/pull/12577)）
- 修复了在 `/tree` 中选择作为当前叶子的用户或自定义消息时什么都不做的问题；它现在移到该消息的父级并把其文本放进编辑器，就像其他任何用户消息一样
- 修复了 Windows 上 Git Bash 下 bash 命令在超过约 8 KB 或由不带空格的换行分隔词组成时只部分运行、退出码为 0 的问题（[#12340](https://github.com/earendil-works/pi/issues/12340)）
- 修复了 pi 在其终端未收到 SIGHUP 就消失时（例如 Windows 控制台宿主机退出）立即退出而不保存被中止的回合或发出 `session_shutdown` 的问题。pi 现在运行与 SIGHUP 相同的会话清理，不写入终端，并在最多 5 秒后以 129 退出。下一次启动会显示 pi 退出的原因，例如 `pi exited on ... because its terminal went away (write EPIPE)`。不是来自终端的未捕获 `EPIPE` 或 `EIO`（例如写入已退出的子进程）现在报告为崩溃，而不是静默退出（[#12317](https://github.com/earendil-works/pi/issues/12317)）
- 修复了声明名为 `tools` 或 `console` 的 `const` 或 `let` 的 codemode 脚本在运行前以 `SyntaxError: invalid redefinition of parameter name` 失败的问题（[@arajkumar](https://github.com/arajkumar) 的 [#11878](https://github.com/earendil-works/pi/pull/11878)）
- 修复了未加载的 llama.cpp 模型在未配置上下文大小时得到 128000 token 上下文窗口的问题：Pi 现在使用路由器为它们报告的已训练上下文长度（`GET /models` 中的 `context_length`）
- 修复了同一 tick 中到达空闲会话的两个 `prompt()` 调用都启动一次运行，导致第二个以 `Agent is already processing a prompt` 失败的问题；第二个提示现在按其 `streamingBehavior` 排入第一次运行（[#12186](https://github.com/earendil-works/pi/issues/12186)）
- 修复了在使用 xterm `modifyOtherKeys` 的终端（xterm、tmux、VS Code、GNOME Terminal、Apple Terminal）中，对话框和搜索框（例如 `/login`、`/resume`、`/model` 和 `/settings`）无法输入带移位字符（大写字母、`"`、`:`）的问题，以及在这些终端和 Kitty 键盘协议下 `/tree` 搜索忽略按键的问题（[#12727](https://github.com/earendil-works/pi/issues/12727)，[@acmerfight](https://github.com/acmerfight) 的 [#12728](https://github.com/earendil-works/pi/pull/12728)）
- 修复了在使用 Kitty 键盘协议或 xterm `modifyOtherKeys` 时，对话框、搜索框和 `/tree` 搜索中 Shift+Backspace 和 Shift+Delete 什么都不做的问题；它们现在像编辑器中一样删除，通过 `tui.editor.deleteCharBackward` 和 `tui.editor.deleteCharForward` 默认值（[#12727](https://github.com/earendil-works/pi/issues/12727)）
- 修复了 `overlay-test` 和 `overlay-qa-tests` 示例扩展丢弃以 Kitty CSI-u 或 xterm `modifyOtherKeys` 序列发送的按键的问题
- 修复了 `pi auth print-api-key` 和 `print-bearer-token` 在带 `--model` 且没有 `--provider`、且密钥来自环境变量或 `models.json` 的 `apiKey` 时以 `Model "..." not found` 失败的问题（[#12667](https://github.com/earendil-works/pi/issues/12667)）
- 修复了每个已加载技能都在内存中保留整个 `SKILL.md`（每个活动会话一份）的问题（[#12649](https://github.com/earendil-works/pi/issues/12649)）
- 修复了 OpenAI Codex WebSocket 会话在上下文增长导致输出 token 限制缩小时每轮都重发完整历史的问题（[#12444](https://github.com/earendil-works/pi/issues/12444)）
- 修复了通过 OpenRouter 或 Bifrost（`openai-completions`）从 Claude 得到的思考签名在 `reasoning_details` 条目之间被丢弃或合并的问题（[#9534](https://github.com/earendil-works/pi/issues/9534)，[#12615](https://github.com/earendil-works/pi/issues/12615)）
- 修复了 Google `MALFORMED_RESPONSE` 停止（`Provider stopped with: MALFORMED_RESPONSE`）不会自动重试的问题（[#12622](https://github.com/earendil-works/pi/issues/12622)）
- 修复了 OpenCode Go 的请求体限制（`decoded body exceeds 50331648 bytes`）被重试而不是触发压缩的问题（[#12625](https://github.com/earendil-works/pi/issues/12625)）
- 修复了 Amazon Bedrock `Too many tokens` 限流错误不会自动重试的问题（[@acmerfight](https://github.com/acmerfight) 的 [#12574](https://github.com/earendil-works/pi/pull/12574)）
- 修复了 `upstream_error: upstream SSE stream failed` 网关错误不会自动重试的问题（[#12605](https://github.com/earendil-works/pi/issues/12605)）
- 修复了同一进程中第二次为 OpenAI Codex、Anthropic 或 Radius 运行 `/login` 时以 `State mismatch.` 失败并一直等到超时的问题（[#12724](https://github.com/earendil-works/pi/issues/12724)）
- 修复了 DeepSeek 提示更新以错误形式发送的问题：`deepseek-flash` 现在原地获得它们并保留其缓存前缀，`deepseek-v4-pro` 获得一个合并的开头提示（[#12658](https://github.com/earendil-works/pi/issues/12658)）
- 修复了模型省略可选参数时 Groq 以 HTTP 400 `missing properties` 拒绝工具调用的问题（[#12653](https://github.com/earendil-works/pi/issues/12653)）
- 修复了 Gemini 3+ 在返回 URL 安全 base64 思考签名的 Gemini 兼容宿主上回答工具调用后续问题时出现 `400 INVALID_ARGUMENT` 的问题（[#12637](https://github.com/earendil-works/pi/issues/12637)）
- 修复了在 GNU screen 下继承的 `COLORTERM` 声明 truecolor 时 TUI 渲染没有颜色的问题；pi 现在在那里使用 256 色，除非 `PI_TRUE_COLOR=1` 或 `terminal.trueColor` 选择启用（[#10618](https://github.com/earendil-works/pi/issues/10618)）
- 修复了引用列表在项目符号后丢失引号颜色，以及引用内的 HTML 和 LaTeX 块不使用引用颜色的问题（[#12663](https://github.com/earendil-works/pi/issues/12663)）
- 修复了 `@` 文件自动补全把以 `-` 开头的查询作为选项传给 `fd`，导致 `@-test` 什么都不显示、`@-u` 列出被忽略文件的问题（[#12719](https://github.com/earendil-works/pi/issues/12719)，[@acmerfight](https://github.com/acmerfight) 的 [#12720](https://github.com/earendil-works/pi/pull/12720)）
