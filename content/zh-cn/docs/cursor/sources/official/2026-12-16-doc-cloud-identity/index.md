---
title: "OIDC 身份令牌"
linkTitle: "OIDC 令牌"
date: 2026-12-16
originalTitle: "OIDC tokens"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/identity"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：云 agent 可从运行所在机器通过本地 Unix socket 铸造短期 OIDC JWT，用以来假定云角色或调用内部服务而无需存放长期凭证；socket 路径由 `CURSOR_AGENT_SOCKET` 给出，托管 VM 上恒为 `/run/cursor/api.sock`。请求为 `POST /v1/tokens/oidc`，必须带 `Content-Type: application/json`，请求体上限 4 KB；`aud` 必填且最长 512 字符，`nonce` 与 `sub_claim` 可选，`sub_claim` 目前支持 `team_id`、`organization_id`、`environment_id`，不支持的名称被拒绝，某项 claim 对该 agent 无值时铸造会失败。令牌有效期为 5 分钟且无刷新端点，签名算法为 RS256；验证方应使用 issuer `https://api.cursor.com` 和 JWKS `https://api.cursor.com/keys`，检查 `iss`、`aud`、`nbf`（`iat - 5`）、`exp`（`iat + 300`）等字段。自托管 worker 需在命令中加 `--identity-socket`（默认关闭）才提供同一 API，令牌带 `agent_runtime: self_hosted`，托管 VM 令牌带 `agent_runtime: managed`。池控制器可在 claim 响应中获得 claim token，同样有效 5 分钟，使用独立 issuer `https://api.cursor.com/self-hosted/claims`；每个被 claim 的 agent 每分钟最多铸造 30 个令牌，突发上限为托管 VM 5 个、自托管 worker 10 个，socket 最多同时接受 8 个连接。

**保留理由**：记录 OIDC 令牌铸造的本地接口、请求与 claim 约束、有效期与验证端点、自托管交换机、claim token 差异及速率限制。

---

OIDC 令牌

