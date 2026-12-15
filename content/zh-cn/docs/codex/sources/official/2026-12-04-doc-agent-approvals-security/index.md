---
title: "Codex 文档：智能体审批与安全"
linkTitle: "审批与安全"
date: 2026-12-04
originalTitle: "Agent approvals & security"
sourceUrl: "https://learn.chatgpt.com/docs/agent-approvals-security"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT，包括 untrusted 策略迁移说明、安全监控面和网络隔离段落中的客户端名称；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：默认情况下 agent 运行时网络访问关闭；本地由操作系统强制执行的沙箱限制可触及范围（通常是当前工作区），再加上审批策略决定何时必须停下来询问用户。页面说明 `approval_policy = "untrusted"` 已停用并给出迁移方式，Auto 预设为 `--sandbox workspace-write --ask-for-approval on-request`，默认可写根目录下的 `.git`、`.agents`、`.codex`、`.aws` 保持只读。网络通过 `network_proxy` 的域名规则控制（allowlist 优先，`deny` 总是胜过 `allow`），`approvals_reviewer = "auto_review"` 可让 reviewer agent 先审查需审批的动作。操作系统层面 macOS 用 Seatbelt，Linux 默认用 `bwrap` 加 `seccomp`，并提到 Dev Containers 用法、GPT-6 Astra 的异步安全监控，以及默认关闭的 OpenTelemetry 导出。

**保留理由**：官方对 Codex 沙箱、审批策略、网络代理和自动审批审查的完整配置说明，是安全与运行环境两个维度的一手依据。

---

智能体审批与安全

Codex 帮助保护你的代码与数据，并降低滥用的风险。

