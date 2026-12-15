---
title: "企业部署"
linkTitle: "企业部署"
date: 2026-12-15
originalTitle: "Enterprise deployments"
sourceUrl: "https://docs.grok.com/build/enterprise"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：企业部署页覆盖 TUI 版的网络要求、配置管理、认证、安全控制和数据生命周期。网络仅用 HTTPS 443，必需主机为 `cli-chat-proxy.grok.com` 和 `auth.x.ai`，其余主机可按需开放；TLS 1.2/1.3 由 `rustls` 强制，支持标准代理变量。配置分五层优先级：`/etc/grok/managed_config.toml` < `~/.grok/managed_config.toml` < `~/.grok/config.toml` < `~/.grok/requirements.toml` < `/etc/grok/requirements.toml`，`requirements.toml` 中的锁定项不可被覆盖，并兼容读取 Claude Code `managed-settings.json` 的部分策略。认证支持浏览器 OIDC、设备码、外部认证提供者命令和 API key，企业 OIDC 使用 PKCE 与 refresh token，`disable_api_key_auth` 和 `force_login_team_uuid` 可限制登录方式。安全控制包括固定沙箱 profile、`dontAsk`/`acceptEdits` 模式及在根所有来源锁定 `disable_bypass_permissions_mode`；数据经六阶段生命周期，ZDR 按团队启用且推理层不持久化提示、代码与响应。

**保留理由**：记录企业部署的域名与代理要求、五层配置优先级、认证限制策略、安全锁定与 ZDR 数据生命周期等管理细节。

---

企业部署

