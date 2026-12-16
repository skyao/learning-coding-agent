---
title: "代表用户操作（Origin 应用用户令牌）"
linkTitle: "代表用户操作"
date: 2026-12-16
originalTitle: "Acting on behalf of users"
sourceUrl: "https://docs.grok.com/build/agents-window/api/origin/acting-as-users"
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

**内容摘要**：Origin Apps 使用 installation user token 代表安装所在命名空间的成员执行操作，每个请求受安装和用户共同持有的权限限制。使用前需工作区管理员批准 `namespace:user_tokens:write` scope，可选地让用户通过确认链接验证 Grok Build 身份并获得 EdDSA 签名、5 分钟后过期的 confirmation receipt，然后用 app JWT 调用 `POST /v1/origin/app/installations/{installationId}/user_access_tokens`，在 `userId` 与 `userEmail` 中二选一铸造令牌。令牌的 `expiresAt` 最长在铸造后 15 分钟且不晚于 app JWT 的 `exp`，没有 refresh token，每次铸造消耗 app JWT 速率限制中的 1 point。令牌可作为 Bearer 凭据调用 REST API，或作为 Git over HTTPS 密码（用户名 `x-access-token`）；单个令牌无法吊销，卸载或删除应用、关闭用户账户会使其在到期前失效（返回 401），移除 scope 或暂停安装会停止新铸造但已发令牌到 `expiresAt` 过期。

**保留理由**：记录应用代表用户访问 Origin 的授权 scope、身份确认回执、令牌铸造与有效期、速率成本及吊销边界。

---

代表用户操作

> [!WARNING]
>
> Origin 处于 Early Beta（早期测试）阶段，可能会有变化。

Origin Apps 使用安装用户令牌（installation user token）代表安装所在命名空间的成员执行操作。每个请求都受安装和用户共同持有的权限限制。

