---
title: "深入 Codex 沙箱"
linkTitle: "深入 Codex 沙箱"
date: 2026-11-18
originalTitle: "Inside the Codex sandbox"
sourceUrl: "https://openai.com/index/inside-the-codex-sandbox/"
author: "Michael Bolin"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境, Agent 循环, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。已翻译。

**内容摘要**：Michael Bolin 说明 Codex 如何在用户机器上运行命令并让用户控制文件系统和网络限制，这属于 OpenAI 纵深防御做法的一部分。内置 :workspace 权限配置允许在工作区写入但保持 .git 和 .codex 只读，允许广泛读取，并默认禁用网络；文中也指出这仍有局限，例如恶意代码可能被注入 node_modules。Codex 不采用虚拟机或容器，而是用各平台的沙箱机制约束用户现有环境中的命令，并通过统一 API 暴露，harness 以此执行 exec_command 工具调用。文章介绍了在 config.toml 的 [permissions] 下定义权限配置、分层配置与 managed requirements、codex sandbox 命令和给 MCP server 套沙箱的示例，以及共享的 codex-network-proxy（HTTP 和 SOCKS5）。实现部分分述 macOS 的 Seatbelt（sandbox-exec）、Linux 的 bubblewrap 加 seccomp-bpf，以及 Windows 正在迁移到 Microsoft 的 MXC 库，以解决需要管理员权限、ACL 操作慢和主机持久状态等问题。

**保留理由**：官方对当前 Codex 沙箱设计、配置与跨平台实现的最完整说明，并交代了 Windows 沙箱改用 MXC 的最新方向。

---

深入 Codex 沙箱

Codex 如何在你的机器上以你可控制的限制运行命令。

作者：Michael Bolin，技术团队成员