本页介绍如何安全地使用 Codex，包括沙箱（sandboxing）、审批以及网络访问。如果你在寻找用于扫描已连接 GitHub 仓库的产品 Codex Security，请参阅 [Codex Security](https://learn.chatgpt.com/docs/security)。

默认情况下，智能体运行时网络访问处于关闭状态。在本地，Codex 使用由操作系统强制执行的沙箱（sandbox）来限制其可触及的范围（通常是当前工作区），再加上审批策略（approval policy），控制它在行动前何时必须停下来询问你。

有关沙箱在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中工作方式的高层说明，请参阅[沙箱](https://learn.chatgpt.com/docs/sandboxing)。更广泛的企业安全概览，请参阅 [Codex 安全白皮书](https://trust.openai.com/?itemUid=382f924d-54f3-43a8-a9df-c39e6c959958&source=click)。

## 从已停用的 `untrusted` 审批策略迁移

Codex 和 ChatGPT 不再支持 `approval_policy = "untrusted"`。这项已停用的设置可能会导致任一客户端无法启动。请从用户或项目配置、Profile 文件、启动脚本和托管默认值中将其移除。对于交互式的只读使用：

```toml
sandbox_mode = "read-only"
approval_policy = "on-request"
```

或者运行 `codex --sandbox read-only --ask-for-approval on-request`。

使用 `on-request` 时，沙箱允许的命令无需审批即可运行、读取可访问的文件，并在启用时使用网络访问。

若要保留更严格的命令审批规则，请省略显式的 `approval_policy`，并在用户级 `~/.codex/config.toml` 中添加项目条目：

```toml
[projects."/path/to/project"]
trust_level = "untrusted"
```

这样除非执行策略（execution-policy）规则允许，否则命令都需要审批。这也会禁用项目本地配置。显式设置 `on-request` 会覆盖由项目推导出的策略；托管的 `allowed_approval_policies` 必须包含 `untrusted` 才允许这样做。

## 沙箱与审批

具有本地计算机访问权限的 Work Cloud 有独立的本地和云端执行策略：

- **云端执行：** Work Cloud 容器沿用现有的 Work Cloud 策略。
- **本地执行：** 本地执行要求约束已连接的计算机。MDM 和旧版受管设备要求优先于 Agent Security，Agent Security 优先于设备的系统要求文件。

对于具有本地访问权限的 Work 以及 dots，启用托管策略时，受支持的 Global 策略适用于共享的云端编排器。Work Cloud 容器和 dots 云端计算机使用各自的执行配置和要求。请分别测试本地和云端控制。把包括审批和网页搜索在内的编排器控制项保留在 Global 中。在可用时使用专用的 Allowed approval policies 和 Allowed web search modes 控件，其他受支持字段使用 TOML。在把 Codex 示例应用于具有本地计算机访问权限的 Work Cloud 之前，请查看[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)，了解字段列表和执行范围。

在桌面端、网页端和移动端之间切换不会授予对另一台计算机的访问权限。在启用同步或扩大访问范围之前，请审阅 Agent Security 基线，并在每个执行环境中分别测试一个允许的操作和一个被阻止的操作。参见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

Codex 的安全控制来自协同工作的两个层面：

- **沙箱模式（sandbox mode）**：Codex 在执行模型生成的命令时技术上能做什么（例如可以在哪里写入，以及是否能访问网络）。
- **审批策略（approval policy）**：Codex 在执行某项操作前何时必须询问你（例如离开沙箱、使用网络，或运行受信任集合之外的命令）。

Codex 根据运行位置使用不同的沙箱模式：

- **[Codex Cloud (Legacy)](https://learn.chatgpt.com/docs/environments/cloud-environment)（旧版）**：在 OpenAI 管理的隔离容器中运行，防止访问你的主机系统或无关数据。采用两阶段运行时模型：设置阶段在智能体阶段之前运行，可以访问网络以安装指定依赖；随后智能体阶段默认离线运行，除非你为该环境启用互联网访问。为云端环境配置的密钥仅在设置阶段可用，并在智能体阶段开始前移除。
- **当前 Codex Cloud**：有关任务与设置期间凭据如何处理，请参阅[环境变量与网络密钥](https://learn.chatgpt.com/docs/environments/cloud-environments#environment-variables-and-secrets)。
- **Codex CLI / IDE 扩展**：由操作系统级机制强制执行沙箱策略。默认包括无网络访问，写入权限仅限于当前活动工作区。你可以根据风险承受能力配置沙箱、审批策略和网络设置。

在 `Auto` 预设中（例如 `--sandbox workspace-write --ask-for-approval on-request`），Codex 可以在工作目录中自动读取文件、进行编辑并运行命令。

Codex 在编辑工作区之外的文件或运行需要网络访问的命令时会请求审批。如果你想在不做改动的情况下聊天或规划，请使用 `/permissions` 命令切换到 `read-only` 模式。

Codex 也可以为声明有副作用的 app（连接器）工具调用请求审批，即使该操作不是 shell 命令或文件更改。当工具声明了破坏性标注（destructive annotation）时，破坏性的 app/MCP 工具调用始终需要审批（除非该工具声明了读取标注，读取标注优先）。

## 安全监控与暂停的任务

GPT-6 Astra 在 Codex 和 ChatGPT 中包含安全监控。监控异步运行，如果检测到可能不安全的模型行为，可以暂停任务。暂停通知可能在触发它的活动之后才到达；监控不能替代沙箱、权限或对结果的审查。

如果任务被暂停，请阅读通知并在可查看时查看调查结果。只有在确认任务可以安全继续后才能恢复。如果通知称任务已结束或未提供恢复选项，则无法从该界面恢复。

| GPT-6 Astra 界面与数据控制 | 调查结果与恢复 |
| -------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 具备调查结果和恢复流程的 Codex 与 ChatGPT 客户端，不包含此处列出的数据控制 | 恢复前查看调查结果。 |
| Codex CLI 与移动端 | 完整调查结果和恢复功能不可用。任务结束。 |
| 零数据保留、Modified Abuse Monitoring 或非美国数据存储驻留 | 完整调查结果和恢复功能不可用。任务结束。 |

安全监控评估任务期间的模型行为。[自动审批审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)在需要审批的各个操作运行之前对其进行评估。经自动审批审查批准的操作，仍可能属于之后被监控暂停的任务。

## 网络访问<ElevatedRiskBadge class="ml-2"></ElevatedRiskBadge>

关于当前 Codex Cloud 的网络设置，请参阅[连接服务](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)。对于 Codex Cloud (Legacy)，请参阅[智能体互联网访问](https://learn.chatgpt.com/docs/cloud/internet-access)以启用完整互联网访问或域名允许列表。

对于 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展，默认的 `workspace-write` 沙箱模式会保持网络访问关闭，除非你在配置中启用它：

```toml
[sandbox_workspace_write]
network_access = true
```

### 网络隔离

在受支持的托管 Codex Cloud 执行路径上，Agent Security 要求会约束命令网络访问。Codex Cloud 环境的互联网设置单独适用。Agent Security 中允许的域名不能覆盖云环境互联网设置中的限制。这些命令网络控制本身不会禁用托管的网页搜索、apps 或 MCP。ChatGPT Cloud 有单独的能力权限，不继承这些 Agent Security 要求。

托管命令允许列表适用于使用托管代理的命令。在策略允许完整的沙箱升级（sandbox escalation）且获得批准的情况下，该执行可以绕过命令代理。窄范围的网络授权与完整的沙箱升级不同。请为预期的边界配置强制执行的审批和沙箱要求，并测试普通命令和升级后的命令。参见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-network-access-requirements)。

网络访问通过目的地规则控制，这些规则适用于命令生成的脚本、程序和子进程。当命令网络访问已启用时，开启 `network_proxy` 功能可将该流量限制在你配置的网络策略内。仅添加域名规则本身并不会启用该代理。

```toml
[features.network_proxy]
enabled = true
domains = { "api.openai.com" = "allow", "example.com" = "deny" }
```

对于一次性 CLI 会话，如果只需切换开关，可使用布尔简写；如果还要设置策略选项，则使用表形式：

```bash
codex \
  -c 'features.network_proxy=true' \
  -c 'sandbox_workspace_write.network_access=true'

codex \
  -c 'features.network_proxy.enabled=true' \
  -c 'features.network_proxy.domains={ "api.openai.com" = "allow", "example.com" = "deny" }' \
  -c 'sandbox_workspace_write.network_access=true'
```

该功能改变的是已启用网络访问的执行方式；它本身不会授予网络访问。将 `sandbox_workspace_write.network_access` 与 `workspace-write` 配置配合使用，决定命令是否拥有网络访问：

- 网络关闭 + `network_proxy` 开启：网络保持关闭，该功能不起作用。
- 网络开启 + `network_proxy` 关闭：网络保持开启，具有不受限制的直接出站访问。
- 网络开启 + `network_proxy` 开启：网络保持开启，出站流量受所配置的网络策略约束。

代理功能同样适用于[权限配置文件](https://learn.chatgpt.com/docs/permissions#network-permissions)。配置文件的 `network.enabled = true` 授予命令网络访问，而 `features.network_proxy = true` 则激活对该配置文件域名规则的强制执行：

```toml
default_permissions = "project-edit"

[features]
network_proxy = true

[permissions.project-edit]
extends = ":workspace"

[permissions.project-edit.network]
enabled = true

[permissions.project-edit.network.domains]
"api.openai.com" = "allow"
```

如果在此示例中省略代理功能，命令将拥有直接网络访问，`api.openai.com` 允许规则不会限制其目的地。

管理员托管的 `experimental_network` 要求与用户功能开关相互独立。它们可以在没有 `features.network_proxy` 的情况下配置并启动沙箱化网络，但当活动沙箱保持网络关闭时，它们不会开启网络访问。有关管理员侧的 `requirements.toml` 形态，请参阅[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-network-access-requirements)。

#### 网络策略

域名规则以允许列表优先：

- 精确主机仅匹配其自身。
- `*.example.com` 匹配 `api.example.com` 等子域名，但不匹配 `example.com`。
- `**.example.com` 同时匹配根域和子域名。
- 全局 `*` 允许规则匹配任何未被拒绝的公共主机。请将 `*` 视为广泛的网络访问，在条件允许时优先使用限定范围的规则。
- `deny` 总是胜过 `allow`，且全局 `*` 仅对允许规则有效。

#### 本地和私有目的地

默认情况下，`allow_local_binding = false` 会阻止环回、链路本地和私有目的地：

- 特定例外：当命令需要访问某个本地目标时，添加精确的本地 IP 字面量或 `localhost` 允许规则。
- 更广的访问：仅当你明确希望获得更广泛的本地/私有访问范围时，才设置 `allow_local_binding = true`。
- 通配符：通配符规则不算作显式的本地例外。
- 解析后的地址：解析为本地/私有 IP 的主机名即使匹配允许列表，仍会被阻止。

#### DNS 重绑定防护

在允许某个主机名之前，Codex 会执行尽力而为的 DNS 和 IP 分类检查：

- 失败或超时的查询会被阻止。
- 解析为非公共地址的主机名会被阻止。
- 该检查降低了 DNS 重绑定风险，但并未消除它。要完全防止重绑定，需要通过传输层固定已解析的 IP。

如果威胁模型包含恶意 DNS，还应在更低层强制执行出站控制。

#### 危险设置

有两个设置会故意扩大信任边界：

- `dangerously_allow_non_loopback_proxy = true` 可以将代理监听器暴露到环回之外。
- `dangerously_allow_all_unix_sockets = true` 会绕过 Unix 套接字允许列表。

仅在受到严格控制的环境中使用它们。启用 Unix 套接字代理时，即使请求了非环回绑定，监听器仍仅限环回，因此沙箱化网络不会成为通往本地守护进程的远程桥接。

`network_proxy` 默认关闭。启用它时：

| 设置 | 默认值 | 行为 |
| -------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`                              | `false` | 仅当命令网络访问已开启时才启动沙箱化网络。 |
| `domains`                              | 未设置 | 使用允许列表行为，因此在添加 `allow` 规则之前不允许任何外部目的地。支持精确主机、限定范围的通配符以及全局 `*` 允许规则；`deny` 总是获胜。 |
| `unix_sockets`                         | 未设置 | 在添加显式 `allow` 规则之前，不允许任何 Unix 套接字目的地。 |
| `allow_local_binding`                  | `false` | 阻止本地和私有网络目的地，除非你添加精确的本地 IP 字面量或 `localhost` 允许规则，或明确选择更广泛的本地/私有访问。 |
| `enable_socks5`                        | `true`  | 在策略允许时提供 SOCKS5 支持。 |
| `enable_socks5_udp`                    | `true`  | 在 SOCKS5 可用时允许通过 SOCKS5 使用 UDP。 |
| `allow_upstream_proxy`                 | `true`  | 让沙箱化网络遵循环境中的上游代理。 |
| `dangerously_allow_non_loopback_proxy` | `false` | 将监听器端点保持在环回上，除非你故意将其暴露到 localhost 之外。 |
| `dangerously_allow_all_unix_sockets`   | `false` | 使 Unix 套接字访问保持基于允许列表，除非你故意绕过该保护。 |

### 命令网络代理之外的流量

网络代理过滤在本地命令沙箱内运行的脚本、程序和子进程。它不过滤网页搜索、app 或连接器工具调用、MCP 服务器连接、浏览器或 Computer Use 活动、Codex 云任务，也不过滤客户端的模型和认证请求。这些界面使用单独的服务连接、功能设置、工作区策略或环境控制。

浏览器工具在访问某个来源之前，会单独检查托管网络拒绝列表和排他性允许列表。浏览器来源策略可以进一步限制站点访问、上传、下载和开发者工具。参见[托管浏览器控制](https://learn.chatgpt.com/docs/enterprise/managed-configuration#control-browser-and-computer-use)。

对于托管用户，将命令网络策略与 `allowed_web_search_modes`、已批准的 `mcp_servers`，以及针对 apps、插件、浏览器或 Computer Use 的功能要求等控制结合起来。参见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

你也可以在不为生成的命令授予完整网络访问的情况下控制[网页搜索工具](https://platform.openai.com/docs/guides/tools-web-search)。Codex 默认使用网页搜索缓存来访问结果。缓存是由 OpenAI 维护的网页搜索结果索引，因此 cached 模式返回预索引结果，而不是获取实时页面。这降低了暴露于任意实时内容中的提示注入的风险。请将网页结果视为不受信任。如果你使用 `--yolo` 或其他[完全访问沙箱设置](#common-sandbox-and-approval-combinations)，网页搜索默认使用实时结果。使用 `--search` 或设置 `web_search = "live"` 允许实时浏览，或将其设为 `"disabled"` 关闭该工具：

```toml
web_search = "cached"  # default
# web_search = "disabled"
# web_search = "live"  # same as --search
```

当外部网页访问应由搜索索引把关时，请设置 `web_search = "indexed"`。在 Codex 中启用网络访问或网页搜索时要谨慎。提示注入可能导致智能体获取并遵循不受信任的指令。
## 默认值与建议

- 启动时，Codex 检测该文件夹是否受版本控制，并建议：
  - 受版本控制的文件夹：`Auto`（工作区写入 + 按需审批）
  - 非版本控制的文件夹：`read-only`
- 根据你的设置，Codex 也可能以 `read-only` 启动，直到你显式信任工作目录（例如通过引导提示或 `/permissions`）。
- 工作区包含当前目录以及 `/tmp` 等临时目录。使用 `/status` 命令查看工作区中包含哪些目录。
- 要接受默认值，运行 `codex`。
- 你可以显式设置这些值：
  - `codex --sandbox workspace-write --ask-for-approval on-request`
  - `codex --sandbox read-only --ask-for-approval on-request`

### 可写根目录中的受保护路径

在默认的 `workspace-write` 沙箱策略中，可写根目录仍包含受保护路径：

- `<writable_root>/.git` 无论以目录还是文件形式出现，都受保护为只读。
- 如果 `<writable_root>/.git` 是一个指针文件（`gitdir: ...`），解析后的 Git 目录路径同样受保护为只读。
- `<writable_root>/.agents` 作为目录存在时受保护为只读。
- `<writable_root>/.codex` 作为目录存在时受保护为只读。
- `<writable_root>/.aws` 作为目录存在时受保护为只读。
- 保护是递归的，因此这些路径下的所有内容均为只读。

### 无需审批提示运行

你可以使用 `--ask-for-approval never` 或简写 `-a never` 禁用审批提示。

此选项适用于所有 `--sandbox` 模式，因此你仍可控制 Codex 的自主程度。Codex 会在你设定的约束范围内尽力而为。

如果你需要 Codex 在无需审批提示的情况下读取文件、进行编辑并运行带网络访问的命令，请使用 `--sandbox danger-full-access`（或 `--dangerously-bypass-approvals-and-sandbox` 标志）。这样做之前要谨慎。

折中方案是，`approval_policy = { granular = { ... } }` 让你可以让特定审批提示类别保持交互式，同时自动拒绝其他类别。granular 策略涵盖沙箱审批、execpolicy 规则提示、MCP 提示、`request_permissions` 提示以及技能脚本审批。

### 自动审批审查

默认情况下，审批请求会转交给你：

```toml
approvals_reviewer = "user"
```

自动审查适用于审批为交互式的情况，例如 `approval_policy = "on-request"` 或 granular 审批策略。设置 `approvals_reviewer = "auto_review"` 可将符合条件的审批请求在 Codex 运行该操作之前先经由审查智能体（reviewer agent）处理。

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
```

有关完整的审查者生命周期、触发条件、配置优先级和失败行为，请参阅[自动审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)。

审查者仅评估已经需要审批的操作，例如沙箱升级、需要审批的网络请求、`request_permissions` 提示，或需要审批的 app 和 MCP 工具调用。命令规则也可以要求审查在沙箱内进行。

审查者策略会检查数据外泄、凭据探测、持续性安全削弱以及破坏性操作。低风险和中风险操作在策略允许时可以继续。策略拒绝关键风险（critical-risk）操作。高风险操作需要足够的用户授权且没有匹配的拒绝规则。提示构建、审查会话和解析失败时按失败关闭（fail closed）处理。超时会单独呈现，但该操作仍不会运行。

要在本地或整个组织中替换该策略，请参阅[自动审查配置](https://learn.chatgpt.com/docs/sandboxing/auto-review#configuration)。

在 ChatGPT 桌面应用中，这些审查显示为 Auto-review 项，状态包括 Reviewing、Approved、Denied、Aborted 或 Timed out 等。它们还可以包含所审查请求的风险等级和用户授权评估。

自动审查会使用额外的模型调用，因此可能增加 Codex 用量。管理员可以通过 `allowed_approvals_reviewers` 对其进行约束。

### 常见沙箱与审批组合

| 意图                         | 标志 / 配置                                                                                                                      | 效果                                                                                                                                           |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 自动（预设）                  | *无需标志*，或 `--sandbox workspace-write --ask-for-approval on-request`                                                      | Codex 可以在工作区中读取文件、进行编辑并运行命令。编辑工作区之外或访问网络时，Codex 需要审批。 |
| 安全的只读浏览        | `--sandbox read-only --ask-for-approval on-request`                                                                                 | Codex 可以在只读沙箱内读取文件并运行命令。沙箱外的操作可能需要审批。                            |
| 只读非交互（CI） | `--sandbox read-only --ask-for-approval never`                                                                                      | Codex 可以在只读沙箱内读取文件并运行命令；它从不请求审批。                                                  |
| 自动审查模式               | `--sandbox workspace-write --ask-for-approval on-request -c approvals_reviewer=auto_review` 或 `approvals_reviewer = "auto_review"` | 沙箱边界与标准 on-request 模式相同，但符合条件的审批请求由自动审查处理，而不是呈现给用户。  |
| 危险完全访问          | `--dangerously-bypass-approvals-and-sandbox`（别名：`--yolo`）                                                                      | <ElevatedRiskBadge /> 无沙箱；无审批 _（不推荐）_                                                                               |

对于非交互运行，使用 `codex exec --sandbox workspace-write`。

#### `config.toml` 中的配置

有关更广泛的配置流程，请参阅[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)、[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced#approval-policies-and-sandbox-modes)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

```toml
# Interactive approvals with a read-only sandbox
approval_policy = "on-request"
sandbox_mode    = "read-only"
allow_login_shell = false # optional hardening: disallow login shells for shell-based tools

# Optional: Allow network in workspace-write mode
[sandbox_workspace_write]
network_access = true

# Optional: granular approval policy
# approval_policy = { granular = {
#   sandbox_approval = true,
#   rules = true,
#   mcp_elicitations = true,
#   request_permissions = false,
#   skill_approval = false
# } }
```

你也可以将预设保存为[Profile 文件](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles)，然后通过 `codex --profile profile-name` 选择它们：

```toml
# ~/.codex/full_auto.config.toml
approval_policy = "on-request"
sandbox_mode    = "workspace-write"
```

```toml
# ~/.codex/readonly_quiet.config.toml
approval_policy = "never"
sandbox_mode    = "read-only"
```

### 在本地测试沙箱

要查看命令在 Codex 沙箱下运行时的效果，请使用以下 Codex CLI 命令：

```bash
# macOS
codex sandbox macos [--permissions-profile <name>] [--log-denials] [COMMAND]...
# Linux
codex sandbox linux [--permissions-profile <name>] [COMMAND]...
# Windows
codex sandbox windows [--permissions-profile <name>] [COMMAND]...
```

`sandbox` 命令也可以作为 `codex debug` 使用，平台辅助命令有别名（例如 `codex sandbox seatbelt` 和 `codex sandbox landlock`）。

## 操作系统级沙箱

Codex 根据操作系统不同以不同方式强制执行沙箱：

- **macOS** 使用 Seatbelt 策略，并通过 `sandbox-exec` 运行命令，使用与你所选 `--sandbox` 模式对应的配置文件（`-p`）。当受限的读取访问启用平台默认值时，Codex 会附加一份精选的 macOS 平台策略（而不是广泛允许 `/System`），以保持常见工具的兼容性。
- **Linux** 默认使用 `bwrap` 加 `seccomp`。
- **Windows** 支持 [MXC](https://learn.chatgpt.com/docs/windows/windows-sandbox#windows-sandbox)，并以 `elevated` 和 `unelevated` 作为旧版回退。在 [Windows Subsystem for Linux 2 (WSL2)](https://learn.chatgpt.com/docs/windows/wsl) 中，Codex 使用 Linux 沙箱实现。WSL1 在 Codex `0.114` 之前受支持；从 `0.115` 开始，Linux 沙箱迁移到 `bwrap`，因此不再支持 WSL1。

如果你在 Windows 上使用 Codex IDE 扩展，它直接支持 WSL2。在 VS Code 设置中设置以下内容，以便在 WSL2 可用时始终让智能体留在 WSL2 内：

```json
{
  "chatgpt.runCodexInWindowsSubsystemForLinux": true
}
```

这确保了即使宿主机操作系统是 Windows，IDE 扩展也会在命令、审批和文件系统访问方面继承 Linux 沙箱语义。在 [WSL 指南](https://learn.chatgpt.com/docs/windows/wsl)中了解更多。

在 Windows 上运行时，如果设备和策略支持 MXC，优先使用 MXC，并在 `config.toml` 中设置：

```toml
[features]
prefer_mxc = true
```

在 `windows.sandbox` 中保留一个被允许的旧版实现作为回退。有关配置和兼容性限制，请参阅 [Windows 设置指南](https://learn.chatgpt.com/docs/windows/windows-sandbox#enable-mxc)。

当你在 Docker 等容器化环境中运行 Linux 时，如果宿主机或容器配置阻止了 Codex 所需的命名空间、setuid `bwrap` 或 `seccomp` 操作，沙箱可能无法工作。

在这种情况下，请配置 Docker 容器以提供所需的隔离，然后在容器内使用 `--sandbox danger-full-access`（或 `--dangerously-bypass-approvals-and-sandbox` 标志）运行 `codex`。

### 在 Dev Containers 中运行 Codex

如果你的宿主机无法直接运行 Linux 沙箱，或者你的组织已统一采用容器化开发，请使用 Dev Containers 运行 Codex，让 Docker 提供外层隔离边界。这适用于 Visual Studio Code Dev Containers 及兼容工具。

Dev Containers 提供大量保护，但并不能防止所有攻击。如果你在容器内使用 `--sandbox danger-full-access` 或 `--dangerously-bypass-approvals-and-sandbox` 运行 Codex，恶意项目可以外泄 devcontainer 内可访问的任何内容，包括 Codex 凭据。仅在受信任的仓库中使用此模式，并像对待任何其他高权限环境一样监控 Codex 活动。

在容器内，选择以下模式之一：

- 如果 Dev Container 配置文件授予了 `bwrap` 创建内部沙箱所需的能力，则保持 Codex 的 Linux 沙箱启用。
- 如果容器就是你预期的安全边界，请在容器内使用 `--sandbox danger-full-access` 运行 Codex，这样 Codex 就不会尝试创建第二层沙箱。
## 版本控制

Codex 在版本控制工作流中表现最佳：

- 在功能分支上工作，并在委派前保持 `git status` 干净。这使 Codex 的补丁更易于隔离和回退。
- 优先使用基于补丁的工作流（例如 `git diff`/`git apply`），而不是直接编辑受跟踪的文件。频繁提交，以便可以小步回滚。
- 像对待任何其他 PR 一样对待 Codex 的建议：运行针对性的验证、审查 diff，并在提交信息中记录决策以便审计。

## 监控与遥测

Codex 支持通过 OpenTelemetry（OTel）进行可选启用的监控（opt-in monitoring），帮助团队审计使用情况、调查问题并满足合规要求，同时不削弱本地安全默认值。遥测默认关闭；请在配置中显式启用。

### 概述

- Codex 默认关闭 OTel 导出，以保持本地运行自包含。
- 启用后，Codex 会发出结构化日志事件，涵盖聊天、API 请求、SSE/WebSocket 流活动、用户提示（默认脱敏）、工具审批决策和工具结果。
- Codex 为导出的事件标记 `service.name`（来源标识）、CLI 版本和环境标签，以区分 dev/staging/prod 流量。

### 启用 OTel（可选启用）

在 Codex 配置（通常为 `~/.codex/config.toml`）中添加 `[otel]` 块，选择导出器以及是否记录提示文本。

```toml
[otel]
environment = "staging"   # dev | staging | prod
exporter = "none"          # none | otlp-http | otlp-grpc
log_user_prompt = false     # redact prompt text unless policy allows
```

- `exporter = "none"` 使插桩保持活动，但不向任何地方发送数据。
- 要将事件发送到你自己的收集器，请选择以下之一：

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

Codex 会批量处理事件并在关闭时刷新。Codex 仅导出由其 OTel 模块产生的遥测数据。

### 事件类别

代表性的事件类型包括：

- `codex.conversation_starts`（模型、推理设置、沙箱/审批策略）
- `codex.api_request`（尝试、状态/成功、持续时间和错误详情）
- `codex.sse_event`（流事件类型、成功/失败、持续时间，以及 `response.completed` 上的 token 计数）
- `codex.websocket_request` 和 `codex.websocket_event`（请求持续时间，以及每条消息的类型/成功/错误）
- `codex.user_prompt`（长度；除非显式启用，否则内容脱敏）
- `codex.tool_decision`（批准/拒绝，来源：配置 vs. 用户）
- `codex.tool_result`（持续时间、成功、输出片段）

相关的 OTel 指标（计数器加持续时间直方图对）包括 `codex.api_request`、`codex.sse_event`、`codex.websocket.request`、`codex.websocket.event` 和 `codex.tool.call`（以及对应的 `.duration_ms` 仪器）。

完整的事件目录和配置参考，请参阅 [GitHub 上的 Codex 配置文档](https://github.com/openai/codex/blob/main/docs/config.md#otel)。

### 安全与隐私指引

- 除非策略明确允许存储提示内容，否则保持 `log_user_prompt = false`。提示可能包含源代码和敏感数据。
- 仅将遥测路由到你控制的收集器；按照合规要求应用保留期限和访问控制。
- 将工具参数和输出视为敏感信息。尽可能在收集器或 SIEM 处进行脱敏。
- 如果你不希望 Codex 在 `CODEX_HOME` 下保存会话记录，请检查本地数据保留设置（例如 `history.persistence` / `history.max_bytes`）。参见[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced#history-persistence)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。
- 如果你在关闭网络访问的情况下运行 CLI，OTel 导出无法到达你的收集器。要导出，请在 `workspace-write` 模式下为 OTel 端点允许网络访问，或从 Codex cloud 导出并将收集器域名加入你的批准列表。
- 定期检查事件中的审批/沙箱变更和意外的工具执行。

OTel 是可选功能，旨在补充而非替代上文所述的沙箱和审批保护。

## 托管配置

企业管理员可以在[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)中为其工作区配置 Codex 安全设置。有关设置和策略详情，请参阅该页面。