使用 [Origin API](https://docs.grok.com/build/agents-window/api/origin) 的基础 URL 和[错误模型](https://docs.grok.com/build/agents-window/api/origin#errors)。用 [app JWT](https://docs.grok.com/build/agents-window/api/origin#app-jwt) 铸造令牌。

## 工作原理

1. 工作区管理员为你的应用安装批准 `namespace:user_tokens:write` 权限范围（scope）。
2. 可选地，[确认用户的 Grok Build 身份](#user-confirmation)。Origin 返回一份签名回执（receipt），其中包含用户的 `user_…` ID 和其所确认的安装。
3. 签名一个 app JWT，并为用户的 ID 或邮箱[铸造安装用户令牌](#mint-an-installation-user-token)。
4. 在 `expiresAt` 之前，将安装用户令牌用于 REST API 或 Git over HTTPS；到期后再铸造另一个。

## 请求 scope

将 `namespace:user_tokens:write` 加入[安装 URL](https://docs.grok.com/build/agents-window/api/origin#installation) 的 `scope` 参数。对于已有的安装，还要发送 `include_granted_scopes=true`，这样管理员只需批准新增的部分。

```text
https://cursor.com/codebase/apps/install
  ?client_id=APP_ID
  &scope=namespace:user_tokens:write%20repository:pull_requests:write
  &redirect_uri=REGISTERED_CALLBACK
  &state=RANDOM_ANTI_FORGERY_VALUE
  &include_granted_scopes=true
```

该 scope 允许安装为任意活跃命名空间成员铸造令牌。它不能包含在令牌的 `scopes` 中。其他经管理员批准的 scope 仍会限制每个令牌的权限。

## 何时确认用户

用户确认是可选的：管理员对 `namespace:user_tokens:write` 的批准已涵盖所有命名空间成员。

确认用户可将你产品中的账户关联到其 Grok Build 账户，或在不想信任手动输入的邮箱地址时验证身份。回执可证明已登录用户在确认时的 `user_…` ID、邮箱和命名空间成员身份。

回执只证明身份，不授予任何权限。创建安装用户令牌（Create Installation User Token）既不接受也不需要回执。

## 用户确认

### 将用户引导至 Origin

在用户浏览器中打开此 URL。当你知道你的应用安装在用户的哪个命名空间时，指明安装：

```text
https://cursor.com/codebase/apps/user-confirmation
  ?installation_id=INSTALLATION_ID
  &redirect_uri=REGISTERED_CALLBACK
  &state=RANDOM_ANTI_FORGERY_VALUE
```

当你不知道时，改为指明你的应用。Origin 会找出该用户可确认的安装：

```text
https://cursor.com/codebase/apps/user-confirmation
  ?client_id=APP_ID
  &redirect_uri=REGISTERED_CALLBACK
  &state=RANDOM_ANTI_FORGERY_VALUE
```

| 参数 | 必需 | 说明 |
| --- | --- | --- |
| `installation_id` | `installation_id` 或 `client_id` 之一 | 你的应用在用户命名空间中活跃安装的 `i_…` ID。 |
| `client_id` | `installation_id` 或 `client_id` 之一 | 你的应用的 `app_…` ID。单独使用时，它会解析为该用户所属命名空间中该应用的活跃安装。与 `installation_id` 同时提供时，使用该安装，且 `client_id` 必须是该安装所属应用的 ID；任何其他值都会使链接无效。 |
| `redirect_uri` | 是 | 回调 URI。必须与应用 `installationRedirectUris`（安装流程的白名单）中的条目完全匹配。回环 URI（例如 `http://127.0.0.1:PORT/callback` 或 `http://localhost:PORT/callback`）无需注册即可使用任意端口。 |
| `state` | 强烈推荐 | 随机防伪值，会作为[确认回执](#confirmation-receipt)的 `state` 声明回传。 |

每个参数最多发送一次。链接既未指明安装也未指明应用、缺少 `redirect_uri`，或重复某个参数，都会在登录后产生错误。

### 用户看到的内容

未登录用户先登录 Grok Build，然后带着同样的参数返回该链接。Origin 在登录后才校验参数，因此即使是格式错误的链接，也会先经过登录再显示错误。

指明你的应用的链接会先解析到一个安装。Origin 会列出该用户在所属命名空间中该应用的活跃安装：先是其个人命名空间，然后按 slug 列出其团队。只有一个安装时，页面会像链接直接指明该安装一样继续。有多个时，用户选择想要确认成员身份的命名空间。一个都没有时，用户看到错误且不会确认任何内容；见[确认错误](#confirmation-errors)。

Origin 会在安装的命名空间旁显示你应用的名称、图标和描述。它还会列出你的应用将收到的详细信息：

* Grok Build 用户 ID（`user_…`）
* 邮箱
* Origin 命名空间 slug 和 ID

页面会说明，确认操作会共享身份和当前命名空间成员身份，但不授予仓库访问权限。用户选择 **Confirm（确认）** 或 **Cancel（取消）**。

只有所属团队的活跃成员，或个人命名空间的所有者，才能确认。

### 回调

确认后，Origin 重定向到你的回调：

```text
https://app.example.com/origin/confirm?confirmation_receipt=RECEIPT_JWT&state=RANDOM_ANTI_FORGERY_VALUE
```

在读取[确认回执](#confirmation-receipt)的用户声明前，先验证它。只有当确认 URL 提供了非空值时，回调才会包含 `state`。请信任已签名的 `state` 声明，而不是查询参数。

取消或确认失败不会发送回调或重定向。将缺失的回调视为「未确认」，并让用户重新开始。

### 确认回执

`confirmation_receipt` 是由 Origin 签名的紧凑 JWT，使用与[安装回执](https://docs.grok.com/build/agents-window/api/origin#installation-receipt)相同的密钥。

JOSE 头部：

```json
{
  "alg": "EdDSA",
  "kid": "origin-key-id",
  "typ": "origin-user-confirmation-receipt+jwt"
}
```

声明：

```json
{
  "iss": "https://api.cursor.com/v1/origin",
  "aud": "app_01...",
  "sub": "user_01...",
  "installation_id": "i_01...",
  "namespace_id": "ns_01...",
  "email": "user@example.com",
  "iat": 1786465200,
  "exp": 1786465500,
  "jti": "RECEIPT_UUID",
  "state": "ORIGINAL_VALUE"
}
```

* `aud` 是你的应用 ID；`sub` 是已确认用户的 `user_…` ID，铸造时用作 `userId`。
* `installation_id` 和 `namespace_id` 标识确认成员身份的安装和命名空间。对于指明你的应用的链接，它们告诉你用户选择了哪个安装。
* `email` 是确认时用户的账户邮箱。
* 回执在签发后五分钟过期。`jti` 每份回执唯一。
* 仅当确认 URL 提供了非空值时才会包含 `state`。

在信任回调前验证回执：

1. 根据 `kid` 头部从 [JWKS](https://docs.grok.com/build/agents-window/api/origin#discovery-and-signing-keys) 解析签名密钥。
2. 要求 `alg: EdDSA` 和 `typ: origin-user-confirmation-receipt+jwt`，以区分确认回执与安装回执和访问令牌。
3. 验证签名、`iss`、`aud` 和 `exp`。
4. 将已签名的 `state` 与你发送的值匹配。链接指明安装时，还要匹配 `installation_id`。链接指明你的应用时，从回执中读取 `installation_id`；这就是要为其铸造的安装。

任何一项检查失败就拒绝该回调。

### 确认错误

失败会停留在 Grok Build 页面上，不会调用你的回调。

| 错误 | 原因 |
| --- | --- |
| 无效链接 | 链接既未指明安装也未指明应用、缺少 `redirect_uri`、重复某个参数，或将 `installation_id` 与并非该安装所属应用的 `client_id` 组合。 |
| 未授权 | 安装不存在或未处于活跃状态、`redirect_uri` 未为该应用注册，或用户不是该安装所在命名空间的成员。对于指明应用的链接，应用不存在，或只有其所有者才能安装且该用户没有可确认的安装。页面不会说明具体是哪一种。 |
| 未安装 | 链接指明了一个任何人都能安装的应用，且该应用在该用户所属的命名空间中没有活跃安装。页面会指明该应用。 |
| 暂时不可用 | Origin 在确认后无法为回执签名。用户可以重试。 |

## 铸造安装用户令牌

使用 [app JWT](https://docs.grok.com/build/agents-window/api/origin#app-jwt) 调用[创建安装用户令牌（Create Installation User Token）](https://docs.grok.com/build/agents-window/api/origin#create-installation-user-token)，即 `POST /v1/origin/app/installations/{installationId}/user_access_tokens`。`userId` 或 `userEmail` 必须且只能设置一个。

```bash
curl --request POST \
  --url 'https://api.cursor.com/v1/origin/app/installations/INSTALLATION_ID/user_access_tokens' \
  --header 'Authorization: Bearer APP_JWT' \
  --header 'Content-Type: application/json' \
  --data '{
  "userId": "user_01...",
  "scopes": [
    "repository:pull_requests:write"
  ],
  "repositoryIds": [
    "repo_01..."
  ]
}'
```

```json
{
  "token": "YOUR_INSTALLATION_USER_TOKEN",
  "expiresAt": "2026-01-01T00:15:00Z"
}
```

| 字段 | 说明 |
| --- | --- |
| `userId` | 来自确认回执的 `sub` 或操作者载荷（actor payload）中的用户 `user_…` ID。 |
| `userEmail` | 用户的账户邮箱。它必须与安装所在命名空间中的恰好一名活跃成员匹配。 |
| `scopes` | 可选限制。值必须唯一且已为安装批准。`namespace:user_tokens:write` 以及以 `app:` 或 `installation:` 为前缀的 scope 不能被委托。留空或省略则使用当前权限。 |
| `repositoryIds` | 可选限制，最多 50 个安装可访问的唯一仓库 ID。留空或省略则使用当前权限。 |

用户必须拥有活跃的 Grok Build 账户并符合[命名空间成员规则](#what-the-user-sees)。未知用户、非成员以及匹配到多名成员的邮箱都会返回相同的 `403`。

当同时设置了 `scopes` 和 `repositoryIds` 时，只有当安装和用户双方在每个列出的仓库上都持有每个请求的 scope 时，铸造才会成功。限制较少时，权限改为在每次请求时检查。

### 有效期

`expiresAt` 最长为铸造后 15 分钟，且绝不晚于 app JWT 的 `exp`，与[安装访问令牌](https://docs.grok.com/build/agents-window/api/origin#installation-access-token)相同。没有刷新令牌：过期后用新的 app JWT 再铸造一个。每次铸造消耗 app JWT [速率限制](https://docs.grok.com/build/agents-window/api/origin#rate-limits)中的 1 point。

### 使用令牌

将安装用户令牌视为不透明令牌：不要检查或解析其内容。将令牌作为 Bearer 凭据发送到 REST API，或作为 [Git over HTTPS](https://docs.grok.com/build/agents-window/api/origin#git-https-authentication) 的密码，用户名为 `x-access-token`：

```text
Authorization: Bearer YOUR_INSTALLATION_USER_TOKEN
```

接受该令牌的端点会在 [Origin API 参考](https://docs.grok.com/build/agents-window/api/origin) 中显示 **Installation user token** 认证徽章，并在 [OpenAPI 规范](https://docs.grok.com/build/agents-window/api/origin/openapi.yaml)的 `x-origin-scopes` `tokenTypes` 中列出 `installation_as_user`。要查找令牌可读取的仓库，请调用[列出安装用户仓库（List Installation User Repositories）](https://docs.grok.com/build/agents-window/api/origin#list-installation-user-repositories)。每个请求必须同时符合安装已批准的 scope 和仓库选择、用户的 Origin 授权，以及令牌的限制。否则返回 `403`；如果资源不可见则返回 `404`。

操作者字段（actor fields）指明用户，并可包含 `performedVia.app`，其中有你应用的 `id` 和可选的 `displayName`。归属适用于该字段所描述的操作：在评论的作者上，它标识创建该评论的应用。它不标识之后编辑或删除该评论的应用。直接的用户操作不含 `performedVia`，且在无法获得委托数据时也可能缺失。

### 铸造错误

| HTTP 状态码 | 原因 |
| --- | --- |
| `400` | 请求未设置且仅设置 `userId` 或 `userEmail` 之一，使用了无效的 `user_…` ID 或邮箱地址，包含重复、格式错误或不可委托的 scope，或包含重复的仓库 ID 或超过 50 个。 |
| `401` | app JWT 无效或已过期，或安装不存在、属于其他应用，或已被暂停。 |
| `403` | 安装缺少 `namespace:user_tokens:write`，请求的限制超出安装的授权，用户不符合条件，或同时设置两项限制的请求包含安装或用户缺少的权限。 |
| `429` | app JWT 的速率限制已耗尽。见[超出限制](https://docs.grok.com/build/agents-window/api/origin#exceeding-the-limit)。 |
| `503` | Origin 无法查询用户或为令牌签名。请退避后重试。 |

## 吊销

单个令牌无法吊销。以下变更会影响令牌访问：

* 卸载或删除应用会使该应用的用户令牌在 `expiresAt` 之前失效。请求返回 `401`。
* 关闭用户的 Grok Build 账户会使其令牌失效。请求返回 `401`。
* 移除 `namespace:user_tokens:write` 或暂停安装会停止新的铸造。已签发的令牌在 `expiresAt` 过期。
* 对安装或用户授权的变更最迟在 `expiresAt` 生效。

## 安全须知

* 及时铸造，只使用所需的最小 `scopes` 和 `repositoryIds`。像对待密码一样对待令牌；不要存储或记录它们。
* 基于 `sub` 而不是 `email` 关联账户：用户的 `user_…` ID 是稳定的；邮箱可能变化。
* 在使用 `userEmail` 铸造前验证邮箱地址。手动输入的地址可能指向另一名成员。
* 每份回执只使用一次。记录其 `jti`，并在其五分钟生命周期内拒绝重复使用。
* 回执不是凭据：不要将其作为 Bearer 令牌发送或记录日志，因为它包含用户的邮箱。
* 回执描述的是确认时的成员身份。每次铸造都会重新检查成员身份，因此存储的回执不能让你为已离开的人铸造。
