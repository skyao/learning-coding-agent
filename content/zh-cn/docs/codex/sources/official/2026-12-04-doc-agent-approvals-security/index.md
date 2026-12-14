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
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：默认情况下 agent 运行时网络访问关闭；本地由操作系统强制执行的沙箱限制可触及范围（通常是当前工作区），再加上审批策略决定何时必须停下来询问用户。页面说明 `approval_policy = "untrusted"` 已停用并给出迁移方式，Auto 预设为 `--sandbox workspace-write --ask-for-approval on-request`，默认可写根目录下的 `.git`、`.agents`、`.codex`、`.aws` 保持只读。网络通过 `network_proxy` 的域名规则控制（allowlist 优先，`deny` 总是胜过 `allow`），`approvals_reviewer = "auto_review"` 可让 reviewer agent 先审查需审批的动作。操作系统层面 macOS 用 Seatbelt，Linux 默认用 `bwrap` 加 `seccomp`，并提到 Dev Containers 用法、GPT-6 Astra 的异步安全监控，以及默认关闭的 OpenTelemetry 导出。

**保留理由**：官方对 Codex 沙箱、审批策略、网络代理和自动审批审查的完整配置说明，是安全与运行环境两个维度的一手依据。

---

Agent 审批与安全

Codex 帮助保护你的代码和数据，并降低被误用的风险。