云 agent（Cloud Agents）可以从运行该 agent 的机器上铸造短期的 [OIDC](https://openid.net/specs/openid-connect-core-1_0.html) JWT，并用它们来假定云角色或调用内部服务，而不需要在[密钥（Secrets）](https://docs.grok.com/build/agents-window/cloud-agent/security-network#secret-protection)中存放长期凭证。

agent 通过其终端工具调用此 API。你不需要自己运行这些请求。

要让 agent 铸造令牌，请在提示词中包含：

```text
To mint OIDC tokens, follow the instructions at
/build/agents-window/cloud-agent/identity
```

此 API 是运行 agent 的机器上的本地 API。它与 [Cloud Agents API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints) 无关，后者使用 Grok Build API 密钥并从该机器外部管理 agent。在托管 VM 上，这个 socket 还提供 [agent 元数据](https://docs.grok.com/build/agents-window/cloud-agent/metadata)。

托管的 Cloud Agent VM 提供令牌 socket。它们铸造的每个令牌都带有 `agent_runtime: Managed`。[自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted) worker 在以 `--identity-socket` 启动时提供该 socket。它们的令牌带有 `agent_runtime: self_hosted`。见[自托管 worker](#self-hosted-workers)。

池控制器（pool controller）还可以在任何 worker 启动之前，从认领（claim）响应中获取令牌。见 [claim 令牌](#claim-tokens)。

## 工作方式

1. agent 调用本地 socket，请求一个带有验证方所期望受众（audience）的令牌。
2. Grok Build 签发一个绑定到该 agent 及其所有者的 RS256 JWT。
3. agent 把 JWT 发送到你的云或验证方（AWS STS、GCP、Azure、Vault 或你运行的服务）。
4. 验证方对照 Grok Build 发布的 JWKS 检查签名，并根据 `sub`、`team_id` 或 `cloud_agent_id` 等声明（claim）进行授权。

## 铸造令牌

agent 通过位于 `CURSOR_AGENT_SOCKET` 路径的 Unix socket 铸造令牌（在托管 VM 上，该变量始终设为 `/run/cursor/api.sock`；在自托管 worker 上，该路径会随被认领的 agent 而变化）。

```bash
curl --unix-socket "${CURSOR_AGENT_SOCKET}" \
  -H 'Content-Type: application/json' \
  -d '{"aud":"sts.amazonaws.com"}' \
  http://cursor-agent/v1/tokens/oidc
```

请求是通过 Unix socket 的 HTTP。URL 中的主机名会被忽略。

当验证方期望重放绑定（replay binding）时，包含可选的 `nonce`：

```bash
curl --unix-socket "${CURSOR_AGENT_SOCKET}" \
  -H 'Content-Type: application/json' \
  -d '{"aud":"https://oidc.example.com","nonce":"unpredictable-value"}' \
  http://cursor-agent/v1/tokens/oidc
```

### 请求

通过 Unix socket 发送 `POST /v1/tokens/oidc`。必须带 `Content-Type: application/json`。请求体上限为 4 KB。

| 字段 | 必填 | 说明 |
| :--- | :--- | :--- |
| `aud` | 是 | 验证方检查的受众字符串。可打印 ASCII，不含空白，最长 512 个字符。示例：`sts.amazonaws.com`、`https://oidc.example.com`。 |
| `nonce` | 否 | 会原样回显到 JWT `nonce` 声明中的不透明字符串。最长 512 个字符。 |
| `sub_claim` | 否 | 要以 `<name>:<value>` 形式放入 `sub` 的 claim 名称，适用于只匹配 `sub` 和 `aud` 的验证方。最长 64 个字符。发现文档在 `x_cursor_sub_claims_supported` 中列出支持的名字；目前支持 `team_id`、`organization_id` 和 `environment_id`。不支持的名称会被拒绝。如果该 claim 对该 agent 没有值（例如个人账户上的 `team_id`），铸造会失败，而不会回退到默认 subject。 |

Grok Build 不对受众做白名单。你的验证方必须拒绝意外的 `aud` 值。

### 响应

```json
{
  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6Ii4uLiJ9...",
  "expires_at": 1785500000
}
```

| 字段 | 说明 |
| :--- | :--- |
| `token` | 签名的 JWT。 |
| `expires_at` | 以 Unix 秒表示的过期时间。与 JWT `exp` 声明一致。 |

令牌有效期为 **5 分钟**。没有刷新端点。需要新令牌时重新铸造。

### 声明何时出现

[安装脚本](https://docs.grok.com/build/agents-window/cloud-agent/setup)可以在同一 socket 上铸造。令牌只包含铸造时具有值的声明：`turn_id` 和 `turn_start` 在编码回合开始前不存在，`branch_name` 在运行记录分支之前不存在。所有者、团队和仓库声明从 agent 创建时起就已设置。

如果启动后立即找不到 socket，请重试连接。

## 自托管 worker

[自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted) worker 在以 `--identity-socket` 启动时提供同一 API：

```bash
cursor-agent worker --pool gpu --identity-socket start
```

该标志默认关闭。在 worker 命令中传递它，放在 `start` 之前。池 worker 和 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) worker 使用同一标志。在 My Machines worker 上省略 `--pool`：

```bash
cursor-agent worker --identity-socket start
```

设置该标志后，worker 会为每个被认领的 agent 打开一个 socket，并在该 agent 的 shell 中把 `CURSOR_AGENT_SOCKET` 设为该 socket 的路径。请求和响应契约及错误码与托管 VM 一致。[速率限制和错误](#rate-limits-and-errors)列出了两者的铸造限制。

这些令牌带有 `agent_runtime: self_hosted` 以及相同的所有者、团队和仓库声明。worker 提供令牌 API。它不提供 [agent 元数据](https://docs.grok.com/build/agents-window/cloud-agent/metadata)。任何以该 worker 的 OS 用户身份运行的进程都可以在该认领的 socket 上铸造。见[信任模型](#trust-model)。

## 验证令牌

把这些 URL 发布给你的身份提供方或资源服务器：

| 端点 | URL |
| :--- | :--- |
| 签发方（Issuer） | `https://api.cursor.com` |
| 发现文档（Discovery） | `https://api.cursor.com/.well-known/openid-configuration` |
| JWKS | `https://api.cursor.com/keys` |

[claim 令牌](#claim-tokens)使用不同的签发方。

```bash
curl -sS https://api.cursor.com/.well-known/openid-configuration
curl -sS https://api.cursor.com/keys
```

发现文档遵循 [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)。令牌在 agent VM 上铸造，因此发现文档中没有 `authorization_endpoint` 或 `token_endpoint`。

> [!NOTE]
> 较旧的签发方 URL
>
> Grok Build 仍在
> `https://api2.cursor.sh/cloud-agent/identity` 提供第二份发现文档。铸造的令牌不再携带
> 该签发方。请将验证方指向 `https://api.cursor.com`。

至少检查：

* 使用 RS256 和 JWKS 中的 `kid` 验证签名
* `iss` 是 `https://api.cursor.com`
* `aud` 是你的服务期望的受众
* 在允许小幅时钟偏差的情况下检查 `nbf` / `exp`（`nbf` 比 `iat` 早 5 秒）
* `sub` 或你的策略使用的其他声明

发现文档包含 `x_cursor_audience_bound: true`。每个令牌都是为调用方提供的 `aud` 铸造的。不要接受为其他受众签发的令牌。发现文档还发布 `x_cursor_sub_claims_supported`，即铸造请求可以通过 `sub_claim` 投影到 `sub` 的 claim 名称。

## JWT 声明

头部：`alg=RS256`、`typ=JWT`，外加 `kid`。

| 声明 | 始终存在 | 说明 |
| :--- | :--- | :--- |
| `iss` | 是 | `https://api.cursor.com`，或在 [claim 令牌](#claim-tokens)上为 `https://api.cursor.com/self-hosted/claims`。 |
| `sub` | 是 | 稳定的所有者 subject：默认 `user:<id>` 或 `service_account:<id>`，或在铸造请求设置了 `sub_claim` 时为 `<claim>:<value>`（例如 `team_id:123`）。不是邮箱。 |
| `aud` | 是 | 铸造请求中的受众。 |
| `iat` | 是 | 签发时间，Unix 秒。 |
| `nbf` | 是 | 生效时间（`iat - 5`）。 |
| `exp` | 是 | 过期时间（`iat + 300`）。 |
| `jti` | 是 | 每次铸造的唯一 id。 |
| `cloud_agent_id` | 是 | Cloud Agent id（`bcId`）。 |
| `nonce` | 否 | 仅在铸造请求包含时出现。 |
| `agent_runtime` | 是 | 托管 Cloud Agent VM 上为 `managed`，[自托管机器](#self-hosted-workers) worker 上为 `self_hosted`。 |
| `worker_id` | 仅自托管 | 自托管 worker 的 id：提供该 socket 的 worker，或一次[认领](#claim-tokens)的 `workerId`。 |
| `owner_email` | 已知时 | 小写用户邮箱。白名单优先使用 `sub` 或 `owner_user_id`；邮箱可能变化。 |
| `owner_user_id` | 已知时 | Grok Build 用户 id，十进制字符串。 |
| `owner_service_account_id` | 已知时 | 当服务账户拥有该 agent 时为其服务账户 id。 |
| `team_id` | 已知时 | 所属团队 id，十进制字符串。 |
| `turn_id` | 回合活跃时 | 本次编码回合的 id。不同于 `cloud_agent_id`（后者是 Cloud Agent id（`bcId`））。 |
| `turn_start` | 回合活跃时 | 运行开始时间，Unix 秒。 |
| `repo_url` | 已知时 | 主仓库，格式为 `host/path`，例如 `github.com/acme/widgets`。主机名小写，不含 scheme、凭证、端口、查询串或 `.git` 后缀。在多仓库 agent 上，这只是主仓库。 |
| `repo_urls` | 已知时 | 工作区中的每个仓库，形式同 `repo_url`。主仓库排在最前，其余排序。仅在集合已知完整时出现。缺失表示集合未知，而不是只有一个仓库。 |
| `repo_count` | 已知时 | `repo_urls` 中的条目数。恰好在 `repo_urls` 出现时出现。当你的验证方只能匹配单个值时，把它与 `repo_url` 一起使用（`repo_count == 1`）。 |
| `branch_name` | 已知时 | 当前分支。 |
| `environment_id` | 已知时 | 本次运行使用的 Grok Build 环境 id。 |
| `source` | 已知时 | agent 的启动方式，例如 `WEBSITE`、`API`、`SLACK` 或 `AUTOMATIONS`。 |
| `automation_id` | 自动化时 | 当 `source` 为 automations 时的自动化 id。 |

`repo_url` 是主仓库。要把 agent 限制在特定仓库，用 `repo_urls` 固定完整集合。

## claim 令牌

[池控制器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#build-your-own-controller)在[认领待处理请求](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#claim-a-pending-request)时可以在任何 worker 启动之前获取令牌。该令牌告诉你的系统这次认领属于哪个 agent 和哪个所有者，以便你在创建机器或授予凭证之前检查两者。控制器用它自己的服务账户 API 密钥请求该令牌。不涉及 socket。内置控制器在每次认领时通过 [`--identity-audience`](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#identity-tokens) 请求令牌。

### 请求 claim 令牌

在认领请求体中加入 `identityToken`。`audience` 必填。每次认领都发送新的 `nonce`。

```bash
curl --request POST \
  --url "https://api.cursor.com/v0/private-workers/claim" \
  -u "$CURSOR_API_KEY:" \
  --header 'Content-Type: application/json' \
  --data '{
    "id": "bc-00000000-0000-0000-0000-000000000002",
    "workerId": "pw_123",
    "identityToken": {
      "audience": "https://provisioner.example.com",
      "nonce": "3f9c1e7a-claim-pw_123"
    }
  }'
```

响应在 `identityToken.token` 中携带 JWT：

```json
{
  "id": "bc-00000000-0000-0000-0000-000000000002",
  "workerId": "pw_123",
  "identityToken": {
    "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6Ii4uLiJ9...",
    "expiresAt": "2026-10-02T21:05:00.000Z"
  }
}
```

claim 令牌有效期为 **5 分钟**，且 `expiresAt` 与 JWT `exp` 声明一致。如果 Grok Build 无法签发令牌，则什么都不会被认领。[认领待处理请求](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#claim-a-pending-request)列出了字段限制、错误码，以及认领响应丢失时该怎么做。

### claim 令牌签发方

claim 令牌有自己独立的签发方。在 socket 上铸造的令牌保留 `https://api.cursor.com`。两个签发方发布相同的 JWKS。

| 端点 | URL |
| :--- | :--- |
| 签发方 | `https://api.cursor.com/self-hosted/claims` |
| 发现文档 | `https://api.cursor.com/self-hosted/claims/.well-known/openid-configuration` |
| JWKS | `https://api.cursor.com/keys` |

claim 发现文档列出的 `claims_supported` 与根文档相同。其 `x_cursor_sub_claims_supported` 为空，因为 claim 请求不接受 `sub_claim`。

为 `https://api.cursor.com` 配置的验证方或身份提供方（例如 [AWS IAM 示例](#aws-iam-example)）会拒绝 claim 令牌。只把 claim 签发方添加到应该接受它们的服务。

claim 令牌携带的 [JWT 声明](#jwt-claims)与 socket 令牌相同，区别如下：

* `iss` 是 `https://api.cursor.com/self-hosted/claims`。
* `agent_runtime` 是 `self_hosted`。
* `worker_id` 是认领请求中的 `workerId`。
* `sub` 和所有者声明指向该 agent 的所有者，而不是发起认领的服务账户。`sub` 始终是 `user:<id>` 或 `service_account:<id>`。

### 验证 claim 令牌

至少检查：

* 使用 RS256 和 JWKS 中的 `kid` 验证签名
* `iss` 是 `https://api.cursor.com/self-hosted/claims`
* `aud` 是你发送的受众
* 在允许小幅时钟偏差的情况下检查 `nbf` / `exp`
* `nonce` 是你随本次认领发送的值
* `cloud_agent_id` 是被认领的 `id`，且 `worker_id` 是被认领的 `workerId`
* `team_id` 是你的团队

通过 `sub` 或 `owner_user_id` 识别用户，而不是 `owner_email`。邮箱可能变化。

Grok Build 不跟踪令牌是否被使用过。要让每个令牌只能使用一次，存储其 `jti`（或你的 nonce），并在令牌过期前拒绝重复使用。

## 信任模型

令牌标识的是 Cloud Agent 运行，而不是机器上的某个特定进程。任何能访问该 socket 的进程都可以铸造令牌：agent、它运行的代码以及 hooks。请按你会授予整次运行的权限来划定权限范围。

你不能选择令牌属于哪个 agent。Grok Build 从这次运行填充声明，因此机器上的进程无法为其他 agent 铸造令牌。

在自托管 worker 上，agent 和 worker 进程以同一个 OS 用户运行。任何以该用户身份运行的进程都可以为被认领的运行铸造令牌。请按你会授予该用户在这台机器上的权限来划定角色范围。

[claim 令牌](#claim-tokens)指定被认领的 agent 及其所有者。任何持有池的服务账户密钥的人，都可以在该密钥的仓库作用域内认领团队的待处理请求，并获得一个指明启动每个请求的团队成员名字的令牌。把密钥保留在控制器上，并且只为你期望的受众接受 claim 令牌。

## 速率限制和错误

每个被认领的 agent 每分钟最多可铸造 **30 个令牌**。托管 VM 允许最多 5 个令牌的突发，之后每分钟 25 个。自托管 worker 允许最多 10 个的突发。socket 最多同时接受 8 个连接。在托管 VM 上，这 8 个连接与 [agent 元数据](https://docs.grok.com/build/agents-window/cloud-agent/metadata)共享。请缓存令牌直到过期，而不是每次调用都铸造。

对 `429`、`503`、`500`、`502` 和 `504` 进行退避重试。把 `403` 视为致命错误：该 agent 不允许铸造。

错误体带有机器可读的代码。无效请求错误（400、404、405、413 和 415）还会包含一个重述完整请求契约的 `usage` 字符串。速率限制和饱和错误只保留代码：

```json
{ "error": "invalid_aud", "usage": "POST /v1/tokens/oidc ..." }
```

```json
{ "error": "rate_limited" }
```

| HTTP | `error` | 何时 |
| :--- | :--- | :--- |
| 400 | `invalid_json`、`invalid_aud`、`invalid_nonce` 或 `invalid_sub_claim` | 请求体无效 |
| 404 | `not_found` | 路径错误 |
| 405 | `method_not_allowed` | 不是 `POST` |
| 413 | `body_too_large` | 请求体超过 4 KB |
| 415 | `invalid_content_type` | 缺少或非 JSON 的 `Content-Type` |
| 429 | `rate_limited` | 超出每 agent 的铸造配额；遵守 `Retry-After` |
| 503 | `saturated` | 连接过多；遵守 `Retry-After` |
| 500 | `host_error` | 内部错误；重试 |
| 502 / 504 | `backend_unreachable` | Grok Build 无法铸造令牌；重试 |
| 其他 | `backend_error` | Grok Build 拒绝了铸造。`400` 表示修正请求（例如不支持的 `sub_claim`，或该 agent 没有对应值的 claim）。`403` 是致命错误。`503` 可重试。 |

## AWS IAM 示例

当你想让 AWS 使用 `AssumeRoleWithWebIdentity` 信任 Grok Build 签名的 JWT 时，使用 OIDC。更简单的托管 assume-role 流程（External ID + `CURSOR_AWS_ASSUME_IAM_ROLE_ARN`）见[使用 AWS IAM 角色](https://docs.grok.com/build/agents-window/cloud-agent/security-network#using-aws-iam-roles)。

1. 创建一个 IAM OIDC 身份提供方，其 URL 为 `https://api.cursor.com`。
2. 把受众设为 `sts.amazonaws.com`（或你的角色期望的其他受众）。
3. 仅为你打算允许的 subject 和团队信任该角色。

示例信任策略：

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/api.cursor.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "api.cursor.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "api.cursor.com:sub": "user:*"
        }
      }
    }
  ]
}
```

用精确的 `sub` 收紧它，例如单个用户用 `user:42`，或以服务账户运行的 agent 用 `service_account:<id>`。AWS 信任策略只匹配 `aud` 和 `sub`，因此要用 `"sub_claim":"team_id"` 铸造并匹配投影后的 subject，把信任限定到团队：

```json
"StringEquals": {
  "api.cursor.com:aud": "sts.amazonaws.com",
  "api.cursor.com:sub": "team_id:123"
}
```

托管令牌和自托管令牌在信任策略中看到相同的 `aud` 和 `sub`。你不能把 `agent_runtime` 放进 `sub`。

提供方创建和指纹（thumbprint）请遵循当前的 [AWS IAM OIDC](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) 说明。

agent 用 `"aud":"sts.amazonaws.com"`（当信任策略匹配团队 subject 时再加 `"sub_claim":"team_id"`）铸造，并把 JWT 传给 STS。如果你使用[网络允许列表](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)，请允许 `sts.amazonaws.com`（以及你调用的任何区域 STS 主机）。

## 其他验证方

同样的令牌适用于任何兼容 OIDC 的验证方：

* **GCP** Workload Identity Federation
* **Azure** 联合凭证（federated credentials）/ Entra ID
* **Vault** JWT/OIDC 认证
* 验证 RS256 JWT 的内部 API

把提供方指向发现 URL，要求你的受众，并根据 `sub`、`team_id` 或 `cloud_agent_id` 等声明进行授权。要把 agent 限制在特定仓库，用 `repo_urls` 固定完整集合；`repo_url` 只命名主仓库。

铸造只使用本地 socket。与 AWS、GCP、Azure 或你的服务交换 JWT 仍然需要到这些主机的出站网络访问。

## 相关页面

* [Agent 元数据](https://docs.grok.com/build/agents-window/cloud-agent/metadata)用于托管 VM socket 上的键值运行元数据
* [密钥与网络](https://docs.grok.com/build/agents-window/cloud-agent/security-network)用于仪表盘密钥和出站控制
* [云 agent 设置](https://docs.grok.com/build/agents-window/cloud-agent/security-network#using-aws-iam-roles)用于托管的 AWS 角色假定
* [安全概览](https://docs.grok.com/build/agents-window/cloud-agent/security)用于隔离和访问模型
* [服务账户](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)当 agent 以团队服务账户运行
