---
title: "设置参考"
linkTitle: "设置参考"
date: 2026-12-15
originalTitle: "Reference"
sourceUrl: "https://docs.grok.com/build/settings/reference"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：参考页按类别列出 Terminal UI 的环境变量与 TOML 配置项：环境变量覆盖路径与认证、模型与更新、工具/沙箱/功能开关、界面外观、MCP 与日志代理，以及 `.cursor/` 和 Claude 兼容扫描开关（默认全部开启）。TOML 部分说明项目 `.grok/config.toml` 只接受 `[mcp_servers]`、`[plugins]` 和 `[permission]`，并列出 `[models]`、`[model.<id>]`、`[mcp_servers.<name>]`、`[tools]`/`[toolset.*]`、`[sandbox]` 及 `sandbox.toml` 自定义 profile、`[session]`/`[cli]`/`[hints]`、`[ui]` 及子节、`[permission]`、`[features]`/`[subagents]`/`[memory]`、`[skills]`/`[plugins]`/`[compat.*]` 的键和默认值。权限规则求值顺序为 deny > ask > allow；沙箱 profile 可继承内置 profile，并支持禁止网络、只读/读写路径与内核级 `deny` 通配路径。

**保留理由**：提供 Grok Build 环境变量、全部主要 TOML 配置键、默认值与沙箱/权限规则的集中参考。

---

参考