本页介绍如何安全地运行 Codex，包括沙箱、审批和网络访问。如果你要找的是用于扫描已连接 GitHub 仓库的产品 Codex Security，见 [Codex Security](https://learn.chatgpt.com/docs/security)。

默认情况下，agent 在关闭网络访问的状态下运行。在本地，Codex 使用由操作系统强制执行的沙箱来限制它能触及的范围（通常是当前工作区），再加上一套审批策略，决定它何时必须停下来征求你的同意再行动。

关于沙箱在 ChatGPT 桌面应用、Codex CLI 和 IDE 扩展中如何工作的高层说明，见[沙箱](https://learn.chatgpt.com/docs/sandboxing)。更广泛的企业安全概览见 [Codex 安全白皮书](https://trust.openai.com/?itemUid=382f924d-54f3-43a8-a9df-c39e6c959958&source=click)。

## 从已停用的 `untrusted` 审批策略迁移

Codex 和 ChatGPT Work 不再支持 `approval_policy = "untrusted"`。这个已停用的设置可能导致任一客户端无法启动。请从用户或项目配置、profile 文件、启动脚本和托管默认值中移除它。对于交互式的只读使用：

```toml
sandbox_mode = "read-only"
approval_policy = "on-request"
```

或者运行 `codex --sandbox read-only --ask-for-approval on-request`。

使用 `on-request` 时，沙箱允许的命令无需审批即可运行、读取可访问的文件，并在网络已启用时使用网络访问。

要保留更严格的命令审批规则，省略显式的 `approval_policy`，并在用户级 `~/.codex/config.toml` 中添加一个项目条目：

```toml
[projects."/path/to/project"]
trust_level = "untrusted"
```

这样命令就需要审批，除非某条执行策略规则允许它们。这也会禁用项目本地配置。显式设置 `on-request` 会覆盖由项目派生的策略；托管的 `allowed_approval_policies` 必须包含 `untrusted` 才能允许它。

## 沙箱与审批

带 Work Cloud 的本地计算机访问有彼此独立的本地和云端执行策略：

- **云端执行**：Work 云容器使用现有的 Work Cloud 策略。
- **本地执行**：本地执行要求管辖已连接的计算机。MDM 和旧版受管设备要求的优先级高于 Agent Security，后者又高于设备的系统要求文件。

对于带本地访问权限的 Work 和 dots，在启用托管策略时，受支持的 Global 策略作用于共享的云编排器。Work 云容器和 dots 云计算机使用各自的执行配置和要求。请分别测试本地和云端控制。把审批和网页搜索等编排器控制留在 Global 中。在可用的地方使用专门的 Allowed approval policies 和 Allowed web search modes 控制，其他受支持字段使用 TOML。在把 Codex 的示例应用到带 Work Cloud 的 Local computer access 之前，先查阅[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)中的字段列表和执行范围。

在桌面、Web 和移动端之间切换，并不会获得访问另一台计算机的权限。在启用同步或扩大访问范围之前，请通读 Agent Security 基线，并在每个执行环境中测试一个被允许和一个被阻止的操作。见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

Codex 的安全控制来自协同工作的两层：

- **沙箱模式**：Codex 在执行模型生成的命令时在技术上能做什么（例如可以写到哪里、能否访问网络）。
- **审批策略**：Codex 在执行某个操作之前何时必须询问你（例如离开沙箱、使用网络，或运行受信任集合之外的命令）。

Codex 根据运行位置使用不同的沙箱模式：

- **[Codex Cloud（旧版）](https://learn.chatgpt.com/docs/environments/cloud-environment)**：在 OpenAI 管理的隔离容器中运行，防止访问你的主机系统或无关数据。采用两阶段运行时模型：setup 在 agent 阶段之前运行，可以访问网络以安装指定的依赖；随后 agent 阶段默认离线运行，除非你为该环境启用互联网访问。为云环境配置的密钥只在 setup 期间可用，并在 agent 阶段开始前移除。
- **当前 Codex Cloud**：关于 setup 和任务期间如何处理凭据，见[环境变量与网络密钥](https://learn.chatgpt.com/docs/environments/cloud-environments#environment-variables-and-secrets)。
- **Codex CLI / IDE 扩展**：由操作系统级机制强制执行沙箱策略。默认包括无网络访问，写权限限于当前工作区。你可以根据自己的风险承受能力配置沙箱、审批策略和网络设置。

在 `Auto` 预设下（例如 `--sandbox workspace-write --ask-for-approval on-request`），Codex 可以在工作目录中自动读取文件、进行编辑并运行命令。

Codex 在编辑工作区之外的文件，或运行需要网络访问的命令时会请求审批。如果你想在不做改动的情况下聊天或规划，用 `/permissions` 命令切换到 `read-only` 模式。

对于声明有副作用的 app（连接器）工具调用，即使该操作不是 shell 命令或文件改动，Codex 也可以请求审批。当工具声明了破坏性注解时，破坏性的 app/MCP 工具调用始终需要审批（除非工具声明了读注解，后者优先）。

## 安全监控与暂停的任务

GPT-6 Astra 在 Codex 和 ChatGPT Work 中包含安全监控。监控异步运行，如果检测到可能不安全的模型行为，可以暂停任务。暂停可能在触发它的活动之后才到达；监控不能替代沙箱、权限或对结果的审查。

如果任务被暂停，请阅读通知，并在有调查结果时查看它们。只有在确认任务可以安全继续后才恢复。如果通知说任务已经结束，或没有提供恢复选项，你就无法从该界面恢复。

| GPT-6 Astra 界面与数据控制 | 调查结果与恢复 |
| --- | --- |
| 具备调查结果与恢复流程、且未启用此处所列数据控制的 Codex 和 ChatGPT Work 客户端 | 恢复前查看调查结果。 |
| Codex CLI 与移动端 | 无法提供完整的调查结果与恢复。任务结束。 |
| 零数据保留、Modified Abuse Monitoring，或非美国数据存储驻留 | 无法提供完整的调查结果与恢复。任务结束。 |

安全监控评估任务期间模型的行为。[自动审批审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)在这些操作运行之前评估已经需要审批的单个操作。经自动审批审查批准的操作，仍可能属于一个之后被监控暂停的任务。

## 网络访问<ElevatedRiskBadge class="ml-2"></ElevatedRiskBadge>

关于当前 Codex Cloud 的网络设置，见[连接服务](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)。对于 Codex Cloud（旧版），见 [agent 的互联网访问](https://learn.chatgpt.com/docs/cloud/internet-access)以启用完整的互联网访问或域名允许列表。

对于 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展，默认的 `workspace-write` 沙箱模式会保持网络访问关闭，除非你在配置中启用它：

```toml
[sandbox_workspace_write]
network_access = true
```

### 网络隔离

在受支持的托管 Codex Cloud 执行路径上，Agent Security 要求会约束命令的网络访问。Codex Cloud 环境的互联网设置另行生效。Agent Security 中允许的域名不会覆盖 Cloud 环境互联网设置中的限制。这些命令网络控制本身并不会禁用托管的网页搜索、app 或 MCP。ChatGPT Work Cloud 有独立的能力权限，不继承这些 Agent Security 要求。

托管的命令允许列表应用于通过托管代理的命令。在策略允许完整的沙箱升级且该升级已获批准的情况下，该执行可以绕过命令代理。窄范围的网络授权不同于完整的沙箱升级。请为预期的边界配置强制的审批和沙箱要求，并同时测试普通命令和升级后的命令。见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-network-access-requirements)。

网络访问通过目的地规则控制，这些规则应用于命令派生的脚本、程序和子进程。当命令的网络访问已经启用时，打开 `network_proxy` 功能，可将这些流量限制在你配置的网络策略内。添加域名规则本身并不会启用代理。

```toml
[features.network_proxy]
enabled = true
domains = { "api.openai.com" = "allow", "example.com" = "deny" }
```

对于一次性的 CLI 会话，当你只需要开关时使用布尔简写，当你还要设置策略选项时使用表形式：

```bash
codex \
  -c 'features.network_proxy=true' \
  -c 'sandbox_workspace_write.network_access=true'

codex \
  -c 'features.network_proxy.enabled=true' \
  -c 'features.network_proxy.domains={ "api.openai.com" = "allow", "example.com" = "deny" }' \
  -c 'sandbox_workspace_write.network_access=true'
```

该功能改变的是已启用的网络访问如何被执行；它本身并不授予网络访问。配合 `workspace-write` 配置使用 `sandbox_workspace_write.network_access`，决定命令到底有没有网络访问：

- 网络关闭 + `network_proxy` 开启：网络保持关闭，该功能不起作用。
- 网络开启 + `network_proxy` 关闭：网络保持开启，出站访问不受限制地直接放行。
- 网络开启 + `network_proxy` 开启：网络保持开启，出站流量受配置的网络策略约束。

代理功能也适用于[权限配置档案](https://learn.chatgpt.com/docs/permissions#network-permissions)。profile 的 `network.enabled = true` 授予命令网络访问，而 `features.network_proxy = true` 激活对该 profile 域名规则的强制执行：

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

如果在这个示例中省略代理功能，命令将拥有直接网络访问，`api.openai.com` 的允许规则不会限制它们的目的地。

管理员托管的 `experimental_network` 要求与用户侧的功能开关相互独立。它们无需 `features.network_proxy` 即可配置并启动沙箱化网络，但当活动沙箱保持网络关闭时，它们不会打开网络访问。管理员侧的 `requirements.toml` 形态见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-network-access-requirements)。

#### 网络策略

域名规则以允许列表优先：

- 精确主机只匹配自身。
- `*.example.com` 匹配 `api.example.com` 这类子域，但不匹配 `example.com`。
- `**.example.com` 同时匹配顶点域和子域。
- 全局 `*` 允许规则匹配任何未被拒绝的公共主机。把 `*` 视为广泛的网络访问，能限定范围时就优先使用限定规则。
- `deny` 始终胜过 `allow`，全局 `*` 只对允许规则有效。

#### 本地与私有目的地

默认情况下，`allow_local_binding = false` 会阻止回环、链路本地和私有目的地：

- 特定例外：当某个命令需要一个本地目标时，添加一条精确的本地 IP 字面量或 `localhost` 允许规则。
- 更宽的范围：只有在你确实想要更广的本地/私有可达范围时，才设置 `allow_local_binding = true`。
- 通配符：通配符规则不算作显式的本地例外。
- 已解析地址：解析到本地/私有 IP 的主机名即使匹配允许列表，也仍会被阻止。

#### DNS 重绑定防护

在允许某个主机名之前，Codex 会执行尽力而为的 DNS 和 IP 分类检查：

- 失败或超时的查询会被阻止。
- 解析到非公共地址的主机名会被阻止。
- 该检查降低 DNS 重绑定风险，但并不能消除它。要完全防止重绑定，需要在传输层固定已解析的 IP。

如果恶意 DNS 在考虑范围内，也要在更底层实施出站控制。

#### 危险设置

有两个设置会刻意放宽信任边界：

- `dangerously_allow_non_loopback_proxy = true` 可以让代理监听器暴露到回环之外。
- `dangerously_allow_all_unix_sockets = true` 会绕过 Unix socket 允许列表。

只在严格受控的环境中使用它们。启用 Unix socket 代理时，即使请求了非回环绑定，监听器也保持仅限回环，因此沙箱化网络不会变成通往本地守护进程的远程桥梁。

`network_proxy` 默认关闭。启用它时：

| 设置 | 默认值 | 行为 |
| --- | --- | --- |
| `enabled` | `false` | 仅在命令网络访问已开启时启动沙箱化网络。 |
| `domains` | 未设置 | 采用允许列表行为，因此在添加 `allow` 规则之前不允许任何外部目的地。支持精确主机、限定通配符和全局 `*` 允许规则；`deny` 始终胜出。 |
| `unix_sockets` | 未设置 | 在添加显式 `allow` 规则之前，不允许任何 Unix socket 目的地。 |
| `allow_local_binding` | `false` | 阻止本地和私有网络目的地，除非你添加精确的本地 IP 字面量或 `localhost` 允许规则，或显式选择更广的本地/私有访问。 |
| `enable_socks5` | `true` | 在策略允许时提供 SOCKS5 支持。 |
| `enable_socks5_udp` | `true` | 在 SOCKS5 可用时允许通过 SOCKS5 传输 UDP。 |
| `allow_upstream_proxy` | `true` | 让沙箱化网络遵循环境中的上游代理。 |
| `dangerously_allow_non_loopback_proxy` | `false` | 让监听端点保持在回环上，除非你刻意将其暴露到 localhost 之外。 |
| `dangerously_allow_all_unix_sockets` | `false` | 让 Unix socket 访问保持基于允许列表，除非你刻意绕过该保护。 |

### 命令网络代理之外的流量

网络代理只过滤在本地命令沙箱内运行的脚本、程序和子进程。它不过滤网页搜索、app 或连接器工具调用、MCP 服务器连接、浏览器或 Computer Use 活动、Codex 云任务，也不过滤客户端的模型与认证请求。这些界面使用各自独立的服务连接、功能设置、工作区策略或环境控制。

浏览器工具在访问某个源之前，会单独检查托管的网络拒绝规则和排他性允许列表。浏览器源策略可以进一步限制站点访问、上传、下载和开发者工具。见[托管浏览器控制](https://learn.chatgpt.com/docs/enterprise/managed-configuration#control-browser-and-computer-use)。

对于托管用户，可以把命令网络策略与 `allowed_web_search_modes`、已批准的 `mcp_servers`，以及针对 app、插件、浏览器或 Computer Use 的功能要求等控制结合起来。见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

你也可以在不给派生命令完整网络访问的情况下控制[网页搜索工具](https://platform.openai.com/docs/guides/tools-web-search)。Codex 默认使用网页搜索缓存来获取结果。该缓存是由 OpenAI 维护的网页结果索引，因此缓存模式返回预先索引的结果，而不是抓取实时页面。这减少了对来自任意实时内容的提示词注入的暴露。把网页结果视为不可信。如果你使用 `--yolo` 或其他[完全访问的沙箱设置](#common-sandbox-and-approval-combinations)，网页搜索默认使用实时结果。使用 `--search` 或设置 `web_search = "live"` 允许实时浏览，或把它设为 `"disabled"` 关闭该工具：

```toml
web_search = "cached"  # default
# web_search = "disabled"
# web_search = "live"  # same as --search
```

当外部网页访问应由搜索索引把关时，设置 `web_search = "indexed"`。在 Codex 中启用网络访问或网页搜索时要小心。提示词注入可能导致 agent 抓取并遵循不可信的指令。

## 默认值与建议

- 启动时，Codex 会检测该文件夹是否受版本控制，并建议：
  - 受版本控制的文件夹：`Auto`（工作区写入 + on-request 审批）
  - 不受版本控制的文件夹：`read-only`
- 视你的设置而定，Codex 也可能以 `read-only` 启动，直到你显式信任工作目录（例如通过引导提示或 `/permissions`）。
- 工作区包括当前目录和 `/tmp` 这类临时目录。用 `/status` 命令查看工作区中包含哪些目录。
- 要接受默认值，运行 `codex`。
- 你可以显式设置：
  - `codex --sandbox workspace-write --ask-for-approval on-request`
  - `codex --sandbox read-only --ask-for-approval on-request`

### 可写根目录中的受保护路径

在默认的 `workspace-write` 沙箱策略中，可写根目录仍包含受保护的路径：

- `<writable_root>/.git` 无论是目录还是文件，都受保护为只读。
- 如果 `<writable_root>/.git` 是指针文件（`gitdir: ...`），解析出的 Git 目录路径也受保护为只读。
- `<writable_root>/.agents` 作为目录存在时，受保护为只读。
- `<writable_root>/.codex` 作为目录存在时，受保护为只读。
- `<writable_root>/.aws` 作为目录存在时，受保护为只读。
- 保护是递归的，因此这些路径下的所有内容都是只读的。

### 无审批提示运行

你可以用 `--ask-for-approval never` 或 `-a never`（简写）禁用审批提示。

该选项适用于所有 `--sandbox` 模式，因此你仍然掌控 Codex 的自主程度。Codex 会在你设定的约束内尽力而为。

如果你需要 Codex 在无审批提示的情况下读取文件、进行编辑、运行命令并访问网络，使用 `--sandbox danger-full-access`（或 `--dangerously-bypass-approvals-and-sandbox` 标志）。这样做之前请谨慎。

作为折中，`approval_policy = { granular = { ... } }` 让你保留特定类别的审批提示为交互式，而自动拒绝其他类别。granular 策略涵盖沙箱审批、execpolicy 规则提示、MCP 提示、`request_permissions` 提示和技能脚本审批。

### 自动审批审查

默认情况下，审批请求会转给你：

```toml
approvals_reviewer = "user"
```

自动审查在审批为交互式时适用，例如 `approval_policy = "on-request"` 或 granular 审批策略。设置 `approvals_reviewer = "auto_review"`，让符合条件的审批请求在 Codex 执行操作之前先经过一个审查智能体。

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
```

关于完整的审查生命周期、触发条件、配置优先级和失败行为，见[自动审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)。

审查者只评估已经需要审批的操作，例如沙箱升级、需要审批的网络请求、`request_permissions` 提示，或需要审批的 app 与 MCP 工具调用。命令规则也可以要求在沙箱内进行审查。

审查者策略检查数据外泄、凭据探测、持续性的安全削弱和破坏性操作。低风险和中等风险的操作在策略允许时可以继续。策略拒绝严重风险的操作。高风险操作需要足够的用户授权，且没有匹配的拒绝规则。提示词构建、审查会话和解析的失败都按失败关闭处理。超时会单独呈现，但该操作仍然不会运行。

要在本地或整个组织替换该策略，见[自动审查配置](https://learn.chatgpt.com/docs/sandboxing/auto-review#configuration)。

在 ChatGPT 桌面应用中，这些审查以 Auto-review 条目呈现，状态包括 Reviewing、Approved、Denied、Aborted 或 Timed out。它们还可能包含所审查请求的风险等级和用户授权评估。

自动审查会使用额外的模型调用，因此可能增加 Codex 的用量。管理员可以用 `allowed_approvals_reviewers` 加以限制。

### 常见的沙箱与审批组合

| 意图 | 标志 / 配置 | 效果 |
| --- | --- | --- |
| Auto（预设） | _无需标志_ 或 `--sandbox workspace-write --ask-for-approval on-request` | Codex 可以在工作区中读取文件、进行编辑、运行命令。编辑工作区之外或访问网络需要审批。 |
| 安全的只读浏览 | `--sandbox read-only --ask-for-approval on-request` | Codex 可以在只读沙箱内读取文件、运行命令。沙箱之外的操作可能需要审批。 |
| 只读非交互（CI） | `--sandbox read-only --ask-for-approval never` | Codex 可以在只读沙箱内读取文件、运行命令；从不请求审批。 |
| 自动审查模式 | `--sandbox workspace-write --ask-for-approval on-request -c approvals_reviewer=auto_review` 或 `approvals_reviewer = "auto_review"` | 沙箱边界与标准 on-request 模式相同，但符合条件的审批请求由自动审查处理，而不是呈现给用户。 |
| 危险的完全访问 | `--dangerously-bypass-approvals-and-sandbox`（别名：`--yolo`） | <ElevatedRiskBadge /> 无沙箱；无审批 _（不推荐）_ |

对于非交互运行，使用 `codex exec --sandbox workspace-write`。

#### `config.toml` 中的配置

关于更全面的配置流程，见[配置基础](https://learn.chatgpt.com/docs/config-file/config-basic)、[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced#approval-policies-and-sandbox-modes)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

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

你也可以把预设保存为 [profile 文件](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles)，然后用 `codex --profile profile-name` 选择它们：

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

要查看命令在 Codex 沙箱下运行会发生什么，使用这些 Codex CLI 命令：

```bash
# macOS
codex sandbox macos [--permissions-profile <name>] [--log-denials] [COMMAND]...
# Linux
codex sandbox linux [--permissions-profile <name>] [COMMAND]...
# Windows
codex sandbox windows [--permissions-profile <name>] [COMMAND]...
```

`sandbox` 命令也可以作为 `codex debug` 使用，各平台助手还有别名（例如 `codex sandbox seatbelt` 和 `codex sandbox landlock`）。

## 操作系统级沙箱

Codex 根据你的操作系统以不同方式强制执行沙箱：

- **macOS** 使用 Seatbelt 策略，并用 `sandbox-exec` 配合与所选 `--sandbox` 模式对应的 profile（`-p`）来运行命令。当受限的读访问启用平台默认值时，Codex 会追加一套精选的 macOS 平台策略（而不是宽泛地允许 `/System`），以保持常见工具的兼容性。
- **Linux** 默认使用 `bwrap` 加 `seccomp`。
- **Windows** 支持 [MXC](https://learn.chatgpt.com/docs/windows/windows-sandbox#windows-sandbox)，并以 `elevated` 和 `unelevated` 作为旧版回退。在 [Windows Subsystem for Linux 2（WSL2）](https://learn.chatgpt.com/docs/windows/wsl) 中，Codex 使用 Linux 沙箱实现。WSL1 在 Codex `0.114` 之前受支持；从 `0.115` 起，Linux 沙箱改为 `bwrap`，因此不再支持 WSL1。

如果你在 Windows 上使用 Codex IDE 扩展，它直接支持 WSL2。在 VS Code 设置中配置以下内容，让 agent 在 WSL2 可用时始终待在 WSL2 中：

```json
{
  "chatgpt.runCodexInWindowsSubsystemForLinux": true
}
```

这样即使宿主操作系统是 Windows，IDE 扩展在命令、审批和文件系统访问方面也继承 Linux 沙箱语义。更多内容见 [WSL 指南](https://learn.chatgpt.com/docs/windows/wsl)。

在 Windows 上运行时，如果设备和策略支持，优先使用 MXC，在 `config.toml` 中设置：

```toml
[features]
prefer_mxc = true
```

在 `windows.sandbox` 中保留一个允许的旧版实现作为回退。配置和兼容性限制见 [Windows 设置指南](https://learn.chatgpt.com/docs/windows/windows-sandbox#enable-mxc)。

当你在 Docker 这类容器化环境中运行 Linux 时，如果宿主或容器配置阻止了 Codex 所需的命名空间、setuid `bwrap` 或 `seccomp` 操作，沙箱可能无法工作。

在这种情况下，请配置你的 Docker 容器以提供所需的隔离，然后在容器内用 `--sandbox danger-full-access`（或 `--dangerously-bypass-approvals-and-sandbox` 标志）运行 `codex`。

### 在 Dev Containers 中运行 Codex

如果你的宿主无法直接运行 Linux 沙箱，或者你的组织已经统一采用容器化开发，可以用 Dev Containers 运行 Codex，让 Docker 提供外层隔离边界。这适用于 Visual Studio Code Dev Containers 及兼容工具。

Devcontainers 提供大量保护，但并不能防止所有攻击。如果你在容器内用 `--sandbox danger-full-access` 或 `--dangerously-bypass-approvals-and-sandbox` 运行 Codex，恶意项目可以外泄 devcontainer 内可用的任何内容，包括 Codex 凭据。只在受信任的仓库中使用这一模式，并像对待任何其他高权限环境一样监控 Codex 活动。

在容器内，选择以下模式之一：

- 如果 Dev Container profile 授予了 `bwrap` 创建内层沙箱所需的能力，保留 Codex 的 Linux 沙箱启用。
- 如果容器就是你预期的安全边界，在容器内用 `--sandbox danger-full-access` 运行 Codex，这样 Codex 就不会再尝试创建第二层沙箱。

## 版本控制

Codex 与版本控制工作流配合最好：

- 在功能分支上工作，并在委派之前保持 `git status` 干净。这让 Codex 的补丁更容易隔离和回退。
- 优先使用基于补丁的工作流（例如 `git diff`/`git apply`），而不是直接编辑受跟踪的文件。频繁提交，以便小步回滚。
- 像对待任何其他 PR 一样对待 Codex 的建议：运行有针对性的验证、审查 diff，并在提交信息中记录决策以便审计。

## 监控与遥测

Codex 支持通过 OpenTelemetry（OTel）选择性启用监控，帮助团队审计用量、调查问题并满足合规要求，而不会削弱本地的安全默认值。遥测默认关闭；请在配置中显式启用。

### 概览

- Codex 默认关闭 OTel 导出，以保持本地运行自包含。
- 启用后，Codex 会发出结构化日志事件，覆盖对话、API 请求、SSE/WebSocket 流活动、用户提示词（默认脱敏）、工具审批决定和工具结果。
- Codex 会为导出的事件打上 `service.name`（来源）、CLI 版本和环境标签，以区分 dev/staging/prod 流量。

### 启用 OTel（选择性加入）

在 Codex 配置（通常是 `~/.codex/config.toml`）中添加一个 `[otel]` 块，选择 exporter 以及是否记录提示词文本。

```toml
[otel]
environment = "staging"   # dev | staging | prod
exporter = "none"          # none | otlp-http | otlp-grpc
log_user_prompt = false     # redact prompt text unless policy allows
```

- `exporter = "none"` 保持埋点活动，但不向任何地方发送数据。
- 要把事件发送到你自己的收集器，选择以下之一：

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

Codex 会批量处理事件，并在关闭时刷写。Codex 只导出由其 OTel 模块产生的遥测数据。

### 事件类别

代表性的事件类型包括：

- `codex.conversation_starts`（模型、推理设置、沙箱/审批策略）
- `codex.api_request`（尝试、状态/成功、持续时间、错误详情）
- `codex.sse_event`（流事件类型、成功/失败、持续时间，以及 `response.completed` 上的 token 计数）
- `codex.websocket_request` 与 `codex.websocket_event`（请求持续时间，以及每条消息的类型/成功/错误）
- `codex.user_prompt`（长度；除非显式启用，内容脱敏）
- `codex.tool_decision`（批准/拒绝，来源：配置还是用户）
- `codex.tool_result`（持续时间、成功、输出片段）

相关的 OTel 指标（计数器加持续时间直方图对）包括 `codex.api_request`、`codex.sse_event`、`codex.websocket.request`、`codex.websocket.event` 和 `codex.tool.call`（以及对应的 `.duration_ms` 工具）。

完整的事件目录和配置参考见 [GitHub 上的 Codex 配置文档](https://github.com/openai/codex/blob/main/docs/config.md#otel)。

### 安全与隐私建议

- 保持 `log_user_prompt = false`，除非策略明确允许存储提示词内容。提示词可能包含源代码和敏感数据。
- 只把遥测路由到你控制的收集器；应用符合你合规要求的保留期限和访问控制。
- 把工具参数和输出视为敏感数据。尽可能在收集器或 SIEM 处脱敏。
- 如果你不希望 Codex 把会话转录保存在 `CODEX_HOME` 下，检查本地数据保留设置（例如 `history.persistence` / `history.max_bytes`）。见[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced#history-persistence)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。
- 如果在关闭网络访问的情况下运行 CLI，OTel 导出无法到达你的收集器。要导出，请在 `workspace-write` 模式下为 OTel 端点允许网络访问，或从 Codex 云导出并把收集器域名加入你的批准列表。
- 定期检查事件，留意审批/沙箱变更和意外的工具执行。

OTel 是可选项，设计上用于补充而非替代上文所述的沙箱和审批保护。

## 托管配置

企业管理员可以在[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)中为其工作区配置 Codex 安全设置。设置和策略细节见该页面。
