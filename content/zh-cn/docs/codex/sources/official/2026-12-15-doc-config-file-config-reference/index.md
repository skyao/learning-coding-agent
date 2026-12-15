---
title: "Codex 文档：配置参考"
linkTitle: "配置参考"
date: 2026-12-15
originalTitle: "Configuration Reference"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-reference"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全, 模型]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文以 <ConfigTable> 组件源码形式保存两张配置键表（config.toml 与 requirements.toml），并保留若干 <a id> 锚点。已翻译。

**内容摘要**：本页是 Codex 配置文件的完整键位参考，先列出 Local computer access with Work Cloud 下的设置范围与兼容性限制、Agent Security 要求，以及策略优先级说明。主体分 config.toml 和 requirements.toml 两部分，以配置表列出各键的类型与说明：config.toml 涵盖模型、审批与沙箱、权限配置文件、MCP 服务器、多智能体角色、记忆、hooks、模型提供方、OTel、应用与连接器、Windows 沙箱等。config.toml 部分之后给出 JSON Schema 链接、VS Code/Cursor 的 #:schema 自动补全配置行，以及 experimental_instructions_file 更名为 model_instructions_file 的提示。requirements.toml 部分说明管理员强制配置的适用范围，并列出受管要求键。

**保留理由**：提供 config.toml 与 requirements.toml 全部配置键的类型和语义，可用于核对具体键名、默认值与受管限制。

---

配置参考

将本页用作 Codex 配置文件的全文检索参考。如需概念性指导和示例，请从[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)和[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced)开始。

<a id="settings-for-synced-chatgpt-work"></a>

## Work Cloud 本地计算机访问（Local computer access with Work Cloud）的设置

启用 Work Cloud 本地计算机访问后，OpenAI 的云端协调任务，受支持的工具在云端或已连接的计算机上运行。要求设定限制；配置值提供默认值。

使用策略 API 管理全局设置（Global settings）。要管理本地或 Codex Cloud 设置，请使用 Agent Security 界面（Agent Security UI）。迁移后，现有的全局 API 工作流仍然可用。测试你的脚本和 Terraform 集成，并确认策略分配和优先级顺序未发生变化。支持某个 `requirements.toml` 字段本身并不代表具备 API 兼容性。

| 设置或设置类别                                           | 在 Work Cloud 本地计算机访问中的作用域                                                                                   | 指南                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 审批策略和评审要求                           | 启用托管策略（managed policy）时的全局编排器策略（Global orchestrator policy）                                                                        | 将审批和评审控制保留在全局。环境覆盖无法更改编排器控制。本地执行和云容器执行有各自的策略作用域。                                                                                                                                                                                                                                                                                                                                  |
| 托管应用、MCP 服务器、插件、市场以及命令规则 | 全局策略                                                                                                                    | 将这些控制保留在全局。不要因为字段出现在模式中，就认为该字段可以按环境编辑。                                                                                                                                                                                                                                                                                                                    |
| 文件、沙箱和可移植网络要求                    | 本地执行                                                                                                                  | 对于本地执行，MDM 和旧版托管设备要求的优先级高于 Agent Security。设备的系统要求文件优先级低于 Agent Security。新的企业级 `requirements.toml` 配置不适用于 Work 云容器，后者保留现有的 Work Cloud 策略。                                                                                                                                               |
| 平台相关的执行器控制                         | 运行该步骤的计算机                                                                                                        | 支持情况取决于执行器和平台。                                                                                                                                                                                                                                                                                                                                                                                                       |
| 托管钩子（Managed hooks）                                                       | 在启用位置，由管理员定义的 MCP 钩子在云协调器（编排器）上针对受支持的生命周期事件和工具事件运行。 | 在依赖这些钩子之前，测试回调连接、确认它接收哪些事件，并检查失败如何影响任务。MCP 钩子不能提供完整的 Compliance API 审计跟踪（audit trail）。命令钩子、本地配置钩子和插件钩子不支持云编排，即使工具在本地执行也是如此。现有的受支持钩子仍适用于编排和执行都在本地的仅本地 Work 和 Codex 线程。 |
| 代理监听器地址、端口和进程设置               | 非可移植环境策略                                                                                                  | 云运行时不支持托管的 HTTP/SOCKS 监听端口和非回环代理监听器；套接字规则的支持情况取决于执行路径。自定义代理配置与受支持的目标限制相互独立。                                                                                                                                                                                                         |
| 仅应用设置和普通本地默认值                       | 未必会被云协调使用                                                                                   | 即使 Work Cloud 本地计算机访问不使用这些控制，应用强制实施的控制仍可能生效。云投递和云浏览器行为需要单独验证。                                                                                                                                                                                                                                                               |

<a id="agent-security-requirements-used-by-work-cloud"></a>

<a id="agent-security-requirements-for-synced-work"></a>

### Work Cloud 本地计算机访问的 Agent Security 要求

对于支持本地访问的 Work 和 dots，启用托管策略时，受支持的全局策略适用于共享云编排器（shared cloud orchestrator）。本地执行要求管辖已连接的计算机。Work 云容器和 dots 云计算机使用各自的执行配置和要求。请分别测试本地和云控制。

#### 在 Agent Security 界面中显示

- 允许的审批策略
- 允许的 Web 搜索模式

#### 通过 TOML 配置

- `allowed_approvals_reviewers`
- `auto_review`
- `guardian_policy_config`
- `apps`
- `mcp_servers`
- `plugins`
- `rules`

这些编排器要求保留在全局。它们不会配置共享云能力权限，也不会使本地执行设置可移植到 Work 云容器或 dots 云计算机。

<a id="work-sync-compatibility-limits"></a>

<a id="local-computer-access-compatibility-limits"></a>

### Work Cloud 本地计算机访问的兼容性限制

支持情况取决于字段、策略的投递方式以及任务运行的位置。在启用同步之前，检查成员的有效策略。某些控制需要在你的部署中测试，表中对此有说明。

在策略内部，优先级从高到低为：特定操作系统环境覆盖 → 所有操作系统环境覆盖 → 全局。优先级更高的策略会胜出，即使优先级更低的策略更为具体。

对于本地执行，MDM 和旧版托管设备要求的优先级高于 Agent Security，后者又高于设备的系统要求文件。某些要求（包括网络要求）具有特定字段的合并规则和运行时限制。示例见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