在 OpenAI，我们在保护智能体方面采取[纵深防御（defense in depth）](https://en.wikipedia.org/wiki/Defense_in_depth_(computing))的做法。我们在训练和对齐上的投入是这项工作的根基，同时我们也在智能体 harness [Codex](https://github.com/openai/codex) 中实现功能，提供额外的保护。由于 Codex 最常做（也可能最有风险）的事情之一是在你的电脑上运行命令，我们构建了 *Codex 沙箱（Codex sandbox）*，让 Codex 能在你现有的环境中、在你控制的文件系统和网络限制内工作。

[沙箱（sandbox）](https://en.wikipedia.org/wiki/Sandbox_(computer_security))限制程序运行时可访问的内容。对于整理照片的任务，你可以配置 Codex 沙箱，让命令能读取和修改 `~/Pictures` 中的文件，同时阻止网络访问以防上传。对于代码审查，你可以允许访问在线文档，同时保持源文件只读。用户通过[*权限配置（permission profiles）*](https://learn.chatgpt.com/docs/permissions)配置 Codex 沙箱，它定义了一个 Codex 会话的文件系统和网络限制。

本文将先谈 Codex 沙箱默认值背后的权衡，然后解释沙箱的设计以及 harness 如何用它来运行命令。我们会展示终端用户和企业如何按需调整其权限，开发者如何在自己的工具中复用沙箱。最后，我们会考察这些限制在 macOS、Linux 和 Windows 上如何强制执行。

## 选择沙箱边界

在 Codex 中，我们的理念是为沙箱设定保守的默认值，同时仍能支持有意义的工作。例如，以 Git 仓库为工作区根目录时，内置的 `:workspace` 权限配置：

- **允许在工作区内写入，同时保持** `.git` **和** `.codex` **等目录只读。** 这让 Codex 无需为每一次更改都请求许可就能编辑源代码，同时防止直接改动 `.codex/config.toml` 或 `.git/hooks` 下的 Git 钩子。
- **允许广泛的文件系统读取，但受用户现有操作系统权限的约束。** 编译器、运行时和构建工具依赖仓库之外的 SDK、库和配置。把读取限制在工作区内会破坏许多日常流程。代价是机器上其他位置的敏感文件也可能保持可读（例如含 API 密钥的配置文件）。
- **禁用网络访问。** 这阻止向外部服务直接上传，包括企图外泄命令能读到的数据。它同时也阻止了下载依赖等合法操作，这些操作需要额外授权。

这些限制阻止了一大类不良行为，但有害操作仍有可能发生。例如，智能体可以把恶意代码注入本地安装的包，如 `node_modules/prettier`。这种更改可能不会出现在 `git status` 中，因为 `node_modules` 常被 Git 忽略。如果用户的编辑器在保存时运行那份 Prettier 副本，仅仅保存一个文件就可能在 Codex 沙箱之外执行恶意代码。这就是我们采取纵深防御的原因：沙箱限制命令能访问什么，而训练和对齐帮助模型按用户意图使用这些访问权限。

关于如何调整沙箱权限并在企业环境中将其与其他保护措施结合，见 [Codex 安全手册](https://learn.chatgpt.com/docs/enterprise/security-cookbook)。

## 设计沙箱

虚拟机和[容器](https://opencontainers.org/)是两种流行的沙箱机制，但我们在 Codex 沙箱上采取不同的做法。Codex 不把计算搬到单独的环境来提供隔离，而是用各平台的沙箱设施约束用户现有环境中运行的命令。

对许多开发者来说，笔记本电脑是他们可以随意改动的定制开发环境。要在 Docker 容器里复现这个环境可能要花不少功夫，而有些工作流仍依赖在宿主机上运行的工具。

例如，设想在 Mac 上用 Codex 开发 iOS 应用。如果你决定把 Codex 放进 Docker 里运行来做沙箱，Codex 就无法运行由原生 Mac 可执行文件组成的 iOS 构建工具链，也无法启动 iPhone 模拟器来运行代码。基于 Docker 的工作流可以把构建和模拟器操作委托给 Mac 宿主机，但这些操作会在容器的沙箱之外执行，需要各自的限制。对 Codex 而言，我们更愿意把事情保持简单：大力投入操作系统专属的沙箱，让 Codex 能在最适合手头任务的环境中运行。

harness 通过一套跨 macOS、Windows 和 Linux 的通用 API 暴露这些操作系统专属的沙箱机制。这个 API 接收一个命令和一个权限配置。如果权限配置允许有限的网络访问，调用方必须提供网络代理来执行这些限制：

#### Python

```
# This is a simplified version of the actual API.
def spawn_command_under_sandbox(
    program_and_args: list[str],
    cwd: Path,
    env: dict[str, str],
    permission_profile: PermissionProfile,
    network_proxy: NetworkProxy | None,
) -> Child:
```

这个函数在沙箱中启动进程，并返回 harness 可用来等待其结束的 `Child` 句柄。每个子进程继承其父进程的沙箱约束，因此这些限制适用于该命令发起的整个进程树，甚至适用于比原进程存活更久的后代进程。

下图展示这些部件如何从配置到运行一条沙箱中的命令组合起来。后续各节将逐一解释每个阶段。

![流程图：配置和托管要求定义会话权限配置；Codex harness 在 macOS、Linux 或 Windows 上于平台专属的沙箱限制下启动命令。子进程继承这些限制，可选的网络代理执行域名规则。](images/img-01-657dc2.webp)

## harness 如何利用沙箱

正如[拆解 Codex 智能体循环](https://openai.com/index/unrolling-the-codex-agent-loop/)一文所解释的，Codex harness 负责执行模型生成的工具调用。对于编码任务，最常用的工具是*shell 工具*，它运行命令的方式与用户在 Bash 这类交互式 shell 中操作相似。这里我们考察[一次性](https://github.com/openai/codex/blob/60947e234156ac12bdb7fba2477d3965f166bd34/codex-rs/core/src/tools/handlers/unified_exec/exec_command.rs#L483-L512)[`exec_command`](https://github.com/openai/codex/blob/60947e234156ac12bdb7fba2477d3965f166bd34/codex-rs/core/src/tools/handlers/unified_exec/exec_command.rs#L483-L512)[shell 工具](https://github.com/openai/codex/blob/60947e234156ac12bdb7fba2477d3965f166bd34/codex-rs/core/src/tools/handlers/unified_exec/exec_command.rs#L483-L512)，以说明 harness 如何借助沙箱实现所需的保护。

这是 Codex harness *不使用沙箱*时处理 `exec_command` 工具调用的简化版本：

#### Python

```
# Illustrative implementation of the exec_command tool call.

class ExecCommandToolCall:
    cmd: str
    workdir: str | None = None
    shell: str | None = None
    login: bool = True
    timeout_ms: int = 10_000

def perform_exec_command(tool_call: ExecCommandToolCall):
    program_and_args = [
        tool_call.shell or os.environ.get("SHELL") or "/bin/sh",
        "-lc" if tool_call.login else "-c",
        tool_call.cmd,
    ]
    child = subprocess.Popen(
        program_and_args,
        # workdir defaults to the turn's cwd, assumed here to be the process cwd.
        cwd=Path(tool_call.workdir or ".").absolute(),
        stdout=subprocess.PIPE,
        stderr=subprocess.STDOUT,
    )
    output, exit_code = collect_output(child, timeout_ms=tool_call.timeout_ms)
    return {"output": output, "exit_code": exit_code}
```

为了让命令进入沙箱，harness 把对 `subprocess.Popen()` 的调用替换为 `spawn_command_under_sandbox()`。harness 提供权限配置，并在需要时提供网络代理：

#### Python

```
# Honoring the exec_command tool call while enforcing sandbox constraints.

def perform_exec_command_with_sandboxing(
    tool_call: ExecCommandToolCall,
    permission_profile: PermissionProfile,
    network_proxy: NetworkProxy | None,
):
    # ...build program_and_args as in the previous example...
    child = spawn_command_under_sandbox(
        program_and_args=program_and_args,
        cwd=Path(tool_call.workdir or ".").absolute(),
        env=os.environ.copy(),
        permission_profile=permission_profile,
        network_proxy=network_proxy,
    )
    output, exit_code = collect_output(child, timeout_ms=tool_call.timeout_ms)
    return {"output": output, "exit_code": exit_code}
```

`exec_command` 工具还允许模型为单条命令请求不同的权限，但由 harness 决定是否批准该请求：

#### Python

```
class ExecCommandToolCall:
    # ...command-related fields...

    # Per-command sandbox override. Defaults to "use_default".
    sandbox_permissions: Literal[
        "use_default",
        "with_additional_permissions",
        "require_escalated",
    ] = "use_default"

    # User-facing approval question; only for "require_escalated".
    justification: str | None = None

    # Expand network or filesystem access; only for "with_additional_permissions".
    # AdditionalPermissions supports fine-grained options.
    additional_permissions: AdditionalPermissions | None = None
```

指定 `use_default` 时，harness 使用该 turn 的默认沙箱配置。`with_additional_permissions` 请求在沙箱内扩大访问，而 `require_escalated` 请求在沙箱之外执行。harness 在执行命令前根据用户偏好评估该请求。（例如，Codex 可能直接询问用户，也可能把请求转给[自动审查（auto-review）](https://learn.chatgpt.com/docs/sandboxing/auto-review)。）如果执行被授权，Codex 会把相应的 `permission_profile` 和 `network_proxy` 连同原 `ExecCommandToolCall` 中的命令参数传给 `perform_exec_command_with_sandboxing()`。

shell 工具是 `spawn_command_under_sandbox()` 的主要使用者，harness 也把它的沙箱基础设施复用于读取和修改本地文件等操作。这种复用不限于 harness 内部：`codex sandbox` 命令让你能把沙箱中的命令执行整合进自己的工具，后文会看到。接下来我们看权限配置如何定义。

## 配置沙箱

具名权限配置让你能在多个项目间复用相同的文件系统和网络限制。你可以在 `config.toml` 的 `[permissions]` 下定义自己的配置。例如，下面定义了一个名为 `dev` 的配置，它[继承](https://learn.chatgpt.com/docs/permissions#extend-a-profile)内置的 `:workspace` 配置：

#### TOML

```
# Use the dev profile by default.
default_permissions = "dev"

[permissions.dev]
# This is displayed when /permissions is run in the Codex CLI.
description = "Development with extra read-only protections."

# A profile can be derived from an existing profile.
# Profiles starting with ":" are provided by Codex.
extends = ":workspace"

[permissions.dev.filesystem]
"~/build-cache" = "write"

[permissions.dev.filesystem.":workspace_roots"]
".devcontainer" = "read"
".vscode" = "read"
"**/*.env" = "deny"
"secrets" = "deny"
```

`dev` 配置增加了对 `~/build-cache` 的写入权限，并对工作区中的文件施加额外限制。文件系统条目可以授予只读访问（`read`）、授予读写访问（`write`），或完全阻止访问（`deny`）。

`:workspace_roots` 表让你为相对于项目工作区根目录的路径定义规则。默认情况下，Codex CLI 以其工作目录作为唯一的工作区根，而 ChatGPT 桌面应用使用项目的源文件夹。Codex 把每条规则应用到每个根上，因此 `dev` 中的 `.vscode` 条目会让每个根下的 `.vscode` 目录只读。

除了自身规则，`dev` 还从 `:workspace` 继承以下保护：

#### TOML

```
[permissions.":workspace".filesystem.":workspace_roots"]
".agents" = "read"
".aws" = "read"
".codex" = "read"
".git" = "read"
```

### 网络权限

在 Codex 中为沙箱配置网络，大致有三种选择：

- 禁用所有网络访问（`:workspace` 配置的默认值）
- 启用完整的直接网络访问（`:danger-full-access` 配置的默认值）
- 把网络访问限制到代理，由代理根据权限配置决定放行什么

要让 `dev` 获得直接网络访问，在 `config.toml` 顶层设置 `permissions.dev.network.enabled = true`。在网络代理禁用时，这会授予完整的网络访问。

要把 `dev` 限制到一组域名，请启用网络代理并配置其域名规则：

#### TOML

```
[permissions.dev.network]
enabled = true

[permissions.dev.network.domains]
"*.openai.com" = "allow"
# Allow requests to local services by hostname or by IPv4/IPv6 loopback address.
"localhost" = "allow"
"127.0.0.1" = "allow"
"::1" = "allow"
"evil.example" = "deny"

[features]
# If neither local config nor managed requirements enable the proxy,
# this profile allows direct network access; domain rules are not enforced.
network_proxy = true
```

域名规则支持精确名称和通配符模式，显式的 deny 规则优先于 allow 规则。对其他域名的请求需要批准或被阻止，如下文「网络代理」所述。

### 分层配置与强制执行限制

个人用户可以配置适用于所有项目的默认值，并针对某个受信任的项目覆盖它们。企业管理员可能还想为用户配置默认值，并限制用户能更改哪些设置。Codex 通过分层配置和托管要求同时支持这两者。

如[配置优先级](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence)所述，Codex 合并多个 `config.toml` 文件中的设置。表会递归合并，值冲突时优先级高的来源胜出。数组则整体替换。

这就是权限配置对文件系统路径和网络域名使用表的原因。团队可以在自己的配置中增加或覆盖单个条目，并自动继承组织基础配置中其他所有条目的更改：

#### TOML

```
[permissions.dev.filesystem.":workspace_roots"]
".idea" = "read"

[permissions.dev.network.domains]
"example.com" = "allow"
```

管理员还可以通过 `requirements.toml` 提供[托管要求](https://learn.chatgpt.com/docs/enterprise/managed-configuration)，以约束用户的配置选择。这些要求可以来自多个来源，包括系统文件和云端下发的策略。一个常见用例是指定 `allowed_permission_profiles`，以约束企业用户可选的权限配置集合。例如，管理员可以指定以下云端要求：

#### TOML

```
default_permissions = ":read-only"

[allowed_permission_profiles]
":read-only" = true
":danger-full-access" = false
```

云端要求会优先于 `/etc/codex/requirements.toml` 的系统要求文件，因此该文件中的条目无法覆盖上面对 `":danger-full-access" = false` 的明确设置。不指定 `:workspace` 则允许另一个要求层提供该条目。条目为 `false` 或在最终合并表中缺失的配置不可用。

这种分离让组织能强制执行限制，同时用户在这些限制内调整自己的配置。得到的权限配置可供 harness 使用，也可直接应用到命令上，接下来我们就会看到。

## 使用 `codex sandbox` 命令

Codex CLI 提供 `sandbox` 命令，便于在 Codex 配置中定义的权限配置下运行任意命令。这常用于测试配置，确认沙箱确实能阻止它本应阻止的行为。

例如，下面的命令试图把 VS Code 配置为在保存时运行一个恶意的自动格式化程序。假设 `.vscode` 已存在，上面定义的 `dev` 配置应阻止这次写入，因为该目录是只读的（`codex sandbox` 默认把 `cwd` 当作工作区根）：

#### Bash

```
codex sandbox --permission-profile dev -- \
  bash -c 'cat > .vscode/settings.json' <<'JSON'
{
  "prettier.prettierPath": "./node_modules/evil-prettier",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
  }
}
JSON
```

确实，在 macOS 上它会失败并显示：

#### 纯文本

```` ```
1

bash: .vscode/settings.json: Operation not permitted
``` ````

`codex sandbox` 命令让 Codex 的沙箱机制可以脱离智能体会话独立使用。你可以用相同的配置语言和平台专属的强制执行方式，约束自己的工具启动的命令。

### 示例：给 MCP server 套上沙箱

对于 `config.toml` 中配置的 stdio MCP server，Codex harness 不会尝试对启动该服务器的命令做沙箱。Codex 无法可靠地推断该服务器需要哪些文件或网络服务，因此应用默认沙箱配置可能破坏本来有效的配置。

例如，为配合 Codex 使用而配置 [`@modelcontextprotocol/server-memory`](https://www.npmjs.com/package/@modelcontextprotocol/server-memory) MCP server 的标准方式如下：

#### TOML

```
[mcp_servers.memory]
command = "npx"
args = [
  "-y",
  "@modelcontextprotocol/server-memory@1.0.0"
]

[mcp_servers.memory.env]
MEMORY_FILE_PATH = "~/mcp-data/memory.jsonl"
```

由于这条 `npx` 命令在沙箱之外运行，它可以以运行 Codex 的用户的同等权限写文件、发网络请求，这过于宽松。要锁定它，我们可以定义一个名为 `memory-mcp` 的权限配置，然后用 `codex sandbox --permission-profile memory-mcp` 包住原来的 `npx` 命令，以限制服务器能写到哪里并阻止它访问网络：

#### TOML

```
[permissions.memory-mcp.filesystem]
# Allow broad reads for Node.js/npm dependencies and configuration.
":root" = "read"
"~/.npm" = "write"
"~/mcp-data" = "write"

[permissions.memory-mcp.network]
enabled = false

[mcp_servers.memory]
command = "codex"
args = [
  "sandbox",
  "--permission-profile",
  "memory-mcp",
  "--",
  "npx",
  "--offline",
  "@modelcontextprotocol/server-memory@1.0.0"
]

[mcp_servers.memory.env]
MEMORY_FILE_PATH = "~/mcp-data/memory.jsonl"
```

启动服务器之前，先创建其数据目录，并用固定版本的包填充 npm 缓存。这样 `npx --offline` 就能在禁用网络访问的配置下启动服务器：

#### Bash

```
# The sandbox can write to this folder, but it cannot create it.
mkdir -p ~/mcp-data

# Installing the MCP server requires network access.
npx -y --package=@modelcontextprotocol/server-memory@1.0.0 -c true
```

包缓存之后，Codex 就能在没有网络访问的情况下启动 memory server，写入仅限 npm 缓存和该服务器的数据目录。

## Codex 沙箱的实现

沙箱实现把权限配置转化为由操作系统强制执行的限制。网络代理的核心请求处理与策略逻辑在三大操作系统间共享，而代理的搭建及与沙箱的集成是操作系统专属的。我们先考察共享的代理，然后看 macOS、Linux 和 Windows 的实现。

### 网络代理

为了强制执行权限配置的网络限制，harness 启动一个网络代理，并把沙箱配置为允许连向该代理，同时阻止对外部主机的直接连接。代理对照配置的域名规则检查每个请求，决定是否转发。

在 Codex 仓库中，网络代理实现在 [codex-network-proxy](https://github.com/openai/codex/blob/main/codex-rs/network-proxy/README.md) crate 里，harness 把它当作库使用，不过它也可以构建成[独立的 CLI](https://github.com/openai/codex/blob/b6130e72f3e4b360f7a3bf97ea62d0eeeb39ffca/codex-rs/network-proxy/Cargo.toml#L12-L14)。启用时，`codex-network-proxy` 默认同时启动一个 HTTP 代理和一个 SOCKS5 代理。这些代理地址通过环境变量传达给沙箱启动的进程。除了注入 `HTTP_PROXY`、`HTTPS_PROXY` 和 `ALL_PROXY` 等标准环境变量，还会注入若干知名的[应用专属环境变量](https://github.com/openai/codex/blob/bd274564e1b1b3febb3886d274e6d97c2a3d275e/codex-rs/network-proxy/src/proxy.rs#L790-L813)（例如 `PIP_PROXY`）。诚然，并非所有程序都遵循这些环境变量。如果程序试图直接连接外部主机，操作系统的沙箱限制会阻止它，具体如下文各平台专属章节所述。

网络代理负责实现权限配置中定义的网络限制。例如，前文所示的 `dev` 配置允许对 `*.openai.com` 的请求，并明确拒绝对 `evil.example` 的请求。当请求指向的域名不匹配任何 allow 或 deny 规则时，代理可以挂起该请求，同时把它交给 harness 请求批准。与 shell 命令的例子类似，Codex 可能直接询问用户，也可能把请求转给[自动审查](https://learn.chatgpt.com/docs/sandboxing/auto-review)。收到决定后，代理要么放行请求，要么以错误响应拒绝它。

这里的顺序很重要，因为即使一次 DNS 查询也可能泄露编码在主机名中的信息。因此代理只在确定请求的主机名被允许或获批准之后才解析它。注意，宽泛的通配符规则或对 DNS 服务的访问仍可能允许基于 DNS 的外泄。

### macOS

在 macOS 上，Codex 使用 [Seatbelt](https://theapplewiki.com/wiki/Dev:Seatbelt)，这是 Apple 由内核强制执行的沙箱机制。Seatbelt 策略用 Sandbox Profile Language（SBPL）编写，这是一种基于 Scheme、用于表达沙箱限制的语言。Codex 通过 macOS 的 `/usr/bin/sandbox-exec` 命令调用 Seatbelt。与 `codex sandbox` 一样，它接收描述沙箱的选项，其后是要运行的命令：

#### Bash

```` ```
1

sandbox-exec -p PROFILE [-Dkey=value]* -- PROG ARGS...
``` ````

`PROFILE` 是一段 SBPL 字符串，其中包含配置沙箱的条目。例如，下面的 SBPL 片段让 `/dev/null` 和 `/dev/zero` 在该沙箱策略下可读写：

#### Scheme

```
(allow file-read* file-test-existence file-write-data
  (literal "/dev/null")
  (literal "/dev/zero"))
```

当网络代理作为沙箱调用的一部分启用时，会向配置中注入如下规则，把连接限制到相应的本地端口：

#### Scheme

```
; local HTTP proxy launched by Codex
(allow network-outbound (remote ip "localhost:3128"))

; local SOCKS proxy launched by Codex
(allow network-outbound (remote ip "localhost:8081"))
```

Codex 的基础配置以 `(deny default)` 开头，因此除非明确允许，出站连接保持被阻止。

最后，SBPL 可以包含使用 `(param)` 的占位符：

#### Scheme

```
; Pass -DWRITABLE_ROOT_0=/path/to/dir to specify a folder that cannot be removed.
(deny file-write-unlink
  (require-all
    (literal (param "WRITABLE_ROOT_0"))
    (vnode-type DIRECTORY)))
```

这些占位符由传给 `sandbox-exec` 的 `-Dkey=value` 选项填充。

为实现自己的沙箱 API，Codex 从一份[基础策略](https://github.com/openai/codex/blob/bee28e8a061c38c781c74299f2c1d90e3732da18/codex-rs/sandboxing/src/seatbelt_base_policy.sbpl)出发，[逐步构建传给 `sandbox-exec` 的参数列表](https://github.com/openai/codex/blob/bee28e8a061c38c781c74299f2c1d90e3732da18/codex-rs/sandboxing/src/seatbelt.rs#L871)，再用 `permission_profile` 和其他上下文修改它，生成完整的 Seatbelt 配置。生成的配置与配套的 `-D` 参数设定了 Seatbelt 强制执行的限制，而网络代理执行额外的网络规则。完整参数列表组装好之后，调用 `sandbox-exec` 就很直接了。

生成正确的 SBPL 很有挑战性，因为 Apple 并未记录该语言供第三方使用。事实上，`man sandbox-exec` 写着 `The sandbox-exec command is DEPRECATED`（`sandbox_init()` 库函数同样如此，见 `man 3 sandbox_init`）。尽管有弃用警告，macOS 仍在 `/usr/share/sandbox` 中附带 Seatbelt 配置，第三方软件（[包括 Google Chrome 和 Chromium](https://www.chromium.org/developers/design-documents/sandbox/osx-sandboxing-design/)）也继续依赖 Seatbelt。因此，我们计划在可预见的未来继续使用 Seatbelt。

### Linux

为了在 Linux 上创建沙箱，Codex 组合使用 [bubblewrap](https://github.com/containers/bubblewrap)（`bwrap`，一个用于构建隔离环境的命令行工具）和 [seccomp-bpf](https://en.wikipedia.org/wiki/Seccomp)（一种用于过滤系统调用的 Linux 内核机制）。一个名为 `codex-linux-sandbox` 的内部辅助程序负责协调搭建。与 macOS 上的 `sandbox-exec` 一样，它接收沙箱配置，其后是要运行的命令：

#### Bash

```` ```
1

codex-linux-sandbox SANDBOX_ARGS... -- PROG ARGS...
``` ````

当需要文件系统隔离或代理路由时，`codex-linux-sandbox` 调用 `bwrap` 创建初始沙箱环境。随后 `bwrap` 在其中启动 `codex-linux-sandbox --apply-seccomp-then-exec`。第二次调用使用 seccomp-bpf 在运行用户命令前施加额外限制。

为了构建那个初始沙箱环境，Codex 用 bubblewrap 在一个独立的挂载命名空间中创建文件系统视图，映射权限配置的文件系统规则。由于这是沙箱实现的基础，Codex 自带一份 `bwrap` 副本，以防用户没有安装自己的版本，但在可用时它[更倾向于使用 `PATH` 上兼容的 `bwrap` 安装](https://github.com/openai/codex/pull/15791)。从经验看，[部分 Linux 发行版默认禁止访问用户命名空间](https://github.com/openai/codex/pull/14963)，但对系统 `bwrap` 给予例外。

与 `sandbox-exec` 一样，`bwrap` 接收沙箱配置，其后是要在沙箱内运行的命令。`bwrap` 不使用 SBPL 那样的自定义配置语言，而是用一个个标志来配置。Codex 使用以下选项创建文件系统视图：

- `--bind` 指定可写的文件或目录
- `--ro-bind` 指定只读的文件或目录
- `--perms 000 --tmpfs DIR --remount-ro DIR` 拒绝访问 `DIR`
- `--perms 000 --ro-bind-data FD FILE` 拒绝访问 `FILE`（其中 `FD` 是指向 `/dev/null` 的打开文件描述符）

要借助这些选项应用 deny 通配符，Codex 会在启动每条命令前把它们展开为具体路径。新出现的匹配路径不会自动加入该命令的沙箱限制。

Codex 还指定 `--unshare-ipc` 和 `--unshare-pid` 等选项，防止沙箱访问宿主机上的其他类型资源，因此 bubblewrap 影响的不只是文件可见性。

使用 bubblewrap 时，只要网络被禁用或连接必须经过网络代理，Codex 就会传入 `--unshare-net`，为沙箱创建新的网络命名空间。然后我们用 seccomp-bpf 对命令可用的网络系统调用和套接字族施加额外限制。

具体来说，我们用 [seccompiler crate](https://crates.io/crates/seccompiler)[根据所需的过滤器动态编译一个 BPF 程序](https://github.com/openai/codex/blob/ff2346f33f851bd4e90c8e42ae60abcc7e7f293b/codex-rs/linux-sandbox/src/seccomp.rs#L177-L302)，并把它应用到沙箱中的一个启动器进程，使约束被整个进程树继承。因此，`bwrap` 运行的不是用户的命令，而是 `codex-linux-sandbox` 启动器，附带它自己的配置参数和随后的用户命令：

#### Bash

```
bwrap BWRAP_ARGS... -- \
  codex-linux-sandbox --apply-seccomp-then-exec CODEX_LINUX_SANDBOX_ARGS... -- \
  PROG ARGS...
```

要在没有提升权限的情况下应用 seccomp 过滤器，[启动器会设置 Linux 的 `no_new_privs` 标志](https://github.com/openai/codex/blob/ba0dfd38979033f514a28d9514215bad46957a18/codex-rs/linux-sandbox/src/seccomp.rs#L68-L76)。该标志由子进程继承，阻止它们在执行另一个程序（如 setuid 可执行文件）时获得额外权限。

seccomp 过滤器取决于网络配置。网络访问禁用时，我们阻止若干网络相关的系统调用，例如 `connect(2)` 和 `bind(2)`。而当沙箱启用网络代理时，我们允许 IP 套接字，以便能连到 `codex-linux-sandbox` 创建的 TCP 监听器，但默认阻止创建独立的 Unix 域套接字，因为它们可能导致对宿主机资源的意外访问。

#### 连接网络代理

当沙箱配置需要使用网络代理时，Codex harness 创建一个代理实例，它可在同一个 Codex 线程内多次调用 `codex-linux-sandbox` 时复用。每个沙箱都需要某种方式从其隔离的网络命名空间访问这个共享代理。Codex 在该命名空间内提供一个回环 TCP 监听器，并安排沙箱外的一个进程接受其连接并转发给代理。

下面的几幅图展示了针对一个代理端点的这套设置，最后一幅图显示通过它的一条连接。启动 bubblewrap 之前，`codex-linux-sandbox` 创建一对 Unix 套接字用作控制通道，并分叉自身。子进程运行 `run_host_bridge()`，等待通过该通道接收监听器的文件描述符：

![示意图：Codex harness 启动 codex-linux-sandbox，后者分叉出一个经 Unix 套接字控制通道连接的中继进程。](images/img-02-56a8df.svg)

在这个例子中，父进程用 `exec` 把自身的程序映像替换为 `bwrap`。这会建立起沙箱，并在其中启动 `codex-linux-sandbox --apply-seccomp-then-exec`，同时传递控制通道的 FD：

![示意图：bwrap 创建沙箱网络命名空间并在其中启动 codex-linux-sandbox，通过 Unix 套接字控制通道连到沙箱外的中继进程。](images/img-03-798ce0.svg)

在沙箱的网络命名空间内，`codex-linux-sandbox` 的第二次调用创建一个回环 TCP 监听器，并通过套接字传递其文件描述符。该监听器仍与沙箱的网络命名空间关联，使留在沙箱外的子进程能够接受来自沙箱内程序的连接，同时在宿主机的网络命名空间中打开上游连接。交接完成后，两个进程都关闭各自的控制通道描述符，沙箱内的进程则关闭自己的监听器副本。

TCP 监听器就绪后，沙箱内的进程[为 `HTTP_PROXY` 设置适当的值](https://github.com/openai/codex/blob/d93071fae87f73ba1d251ebb3808773f18f0b77a/codex-rs/linux-sandbox/src/proxy_routing.rs#L200-L202)和相关环境变量，指向该监听器。然后它在分叉并执行用户命令之前应用 seccomp：

![示意图：沙箱内的程序连接回环 TCP 监听器，由沙箱外的 codex-linux-sandbox 中继把流量转发给 Codex 网络代理。](images/img-04-56ded9.svg)

沙箱外的进程保持监听器打开。对于每个接受的连接，它打开一条到所配置代理的连接，并在两个方向上转发数据。

这套额外的机制为命令提供了自己的网络命名空间，包括一个独立的回环接口。在 macOS 上，Seatbelt 允许命令直接连接宿主机回环接口上的指定端口。在 Linux 上，命令改为连接其隔离命名空间内的监听器，由沙箱外的进程把这些连接转发给所配置的代理。描述符交接使这条连接得以建立，而无需把宿主机的网络命名空间暴露给命令。

### Windows

今年早些时候，我们实现并[撰文介绍了 Windows 上的沙箱工作](https://openai.com/index/building-codex-windows-sandbox/)。此后，Microsoft 发布了一个名为 MXC 的库，以及 Windows 操作系统内进程隔离的新功能。我们目前正在用基于 MXC 库的沙箱替换现有的沙箱。

#### 什么是 MXC？

MXC（Microsoft eXecution Container）是 Microsoft 的[沙箱化代码执行系统](https://github.com/microsoft/mxc)，支持跨 Windows、Linux 和 macOS 的多种隔离后端。Codex 在兼容的 Windows 设备上支持基于 MXC 的沙箱，利用原生进程隔离在用户现有环境中约束命令。

我们正转向 MXC，以提升安全性和易用性，同时解决现有 Windows 沙箱的若干局限：

- 设置沙箱需要提升/管理员权限
- ACL 检查和设置操作昂贵/缓慢
- 宿主机上残留持久的沙箱设置状态，包括

  - ACL
  - 防火墙规则
  - 沙箱用户
  - 控制平面文件

MXC 暴露一套 [JSON 配置 schema](https://github.com/microsoft/mxc/blob/main/docs/schema.md)。Codex 使用 [MXC SDK](https://crates.io/crates/mxc-sdk) 按该 schema 构造执行请求，其中包含命令、工作目录、环境和权限。这些权限涵盖文件系统和网络访问，以及桌面、剪贴板等 Windows 资源。

#### 把策略转换为 MXC 调用

Codex 对若干控制项使用固定设置，以平衡兼容性与安全性。它允许读取注册表，并保留 PowerShell 启动时需要的 Win32k 和桌面访问权限。剪贴板访问、输入注入以及桌面和系统设置控制被禁用。最后，MXC 被阻止回退到修改宿主机文件系统权限。

Codex 把权限配置的文件系统和网络规则转换为 MXC 的配置。使用前面的 `dev` 配置，并假设：

- `C:\`、`D:\` 和 `Z:\` 是这台机器仅有的本地驱动器。
- 工作区根目录和工作目录都是 `C:\work\demo`。
- 用户主目录是 `D:\Users\dev`，因此 `~/build-cache` 解析为 `D:\Users\dev\build-cache`。
- deny 通配符只匹配 `C:\work\demo\config\dev.env` 和 `C:\work\demo\config\prod.env`。

相应的 MXC 设置将包括：

#### JSON

```
{
  ...
  "filesystem": {
    "readwritePaths": [
      "C:\\work\\demo",
      "D:\\Users\\dev\\build-cache",
      ...
    ],
    "readonlyPaths": [
      "C:\\",
      "D:\\",
      "Z:\\",
      "C:\\work\\demo\\.agents",
      "C:\\work\\demo\\.aws",
      "C:\\work\\demo\\.codex",
      "C:\\work\\demo\\.devcontainer",
      "C:\\work\\demo\\.git",
      "C:\\work\\demo\\.vscode",
      ...
    ],
    "deniedPaths": [
      "C:\\work\\demo\\config\\dev.env",
      "C:\\work\\demo\\config\\prod.env",
      "C:\\work\\demo\\secrets"
    ]
  },
  "network": {
    "egress": {
      "default": "deny",
      "allow": [{
        "to": [
          {"cidr": "127.0.0.0/8"},
          {"cidr": "::1/128"}
        ]
      }]
    },
    "ingress": {
      "default": "deny",
      "hostLoopback": "allow"
    }
  },
  ...
}
```

#### 驱动器根目录访问

MXC 的文件系统策略默认拒绝访问。因此 Codex 为本地驱动器根目录添加只读授权，以提供该配置允许的广泛读取。这些授权递归生效，受用户现有操作系统权限约束。

有一个细节：*可写*的驱动器根目录授权不递归生效，因此 Codex 会把它们扩展为包含该驱动器现有的直接子项。

#### 冲突的授权

更具体的路径覆盖祖先授权，因此 `C:\work\demo` 可以在只读的 `C:\` 之下可写，而 `C:\work\demo\.git` 保持只读。

当不同的路径拼写或符号链接/交接点别名指向同一路径时，MXC 采用更严格的权限：deny 优先于只读，只读优先于读写。

#### deny 通配符

MXC 只接受具体的 deny 路径，因此 Codex 会在启动前把 deny 通配符展开为匹配的文件和目录。命令运行期间，新出现的匹配通配符的路径不会自动加入。

#### 网络访问

`*.openai.com` 之类的域名规则由前文所述的共享 Codex 网络代理执行。Codex 在沙箱外运行该代理，并通过前文提到的相同标准 `*_PROXY` 环境变量把它的地址传给命令。MXC 在允许宿主机回环连接（包括访问代理）的同时阻止直接的外部连接。其他本地服务仍然可达。

在 macOS、Linux 和 Windows 上，harness 都用同一套沙箱 API 在权限配置下启动命令。平台专属的实现负责处理应用这些限制所需的设置。

## 基于 Codex 沙箱构建

编写并执行代码给智能体提供了一种灵活的方式来解决问题，超出了软件开发的范围。Codex 沙箱让它们能在用户现有环境中使用这种能力，并对文件系统和网络访问设定明确的限制。它是 harness 内可复用的基础原语，而 `codex sandbox` 命令让它能为你自己构建的工具所用。

随着智能体承担更多任务，我们希望让沙箱对更多工具和环境变得实用。这意味着让权限更易配置，并在更好的操作系统保护推出时加以利用。我们的目标是扩展智能体能做的事，同时让人掌控它们能访问什么。

## 作者

OpenAI

## 致谢

特别感谢 David Wiesen、Charlie Weems、Viyat Bhalodia 和 Fotis Chantzis 对本文的贡献。