本页涵盖 Grok Build TUI（`grok`）。关于 Agents 窗口（Agents Window），见[企业](https://docs.grok.com/build/agents-window/enterprise)。[按界面的控制项](https://docs.grok.com/build/agents-window/enterprise/controls-by-surface)比较两者，[合并网络允许列表](https://docs.grok.com/build/agents-window/enterprise/network-configuration#combined-network-allowlist)涵盖两者。

本页涵盖在企业环境中部署 Grok Build 所需的全部内容，包括网络要求、配置管理、认证选项、安全控制和数据生命周期。

## 网络要求

所有连接都使用 HTTPS（端口 443）。以下主机仅用于 Grok Build TUI；如果你的组织还使用 Agents 窗口，请允许[合并列表](https://docs.grok.com/build/agents-window/enterprise/network-configuration#combined-network-allowlist)。

### 必需

这些主机是核心功能所需的：

| 主机 | 用途 |
| --- | --- |
| `cli-chat-proxy.grok.com` | 推理代理、设置 |
| `auth.x.ai` | OAuth2/OIDC 认证 |

如果使用企业 OIDC，还要允许你的 IdP 的域名（例如 `login.microsoftonline.com`）。

### 附加

这些主机支持附加功能，即使被阻止也不影响核心认证和推理：

| 主机 | 用途 | 被阻止时的影响 |
| --- | --- | --- |
| `api.x.ai` | Grok API（直接 API 密钥路径） | 仅在使用 `api_key` 认证而不是推理代理时需要 |
| `code.grok.com` | 远程会话同步、分享、WebSocket 中继 | 会话仅保留在本地；分享链接不可用 |
| `assets.grok.com` | 个人资料图片、UI 资源 | 用户头像不会加载；没有功能影响 |
| `x.ai` | 通过 `curl \| bash` 安装脚本下载 CLI 二进制文件 | 文档中的安装命令会从 `x.ai` 获取脚本并失败。改为从 `https://storage.googleapis.com/grok-build-public-artifacts/cli/unified/install.sh` 获取（Windows 上为 `install.ps1`） |
| `storage.googleapis.com` | CLI 二进制文件的备用 CDN | 仅在 `curl \| bash` 安装期间 `x.ai` 无法访问时需要 |

`x.ai` 和 `storage.googleapis.com` 主机仅用于 shell 脚本安装程序和应用内 `grok update`。如果你通过自己的软件部署工具分发 CLI，则这两个主机都不需要。

### TLS

所有连接都使用 TLS 1.2 或 TLS 1.3，由 `rustls` 强制（不依赖 OpenSSL）。根证书从操作系统信任存储加载。没有办法禁用 TLS。对于执行 TLS 检查的代理，请把代理的 CA 证书安装到操作系统信任存储中。

### 代理支持

CLI 遵循标准代理环境变量（`HTTPS_PROXY`、`HTTP_PROXY`、`NO_PROXY`）。HTTP 连接池默认保持空闲连接 90 秒（`GROK_POOL_IDLE_TIMEOUT_SECS`），推理请求使用 SSE 流式传输，其中每个分块的空闲超时默认为 600 秒。请将代理空闲超时设置为至少 10 分钟，以免在长时间模型响应期间过早断开连接。

## 配置

Grok 从五个层级加载配置，优先级从低到高：

| 优先级 | 来源 | 用途 |
| --- | --- | --- |
| 1（最低） | `/etc/grok/managed_config.toml` | 系统范围的托管配置 |
| 2 | `~/.grok/managed_config.toml` | 每用户的托管配置 |
| 3 | `~/.grok/config.toml` | 用户偏好 |
| 4 | `~/.grok/requirements.toml` | 用户级固定设置 |
| 5（最高） | `/etc/grok/requirements.toml` | 系统级固定设置 |

`requirements.toml` 中的设置不能被较低层级、远程设置或用户配置覆盖——把它用于合规关键策略。所有层级都支持用于按版本条件打补丁的 `[[version_overrides]]` 以及 `$VAR` 展开。

### 用于 MDM 和托管部署的系统级策略

最高优先级的配置层是 `/etc/grok/requirements.toml`。对于通过移动设备管理（MDM）、黄金镜像、配置管理工具或入职脚本大规模管理 Grok 的组织，这是推荐的机制。

**常见部署模式：**

* **MDM / 终端管理**：把 TOML 文件直接推送到受管工作站的 `/etc/grok/` 中。
* **黄金镜像 / AMI**：把策略文件烘焙到用于开发者笔记本电脑或 CI runner 的基础镜像中。

在 `requirements.toml` 中固定的值使用失效即拒绝（fail-closed）的「固定（pin）」机制：它们不能被用户的 `config.toml`、环境变量、远程设置或较低优先级层级覆盖。这使得 `/etc/grok/requirements.toml` 成为合规关键策略的权威来源，例如禁用遥测、强制沙箱配置档、限制工具或固定特定功能标志。

### Claude Code 兼容（可选）

已经使用 Claude Code 并通过 MDM 部署了其 `managed-settings.json` 文件的组织，可以继续依赖该文件。Grok 为了兼容会从中读取一部分策略（权限规则、MCP 服务器允许列表、少数遥测/反馈标志以及市场限制）。

Grok 自己的 `/etc/grok/requirements.toml` 始终优先于 Claude 的 `managed-settings.json` 文件。Claude 兼容层只与 Claude + Grok 混合环境相关；纯 Grok 部署应使用 `requirements.toml` + `config.toml`。

## 认证

Grok Build 支持四种会话认证方法：

| 方法 | 触发方式 | 可刷新 | 最适合 |
| --- | --- | --- | --- |
| 浏览器 OIDC | `grok login`（默认） | 是 | 带浏览器的交互式终端 |
| 设备码（device code） | `grok login --device-auth` | 是 | SSH 会话、容器、无头主机 |
| 外部认证提供商 | 配置中的 `auth_provider_command` | 是 | 企业 IdP、自定义令牌代理 |
| API 密钥 | 环境变量 `XAI_API_KEY` 或配置中的 `model.api_key` | 否 | 脚本、CI/CD、无头自动化 |

当有多个凭据可用时，Grok 按模型解析它们：`model.api_key` > `model.env_key` > 活跃会话令牌 > `XAI_API_KEY`。

### 企业 OIDC

拥有企业身份提供商（Entra ID、Okta、Auth0 等）的组织可以配置 Grok 直接向其认证：

```text
[auth.oidc]
issuer = "https://login.yourcompany.com"
client_id = "your-client-id"
```

也可以通过环境变量：`GROK_OIDC_ISSUER` 和 `GROK_OIDC_CLIENT_ID`。该流程使用 PKCE，并支持用 `refresh_token` 授权自动续期。

### 外部认证提供商

让 Grok 指向一个在 stdout 输出令牌的可执行文件：

```text
[auth]
auth_provider_command = "/usr/local/bin/your-auth-provider"
```

该命令必须打印裸令牌字符串或 JSON：`{"access_token": "...", "refresh_token": "...", "expires_in": 3600}`（`refresh_token` 和 `expires_in` 是可选的）。

Grok 按两种约定运行该命令，并设置 `GROK_AUTH_EXPIRED` 来区分它们。在 Grok 已持有凭据的后台刷新中，它为 `1`：没有人在看，命令只有几秒钟时间，随后 Grok 会杀掉它——因此请静默签发令牌或以非零退出，绝不要等待输入。在登录时它未设置，此时有用户在场，命令的 stderr 会显示给他们，浏览器往返或设备码最多有 300 秒。命令在 `GROK_AUTH_EXPIRED=1` 时立即退出而不是提示，才能快速交接给登录界面。

### API 密钥

对于 CI/CD 和无头自动化，设置 `XAI_API_KEY` 环境变量——无需配置文件：

```bash
export XAI_API_KEY="xai-..."
grok -p "Review this diff" --output-format json --always-approve
```

在长期使用的开发者工作站上，你也可以在 `~/.grok/config.toml` 中把密钥绑定到特定模型：

```text
[model.grok-build]
api_key = "xai-..."

[models]
default = "grok-build"
```

关于输出格式和 CLI 标志，见[无头模式与脚本](https://docs.grok.com/build/cli/headless-scripting)。

### 设备码

对于没有浏览器的环境（SSH、容器、云开发机），设备码登录遵循 RFC 8628：

```bash
grok login --device-auth
```

Grok 会打印一个 URL 和一个简短的用户码。在任何带浏览器的设备上完成登录。

### 限制登录方法

有两项策略控制用户的认证方式。在 `requirements.toml` 中设置它们，以便用户的 `config.toml`、环境变量或远程设置无法覆盖它们。

`disable_api_key_auth` 强制使用交互式 IdP 登录。`xai.api_key` 方法不再提供也不被接受，并且在请求时第一方 Grok API 密钥会被替换为 IdP 会话令牌，因此遗留的 `XAI_API_KEY` 或按模型的密钥无法跳过 SSO。第三方（BYOK）端点继续工作，因为它们的 `base_url` 不在 `x.ai` 上；请通过你自己的提供商 IAM 限制它们。

```text
[grok_com_config]
disable_api_key_auth = true
```

`force_login_team_uuid` 把登录固定到某个团队。令牌的团队主体必须匹配配置的值，因此个人登录或登录到错误团队会被拒绝并报错，且不会向 `auth.json` 写入任何内容。你可以设置单个团队 UUID 或一个列表，若为列表则允许列表中的任何团队；空列表拒绝所有登录。设置此项也会开启 `disable_api_key_auth`，因为裸 API 密钥不携带团队成员资格。

```text
[grok_com_config]
force_login_team_uuid = "<your-team-uuid>"
# Or allow several teams:
# force_login_team_uuid = ["<team-a-uuid>", "<team-b-uuid>"]
```

该值是团队的 UUID，访问令牌将其作为登录主体携带。每次发出或复用会话时都会执行检查，包括缓存的令牌和静默刷新。不再符合要求的会话会被清除，因此用户必须重新登录。运行 `grok inspect` 查看加载了哪项登录策略。

如果你从 Claude Code 迁移，`forceLoginMethod` 对应 `disable_api_key_auth`，`forceLoginOrgUUID` 对应 `force_login_team_uuid`，后者接受团队 UUID。

## 安全控制

日常的[权限](https://docs.grok.com/build/features/permissions)（模式、allow/deny 规则）和[沙箱](https://docs.grok.com/build/features/sandbox)配置档同样适用于单台机器和托管部署。本节涵盖企业专属策略：固定、无头模式以及锁定关闭始终批准。

### 沙箱

配置档、自定义 `sandbox.toml` 以及沙箱与权限的关系见[沙箱](https://docs.grok.com/build/features/sandbox)。在 `requirements.toml` 中固定一个配置档：

```text
[sandbox]
profile = "workspace"
```

### 权限

Ask、auto 和 always-approve，以及 CLI 的 `--allow` / `--deny` 和配置规则，见[权限](https://docs.grok.com/build/features/permissions)。对于 CI 和无头运行，还有两种模式很重要：

| 模式 | 行为 | 典型用途 |
| --- | --- | --- |
| `dontAsk` | 静默拒绝任何没有显式允许规则的操作 | 无头、CI |
| `acceptEdits` | 自动批准文件编辑；shell 命令会提示 | 半自动化工作流 |

无头运行示例：

```bash
grok -p "Review the API changes" \
  --permission-mode dontAsk \
  --allow 'Bash(git *)' \
  --allow 'Bash(gh *)' \
  --allow 'Read' \
  --allow 'Grep' \
  --deny 'Bash(rm -rf *)' \
  --sandbox strict
```

**锁定绕过权限模式**

在 `[ui]` 下设置 `disable_bypass_permissions_mode = true`，在整个部署中关闭始终批准（绕过权限）。这会阻止所有重新开启它的方式：`--yolo` 和 `--permission-mode bypassPermissions` 标志、会话内切换（Ctrl+O、`/always-approve` 以及 Shift+Tab 模式循环）、客户端提供的 yolo 设置，以及 `*` 或 `**` 这类通配 `allow` 规则。拒绝规则仍然适用，未设置锁定时行为不变。

```text
[ui]
disable_bypass_permissions_mode = true
```

为了抵抗篡改，该锁只从由 root 拥有的来源（`/etc/grok/requirements.toml` 或系统层）生效，而不是用户可写的 `~/.grok/requirements.toml`。Claude Code 的 `managed-settings.json` 中的 `disableBypassPermissionsMode: "disable"` **不会**应用为 grok 的始终批准——grok 会遵循该文件的权限规则、MCP 允许列表和市场限制，但开发者的 `--yolo` / `[ui] permission_mode` / 运行时切换仍然生效。这可以避免 grok 继承主机的 Claude Code 锁定（例如由 AppSec 加固的共享集群）；要在 grok 中禁用始终批准，请在 grok 自己的 `requirements.toml` 中设置 `disable_bypass_permissions_mode = true`。

## 隐私与数据生命周期

### 数据生命周期

会话让数据经历六个阶段：

1. **用户输入**：提示词和文件内容在本地组装。
2. **传输**：通过 TLS 1.2/1.3 发送到推理代理。
3. **推理**：代理转发给模型。ZDR 组织通过专用的服务身份路由，跳过日志记录。
4. **工具执行**：在用户本地沙箱环境中进行。
5. **响应**：通过同一 TLS 连接流式返回。
6. **会话结束**：对于 ZDR 组织，推理层不持久化任何提示词、代码或响应。本地会话历史存储在 `~/.grok/`。

### 零数据保留

ZDR 在团队级别强制执行。当为团队或企业启用时，使用 Grok Build 会实现零数据保留。ZDR 下的视频工具需要用户提供的输出存储——见 [ZDR 下的视频输出存储](https://docs.grok.com/build/settings/zdr-video-storage)。
