---
title: "Codex 文档：高级配置"
linkTitle: "高级配置"
date: 2026-12-15
originalTitle: "Advanced Configuration"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-advanced"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 安全, 扩展机制, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文保留了页面中的 <a id> 锚点及两个 <CodeSampleNote> 组件标签；notifications 部分存有各语言代码块。已翻译。

**内容摘要**：本页汇集 Codex 高级配置：先说明这些示例用于 Local computer access with Work Cloud 时的政策范围与限制，再介绍 Profile 文件（--profile 叠加 ~/.codex/profile-name.config.toml；0.134.0 起不再读取 config.toml 中的 [profiles.profile-name] 和顶层 profile 选择器）、CLI 一次性的 --config 覆盖、CODEX_HOME 下的配置与状态文件位置。还涵盖项目级 .codex/config.toml 及其中被忽略的键、hooks.json 或内联 [hooks]、项目根标记、自定义模型提供方（含 Amazon Bedrock、Google Cloud Vertex AI）、OSS 本地提供方、Azure 与数据驻留配置。之后说明审批策略与沙箱、shell_environment_policy、MCP、OpenTelemetry 日志与指标目录、反馈控制、通知脚本（notify）、历史记录、可点击引用、AGENTS.md 发现、Desktop 自定义文件处理程序和 TUI 选项。

**保留理由**：给出 Profile、项目配置限制、自定义模型提供方、遥测指标目录和通知脚本等多组高级配置细节及版本迁移说明，是基础配置页之外的深入参考。

---

高级配置

当需要对提供方、策略和集成进行更多控制时，可使用这些选项。快速入门请见[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)。

