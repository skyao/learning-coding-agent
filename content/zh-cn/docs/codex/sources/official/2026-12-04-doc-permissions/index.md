---
title: "Codex 文档：权限"
linkTitle: "权限"
date: 2026-12-04
originalTitle: "Permissions"
sourceUrl: "https://learn.chatgpt.com/docs/permissions"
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

**内容摘要**：页面标为 Beta，介绍权限 profile：一个命名策略，组合文件系统规则（read、write、deny）与网络规则，用于对本地命令施加最小权限。内置三个 profile：`:read-only`、`:workspace`、`:danger-full-access`，自定义 profile 写在 `[permissions.<name>]` 下并用 `default_permissions` 选择，可用 `extends` 继承；权限 profile 不能与旧的 `sandbox_mode` 设置并用。网络域名规则须同时开启 `features.network_proxy` 才会生效，代理默认带本地与私有网络保护，并列出代理管不到的范围（Web search、MCP、浏览器等）。执行层面，macOS 使用 Seatbelt，Linux 与 WSL 使用 bubblewrap 和 seccomp，Windows 使用 MXC；页面还给出旧沙箱设置的迁移建议和几种常见 profile 示例。

**保留理由**：权限 profile 的完整配置规格与各平台强制执行方式，是对沙箱页的底层补充，其他篇没有这些字段级细节。

---

权限（Permissions）

Beta。权限配置仍在积极开发中，可能发生变化。

权限配置不与较旧的沙箱设置组合使用。请配置 `default_permissions` 和 `[permissions]`，或配置 `sandbox_mode` / `sandbox_workspace_write`，但不要同时配置两者。如果任一已加载的配置文件中出现 `sandbox_mode`、你传入了 `--sandbox`，或所选的配置档位设置了 `sandbox_mode`，Codex 会改用这些较旧的沙箱设置，而不是 `default_permissions`。

托管的 `allowed_permission_profiles` 是例外：它会让 Codex 使用权限配置。在部署托管配置白名单之前，请移除 `sandbox_mode` 和 `[sandbox_workspace_write]` 等较旧设置。对于混合版本的企业推广，你可以保留托管的 `allowed_sandbox_modes` 要求，作为临时的兼容性约束，直到每个客户端都运行 Codex 0.138.0 或更高版本。

权限配置让你对 Codex 代表你运行的本地命令施加最小权限边界。配置是一条具名策略，把文件系统规则（定义命令能读写什么）与网络规则（定义命令能到达哪些目的地）组合起来。

配置的 `network.enabled = true` 允许命令访问网络，但不会启动网络代理。要强制执行配置的域名规则，还须在 `config.toml` 中设置 `features.network_proxy = true`，或使用已启用、由管理员管理的 `[experimental_network]` 要求。没有活跃的代理时，配置的域名规则不会限制直接网络访问。

用配置给 Codex 足够的访问权限来完成当前对话，而不授予对你机器或网络的广泛访问。例如，只读配置可以让 Codex 检查项目而不编辑它，而可写的配置可以把编辑限制在选定的工作区根目录内。