本页涵盖 Terminal UI。关于 Agents Window，见 [Agents Window 配置文件](https://docs.grok.com/build/agents-window/reference/permissions)。

## 环境变量

### 路径与认证

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `GROK_HOME` | `~/.grok` | 配置、认证、会话、skills、插件和日志的主目录。 |
| `XAI_API_KEY` | — | 不使用浏览器/会话登录时使用的 API 密钥（CI 和无头环境）。 |

### 模型与更新

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `GROK_DEFAULT_MODEL` | 目录 / 配置 | 会话默认模型（与 `-m` / `--model` 含义相同）。 |
| `GROK_WEB_SEARCH_MODEL` | 内置 | `web_search` 工具使用的模型。 |
| `GROK_MODELS_BASE_URL` | — | 自定义推理基础 URL；模型列表来自 `{base}/models`。 |
| `GROK_MODELS_LIST_URL` | `{GROK_MODELS_BASE_URL}/models` | 当模型列表 URL 与默认不同时覆盖它。 |
| `GROK_XAI_API_BASE_URL` | `https://api.x.ai/v1` | 用于 API 密钥认证的 Grok API 基础地址。 |
| `GROK_DISABLE_AUTOUPDATER` | 未设置（允许更新） | 如果设置，对此进程禁用自动更新器（CI/容器）。 |

### 工具、沙箱与功能

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `GROK_SANDBOX` | `off` | 沙箱配置档（profile）：`off`、`workspace`、`read-only`、`strict`（或自定义配置档名称）。与 `--sandbox` 相同。 |
| `GROK_SANDBOX_AUTO_ALLOW_BASH` | `0` | 在活跃沙箱内自动允许 bash（`1`/`0`）。 |
| `GROK_RESPECT_GITIGNORE` | 未设置时使用配置 | 对搜索/读取工具强制 gitignore 过滤（`1`/`0`）；覆盖 `[tools] respect_gitignore`。 |
| `GROK_WEB_FETCH` | `0` | 启用 `web_fetch` 工具（`1`/`0`）。出于安全考虑默认关闭。 |
| `GROK_WEB_FETCH_PROXY` | — | `web_fetch` 的出站代理 URL。 |
| `GROK_MEMORY` | 未设置时使用配置 | 对此进程强制开启或关闭跨会话记忆（`1`/`0`）；覆盖 `[memory] enabled`。 |
| `GROK_SUBAGENTS` | `1` | 启用子代理 / task 工具（`1`/`0`）。 |
| `GROK_GOAL` | `1` | 启用 `/goal`（`1`/`0`）。设为 `0` 可移除 `/goal`，例如在共享机器上阻止长时间、开放式运行。与 `[goal] enabled` 相同。 |
| `GROK_AGENT` | `grok-build` | 内置 agent 名称、profile 或 agent 定义的绝对路径。 |
| `GROK_WRITE_FILE` | `1` | 用 `0` 禁用 `write` 工具（只读会话）。 |
| `GROK_LSP_TOOLS` | `0` | 启用 LSP 代码智能工具（`1`/`0`）。 |

### 界面与外观

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `GROK_THEME` | 内置 | 颜色主题。 |
| `GROK_SHOW_THINKING_BLOCKS` | `1` | 在 TUI 中显示思考/推理块（`1`/`0`）。 |
| `GROK_TOOL_CALL_DENSITY` | `compact-all-grouped` | 工具调用密度：`detailed`、`compact-shells`、`compact-ungrouped`、`compact-grouped` 或 `compact-all-grouped`。 |
| `GROK_PROMPT_SUGGESTIONS` | `1` | 每轮之后的下一条提示词幽灵文本（`1`/`0`）。 |
| `GROK_SCROLL_SPEED` | `50` | 鼠标/触控板滚动速度（`1`–`100`）。 |
| `GROK_SCROLL_MODE` | `auto` | 滚动输入：`auto`、`wheel` 或 `trackpad`。 |
| `GROK_SCROLL_LINES` | 未设置时使用配置 | 每个滚动刻度对应的行数（`1`–`10`）。 |
| `GROK_INVERT_SCROLL` | `0` | 反转垂直滚动方向（`1`/`0`）。 |
| `GROK_DEFAULT_SELECTED_PERMISSION` | `allow_once` | 首次权限提示中预选的行。 |
| `GROK_REMEMBER_TOOL_APPROVALS` | `1` | 显示按工具的 "Always allow …" 选项（`1`/`0`）。 |
| `GROK_MOUSE_REPORTING_TOGGLE` | `0` | 在回滚区（scrollback）中 `Ctrl+R` 切换终端鼠标捕获（`1`/`0`）。 |
| `GROK_DISPLAY_REFRESH_AUTO_CADENCE` | `0` | 让流式/滚动节奏匹配显示器刷新率（`1`/`0`）。 |

### MCP、日志与代理

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `GROK_MCP_STARTUP_TIMEOUT_SECS` | `30` | 全局 MCP 启动握手超时，单位为**秒**。每个服务器的 `startup_timeout_sec` 仍然优先。 |
| `MCP_TIMEOUT` | 同一栈（译注：原文为 "same stack"） | Claude 兼容的 MCP 启动超时，单位为**毫秒**（在 `GROK_MCP_STARTUP_TIMEOUT_SECS` 之前检查）。 |
| `GROK_LOG_FILE` | — | 把日志写入此路径（当 TUI 捕获 stderr 时有用）。 |
| `RUST_LOG` | — | `GROK_LOG_FILE` 和无头模式 stderr 的日志过滤器（例如 `debug`）。 |
| `GROK_CRASH_HANDLER` | `0` | panic 时在 `$GROK_HOME/crash/` 下写入报告（`1`/`0`）。 |
| `HTTPS_PROXY` / `HTTP_PROXY` / `NO_PROXY` | 系统 | 用于出站流量的标准 HTTP(S) 代理变量。 |

### `.cursor/` 和 Claude 兼容扫描器

默认全部**开启**（`true` / `1` 或 `false` / `0`）：

| 变量 | 说明 |
| --- | --- |
| `GROK_CURSOR_SKILLS_ENABLED` | 扫描 `.cursor/` 下的 skills 目录。 |
| `GROK_CURSOR_RULES_ENABLED` | 扫描 `.cursor/rules/`。 |
| `GROK_CURSOR_AGENTS_ENABLED` | 扫描 `.cursor/` 下的 agent 定义。 |
| `GROK_CURSOR_MCPS_ENABLED` | 扫描 `.cursor/mcp.json`。 |
| `GROK_CURSOR_HOOKS_ENABLED` | 扫描 `.cursor/` 下的钩子。 |
| `GROK_CLAUDE_SKILLS_ENABLED` | 扫描 Claude skills。 |
| `GROK_CLAUDE_RULES_ENABLED` | 扫描 Claude 规则。 |
| `GROK_CLAUDE_AGENTS_ENABLED` | 扫描 `CLAUDE.md` / `CLAUDE.local.md`。 |
| `GROK_CLAUDE_MCPS_ENABLED` | 扫描 Claude MCP 配置。 |
| `GROK_CLAUDE_HOOKS_ENABLED` | 扫描 Claude 钩子。 |

## TOML 值

项目 `.grok/config.toml` 只提供 **`[mcp_servers]`**、**`[plugins]`** 和 **`[permission]`**。其他小节应放在用户配置（`~/.grok/config.toml` 或 `$GROK_HOME/config.toml`）中。

### `[models]`

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `default` | 模型 id（例如 `"grok-build"`） | 新会话使用的模型。 |
| `web_search` | 模型 id | 客户端 `web_search` 工具使用的模型。 |
| `default_reasoning_effort` | 支持时的推理强度级别 | 默认模型的默认推理强度。 |
| `session_summary` | 模型 id | 会话摘要使用的模型。 |
| `image_description` | 模型 id | 图像描述使用的模型。 |
| `extra_headers` | map | 应用于每个模型的请求头（每个模型的键优先）。 |
| `temperature` / `top_p` / `max_completion_tokens` | 数字 | 全局采样默认值。 |
| `max_retries` | 数字 | 全局推理重试默认值。 |
| `stream_tool_calls` | `true` / `false` | 全局工具调用流式请求形态（某些 BYOK 端点需要 `false`）。 |
| `allowed_models` | glob 列表 | 限制模型选择器 / 默认值 / `-m` 选择。 |
| `hidden_models` | id 列表 | 在选择器中隐藏（仍可通过 `-m` 使用）。 |
| `disabled_models` | id 列表 | 从目录中移除（优先于隐藏）。 |

### `[model.<id>]`

自定义 / BYOK 模型（OpenAI 兼容或 Anthropic Messages）。优先使用 `env_key`，而不是硬编码 `api_key`。

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `model` | 字符串 | 发送给 API 的模型 id。 |
| `base_url` | URL | 提供商端点。 |
| `name` | 字符串 | 模型选择器中的标签。 |
| `description` | 字符串 | 可选描述。 |
| `api_key` | 字符串 | 内联 API 密钥（优先使用 `env_key`）。 |
| `env_key` | 环境变量名 | 保存 API 密钥的环境变量。 |
| `api_backend` | `chat_completions` | `responses` | `messages` | 协议。 |
| `temperature` / `top_p` / `max_completion_tokens` | 数字 | 采样。 |
| `context_window` | token 数 | 上下文窗口大小（决定自动压缩时机）。 |
| `extra_headers` | map | 每次请求的请求头。 |
| `supports_backend_search` | `true` / `false` | 该端点是否支持 Grok 托管的服务器端搜索工具。 |
| `supports_reasoning_effort` / `reasoning_effort` | bool / 强度 | 支持时的推理控制。 |
| `stream_tool_calls` | `true` / `false` | 每个模型的工具调用流式请求。 |
| `max_retries` / `inference_idle_timeout_secs` | 数字 | 可靠性。 |

### `[mcp_servers.<name>]`

`url`、`command`、`args`、`env` 和 `headers` 等字符串字段支持 `${VAR}` 展开。Headers 还可以使用 `{{session_id}}`。

**stdio**

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `command` | 字符串 | 可执行文件（例如 `npx`）。 |
| `args` | 字符串数组 | 参数。 |
| `env` | map | 进程环境。 |
| `cwd` | 路径 | 进程的工作目录。 |

**HTTP / 远程**

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `url` | URL | HTTP/SSE MCP 端点。 |
| `headers` | map | 请求头。 |
| `bearer_token_env_var` | 环境变量名 | 从环境变量注入 `Authorization: Bearer`。 |

**通用**

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 启用或禁用该服务器。 |
| `startup_timeout_sec` | `30` | 启动握手超时（秒）。 |
| `tool_timeout_sec` | `6000` | 每个工具调用的默认超时（秒）。 |
| `tool_timeouts` | map 工具名 → 秒 | 按工具的单独超时覆盖。 |

### `[tools]` 和 `[toolset.*]`

| 设置 | 小节 | 值 / 默认值 | 说明 |
| --- | --- | --- | --- |
| `respect_gitignore` | `[tools]` | `true` / `false`（默认 `false`） | 当为 `true` 时，搜索和读取工具跳过被 gitignore 的文件。 |
| `disable_zdr_incompatible_tools` | `[tools]` | `true` / `false`（默认 `false`） | 在 ZDR 下限制需要 SpaceXSI 托管输出（视频）的工具；如果没有配置输出存储桶，它们会返回配置指引而不是生成内容。 |
| `zdr_video_output_s3` | `[tools.zdr_video_output_s3]` | 表 | 用户提供的 S3 存储桶，用于 ZDR 视频输出——见 [ZDR 下的视频输出存储](https://docs.grok.com/build/settings/zdr-video-storage)。 |
| `file_toolset` | `[toolset]` | `standard`（默认） | `hashline` | 文件编辑工具方案。 |
| `timeout_secs` | `[toolset.bash]` | 秒（默认 `120`） | 前台 bash 命令超时。 |
| `output_byte_limit` | `[toolset.bash]` | 字节（默认 `20000`） | 捕获的 bash 输出最大值。 |
| `max_timeout_secs` | `[toolset.bash]` | 秒（默认 `36000`） | 模型请求的前台超时上限。 |
| `proxy_endpoint` | `[toolset.web_fetch]` | URL | `web_fetch` 的出站代理。 |
| `allowed_domains` | `[toolset.web_fetch]` | 字符串数组 | `web_fetch` 的域名允许列表覆盖。 |

### `[sandbox]`（`config.toml`）

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `profile` | `off`（默认） | `workspace` | `read-only` | `strict`（或自定义） | 文件系统沙箱配置档。自定义配置档名称在 `sandbox.toml` 中定义。 |
| `auto_allow_bash` | `true` / `false`（默认 `false`） | 当沙箱配置档处于活跃状态时跳过 bash 权限提示。 |

### `sandbox.toml` 自定义配置档

在 `~/.grok/sandbox.toml`（用户）或 `.grok/sandbox.toml`（项目）中定义自定义配置档。在 `config.toml` 中通过 `[sandbox] profile = "…"`、`--sandbox` 或 `GROK_SANDBOX` 激活。内置名称（`off`、`workspace`、`read-only`、`strict`、`devbox`）不能重新定义为自定义配置档。

```toml
[profiles.project]
extends = "workspace"
restrict_network = false
read_only = ["/data"]
read_write = ["/tmp/scratch"]
# Kernel-enforced deny (read + write/rename). Entries with *, ?, or [ are globs.
deny = ["/data/shared-secrets", "**/.env", "**/*.pem"]
```

| 设置 | 值 / 默认值 | 说明 |
| --- | --- | --- |
| `extends` | `workspace`（省略时的默认值） | `devbox` | `read-only` | `strict` | 要继承的内置配置档。 |
| `restrict_network` | `true` / `false` | 限制网络访问（执行时在 Linux 上使用 seccomp）。 |
| `read_only` | 路径列表 | 额外的只读路径。 |
| `read_write` | 路径列表 | 额外的读写路径。 |
| `deny` | 路径或 **glob** 列表 | 内核强制的读取与写入/重命名拒绝。如果条目包含 `*`、`?` 或 `[`，它就是 glob（例如 `**/.env`、`**/*.pem`）。 |

非空 `deny` 列表在沙箱可以应用时于内核层面强制执行。在 Linux 上，读取拒绝需要 `bubblewrap`。运维指南：[沙箱](https://docs.grok.com/build/features/sandbox)。管理锁定：[企业部署](https://docs.grok.com/build/enterprise#sandbox)。

### `[session]`、`[cli]` 和 `[hints]`

| 设置 | 小节 | 值 / 默认值 | 说明 |
| --- | --- | --- | --- |
| `auto_compact_threshold_percent` | `[session]` | `0–100`（默认 `85`） | 当上下文用量达到此百分比时自动压缩。 |
| `load_envrc` | `[session]` | `true` / `false`（默认 `true`） | 把 `.envrc` 变量注入 bash。 |
| `auto_update` | `[cli]` | `true` / `false`（未设置时默认开启） | 启动时检查 CLI 更新。 |
| `channel` | `[cli]` | `stable`（默认） | `alpha` | `enterprise` | 发布渠道。留空表示 `stable`。 |
| `show_tips` | `[cli]` | `true` / `false` | 启动提示。 |
| `new_session_worktree_mode` | `[hints]` | `ask` | `always` | `never`（默认 `never`） | `/new` 是否提供[工作树（worktree）](https://docs.grok.com/build/features/worktrees)。 |
| `fork_worktree_mode` | `[hints]` | `ask` | `always` | `never`（默认 `ask`） | `/fork` 是否提供工作树。 |

### `[ui]`、`[ui.status_line]`、`[ui.display_refresh]` 和 `[ui.contextual_hints]`

| 设置 | 小节 | 值 / 默认值 | 说明 |
| --- | --- | --- | --- |
| `compact_mode` | `[ui]` | `true` / `false`（默认 `false`） | 更紧凑的消息间距。也可用 `/compact-mode`。 |
| `screen_mode` | `[ui]` | `fullscreen`（未设置时默认） | `minimal` | 普通 `grok` 的默认渲染模式。需要重启。 |
| `timestamps` | `[ui]` | `off` | `minimal` | `on`（默认 `on`） | 消息上的时钟时间。`minimal` 只在提示词和 `Worked for` 行显示。也可用 `/timestamps`。 |
| `show_timestamps` | `[ui]` | `true` / `false` | `timestamps` 的旧式开/关形式（`true` 为 `on`，`false` 为 `off`）。请使用 `timestamps`。 |
| `show_timeline` | `[ui]` | `true` / `false`（默认 `false`） | 用每轮刻线轨道替代滚动条。 |
| `page_flip_on_send` | `[ui]` | `true` / `false`（默认 `true`） | 发送提示词时将其吸附到视口顶部。 |
| `max_thoughts_width` | `[ui]` | `40`–`500`（默认 `120`） | 思考面板的列宽。 |
| `combine_queued_prompts` | `[ui]` | `true` / `false`（默认 `false`） | 把连续排队中的纯文本追问合并为一轮。 |
| `theme` | `[ui]` | 主题名称或 `auto` / `system`（默认 Grok Night） | 颜色主题。`auto` 跟随操作系统的浅色/深色。也可用 `/theme`。 |
| `auto_dark_theme` | `[ui]` | 主题名称（默认 `groknight`） | 当 `theme = "auto"` 且操作系统为深色时使用的主题。 |
| `auto_light_theme` | `[ui]` | 主题名称（默认 `grokday`） | 当 `theme = "auto"` 且操作系统为浅色时使用的主题。 |
| `simple_mode` | `[ui]` | `true` / `false`（默认 `true`） | 为 `true` 时使用 Readline 提示词编辑；为 `false` 时使用实验性的 vim 提示词按键。 |
| `vim_mode` | `[ui]` | `true` / `false`（默认 `false`） | 在回滚区（不是提示词）中使用 Vim 按键。也可用 `/vim-mode`。 |
| `prompt_suggestions` | `[ui]` | `true` / `false`（默认 `true`） | 每轮之后的下一条提示词幽灵文本（按 Tab 接受）。 |
| `mouse_reporting_toggle` | `[ui]` | `true` / `false`（默认 `false`） | 在回滚区中 `Ctrl+R` 切换终端鼠标捕获。 |
| `keep_text_selection` | `[ui]` | `flash`（默认） | `hold` | `word_select` | 应用内选择：短暂闪烁、保持，或双击选词 / 三击选段落。 |
| `cursor_blink` | `[ui]` | `true` / `false`（未设置时继承终端） | 强制块状光标闪烁（`true`）或稳定（`false`）。 |
| `show_thinking_blocks` | `[ui]` | `true` / `false`（默认 `true`） | 在流式输出时显示思考/推理块。 |
| `tool_call_density` | `[ui]` | `detailed` | `compact-shells` | `compact-ungrouped` | `compact-grouped` | `compact-all-grouped`（默认） | 每个工具调用显示多少内容，从完整编辑差异和 shell 输出到折叠摘要行。也可用 `/density`。 |
| `render_mermaid` | `[ui]` | `auto`（默认） | `on` | `off` | Mermaid 图：可点击展开的行（`auto`/`on`）或原始源码（`off`）。 |
| `scroll_speed` | `[ui]` | `1`–`100`（默认 `50`） | 鼠标/触控板滚动速度倍数。 |
| `scroll_mode` | `[ui]` | `auto`（默认） | `wheel` | `trackpad` | 当自动检测错误时，强制使用滚轮或触控板。 |
| `scroll_lines` | `[ui]` | `1`–`10`（未设置时使用终端配置档） | 滚轮和触控板每个滚动刻度的行数。 |
| `invert_scroll` | `[ui]` | `true` / `false`（默认 `false`） | 反转垂直滚动方向。 |
| `permission_mode` | `[ui]` | `default` | `ask` | `auto` | `always-approve` | 默认工具权限行为。企业锁定使用 `requirements.toml`。 |
| `default_selected_permission` | `[ui]` | `always_allow_all_sessions` | `allow_command_always` | `allow_once`（默认） | `reject` | Grok 启动后首次批准提示中预选的批准行。 |
| `remember_tool_approvals` | `[ui]` | `true` / `false`（默认 `true`） | 显示按工具的 "Always allow …" 选项。需要重启。 |
| `cancel_subagents_on_turn_cancel` | `[ui]` | `ask`（未设置时默认） | `always_stop` | `always_continue` | 取消带有正在运行的子代理的轮次时的行为。 |
| `hunk_tracker_mode` | `[ui]` | `agent_only`（默认） | `all_dirty` | `off` | 文件更改的差异块（hunk）跟踪。需要重启。 |
| `fork_secondary_model` | `[ui]` | 模型 id（默认：主默认模型） | 分叉时次级 agent 使用的模型。 |
| `voice_keybind_enabled` | `[ui]` | `true` / `false`（默认 `true`） | 启用 Ctrl+Space / F8 进行语音听写（关闭时 `/voice` 仍可用）。 |
| `voice_capture_mode` | `[ui]` | `hold`（默认） | `toggle` | 按住说话或按键切换语音捕获。 |
| `voice_stt_language` | `[ui]` | 语言代码或 `auto`（默认 `en` / `[voice].language`） | 听写的语音转文本语言。 |
| `status_line` | `[ui.status_line]` | `builtin` | `command` | `disabled`（默认） | 底部一行显示实时会话值，或你自己脚本的输出。子键：`type`、`items`、`command`、`padding`、`refresh_interval`。见[状态行](https://docs.grok.com/build/features/status-line)。 |
| `auto_cadence_enabled` | `[ui.display_refresh]` | `true` / `false`（默认 `false`） | 让流式/滚动节奏匹配显示器刷新率。需要重启。 |
| `undo` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | Ctrl+Z 恢复被清除的提示词草稿。 |
| `plan_mode` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | 为计划类提示词建议计划模式（Shift+Tab）。 |
| `image_input` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | 当模型接受图像时提示粘贴剪贴板图像。 |
| `send_now` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | 在轮次中排队跟进消息后，空提示词上按 Enter 立即发送。 |
| `small_screen` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | 在较矮的终端上建议 `/compact-mode`。 |
| `word_select` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | 使用折叠/导航选择双击后，在设置中指向 Word select。 |
| `ssh_wrap` | `[ui.contextual_hints]` | `true` / `false`（默认 `true`） | 当 SSH 缺少剪贴板接收端时推荐 `grok wrap`。 |

### `[permission]`

项目作用域和用户作用域。求值顺序：**deny > ask > allow**。

| 设置 | 值 | 说明 |
| --- | --- | --- |
| `allow` / `deny` / `ask` | 规则字符串数组 | 紧凑规则，例如 `Bash(git *)`、`Read(src/**)`、`Edit(**/*.rs)`、`MCPTool(server__*)`。 |
| `rules` | `{ action, tool, pattern? }` 数组 | 详细形式。`action`：`allow` | `deny` | `ask`。`tool`：`any` | `bash` | `edit` | `read` | `grep` | `mcp` | `webfetch`。 |

### `[features]`、`[subagents]` 和 `[memory]`

| 设置 | 小节 | 值 / 默认值 | 说明 |
| --- | --- | --- | --- |
| `web_fetch` | `[features]` | `true` / `false` | 启用 `web_fetch` 工具。 |
| `lsp_tools` | `[features]` | `true` / `false`（默认关闭） | 公开 LSP 工具。 |
| `write_file` | `[features]` | `true` / `false`（默认开启） | 启用 `write` 工具。 |
| `enabled` | `[subagents]` | `true` / `false`（默认开启） | 子代理 / task 工具总开关。 |
| `toggle` | `[subagents.toggle]` | 子代理 → bool 的 map | 启用或禁用各个子代理类型。 |
| `models` | `[subagents.models]` | 子代理 → 模型 id 的 map | 按子代理的模型路由。 |
| `enabled` | `[memory]` | `true` / `false`（默认开启） | 跨会话记忆开关。 |
| `enabled` | `[goal]` | `true` / `false`（默认开启） | 启用 `/goal`。 |

### `[skills]`、`[plugins]` 和 `[compat.*]`

| 设置 | 小节 | 值 | 说明 |
| --- | --- | --- | --- |
| `paths` | `[skills]` / `[plugins]` | 路径列表 | 额外的 skill 或插件目录。 |
| `disabled` | `[skills]` / `[plugins]` | 名称列表 | 发现但不激活。 |
| `enabled` | `[plugins]` | 名称列表 | 显式启用插件（项目插件可能默认关闭）。 |
| `skills` / `rules` / `agents` / `mcps` / `hooks` | `[compat.cursor]` / `[compat.claude]` | `true` / `false`（默认 `true`） | 扫描 `.cursor/` 或 Claude harness 目录。 |
