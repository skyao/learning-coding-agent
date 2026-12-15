---
title: "DeepSeek Harness 的 Docker 部署：Basic Auth 不够，dsh web 还有自己的启动令牌"
linkTitle: "Docker 与启动令牌"
date: 2026-12-14
originalTitle: "DeepSeek Harness Docker: basic auth is not enough, dsh web has its own startup token (tested on 0.2.0-rc.2)"
sourceUrl: "https://dev.to/greatsage_sh/deepseek-harness-docker-basic-auth-is-not-enough-dsh-web-has-its-own-startup-token-tested-on-5c6o"
author: "Great Sage"
publisher: "DEV Community"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [deepseek-harness]
dateNote: "date 取页面 JSON-LD 的 datePublished 2026-12-14T22:05:31Z（UTC）。"
---

{{< source-info >}}

**收录说明**：DEV Community 文章，作者自述维护一个 Railway 上的 DeepSeek Harness 模板并从部署获得返利；文章实测在 Docker 中把 dsh 0.2.0-rc.2 放在 Caddy basic auth 反向代理后，记录 --host 0.0.0.0 被拒、dsh web 自身的启动令牌与 30 天 cookie、匿名请求的状态码和重启行为。直接下载网页，用 extract.py 抽取 #article-body；删去作者卡片、话题标签与评论区；原文存为 original.md。已翻译。

**内容摘要**：作者在 Docker 中用自己维护的 Railway 模板所用镜像 `ghcr.io/bon5co/deepseek-harness-railway:0.2.0-rc.2` 测试，将 `dsh web` 放在 Caddy basic auth 反向代理之后。`dsh web --host 0.0.0.0` 被上游明确拒绝并提示会暴露远程代码执行，因此需要让 `dsh web` 监听回环地址并由代理改写 `Host` 和 `Origin` 头。即使输入正确的 basic auth 凭据，`dsh web` 仍返回第二个 401，提示“dsh web authentication required; reopen the URL printed by dsh web.”，需要从启动日志中取出只打印一次的 token 访问 `/?token=...`。该请求返回 303 并设置有效期 30 天（2,592,000 秒）的 HttpOnly cookie；每次重启 token 会变成新的 43 字符值，但旧 cookie 仍返回 200。代理密码为空时被 401 拒绝，启动后内存占用约 206 至 214 MiB。

**保留理由**：提供了部署在反向代理和 Docker 环境时 `dsh web` 启动 token 与 cookie 认证流程的一手实测，补足了官方资料中缺少的运维认证细节。

---

DeepSeek Harness 的 Docker 部署：Basic Auth 不够，dsh web 还有自己的启动令牌（在 0.2.0-rc.2 上实测）

作者：Great Sage，DEV Community —— 2026 年 12 月 14 日

我把 DeepSeek Harness（`dsh web`）放在带 basic auth 的 Caddy 反向代理之后，用正确的用户名和密码登录，却仍然收到纯文本的 `401`。如果你在 Docker 中运行 DeepSeek Harness 并用 nginx、Caddy 或 Traefik 挡在前面，那样第二个 401 很可能就是你卡住的地方。我在普通 Docker 上复现了它，并记下了每个请求返回什么。简短版：`dsh web` 在你的代理所做的一切之上还有自己的启动令牌，它只在容器日志中打印一次，而且每个浏览器只需要它一次。

*披露：我在 Railway 上维护一个 DeepSeek Harness 模板，如果你通过它部署，我会获得返利。我测试的镜像是该模板使用的镜像，但我是在普通 Docker 上运行它，而不是在 Railway 上。以下所有内容在任何主机上都有效，且都不需要该模板。*

## 我运行了什么

一台带 5 核和 Docker 的 Linux VM，2026-12-15，镜像 `ghcr.io/bon5co/deepseek-harness-railway:0.2.0-rc.2`。那是我自己封装的镜像：Ubuntu 24.04、Node 24、来自 npm 的 `@deepseek-ai/dsh@0.2.0-rc.2`，以及在前端容器 `PORT` 上运行的 Caddy 2.11。`dsh web` 自身在容器内监听 `127.0.0.1:3080`。上游 npm 的 `latest` 标签于 2026-12-14 移至 `0.3.0-rc.2`，所以这是一个落后一个版本；我没有测试 0.3。

## 1. 你不能故意将它绑定到 `0.0.0.0`

```
$ dsh web --host 0.0.0.0
error: --host 0.0.0.0 is intentionally not supported yet for safety: it would expose remote code execution to the network; use 127.0.0.1 instead
```

这是上游自己的消息，而且它是对的：智能体有一个 shell 工具。所以 Docker 配置是容器内回环地址上的 `dsh web`，加上一个拥有公网端口的代理。代理必须把 `Host` 和 `Origin` 头改写为回环权威（authority），因为 `/api` 路由有一道浏览器信任栅栏，会拒绝其他任何东西。`dsh web --help` 还列出了一个用于额外权威的 `--trusted-host <authority...>` 选项；我使用了头改写，没有测试该标志。