| **设置或类别**                                                                              | **Work Cloud 本地计算机访问兼容性**                                                               | **管理员指南**                                                                                                                                                                                                                                                                    |
| -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sqlite_home`、`log_dir`、`model_catalog_json`                                                     | 不支持作为托管云覆盖。                                                                             | 本地路径无法移动云存储或日志。本地模型目录不会延续。                                                                                                                                                                                             |
| `model_provider`、`model_providers`                                                                | 在托管的 Work Cloud 本地计算机访问要求或配置中不受支持。                         | 自定义推理网关和提供商连接不会通过这些字段延续。这与模型选择相互独立。                                                                                                                                                     |
| `enforce_residency`                                                                                | 在任何云策略中启用时，会阻止 Work Cloud 本地计算机访问。                                        | 如果任何云策略中启用了 `enforce_residency`，**允许本地计算机访问**会同时对 Work 和 dots 禁用。此保障措施不会配置工作区驻留，也不会单独禁用 Work Cloud 或 dots。                                                           |
| `application.network.enabled` 和 `application.network.domains`                                    | Work Cloud 本地计算机访问不支持。                                                               | 不要将这些应用目标限制用作 Work Cloud 本地计算机访问的命令网络控制。                                                                                                                                                           |
| `allow_browser_and_computer_use`、`in_app_browser`、`additional_developer_instructions`            | 云策略投递需要验证。Work Cloud 本地计算机访问会拒绝这些托管要求键。 | 浏览器限制有应用侧的检查。这不能证明云投递或云浏览器中的强制执行生效。`additional_developer_instructions` 需要编排器支持。                                                                                                        |
| `experimental_network` 和 `permissions.<profile>.network`                                         | 部分支持。受支持的目标和执行器限制与自定义代理配置不同。                      | 云运行时不支持托管的 HTTP/SOCKS 监听端口和非回环代理监听器；套接字规则的支持情况取决于执行路径。本地执行的合并行为与此相互独立。命令网络限制不会禁用托管搜索、MCP 或应用工具。 |
| 特性 / `feature_requirements`、模型、`computer_use`                                          | 部分支持。                                                                                                              | 已停用的开关（如 `tool_search` = false、`tool_search_always_defer_mcp_tools` = false、`js_repl` = true 和 `remote_control` = true）会被拒绝。某些计算机使用设置仍需端到端验证。                                                                |
| `browser_use`、`allow_appshots`、反馈、`allow_remote_control`、市场来源限制 | 应用或 app-server 会在某些策略投递路径上强制执行这些控制。                                          | 即使 Work Cloud 本地计算机访问忽略某个字段，应用控制仍可能生效。桌面浏览器站点规则不适用于 Work 云容器。请验证实际界面和策略投递路径。                                                                      |

配置模式中包含的键可能无法在 Work Cloud 本地计算机访问中工作，或可能不支持环境覆盖。关于全局基线和优先级，见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

## `config.toml`

用户级配置位于 `~/.codex/config.toml`。你也可以在 `.codex/config.toml` 文件中添加项目作用域的覆盖项。只有在你信任项目时，Codex 才会加载项目作用域的配置文件。

项目作用域配置无法覆盖机器本地的提供商、认证、
宿主拥有的应用请求元数据、通知、配置档（profile）选择
或遥测路由键。当以下键出现在项目本地的 `.codex/config.toml` 中时，Codex 会忽略它们：
`openai_base_url`、`chatgpt_base_url`、`apps_mcp_product_sku`、`model_provider`、
`model_providers`、`notify`、`profile`、`profiles`、
`experimental_realtime_ws_base_url` 和 `otel`；请将提供商、通知和遥测
键放在用户级配置中。配置[配置档文件](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles)与
`config.toml` 同处一个目录，命名为 `$CODEX_HOME/profile-name.config.toml`；使用
`--profile profile-name` 选择其中一个。

对于沙箱和审批键（`approval_policy`、`sandbox_mode` 和 `sandbox_workspace_write.*`），请结合本参考与[沙箱和审批](https://learn.chatgpt.com/docs/agent-approvals-security#sandbox-and-approvals)、[可写根目录中的受保护路径](https://learn.chatgpt.com/docs/agent-approvals-security#protected-paths-in-writable-roots)以及[网络访问](https://learn.chatgpt.com/docs/agent-approvals-security#network-access)。关于 beta 权限配置档，见[权限](https://learn.chatgpt.com/docs/permissions)。

Codex 和 ChatGPT 不再支持 `approval_policy = "untrusted"`。
移除该设置或选择受支持的策略。用户级 `~/.codex/config.toml` 中带有
`trust_level = "untrusted"` 的项目条目仍然受支持。示例和审批权衡见
[从已停用的 `untrusted` 审批策略迁移](https://learn.chatgpt.com/docs/agent-approvals-security#migrate-from-the-retired-untrusted-approval-policy)。

将 `model` 设为你已登录账户或工作区可用的模型。在使用示例值之前，见
[按套餐划分的模型可用性](https://learn.chatgpt.com/docs/pricing#feature-availability)。

<ConfigTable
  options={[
    {
      key: "model",
      type: "string",
      description: "要使用的模型（例如 `gpt-6.2-sol`）。",
    },
    {
      key: "review_model",
      type: "string",
      description:
        "`/review` 使用的可选模型覆盖（默认使用当前会话模型）。",
    },
    {
      key: "model_provider",
      type: "string",
      description: "来自 `model_providers` 的提供商 id（默认：`openai`）。",
    },
    {
      key: "openai_base_url",
      type: "string",
      description:
        "内置 `openai` 模型提供商的基础 URL 覆盖。",
    },
    {
      key: "model_context_window",
      type: "number",
      description: "活动模型可用的上下文窗口 token 数。",
    },
    {
      key: "model_auto_compact_token_limit",
      type: "number",
      description:
        "触发自动历史压缩的 token 阈值（未设置时使用模型默认值）。",
    },
    {
      key: "model_auto_compact_token_limit_scope",
      type: "total | body_after_prefix",
      description:
        "控制自动压缩阈值是计入完整的活动上下文（`total`，默认值），还是仅计入沿用压缩窗口前缀之后的增长部分（`body_after_prefix`）。",
    },
    {
      key: "model_post_turn_compact_threshold_percent",
      type: "integer (0–100)",
      description:
        "当活动上下文达到可用上下文窗口的这一百分比时，在最终响应后压缩历史。省略或设为 `0` 可禁用轮次结束压缩。常规自动压缩限制仍然适用。",
    },
    {
      key: "model_catalog_json",
      type: "string (path)",
      description:
        "启动时加载的 JSON 模型目录的可选路径。所选 `$CODEX_HOME/profile-name.config.toml` 配置档文件可以按配置档覆盖此设置。",
    },
    {
      key: "oss_provider",
      type: "lmstudio | ollama",
      description:
        "使用 `--oss` 运行时使用的默认本地提供商（未设置时默认弹出提示）。",
    },
    {
      key: "approval_policy",
      type: "on-request | never | { granular = { sandbox_approval = bool, rules = bool, mcp_elicitations = bool, request_permissions = bool, skill_approval = bool } }",
      description:
        "控制 Codex 在执行命令前何时暂停以请求审批。你也可以使用 `approval_policy = { granular = { ... } }` 允许或自动拒绝特定的提示类别，同时让其他提示保持交互。`untrusted` 不受支持，`on-failure` 已弃用；交互式运行使用 `on-request`，非交互式运行使用 `never`。",
    },
    {
      key: "approval_policy.granular.sandbox_approval",
      type: "boolean",
      description:
        "当为 `true` 时，允许沙箱升级审批提示显示。",
    },
    {
      key: "approval_policy.granular.rules",
      type: "boolean",
      description:
        "当为 `true` 时，允许由 execpolicy `prompt` 规则触发的审批显示。",
    },
    {
      key: "approval_policy.granular.mcp_elicitations",
      type: "boolean",
      description:
        "当为 `true` 时，允许 MCP 征询（elicitation）提示显示，而不是将其自动拒绝。",
    },
    {
      key: "approval_policy.granular.request_permissions",
      type: "boolean",
      description:
        "当为 `true` 时，允许来自 `request_permissions` 工具的提示显示。",
    },
    {
      key: "approval_policy.granular.skill_approval",
      type: "boolean",
      description:
        "当为 `true` 时，允许技能脚本审批提示显示。",
    },
    {
      key: "approvals_reviewer",
      type: "user | auto_review",
      description:
        "在 `on-request` 或细粒度（granular）审批策略下，由谁评审符合条件的审批提示。默认为 `user`；`auto_review` 使用评审子智能体（reviewer subagent）。此设置不会改变沙箱机制，也不会改变沙箱内已允许的评审操作。",
    },
    {
      key: "auto_review.policy",
      type: "string",
      description:
        "替换默认自动评审（Auto-review）策略的 Markdown 文本。托管的 `guardian_policy_config` 优先。空白值会被忽略。",
    },
    {
      key: "allow_login_shell",
      type: "boolean",
      description:
        "允许基于 shell 的工具使用登录 shell 语义。默认为 `true`；当为 `false` 时，`login = true` 请求会被拒绝，省略 `login` 时默认为非登录 shell。",
    },
    {
      key: "allow_symlinked_codex_home",
      type: "boolean",
      description:
        "在 macOS 上，允许位于 `$CODEX_HOME` 或其下的可写沙箱根目录遵循符号链接。Codex 在启动时仅从执行主机的 `$CODEX_HOME/config.toml` 读取此设置。启用它会信任该目录之外的目标，以及在不同命令之间发生变化的目标。它不会授予额外的可写根目录。默认为 `false`。",
    },
    {
      key: "sandbox_mode",
      type: "read-only | workspace-write | danger-full-access",
      description:
        "命令执行期间用于文件系统和网络访问的沙箱策略。",
    },
    {
      key: "sandbox_workspace_write.writable_roots",
      type: "array<string>",
      description:
        "当 `sandbox_mode = \"workspace-write\"` 时的额外可写根目录。",
    },
    {
      key: "sandbox_workspace_write.network_access",
      type: "boolean",
      description:
        "允许在工作区写入（workspace-write）沙箱内进行出站网络访问。",
    },
    {
      key: "sandbox_workspace_write.exclude_tmpdir_env_var",
      type: "boolean",
      description:
        "在工作区写入模式下，从可写根目录中排除 `$TMPDIR`。",
    },
    {
      key: "sandbox_workspace_write.exclude_slash_tmp",
      type: "boolean",
      description:
        "在工作区写入模式下，从可写根目录中排除 `/tmp`。",
    },
    {
      key: "windows.sandbox",
      type: "mxc | elevated | unelevated",
      description:
        "原生 Windows 沙箱实现。当 MXC 不可用或被托管要求禁止时，显式选择 `mxc` 会失败。将 `features.prefer_mxc` 与旧版选择搭配使用，可在回退的同时自动选择 MXC。",
    },
    {
      key: "browser_use.allow_history_access",
      type: "boolean",
      description:
        "设为 `false` 以限制浏览器历史记录访问。托管要求可以强制执行此限制。",
    },
    {
      key: "browser_use.default_origin_policy",
      type: "table",
      description:
        "后备浏览器来源（origin）限制。支持 `access`、`uploads`、`downloads` 和 `full_cdp_access`，每项设置为 `allow` 或 `deny`。",
    },
    {
      key: "browser_use.origins.<origin>",
      type: "table",
      description:
        "按来源划分的浏览器限制，字段与 `browser_use.default_origin_policy` 相同。包含 HTTP 或 HTTPS 方案和可选端口；省略路径、查询和片段。本地值无法放宽托管拒绝规则。",
    },
    {
      key: "computer_use.default_app_access",
      type: "allow | deny",
      description:
        "Computer Use 的后备原生应用访问策略。特定应用的条目可以提供策略；本地配置无法放宽托管限制。",
    },
    {
      key: "computer_use.macos.bundle_ids",
      type: "map<string, allow | deny>",
      description: "以 bundle 标识符为键的原生 macOS 应用访问权限。",
    },
    {
      key: "computer_use.windows.aumids",
      type: "map<string, allow | deny>",
      description:
        "以应用程序用户模型 ID（Application User Model ID，AUMID）为键的打包 Windows 应用访问权限。",
    },
    {
      key: "computer_use.windows.exes",
      type: "array<table>",
      description:
        "Windows 可执行文件访问规则。每条规则要求提供 `publisher_name`、`product_name` 和 `access`（`allow` 或 `deny`）；`binary_name` 为可选。",
    },
    {
      key: "computer_use.windows.always_allowed_app_ids",
      type: "array<string>",
      description:
        "Computer Use 无需提示即可打开的 Windows 应用标识符。不在列表中的应用需要审批；可从 ChatGPT 桌面应用的 Computer Use 设置中移除已保存的条目。",
    },
    {
      key: "notify",
      type: "array<string>",
      description:
        "接收通知时调用的命令；它从 Codex 接收 JSON 负载。",
    },
    {
      key: "check_for_update_on_startup",
      type: "boolean",
      description:
        "启动时检查 Codex 更新（仅当更新由中央管理时才设为 false）。",
    },
    {
      key: "feedback.enabled",
      type: "boolean",
      description:
        "允许通过 `/feedback` 在各本地客户端提交反馈（默认：true）。",
    },
    {
      key: "analytics.enabled",
      type: "boolean",
      description:
        "为此机器或配置档启用或禁用分析。将此设置为 `false` 会禁用内置的 Statsig 指标导出器。显式的 OTLP 指标导出器仍保持启用。未设置时，应用客户端默认值。",
    },
    {
      key: "instructions",
      type: "string",
      description:
        "保留供将来使用；优先使用 `model_instructions_file` 或 `AGENTS.md`。",
    },
    {
      key: "developer_instructions",
      type: "string",
      description:
        "注入会话的额外开发者指令（可选）。",
    },
    {
      key: "log_dir",
      type: "string (path)",
      description:
        "Codex 写入日志文件的目录；默认为 `$CODEX_HOME/log`。显式设置此项还会在该目录中启用可选的纯文本 TUI 日志 `codex-tui.log`。",
    },
    {
      key: "sqlite_home",
      type: "string (path)",
      description:
        "Codex 存储 SQLite 支持的状态数据库的目录，该数据库供 agent 任务和其他可恢复运行时状态使用。",
    },
    {
      key: "compact_prompt",
      type: "string",
      description: "历史压缩提示的内联覆盖。",
    },
    {
      key: "model_instructions_file",
      type: "string (path)",
      description:
        "替代内置指令，而非使用 `AGENTS.md`。",
    },
    {
      key: "personality",
      type: "none | friendly | pragmatic",
      description:
        "已弃用的兼容性设置。`friendly` 和 `pragmatic` 不再选择风格。`none` 会从模型指令中省略内置的 Personality 部分；显式指令覆盖保持不变。",
    },
    {
      key: "service_tier",
      type: "string",
      description:
        "新轮次的首选服务层级（service tier）。使用 `fast` 或活动模型公布的其他层级；`fast` 映射到请求值 `priority`。",
    },
    {
      key: "experimental_compact_prompt_file",
      type: "string (path)",
      description:
        "从文件加载压缩提示覆盖（实验性）。",
    },
    {
      key: "skills.bundled.enabled",
      type: "boolean",
      description:
        "加载 Codex 随附的系统技能。默认为 `true`。在受信任的项目配置中设为 `false`，可为该项目禁用随附技能。",
    },
    {
      key: "skills.include_instructions",
      type: "boolean",
      description:
        "在模型上下文中包含自动技能指令。默认为 `true`。",
    },
    {
      key: "skills.max_context_tokens",
      type: "integer (positive)",
      description:
        "可用技能目录的 token 预算。默认为模型上下文窗口的 2%。显式值上限为 `10000` 个 token。",
    },
    {
      key: "skills.config",
      type: "array<object>",
      description:
        "按名称或路径启用或禁用技能。如果多条规则匹配同一技能，最后一条生效。",
    },
    {
      key: "skills.config.<index>.path",
      type: "string (path)",
      description: "一个 `SKILL.md` 文件的绝对路径。",
    },
    {
      key: "skills.config.<index>.name",
      type: "string",
      description:
        "匹配所有具有该确切名称的技能。每个条目指定 `name` 或 `path` 之一。",
    },
    {
      key: "skills.config.<index>.enabled",
      type: "boolean",
      description: "启用或禁用所引用的技能。",
    },
    {
      key: "apps.<id>.enabled",
      type: "boolean",
      description:
        "按 id 启用或禁用特定应用/连接器（默认：true）。",
    },
    {
      key: "apps._default.enabled",
      type: "boolean",
      description:
        "所有应用的默认启用状态，除非按应用覆盖。",
    },
    {
      key: "apps._default.destructive_enabled",
      type: "boolean",
      description:
        "带有 `destructive_hint = true` 的应用工具的默认允许/拒绝设置。",
    },
    {
      key: "apps._default.open_world_enabled",
      type: "boolean",
      description:
        "带有 `open_world_hint = true` 的应用工具的默认允许/拒绝设置。",
    },
    {
      key: "apps._default.approvals_reviewer",
      type: "user | auto_review",
      description:
        "应用工具审批提示的默认评审者，除非按应用覆盖。省略时，应用继承顶层 `approvals_reviewer` 值。",
    },
    {
      key: "apps._default.default_tools_approval_mode",
      type: "auto | prompt | writes | approve",
      description:
        "没有按应用或按工具覆盖时，应用工具的默认审批行为。",
    },
    {
      key: "apps.<id>.destructive_enabled",
      type: "boolean",
      description:
        "允许或阻止此应用中声明 `destructive_hint = true` 的工具。",
    },
    {
      key: "apps.<id>.open_world_enabled",
      type: "boolean",
      description:
        "允许或阻止此应用中声明 `open_world_hint = true` 的工具。",
    },
    {
      key: "apps.<id>.default_tools_enabled",
      type: "boolean",
      description:
        "此应用中工具的默认启用状态，除非存在按工具的覆盖。",
    },
    {
      key: "apps.<id>.approvals_reviewer",
      type: "user | auto_review",
      description:
        "此应用工具审批提示的评审者。覆盖 `apps._default.approvals_reviewer`。",
    },
    {
      key: "apps.<id>.default_tools_approval_mode",
      type: "auto | prompt | writes | approve",
      description:
        "此应用中工具的默认审批行为，除非存在按工具的覆盖。",
    },
    {
      key: "apps.<id>.omit_tools_from",
      type: "array<string>",
      description:
        "将此应用的工具从 `direct`、`deferred` 或 `code_mode` 界面中省略。应用和 MCP 服务器的省略规则会共同生效。",
    },
    {
      key: "apps.<id>.tools.<tool>.enabled",
      type: "boolean",
      description:
        "按工具覆盖应用工具的启用状态（例如 `repos/list`）。",
    },
    {
      key: "apps.<id>.tools.<tool>.approval_mode",
      type: "auto | prompt | writes | approve",
      description: "单个应用工具的按工具审批行为覆盖。",
    },
    {
      key: "apps.<id>.tools.<tool>.approvals_reviewer",
      type: "user | auto_review",
      description:
        "选择由谁评审此工具的审批提示。覆盖应用的评审者，但仍受托管要求约束。",
    },
    {
      key: "tool_suggest.discoverables",
      type: "array<table>",
      description:
        "允许为其他可发现的连接器或插件提供工具建议。每个条目使用 `type = \"connector\"` 或 `\"plugin\"` 以及一个 `id`。",
    },
    {
      key: "tool_suggest.disabled_tools",
      type: "array<table>",
      description:
        "禁用针对特定可发现连接器或插件的建议。每个条目使用 `type = \"connector\"` 或 `\"plugin\"` 以及一个 `id`。",
    },
    {
      key: "features.apps",
      type: "boolean",
      description:
        "启用应用（连接器）集成（稳定；默认开启）。应用和连接器流量不受沙箱命令网络代理及其域名允许列表控制。",
    },
    {
      key: "features.hooks",
      type: "boolean",
      description:
        "启用从 `hooks.json` 或内联 `[hooks]` 配置加载的生命周期钩子（lifecycle hooks）。`features.codex_hooks` 是已弃用的别名。",
    },
    {
      key: "features.code_mode.enabled",
      type: "boolean",
      description:
        "启用 code mode 功能配置。此功能仍在开发中，默认关闭。",
    },
    {
      key: "features.code_mode.excluded_tool_namespaces",
      type: "array<string>",
      description:
        "code mode 从嵌套 code-mode 工具指引和执行器暴露中排除的工具命名空间。",
    },
    {
      key: "features.code_mode.direct_only_tool_namespaces",
      type: "array<string>",
      description:
        "code mode 只能通过直接工具调用使用的工具命名空间。",
    },
    {
      key: "features.context_management.experimental_mode",
      type: "boolean",
      description:
        "实验性上下文管理设置。此功能当前不可用。",
    },
    {
      key: "features.rollout_budget.enabled",
      type: "boolean",
      description:
        "启用 rollout 预算跟踪。此功能仍在开发中，默认关闭。启用时，请同时设置 `limit_tokens` 和 `reminder_at_remaining_tokens`。",
    },
    {
      key: "features.rollout_budget.limit_tokens",
      type: "integer",
      description:
        "rollout 预算跟踪的正 token 限制。启用 rollout 预算时必填。",
    },
    {
      key: "features.rollout_budget.reminder_at_remaining_tokens",
      type: "array<integer>",
      description:
        "当剩余加权 token 预算越过每个阈值时发送提醒。启用 rollout 预算跟踪时提供此列表。每个值必须为正数且小于 `limit_tokens`。",
    },
    {
      key: "features.rollout_budget.sampling_token_weight",
      type: "number",
      description:
        "rollout 预算核算中采样 token 的有限非负乘数。默认为 `1.0`。",
    },
    {
      key: "features.rollout_budget.prefill_token_weight",
      type: "number",
      description:
        "rollout 预算核算中预填充 token 的有限非负乘数。默认为 `1.0`。",
    },
    {
      key: "hooks",
      type: "table",
      description:
        "在 `config.toml` 中内联配置的生命周期钩子。使用与 `hooks.json` 相同的事件模式；示例和受支持事件见 Hooks 指南。",
    },
    {
      key: "hooks.<Event>",
      type: "array<table>",
      description:
        "钩子事件的匹配器组，例如 `PreModelRequest`、`PostModelRequest`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreCompact`、`PostCompact`、`SessionStart`、`SessionEnd`、`SubagentStart`、`SubagentStop`、`UserPromptSubmit`、`Stop` 或 `Interrupt`。",
    },
    {
      key: "hooks.<Event>[].hooks",
      type: "array<table>",
      description:
        "匹配器组的钩子处理程序。支持命令钩子和 MCP 工具钩子，而提示和 agent 钩子处理程序会被解析但跳过。",
    },
    {
      key: "hooks.<Event>[].hooks[].async",
      type: "boolean",
      description:
        "在后台运行命令钩子，不延迟触发操作。默认为 `false`；`SessionEnd` 始终同步运行。见[在后台运行钩子](https://learn.chatgpt.com/docs/hooks#run-hooks-in-the-background)。",
    },
    {
      key: "hooks.<Event>[].hooks[].additionalContextLimit",
      type: "integer",
      description:
        "当超大的 `additionalContext` 保存到磁盘并向模型显示较短预览时使用的近似每处理程序 token 阈值。默认为 `2500`；`0` 会将完整上下文直接传给模型。见[大型钩子输出](https://learn.chatgpt.com/docs/hooks#large-hook-output)。",
    },
    {
      key: "hooks.<Event>[].hooks[].commandWindows",
      type: "string",
      description:
        "仅适用于 Windows 的命令钩子覆盖。也接受 TOML 别名 `command_windows`。",
    },
    {
      key: "features.memories",
      type: "boolean",
      description:
        "启用[记忆（Memories）](https://learn.chatgpt.com/docs/customization/memories)（默认关闭）。",
    },
    {
      key: "mcp_optional_startup_grace_ms",
      type: "integer (milliseconds)",
      description:
        "构建初始工具目录时为可选 MCP 服务器提供的共享等待时间。默认为 `1000`。设为 `0` 可改为等待每个服务器的 `startup_timeout_sec`。",
    },
    {
      key: "mcp_servers.<id>.command",
      type: "string",
      description: "MCP stdio 服务器的启动命令。",
    },
    {
      key: "mcp_servers.<id>.args",
      type: "array<string>",
      description: "传递给 MCP stdio 服务器命令的参数。",
    },
    {
      key: "mcp_servers.<id>.env",
      type: "map<string,string>",
      description: "转发给 MCP stdio 服务器的环境变量。",
    },
    {
      key: "mcp_servers.<id>.env_vars",
      type: 'array<string | { name = string, source = "local" | "remote" }>',
      description:
        '为 MCP stdio 服务器额外列入白名单的环境变量。字符串条目默认为 `source = "local"`；`source = "remote"` 仅用于由执行器支持的远程 stdio。',
    },
    {
      key: "mcp_servers.<id>.cwd",
      type: "string",
      description: "MCP stdio 服务器进程的工作目录。",
    },
    {
      key: "mcp_servers.<id>.url",
      type: "string",
      description: "MCP 可流式传输 HTTP 服务器的端点。",
    },
    {
      key: "mcp_servers.<id>.auth",
      type: "oauth | chatgpt",
      description:
        "在已配置的 bearer token 和授权标头之后，MCP HTTP 服务器的认证后备方式。`oauth`（默认）在可用时使用存储的 MCP OAuth 凭据。`chatgpt` 对受信任的第一方 ChatGPT 来源使用当前 ChatGPT 会话，然后回退到存储的 OAuth。如果没有凭据来源可用，两种模式都可以在未经认证的情况下连接。",
    },
    {
      key: "mcp_servers.<id>.oauth.client_id",
      type: "string",
      description:
        "用于与该 MCP 服务器进行授权和 token 交换的预注册 OAuth 客户端 ID。",
    },
    {
      key: "mcp_servers.<id>.oauth.client_secret",
      type: "string",
      description:
        "用于与预注册客户端进行 token 交换的 OAuth 客户端密钥。需要非空的 `oauth.client_id`；密钥也必须非空。存储在配置中。",
    },
    {
      key: "mcp_servers.<id>.oauth.callback_url",
      type: "string",
      description:
        "特定于服务器的 OAuth 回调。当支持签发者识别或 URL 已以服务器特定回调 ID 结尾时，预注册客户端会复用它。否则，Codex 会使用全局或默认回调并在其后附加该 ID。没有预注册 ID 的客户端在客户端注册期间使用此回调。",
    },
    {
      key: "mcp_servers.<id>.oauth.callback_port",
      type: "integer",
      description:
        "此 MCP 服务器固定的 OAuth 回调监听端口。覆盖 `mcp_oauth_callback_port`。对于带有显式 URL 端口的直接回环回调，请配置相同的监听端口。",
    },
    {
      key: "mcp_servers.<id>.bearer_token_env_var",
      type: "string",
      description:
        "为 MCP HTTP 服务器提供 bearer token 的环境变量。",
    },
    {
      key: "mcp_servers.<id>.http_headers",
      type: "map<string,string>",
      description: "每个 MCP HTTP 请求中包含的静态 HTTP 标头。",
    },
    {
      key: "mcp_servers.<id>.http_headers_helper",
      type: "string (command)",
      description:
        "打印 HTTP 标头名称和值组成的 JSON 对象的本地命令。仅支持本地连接的 HTTP MCP 服务器。显式 bearer token 和 OAuth 凭据优先于辅助程序提供的 Authorization 标头。",
    },
    {
      key: "mcp_servers.<id>.env_http_headers",
      type: "map<string,string>",
      description:
        "为 MCP HTTP 服务器从环境变量填充的 HTTP 标头。",
    },
    {
      key: "mcp_servers.<id>.enabled",
      type: "boolean",
      description: "禁用 MCP 服务器而不移除其配置。",
    },
    {
      key: "mcp_servers.<id>.required",
      type: "boolean",
      description:
        '要求此已启用的服务器在启动时准备就绪。使用 `startup_readiness = "catalog"` 时，有效的缓存目录可以满足该要求。',
    },
    {
      key: "mcp_servers.<id>.startup_readiness",
      type: "connection | catalog",
      description:
        "使用实时连接确定启动就绪状态（`connection`，默认值），或接受有效的缓存工具目录（`catalog`）。工具调用仍需要实时连接。",
    },
    {
      key: "mcp_servers.<id>.startup_timeout_sec",
      type: "number",
      description:
        "覆盖 MCP 服务器的默认 10 秒启动超时。",
    },
    {
      key: "mcp_servers.<id>.startup_timeout_ms",
      type: "number",
      description: "以毫秒为单位的 `startup_timeout_sec` 别名。",
    },
    {
      key: "mcp_servers.<id>.tool_timeout_sec",
      type: "number",
      description:
        "覆盖 MCP 服务器默认的每工具 60 秒超时。",
    },
    {
      key: "mcp_servers.<id>.enabled_tools",
      type: "array<string>",
      description: "MCP 服务器公开的工具名称的允许列表。",
    },
    {
      key: "mcp_servers.<id>.disabled_tools",
      type: "array<string>",
      description:
        "在 MCP 服务器的 `enabled_tools` 之后应用的拒绝列表。",
    },
    {
      key: "mcp_servers.<id>.supports_parallel_tool_calls",
      type: "boolean",
      description:
        "将此服务器上的每个工具标记为可安全并行运行。仅当服务器能够处理对其所有工具的并发调用时才启用。默认为 `false`。",
    },
    {
      key: "mcp_servers.<id>.tool_input_schema_max_bytes",
      type: "integer (positive)",
      description:
        "当每个普通 MCP 工具的输入模式超过如此多的 UTF-8 字节时对其进行压缩。默认值为 5,000 字节。Code Mode 在呈现工具输入类型时也会使用显式值。",
    },
    {
      key: "mcp_servers.<id>.omit_tools_from",
      type: "array<string>",
      description:
        "将此服务器的工具从选定的面向模型界面中省略。选择 `direct`（初始工具）、`deferred`（工具搜索）或 `code_mode`（Code Mode 脚本）。使用 `disabled_tools` 阻止工具。空列表会清除继承的省略规则。",
    },
    {
      key: "mcp_servers.<id>.default_tools_approval_mode",
      type: "auto | prompt | writes | approve",
      description:
        "此服务器上 MCP 工具的默认审批行为，除非存在按工具的覆盖。",
    },
    {
      key: "mcp_servers.<id>.tools.<tool>.approval_mode",
      type: "auto | prompt | writes | approve",
      description:
        "此服务器上某个 MCP 工具的按工具审批行为覆盖。",
    },
    {
      key: "mcp_servers.<id>.tools.<tool>.output_token_limit",
      type: "integer (positive)",
      description:
        "单个 MCP 工具输出的 token 预算，不包含标准 20% 序列化余量。覆盖该工具的模型默认输出截断预算。",
    },
    {
      key: "mcp_servers.<id>.scopes",
      type: "array<string>",
      description:
        "登录时请求的 OAuth 作用域。如果省略，Codex 使用初始认证质询（authentication challenge）的作用域，回退到受保护资源的元数据。",
    },
    {
      key: "mcp_servers.<id>.oauth_resource",
      type: "string",
      description:
        "在 MCP 登录期间包含的可选 RFC 8707 OAuth 资源参数。",
    },
    {
      key: "mcp_servers.<id>.environment_id",
      type: "string",
      description:
        "MCP 服务器的执行环境。默认为 `local`。使用已配置执行器的 ID 在该处运行 stdio 服务器或连接可流式传输 HTTP 服务器。",
    },
    {
      key: "agents",
      type: "table",
      description:
        "多 agent 设置和自定义角色声明。标量设置名称是保留的，不能用作自定义角色名称。",
    },
    {
      key: "agents.enabled",
      type: "boolean",
      description: "启用或禁用多 agent 工具（默认：true）。",
    },
    {
      key: "agents.max_concurrent_threads_per_session",
      type: "number",
      description:
        "可以同时打开的分支 agent 线程的最大数量，不包括主线程。未设置时，Codex 会选择默认值。",
    },
    {
      key: "agents.max_threads",
      type: "number",
      description:
        "`agents.max_concurrent_threads_per_session` 的旧版别名。",
    },
    {
      key: "agents.default_subagent_model",
      type: "string",
      description:
        "分支 agent 的默认模型。显式的分支模型优先。",
    },
    {
      key: "agents.default_subagent_reasoning_effort",
      type: "string",
      description:
        "分支 agent 的默认推理强度（reasoning effort）。显式的分支强度优先。",
    },
    {
      key: "agents.interrupt_message",
      type: "boolean",
      description:
        "当 agent 轮次被中断时，记录一条模型可见的消息（默认：true）。",
    },
    {
      key: "agents.<name>.description",
      type: "string",
      description:
        "Codex 在选择并分支该 agent 类型时显示的角色指引。",
    },
    {
      key: "agents.<name>.config_file",
      type: "string (path)",
      description:
        "该角色的 TOML 配置层路径；相对路径从声明该角色的配置文件所在位置解析。",
    },
    {
      key: "memories.version",
      type: "v1 | v2",
      description:
        "选择本地记忆存储。启用记忆时，对于全新的 home，Codex 默认为 `v2`；如果 `$CODEX_HOME/memories/` 存在，则默认为 `v1`。显式设置 `dual_write = false` 会使默认值保持为 `v1`。",
    },
    {
      key: "memories.dual_write",
      type: "boolean",
      description:
        "选择 `v1` 时，设为 `true` 可同时生成两个存储，同时继续读取 `v1`。选择 `v2` 时，Codex 仅写入 `v2`。",
    },
    {
      key: "memories.generate_memories",
      type: "boolean",
      description:
        "当为 `false` 时，新创建的线程不会作为记忆生成的输入存储。默认为 `true`。",
    },
    {
      key: "memories.use_memories",
      type: "boolean",
      description:
        "当为 `false` 时，Codex 会跳过将现有记忆注入未来会话。默认为 `true`。",
    },
    {
      key: "memories.disable_on_external_context",
      type: "boolean",
      description:
        "当为 `true` 时，使用外部上下文（例如 MCP 工具调用、Web 搜索或工具搜索）的线程不会参与记忆生成。默认为 `false`。旧版别名：`memories.no_memories_if_mcp_or_web_search`。",
    },
    {
      key: "memories.max_raw_memories_for_consolidation",
      type: "number",
      description:
        "为全局整合保留的最近原始记忆的最大数量。默认为 `256`，上限为 `4096`。",
    },
    {
      key: "memories.max_unused_days",
      type: "number",
      description:
        "记忆自上次使用以来在失去整合资格之前允许的最多天数。默认为 `30`，限制在 `0`-`365` 范围内。",
    },
    {
      key: "memories.max_rollout_age_days",
      type: "number",
      description:
        "考虑用于记忆生成的线程的最大存在天数。默认为 `30`，限制在 `0`-`90` 范围内。",
    },
    {
      key: "memories.max_rollouts_per_startup",
      type: "number",
      description:
        "每次启动过程处理的 rollout 候选的最大数量。默认为 `16`，上限为 `128`。",
    },
    {
      key: "memories.min_rollout_idle_hours",
      type: "number",
      description:
        "线程被考虑用于记忆生成之前的最短空闲时间。默认为 `6`，限制在 `1`-`48` 范围内。",
    },
    {
      key: "memories.min_rate_limit_remaining_percent",
      type: "number",
      description:
        "记忆生成开始前，Codex 速率限制窗口要求的最低剩余百分比。默认为 `25`，限制在 `0`-`100` 范围内。",
    },
    {
      key: "memories.extract_model",
      type: "string",
      description: "按线程进行记忆提取的可选模型覆盖。",
    },
    {
      key: "memories.consolidation_model",
      type: "string",
      description: "全局记忆整合的可选模型覆盖。",
    },
    {
      key: "memories.consolidation_service_tier",
      type: "string",
      description:
        "全局记忆整合的服务层级。默认为 `default`（Standard）。",
    },
    {
      key: "features.prefer_mxc",
      type: "boolean",
      description:
        "当原生能力和策略允许时，优先在本地 Windows 执行中使用 MXC；否则保留所配置的旧版沙箱和设置。在独立 CLI 中默认禁用；桌面应用可以通过 rollout 配置启用。命令失败不会触发回退。",
    },
    {
      key: "features.unified_exec",
      type: "boolean",
      description:
        "使用可恢复命令执行（稳定；在所有平台上启用）。用户的选择退出会被忽略。托管要求可以禁用可恢复进程和 `write_stdin`，同时仍保留一次性 `exec_command` 可用。",
    },
    {
      key: "features.view_image",
      type: "boolean",
      description:
        "启用用于打开本地图像的内置 `view_image` 工具。默认为 `true`。",
    },
    {
      key: "features.gateway_setup_wizard",
      type: "boolean",
      description:
        "当用户可以选择提供商时，在 CLI 登录期间提供自定义网关设置。默认为 `false`。见[连接到网关](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway#configure-the-provider)。",
    },
    {
      key: "features.shell_snapshot",
      type: "boolean",
      description:
        "对 shell 环境做快照以加快重复命令（稳定；默认开启）。",
    },
    {
      key: "features.multi_agent",
      type: "boolean",
      description:
        "启用多 agent 协作工具（`spawn_agent`、`send_input`、`resume_agent`、`wait_agent` 和 `close_agent`）（稳定；默认开启）。",
    },
    {
      key: "features.goals",
      type: "boolean",
      description:
        "启用持久化目标和自动续行（稳定；默认开启）。",
    },
    {
      key: "goals.max_goal_token_budget",
      type: "integer (positive)",
      description:
        "设置新目标的默认 token 预算，以及一个目标可以请求的最大预算。省略则目标没有配置的限制。",
    },
    {
      key: "features.remote_plugin",
      type: "boolean",
      description: "启用远程插件目录（稳定；默认开启）。",
    },
    {
      key: "features.personality",
      type: "boolean",
      description:
        "已移除的功能标志。为兼容性而接受，但会被忽略。",
    },
    {
      key: "features.network_proxy",
      type: "boolean | table",
      description:
        "为沙箱命令启动网络代理（实验性；默认关闭）。除非启用了由管理员管理的 `network_proxy` 要求来启动代理，否则必须启用此项才能强制执行权限配置档的域名规则。设置 `domains` 等功能级策略选项时使用表。不会过滤 Web 搜索、应用、MCP 或其他托管工具。",
    },
    {
      key: "features.network_proxy.enabled",
      type: "boolean",
      description:
        "在启用命令网络访问时启动沙箱命令网络代理。默认为 `false`；代理关闭时不会强制执行权限配置档的域名规则。",
    },
    {
      key: "features.network_proxy.domains",
      type: "map<string, allow | deny>",
      description:
        "沙箱网络（sandboxed networking）的域名策略。默认未设置，这意味着在你添加 `allow` 规则之前，不允许任何外部目标。支持确切主机、仅匹配子域的 `*.example.com`、匹配根域及子域的 `**.example.com`，以及全局 `*` 允许规则。建议使用限定范围的规则，因为 `*` 会广泛开放公共出站访问。为被阻止的目标添加 `deny` 规则；冲突时 `deny` 胜出。",
    },
    {
      key: "features.network_proxy.unix_sockets",
      type: "map<string, allow | deny>",
      description:
        "沙箱网络的 Unix 套接字策略。默认未设置；为允许的套接字添加 `allow` 条目。",
    },
    {
      key: "features.network_proxy.allow_local_binding",
      type: "boolean",
      description:
        "允许更广泛的本地/私有网络访问。默认为 `false`；确切的本地 IP 字面量或 `localhost` 允许规则仍可放行特定的本地目标。",
    },
    {
      key: "features.network_proxy.enable_socks5",
      type: "boolean",
      description: "公开 SOCKS5 支持。默认为 `true`。",
    },
    {
      key: "features.network_proxy.enable_socks5_udp",
      type: "boolean",
      description: "允许通过 SOCKS5 使用 UDP。默认为 `true`。",
    },
    {
      key: "features.network_proxy.allow_upstream_proxy",
      type: "boolean",
      description:
        "允许通过环境中的上游代理进行链式连接。默认为 `true`。",
    },
    {
      key: "features.network_proxy.dangerously_allow_non_loopback_proxy",
      type: "boolean",
      description:
        "允许非回环监听地址。默认为 `false`；启用后可能将代理监听器暴露到 localhost 之外。",
    },
    {
      key: "features.network_proxy.dangerously_allow_all_unix_sockets",
      type: "boolean",
      description:
        "允许任意的 Unix 套接字目标，而不是仅限允许列表访问。默认为 `false`；仅在严格受控的环境中使用。",
    },
    {
      key: "features.network_proxy.proxy_url",
      type: "string",
      description:
        '沙箱网络的 HTTP 监听器 URL。默认为 `"http://127.0.0.1:3128"`。',
    },
    {
      key: "features.network_proxy.socks_url",
      type: "string",
      description:
        'SOCKS5 监听器 URL。默认为 `"http://127.0.0.1:8081"`。',
    },
    {
      key: "features.web_search",
      type: "boolean",
      description:
        "已弃用的旧版开关；优先使用顶层的 `web_search` 设置。",
    },
    {
      key: "features.web_search_cached",
      type: "boolean",
      description:
        '已弃用的旧版开关。当 `web_search` 未设置时，true 会映射到 `web_search = "cached"`。',
    },
    {
      key: "features.web_search_request",
      type: "boolean",
      description:
        '已弃用的旧版开关。当 `web_search` 未设置时，true 会映射到 `web_search = "live"`。',
    },
    {
      key: "features.shell_tool",
      type: "boolean",
      description: "启用命令执行工具（稳定；默认开启）。",
    },
    {
      key: "features.enable_request_compression",
      type: "boolean",
      description:
        "在受支持时使用 zstd 压缩流式请求体（稳定；默认开启）。",
    },
    {
      key: "features.mcp_lazy_stdio_startup",
      type: "boolean",
      description:
        "当符合条件的 stdio MCP 服务器已有缓存的工具列表时，在首次工具调用时启动它们。默认为 `true`。设为 `false` 可在启动线程时启动它们。",
    },
    {
      key: "features.skill_mcp_dependency_install",
      type: "boolean",
      description:
        "允许提示并安装技能缺失的 MCP 依赖（稳定；默认开启）。",
    },
    {
      key: "features.fast_mode",
      type: "boolean",
      description:
        "启用活动模型公布的 Fast 模式控制（稳定；默认开启），独立于 `features.ultrafast_mode`。可用性仍取决于模型和账户。",
    },
    {
      key: "features.ultrafast_mode",
      type: "boolean",
      description:
        "启用 Ultrafast 模式控制（稳定；默认开启），独立于 `features.fast_mode`。可用性仍取决于模型和账户。",
    },
    {
      key: "features.prevent_idle_sleep",
      type: "boolean",
      description:
        "在轮次正在积极运行时防止机器休眠（实验性；默认关闭）。",
    },
    {
      key: "suppress_unstable_features_warning",
      type: "boolean",
      description:
        "抑制启用尚在开发中的功能标志时出现的警告。",
    },
    {
      key: "model_providers.<id>",
      type: "table",
      description:
        "自定义提供商定义。内置提供商 ID（`openai`、`ollama` 和 `lmstudio`）是保留的，不能被覆盖。",
    },
    {
      key: "model_providers.<id>.name",
      type: "string",
      description: "自定义模型提供方的显示名称。",
    },
    {
      key: "model_providers.<id>.base_url",
      type: "string",
      description: "模型提供方的 API 基础 URL。",
    },
    {
      key: "model_providers.<id>.model_catalog_url",
      type: "string",
      description:
        "Codex 原生模型目录的完整 URL。当该 URL 与 `base_url` 具有相同的协议、主机和端口时，Codex 可以使用现有网关 OAuth 凭据获取它。省略则保留该提供方默认的模型发现方式。",
    },
    {
      key: "model_providers.<id>.capabilities.external_web_access",
      type: "boolean",
      description:
        "该提供方的托管网页搜索能否访问实时网页。省略则保留提供方默认值；模型和轮次设置可能会进一步限制访问。",
    },
    {
      key: "model_providers.<id>.capabilities.remote_compaction",
      type: "unsupported | v2",
      description:
        "提供方的压缩协议。`unsupported` 使用本地压缩；`v2` 通过 Responses 发送压缩触发信号。省略则保留提供方默认值；模型和轮次设置可能会进一步限制支持。",
    },
    {
      key: "model_providers.<id>.env_key",
      type: "string",
      description: "提供提供方 API 密钥的环境变量。",
    },
    {
      key: "model_providers.<id>.env_key_instructions",
      type: "string",
      description: "针对提供方 API 密钥的可选设置指引。",
    },
    {
      key: "model_providers.<id>.experimental_bearer_token",
      type: "string",
      description:
        "直接为提供方指定 bearer token（不推荐；请使用 `env_key`）。",
    },
    {
      key: "model_providers.<id>.requires_openai_auth",
      type: "boolean",
      description:
        "该提供方使用 OpenAI 认证（默认为 false）。",
    },
    {
      key: "model_providers.<id>.gateway_oauth.device_authorization_url",
      type: "string",
      description:
        "可选的设备授权端点，用于通过 SSH 或从没有浏览器的终端登录网关。",
    },
    {
      key: "model_providers.<id>.gateway_oauth.credential_export",
      type: "table",
      description:
        "将命令用作网关凭据来源。将 `command` 设置为输出一个访问令牌的可执行文件。可选字段为 `args` 和 `timeout_ms`（默认 `30000`）。使用此表时，省略 OAuth 客户端 ID 和端点设置。",
    },
    {
      key: "model_providers.<id>.wire_api",
      type: "responses",
      description:
        "该提供方使用的协议。`responses` 是唯一支持的值，省略时默认使用该值。",
    },
    {
      key: "model_providers.<id>.query_params",
      type: "map<string,string>",
      description: "附加到提供方请求中的额外查询参数。",
    },
    {
      key: "model_providers.<id>.http_headers",
      type: "map<string,string>",
      description: "添加到提供方请求中的静态 HTTP 标头。",
    },
    {
      key: "model_providers.<id>.env_http_headers",
      type: "map<string,string>",
      description:
        "在环境变量存在时从中填充的 HTTP 标头。",
    },
    {
      key: "model_providers.<id>.request_max_retries",
      type: "number",
      description:
        "对提供方发起 HTTP 请求的重试次数（默认：4）。",
    },
    {
      key: "model_providers.<id>.stream_max_retries",
      type: "number",
      description: "SSE 流中断时的重试次数（默认：5）。",
    },
    {
      key: "model_providers.<id>.stream_idle_timeout_ms",
      type: "number",
      description:
        "SSE 流的空闲超时时间，单位为毫秒（默认：300000）。",
    },
    {
      key: "model_providers.<id>.supports_websockets",
      type: "boolean",
      description:
        "该提供方是否支持 Responses API WebSocket 传输。",
    },
    {
      key: "model_providers.<id>.supports_standalone_web_search",
      type: "boolean",
      description:
        "声明支持兼容的独立网页搜索端点（默认：false）。独立搜索仍在开发中且默认关闭；仅凭提供方兼容性不会启用它。",
    },
    {
      key: "model_providers.<id>.auth",
      type: "table",
      description:
        "自定义提供方的由命令提供支持的 bearer token 配置。不要与 `env_key`、`experimental_bearer_token` 或 `requires_openai_auth` 同时使用。",
    },
    {
      key: "model_providers.<id>.auth.command",
      type: "string",
      description:
        "当 Codex 需要 bearer token 时运行的命令。该命令必须将令牌打印到标准输出。",
    },
    {
      key: "model_providers.<id>.auth.args",
      type: "array<string>",
      description: "传递给令牌命令的参数。",
    },
    {
      key: "model_providers.<id>.auth.timeout_ms",
      type: "number",
      description:
        "令牌命令的最长运行时间，单位为毫秒（默认：5000）。",
    },
    {
      key: "model_providers.<id>.auth.refresh_interval_ms",
      type: "number",
      description:
        "Codex 主动刷新令牌的频率，单位为毫秒（默认：300000）。设置为 `0` 时仅在认证重试后刷新。",
    },
    {
      key: "model_providers.<id>.auth.cwd",
      type: "string (path)",
      description: "令牌命令的工作目录。",
    },
    {
      key: "model_providers.gcp.base_url",
      type: "string",
      description:
        "覆盖内置的 Google Cloud Vertex AI 端点。否则，Codex 会根据项目 ID 和位置构造该端点。",
    },
    {
      key: "model_providers.gcp.project_id",
      type: "string",
      description:
        "用于 Vertex AI 端点的 Google Cloud 项目 ID。优先于 `GOOGLE_CLOUD_PROJECT`。",
    },
    {
      key: "model_providers.gcp.location",
      type: "string",
      description:
        "用于 Vertex AI 端点的 Google Cloud 位置。优先于 `GOOGLE_CLOUD_LOCATION`。默认为 `global`。",
    },
    {
      key: "model_providers.gcp.credential_file",
      type: "string (absolute path)",
      description:
        "Google 应用默认凭据（Application Default Credentials，ADC）文件的路径。仅在该提供方的认证命令中覆盖 `GOOGLE_APPLICATION_CREDENTIALS`。",
    },
    {
      key: "model_providers.amazon-bedrock.aws.profile",
      type: "string",
      description:
        "内置 `amazon-bedrock` 提供方使用的 AWS 配置文件名称。",
    },
    {
      key: "model_providers.amazon-bedrock.aws.region",
      type: "string",
      description: "内置 `amazon-bedrock` 提供方使用的 AWS 区域。",
    },
    {
      key: "model_reasoning_effort",
      type: "string",
      description:
        "所选模型声明的推理强度，例如 `low`、`medium`、`high`、`xhigh`、`max` 或 `ultra`。可用级别取决于模型和客户端。",
    },
    {
      key: "plan_mode_reasoning_effort",
      type: "string",
      description:
        "使用所选模型支持的级别覆盖计划模式专用的推理强度。未设置时，计划模式使用其内置预设默认值。",
    },
    {
      key: "model_reasoning_summary",
      type: "auto | concise | detailed | none",
      description:
        "选择推理摘要的详细程度，或完全禁用摘要。",
    },
    {
      key: "model_verbosity",
      type: "low | medium | high",
      description:
        "可选的 GPT-5 Responses API 详细程度覆盖；未设置时使用所选模型/预设的默认值。",
    },
    {
      key: "shell_environment_policy.inherit",
      type: "all | core | none",
      description:
        "生成子进程时的基础环境继承。",
    },
    {
      key: "shell_environment_policy.ignore_default_excludes",
      type: "boolean",
      description:
        "在其他过滤器运行之前，保留名称包含 KEY、SECRET 或 TOKEN 的变量（默认：true）。设置为 false 以应用自动排除敏感名称的规则。",
    },
    {
      key: "shell_environment_policy.filters",
      type: "map<string, include | exclude>",
      description:
        "规范的不区分大小写的环境变量模式过滤器。include 条目创建允许列表，且无法恢复已排除的值。显式的 `set` 值在排除之后应用。不要在同一层中将 filters 与旧版 `exclude` 或 `include_only` 数组混用。",
    },
    {
      key: "shell_environment_policy.exclude",
      type: "array<string>",
      description:
        "旧版环境变量排除模式。新配置请使用 `shell_environment_policy.filters`；不要在同一层中混用两种形式。",
    },
    {
      key: "shell_environment_policy.include_only",
      type: "array<string>",
      description:
        "旧版环境变量模式允许列表。新配置请使用 `shell_environment_policy.filters`；不要在同一层中混用两种形式。",
    },
    {
      key: "shell_environment_policy.set",
      type: "map<string,string>",
      description:
        "在排除之后注入的显式环境值；include 过滤器仍可将其移除。",
    },
    {
      key: "shell_environment_policy.experimental_use_profile",
      type: "boolean",
      description: "生成子进程时使用用户 shell 配置文件。",
    },
    {
      key: "project_root_markers",
      type: "array<string>",
      description:
        "项目根目录标记文件名列表；在父目录中搜索项目根目录时使用。",
    },
    {
      key: "project_doc_max_bytes",
      type: "number",
      description:
        "构建项目指令时从 `AGENTS.md` 读取的最大字节数。",
    },
    {
      key: "project_doc_fallback_filenames",
      type: "array<string>",
      description: "`AGENTS.md` 缺失时要尝试的其他文件名。",
    },
    {
      key: "history.persistence",
      type: "save-all | none",
      description:
        "控制 Codex 是否将会话记录保存到 history.jsonl。",
    },
    {
      key: "tool_output_token_limit",
      type: "number",
      description:
        "在历史记录中存储单个工具/函数输出的令牌预算。",
    },
    {
      key: "thread_unload_delay_secs",
      type: "integer (nonnegative)",
      description:
        "应用服务器在卸载没有订阅者的非活动线程之前等待的秒数。设置为 `0` 时，一旦同时满足这两个条件就立即卸载。默认值为 `60` 秒。",
    },
    {
      key: "background_terminal_max_timeout",
      type: "number",
      description:
        "空 `write_stdin` 轮询（后台终端轮询）的最大轮询窗口，单位为毫秒。默认：`300000`（5 分钟）。取代较早的 `background_terminal_timeout` 键。",
    },
    {
      key: "history.max_bytes",
      type: "number",
      description:
        "如果设置，则通过丢弃最旧的条目来限制历史记录文件的大小（字节）。",
    },
    {
      key: "file_opener",
      type: "vscode | vscode-insiders | windsurf | cursor | none",
      description:
        "用于打开 Codex 输出中引用的 URI 方案（默认：`vscode`）。",
    },
    {
      key: "otel.environment",
      type: "string",
      description:
        "应用于发出的 OpenTelemetry 事件的环境标签（默认：`dev`）。",
    },
    {
      key: "otel.exporter",
      type: "none | otlp-http | otlp-grpc",
      description:
        "选择 OpenTelemetry 导出器并提供任意端点元数据。",
    },
    {
      key: "otel.trace_exporter",
      type: "none | otlp-http | otlp-grpc",
      description:
        "选择 OpenTelemetry 跟踪导出器并提供任意端点元数据。",
    },
    {
      key: "otel.metrics_exporter",
      type: "none | statsig | otlp-http | otlp-grpc",
      description:
        "选择 OpenTelemetry 指标导出器。默认值 `statsig` 遵循 `analytics.enabled`。显式 OTLP 导出器独立于该设置工作。设置为 `none` 可禁用指标导出。",
    },
    {
      key: "otel.headers_helper",
      type: "string",
      description:
        "以 JSON 返回 OTLP/HTTP 标头的命令。项目设置和受管导出器不能使用此用户设置。",
    },
    {
      key: "otel.headers_helper_refresh_interval_ms",
      type: "integer (positive)",
      description:
        "标头辅助程序刷新间隔，单位为毫秒。默认为 1740000（29 分钟）。",
    },
    {
      key: "otel.log_sse_deltas",
      type: "boolean",
      description:
        "记录名称以 `.delta` 结尾的成功服务器发送事件。默认为 `true`。设置为 `false` 可跳过这些日志条目。Codex 仍会记录错误、完成事件和指标。",
    },
    {
      key: "otel.log_user_prompt",
      type: "boolean",
      description:
        "选择启用将原始用户提示词随 OpenTelemetry 日志导出。",
    },
    {
      key: "otel.log_agent_responses",
      type: "boolean",
      description:
        "将主代理和派生子代理的最终响应文本导出到配置的 OTLP 日志导出器。默认为 `false`。响应文本可能包含敏感数据，且每个响应的上限为 64 KiB。",
    },
    {
      key: "otel.log_guardian_assessments",
      type: "boolean",
      description:
        "将已完成的自动批准评审导出到配置的 OTLP 日志导出器。默认为 `false`。评审理由可能包含敏感数据，且每条上限为 64 KiB。",
    },
    {
      key: "otel.span_attributes",
      type: "map<string,string>",
      description: "为每个导出的跟踪跨度添加字符串属性。",
    },
    {
      key: "otel.tracestate",
      type: "map<string,map<string,string>>",
      description:
        "传播跟踪上下文时设置 W3C tracestate 成员的字段。每个成员将字段名映射到字符串值。",
    },
    {
      key: "otel.tool_result.max_bytes",
      type: "integer (nonnegative)",
      description:
        "每个工具结果在截断提示之前包含在日志中的最大 UTF-8 字节数。默认为 `2048`。此设置仅影响写入日志的输出。",
    },
    {
      key: "otel.exporter.<id>.endpoint",
      type: "string",
      description: "OTEL 日志的导出器端点。",
    },
    {
      key: "otel.exporter.<id>.protocol",
      type: "binary | json",
      description: "OTLP/HTTP 导出器使用的协议。",
    },
    {
      key: "otel.exporter.<id>.headers",
      type: "map<string,string>",
      description: "随 OTEL 导出器请求包含的静态标头。",
    },
    {
      key: "otel.trace_exporter.<id>.endpoint",
      type: "string",
      description: "OTEL 日志的跟踪导出器端点。",
    },
    {
      key: "otel.trace_exporter.<id>.protocol",
      type: "binary | json",
      description: "OTLP/HTTP 跟踪导出器使用的协议。",
    },
    {
      key: "otel.trace_exporter.<id>.headers",
      type: "map<string,string>",
      description: "随 OTEL 跟踪导出器请求包含的静态标头。",
    },
    {
      key: "otel.exporter.<id>.tls.ca-certificate",
      type: "string",
      description: "OTEL 导出器 TLS 的 CA 证书路径。",
    },
    {
      key: "otel.exporter.<id>.tls.client-certificate",
      type: "string",
      description: "OTEL 导出器 TLS 的客户端证书路径。",
    },
    {
      key: "otel.exporter.<id>.tls.client-private-key",
      type: "string",
      description: "OTEL 导出器 TLS 的客户端私钥路径。",
    },
    {
      key: "otel.trace_exporter.<id>.tls.ca-certificate",
      type: "string",
      description: "OTEL 跟踪导出器 TLS 的 CA 证书路径。",
    },
    {
      key: "otel.trace_exporter.<id>.tls.client-certificate",
      type: "string",
      description: "OTEL 跟踪导出器 TLS 的客户端证书路径。",
    },
    {
      key: "otel.trace_exporter.<id>.tls.client-private-key",
      type: "string",
      description: "OTEL 跟踪导出器 TLS 的客户端私钥路径。",
    },
    {
      key: "desktop.custom_file_handlers.<id>",
      type: "table",
      description:
        "仅限用户级。为 ChatGPT 桌面应用定义一个额外的 **Open in** 目标。示例和处理程序 ID 约束参见[添加自定义文件处理器](https://learn.chatgpt.com/docs/config-file/config-advanced#add-custom-file-handlers)。",
    },
    {
      key: "desktop.custom_file_handlers.<id>.label",
      type: "string",
      description: "在 **Open in** 菜单中显示的名称。必填。",
    },
    {
      key: "desktop.custom_file_handlers.<id>.icon",
      type: "string",
      description:
        "处理程序图标的捆绑资源路径、Base64 编码的 `data:image/...` URL、文件 URI 或本地绝对路径。必填；不支持的来源使用默认的 VS Code 图标。",
    },
    {
      key: "desktop.custom_file_handlers.<id>.command",
      type: "string",
      description:
        "要检测并启动的可执行文件路径或命令名称。必填。",
    },
    {
      key: "desktop.custom_file_handlers.<id>.args",
      type: "array<string>",
      description:
        "插入到命令与文件输入之间的参数（默认：`[]`）。",
    },
    {
      key: "desktop.custom_file_handlers.<id>.input",
      type: "path | json_argument | json_stdin",
      description:
        "应用向处理程序发送文件输入的方式（默认：`path`）。",
    },
    {
      key: "desktop.custom_file_handlers.<id>.supports_ssh",
      type: "boolean",
      description:
        "对于 SSH 工作区中的文件提供此处理程序（默认：`false`）。",
    },
    {
      key: "tui",
      type: "table",
      description:
        "TUI 专用选项，例如启用内联桌面通知。",
    },
    {
      key: "tui.notifications",
      type: "boolean | array<string>",
      description:
        "启用 TUI 通知；可选择限制为特定事件类型。",
    },
    {
      key: "tui.notification_method",
      type: "auto | osc9 | bel",
      description:
        "终端通知的通知方式（默认：auto）。",
    },
    {
      key: "tui.notification_condition",
      type: "unfocused | always",
      description:
        "控制 TUI 通知是仅在终端未聚焦时触发，还是无论是否聚焦都会触发。默认为 `unfocused`。",
    },
    {
      key: "tui.animations",
      type: "boolean",
      description:
        "启用终端动画（欢迎屏幕、微光效果、旋转指示器）（默认：true）。",
    },
    {
      key: "tui.disable_paste_burst",
      type: "boolean",
      description:
        "禁用 TUI 中的突发粘贴检测（默认：false）。优先于旧版顶层 `disable_paste_burst` 设置。",
    },
    {
      key: "tui.alternate_screen",
      type: "auto | always | never",
      description:
        "控制 TUI 对备用屏幕的使用（默认：auto；auto 在 Zellij 中会跳过备用屏幕以保留回滚内容）。",
    },
    {
      key: "tui.collapse_turn_details",
      type: "boolean",
      description:
        "在全屏对话记录中汇总工具调用，并将已完成的活动折叠到每个提示词下方。答案保持可见。默认为 `false`。",
    },
    {
      key: "tui.max_conversation_width",
      type: "integer (20–65535)",
      description:
        "对话和提示词框的最大宽度，以终端列为单位。如果未设置，Codex 将使用终端全宽。启用原始回滚时，内联输出仍会按终端宽度换行。",
    },
    {
      key: "tui.resume_cwd",
      type: "current | session",
      description:
        "恢复或分叉会话时使用的工作目录。未设置时，如果你的当前目录与会话保存的目录不同，Codex 会要求你选择。",
    },
    {
      key: "tui.vim_mode_default",
      type: "boolean",
      description:
        "以 Vim 普通模式而非插入模式启动输入区（默认：false）。你仍可通过 `/vim` 按会话切换。",
    },
    {
      key: "tui.raw_output_mode",
      type: "boolean",
      description:
        "以原始回滚模式启动 TUI，以便在终端中复制友好的选择（默认：false）。你可以使用 `/raw` 或默认的 `alt-r` 按键绑定切换。",
    },
    {
      key: "tui.show_tooltips",
      type: "boolean",
      description:
        "在 TUI 欢迎屏幕中显示入门工具提示（默认：true）。",
    },
    {
      key: "tui.auto_recap",
      type: "boolean",
      description:
        "在终端未聚焦时生成自动对话回顾（默认：true）。设置为 `false` 可禁用自动回顾；`/recap` 仍可使用。",
    },
    {
      key: "tui.show_server_version_notice",
      type: "boolean",
      description:
        "显示有关已连接 app-server 版本差异的信息提示（默认：true）。不会隐藏兼容性错误或版本状态。",
    },
    {
      key: "tui.status_line",
      type: "array<string> | null",
      description:
        "TUI 底部状态栏项目标识符的有序列表。`null` 禁用状态栏。",
    },
    {
      key: "tui.terminal_title",
      type: "array<string> | null",
      description:
        '终端窗口/标签页标题项目标识符的有序列表。默认为 `["spinner", "project"]`；`null` 禁用标题更新。',
    },
    {
      key: "tui.theme",
      type: "string",
      description:
        "语法高亮主题覆盖（kebab-case 主题名称）。",
    },
    {
      key: "tui.keymap.<context>.<action>",
      type: "string | array<string>",
      description:
        "TUI 操作的键盘快捷键绑定。支持的上下文包括 `global`、`chat`、`composer`、`editor`、`vim_normal`、`vim_operator`、`vim_text_object`、`pager`、`list` 和 `approval`。部分输入区操作会回退到匹配的 `tui.keymap.global` 绑定；在支持的情况下，特定上下文的绑定优先。",
    },
    {
      key: "tui.keymap.<context>.<action> = []",
      type: "empty array",
      description:
        "在该键映射上下文中解除该操作的绑定。按键名称使用规范化字符串，例如 `ctrl-a`、`shift-enter`、`page-down` 或 `minus`。",
    },
    {
      key: "marketplaces.<name>.source_type",
      type: "git | local",
      description:
        "所配置插件市场的来源类型。市场可以在系统、云托管、用户或受信任项目的 config.toml 中定义。",
    },
    {
      key: "marketplaces.<name>.source",
      type: "string",
      description:
        "Git 仓库位置或本地市场根目录。本地来源请使用绝对路径；该目录包含 .agents/plugins/marketplace.json。",
    },
    {
      key: "marketplaces.<name>.ref",
      type: "string",
      description: "该市场可选的 Git 分支、标签或提交。",
    },
    {
      key: "marketplaces.<name>.sparse_paths",
      type: "array<string>",
      description:
        "Git 市场可选的稀疏检出路径。需包含市场目录及其引用的任何本地插件目录。",
    },
    {
      key: "plugins._default.enabled",
      type: "boolean",
      description:
        "设置已安装插件的默认激活状态。显式的 `plugins.<plugin>.enabled` 会覆盖其来源所启用插件的此默认值。省略该表则保留来源或账户的激活设置。",
    },
    {
      key: "plugins.<plugin>.enabled",
      type: "boolean",
      description:
        "使用 `plugin-name@marketplace-name` 键启用或禁用本地市场插件。从生效的合并配置中读取；受信任项目的设置可以覆盖用户、云托管和系统默认值。市场刷新即使插件处于禁用状态也可以安装或刷新已配置的插件。这不会覆盖工作区管理的启用状态。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.enabled",
      type: "boolean",
      description:
        "启用或禁用已安装插件捆绑的 MCP 服务器，而不更改插件清单。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.default_tools_approval_mode",
      type: "auto | prompt | writes | approve",
      description:
        "插件提供的 MCP 服务器上工具的默认批准行为。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.enabled_tools",
      type: "array<string>",
      description:
        "插件提供的 MCP 服务器所暴露工具的允许列表。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.disabled_tools",
      type: "array<string>",
      description:
        "应用于插件提供的 MCP 服务器的、在 `enabled_tools` 之后生效的拒绝列表。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.tools.<tool>.approval_mode",
      type: "auto | prompt | writes | approve",
      description:
        "对插件提供的 MCP 工具按工具覆盖批准行为。",
    },
    {
      key: "tui.presets.<digit>.input",
      type: "string",
      description:
        "将提示词或斜杠命令保存到 `/presets` 显示的十个槽位（`0`–`9`）之一。最多使用 8,000 UTF-8 字节的非空文本。不支持以 `!` 开头的 shell 命令。",
    },
    {
      key: "tui.presets.<digit>.label",
      type: "string",
      description:
        "预设在选择器和快捷键提示中使用的可选名称。",
    },
    {
      key: "tui.model_availability_nux.<model>",
      type: "integer",
      description: "按模型 slug 索引的内部启动工具提示状态。",
    },
    {
      key: "hide_agent_reasoning",
      type: "boolean",
      description:
        "在 TUI 和 `codex exec` 输出中均抑制推理事件。",
    },
    {
      key: "show_raw_agent_reasoning",
      type: "boolean",
      description:
        "当活动模型发出原始推理内容时显示该内容。",
    },
    {
      key: "disable_paste_burst",
      type: "boolean",
      description:
        "`tui.disable_paste_burst` 的旧版回退。建议优先使用 `[tui]` 下的设置。",
    },
    {
      key: "chatgpt_base_url",
      type: "string",
      description: "覆盖 ChatGPT 登录流程中使用的基础 URL。",
    },
    {
      key: "cli_auth_credentials_store",
      type: "file | keyring | auto | ephemeral",
      description: "控制 CLI 存储缓存凭据的位置。",
    },
    {
      key: "mcp_oauth_credentials_store",
      type: "auto | file | keyring",
      description: "MCP OAuth 凭据的首选存储方式。",
    },
    {
      key: "mcp_oauth_callback_port",
      type: "integer",
      description:
        "MCP OAuth 登录期间所用本地 HTTP 回调服务器的可选全局固定端口。服务器专用的 `oauth.callback_port` 优先。两者均未设置时，Codex 会绑定到操作系统选择的临时端口。",
    },
    {
      key: "mcp_oauth_callback_url",
      type: "string",
      description:
        "MCP OAuth 登录的可选基础回调 URL，例如 devbox 入口 URL。当授权服务器支持发行者标识时，新添加的预注册客户端会原样使用此 URL；未保存回调的现有客户端会追加服务器专用的回调 ID。如果不支持发行者标识，任何已预注册且其配置回调缺少所需 ID 的 MCP 服务器都会回退到此 URL 并追加该 ID。回调 URL 的端口不会选择监听端口。",
    },
    {
      key: "experimental_use_unified_exec_tool",
      type: "boolean",
      description:
        "启用统一 exec 的旧版名称；建议优先使用 `[features].unified_exec` 或 `codex --enable unified_exec`。",
    },
    {
      key: "tools.web_search",
      type: 'boolean | { context_size = "low|medium|high", allowed_domains = [string], location = { country, region, city, timezone } }',
      description:
        "可选的网页搜索工具配置。对象形式可以设置搜索上下文大小、允许的搜索域和近似用户位置。这些搜索域过滤器与沙箱命令的网络域规则相互独立，且不会限制连接器或 MCP 服务器。",
    },
    {
      key: "web_search",
      type: "disabled | cached | indexed | live",
      description:
        '网页搜索模式（默认：`"cached"`；cached 使用由 OpenAI 维护的索引，不访问外部网络；indexed 仅在受搜索索引门控时允许外部访问；如果你使用 `--yolo` 或其他完全访问沙箱设置，则默认为 `"live"`）。使用 `"live"` 进行不受限制的实时检索，或使用 `"disabled"` 移除该工具。',
    },
    {
      key: "default_permissions",
      type: "string",
      description:
        "应用于沙箱化工具调用的默认权限配置文件的名称。内置项为 `:read-only`、`:workspace` 和 `:danger-full-access`；自定义配置文件名称需要匹配的 `[permissions.<name>]` 表。不要与 `sandbox_mode` 或 `[sandbox_workspace_write]` 同时使用。",
    },
    {
      key: "permissions.<name>.description",
      type: "string",
      description:
        "此命名配置文件的人类可读描述。配置文件不会通过 `extends` 继承其父配置文件的描述。",
    },
    {
      key: "permissions.<name>.extends",
      type: "string",
      description:
        "应用在此命名配置文件之前的可选父配置文件。将其设置为另一个命名配置文件、`:read-only` 或 `:workspace`；`:danger-full-access`、未定义的父配置文件以及循环引用都会被拒绝。",
    },
    {
      key: "permissions.<name>.workspace_roots",
      type: "table",
      description:
        "配置文件定义的工作区根目录，会与会话的运行时工作区根目录一同应用 `:workspace_roots` 文件系统规则。",
    },
    {
      key: "permissions.<name>.workspace_roots.<path>",
      type: "boolean",
      description:
        "设置为 `true` 时将该路径选择加入配置文件的工作区根目录集合。禁用的条目保持不活动。",
    },
    {
      key: "permissions.<name>.filesystem",
      type: "table",
      description:
        "命名文件系统权限配置文件。每个键是一个绝对路径或特殊令牌，例如 `:minimal` 或 `:workspace_roots`。",
    },
    {
      key: "permissions.<name>.filesystem.glob_scan_max_depth",
      type: "number",
      description:
        "在沙箱启动前对匹配项做快照的平台上，展开拒绝读取的 glob 模式的最大深度。设置时必须至少为 `1`。",
    },
    {
      key: "permissions.<name>.filesystem.<path-or-glob>",
      type: '"read" | "write" | "deny" | table',
      description:
        '为路径、glob 模式或特殊令牌授予直接访问权限，或在该根目录下限定嵌套条目。使用 `"deny"` 拒绝对匹配路径的读取。',
    },
    {
      key: 'permissions.<name>.filesystem.":workspace_roots".<subpath-or-glob>',
      type: '"read" | "write" | "deny"',
      description:
        '相对于每个生效工作区根目录的限定作用域文件系统访问。使用 `"."` 表示根目录本身；像 `"**/*.env"` 这样的 glob 子路径可以使用 `"deny"` 拒绝读取。',
    },
    {
      key: "permissions.<name>.network.enabled",
      type: "boolean",
      description:
        "为此权限配置文件中的命令启用网络访问。这不会启动网络代理。如果没有 `features.network_proxy` 或已启用的管理员管理的网络要求，命令网络访问是直接的，且不会强制执行配置文件域规则。",
    },
    {
      key: "permissions.<name>.network.proxy_url",
      type: "string",
      description:
        "此权限配置文件启用沙箱化网络时使用的 HTTP 监听 URL。",
    },
    {
      key: "permissions.<name>.network.enable_socks5",
      type: "boolean",
      description:
        "此权限配置文件启用沙箱化网络时暴露 SOCKS5 支持。",
    },
    {
      key: "permissions.<name>.network.socks_url",
      type: "string",
      description: "此权限配置文件使用的 SOCKS5 代理端点。",
    },
    {
      key: "permissions.<name>.network.enable_socks5_udp",
      type: "boolean",
      description: "启用时允许通过 SOCKS5 监听器使用 UDP。",
    },
    {
      key: "permissions.<name>.network.allow_upstream_proxy",
      type: "boolean",
      description:
        "允许沙箱化网络通过另一个上游代理链式转发。",
    },
    {
      key: "permissions.<name>.network.dangerously_allow_non_loopback_proxy",
      type: "boolean",
      description:
        "允许沙箱化网络监听器使用非回环绑定地址。启用后可能使监听器暴露到 localhost 之外。",
    },
    {
      key: "permissions.<name>.network.dangerously_allow_all_unix_sockets",
      type: "boolean",
      description:
        "允许任意 Unix 套接字目标，而不使用默认的受限集合。仅在严格控制的环境中使用。",
    },
    {
      key: "permissions.<name>.network.mode",
      type: "limited | full",
      description: "用于子进程流量的网络代理模式。",
    },
    {
      key: "permissions.<name>.network.domains",
      type: "table",
      description:
        "沙箱命令的域规则。仅在 `features.network_proxy` 或已启用的管理员管理的网络要求激活代理时强制执行。支持精确主机、`*.example.com`、`**.example.com` 和全局 `*` 允许规则；`deny` 优先。不会限制网页搜索、应用或 MCP 服务器。",
    },
    {
      key: "permissions.<name>.network.domains.<pattern>",
      type: "allow | deny",
      description:
        "允许或拒绝精确主机或限定作用域的通配符模式，例如 `*.example.com` 或 `**.example.com`。",
    },
    {
      key: "permissions.<name>.network.unix_sockets",
      type: "table",
      description:
        "沙箱化网络的 Unix 套接字允许列表覆盖。使用套接字路径作为键；`allow` 添加路径，`deny` 拒绝路径。",
    },
    {
      key: "permissions.<name>.network.unix_sockets.<path>",
      type: "allow | deny",
      description:
        "使用 `allow` 将绝对 Unix 套接字路径添加到生效的允许列表，或使用 `deny` 拒绝它。被拒绝的条目会从生效的允许列表中省略。",
    },
    {
      key: "permissions.<name>.network.allow_local_binding",
      type: "boolean",
      description:
        "允许通过沙箱化网络进行更广泛的本地/私有网络访问。当此项保持 `false` 时，精确的本地 IP 字面量或 `localhost` 允许规则仍可放行特定的本地目标。",
    },
    {
      key: "projects.<path>.trust_level",
      type: "string",
      description:
        '将项目或 worktree 标记为受信任或不受信任（`"trusted"` | `"untrusted"`）。不受信任的项目会跳过项目作用域的 `.codex/` 层，包括项目本地配置、钩子和规则。',
    },
    {
      key: "notice.hide_full_access_warning",
      type: "boolean",
      description: "记录对完全访问警告提示的确认。",
    },
    {
      key: "notice.hide_world_writable_warning",
      type: "boolean",
      description:
        "记录对 Windows 全局可写目录警告的确认。",
    },
    {
      key: "notice.hide_rate_limit_model_nudge",
      type: "boolean",
      description: "记录对速率限制模型切换提醒的选择退出。",
    },
    {
      key: "notice.hide_gpt5_1_migration_prompt",
      type: "boolean",
      description: "记录对 GPT-5.1 迁移提示的确认。",
    },
    {
      key: "notice.hide_gpt-5.1-codex-max_migration_prompt",
      type: "boolean",
      description:
        "记录对 gpt-5.1-codex-max 迁移提示的确认。",
    },
    {
      key: "notice.model_migrations",
      type: "map<string,string>",
      description: "将已确认的模型迁移记录为 old->new 映射。",
    },
    {
      key: "forced_login_method",
      type: "chatgpt | api",
      description: "将 Codex 限制为特定的认证方式。",
    },
    {
      key: "forced_chatgpt_workspace_id",
      type: "string (uuid)",
      description: "将 ChatGPT 登录限制为特定的工作区标识符。",
    },
  ]}
  client:load