关于项目指引、可复用能力、自定义斜杠命令、子代理工作流和集成的背景信息，请见[自定义](https://learn.chatgpt.com/docs/customization/overview)。配置键请见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

<a id="applying-these-examples-to-synced-work"></a>

## 将这些示例应用于 Work Cloud 的本地计算机访问

这些示例描述的是 Codex 配置。将它们用于 Work Cloud 的本地计算机访问（Local computer access with Work Cloud）之前，请先查看[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

- **策略范围：** 对于 Work with local access 和 dots，启用托管策略时，受支持的 Global policy 管辖共享云编排器；适用的本地执行要求管辖所连接的计算机。Work Cloud 容器保留现有的 Work Cloud 策略。
- **本地执行：** MDM 和旧版受管设备要求优先于智能体安全（Agent Security）。设备的系统要求文件优先级低于 Agent Security。
- **企业 hooks：** 在工作区启用的情况下，此功能支持由管理员定义的 MCP hooks，针对受支持的生命周期事件和工具事件在云端协调器（编排器）上运行。即使工具在本地执行，云端编排也不支持命令 hooks，以及来自本地配置或插件的 hooks。
- **审计：** 在依赖这些 hooks 之前，请测试回调连接、确认其接收到的事件，并检查失败会如何影响任务。MCP hooks 不提供完整的 Compliance API 审计轨迹。
- **其他设置：** 自定义模型提供方和主机本地路径不会通过托管配置延续到此功能。请查看[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)中的网络限制和按字段的合并规则。

有关支持范围和设置指引，请见 [Hooks](https://learn.chatgpt.com/docs/hooks)。

## 配置档（Profiles）

配置档（Profile）让你可以保存具名的配置层，并在 CLI 中切换。传入 `--profile profile-name` 时，Codex 会先加载 `~/.codex/config.toml`，再叠加 `~/.codex/profile-name.config.toml`。配置档名可包含字母、数字、连字符和下划线。

为每个配置档创建一个单独的 TOML 文件。在配置档文件中使用顶层配置键；不要将它们嵌套在 `[profiles.profile-name]` 下。

该示例使用 [GPT-6.1 Sol](https://learn.chatgpt.com/docs/models#gpt-6.1-sol)，你需要已登录的账户或工作区具备访问权限才能使用。如果无法使用，请选择一个你可用的模型。

```toml
# ~/.codex/deep-review.config.toml
model = "gpt-6.1-sol"
model_reasoning_effort = "medium"
approval_policy = "on-request"
model_catalog_json = "/Users/me/.codex/model-catalogs/deep-review.json"
```

```shell
codex --profile deep-review
codex exec --profile deep-review "review this change"
```

由于配置档文件是位于基础用户配置之上、项目和 CLI 配置之下的一个层，它只需包含与基础配置不同的值。配置档文件也可覆盖 `model_catalog_json`；当两个文件都设置该项时，Codex 使用配置档中的值。

在 Codex 0.134.0 及更高版本中，`--profile` 不再从 `config.toml` 读取 `[profiles.profile-name]`，也不再支持顶层 `profile = "profile-name"` 选择器。请将旧版配置档设置迁移到 `~/.codex/profile-name.config.toml`，然后从 `config.toml` 中删除对应的 `[profiles.profile-name]` 表和 `profile = "profile-name"` 选择器。

## 从 CLI 进行一次性覆盖

你可以编辑 `~/.codex/config.toml`，或从 CLI 为单次运行覆盖配置：

- 如果存在专用参数，优先使用专用参数（例如 `--model`）。
- 需要覆盖任意键时，使用 `-c` / `--config`。

下面的模型覆盖示例同样需要 [GPT-6.1 Sol 访问权限](https://learn.chatgpt.com/docs/models#gpt-6.1-sol)。如果你没有访问权限，请替换为你可用的模型：

```bash
# Dedicated flag
codex --model gpt-6.1-sol
# Generic key/value override (value is TOML, not JSON)
codex --config model='"gpt-6.1-sol"'
codex --config sandbox_workspace_write.network_access=true
codex --config 'shell_environment_policy.include_only=["PATH","HOME"]'
```

注意事项：

- 键可使用点号表示法设置嵌套值（例如 `mcp_servers.context7.enabled=false`）。
- `--config` 的值按 TOML 解析。拿不准时，给值加上引号，以免 shell 按空格拆分。
- 如果该值无法按 TOML 解析，Codex 会将其视为字符串。

## 配置和状态位置

Codex 将本地状态存储在 `CODEX_HOME` 下（默认为 `~/.codex`）。

你可能会在其中有以下常见文件：

- `config.toml`（你的本地配置）
- `auth.json`（如果你使用基于文件的凭据存储）或你的操作系统钥匙串/keyring
- `history.jsonl`（如果启用了历史记录持久化）
- 其他每用户状态，例如日志和缓存

有关认证细节（包括凭据存储模式），请见[认证](https://learn.chatgpt.com/docs/auth)。完整配置键列表请见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

有关签入仓库或位于系统路径的共享默认值、规则和技能，请见 [Team Config](https://learn.chatgpt.com/docs/enterprise/admin-setup#step-4-standardize-local-configuration-with-team-config)。

如果你只需将内置 OpenAI 提供方指向 LLM 代理、路由器或启用了数据驻留的项目，请在 `config.toml` 中设置 `openai_base_url`，而无需定义新的提供方。这会更改内置 `openai` 提供方的基础 URL，不需要单独的 `model_providers.<id>` 条目。

```toml
openai_base_url = "https://us.api.openai.com/v1"
```

## 项目配置文件（`.codex/config.toml`）

除用户配置外，Codex 还会从仓库内的 `.codex/config.toml` 文件读取项目范围的覆盖配置。Codex 从项目根目录遍历到你的当前工作目录，并加载找到的每一个 `.codex/config.toml`。如果多个文件定义了同一个键，最接近当前工作目录的文件优先。

出于安全考虑，Codex 仅在项目受信任时加载项目范围的配置文件。如果项目不受信任，Codex 会忽略项目的 `.codex/` 层，包括 `.codex/config.toml`、项目本地的 hooks 和项目本地的规则。用户层和系统层保持独立，仍会加载。

项目配置中的相对路径（例如 `model_instructions_file`）相对于包含该 `config.toml` 的 `.codex/` 文件夹解析。

项目配置文件不能覆盖以下设置：重定向凭据、改动主机拥有的应用请求元数据、更改提供方认证、选择配置档，或运行机器本地通知/遥测命令。Codex 会忽略项目本地 `.codex/config.toml` 中的以下键，并在发现它们时打印启动警告：`openai_base_url`、`chatgpt_base_url`、`apps_mcp_product_sku`、`model_provider`、`model_providers`、`notify`、`profile`、`profiles`、`experimental_realtime_ws_base_url` 和 `otel`。请在用户级 `~/.codex/config.toml` 中设置提供方、通知和遥测键；使用 `--profile profile-name` 和 `~/.codex/profile-name.config.toml` 选择配置档。

## 钩子（Hooks）

Codex 还可以从 `hooks.json` 文件，或位于生效配置层旁边的 `config.toml` 文件中的内联 `[hooks]` 表加载生命周期 hooks。

实践中，最有用的四个位置是：

- `~/.codex/hooks.json`
- `~/.codex/config.toml`
- `<repo>/.codex/hooks.json`
- `<repo>/.codex/config.toml`

项目本地的 hooks 仅在项目的 `.codex/` 层受信任时加载。用户级 hooks 与项目信任状态无关，保持独立。

内联 TOML hooks 使用与 `hooks.json` 相同的事件结构：

```toml
[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use_policy.py"'
timeout = 30
statusMessage = "Checking Bash command"
```

如果同一层同时包含 `hooks.json` 和内联 `[hooks]`，Codex 会两者都加载并发出警告。建议每层只使用一种表示形式。

当前事件列表、输入字段、输出行为和限制，请见 [Hooks](https://learn.chatgpt.com/docs/hooks)。

## 智能体角色（`config.toml` 中的 `[agents]`）

有关子代理角色配置（`config.toml` 中的 `[agents]`），请见[子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)。

## 项目根目录检测

Codex 通过从工作目录向上查找直到到达项目根目录，来发现项目配置（例如 `.codex/` 层和 `AGENTS.md`）。

默认情况下，Codex 将包含 `.git` 的目录视为项目根目录。要自定义此行为，请在 `config.toml` 中设置 `project_root_markers`：

```toml
# Treat a directory as the project root when it contains any of these markers.
project_root_markers = [".git", ".hg", ".sl"]
```

设置 `project_root_markers = []` 可跳过搜索父目录，并将当前工作目录视为项目根目录。

## 自定义模型提供方

如果你的组织提供模型网关，请按照[连接到网关](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway)的说明进行客户端设置和验证。组织范围的部署请见[部署网关](https://learn.chatgpt.com/docs/enterprise/roll-out-a-gateway)。

模型提供方定义 Codex 如何连接到模型（基础 URL、wire API、认证以及可选的 HTTP 标头）。请为自定义提供方选择唯一的 ID。Codex 为其内置提供方保留 `openai`、`ollama`、`lmstudio`、`amazon-bedrock`、`amazon-bedrock-runtime` 和 `gcp`。

定义更多提供方并将 `model_provider` 指向它们：

```toml
model = "gpt-6.1-sol"
model_provider = "proxy"
[model_providers.proxy]
name = "OpenAI using LLM proxy"
base_url = "http://proxy.example.com"
env_key = "OPENAI_API_KEY"
[model_providers.local_ollama]
name = "Ollama"
base_url = "http://localhost:11434/v1"
[model_providers.mistral]
name = "Mistral"
base_url = "https://api.mistral.ai/v1"
env_key = "MISTRAL_API_KEY"
```

如果自定义提供方支持独立的 Web 搜索端点，请在其提供方配置中声明该能力：

```toml
[model_providers.proxy]
name = "OpenAI using LLM proxy"
base_url = "https://proxy.example.com/v1"
env_key = "OPENAI_API_KEY"
supports_standalone_web_search = true
```

该设置对自定义提供方默认为 `false`。独立 Web 搜索功能仍在开发中，默认关闭。将提供方能力设为 `true` 并不会启用它：提供方必须支持兼容的端点，且所选模型和运行时必须支持独立搜索。配置的 [`web_search` 模式](https://learn.chatgpt.com/docs/web-search)和托管搜索限制仍然适用。

需要时添加请求标头：

```toml
[model_providers.example]
http_headers = { "X-Example-Header" = "example-value" }
env_http_headers = { "X-Example-Features" = "EXAMPLE_FEATURES" }
```

要通过组织的身份提供方登录，请使用[原生网关 OAuth](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway?gateway-auth=oauth#use-native-gateway-oauth)。使用授权 URL、令牌 URL 和公共客户端 ID 配置 `[model_providers.<id>.gateway_oauth]`。如果网关支持设备代码登录，请设置 `device_authorization_url`，以便 CLI 用户可通过 SSH 登录。

当提供方需要 Codex 从外部凭据助手获取持有者令牌（bearer token）时，使用由命令支持（command-backed）的认证：

```toml
[model_providers.proxy]
name = "OpenAI using LLM proxy"
base_url = "https://proxy.example.com/v1"
wire_api = "responses"

[model_providers.proxy.auth]
command = "/usr/local/bin/fetch-codex-token"
args = ["--audience", "codex"]
timeout_ms = 5000
refresh_interval_ms = 300000
```

认证命令不接收 `stdin`，且必须将令牌打印到标准输出。Codex 会去除首尾空白，将空令牌视为错误，并在到达 `refresh_interval_ms` 时主动刷新；设置 `refresh_interval_ms = 0` 可改为仅在认证重试后刷新。不要将 `[model_providers.<id>.auth]` 与 `env_key`、`experimental_bearer_token` 或 `requires_openai_auth` 组合使用。

### Amazon Bedrock 提供方

将 `model_provider` 设为 `amazon-bedrock` 以使用 Bedrock Mantle 端点，或设为 `amazon-bedrock-runtime` 以使用 Runtime 端点。要为 Mantle 选择 AWS 凭据和区域，请配置其 `aws` 表。

```toml
model_provider = "amazon-bedrock"
model = "<bedrock-model-id>"

[model_providers.amazon-bedrock.aws]
profile = "default"
region = "eu-central-1"
```

如果省略 `profile`，Codex 将使用标准的 AWS 凭据链。将 `region` 设为应处理请求的受支持 Bedrock 区域。

完整的设置流程、认证选项、支持的模型和功能可用性，请见[将 ChatGPT 和 Codex 与 Amazon Bedrock 一起使用](https://learn.chatgpt.com/docs/amazon-bedrock)。

### Google Cloud Vertex AI 提供方

要使用项目可在 Vertex AI 上访问的模型，请在 `config.toml` 中设置该内置提供方。

```toml
model_provider = "gcp"

[model_providers.gcp]
project_id = "my-project"
location = "global"
```

如果省略 `project_id` 或 `location`，Codex 会分别读取 `GOOGLE_CLOUD_PROJECT` 或 `GOOGLE_CLOUD_LOCATION`。`location` 默认为 `global`。

要使用默认认证，请在运行 Codex 的机器上安装 Google Cloud CLI。要在本地登录，请运行 `gcloud auth application-default login`。Codex 会运行 `gcloud auth application-default print-access-token` 以获取访问令牌。

要使用特定的 ADC 文件，请在 `[model_providers.gcp]` 下将 `credential_file` 设为其绝对路径。Codex 会为认证命令将 `GOOGLE_APPLICATION_CREDENTIALS` 设为该路径。

如果你的部署使用不同的端点、令牌命令或静态标头，请在 `[model_providers.gcp]` 下配置 `base_url`、`auth` 或 `http_headers`。

## OSS 模式（本地提供方）

传入 `--oss` 时，Codex 可针对本地“开源”提供方（例如 Ollama 或 LM Studio）运行。使用 `--local-provider` 为单次运行选择一个，或设置 `oss_provider` 作为默认值。如果两者都未设置，交互式 CLI 会提示你选择；`codex exec` 会报错退出。

```toml
# Default local provider used with `--oss`
oss_provider = "ollama" # or "lmstudio"
```

## Azure 提供方和按提供方调优

```toml
[model_providers.azure]
name = "Azure"
base_url = "https://YOUR_PROJECT_NAME.openai.azure.com/openai"
env_key = "AZURE_OPENAI_API_KEY"
query_params = { api-version = "2025-04-01-preview" }
wire_api = "responses"
request_max_retries = 4
stream_max_retries = 10
stream_idle_timeout_ms = 300000
```

要更改内置 OpenAI 提供方的基础 URL，请使用 `openai_base_url`；不要创建 `[model_providers.openai]`，因为无法覆盖内置提供方 ID。

## 使用数据驻留的 API 组织

启用了[数据驻留](https://help.openai.com/en/articles/9903489-data-residency-and-inference-residency-for-chatgpt)的项目可以创建模型提供方，用[正确的前缀](https://developers.openai.com/api/docs/guides/data-residency#which-models-and-features-are-eligible-for-data-residency)更新 `base_url`。对于启用数据驻留的 ChatGPT 工作区，不需要自定义提供方；当你使用 ChatGPT 登录时，Codex 会遵循工作区的驻留设置。

```toml
model_provider = "openaidr"
[model_providers.openaidr]
name = "OpenAI Data Residency"
base_url = "https://us.api.openai.com/v1" # Replace 'us' with domain prefix
```

## 模型推理、冗长度和限制

```toml
model_reasoning_summary = "none" # Disable summaries
model_verbosity = "low"          # Shorten responses
model_context_window = 128000    # Context window size
```

`model_verbosity` 仅适用于使用 Responses API 的提供方。Chat Completions 提供方会忽略该设置。

## 审批策略和沙箱模式

选择审批严格程度（影响 Codex 何时暂停）和沙箱级别（影响文件/网络访问）。

有关编辑 `config.toml` 的指引，请见[常见沙箱和审批组合](https://learn.chatgpt.com/docs/agent-approvals-security#common-sandbox-and-approval-combinations)、[可写根目录中的受保护路径](https://learn.chatgpt.com/docs/agent-approvals-security#protected-paths-in-writable-roots)和[网络访问](https://learn.chatgpt.com/docs/agent-approvals-security#network-access)。

Codex 和 ChatGPT 不再支持 `approval_policy = "untrusted"`。受支持的设置和更严格的项目派生审批，请见[从已停用的 `untrusted` 审批策略迁移](https://learn.chatgpt.com/docs/agent-approvals-security#migrate-from-the-retired-untrusted-approval-policy)。

有关同时配置文件系统和网络访问的测试版权限配置档，请见[权限](https://learn.chatgpt.com/docs/permissions)。

你也可以使用细粒度审批策略（`approval_policy = { granular = { ... } }`）来允许或自动拒绝各个提示类别。当你希望某些情况使用正常的交互式审批，而其他情况（例如 `request_permissions` 或技能脚本提示）自动默认拒绝（fail closed）时，这很有用。

设置 `approvals_reviewer = "auto_review"` 可将符合条件的交互式审批请求路由到 Auto-review。要替换审阅者策略，请见 [Auto-review 配置](https://learn.chatgpt.com/docs/sandboxing/auto-review#configuration)。

```toml
approval_policy = "on-request"  # Other options: never or { granular = { ... } }
approvals_reviewer = "user"     # Or "auto_review" for Auto-review
sandbox_mode = "workspace-write"
allow_login_shell = false       # Optional hardening: disallow login shells for shell tools

# Example granular approval policy:
# approval_policy = { granular = {
#   sandbox_approval = true,
#   rules = true,
#   mcp_elicitations = true,
#   request_permissions = false,
#   skill_approval = false
# } }

[sandbox_workspace_write]
exclude_tmpdir_env_var = false  # Allow $TMPDIR
exclude_slash_tmp = false       # Allow /tmp
writable_roots = ["/Users/YOU/.pyenv/shims"]
network_access = false          # Opt in to outbound network
```

### 命名权限配置档

内置配置档、自定义配置档语法以及完整的文件系统和网络配置模型，请见[权限](https://learn.chatgpt.com/docs/permissions)。

完整的键列表和 requirements 约束，请见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)和[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

在 workspace-write 模式下，某些环境即使工作区的其余部分可写，也会保持 `.git/`、`.agents/`、`.codex/` 和 `.aws/` 为只读。这就是为什么像 `git commit` 这样的命令可能仍需审批才能在沙箱外运行。如果你希望 Codex 跳过某些命令（例如在沙箱外阻止 `git commit`），请使用[规则](https://learn.chatgpt.com/docs/agent-configuration/rules)。

完全禁用沙箱（仅在你的环境已经隔离进程时使用）：

```toml
sandbox_mode = "danger-full-access"
```

## Shell 环境策略

`shell_environment_policy` 控制 Codex 向派生命令传递哪些环境变量。使用 `inherit = "none"` 从空环境开始，或使用 `inherit = "core"` 继承精简后的集合。添加显式值和键控过滤器，避免将不必要的机密传递给派生命令。

```toml
[shell_environment_policy]
inherit = "core"
set = { MY_FLAG = "1" }
ignore_default_excludes = false

[shell_environment_policy.filters]
"AWS_*" = "exclude"
"AZURE_*" = "exclude"
```

过滤模式不区分大小写，支持 `*` 和 `?`。使用 `"exclude"` 移除匹配的变量。当任一模式使用 `"include"` 时，Codex 仅保留匹配 include 模式的变量。include 不会恢复已被排除的变量。过滤键在跨配置层合并时不区分大小写。

`ignore_default_excludes` 默认为 `true`，因此 Codex 不会自动移除名称包含 `KEY`、`SECRET` 或 `TOKEN` 的变量。将其设为 `false`，可在运行显式过滤器之前应用这些自动排除规则。

Codex 先应用自动排除，再应用自定义排除、来自 `set` 的值，最后应用 include 模式允许列表。由于 `set` 在排除之后运行，它可以恢复被排除的变量。include 模式允许列表仍可能移除该恢复的值。

旧的 `exclude` 和 `include_only` 数组仍为现有配置提供支持。不要在同一配置层中将任一数组与 `[shell_environment_policy.filters]` 组合使用；Codex 会拒绝这种组合。

## MCP 服务器

配置细节请见专门的 [MCP 文档](https://learn.chatgpt.com/docs/extend/mcp)。

## 可观测性和遥测

启用 OpenTelemetry (OTel) 日志导出以跟踪 Codex 运行（API 请求、SSE/事件、提示词、工具审批/结果）。默认禁用；通过 `[otel]` 选择启用：

```toml
[otel]
environment = "staging"   # defaults to "dev"
exporter = "none"         # set to otlp-http or otlp-grpc to send events
log_user_prompt = false   # redact user prompts unless explicitly enabled
```

管理员可在 [`requirements.toml`](https://learn.chatgpt.com/docs/enterprise/managed-configuration#enforce-opentelemetry-settings) 中强制规定导出器和各日志设置。

选择导出器：

```toml
[otel]
exporter = { otlp-http = {
  endpoint = "https://otel.example.com/v1/logs",
  protocol = "binary",
  headers = { "x-otlp-api-key" = "${OTLP_TOKEN}" }
}}
```

```toml
[otel]
exporter = { otlp-grpc = {
  endpoint = "https://otel.example.com:4317",
  headers = { "x-otlp-meta" = "abc123" }
}}
```

如果 `exporter = "none"`，Codex 会记录事件但不会发送任何内容。导出器会异步批量发送，并在关闭时刷新。事件元数据包括服务名、CLI 版本、环境标签、对话 ID、模型、沙箱/审批设置以及各事件字段（见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)）。

### 刷新收集器凭据

要刷新 OTLP/HTTP 收集器凭据，请在 `~/.codex/config.toml` 中配置一个辅助命令。

```toml
[otel]
exporter = { otlp-http = { endpoint = "https://otel.example.com/v1/logs", protocol = "binary" } }
headers_helper = "/opt/company/bin/otel-auth"
```

辅助程序必须向标准输出打印一个由字符串标头名和值组成的 JSON 对象，例如 `{"Authorization":"Bearer example-token"}`。

Codex 在启动时以及每 29 分钟运行一次辅助程序。要更改刷新间隔，请将 `headers_helper_refresh_interval_ms` 设为一个正的毫秒数。辅助程序返回的标头会覆盖匹配的静态标头。如果刷新失败或辅助程序返回无效标头，受影响的导出会暂停，直到辅助程序执行成功。

该辅助程序支持 OTLP/HTTP 日志、追踪（traces）和指标。它不能在项目配置中设置，也不能修改托管导出器。系统级和 MDM 部署请见[托管收集器凭据](https://learn.chatgpt.com/docs/enterprise/managed-configuration#managed-collector-credentials)。

### 发送的内容

Codex 会为运行和工具使用发送结构化日志事件。代表性的事件类型包括：

- `codex.conversation_starts`（模型、推理设置、沙箱/审批策略）
- `codex.api_request`（尝试、状态/成功、耗时以及错误详情）
- `codex.sse_event`（流事件类型、成功/失败、耗时，以及 `response.completed` 时的 token 计数）
- `codex.websocket_request` 和 `codex.websocket_event`（请求耗时以及每条消息的类型/成功/错误）
- `codex.user_prompt`（长度；除非明确启用，内容会被隐去）
- `codex.agent_response`（当 `otel.log_agent_responses = true` 时，主代理和派生子代理的最终回答）
- `codex.guardian_assessment`（当 `otel.log_guardian_assessments = true` 时，已完成的自动审批审阅）
- `codex.tool_decision`（批准/拒绝，以及决定来自配置还是用户）
- `codex.tool_result`（耗时、成功、输出片段）

### 发出的 OTel 指标

启用 OTel 指标管道后，Codex 会为 API、流和工具活动发送计数器和耗时直方图。

下面的每个指标还包含默认元数据标签：`auth_mode`、`originator`、`session_source`、`model` 和 `app.version`。

| 指标                                  | 类型      | 字段                | 描述                                                              |
| ------------------------------------- | --------- | ------------------- | ----------------------------------------------------------------- |
| `codex.api_request`                   | 计数器    | `status`、`success` | 按 HTTP 状态和成功/失败统计的 API 请求数。                        |
| `codex.api_request.duration_ms`       | 直方图    | `status`、`success` | API 请求耗时（毫秒）。                                            |
| `codex.sse_event`                     | 计数器    | `kind`、`success`   | 按事件类型和成功/失败统计的 SSE 事件数。                          |
| `codex.sse_event.duration_ms`         | 直方图    | `kind`、`success`   | SSE 事件处理耗时（毫秒）。                                        |
| `codex.websocket.request`             | 计数器    | `success`           | 按成功/失败统计的 WebSocket 请求数。                              |
| `codex.websocket.request.duration_ms` | 直方图    | `success`           | WebSocket 请求耗时（毫秒）。                                      |
| `codex.websocket.event`               | 计数器    | `kind`、`success`   | 按类型和成功/失败统计的 WebSocket 消息/事件数。                   |
| `codex.websocket.event.duration_ms`   | 直方图    | `kind`、`success`   | WebSocket 消息/事件处理耗时（毫秒）。                             |
| `codex.tool.call`                     | 计数器    | `tool`、`success`   | 按工具名称和成功/失败统计的工具调用数。                           |
| `codex.tool.call.duration_ms`         | 直方图    | `tool`、`success`   | 按工具名称和结果统计的工具执行耗时（毫秒）。                      |

有关遥测的更多安全和隐私指引，请见[安全](https://learn.chatgpt.com/docs/agent-approvals-security#monitoring-and-telemetry)。

### 指标

默认情况下，Codex 会定期向 OpenAI 发送少量匿名使用情况和健康数据。这有助于检测 Codex 何时工作不正常，并显示正在使用哪些功能和配置选项，以便 Codex 团队聚焦于最重要的事项。这些指标不包含任何个人可识别信息（PII）。指标收集独立于 OTel 日志/追踪导出。

要禁用分析以及内置的 `statsig` 指标导出器，请在配置中设置分析标志：

```toml
[analytics]
enabled = false
```

如果要一并禁用自定义 OTLP 指标导出器，请设置 `otel.metrics_exporter = "none"`。

每个指标包含其自身的字段，以及下面的默认上下文字段。

#### 默认上下文字段（适用于每个事件/指标）

- `auth_mode`：`swic` | `api` | `unknown`。
- `model`：所用模型的名称。
- `app.version`：Codex 版本。

#### 指标目录

每个指标包含必需字段以及上面的默认上下文字段。下面的指标名称省略了 `codex.` 前缀。
大多数指标名称集中在 `codex-rs/otel/src/metrics/names.rs` 中；该文件之外发出的功能专用指标也包含在此处。
如果某个指标包含 `tool` 字段，它反映的是所使用的内部工具（例如 `apply_patch` 或 `shell`），不包含 `codex` 尝试应用的实际 shell 命令或补丁。

#### 运行时和模型传输

| 指标                                            | 类型      | 字段                 | 描述                                                         |
| ----------------------------------------------- | --------- | -------------------- | ------------------------------------------------------------ |
| `api_request`                                   | 计数器    | `status`、`success`  | 按 HTTP 状态和成功/失败统计的 API 请求数。                   |
| `api_request.duration_ms`                       | 直方图    | `status`、`success`  | API 请求耗时（毫秒）。                                       |
| `sse_event`                                     | 计数器    | `kind`、`success`    | 按事件类型和成功/失败统计的 SSE 事件数。                     |
| `sse_event.duration_ms`                         | 直方图    | `kind`、`success`    | SSE 事件处理耗时（毫秒）。                                   |
| `websocket.request`                             | 计数器    | `success`            | 按成功/失败统计的 WebSocket 请求数。                         |
| `websocket.request.duration_ms`                 | 直方图    | `success`            | WebSocket 请求耗时（毫秒）。                                 |
| `websocket.event`                               | 计数器    | `kind`、`success`    | 按类型和成功/失败统计的 WebSocket 消息/事件数。              |
| `websocket.event.duration_ms`                   | 直方图    | `kind`、`success`    | WebSocket 消息/事件处理耗时（毫秒）。                        |
| `responses_api_overhead.duration_ms`            | 直方图    |                      | WebSocket 响应的 Responses API 开销计时。                   |
| `responses_api_inference_time.duration_ms`      | 直方图    |                      | WebSocket 响应的 Responses API 推理计时。                   |
| `responses_api_engine_iapi_ttft.duration_ms`    | 直方图    |                      | Responses API 引擎 IAPI 首 token 时间计时。                  |
| `responses_api_engine_service_ttft.duration_ms` | 直方图    |                      | Responses API 引擎服务首 token 时间计时。                    |
| `responses_api_engine_iapi_tbt.duration_ms`     | 直方图    |                      | Responses API 引擎 IAPI token 间隔时间计时。                 |
| `responses_api_engine_service_tbt.duration_ms`  | 直方图    |                      | Responses API 引擎服务 token 间隔时间计时。                  |
| `transport.fallback_to_http`                    | 计数器    | `from_wire_api`      | WebSocket 回退到 HTTP 的次数。                               |
| `remote_models.fetch_update.duration_ms`        | 直方图    |                      | 获取远程模型定义的时间。                                     |
| `remote_models.load_cache.duration_ms`          | 直方图    |                      | 加载远程模型缓存的时间。                                     |
| `startup_prewarm.duration_ms`                   | 直方图    | `status`             | 按结果统计的启动预热耗时。                                   |
| `startup_prewarm.age_at_first_turn_ms`          | 直方图    | `status`             | 第一个真实轮次解析预热缓存时的启动预热年龄。                 |
| `cloud_requirements.fetch.duration_ms`          | 直方图    |                      | 工作区托管的云端 requirements 获取耗时。                     |
| `cloud_requirements.fetch_attempt`              | 计数器    | 见注释               | 工作区托管的云端 requirements 获取尝试次数。                 |
| `cloud_requirements.fetch_final`                | 计数器    | 见注释               | 工作区托管的云端 requirements 获取最终结果。                 |
| `cloud_requirements.load`                       | 计数器    | `trigger`、`outcome` | 工作区托管的云端 requirements 加载结果。                     |

`cloud_requirements.fetch_attempt` 指标包含 `trigger`、`attempt`、`outcome` 和 `status_code` 字段。`cloud_requirements.fetch_final` 指标包含 `trigger`、`outcome`、`reason`、`attempt_count` 和 `status_code` 字段。

#### 轮次和工具活动

| 指标                                   | 类型      | 字段                                                                      | 描述                                                                                                             |
| -------------------------------------- | --------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `turn.e2e_duration_ms`                 | 直方图    |                                                                           | 完整轮次的端到端时间。                                                                                           |
| `turn.ttft.duration_ms`                | 直方图    |                                                                           | 轮次的首 token 时间。                                                                                            |
| `turn.ttfm.duration_ms`                | 直方图    |                                                                           | 轮次的首个模型输出项时间。                                                                                       |
| `turn.network_proxy`                   | 计数器    | `active`、`tmp_mem_enabled`                                               | 该轮次中托管网络代理是否处于活动状态。                                                                           |
| `turn.memory`                          | 计数器    | `read_allowed`、`feature_enabled`、`config_use_memories`、`has_citations` | 每轮记忆读取可用性与记忆引用使用情况。                                                                           |
| `turn.tool.call`                       | 直方图    | `tmp_mem_enabled`                                                         | 该轮次中的工具调用数。                                                                                           |
| `turn.token_usage`                     | 直方图    | `token_type`、`tmp_mem_enabled`                                           | 按 token 类型（`total`、`input`、`cached_input`、`output` 或 `reasoning_output`）统计的每轮 token 用量。          |
| `tool.call`                            | 计数器    | `tool`、`success`                                                         | 按工具名称和成功/失败统计的工具调用数。                                                                          |
| `tool.call.duration_ms`                | 直方图    | `tool`、`success`                                                         | 按工具名称和结果统计的工具执行耗时（毫秒）。                                                                     |
| `tool.unified_exec`                    | 计数器    | `tty`                                                                     | 按 TTY 模式统计的统一 exec 工具调用数。                                                                          |
| `approval.requested`                   | 计数器    | `tool`、`approved`                                                        | 工具审批请求结果（`approved`、`approved_with_amendment`、`approved_for_session`、`denied`、`abort`）。            |
| `mcp.call`                             | 计数器    | 见注释                                                                    | MCP 工具调用结果。                                                                                               |
| `mcp.call.duration_ms`                 | 直方图    | 见注释                                                                    | MCP 工具调用耗时。                                                                                               |
| `mcp.tools.list.duration_ms`           | 直方图    | `cache`                                                                   | MCP 工具列表耗时，包括缓存命中/未命中状态。                                                                      |
| `mcp.tools.fetch_uncached.duration_ms` | 直方图    |                                                                           | 未命中缓存的 MCP 工具获取耗时。                                                                                  |
| `mcp.tools.cache_write.duration_ms`    | 直方图    |                                                                           | Codex Apps MCP 工具缓存写入耗时。                                                                                |
| `hooks.run`                            | 计数器    | `hook_name`、`source`、`status`                                           | 按 hook 名称、来源和状态统计的 hook 运行次数。                                                                   |
| `hooks.run.duration_ms`                | 直方图    | `hook_name`、`source`、`status`                                           | hook 运行耗时（毫秒）。                                                                                          |

`mcp.call` 和 `mcp.call.duration_ms` 指标包含 `status`；正常的工具调用发送还会包含 `tool`，以及可用时的 `connector_id` 和 `connector_name`。被阻止的 Codex Apps MCP 调用可能仅带 `status` 发出 `mcp.call`。

#### 线程、任务和功能

| 指标                              | 类型      | 字段                  | 描述                                                                               |
| --------------------------------- | --------- | --------------------- | ---------------------------------------------------------------------------------- |
| `feature.state`                   | 计数器    | `feature`、`value`    | 与默认值不同的功能值（每个非默认项发送一行）。                                     |
| `status_line`                     | 计数器    |                       | 使用已配置的状态行启动会话。                                                       |
| `model_warning`                   | 计数器    |                       | 向模型发送的警告。                                                                 |
| `thread.started`                  | 计数器    | `is_git`              | 创建新线程，并标记工作目录是否位于 Git 仓库中。                                     |
| `conversation.turn.count`         | 计数器    |                       | 每个线程的用户/助手轮次数，在线程结束时记录。                                       |
| `thread.fork`                     | 计数器    | `source`              | 通过分叉现有线程创建的新线程。                                                     |
| `thread.rename`                   | 计数器    |                       | 线程被重命名。                                                                     |
| `thread.side`                     | 计数器    | `source`              | 创建旁支对话。                                                                     |
| `thread.skills.enabled_total`     | 直方图    |                       | 新线程启用的技能数。                                                               |
| `thread.skills.kept_total`        | 直方图    |                       | 提示词渲染后保留的已启用技能数。                                                   |
| `thread.skills.truncated`         | 直方图    |                       | 技能渲染是否截断了已启用技能列表（`1` 或 `0`）。                                   |
| `task.compact`                    | 计数器    | `type`                | 按类型（`remote` 或 `local`）统计的压缩次数，包括手动和自动。                       |
| `task.review`                     | 计数器    |                       | 触发的评审次数。                                                                   |
| `task.undo`                       | 计数器    |                       | 触发的撤销操作次数。                                                               |
| `task.user_shell`                 | 计数器    |                       | 用户 shell 操作次数（例如 TUI 中的 `!`）。                                         |
| `shell_snapshot`                  | 计数器    | 见注释                | 获取 shell 快照是否成功。                                                          |
| `shell_snapshot.duration_ms`      | 直方图    | `success`             | 获取 shell 快照的时间。                                                            |
| `skill.injected`                  | 计数器    | `status`、`skill`     | 按技能统计的技能注入结果。                                                         |
| `plugins.startup_sync`            | 计数器    | `transport`、`status` | 精选插件的启动同步尝试。                                                           |
| `plugins.startup_sync.final`      | 计数器    | `transport`、`status` | 精选插件启动同步的最终结果。                                                       |
| `multi_agent.spawn`               | 计数器    | `role`                | 按角色统计的代理派生次数。                                                         |
| `multi_agent.resume`              | 计数器    |                       | 代理恢复次数。                                                                     |
| `multi_agent.nickname_pool_reset` | 计数器    |                       | 代理昵称池重置次数。                                                               |

`shell_snapshot` 指标包含 `success`，失败时还包含 `failure_reason`。

#### 记忆和本地状态

| 指标                           | 类型      | 字段                      | 描述                                                      |
| ------------------------------ | --------- | ------------------------- | --------------------------------------------------------- |
| `memory.phase1`                | 计数器    | `status`                  | 按状态统计的记忆第 1 阶段任务数。                         |
| `memory.phase1.e2e_ms`         | 直方图    |                           | 记忆第 1 阶段的端到端耗时。                               |
| `memory.phase1.output`         | 计数器    |                           | 写入的记忆第 1 阶段输出数。                               |
| `memory.phase1.token_usage`    | 直方图    | `token_type`              | 按 token 类型统计的记忆第 1 阶段 token 用量。             |
| `memory.phase2`                | 计数器    | `status`                  | 按状态统计的记忆第 2 阶段任务数。                         |
| `memory.phase2.e2e_ms`         | 直方图    |                           | 记忆第 2 阶段的端到端耗时。                               |
| `memory.phase2.input`          | 计数器    |                           | 记忆第 2 阶段输入数。                                     |
| `memory.phase2.token_usage`    | 直方图    | `token_type`              | 按 token 类型统计的记忆第 2 阶段 token 用量。             |
| `memories.usage`               | 计数器    | `kind`、`tool`、`success` | 按类型、工具和成功/失败统计的记忆使用情况。               |
| `external_agent_config.detect` | 计数器    | 见注释                    | 按迁移项类型统计的外部智能体配置检测次数。                |
| `external_agent_config.import` | 计数器    | 见注释                    | 按迁移项类型统计的外部智能体配置导入次数。                |
| `db.backfill`                  | 计数器    | `status`                  | 初始状态数据库回填结果（`upserted`、`failed`）。          |
| `db.backfill.duration_ms`      | 直方图    | `status`                  | 初始状态数据库回填的耗时。                                |
| `db.error`                     | 计数器    | `stage`                   | 状态数据库操作期间的错误。                                |

`external_agent_config.detect` 和 `external_agent_config.import` 指标包含 `migration_type`；技能迁移还包含 `skills_count`。

#### Windows 沙箱

| 指标                                             | 类型      | 字段                                      | 描述                                                   |
| ------------------------------------------------ | --------- | ----------------------------------------- | ------------------------------------------------------ |
| `windows_sandbox.setup_success`                  | 计数器    | `originator`、`mode`                      | Windows 沙箱设置成功次数。                             |
| `windows_sandbox.setup_failure`                  | 计数器    | `originator`、`mode`                      | Windows 沙箱设置失败次数。                             |
| `windows_sandbox.setup_duration_ms`              | 直方图    | `result`、`originator`、`mode`            | Windows 沙箱设置耗时。                                 |
| `windows_sandbox.elevated_setup_success`         | 计数器    |                                           | 提权 Windows 沙箱设置成功次数。                        |
| `windows_sandbox.elevated_setup_failure`         | 计数器    | 见注释                                    | 提权 Windows 沙箱设置失败次数。                        |
| `windows_sandbox.elevated_setup_canceled`        | 计数器    | 见注释                                    | 被取消的提权 Windows 沙箱设置尝试次数。                |
| `windows_sandbox.elevated_setup_duration_ms`     | 直方图    | `result`                                  | 提权 Windows 沙箱设置耗时。                            |
| `windows_sandbox.elevated_prompt_shown`          | 计数器    |                                           | 显示提权沙箱设置提示的次数。                           |
| `windows_sandbox.elevated_prompt_accept`         | 计数器    |                                           | 接受提权沙箱设置提示的次数。                           |
| `windows_sandbox.elevated_prompt_use_legacy`     | 计数器    |                                           | 用户从提权提示中选择旧版沙箱的次数。                   |
| `windows_sandbox.elevated_prompt_quit`           | 计数器    |                                           | 用户从提权提示中退出的次数。                           |
| `windows_sandbox.fallback_prompt_shown`          | 计数器    |                                           | 显示回退沙箱提示的次数。                               |
| `windows_sandbox.fallback_retry_elevated`        | 计数器    |                                           | 用户从回退提示中重试提权设置的次数。                   |
| `windows_sandbox.fallback_use_legacy`            | 计数器    |                                           | 用户从回退提示中选择旧版沙箱的次数。                   |
| `windows_sandbox.fallback_prompt_quit`           | 计数器    |                                           | 用户从回退提示中退出的次数。                           |
| `windows_sandbox.legacy_setup_preflight_failed`  | 计数器    | 见注释                                    | 旧版 Windows 沙箱设置预检失败次数。                    |
| `windows_sandbox.setup_elevated_sandbox_command` | 计数器    |                                           | 调用提权沙箱设置命令的次数。                           |
| `windows_sandbox.createprocessasuserw_failed`    | 计数器    | `error_code`、`path_kind`、`exe`、`level` | Windows `CreateProcessAsUserW` 失败次数。              |

提权设置失败指标在 Windows 设置失败详情可用时包含 `code` 和 `message`，从共享设置路径发出时还可能包含 `originator`。`windows_sandbox.legacy_setup_preflight_failed` 指标从共享设置路径发出时包含 `originator`，但回退提示的预检失败可能不包含任何字段。

### 反馈控制

默认情况下，本地客户端允许用户通过 `/feedback` 发送反馈。要禁用在机器上从 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展上传反馈，请更新配置：

```toml
[feedback]
enabled = false
```

如果你的本地应用服务器支持诊断归档，即使上传已关闭，也可在 CLI 的 `/feedback` 编辑器中按 <kbd>Ctrl</kbd>+<kbd>&nbsp;S&nbsp;</kbd> 将 ZIP 保存到本地。

### 隐藏或显示推理事件

如果你希望减少嘈杂的“推理”输出（例如在 CI 日志中），可以将其抑制：

```toml
hide_agent_reasoning = true
```

如果你希望在模型发出原始推理内容时将其显示出来：

```toml
show_raw_agent_reasoning = true
```

只有在你的工作流可以接受时才启用原始推理。某些模型/提供方（如 `gpt-oss`）不会发出原始推理；在这种情况下，该设置没有可见效果。

## 通知

使用 `notify` 可在 Codex 发出受支持的事件时触发外部程序（目前仅 `agent-turn-complete`）。这适用于桌面通知弹窗、聊天 Webhook、CI 更新，或内置 TUI 通知未覆盖的任何旁路（side-channel）告警。

<CodeSampleNote client:load language="python" languages={Object.keys(samples.all.codexConfigAdvanced.notifications())}>

```toml
notify = ["python3", "/path/to/notify.py"]
```

</CodeSampleNote>

这些程序用于在 macOS 上响应 `agent-turn-complete`。请先安装 `terminal-notifier`。

<CodeSampleNote client:load language="typescript" languages={Object.keys(samples.all.codexConfigAdvanced.notifications())}>

对于 TypeScript，请将源代码保存为 `notify.ts`，并配置 `notify = ["node", "--experimental-strip-types", "/path/to/notify.ts"]`。

</CodeSampleNote>

```typescript
import { execFileSync } from "node:child_process";

const argument = process.argv[2];
if (!argument)
  throw new Error("Pass the Codex notification JSON as one argument");
const notification = JSON.parse(argument);
if (notification.type === "agent-turn-complete") {
  execFileSync(
    "terminal-notifier",
    [
      "-title",
      `Codex: ${notification["last-assistant-message"] ?? "Turn Complete!"}`,
      "-message",
      (notification["input-messages"] ?? []).join(" "),
      "-group",
      `codex-${notification["thread-id"] ?? ""}`,
      "-activate",
      "com.googlecode.iterm2",
    ],
    { stdio: "inherit" }
  );
}
```

```python
#!/usr/bin/env python3
import argparse
import json
import subprocess
import sys

def main() -> int:
    parser = argparse.ArgumentParser(
        description="Show a Codex turn-completion notification on macOS."
    )
    parser.add_argument("notification", type=json.loads, help="Codex notification JSON")
    notification = parser.parse_args().notification
    if notification.get("type") != "agent-turn-complete":
        return 0
    title = f"Codex: {notification.get('last-assistant-message', 'Turn Complete!')}"
    message = " ".join(notification.get("input-messages", []))
    subprocess.check_output(
        [
            "terminal-notifier",
            "-title",
            title,
            "-message",
            message,
            "-group",
            "codex-" + notification.get("thread-id", ""),
            "-activate",
            "com.googlecode.iterm2",
        ]
    )
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

```go
package main

import (
	"encoding/json"
	"errors"
	"fmt"
	"os"
	"os/exec"
	"strings"
)

type notificationEvent struct {
	Type                 string   `json:"type"`
	LastAssistantMessage *string  `json:"last-assistant-message"`
	InputMessages        []string `json:"input-messages"`
	ThreadID             string   `json:"thread-id"`
}

func run(arguments []string) error {
	if len(arguments) != 1 {
		return errors.New("Pass the Codex notification JSON as one argument")
	}
	var notification *notificationEvent
	if err := json.Unmarshal([]byte(arguments[0]), &notification); err != nil {
		return fmt.Errorf("parse Codex notification: %w", err)
	}
	if notification == nil {
		return errors.New("Codex notification must be a JSON object")
	}
	if notification.Type != "agent-turn-complete" {
		return nil
	}
	command := notificationCommand(notification)
	command.Stdin = os.Stdin
	command.Stdout = os.Stdout
	command.Stderr = os.Stderr
	return command.Run()
}

// notificationCommand builds an argument vector without invoking a shell.
func notificationCommand(notification *notificationEvent) *exec.Cmd {
	lastMessage := "Turn Complete!"
	if notification.LastAssistantMessage != nil {
		lastMessage = *notification.LastAssistantMessage
	}
	return exec.Command(
		"terminal-notifier",
		"-title", "Codex: "+lastMessage,
		"-message", strings.Join(notification.InputMessages, " "),
		"-group", "codex-"+notification.ThreadID,
		"-activate", "com.googlecode.iterm2",
	)
}

func main() {
	if err := run(os.Args[1:]); err != nil {
		var exitError *exec.ExitError
		if errors.As(err, &exitError) && exitError.ExitCode() >= 0 {
			os.Exit(exitError.ExitCode())
		}
		fmt.Fprintln(os.Stderr, err)
		os.Exit(1)
	}
}
```

```java
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.StringJoiner;

if (args.length != 1) {
  throw new IllegalArgumentException("Pass the Codex notification JSON as one argument");
}
JsonNode notification =
    new ObjectMapper().enable(DeserializationFeature.FAIL_ON_TRAILING_TOKENS).readTree(args[0]);
if (notification == null || !notification.isObject()) {
  throw new IllegalArgumentException("Codex notification must be a JSON object");
}
if (notification.path("type").asText("").equals("agent-turn-complete")) {
  StringJoiner message = new StringJoiner(" ");
  JsonNode inputs = notification.path("input-messages");
  if (!inputs.isMissingNode() && !inputs.isNull()) {
    if (!inputs.isArray()) {
      throw new IllegalArgumentException("input-messages must be an array");
    }
    for (JsonNode input : inputs) {
      if (!input.isTextual() && !input.isNull()) {
        throw new IllegalArgumentException("input-messages must contain strings or null");
      }
      message.add(input.asText(""));
    }
  }
  Process process =
      new ProcessBuilder(
              "terminal-notifier",
              "-title",
              "Codex: " + notification.path("last-assistant-message").asText("Turn Complete!"),
              "-message",
              message.toString(),
              "-group",
              "codex-" + notification.path("thread-id").asText(""),
              "-activate",
              "com.googlecode.iterm2")
          .inheritIO()
          .start();
  System.exit(process.waitFor());
}
```

```csharp
using System;
using System.Diagnostics;
using System.Linq;
using System.Text.Json;
using System.Threading.Tasks;

string[] arguments = Environment.GetCommandLineArgs();
if (arguments.Length < 2)
{
    throw new ArgumentException("Pass the Codex notification JSON as one argument");
}

using JsonDocument document = JsonDocument.Parse(arguments[^1]);
JsonElement notification = document.RootElement;
if (notification.TryGetProperty("type", out JsonElement type)
    && type.GetString() == "agent-turn-complete")
{
    string lastMessage = notification.TryGetProperty("last-assistant-message", out JsonElement last)
        ? last.GetString() ?? "Turn Complete!"
        : "Turn Complete!";
    string message = notification.TryGetProperty("input-messages", out JsonElement inputs)
        && inputs.ValueKind != JsonValueKind.Null
        ? string.Join(" ", inputs.EnumerateArray().Select(item => item.GetString() ?? ""))
        : "";
    string threadId = notification.TryGetProperty("thread-id", out JsonElement thread)
        ? thread.GetString() ?? ""
        : "";

    ProcessStartInfo startInfo = new("terminal-notifier")
    {
        UseShellExecute = false,
    };
    foreach (string argument in new[]
    {
        "-title", $"Codex: {lastMessage}",
        "-message", message,
        "-group", $"codex-{threadId}",
        "-activate", "com.googlecode.iterm2",
    })
    {
        startInfo.ArgumentList.Add(argument);
    }

    using Process process = Process.Start(startInfo)
        ?? throw new InvalidOperationException("Could not start terminal-notifier");
    await process.WaitForExitAsync();
    if (process.ExitCode != 0)
    {
        Environment.Exit(process.ExitCode);
    }
}
```

```ruby
require "json"

raise ArgumentError, "Pass the Codex notification JSON as one argument" unless ARGV.length == 1

notification = JSON.parse(ARGV.fetch(0))
raise ArgumentError, "Codex notification must be a JSON object" unless notification.is_a?(Hash)

if notification["type"] == "agent-turn-complete"
  inputs = notification["input-messages"]
  inputs = [] if inputs.nil?
  raise ArgumentError, "input-messages must be an array of strings or null" unless inputs.is_a?(Array)

  unless inputs.all? { |input| input.nil? || input.is_a?(String) }
    raise ArgumentError, "input-messages must be an array of strings or null"
  end

  pid = Process.spawn(
    "terminal-notifier",
    "-title", "Codex: #{notification["last-assistant-message"] || "Turn Complete!"}",
    "-message", inputs.join(" "),
    "-group", "codex-#{notification["thread-id"] || ""}",
    "-activate", "com.googlecode.iterm2"
  )
  _, status = Process.wait2(pid)
  raise "Notification child status unavailable" unless status

  exit(status.exitstatus || 128 + status.termsig)
end
```

脚本接收单个 JSON 参数。常见字段包括：

- `type`（目前为 `agent-turn-complete`）
- `thread-id`（会话标识符）
- `turn-id`（轮次标识符）
- `cwd`（工作目录）
- `input-messages`（导致该轮次的用户消息）
- `last-assistant-message`（最后一条助手消息的文本）

将脚本放在磁盘上的某个位置，并让 `notify` 指向它。

#### `notify` 与 `tui.notifications` 的对比

- `notify` 运行外部程序（适合 Webhook、桌面通知器、CI hooks）。
- `tui.notifications` 内置于 TUI 中，可按事件类型选择性过滤（例如 `agent-turn-complete` 和 `approval-requested`）。
- `tui.notification_method` 控制 TUI 如何发出终端通知（`auto`、`osc9` 或 `bel`）。
- `tui.notification_condition` 控制 TUI 通知是仅在终端处于 `unfocused` 时触发，还是 `always` 触发。

在 `auto` 模式下，Codex 优先使用 OSC 9 通知（一种终端转义序列，某些终端会将其解释为桌面通知），否则回退到 BEL（`\x07`）。

准确的键名请见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

## 历史记录持久化

默认情况下，Codex 将本地会话记录保存在 `CODEX_HOME` 下（例如 `~/.codex/history.jsonl`）。要禁用本地历史记录持久化：

```toml
[history]
persistence = "none"
```

要限制历史记录文件的大小，请设置 `history.max_bytes`。当文件超过上限时，Codex 会丢弃最早的条目并压缩文件，同时保留最新的记录。

```toml
[history]
max_bytes = 104857600 # 100 MiB
```

## 可点击引用

如果你使用支持该功能的终端/编辑器集成，Codex 可以将文件引用渲染为可点击链接。配置 `file_opener` 以选择 Codex 使用的 URI 方案：

```toml
file_opener = "vscode" # or cursor, windsurf, vscode-insiders, none
```

示例：类似 `/home/user/project/main.py:42` 的引用可以改写为可点击的 `vscode://file/...:42` 链接。

## 项目指令发现

Codex 会读取 `AGENTS.md`（及相关文件），并在会话的第一轮中纳入有限数量的项目指引。有两个旋钮控制这一行为：

- `project_doc_max_bytes`：从每个 `AGENTS.md` 文件读取多少内容
- `project_doc_fallback_filenames`：当某个目录层级缺少 `AGENTS.md` 时尝试的其他文件名

详细演练请见[使用 AGENTS.md 的自定义指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。

## 桌面应用

本节中的选项仅适用于 ChatGPT 桌面应用。

### 添加自定义文件处理程序

在用户级 `~/.codex/config.toml` 中，在 `desktop.custom_file_handlers` 下添加条目，以在 ChatGPT 桌面应用默认不支持的编辑器或内部启动器中打开文件。每个条目都会向应用的 **Open in** 菜单添加一个编辑器目标。当 `command` 是现有的绝对路径或可从应用的 `PATH` 解析时，应用会列出该目标。

以下示例展示向处理程序传递文件的三种方式：

```toml
# Append the opened path directly after the command.
[desktop.custom_file_handlers.vscodium]
label = "VSCodium"
icon = "/Users/you/.codex/icons/vscodium.png"
command = "codium"

# Place fixed arguments before the opened path.
[desktop.custom_file_handlers.textedit]
label = "TextEdit"
icon = "/Users/you/.codex/icons/textedit.png"
command = "/usr/bin/open"
args = ["-a", "TextEdit"]

# Append one JSON argument with the path and editor context.
[desktop.custom_file_handlers.company_editor]
label = "Company Editor"
icon = "/opt/company/editor/icon.png"
command = "/opt/company/bin/editor"
input = "json_argument"
```

保存 `config.toml`，然后重启 ChatGPT 桌面应用。

处理程序 ID 是 TOML 表头的最后一段。它必须包含 1–64 个字符，以 ASCII 字母或数字开头，其余部分只能包含 ASCII 字母、数字、句点、下划线或连字符。应用会以 `custom:` 前缀公开该 ID；例如 `company_editor` 变为 `custom:company_editor`。如果 ID 包含句点，请给它加引号，以免 TOML 将其解释为嵌套表。例如：

```toml
[desktop.custom_file_handlers."company.editor"]
label = "Company Editor"
icon = "/opt/company/editor/icon.png"
command = "/opt/company/bin/editor"
```

每个处理程序支持以下字段：

| 字段           | 必需 | 描述                                                                                                                                                              |
| -------------- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `label`        | 是   | 应用中的显示名称。                                                                                                                                                |
| `icon`         | 是   | 捆绑的应用图标（如 `apps/vscode.png`）、base64 `data:image/...` URL、`file:` URI 或绝对本地图片路径。不支持的来源会使用默认的 VS Code 图标。                     |
| `command`      | 是   | 用于检测和启动的可执行文件路径或命令名。                                                                                                                          |
| `args`         | 否   | 插入在 `command` 和文件输入之间的字符串数组。默认为 `[]`。                                                                                                        |
| `input`        | 否   | 应用发送文件输入的方式：`path`、`json_argument` 或 `json_stdin`。默认为 `path`。                                                                                  |
| `supports_ssh` | 否   | 是否为 SSH 工作区中的文件提供该处理程序。默认为 `false`。当处理程序需要远程主机和路径详情时，请使用 `json_stdin`。                                                |

`input` 值控制 `args` 之后的内容：

- `path`：将路径作为最后一个命令参数追加。
- `json_argument`：追加一个 JSON 对象，包含 `target`、`path`、`appPath` 和 `location`。`location` 的值是一个包含从 1 开始的 `line` 和 `column` 值的对象，或 `null`。
- `json_stdin`：将 JSON 对象写入标准输入，而不是添加参数。它还包括 `hostConfig`、`remoteWorkspaceRoot` 和 `remotePath`；这些字段在适用时为 `null`。

例如，当用户打开特定的源代码位置时，`company_editor` 可以接收以下参数：

```json
{
  "target": "custom:company_editor",
  "path": "/repo/src/index.ts",
  "appPath": null,
  "location": { "line": 12, "column": 3 }
}
```

将自定义处理程序选为首选编辑器时，该选择会以与选择内置编辑器相同的方式持久保存，包括按项目偏好。

## TUI 选项

不带子命令运行 `codex` 会启动交互式终端界面（TUI）。Codex 在 `[tui]` 下公开了一些 TUI 专用配置，包括：

- `tui.notifications`：启用/禁用通知（或限制为特定类型）
- `tui.notification_method`：为终端通知选择 `auto`、`osc9` 或 `bel`
- `tui.notification_condition`：选择通知是在 `unfocused` 还是 `always` 时触发
- `tui.animations`：启用/禁用 ASCII 动画和闪烁效果
- `tui.alternate_screen`：控制备用屏幕的使用（设为 `never` 以保留终端回滚缓冲区）
- `tui.max_conversation_width`：限制宽终端中的[对话宽度](https://learn.chatgpt.com/docs/cli-customization#conversation-width)
- `tui.show_tooltips`：显示或隐藏欢迎屏幕上的新手提示

`tui.notification_method` 默认为 `auto`。在 `auto` 模式下，当终端似乎支持 OSC 9 通知（一种终端转义序列，某些终端会将其解释为桌面通知）时，Codex 优先使用它，否则回退到 BEL（`\x07`）。

完整键列表请见[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。
