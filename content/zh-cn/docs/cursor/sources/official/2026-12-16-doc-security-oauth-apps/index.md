---
title: "OAuth 应用"
linkTitle: "OAuth 应用"
date: 2026-12-16
originalTitle: "OAuth applications"
sourceUrl: "https://docs.grok.com/build/agents-window/security/oauth-applications"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：OAuth 应用允许外部软件在用户于同意页批准一组 scopes 后代表用户调用 Grok Build，使用 OAuth 2.0 授权码流程加 PKCE；当前仅面向部分合作伙伴开放。团队管理员在 dashboard 的 OAuth Applications 页面注册应用，客户端 ID 以 `oauth_client_` 开头，每个应用最多 10 个重定向 URI，必须是绝对 HTTPS 地址，开发时 localhost 允许 HTTP。授权码 5 分钟内有效且只能使用一次，访问令牌有效 1 小时，刷新令牌在 90 天未成功刷新后失效且自同意起不超过 365 天，每次刷新都会签发新刷新令牌并使旧令牌作废。文档还列出授权、令牌刷新、内省和撤销端点及错误格式；禁用应用会撤销用户已授予的访问和已签发令牌，但 dashboard 的 Authorized apps 不列出 OAuth 应用，也没有按用户的控制。

**保留理由**：记录了 OAuth 应用的注册限制、scope 分组、令牌生命周期、端点与管理员管理动作。

---

OAuth 应用（OAuth applications）

OAuth 应用（OAuth application）让你构建的软件在 Grok Build 用户同意的情况下代表该用户行动。用户在 Grok Build 同意页面上批准一组 scope（作用域），你的应用就会收到一个只能用于这些 scope 的访问令牌（access token）。无需任何人共享密码或 API 密钥。

> [!NOTE]
>
> OAuth 应用目前仅面向部分合作伙伴开放。如需抢先体验，请联系你的客户经理。