本地权限配置在 macOS、Linux、WSL 和原生 Windows 上受支持。平台专属的细节和注意事项见[范围与强制执行](#scope-and-enforcement)。

关于当前 Codex Cloud 的网络设置，见[连接到服务](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)。关于 Codex Cloud（Legacy），见[互联网访问](https://learn.chatgpt.com/docs/cloud/internet-access)。

## 定义并选择配置

Codex 内置三种权限配置：

- `:read-only` 让本地命令执行保持只读。
- `:workspace` 允许在活跃的工作区根目录和系统临时目录内写入。
- `:danger-full-access` 移除本地沙箱限制，只有在你确实想要这种广泛访问时才应使用。

在 `[permissions.<name>]` 下创建具名配置，然后把顶层的 `default_permissions` 键设成该配置名或上述某个内置值。在此例中，`project-edit` 是用户定义的配置名，不是内置值。

企业管理员可以定义配置，并通过托管的 `requirements.toml` 限制用户可选择哪些配置。一旦存在 `allowed_permission_profiles`，未列出的配置一律被拒绝，包括未列出的内置配置以及未来 Codex 版本新增的配置。推荐的管理配置见[控制可用的权限配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration#control-available-permission-profiles)。

自定义配置使用两个相关的概念：

- `[permissions.<name>.workspace_roots]` 增加应算作该配置工作区根目录的具体目录。
- `[permissions.<name>.filesystem.":workspace_roots"]` 定义 Codex 在每个生效的工作区根目录内应用的文件系统规则，生效的根目录包括当前会话的运行时工作区根目录以及上面由配置定义的根目录。

配置也遵循普通的配置分层模型。优先级更高的层可以在同一配置名下增加或替换条目，而无需重述整个配置。

例如，组织级配置和用户级配置可以各自独立地扩展同一个配置：

```toml
# /etc/codex/config.toml
[permissions.server.workspace_roots]
"~/code/server" = true
```

```toml
# ~/.codex/config.toml
[permissions.server.workspace_roots]
"~/code/mobile-app" = true
```

当 `server` 生效时，两个工作区根目录都参与构成生效的配置。

```toml
default_permissions = "project-edit"

[features]
network_proxy = true

[permissions.project-edit.workspace_roots]
"~/code/app" = true
"~/code/shared-lib" = true

[permissions.project-edit.filesystem]
":minimal" = "read"

[permissions.project-edit.filesystem.":workspace_roots"]
"." = "write"
".devcontainer" = "read"
"**/*.env" = "deny"

[permissions.project-edit.network]
enabled = true

[permissions.project-edit.network.domains]
"api.openai.com" = "allow"
"objects.githubusercontent.com" = "allow"
"*.github.com" = "allow"
"tracking.example.com" = "deny"
```

这个配置会：

- 读取常见开发工具所需的极简运行时路径。
- 对当前会话和配置定义的根目录应用相同的工作区根规则。
- 让 `.devcontainer/` 这类与 IDE 相邻的设置在每个根目录下保持只读。
- 用通配符规则拒绝匹配的环境文件。
- 只通过配置的域名策略允许网络访问。

在生效的配置内，即使某个更宽的路径可读或可写，更窄的 deny 规则依然有效。例如，配置可以把工作区根目录设为可写，同时仍把匹配的 `.env` 路径设为 `deny`。

## 扩展配置

当某个配置与内置配置或另一个具名配置大体相同时，使用 `extends`。优先扩展内置配置，而不是从零开始，这样基线保护能延续下来。例如，扩展 `:workspace` 会让工作区根目录下的 `.git`、`.agents`、`.codex` 和 `.aws` 路径保持只读，除非你显式覆盖这些规则。只需设置一次父配置，然后添加或覆盖有差异的规则。

```toml
default_permissions = "project-edit"

[features]
network_proxy = true

[permissions.project-edit]
description = "Project editing with OpenAI API access."
extends = ":workspace"

[permissions.project-edit.filesystem.":workspace_roots"]
"**/*.env" = "deny"

[permissions.project-edit.network]
enabled = true

[permissions.project-edit.network.domains]
"api.openai.com" = "allow"
```

这个配置从 `:workspace` 开始，让匹配的 `.env` 文件保持被拒绝，并允许对 `api.openai.com` 的请求。配置可以扩展 `:read-only`、`:workspace` 或另一个具名配置。它不能扩展 `:danger-full-access`；Codex 也会拒绝未知的父配置和继承环。

## 配置规格

| 条目 | 类型 / 取值 | 默认值 | 说明 |
| ----------------------------------------------------------------- | -------------------------- | ----------------------- | ----------------------------------------------------------------------- |
| `default_permissions` | 字符串，配置名 | 无 | 指定 Codex 默认应用的权限配置。它必须匹配 `[permissions]` 下的某个配置或 `:workspace` 这样的内置配置。为行为可预期，请显式设置它；只有显式允许 `:workspace` 和 `:read-only` 两者时，托管要求才可以省略它。除非托管的 `allowed_permission_profiles` 让 Codex 在此设置下使用权限配置，否则 Codex 会使用较旧的沙箱设置。 |
| `[permissions.<name>]` | 表 | 无 | 定义一个具名配置。`default_permissions` 选择其中一个配置作为默认值；其他权限配置设置也使用配置名。 |
| `permissions.<name>.description` | 字符串 | 无 | 提供该配置的人类可读描述。配置不会通过 `extends` 继承父配置的描述。 |
| `permissions.<name>.extends` | 字符串，配置名 | 无 | 让此配置从另一个具名配置或内置的 `:read-only`、`:workspace` 配置开始。Codex 拒绝 `:danger-full-access`、未知父配置和继承环。 |
| `[permissions.<name>.workspace_roots]` | 表 | 无 | 增加由配置定义的工作区根目录，它们与当前会话的运行时工作区根目录一同接受 `:workspace_roots` 文件系统规则。 |
| `permissions.<name>.workspace_roots."<path>"` | 布尔值 | `false` | 为 `true` 时把该路径加入配置的工作区根目录集合。设为 `false` 的条目保持不生效。 |
| `[permissions.<name>.filesystem]` | 表 | 无 | 把文件系统路径映射到访问值或作用域化的子路径映射。文件系统表缺失或为空时，文件系统访问保持受限，并在启动时发出警告。 |
| `permissions.<name>.filesystem.glob_scan_max_depth` | 数字 | 无 | 在 Linux、WSL 和原生 Windows 上，当 Codex 在沙箱启动前对匹配项做快照时，限制 deny 读取通配符的展开深度。较大的值会增加启动时的扫描工作量。当无界的 `**` 模式需要有界预展开时，请使用至少为 `1` 的值。 |
| `[permissions.<name>.filesystem]."<path>"` | `read`、`write` 或 `deny` | 无 | 为受支持的路径授予直接访问。`deny` 拒绝访问，并优先于同等具体的 `write` 或 `read` 条目。Codex 拒绝当前运行环境无法强制执行的直接 write 规则。 |
| `[permissions.<name>.filesystem."<path>"]."<subpath>"` | `read`、`write` 或 `deny` | 无 | 为 `<path>` 的后代授予访问。基础路径用 `.` 表示。其他子路径必须是相对的后代路径，且不能包含 `.` 或 `..` 组件。 |
| `[permissions.<name>.network]` | 表 | 无 | 配置命令的网络访问以及活跃网络代理所执行的策略。请启用 `features.network_proxy`，除非由管理员管理的网络要求会启动代理。 |
| `permissions.<name>.network.enabled` | 布尔值 | `false` | 为该配置中的命令启用网络访问。它不会启动网络代理；没有活跃代理时，命令可以直接连接，不受域名限制。 |
| `[permissions.<name>.network.domains]` | 表 | 无 | 把主机模式映射到 `allow` 或 `deny`。规则仅在网络代理活跃时适用。活跃代理在没有任何 `allow` 条目时会阻止域名请求，且 deny 条目优先于 allow 条目。 |
| `permissions.<name>.network.domains."<pattern>"` | `allow` 或 `deny` | 无 | 支持精确主机、用于子域名的 `*.example.com`、用于顶点域加子域名的 `**.example.com`，以及仅用于 allow 的全局通配符 `*`。主机模式会被规范化：去除空白、转为小写、去掉结尾的点、去掉端口号或方括号。 |
| `[permissions.<name>.network.unix_sockets]` | 表 | 无 | 映射 Unix 套接字白名单的覆盖项。仅用于 Docker 等本地集成。 |
| `permissions.<name>.network.unix_sockets."<path>"` | `allow` 或 `deny` | 无 | 用 `allow` 把绝对 Unix 套接字路径加入生效的白名单，或用 `deny` 拒绝它。被拒绝的条目会从生效的白名单中移除。 |
| `permissions.<name>.network.proxy_url` | URL 字符串 | `http://127.0.0.1:3128` | 用于 `HTTP_PROXY`、`HTTPS_PROXY`、WebSocket 代理变量及相关工具代理环境变量的 HTTP 代理监听器。 |
| `permissions.<name>.network.enable_socks5` | 布尔值 | `true` | 启用用于 `ALL_PROXY` 和 FTP 代理变量的 SOCKS5 监听器。 |
| `permissions.<name>.network.socks_url` | URL 字符串 | `http://127.0.0.1:8081` | SOCKS5 监听器地址。 |
| `permissions.<name>.network.enable_socks5_udp` | 布尔值 | `true` | 在 SOCKS5 监听器启用时启用 SOCKS5 UDP 支持。 |
| `permissions.<name>.network.allow_upstream_proxy` | 布尔值 | `true` | 允许网络沙箱代理对出站请求遵循上游的 `HTTP(S)_PROXY` 和 `ALL_PROXY` 设置。 |
| `permissions.<name>.network.allow_local_binding` | 布尔值 | `false` | 为 `true` 时禁用本地/私有网络防护。为 `false` 时，`localhost` 或 `127.0.0.1` 这类本地字面量必须显式加入白名单，解析到本地或私有 IP 的主机名保持被阻止。 |
| `permissions.<name>.network.dangerously_allow_non_loopback_proxy` | 布尔值 | `false` | 允许代理监听器绑定非回环地址。普通本地开发请保持不设置。 |
| `permissions.<name>.network.dangerously_allow_all_unix_sockets` | 布尔值 | `false` | 在支持 Unix 套接字代理的地方绕过 Unix 套接字白名单。这是一个宽泛的本地逃生口。 |

## 文件系统权限

文件系统条目使用 `read`、`write` 或 `deny`：

| 访问 | 含义 |
| ------- | ------------------------------------------------------------------- |
| `read` | 允许命令读取该路径下的文件并列出目录。命令不能在其中创建、修改、重命名或删除文件。 |
| `write` | 允许命令读取和修改该路径下的文件，在操作系统允许时包括创建、重命名和删除文件。 |
| `deny` | 拒绝该路径下的读取和写入。用于从更宽的 `read` 或 `write` 授权中挖出一个被拒绝的子路径。 |

更具体的条目覆盖更宽的条目。当两个条目指向同一路径时，`deny` 优先于 `write`，`write` 优先于 `read`。

这种优先级让配置可以先描述一个宽泛的工作区域，再挖出应保持不可读的文件或目录：

```toml
[permissions.project-edit.filesystem]
":minimal" = "read"

[permissions.project-edit.filesystem.":workspace_roots"]
"." = "write"
".devcontainer" = "read"
"**/*.env" = "deny"
```

在此例中，工作区根目录保持可写，`.devcontainer/` 保持可读但不会变成可写，匹配的环境文件则对沙箱中的命令保持不可用。

更具体的路径还可以在更宽的 deny 内重新开放一个更窄的子树：

```toml
[permissions.project-edit.filesystem]
"~/Documents" = "deny"
"~/Documents/codex" = "write"
```

支持的路径形式：

| 路径 | 含义 | 作用域子路径 |
| ------------------ | ------------------------------------------------------------ | --------------- |
| `:root` | 文件系统根目录 | 仅 `.` |
| `:minimal` | 常见工具所需的平台和运行时路径 | 仅 `.` |
| `:workspace_roots` | 当前会话的工作区根目录加上任何已启用的、由配置定义的工作区根目录 | 是 |
| `:tmpdir` | `$TMPDIR` 所在位置（若可用） | 仅 `.` |
| `:slash_tmp` | `/tmp` 文件夹（若存在） | 仅 `.` |
| `/absolute/path` | 平台绝对路径，例如 macOS/Linux/WSL 上的 `/path` 或原生 Windows 上的 `C:\path` | 是 |
| `~/path` | 当前用户主目录下的路径 | 是 |

在原生 Windows 上，相对于主目录的路径也可以使用反斜杠，例如 `~\work`。

仅当配置确实需要广泛的读取覆盖时才使用 `:root`：

```toml
[permissions.audit.filesystem]
":root" = "read"
```

在 `:workspace_roots` 下使用嵌套条目，把访问限定到相对于工作区根目录的子路径：

```toml
[permissions.project-edit.filesystem.":workspace_roots"]
"." = "write"          # each workspace root
"docs" = "read"        # each workspace-root docs directory
"generated" = "deny"   # each workspace-root generated directory
```

嵌套子路径必须留在其工作区根目录内。`../other-repo` 这样的向父级穿越会被拒绝。

### 用精确路径或通配符拒绝读取

对于 Codex 不应读取的文件或子树，使用 `deny`，即使附近有更宽的配置规则授予了访问。精确路径适合 `~/.ssh` 这样位置稳定的地方。当配置需要覆盖一类位置随仓库而变的敏感文件时，通配符模式更合适。

当通配符位于 `:workspace_roots` 下时，Codex 相对于每个生效的工作区根目录来解释它。例如：

```toml
[permissions.project-edit.filesystem.":workspace_roots"]
"**/*.env" = "deny"
```

这条规则拒绝读取每个运行时或配置定义的工作区根目录下找到的匹配 `.env` 文件。当你希望在保留正常工作区写入的同时，让环境文件、生成的密钥或类似含凭据的文件不可读时，可以使用它。

在 Linux、WSL 和启用 MXC 或 `elevated` 的原生 Windows 上，deny 读取通配符的匹配项会在每个沙箱进程启动时枚举。之后创建的匹配文件不会加入该进程的 deny 列表，如果它的其他权限允许访问，这些文件仍可读取。例如，长时间运行的 shell、脚本、监视器或开发服务器可以读取它启动之后创建的匹配 `.env` 文件。

这个快照持续到沙箱进程的生命周期结束，而不是整个 Codex 会话。通过 Codex 启动新的沙箱进程会重新枚举匹配项；继续使用已在运行的进程不会刷新其 deny 列表。不要依赖通配符来阻止该运行中进程里新建的文件。Windows 专属限制见 [Windows MXC 兼容性](https://learn.chatgpt.com/docs/windows/windows-sandbox#mxc-compatibility)。

`deny` 通配符模式作为 deny 读取规则受支持。在 Linux、WSL 和原生 Windows 沙箱中，`read` 或 `write` 通配符的可移植性较差，因此尽可能使用精确路径或 `"docs/**" = "read"` 这样的子树规则。

在 Linux、WSL 和原生 Windows 上，无界的 `**` deny 读取模式可能需要在沙箱启动前做有界预展开。使用 `"**/*.env" = "deny"` 这样的无界模式时，请设置 `glob_scan_max_depth`：

```toml
[permissions.project-edit.filesystem]
glob_scan_max_depth = 3

[permissions.project-edit.filesystem.":workspace_roots"]
"**/*.env" = "deny"
```

`glob_scan_max_depth` 必须至少为 `1`。更高的值会在沙箱启动前扫描得更深，这可能增加 Linux、WSL 和原生 Windows 上的启动工作量。如果你不想使用有界展开，可以列出显式的深度，例如 `*.env`、`*/*.env` 和 `*/*/*.env`。

当同一套规则需要应用于当前会话根目录之外的更多目录时，把可复用的工作区根目录加入配置：

```toml
[permissions.project-edit.workspace_roots]
"~/code/app" = true
"~/code/shared-lib" = true
```

当此配置生效时，Codex 把 `:workspace_roots` 规则应用到当前会话的运行时工作区根目录以及每个已启用的、由配置定义的工作区根目录。

在原生 Windows 上，`D:\work` 这样的驱动器号路径和 `\\server\share` 这样的 UNC 路径都作为绝对路径受支持。

## 网络权限

网络访问和网络过滤是分开的设置。设置 `permissions.<name>.network.enabled = true` 让命令访问网络，并启用 `features.network_proxy` 以强制执行配置的域名规则：

```toml
[features]
network_proxy = true

[permissions.project-edit.network]
enabled = true

[permissions.project-edit.network.domains]
"example.com" = "allow"      # exact host
"*.example.com" = "allow"    # subdomains only
"**.example.com" = "allow"   # apex and subdomains
"ads.example.com" = "deny"   # deny wins over allow
```

最终行为取决于这两个设置：

- 网络关闭：命令无法访问网络，无论代理功能如何。
- 网络开启、代理关闭：命令拥有直接的、不受限制的网络访问。权限配置中的域名规则不会被执行。
- 网络开启、代理开启：命令使用代理，由代理执行配置的域名规则。如果活跃代理没有任何允许的域名，它会阻止外部目的地。

添加 `[permissions.<name>.network.domains]` 或设置 `permissions.<name>.network.enabled = true` 并不会启用 `features.network_proxy`。作为替代，管理员可以在 `requirements.toml` 中用 `[experimental_network]` 启用代理。见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-network-access-requirements)。

活跃时，网络沙箱代理默认绑定本地监听器：

```toml
[permissions.project-edit.network]
enabled = true
proxy_url = "http://127.0.0.1:3128"
enable_socks5 = true
socks_url = "http://127.0.0.1:8081"
enable_socks5_udp = true
```

除非你要与特定的运行时集成，否则请让这些监听器设置保持默认值。`dangerously_*` 开头的网络键是面向特殊环境的逃生口，不应用于普通的本地开发。

### 本地与私有网络

网络代理活跃时，Codex 默认施加本地/私有网络防护，作为对 DNS 重绑定以及意外访问本地服务的防御。要刻意允许某个本地字面量目标，请把该精确主机或 IP 字面量加入白名单：

```toml
[permissions.project-edit.network.domains]
"localhost" = "allow"
"127.0.0.1" = "allow"
```

仅当配置必须访问解析到本地或私有地址的已白名单主机名时，才设置 `allow_local_binding = true`：

```toml
[permissions.project-edit.network]
enabled = true
allow_local_binding = true

[permissions.project-edit.network.domains]
"localhost" = "allow"
```

### Unix 套接字

Unix 套接字代理是面向 Docker 等工具的本地逃生口。请节制使用：

```toml
[permissions.project-edit.network.unix_sockets]
"/var/run/docker.sock" = "allow"
"/tmp/old.sock" = "deny"
```

用 `deny` 拒绝某个套接字路径，包括继承来的 allow 条目。被拒绝的套接字路径会从生效的白名单中移除。

启用 Unix 套接字时，请保持代理监听器绑定回环地址。

## 从较旧的沙箱设置迁移

当你想用一条可复用配置同时描述文件系统和网络行为时，权限配置取代 `sandbox_mode` 与 `sandbox_workspace_write` 的旧组合。一个会话只使用其中一套系统，不要两者并用。

建议的起点：

- 对于只读工作流，使用内置的 `:read-only` 配置，或定义只在需要处授予读取权限的自定义配置。
- 对于工作区编辑，使用内置的 `:workspace` 配置，或定义通过 `:workspace_roots` 写入、只额外增加工作流所需临时或缓存路径的自定义配置。
- 对于不受限制的本地执行，仅当你确实想要最宽泛的本地访问模型时才使用 `:danger-full-access`。

配置描述一个会话的本地默认姿态。组织管理的仍然可以添加用户配置不应放宽的限制。管理员强制的文件系统和网络约束见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)。

## 范围与强制执行

<a id="synced-work-and-environment-policy"></a>

### Work Cloud 的本地电脑访问与环境策略

对每个运行 Work Cloud 本地电脑访问的环境，请审查其策略：

- **企业要求：** 对于带本地访问和 dots 的 Work，启用托管策略时，受支持的 Global 策略管辖共享的云编排器；适用的本地执行要求管辖所连接的电脑。
- **云执行：** Work 云容器使用现有的 Work Cloud 策略。
- **本地策略顺序：** MDM 和旧版受管设备要求的级别高于 Agent Security。设备的系统要求文件级别低于 Agent Security。
- **策略优先级：** 优先级更高的策略胜出，即使优先级更低的策略更具体。在一条策略内部，操作系统专属的环境覆盖优先于全操作系统的环境覆盖，其后是 Global。

有些要求有按字段的合并规则。受支持的字段和运行时限制见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)与[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。不要假设 Work Cloud 支持此处所示的 Codex 权限配置。

权限配置定义本地沙箱命令执行的边界。请把它们与审批策略，以及针对 Web 搜索、连接器、MCP server、内置浏览器、Computer Use 和 Codex cloud 的独立控制一起使用。

### 配置控制什么

- **本地命令执行：** 权限配置管辖在你机器上运行的沙箱命令。连接器、MCP server、浏览器或 computer-use 界面、Codex cloud 环境设置以及获批的提权使用各自的控制。
- **文件系统写入：** 可写的配置可以产生持久更改。把对脚本、构建步骤、包管理器钩子、shell 启动文件和共享目录的写入视为敏感操作，因为后续工具或用户可能在原沙箱上下文之外执行这些文件。
- **出站目的地：** 网络域名规则只在网络代理活跃时约束沙箱命令流量能去哪里。它们不判断某个被允许的目的地是否可信，而通配符 allow 规则保持宽泛。
- **本地服务：** 活跃的网络代理默认阻止本地和私有网络目标。把 `localhost`、私有 IP、Unix 套接字加入白名单，或设置 `allow_local_binding = true`，会显式开放对本地服务的访问。

### 网络代理不管什么

网络代理只过滤在沙箱内运行的本地命令的流量。它不会把配置的域名白名单应用到：

- **Web 搜索：** 托管的搜索工具使用自己的访问设置。用 `web_search` 控制它，受管客户端还可用 `allowed_web_search_modes`。`tools.web_search.allowed_domains` 过滤的是搜索结果，不是命令的网络访问。
- **应用与连接器：** 由连接器支持的工具使用自己的服务端连接、工作区权限以及应用或工具设置。
- **MCP server：** 本地和远程 MCP server 使用自己的进程或传输。用 `mcp_servers` 配置和托管 server 白名单来控制它们。
- **浏览器与 Computer Use：** 浏览器导航和 computer-use 操作使用各自的功能与审批控制。
- **Codex 服务流量：** 模型、身份验证和其他客户端服务请求使用客户端独立的 HTTP 与系统代理设置。
- **Codex Cloud：** 这些任务使用其环境自己的[网络设置](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)。Codex Cloud（Legacy）有单独的[互联网访问设置](https://learn.chatgpt.com/docs/cloud/internet-access)。

要限制这些界面，请直接配置各项能力。命令网络白名单不是适用于 Codex 可执行的所有操作的全局网络策略。

### 强制执行如何工作

- 在 macOS 上，Codex 使用 Seatbelt 沙箱配置。如果平台沙箱无法强制执行所选策略，Codex 会拒绝运行该命令，而不是悄悄地在沙箱外运行它。
- 在 Linux 和 WSL 上，Codex 使用 [bubblewrap](https://github.com/containers/bubblewrap) 和 [seccomp](https://www.kernel.org/doc/html/latest/userspace-api/seccomp_filter.html) 强制执行文件系统限制。旧的 Landlock 选项无法隔离 app-server 的 Unix 套接字，对文件系统受限的策略会被拒绝。升级时请禁用 `features.use_legacy_landlock`。阻止所需 bubblewrap 操作的宿主机无法运行这些策略。
- 在 Windows 上，MXC 用进程隔离来实现文件系统和网络权限。启用前请审查 [MXC 兼容性](https://learn.chatgpt.com/docs/windows/windows-sandbox#mxc-compatibility)。旧版 `elevated` 回退方案使用专用的低权限沙箱用户、文件系统权限边界和防火墙规则。`unelevated` 是网络隔离较弱的旧版回退方案，无法强制执行每一处读写拆分，因此不受支持的策略会被拒绝。需要 Linux 沙箱模型时请使用 WSL。

### 操作指引

选择仍能让任务完成的最窄配置，尤其是在你授予写入或出站网络访问时。让审批策略、密钥处理和 allow 规则与该访问级别保持一致。

## 常见配置

### 只读并带网络白名单

```toml
default_permissions = "readonly-net"

[features]
network_proxy = true

[permissions.readonly-net.filesystem]
":minimal" = "read"

[permissions.readonly-net.filesystem.":workspace_roots"]
"." = "read"

[permissions.readonly-net.network]
enabled = true

[permissions.readonly-net.network.domains]
"api.openai.com" = "allow"
```

### 文件访问仅限工作区

下面是一个权限配置示例：让 Codex 可以写入你的工作区文件夹，同时拒绝对文件系统其余部分的读取（有少量例外，由 `:minimal` 决定）。

```toml
default_permissions = "workspace-only"

[permissions.workspace-only]
# By extending the :workspace profile, you get Codex's safeguards to ensure
# paths such as .git/, .agents/, .codex/, and .aws/ within a workspace root
# are read-only while the rest of the folder is writable.
extends = ":workspace"

[permissions.workspace-only.filesystem]
# By default, deny read access to all files on disk.
":root" = "deny"

# Though in practice, a software agent needs to be able to read folders that
# contain common tools, such as `/usr/bin`, to get work done, so grant access
# to a "minimal" set of files and folders, as determined by Codex.
":minimal" = "read"

# By extending the :workspace profile, :tmpdir and :slash_tmp are "write" by
# default, though you can deny access to them altogether, if desired.
":tmpdir" = "deny"
":slash_tmp" = "deny"
```

### 工作区可写但无网络

```toml
default_permissions = "project-edit"

[permissions.project-edit.filesystem]
":minimal" = "read"

[permissions.project-edit.filesystem.":workspace_roots"]
"." = "write"

[permissions.project-edit.network]
enabled = false
```

### 工作区可写并访问公共 Web

```toml
default_permissions = "workspace-net"

[features]
network_proxy = true

[permissions.workspace-net.filesystem]
":minimal" = "read"

[permissions.workspace-net.filesystem.":workspace_roots"]
"." = "write"

[permissions.workspace-net.network]
enabled = true

[permissions.workspace-net.network.domains]
"*" = "allow"
```

仅在你确实想允许公共网络访问时才使用全局 `"*"` allow 规则。deny 规则可以收窄宽泛的白名单。
