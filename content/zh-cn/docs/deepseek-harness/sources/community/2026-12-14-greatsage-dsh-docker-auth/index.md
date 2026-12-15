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
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [deepseek-harness]
dateNote: "date 取页面 JSON-LD 的 datePublished 2026-12-14T22:05:31Z（UTC）。"
---

{{< source-info >}}

**收录说明**：DEV Community 文章，作者自述维护一个 Railway 上的 DeepSeek Harness 模板并从部署获得返利；文章实测在 Docker 中把 dsh 0.2.0-rc.2 放在 Caddy basic auth 反向代理后，记录 --host 0.0.0.0 被拒、dsh web 自身的启动令牌与 30 天 cookie、匿名请求的状态码和重启行为。直接下载网页，用 extract.py 抽取 #article-body；删去作者卡片、话题标签与评论区；原文存为 original.md。待翻译。

**内容摘要**：作者在 Docker 中用自己维护的 Railway 模板所用镜像 `ghcr.io/bon5co/deepseek-harness-railway:0.2.0-rc.2` 测试，将 `dsh web` 放在 Caddy basic auth 反向代理之后。`dsh web --host 0.0.0.0` 被上游明确拒绝并提示会暴露远程代码执行，因此需要让 `dsh web` 监听回环地址并由代理改写 `Host` 和 `Origin` 头。即使输入正确的 basic auth 凭据，`dsh web` 仍返回第二个 401，提示“dsh web authentication required; reopen the URL printed by dsh web.”，需要从启动日志中取出只打印一次的 token 访问 `/?token=...`。该请求返回 303 并设置有效期 30 天（2,592,000 秒）的 HttpOnly cookie；每次重启 token 会变成新的 43 字符值，但旧 cookie 仍返回 200。代理密码为空时被 401 拒绝，启动后内存占用约 206 至 214 MiB。

**保留理由**：提供了部署在反向代理和 Docker 环境时 `dsh web` 启动 token 与 cookie 认证流程的一手实测，补足了官方资料中缺少的运维认证细节。