Grok Build 使用带 PKCE 的 OAuth 2.0 授权码流程（authorization code flow with PKCE）。团队管理员在[仪表盘（dashboard）](https://grok.com/dashboard/oauth-applications)的 **OAuth Applications**（OAuth 应用）页面注册应用。

当用户在访问你的应用、并且你存储客户端密钥（client secret）时，使用 OAuth 应用。如果你的后端只为本团队或本组织的成员行动，请改用[受信任签发方（trusted issuer）](https://docs.grok.com/build/agents-window/security/trusted-issuers)。管理员批准一次后，成员不会再看到同意页面。见[何时使用受信任签发方（When to use a trusted issuer）](https://docs.grok.com/build/agents-window/security/trusted-issuers#when-to-use-a-trusted-issuer)。

## 注册应用

1. **开始创建新应用**

   在 **OAuth Applications**（OAuth 应用）页面选择 **New application**（新建应用）。

2. **填写详细信息**

   为应用填写 **Name**（名称）。用户会在同意屏幕上看到该名称以及可选的 **Logo**（标志）。在 **Redirect URIs**（重定向 URI）下，添加每个可以接收授权响应的 URI。

3. **选择 scope**

   选择该应用可以请求的 scope。选择能满足需求的最小集合。

4. **创建并保存凭据**

   选择 **Create application**（创建应用）。把 **Client ID**（客户端 ID）和客户端密钥复制到你的密钥管理器中。客户端 ID 以 `oauth_client_` 开头。

> [!NOTE]
>
> 将 OAuth 客户端视为生产凭据。使用精确的重定向 URI，授予最小且实用的 scope 集合，并将客户端密钥保存在密钥管理器中。

### 重定向 URI（Redirect URIs）

Grok Build 只会把授权响应发送到与列表中某一项完全匹配的 URI。

* 一个应用最多可以有 10 个重定向 URI。
* 每个都必须是绝对的 HTTPS URL。开发期间允许对 `localhost` 使用 HTTP。
* URI 不能包含凭据或片段（fragment）。

### Scope

scope 按所访问资源归属分为三组：

| 分组 | 访问权限 |
| :--- | :--- |
| **个人账户** | 授权者本人拥有的资源。 |
| **团队** | 仅限授权过程中用户明确选择的团队。 |
| **组织** | 仅限授权过程中用户明确选择的组织。 |

用户必须拥有所请求的每一项权限，才能批准访问。应用不能利用同意来获得其用户不具备的访问权限。大多数 [API 密钥权限](https://docs.grok.com/build/agents-window/security/api-keys#permissions)可作为 scope 提供。有五个不可用：**Run Cloud Agents**（运行云智能体）、**Use Grok Bot**（使用 Grok Bot）、**Sign in to the Grok Build CLI and SDK**（登录 Grok Build CLI 和 SDK）、**View model access**（查看模型访问权限）和 **Manage model access**（管理模型访问权限）。

## 授权用户

流程分为三步：把用户发送到 Grok Build，接收授权码，再用授权码换取令牌。

```text
User              Your application               Grok Build
 |  Connect Grok Build  |                             |
 |--------------------->|                             |
 |  Redirect to /oauth/authorize                      |
 |<---------------------|                             |
 |  Sign in and approve scopes                        |
 |--------------------------------------------------->|
 |                      |  Redirect with code, state  |
 |                      |<----------------------------|
 |                      |  POST /oauth/applications/token
 |                      |---------------------------->|
 |                      |  Access and refresh tokens  |
 |                      |<----------------------------|
 |                      |  API request with token     |
 |                      |---------------------------->|
```

### 1. 请求授权

创建一个 43 到 128 个字符的 PKCE 代码校验值（code verifier）及其 S256 代码挑战值（code challenge）。然后把用户的浏览器发送到授权端点：

```text
https://cursor.com/oauth/authorize
  ?response_type=code
  &client_id=YOUR_CLIENT_ID
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &scope=agent%3A%2A
  &state=RANDOM_STATE
  &code_challenge=YOUR_CODE_CHALLENGE
  &code_challenge_method=S256
```

| 参数 | 必填 | 说明 |
| :--- | :--- | :--- |
| `response_type` | 是 | 必须是 `code`。 |
| `client_id` | 是 | 应用的客户端 ID。 |
| `redirect_uri` | 是 | 必须与已注册的重定向 URI 完全匹配。 |
| `scope` | 是 | 以空格分隔的 scope。每个都必须是该应用注册过的。 |
| `state` | 是 | 一个不可猜测的值，用户返回时你要校验它。 |
| `code_challenge` | 是 | 由代码校验值推导出的 PKCE 挑战值。 |
| `code_challenge_method` | 是 | 必须是 `S256`。 |

示例请求的是 `agent:*`，这是个人账户上 **Run agents**（运行智能体）的 scope。

### 2. 接收授权码

用户登录 Grok Build，并看到一个包含应用名称、标志和所请求 scope 的同意屏幕。对于团队 scope，用户选择要包含哪些团队。

用户批准后，Grok Build 会带着 `code` 和 `state` 重定向到你的 `redirect_uri`。用户拒绝时，重定向会带上 `error=access_denied`。继续之前，检查 `state` 是否与你发送的值一致。

授权码在 5 分钟后过期，且只能使用一次。

### 3. 用授权码换取令牌

从你的服务器把授权码和代码校验值发送到令牌端点。请求使用表单编码。

```bash
curl -X POST https://api2.cursor.sh/oauth/applications/token \
  -u "YOUR_CLIENT_ID:YOUR_CLIENT_SECRET" \
  -d grant_type=authorization_code \
  -d code=AUTHORIZATION_CODE \
  -d code_verifier=YOUR_CODE_VERIFIER \
  --data-urlencode "redirect_uri=https://app.example.com/callback"
```

```json
{
  "access_token": "ACCESS_TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "REFRESH_TOKEN",
  "scope": "agent:*"
}
```

如所示使用 HTTP Basic 对客户端进行认证，或在表单正文中发送 `client_id` 和 `client_secret`。不要同时发送两者。

在 API 请求中把访问令牌作为 Bearer 令牌发送：

```bash
curl https://api.cursor.com/v1/agents \
  -H "Authorization: Bearer ACCESS_TOKEN"
```

## 刷新访问令牌

访问令牌有效期为 1 小时。使用刷新令牌（refresh token）获取新的访问令牌。

```bash
curl -X POST https://api2.cursor.sh/oauth/applications/token \
  -u "YOUR_CLIENT_ID:YOUR_CLIENT_SECRET" \
  -d grant_type=refresh_token \
  -d refresh_token=REFRESH_TOKEN
```

每次刷新都会返回一个新的刷新令牌，并使旧令牌失效。每次都要保存新令牌。已失效的刷新令牌不能再次使用。此时请求会以 `invalid_grant` 失败。

| 凭据 | 生命周期 |
| :--- | :--- |
| 授权码 | 5 分钟，单次使用 |
| 访问令牌 | 1 小时 |
| 刷新令牌 | 90 天未成功刷新即失效，且自同意起绝不超过 365 天 |

刷新令牌过期后，让用户重新走一遍授权流程。

## 检查或撤销令牌

要检查令牌是否仍然有效，调用内省（introspection）端点：

```bash
curl -X POST https://api2.cursor.sh/oauth/introspect \
  -u "YOUR_CLIENT_ID:YOUR_CLIENT_SECRET" \
  -d token=ACCESS_TOKEN
```

```json
{
  "active": true,
  "client_id": "YOUR_CLIENT_ID",
  "token_type": "Bearer",
  "scope": "agent:*",
  "exp": 1767229200,
  "sub": "USER_SUBJECT"
}
```

`sub` 是批准访问的用户的账户主体标识符（subject identifier）。已过期、已撤销或未知的令牌会返回 `{"active": false}`。

当用户断开你的应用时，如果要撤销令牌，调用撤销（revocation）端点。它返回 `200` 和一个空对象。

```bash
curl -X POST https://api2.cursor.sh/oauth/revoke \
  -u "YOUR_CLIENT_ID:YOUR_CLIENT_SECRET" \
  -d token=REFRESH_TOKEN
```

## 错误

令牌端点的错误使用 OAuth 2.0 错误格式：

```json
{
  "error": "invalid_grant",
  "error_description": "The authorization code was already used"
}
```

| 状态码 | `error` | 原因 |
| :--- | :--- | :--- |
| `400` | `invalid_request` | 缺少必填字段或格式错误。 |
| `400` | `unsupported_grant_type` | 授权类型不是 `authorization_code` 或 `refresh_token`。 |
| `400` | `invalid_grant` | 授权码或刷新令牌已过期、已使用或不再被授权。 |
| `400` | `invalid_scope` | 请求指定了应用或授权范围不覆盖的 scope。 |
| `401` | `invalid_client` | 客户端认证失败。响应带有 `WWW-Authenticate: Basic` 头。 |
| `429` | | 请求过多。等待后使用退避（backoff）重试。 |
| `503` | `temporarily_unavailable` | Grok Build 无法完成某项检查。重试请求。 |

## 管理应用

**OAuth Applications** 页面上的每个应用都有以下操作：

* **编辑（Edit）。** 更改名称、标志、重定向 URI 或 scope。客户端 ID 和密钥保持不变。
* **轮换密钥（Rotate secret）。** 签发新的客户端密钥。旧密钥在重叠期内继续有效，因此你可以在不停机的情况下部署新密钥。
* **禁用应用（Disable application）。** 在不删除应用的情况下使其停止工作。禁用会撤销用户授予的访问权限以及签发给该应用的令牌。**启用应用（Enable application）** 会将其重新开启，用户需要重新授权。
* **删除应用（Delete application）。** 永久移除应用。其令牌会停止工作。

## 撤销访问

用户通过在应用内断开连接来结束某个应用的访问。随后应用会使用用户的刷新令牌调用撤销端点，这会结束授权及其访问令牌。见[检查或撤销令牌](#check-or-revoke-a-token)。用户需要再次授权该应用才能恢复访问。

仪表盘没有针对 OAuth 应用的按用户控制。仪表盘设置中的 **Authorized apps**（已授权应用）不会列出 OAuth 应用。

需要为所有人切断某个应用访问权限的管理员可以禁用或删除该应用。

## 相关

* [受信任签发方](https://docs.grok.com/build/agents-window/security/trusted-issuers)
* [API 密钥和服务令牌](https://docs.grok.com/build/agents-window/security/api-keys)
* [安全概览](https://docs.grok.com/build/agents-window/security)