## 2. 代理的门：匿名请求会得到什么

Caddy 对所有内容（除静态的 `/healthz` 外）使用 `basic_auth`。来自外部、无凭据的请求：

```
GET  /healthz                        -> 200   (answered by the proxy, never reaches dsh)
GET  /                               -> 401
GET  /api/                           -> 401
POST /api/x                          -> 401
GET  /ws  (WebSocket upgrade)        -> 401
GET  /  with Authorization wrong     -> 401
GET  /  with forged Host: localhost:3080 -> 401
GET  /api/ with forged Host and Origin   -> 401
```

除健康路径外全部是 401，且匿名响应对带有 `WWW-Authenticate` 头，所以是代理在应答。从外部伪造回环 `Host` 头并没有改变这一点。

## 3. 第二个 401：密码正确，仍被锁在外面

现在使用正确的 basic-auth 凭据：

```
GET / (correct basic auth)   -> 401   68 bytes
body: dsh web authentication required; reopen the URL printed by dsh web.
```

响应带有 `Via: 1.1 Caddy`，所以请求穿过了代理，是 `dsh` 自己给出的回应。从容器内部完全无凭据地访问回环端口，会得到同样的 401 和同样的句子。所以这不是你的代理，而是 `dsh web` 0.2.0-rc.2 中的一道独立闸门。

容器日志中有它的钥匙，在启动时打印：

```
dsh web: http://127.0.0.1:3080/?token=<43 characters>
dsh web: opening the default browser; pass --no-open to disable
```

那个 URL 就是「reopen the URL printed by dsh web」的意思。在服务器上没有人会打开浏览器，所以你要从日志行中复制 token，把它放到你的公共 URL 上：

```
GET /?token=<token>   (correct basic auth)  -> 303 Location: ./
                      Set-Cookie: dsh-auth-<id>=v1.<...>; HttpOnly
GET /?token=wrong     (correct basic auth)  -> 401
GET /                 (basic auth + that cookie) -> 200
```

该 cookie 是 `HttpOnly` 的，其有效期算下来为 2,592,000 秒，即 30 天。完成那一次请求后你就进去了，该浏览器不再需要这个 token。

## 4. 重启后 token 或 cookie 还能用吗？

我在同一个卷上重启了容器并再次读取日志。token 是**不同的**（每次启动都是一个新的 43 字符值）。重启前的 cookie 仍然返回 200。所以你只需要为新浏览器或 cookie 过期后再次读取日志，而不是每次重新部署之后。我在一个卷上测试了一次重启；我没有测试清空卷，也没有测试当 cookie 比磁盘上的密钥更旧时会发生什么。

## 5. basic-auth 密码，以及进程的开销

如果你不设置代理密码，我的封装镜像会在首次启动时生成它，只打印一次，并把它保存在卷上的一个文件中。重启会复用同一个密码（两次启动期间「generated」消息只打印了一次），该文件的权限模式为 `600`。我还启动了一个将密码变量设为空字符串的容器：它生成了一个密码，而空密码被以 401 拒绝，所以不能通过留空来关闭这道闸门。启动并登录一次之后的内存占用约为 206 至 214 MiB（`docker stats`，5 核 VM，尚无模型调用）。我没有调用模型：容器中没有 DeepSeek 密钥，而 `dsh` 没有密钥也能启动。

## 我没有测试的内容

Railway、Railway 卷、模板本身、0.3.0-rc.2 版本、`--trusted-host` 标志、真实的模型调用、登录后的 WebSocket，以及同时使用多个浏览器。

## 如果你不想自己接线

我维护的 DeepSeek Harness 模板恰好打包了这套设置：前面是 Caddy basic auth，`dsh web` 在回环地址上，一个位于 `/home/dsh` 的卷。我在测试时发现了两个缺口，因为你也会遇到：它的 README 没有提到上面的 `?token=` 步骤，所以登录后你需要打开一次 `https://<your-domain>/?token=<value from the deploy log>`；而且它锁定的是 `0.2.0-rc.2`，不是 0.3 版本。你可以在这里部署：[Railway 上的 DeepSeek Harness](https://railway.com/deploy/deepseek-harness-or-just-updated-deepsee?referralCode=Z1xivh&utm_medium=integration&utm_source=template&utm_campaign=devto)。如果你这样做，我会获得返利。

如果你更愿意自己运行：把 `dsh web --host 127.0.0.1 --no-open` 放在任何先进行身份验证、并将 `Host` 和 `Origin` 改写为 `127.0.0.1:3080` 的代理之后，从日志中读取 token，打开一次即可。上游仓库：[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)。