/>

你可以[在此处](https://learn.chatgpt.com/docs/config-schema.json)找到 `config.toml` 的最新 JSON schema。

要在 VS Code 或 Cursor 中编辑 `config.toml` 时获得自动补全和诊断，你可以安装 [Even Better TOML](https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml) 扩展，并将以下行添加到 `config.toml` 顶部：

```toml
#:schema https://developers.openai.com/codex/config-schema.json
```

注意：将 `experimental_instructions_file` 重命名为 `model_instructions_file`。Codex 弃用旧键；请将现有配置更新为新名称。

## `requirements.toml`

`requirements.toml` 是由管理员强制执行的配置文件，用于约束用户无法覆盖的安全敏感设置。有关详细信息、位置和示例，参见[管理员强制要求](https://learn.chatgpt.com/docs/enterprise/managed-configuration#admin-enforced-requirements-requirementstoml)。

对于 ChatGPT Business 和 Enterprise 用户，Codex 还可以应用从云端获取
的要求。优先级详情请参见安全页面。若要使用你自己的 HTTPS 端点提供 CLI 策略，参见[为你的团队自托管 Codex 配置](https://learn.chatgpt.com/docs/enterprise/configuration-server)。

在 `requirements.toml` 中使用 `[features]`，通过 `config.toml` 使用的相同
规范键固定运行时功能标志。要求也可以包含已文档化、不属于 `config.toml` 的
仅应用键。省略的键保持
不受约束。

部分受管要求强制使用精确的配置值，而不是
允许列表。用户无法覆盖强制执行的路径、更新偏好、登录 shell
策略或反馈设置。

将 `allowed_sandbox_modes` 与 `sandbox_mode` 配合使用。对于权限配置文件
部署，将 `allowed_permission_profiles` 与受管的
`default_permissions` 配合使用。

`allowed_approval_policies` 中的 `untrusted` 条目仍然有效，用于
Codex 在项目使用 `trust_level = "untrusted"` 时派生出的更严格批准行为。它
不允许显式设置
`approval_policy = "untrusted"`。

`[models.new_thread]` 表提供受管默认值，而非强制执行。
如果你使用 `--model`、`--config` 或 `--profile` 显式覆盖模型或推理强度，
Codex 会忽略 `[models.new_thread]` 中的 `model` 和
`model_reasoning_effort`。`service_tier` 是独立的。

浏览器要求涵盖三个独立的方面。`in_app_browser`
控制由人直接打开和使用的浏览器窗格。`browser_use`
控制浏览器中由智能体驱动的工作。`computer_use` 控制原生桌面应用中由智能体驱动
的工作。

嵌套的 Browser Use 和 Computer Use 策略值本身
不授予访问权限。针对特定来源或应用的 `allow` 可以覆盖
同一策略来源的回退值，但常规的功能、批准和其他策略检查
仍然适用。当受管要求和 `config.toml` 同时适用时，任一方的 `deny`
都会优先。

<ConfigTable
  options={[
    {
      key: "config_server",
      type: "table",
      description:
        "将 Codex 注册到配置服务器。在本地管理员控制的要求中设置此项。",
    },
    {
      key: "config_server.base_url",
      type: "string (HTTPS URL)",
      description:
        "管理员所注册配置服务器的基础 URL。Codex 会将 /codex/config/bundle 追加到此 URL。",
    },
    {
      key: "config_server.oauth",
      type: "table",
      description:
        "可选的公司登录设置。省略此表可在没有凭据的情况下获取捆绑包。",
    },
    {
      key: "config_server.oauth.authorization_url",
      type: "string (HTTPS URL)",
      description:
        "用于公司浏览器登录的授权端点。配置 OAuth 时必填。",
    },
    {
      key: "config_server.oauth.token_url",
      type: "string (HTTPS URL)",
      description:
        "用于公司登录和刷新的令牌端点。配置 OAuth 时必填。",
    },
    {
      key: "config_server.oauth.client_id",
      type: "string",
      description:
        "为 Codex 注册的公共 OAuth 客户端 ID。配置 OAuth 时必填。",
    },
    {
      key: "config_server.oauth.scopes",
      type: "array<string>",
      description:
        "从身份提供方请求的可选 OAuth 权限。",
    },
    {
      key: "config_server.oauth.resource",
      type: "string",
      description:
        "身份提供方要求的可选 OAuth 资源标识符。",
    },
    {
      key: "config_server.oauth.redirect_port",
      type: "number",
      description:
        "127.0.0.1 上浏览器回调的可选端口。默认情况下，Codex 会选择一个可用端口。",
    },
    {
      key: "sqlite_home",
      type: "string (path)",
      description:
        "强制指定 Codex 存储 SQLite 支持的运行时状态的目录。",
    },
    {
      key: "unsafe_enforce_sqlite_journal_mode",
      type: "boolean",
      description:
        "在 Linux 上，设置为 `true` 可在以写入方式打开 NFS 上的现有 SQLite 数据库之前，将其日志模式从 WAL 迁移为 DELETE。默认为 `false`。挂载必须支持跨主机的 POSIX 锁。在迁移成功之前，请在所有主机上停止使用这些数据库的所有其他 SQLite 客户端。替换文件会保留文件模式位，但归属于运行迁移的用户，不会复制原始所有者、组或扩展 ACL。",
    },
    {
      key: "log_dir",
      type: "string (path)",
      description: "强制指定 Codex 写入本地日志文件的目录。",
    },
    {
      key: "model_catalog_json",
      type: "string (path)",
      description: "强制指定 Codex 在启动时使用的 JSON 模型目录。",
    },
    {
      key: "check_for_update_on_startup",
      type: "boolean",
      description: "强制指定 Codex 在启动时是否检查更新。",
    },
    {
      key: "allow_login_shell",
      type: "boolean",
      description: "强制指定 shell 工具是否可以启动登录 shell。",
    },
    {
      key: "config_server",
      type: "table",
      description:
        "通过本地受管要求将 Codex 注册到配置服务器。Codex 从此服务器检索其策略捆绑包。云策略不能配置它自己的服务器。",
    },
    {
      key: "config_server.base_url",
      type: "string",
      description:
        "必需的 HTTPS 基础 URL。Codex 会追加 `/codex/config/bundle`。基础 URL 中请省略凭据、查询参数和片段。",
    },
    {
      key: "config_server.oauth",
      type: "table",
      description:
        "用于配置服务器登录的 OAuth 设置。需要 `authorization_url`、`token_url` 和非空的 `client_id`。可选字段为 `device_authorization_url`、`resource`、`scopes`（默认为空列表）和 `redirect_port`（非零）。所有端点 URL 必须使用 HTTPS。",
    },
    {
      key: "allowed_login_methods",
      type: "array<string>",
      description:
        "允许 `chatgpt`、`api` 或两者。如果省略，此设置不限制登录方式。如果设置，列表必须至少包含一种方式。`api` 允许 API 认证，包括 Amazon Bedrock。通过本地系统要求文件或 macOS MDM 设置。云托管值会被忽略。",
    },
    {
      key: "allowed_chatgpt_workspaces",
      type: "array<string>",
      description:
        "将 ChatGPT 登录（包括 Codex 访问令牌）限制为列出的工作区 ID。空列表会禁用 ChatGPT 登录；在允许时 API 认证仍然可用。通过本地系统要求文件或 macOS MDM 设置；云托管值会被忽略。",
    },
    {
      key: "cli_auth_credentials_store",
      type: "file | keyring | auto | ephemeral",
      description:
        "在认证加载之前强制指定 CLI 凭据存储。`file` 使用 `CODEX_HOME/auth.json`；`keyring` 要求操作系统凭据存储；`auto` 在凭据存储不可用时回退到文件；`ephemeral` 将凭据保留在当前进程的内存中。通过本地系统要求文件或 macOS MDM 设置；云托管值会被忽略。",
    },
    {
      key: "chatgpt_base_url",
      type: "string",
      description:
        "在认证和云策略检索之前强制指定 ChatGPT 服务基础 URL。这不会配置 Codex 的每个网络目的地。通过本地系统要求文件或 macOS MDM 设置；云托管值会被忽略。",
    },
    {
      key: "feedback",
      type: "table",
      description: "受管的反馈设置。",
    },
    {
      key: "feedback.enabled",
      type: "boolean",
      description:
        "强制指定用户是否可以在各 Codex 客户端中提交反馈。",
    },
    {
      key: "allowed_approval_policies",
      type: "array<string>",
      description:
        "允许的批准策略，例如 `on-request`、`never` 和 `granular`。包含 `untrusted` 可允许从不受信任项目派生的更严格策略；它不能通过 `approval_policy` 直接选择。",
    },
    {
      key: "allowed_approvals_reviewers",
      type: "array<string>",
      description:
        "`approvals_reviewer` 的允许值，例如 `user` 和 `auto_review`。",
    },
    {
      key: "guardian_policy_config",
      type: "string",
      description:
        "替换默认 Auto-review 策略的受管 Markdown 文本。这优先于本地 `[auto_review].policy`。空白值会被忽略。",
    },
    {
      key: "additional_developer_instructions",
      type: "string",
      description:
        "作为单独的开发者消息添加的受管开发者指令。Codex 会拒绝超过 10,000 个估算令牌上限的指令（包括上下文标记）。",
    },
    {
      key: "auto_review",
      type: "table",
      description: "受管自动审查（automatic review）要求。",
    },
    {
      key: "auto_review.required_on_models",
      type: "array<string>",
      description:
        "必须使用自动审查的模型标识（slug）。标识必须非空、不得包含提供方命名空间，且首尾不能有空白字符。多个要求来源中的列表会合并。",
    },
    {
      key: "auto_review.ignore_rules",
      type: "array<string>",
      description:
        "Codex 在执行命令策略中忽略 `allow` 前缀规则时所对应的完整模型标识。必须精确匹配该标识，存在提供方命名空间时也要包含；与 `required_on_models` 不同，这里不接受不带命名空间的别名。拒绝规则和网络规则仍然适用。",
    },
    {
      key: "allowed_permission_profiles",
      type: "table<boolean>",
      description:
        "允许的权限配置（permission profile）完整列表。设置为 `true` 的配置会被允许。省略或设置为 `false` 的配置会被拒绝，包括未来版本新增的配置。合并多个要求来源时，条目按配置名称匹配。",
    },
    {
      key: "allowed_permission_profiles.<name>",
      type: "boolean",
      description:
        "允许或拒绝已加载配置或要求来源中定义的内置或自定义权限配置。后加载、优先级更高的要求来源可以使用 `false` 关闭较早、较低优先级来源所允许的配置。",
    },
    {
      key: "default_permissions",
      type: "string",
      description:
        "受管的默认权限配置。该配置必须被 `allowed_permission_profiles` 允许。为了行为可预测，请显式设置此项；如果省略，只有同时显式允许 `:workspace` 和 `:read-only` 时，Codex 才会默认使用 `:workspace`。",
    },
    {
      key: "enforce_residency",
      type: "string",
      description:
        "要求 Codex 服务流量使用受支持的数据驻留（data residency）。目前仅接受 `us`。",
    },
    {
      key: "model_provider",
      type: "string",
      description:
        "强制使用指定的模型提供方 ID，覆盖本地和会话配置。",
    },
    {
      key: "model_providers",
      type: "map<string, table>",
      description:
        "受管的模型提供方定义。每个条目会完整替换 ID 相同的已配置提供方；字段不会与用户的定义合并。其他 ID 的提供方仍然可用。",
    },
    {
      key: "model_providers.<id>",
      type: "table",
      description:
        "完整的受管提供方定义。使用与 `config.toml` 相同的提供方字段，包括 `name`、`base_url`、认证和传输设置。",
    },
    {
      key: "models",
      type: "table",
      description: "包含 `[models.new_thread]` 表。",
    },
    {
      key: "models.new_thread",
      type: "table",
      description:
        "新本地线程（thread）启动时应用的可选默认值。它们优先于用户和项目默认值，但可被显式覆盖。",
    },
    {
      key: "models.new_thread.model",
      type: "string",
      description:
        "新线程的默认模型。只要显式覆盖模型或推理强度中的任一项，这两个字段都会被忽略。",
    },
    {
      key: "models.new_thread.model_reasoning_effort",
      type: "string",
      description:
        "新线程的默认推理强度。只要显式覆盖模型或推理强度中的任一项，这两个字段都会被忽略。",
    },
    {
      key: "models.new_thread.service_tier",
      type: "string",
      description:
        "新线程的默认服务层级（service tier）。显式覆盖服务层级时，此字段会被忽略。",
    },
    {
      key: "permissions",
      type: "table",
      description:
        "由管理员定义的权限配置，以配置名称为键。使用与 `config.toml` 相同的配置字段。",
    },
    {
      key: "permissions.<name>",
      type: "table",
      description:
        "由管理员定义的权限配置。名称不能以 `:` 开头，不能使用保留名称 `filesystem`，也不能与已加载配置中的配置重名。使用与 `config.toml` 相同的配置字段；完整的配置结构（schema）请参阅权限指南。",
    },
    {
      key: "allowed_sandbox_modes",
      type: "array<string>",
      description: "`sandbox_mode` 的允许值。",
    },
    {
      key: "windows",
      type: "table",
      description: "原生 Windows 沙箱要求。",
    },
    {
      key: "windows.allowed_sandbox_implementations",
      type: "array<string>",
      description:
        "允许使用的旧版原生 Windows 沙箱实现（`elevated` 和 `unelevated`）。列表不能为空。如果两者都允许且未选择模式，Codex 优先使用 `elevated`。当 `mxc` 沙箱可用时，此列表不会限制它。",
    },
    {
      key: "windows.allow_mxc",
      type: "boolean",
      description:
        "设置为 `false` 可同时禁止显式选择 MXC 和通过 `features.prefer_mxc` 自动选择 MXC。省略此要求或设为 `true` 允许使用 MXC，但不会启用或要求使用它。回退时仍受旧版实现限制。",
    },
    {
      key: "windows.require_mxc",
      type: "boolean",
      description:
        "在 Windows 上，设置为 `true` 可拒绝除 MXC 以外的任何生效沙箱实现。还需另行选择 MXC。如果 Codex 无法使用 MXC，配置会失败，而不会回退到旧版沙箱。",
    },
    {
      key: "remote_sandbox_config",
      type: "array<table>",
      description:
        "特定主机的沙箱要求。首个 `hostname_patterns` 与解析后主机名匹配的条目，会覆盖该要求来源顶层的 `allowed_sandbox_modes`。特定主机条目目前只覆盖沙箱模式。",
    },
    {
      key: "remote_sandbox_config[].hostname_patterns",
      type: "array<string>",
      description:
        "不区分大小写的主机名模式。支持用 `*` 匹配任意字符序列，用 `?` 匹配单个字符。",
    },
    {
      key: "remote_sandbox_config[].allowed_sandbox_modes",
      type: "array<string>",
      description:
        "此特定主机条目匹配时应用的允许沙箱模式。",
    },
    {
      key: "allowed_web_search_modes",
      type: "array<string>",
      description:
        "`web_search` 的允许值（`disabled`、`cached`、`indexed`、`live`）。`disabled` 始终允许；空列表实际上只允许 `disabled`。",
    },
    {
      key: "allow_managed_hooks_only",
      type: "boolean",
      description:
        "为 `true` 时，Codex 跳过用户、项目、会话和插件 hooks，但仍允许来自 `requirements.toml` 及其他受管配置层的受管 hooks。",
    },
    {
      key: "allow_appshots",
      type: "boolean",
      description:
        "设置为 `false` 可对受管用户禁用 Appshots。如果省略，Appshots 不受这些要求约束，并遵循正常的产品可用性。",
    },
    {
      key: "allow_local",
      type: "boolean",
      description:
        "设置为 `false` 可阻止 Codex 在加载这些要求的设备上启动会话。即使该会话将在远程运行命令，也同样适用。如果省略，此要求不会限制本地会话。",
    },
    {
      key: "allow_remote_control",
      type: "boolean",
      description:
        "设置为 `false` 可对受管用户禁用设备远程控制。如果省略，设备远程控制不受这些要求约束，并遵循正常的产品可用性。",
    },
    {
      key: "allow_browser_and_computer_use",
      type: "boolean",
      description:
        "设置为 `false` 可同时阻止智能体驱动的 Browser Use 和原生应用中的 Computer Use。设置为 `true` 或省略不会启用任一功能；其余功能、策略和审批检查仍然适用。",
    },
    {
      key: "features.plugin_sharing",
      type: "boolean",
      description:
        "在云端受管的 `requirements.toml` 中设置为 `false`，可禁用本地构建插件的工作区共享。",
    },
    {
      key: "features",
      type: "table",
      description:
        "固定的特性值。运行时特性请使用 `config.toml` 中的规范名称；此处也支持文档中列出的仅应用要求键。",
    },
    {
      key: "features.<name>",
      type: "boolean",
      description:
        "要求某个已记录的运行时或应用特性保持启用或禁用。",
    },
    {
      key: "features.apps",
      type: "boolean",
      description:
        "将受管用户的 Apps 集成可用性固定为开启或关闭。",
    },
    {
      key: "features.api_key_cyber_access_programs",
      type: "boolean",
      description:
        "使用 API 密钥认证时，允许 Codex 在发往内置 OpenAI 提供方的请求中附带显式选择的网络访问计划（cyber access program）。账户和模型必须已经拥有该计划的访问权限。",
    },
    {
      key: "features.in_app_updates",
      type: "boolean",
      description:
        "在 `requirements.toml` 中设置为 `false` 可禁用应用内更新。省略此要求时，更新默认仍处于启用状态。",
    },
    {
      key: "features.in_app_browser",
      type: "boolean",
      description:
        "在 `requirements.toml` 中设置为 `false` 可禁用用户直接打开和操作的内置浏览器窗格。",
    },
    {
      key: "features.browser_annotation_api",
      type: "boolean",
      description:
        "设置为 `false` 可阻止网站在内置浏览器中提供的标注自定义功能。用户仍可自行标注页面。设置为 `true` 后，当应用和账户支持时允许这些自定义功能。",
    },
    {
      key: "features.in_app_chat",
      type: "boolean",
      description:
        "设置为 `false` 可在 ChatGPT 桌面应用中隐藏 ChatGPT 对话界面（包括在可用时单独显示的 Work 界面）以及相关的云端自动化 UI。此设置不会阻止 ChatGPT Voice，也不会停止现有的云端任务。设置为 `true` 不会绕过账户、工作区权限或推出范围检查。",
    },
    {
      key: "features.in_app_dictation",
      type: "boolean",
      description:
        "设置为 `false` 可禁用桌面应用中的应用内听写。设置为 `true` 不会绕过其他可用性检查。",
    },
    {
      key: "features.in_app_voice",
      type: "boolean",
      description:
        "设置为 `false` 可禁用桌面应用中的实时 Codex 语音。听写由 `features.in_app_dictation` 单独管理。",
    },
    {
      key: "features.pets",
      type: "boolean",
      description:
        "设置为 `false` 可禁用桌面应用中的宠物（pets）功能，包括创建宠物。",
    },
    {
      key: "features.pets_creation",
      type: "boolean",
      description:
        "设置为 `false` 可禁用桌面应用中的自定义宠物创建。如果允许宠物功能，用户仍可选择现有宠物或安装共享宠物。",
    },
    {
      key: "features.in_app_local_automation",
      type: "boolean",
      description:
        "设置为 `false` 可禁用桌面应用中的本地计划任务。设置为 `true` 不会绕过其他可用性检查。",
    },
    {
      key: "features.browser_use",
      type: "boolean",
      description:
        "在 `requirements.toml` 中设置为 `false` 可禁用由智能体驱动的 Browser Use。",
    },
    {
      key: "features.browser_use_external",
      type: "boolean",
      description:
        "在 `requirements.toml` 中设置为 `false` 可阻止 Codex 通过 ChatGPT 浏览器扩展操作受支持的浏览器，包括现有标签页和已登录会话。",
    },
    {
      key: "features.browser_use_full_cdp_access",
      type: "boolean",
      description:
        "在 `requirements.toml` 中设置为 `false` 可禁用本地运行时中的完整 Chrome DevTools Protocol 访问（包括浏览器开发者模式），并阻止 ChatGPT 桌面应用启用相应设置。如果省略，则遵循正常的产品可用性。",
    },
    {
      key: "features.fast_mode",
      type: "boolean",
      description:
        "允许或阻止受管用户使用 Fast 模式。较旧的 app-server 也使用此设置控制 Ultrafast 模式。",
    },
    {
      key: "features.ultrafast_mode",
      type: "boolean",
      description:
        "允许或阻止受管用户使用 Ultrafast 模式。在支持独立速度设置的 app-server 上，即使 Fast 模式已禁用，此设置仍然生效。可用性取决于模型和账户。",
    },
    {
      key: "features.standalone_web_search",
      type: "boolean",
      description:
        "实验性。设置为 `true` 后，当原本可通过 MCP 使用托管搜索时，仍保留桌面应用的原生网页搜索配置。",
    },
    {
      key: "features.guardian_approval",
      type: "boolean",
      description:
        "将受管用户的 Guardian 审批可用性固定为开启或关闭。",
    },
    {
      key: "features.memories",
      type: "boolean",
      description: "将受管用户的 Memories 可用性固定为开启或关闭。",
    },
    {
      key: "features.multi_agent",
      type: "boolean",
      description: "将受管用户的多智能体（multi-agent）可用性固定为开启或关闭。",
    },
    {
      key: "features.plugins",
      type: "boolean",
      description: "将受管用户的插件可用性固定为开启或关闭。",
    },
    {
      key: "features.remote_plugin",
      type: "boolean",
      description:
        "将受管用户的远程插件目录可用性固定为开启或关闭。",
    },
    {
      key: "features.realtime_conversation",
      type: "boolean",
      description:
        "设置为 `false` 可禁用 Codex CLI 中实验性的 `/voice` 命令。不要依赖此设置来阻止桌面应用或 app-server 语音会话中的 [ChatGPT Voice](https://learn.chatgpt.com/docs/features/voice)。设置为 `true` 不会绕过客户端或推出范围检查。",
    },
    {
      key: "features.computer_use",
      type: "boolean",
      description:
        "在 `requirements.toml` 中设置为 `false` 可禁用 Computer Use、Record & Replay 及相关的安装或启用流程。",
    },
    {
      key: "features.workspace_dependencies",
      type: "boolean",
      description:
        "将受管用户的捆绑工作区依赖运行时的可用性固定为开启或关闭。",
    },
    {
      key: "in_app_browser",
      type: "table",
      description:
        "内置浏览器窗格的要求。这些设置不控制由智能体驱动的 Browser Use。",
    },
    {
      key: "in_app_browser.allow_external_browser_settings_import",
      type: "boolean",
      description:
        "设置为 `false` 可阻止用户将外部浏览器的设置或浏览数据导入内置浏览器。设置为 `true` 或省略时，在其他产品检查允许的情况下仍可导入。这是仅限受管配置的设置，不能通过 `config.toml` 覆盖。",
    },
    {
      key: "browser_use",
      type: "table",
      description: "由智能体驱动的 Browser Use 的受管要求。",
    },
    {
      key: "browser_use.extension",
      type: "table",
      description:
        "受支持的 Chromium 浏览器扩展中 Browser Use 的受管设置。",
    },
    {
      key: "browser_use.extension.request_headers",
      type: "array<table>",
      description:
        "为受支持 Chromium 扩展中由智能体控制的标签页请求最多添加 16 个 HTTP 头。使用空列表则不发送任何受管头。",
    },
    {
      key: "browser_use.extension.request_headers[].name",
      type: "string",
      description:
        "请求头名称。禁止使用保留名称，包括 `Authorization` 和 `Cookie`。名称和值仅支持 `{{session_id}}` 这一种替换。",
    },
    {
      key: "browser_use.extension.request_headers[].value",
      type: "string",
      description: "与匹配的浏览器请求一同发送的请求头值。",
    },
    {
      key: "browser_use.allow_webmcp",
      type: "boolean",
      description:
        "在符合条件的受管套餐上，通过工作区策略允许站点工具（WebMCP）。`true` 和未设置该值时都会通过此策略允许访问。设置为 `false` 会关闭这条路径。用户仍可能通过其账户的推出范围获得访问权限。浏览器设置和站点权限仍然适用。",
    },
    {
      key: "browser_use.allow_history_access",
      type: "boolean",
      description:
        "设置为 `false` 可阻止 Browser Use 读取浏览器历史记录。设置为 `true` 或省略时，正常的浏览历史设置和可用性检查保持不变。",
    },
    {
      key: "browser_use.disable_auto_review",
      type: "boolean",
      description:
        "设置为 `true` 可跳过 Browser Use 的自动审查，改为请求用户审批。设置为 `false` 或省略时，在其他设置允许的情况下仍可使用自动审查。",
    },
    {
      key: "browser_use.allow_global_persistent_approval",
      type: "boolean",
      description:
        "设置为 `false` 可阻止 Browser Use 创建或采用覆盖所有站点的 `Always allow` 审批，例如允许从任意站点下载。已保存的现有审批会被忽略，而不是删除。设置为 `true` 或省略不会创建审批。",
    },
    {
      key: "browser_use.default_origin_policy",
      type: "table",
      description:
        "当 `browser_use.origins` 下没有匹配条目定义某项 Browser Use 设置时，该项设置的默认回退值。匹配的源（origin）规则会替换该来源的回退值。随后 Codex 会在受管要求和用户配置之间应用更严格的结果。",
    },
    {
      key: "browser_use.default_origin_policy.access",
      type: "allow | deny",
      description:
        "使用 `deny` 可在采用回退值的源上阻止 Browser Use。被拒绝的源还会阻止该源上的上传、下载、完整浏览器调试访问和自动审查。`allow` 只会让正常的审批和策略检查继续进行。",
    },
    {
      key: "browser_use.default_origin_policy.downloads",
      type: "allow | deny",
      description:
        "使用 `deny` 可在采用回退值的源上阻止 Browser Use 下载。`allow` 只会让正常的审批和策略检查继续进行。",
    },
    {
      key: "browser_use.default_origin_policy.uploads",
      type: "allow | deny",
      description:
        "使用 `deny` 可在采用回退值的源上阻止 Browser Use 上传。`allow` 只会让正常的审批和策略检查继续进行。",
    },
    {
      key: "browser_use.default_origin_policy.full_cdp_access",
      type: "allow | deny",
      description:
        "使用 `deny` 可在采用回退值的源上阻止完整的 Chrome DevTools Protocol（CDP）访问。`allow` 只会让正常的主动启用和审批检查继续进行。",
    },
    {
      key: "browser_use.default_origin_policy.auto_review",
      type: "allow | deny",
      description:
        "使用 `deny` 可在采用回退值的源上跳过自动审查，改为请求用户审批。`allow` 会在其他设置允许时保留自动审查。",
    },
    {
      key: "browser_use.default_origin_policy.persistent_approval",
      type: "boolean",
      description:
        "设置为 `false` 可阻止 Browser Use 在采用回退值的源上保存或采用 `Always allow` 审批。针对当前轮次或线程的审批仍然可以生效。在其他条件允许时，`true` 会让 `Always allow` 可用，但不会创建审批。",
    },
    {
      key: "browser_use.default_origin_policy.access_approval_lifetime",
      type: "turn | thread",
      description:
        "设置非持久性站点访问审批的有效时长：`turn` 将其限制为当前轮次，`thread` 则在当前线程的剩余时间内保留。`persistent_approval` 单独控制 `Always allow` 是否可用。产品默认值为 `thread`。",
    },
    {
      key: "browser_use.origins",
      type: "map<string, table>",
      description:
        '按源指定的 Browser Use 策略。键的格式为 `<scheme>://<host-pattern>[:<port>]`，其中 scheme 为 `http` 或 `https`。可以使用精确主机、仅匹配子域的 `*.example.com`，或匹配基础域名及其子域的 `**.example.com`。其他 `*` 通配符可以跨过点号，因此 `region*.example.com` 也会匹配 `region.api.example.com`；主机为 `*` 时匹配该 scheme 下的所有主机。scheme 和非默认端口有意义；显式写出的默认端口会被规范化移除。路径、查询字符串、内嵌用户名或密码，以及通配符 scheme 或端口均无效。请在 TOML 中为模式加引号，例如 `[browser_use.origins."https://**.example.com"]`。',
    },
    {
      key: "browser_use.origins.<pattern>",
      type: "table",
      description:
        "匹配此模式的源的策略。如果有多个模式匹配，Codex 会为每项能力使用最严格的值：`deny` 优先于 `allow`，`false` 优先于 `true`，`turn` 优先于 `thread`。",
    },
    {
      key: "browser_use.origins.<pattern>.access",
      type: "allow | deny",
      description:
        "使用 `deny` 可在匹配的源上阻止 Browser Use。拒绝还会阻止该处的上传、下载、完整浏览器调试访问和自动审查。`allow` 只会让正常的审批和策略检查继续进行。",
    },
    {
      key: "browser_use.origins.<pattern>.downloads",
      type: "allow | deny",
      description:
        "使用 `deny` 可在匹配的源上阻止 Browser Use 下载。`allow` 只会让正常的审批和策略检查继续进行。",
    },
    {
      key: "browser_use.origins.<pattern>.uploads",
      type: "allow | deny",
      description:
        "使用 `deny` 可在匹配的源上阻止 Browser Use 上传。`allow` 只会让正常的审批和策略检查继续进行。",
    },
    {
      key: "browser_use.origins.<pattern>.full_cdp_access",
      type: "allow | deny",
      description:
        "使用 `deny` 可在匹配的源上阻止完整的 Chrome DevTools Protocol（CDP）访问。`allow` 只会让正常的主动启用和审批检查继续进行。",
    },
    {
      key: "browser_use.origins.<pattern>.auto_review",
      type: "allow | deny",
      description:
        "使用 `deny` 可在匹配的源上跳过自动审查，改为请求用户审批。`allow` 会在其他设置允许时保留自动审查。",
    },
    {
      key: "browser_use.origins.<pattern>.persistent_approval",
      type: "boolean",
      description:
        "设置为 `false` 可阻止 Browser Use 在匹配的源上保存或采用 `Always allow` 审批。针对当前轮次或线程的审批仍然可以生效。在其他条件允许时，`true` 会让 `Always allow` 可用，但不会创建审批。",
    },
    {
      key: "browser_use.origins.<pattern>.access_approval_lifetime",
      type: "turn | thread",
      description:
        "设置匹配的源上非持久性站点访问审批的有效时长：`turn` 将其限制为当前轮次，`thread` 则在当前线程的剩余时间内保留。`persistent_approval` 单独控制 `Always allow` 是否可用。",
    },
    {
      key: "computer_use",
      type: "table",
      description:
        "原生桌面应用中由智能体驱动的工作的受管要求。受管应用规则和 `config.toml` 应用规则都会强制执行；应用必须被每个策略来源允许。",
    },
    {
      key: "computer_use.allow_locked_computer_use",
      type: "boolean",
      description:
        "设置为 `false` 可阻止用户在被管理的 macOS 设备上启用 Locked Use。此要求会移除启用控件；如果 Locked Use 已经启用，它不会将其关闭。如果省略，则遵循正常的产品可用性。",
    },
    {
      key: "computer_use.allow_persistent_approval",
      type: "boolean",
      description:
        "设置为 `false` 可移除跨会话保存应用审批的选项。当前会话的审批仍然可用。设置为 `true` 或省略不会批准某个应用。",
    },
    {
      key: "computer_use.default_app_access",
      type: "allow | deny",
      description:
        "不匹配平台特定规则的原生应用的默认访问回退值。`deny` 会阻止访问。`allow` 只会让正常的审批和策略检查继续进行。产品默认值为 `allow`。",
    },
    {
      key: "computer_use.macos",
      type: "table",
      description: "macOS 的 Computer Use 应用规则。",
    },
    {
      key: "computer_use.macos.bundle_ids",
      type: "map<string, allow | deny>",
      description:
        "将精确的 macOS bundle 标识符（bundle identifier）映射到 `allow` 或 `deny`。匹配的规则会在同一策略来源内替换 `computer_use.default_app_access`。来自受管要求或用户配置的拒绝仍会阻止访问。",
    },
    {
      key: "computer_use.macos.bundle_ids.<bundle-id>",
      type: "allow | deny",
      description:
        "使用 `deny` 可阻止该精确的 bundle 标识符。`allow` 仅覆盖此策略来源的默认值，仍需任何其他策略来源和正常审批流程允许该应用。",
    },
    {
      key: "computer_use.windows",
      type: "table",
      description:
        "打包和未打包 Windows 应用的 Computer Use 应用规则。",
    },
    {
      key: "computer_use.windows.aumids",
      type: "map<string, allow | deny>",
      description:
        "将已签名打包应用精确的、已注册的应用程序用户模型 ID（Application User Model ID，AUMID）映射到 `allow` 或 `deny`。匹配的规则会在同一策略来源内替换 `computer_use.default_app_access`。",
    },
    {
      key: "computer_use.windows.aumids.<aumid>",
      type: "allow | deny",
      description:
        "使用 `deny` 可阻止该精确的打包应用标识。`allow` 仅覆盖此策略来源的默认值，仍需任何其他策略来源和正常审批流程允许该应用。",
    },
    {
      key: "computer_use.windows.exes",
      type: "array<table>",
      description:
        "已签名、未打包 Windows 可执行文件的规则。规则匹配可执行文件经过验证的发布者和签名版本信息，而不是其路径或当前文件名。匹配的拒绝优先于匹配的允许。未签名的可执行文件使用 `computer_use.default_app_access`；无法明确验证签名身份的可执行文件会被阻止。",
    },
    {
      key: "computer_use.windows.exes[].publisher_name",
      type: "string",
      description:
        "必填项，来自可执行文件受信任签名证书的精确发布者名称，格式为 Windows X.500 可分辨名称（distinguished name）。",
    },
    {
      key: "computer_use.windows.exes[].product_name",
      type: "string",
      description:
        "必填项，来自可执行文件签名版本信息的精确 `ProductName`。",
    },
    {
      key: "computer_use.windows.exes[].binary_name",
      type: "string",
      description:
        "可选，来自可执行文件签名版本信息的 `OriginalFilename`。匹配不区分大小写。如果匹配的发布者和产品规则要求此值，但可执行文件未提供，Computer Use 会阻止该可执行文件。",
    },
    {
      key: "computer_use.windows.exes[].access",
      type: "allow | deny",
      description:
        "匹配可执行文件的必填访问决定。`deny` 会阻止访问。`allow` 仅覆盖此策略来源的默认值，仍需任何其他策略来源和正常审批流程允许该应用。",
    },
    {
      key: "application",
      type: "table",
      description: "受管的桌面应用要求。",
    },
    {
      key: "application.storage",
      type: "table",
      description:
        "在支持受管存储的桌面版本上，固定新建工作的存储位置。每个路径都独立覆盖本地偏好设置。存储设置不会限制文件系统访问。",
    },
    {
      key: "application.storage.default_project_parent",
      type: "string (absolute path)",
      description:
        "使用「从零开始」（Start from scratch）创建的新本地项目的父目录。",
    },
    {
      key: "application.storage.projectless_workspace_root",
      type: "string (absolute path)",
      description: "在未指定项目的情况下创建新聊天时使用的根目录。",
    },
    {
      key: "application.network",
      type: "table",
      description:
        "桌面应用网络请求的目标限制，独立于命令网络和浏览器源规则。此设置不会对原生模块或派生的进程施加目标限制。",
    },
    {
      key: "application.network.enabled",
      type: "boolean",
      description:
        "存在该表时默认为 true。为 true 时，桌面应用的外部请求需要目标域名被显式允许。空域名映射不允许任何外部目标。缺少应用网络策略或值为 false 时，此策略不限制目标。",
    },
    {
      key: "application.network.domains",
      type: "table<allow | deny>",
      description:
        "桌面应用请求的精确域名规则。启用策略后，HTTPS 和 WSS 请求只能发往显式允许的域名；子域不会被隐式允许。",
    },
    {
      key: "application.network.domains.<domain>",
      type: "allow | deny",
      description:
        "允许或拒绝一个精确域名。域名中不得包含 URL scheme、端口或通配符。",
    },
    {
      key: "otel",
      type: "table",
      description:
        "强制执行指定的 OpenTelemetry 设置。每个 exporter 会替换对应的整个 exporter 定义。span 属性和 tracestate 字段只覆盖匹配的条目。",
    },
    {
      key: "otel.environment",
      type: "string",
      description: "强制设置遥测的环境标签。",
    },
    {
      key: "otel.exporter",
      type: "none | otlp-http | otlp-grpc",
      description:
        "强制使用指定的日志 exporter，包括其端点、请求头和 TLS 设置。",
    },
    {
      key: "otel.trace_exporter",
      type: "none | otlp-http | otlp-grpc",
      description:
        "强制使用指定的 trace exporter，包括其端点、请求头和 TLS 设置。",
    },
    {
      key: "otel.metrics_exporter",
      type: "none | statsig | otlp-http | otlp-grpc",
      description:
        "强制使用指定的指标 exporter。Statsig exporter 遵循 `analytics.enabled`。显式指定的 OTLP 指标 exporter 独立于该设置运行。",
    },
    {
      key: "otel.headers_helper",
      type: "string",
      description:
        "系统要求或 MDM 中 OTLP/HTTP 请求头辅助程序的绝对路径。请在同一要求层中配置其 exporter。",
    },
    {
      key: "otel.headers_helper_refresh_interval_ms",
      type: "integer (positive)",
      description:
        "受管请求头辅助程序的刷新间隔，单位为毫秒。默认为 1740000（29 分钟）。",
    },
    {
      key: "otel.log_sse_deltas",
      type: "boolean",
      description:
        "控制日志是否包含名称以 `.delta` 结尾的成功服务器发送事件（server-sent event）。",
    },
    {
      key: "otel.log_user_prompt",
      type: "boolean",
      description: "控制导出的日志是否包含用户提示词文本。",
    },
    {
      key: "otel.log_agent_responses",
      type: "boolean",
      description:
        "控制 OTLP 日志是否包含主智能体和派生的子智能体的最终回复文本。",
    },
    {
      key: "otel.log_guardian_assessments",
      type: "boolean",
      description:
        "控制 OTLP 日志是否包含已完成的自动审批评估及其理由。",
    },
    {
      key: "otel.tool_result",
      type: "table",
      description:
        "作为整体强制执行工具结果日志设置。空表会强制执行默认字节上限。",
    },
    {
      key: "otel.tool_result.max_bytes",
      type: "integer (nonnegative)",
      description:
        "日志中工具结果文本在截断提示前的最大 UTF-8 字节数。存在受管表时默认为 `2048`。",
    },
    {
      key: "otel.span_attributes",
      type: "map<string,string>",
      description:
        "对导出的 span 强制设置单个字符串属性。同一属性以更高优先级的要求为准。",
    },
    {
      key: "otel.tracestate",
      type: "map<string,map<string,string>>",
      description:
        "强制设置 W3C tracestate 成员中的单个字段。同一成员和字段以更高优先级的要求为准。",
    },
    {
      key: "network_proxy",
      type: "table",
      description:
        "管理员管理的沙箱本地命令网络要求。Codex 接受 `[network_proxy]` 及其别名 `[experimental_network]`。每个要求层只能使用一个名称。启用后，这些要求可以在没有 `features.network_proxy` 的情况下启动命令网络代理。浏览器工具会单独检查受管网络拒绝规则和排他性白名单（allowlist）。这些要求不会将浏览器流量路由到代理，也不控制网页搜索、apps、MCP 服务器、原生应用流量或其他按能力划分的流量。在受支持的受管 Codex Cloud 路径上，这些要求会与单独的 Cloud 环境互联网设置一起约束命令网络。经批准的完整沙箱提权（sandbox escalation）在策略允许时可以绕过命令代理。Work Cloud 不会继承这些要求。",
    },
    {
      key: "network_proxy.enabled",
      type: "boolean",
      description:
        "启用沙箱网络要求。当当前生效的沙箱关闭命令网络时，此设置不会授予网络访问权限。",
    },
    {
      key: "network_proxy.http_port",
      type: "integer",
      description:
        "`[network_proxy]` 要求使用的回环（loopback）HTTP 监听端口。",
    },
    {
      key: "network_proxy.socks_port",
      type: "integer",
      description:
        "`[network_proxy]` 要求使用的回环 SOCKS5 监听端口。",
    },
    {
      key: "network_proxy.allow_upstream_proxy",
      type: "boolean",
      description:
        "允许沙箱网络通过环境中的上游代理进行链式连接。",
    },
    {
      key: "network_proxy.dangerously_allow_non_loopback_proxy",
      type: "boolean",
      description:
        "允许 `[network_proxy]` 要求使用非回环监听地址。启用后可能会在 localhost 之外暴露监听器。",
    },
    {
      key: "network_proxy.dangerously_allow_all_unix_sockets",
      type: "boolean",
      description:
        "允许访问任意 Unix 套接字（Unix socket）目标，而不是仅限白名单中的目标。仅应在严格受控的环境中使用。",
    },
    {
      key: "network_proxy.domains",
      type: "map<string, allow | deny>",
      description:
        "采用映射形式的管理员域名策略，用于沙箱网络。支持精确主机、仅匹配子域的 `*.example.com`、匹配主域名及其子域的 `**.example.com`，以及全局 `*` 允许规则。请优先使用限定范围的规则，因为 `*` 会广泛开放公共出站访问。环境规则可以替换同一策略中相同的 Global 域名键。更高优先级的值会替换同一键，而其他继承的键会保留。组合后，其他匹配的 `deny`（包括继承的通配符规则）仍会阻止请求。空的环境映射不会清除 Global 规则。请验证执行器支持情况。不要将此设置与 `network_proxy.allowed_domains` 或 `network_proxy.denied_domains` 同时使用。",
    },
    {
      key: "network_proxy.domains.<pattern>",
      type: "allow | deny",
      description:
        "允许或拒绝匹配该域名模式的沙箱网络访问。多个模式匹配时，拒绝规则优先。",
    },
    {
      key: "network_proxy.review_domains",
      type: "array<string>",
      description:
        "即使允许规则匹配，也强制让匹配的主机经过网络审批。显式拒绝优先。获批的请求仍需接受 DNS 和私有地址检查。默认为空列表。",
    },
    {
      key: "network_proxy.allowed_domains",
      type: "array<string>",
      description:
        "受管网络代理启用时，管理员为沙箱命令网络设置的允许规则。这些规则不适用于网页搜索、apps 或 MCP 服务器。不要将此设置与 `network_proxy.domains` 同时使用。",
    },
    {
      key: "network_proxy.denied_domains",
      type: "array<string>",
      description:
        "列表形式的管理员拒绝规则，用于沙箱网络。不要将此设置与 `network_proxy.domains` 同时使用。",
    },
    {
      key: "network_proxy.managed_allowed_domains_only",
      type: "boolean",
      description:
        "当网络要求已启用且此项为 true 时，普通用户配置和按域名授予的审批不能扩展受管代理白名单。如果没有生效的、配置的或继承的允许条目，普通的受管命令没有任何允许的目标。只有拒绝规则而没有允许规则时，并不会因此允许访问互联网的其余部分。这并不覆盖所有工具或经批准的完整沙箱提权。",
    },
    {
      key: "network_proxy.unix_sockets",
      type: "map<string, allow | deny>",
      description:
        "管理员管理的 Unix 套接字白名单，用于 macOS 上的沙箱网络。路径必须是绝对路径。",
    },
    {
      key: "network_proxy.unix_sockets.<path>",
      type: "allow | deny",
      description:
        "在 macOS 上，`allow` 会将绝对 Unix 套接字路径添加到白名单；`deny` 则不会加入。启用允许所有 Unix 套接字后，`deny` 条目无法阻止套接字。",
    },
    {
      key: "network_proxy.allow_local_binding",
      type: "boolean",
      description:
        "允许沙箱网络进行更广泛的本地/私有网络访问。在受支持的 Codex Cloud 代理路径上，即使某个域名被允许，显式的 false 也可能阻止访问上游代理。仅当没有任何适用的要求、选中的网络配置（network profile）或代理特性设置提供值时，它才默认为 true。继承的 false 仍保持显式生效。受支持的更高优先级 Cloud 覆盖可以在不为 Local 放宽 Global 或添加域名允许条目的情况下更改它。请验证执行器支持情况。不要将此 Cloud 默认值应用于 Local。",
    },
    {
      key: "hooks",
      type: "table",
      description:
        "管理员强制执行的受管生命周期 hooks。需要提供受管 hook 目录，并使用与 `config.toml` 中内联 `[hooks]` 相同的事件 schema。",
    },
    {
      key: "hooks.managed_dir",
      type: "string (absolute path)",
      description:
        "macOS 和 Linux 上包含受管 hook 脚本的目录。在加载受管 hooks 之前，Codex 会验证该路径为绝对路径且存在。",
    },
    {
      key: "hooks.windows_managed_dir",
      type: "string (absolute path)",
      description:
        "Windows 上包含受管 hook 脚本的目录。在加载受管 hooks 之前，Codex 会验证该路径为绝对路径且存在。",
    },
    {
      key: "hooks.<Event>",
      type: "array<table>",
      description:
        "用于某个 hook 事件的匹配器组，例如 `PreModelRequest`、`PostModelRequest`、`PreToolUse`、`PermissionRequest`、`PostToolUse`、`PreCompact`、`PostCompact`、`SessionStart`、`SessionEnd`、`SubagentStart`、`SubagentStop`、`UserPromptSubmit` 或 `Stop`。",
    },
    {
      key: "hooks.<Event>[].hooks",
      type: "array<table>",
      description:
        "匹配器组的 hook 处理程序。支持命令和 MCP 工具 hooks；提示词和智能体 hook 处理程序会被解析但跳过。",
    },
    {
      key: "hooks.<Event>[].hooks[].async",
      type: "boolean",
      description:
        "在后台运行命令 hook，不延迟触发该操作的操作。默认为 `false`；`SessionEnd` 始终同步运行。请参阅[在后台运行 hooks](https://learn.chatgpt.com/docs/hooks#run-hooks-in-the-background)。",
    },
    {
      key: "hooks.<Event>[].hooks[].additionalContextLimit",
      type: "integer",
      description:
        "每个处理程序的大致 token 阈值，用于将过大的 `additionalContext` 保存到磁盘并向模型显示更短的预览。默认为 `2500`；`0` 会将完整上下文直接传给模型。请参阅[大型 hook 输出](https://learn.chatgpt.com/docs/hooks#large-hook-output)。",
    },
    {
      key: "hooks.<Event>[].hooks[].commandWindows",
      type: "string",
      description:
        "命令 hook 在 Windows 上专用的命令覆盖值。也接受 TOML 别名 `command_windows`。",
    },
    {
      key: "permissions.filesystem.deny_read",
      type: "array<string>",
      description:
        "管理员强制执行的禁止文件系统读取规则。条目可以是路径或 glob 模式，用户不能通过本地配置削弱这些规则。",
    },
    {
      key: "mcp_servers",
      type: "table",
      description:
        "允许启用的 MCP 服务器白名单。MCP 服务器要启用，其服务器名称（`<id>`）和身份都必须匹配。任何未列入白名单（或身份不匹配）的已配置 MCP 服务器都会被禁用。",
    },
    {
      key: "mcp_servers.<id>.identity",
      type: "table",
      description:
        "单个 MCP 服务器的身份规则。设置 `command`（stdio）或 `url`（streamable HTTP）之一。",
    },
    {
      key: "mcp_servers.<id>.identity.command",
      type: "string | table",
      description:
        "通过精确的命令字符串允许一个 MCP stdio 服务器，或使用匹配器表要求精确的可执行文件和有序的参数匹配器。字符串形式不会检查参数、`cwd`、`env` 或 `env_vars`。",
    },
    {
      key: "mcp_servers.<id>.identity.command.executable",
      type: "string",
      description:
        "stdio 服务器配置的 `command` 必须精确匹配的可执行文件。",
    },
    {
      key: "mcp_servers.<id>.identity.command.args",
      type: "array<table>",
      description:
        "stdio 服务器的有序参数匹配器。配置的参数列表长度必须相同，并且每个位置都必须匹配。命令匹配器不会检查 `cwd`、`env` 或 `env_vars`。",
    },
    {
      key: "mcp_servers.<id>.identity.command.args[].match",
      type: "exact | prefix | regex",
      description: "此参数位置的匹配操作。",
    },
    {
      key: "mcp_servers.<id>.identity.command.args[].value",
      type: "string",
      description: "`exact` 或 `prefix` 参数匹配器使用的值。",
    },
    {
      key: "mcp_servers.<id>.identity.command.args[].expression",
      type: "string",
      description:
        "`regex` 参数匹配器使用的正则表达式。表达式必须有效，并且匹配完整的参数值。",
    },
    {
      key: "mcp_servers.<id>.identity.url",
      type: "string | table",
      description:
        "通过精确的 URL 字符串允许一个 MCP streamable HTTP 服务器，或使用 `exact`、`prefix` 或 `regex` 值匹配器表。",
    },
    {
      key: "mcp_servers.<id>.identity.url.match",
      type: "exact | prefix | regex",
      description: "配置的 MCP 服务器 URL 的匹配操作。",
    },
    {
      key: "mcp_servers.<id>.identity.url.value",
      type: "string",
      description: "`exact` 或 `prefix` URL 匹配器使用的值。",
    },
    {
      key: "mcp_servers.<id>.identity.url.expression",
      type: "string",
      description:
        "`regex` URL 匹配器使用的正则表达式。表达式必须有效，并且匹配完整的 URL 值。",
    },
    {
      key: "plugins",
      type: "table",
      description:
        "按插件标识符索引的插件专属 MCP 服务器白名单。存在此表时，没有匹配的插件和服务器条目的插件捆绑服务器会被禁用。",
    },
    {
      key: "plugins.<plugin>.mcp_servers",
      type: "table",
      description:
        "单个插件所捆绑 MCP 服务器的白名单。插件服务器要求使用与顶层 `mcp_servers` 要求相同的精确身份和匹配器形式。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity",
      type: "table",
      description:
        "单个插件捆绑 MCP 服务器的身份规则。设置 `command`（stdio）或 `url`（streamable HTTP）之一。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.command",
      type: "string | table",
      description:
        "通过精确的命令字符串允许插件的 stdio MCP 服务器，或使用匹配器表要求精确的可执行文件和有序的参数匹配器。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.command.executable",
      type: "string",
      description:
        "插件捆绑的 stdio 服务器所配置命令必须精确匹配的可执行文件。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.command.args",
      type: "array<table>",
      description:
        "插件捆绑的 stdio 服务器的有序参数匹配器。配置的参数列表长度必须相同，并且每个位置都必须匹配。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.command.args[].match",
      type: "exact | prefix | regex",
      description: "此参数位置的匹配操作。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.command.args[].value",
      type: "string",
      description: "`exact` 或 `prefix` 参数匹配器使用的值。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.command.args[].expression",
      type: "string",
      description:
        "`regex` 参数匹配器使用的正则表达式。表达式必须匹配完整的参数值。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.url",
      type: "string | table",
      description:
        "通过精确的 URL 字符串允许插件的 streamable HTTP MCP 服务器，或使用 `exact`、`prefix` 或 `regex` 值匹配器表。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.url.match",
      type: "exact | prefix | regex",
      description: "插件捆绑的 MCP 服务器 URL 的匹配操作。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.url.value",
      type: "string",
      description: "`exact` 或 `prefix` URL 匹配器使用的值。",
    },
    {
      key: "plugins.<plugin>.mcp_servers.<server>.identity.url.expression",
      type: "string",
      description:
        "`regex` URL 匹配器使用的正则表达式。表达式必须匹配完整的 URL 值。",
    },
    {
      key: "marketplaces",
      type: "table",
      description:
        "插件市场（marketplace）来源的管理员要求。当 `restrict_to_allowed_sources` 为 `true` 时规则生效。",
    },
    {
      key: "marketplaces.restrict_to_allowed_sources",
      type: "boolean",
      description:
        "当为 `true` 时，在添加市场、安装插件、刷新和运行时加载时，要求配置的市场来源与 `allowed_sources` 匹配。OpenAI 精选的 Git 目录（包括 API 密钥目录）也必须匹配白名单。捆绑的和远程安装的工作区插件独立于该精选 Git 来源策略。",
    },
    {
      key: "marketplaces.allowed_sources",
      type: "table",
      description:
        "允许的市场来源，以管理员选择的规则名称为键。不同名称会跨要求层累积；相同名称下的字段使用正常的层优先级。",
    },
    {
      key: "marketplaces.allowed_sources.<name>",
      type: "table",
      description:
        "一条允许来源规则。要求合并后最终的 `source` 值决定 Codex 解释哪些同级字段。",
    },
    {
      key: "marketplaces.allowed_sources.<name>.source",
      type: "git | host_pattern | local",
      description:
        "市场来源匹配器类型。`git` 用于单个仓库，`host_pattern` 用于按正则表达式匹配 Git 主机，`local` 用于单个目录。",
    },
    {
      key: "marketplaces.allowed_sources.<name>.url",
      type: "string",
      description:
        '当 `source = "git"` 时必填的 Git 仓库 URL。在要求精确匹配仓库之前，Codex 会规范化配置的 URL 和允许的 URL。',
    },
    {
      key: "marketplaces.allowed_sources.<name>.ref",
      type: "string",
      description:
        "`git` 规则可选填的精确 Git ref。省略时，该规则允许匹配仓库的任意 ref。",
    },
    {
      key: "marketplaces.allowed_sources.<name>.host_pattern",
      type: "string",
      description:
        '当 `source = "host_pattern"` 时必填的正则表达式。Codex 会将其与从 HTTPS、SSH 或 SCP 风格 Git 来源中解析出的主机名的小写形式进行匹配。使用 `^` 和 `$` 要求匹配整个主机名。',
    },
    {
      key: "marketplaces.allowed_sources.<name>.path",
      type: "string (absolute path)",
      description:
        '当 `source = "local"` 时必填的本地市场目录。Codex 要求使用绝对路径，并在规范化后比较路径。',
    },
    {
      key: "apps",
      type: "table",
      description:
        "按应用标识符索引的受管应用要求。这些要求可以禁用某个应用，或约束单个工具的审批行为。",
    },
    {
      key: "apps.<id>.enabled",
      type: "boolean",
      description:
        "设置为 `false` 可禁用某个应用。合并多个要求来源时，已禁用的要求仍保持限制性。",
    },
    {
      key: "apps.<id>.tools.<tool>.approval_mode",
      type: "auto | prompt | writes | approve",
      description: "设置单个应用工具的受管审批模式。",
    },
    {
      key: "rules",
      type: "table",
      description:
        "管理员强制执行的命令规则，会与 `.rules` 文件合并。要求规则必须具有限制性。",
    },
    {
      key: "rules.prefix_rules",
      type: "array<table>",
      description:
        "强制执行的前缀规则列表。每条规则必须包含 `pattern` 和 `decision`。",
    },
    {
      key: "rules.prefix_rules[].pattern",
      type: "array<table>",
      description:
        "用模式 token 表示的命令前缀。每个 token 设置 `token` 或 `any_of` 之一。",
    },
    {
      key: "rules.prefix_rules[].pattern[].token",
      type: "string",
      description: "此位置上的单个字面量 token。",
    },
    {
      key: "rules.prefix_rules[].pattern[].any_of",
      type: "array<string>",
      description: "此位置上允许的备选 token 列表。",
    },
    {
      key: "rules.prefix_rules[].decision",
      type: "prompt | forbidden",
      description:
        "必填。要求规则只能设为提示或禁止（不能设为允许）。",
    },
    {
      key: "rules.prefix_rules[].justification",
      type: "string",
      description:
        "可选的非空理由，会显示在审批提示或拒绝消息中。",
    },
  ]}
  client:load
/>
