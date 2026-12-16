---
title: "HTTP secrets"
linkTitle: "HTTP secrets"
date: 2026-12-16
originalTitle: "HTTP secrets"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/http-secrets"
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

**内容摘要**：HTTP secret 将 API token 等 HTTP 凭据保存在 Cloud Agent VM 之外，VM 内环境变量只保存形如 `cursor-http-secret-<26 base32 characters>` 的占位符，egress proxy 在请求发往精确匹配的目标主机时将其替换为真实凭据。支持 Bearer、Basic 和 Custom header 三种方案，创建后 scheme 与 host 不可修改，当前仅向早期访问团队推出。egress proxy 只为配置了 HTTP secret 规则的主机终止 TLS，使用 VM 信任库中的托管 CA，证书固定（pin）的客户端会校验失败。它适用于所有网络访问模式，但在 allowlist 模式下不会扩大出站允许列表；仅支持托管 Linux Cloud Agent，Windows VM、环境构建和 Dockerfile 构建不接收规则，运行中的 agent 需重新启动才能获取变更。

**保留理由**：记录了 HTTP secret 的代理注入机制、认证方案与校验规则，以及网络模式、TLS 拦截和适用范围的限制。

---

HTTP 密钥（HTTP secrets）

HTTP 密钥让 API token 和其他 HTTP 凭据不进入 Cloud Agent VM。在 VM 内，环境变量持有一份不生效的占位符（placeholder）；当 agent 向配置的主机发送携带该占位符的请求时，VM 外的出口代理（egress proxy）在转发请求前把占位符替换为真实凭据。关于非 HTTP 密钥或短期云角色，见[密钥与网络（Secrets & network）](https://docs.grok.com/build/agents-window/cloud-agent/security-network#secret-protection) 和 [OIDC 令牌（OIDC tokens）](https://docs.grok.com/build/agents-window/cloud-agent/identity)。

> [!NOTE]
> 早期访问
>
> HTTP 密钥正在向早期访问团队推出。要为你的团队申请访问，请发邮件至 [support@x.ai](mailto:support@x.ai) 或联系你的 Grok Build 账户团队。

## 工作原理

1. 你在 [Cloud Agents 仪表盘](https://grok.com/dashboard/cloud-agents/secrets) 中添加一个 HTTP 密钥，包含变量名、目标主机、认证方案（authentication scheme）和凭据值。
2. 当托管的 Linux Cloud Agent 启动时，Grok Build 会用一份不生效的占位符（`cursor-http-secret-<26 base32 characters>`）填充该变量。真实值从不进入 VM。
3. 当 VM 中的进程向该密钥精确匹配的主机发送 HTTPS 请求，并在配置的请求头中携带该占位符时，VM 外的出口代理会将其替换为真实凭据并转发请求。
4. 如果 agent 打印该变量、记录请求头日志、将其提交到 Git 或发送给其他域，暴露的都只是占位符。

出口代理只为带有 HTTP 密钥规则的主机终止 TLS，使用的是安装在 VM 信任库中的托管拦截 CA。发往其他所有主机的流量保持端到端加密。当某个目标主机上附加了 HTTP 密钥时，对该主机固定（pin）TLS 证书的客户端会校验失败。

## 添加 HTTP 密钥

HTTP 密钥出现在 **密钥**（**Secrets**）表中，与团队、个人和环境作用域下的环境变量、运行时密钥和构建密钥并列。可以按密钥名称或主机搜索该表。

1. **打开密钥标签页**

   打开 [Grok Dashboard → Cloud Agents → Secrets](https://grok.com/dashboard/cloud-agents/secrets) 获取团队或个人密钥，或打开某个环境的 **密钥（Secrets）** 标签页获取环境作用域密钥。选择 **新建 HTTP 密钥（New HTTP secret）**。

2. **选择方案和主机**

   选择 **Bearer**、**Basic** 或 **Custom header**。输入环境变量 **名称（Name）** 和精确的 **主机（Host）**（例如 `api.vendor.example.com`），然后在 **发送格式（Sent as）** 中确认发出的格式。

3. **保存凭据**

   输入 **值（Value）**（`Basic` 还需输入 **用户名（Username）** 和可选的 **密码（Password）**），然后选择 **添加密钥（Add secret）**。Grok Build 会加密该值，之后不再显示。

打开某行的 `...` 菜单并选择 **查看详情（View details）**，可以检查和复制该密钥的名称、方案、主机、发出的请求头格式和占位符值。只读查看者也可以打开 **查看详情**。

方案和主机在创建后不可更改，HTTP 密钥也不能转换回其他密钥类型。要更改任一项，请删除该密钥并新建一个。

### 迁移现有密钥

要把现有的运行时密钥或环境变量转换为 HTTP 密钥而不重新输入其值，打开它的 `...` 菜单并选择 **迁移为 HTTP 密钥（Migrate to HTTP secret）**。选择方案和目标主机，Grok Build 会重新加密已存储的值作为 HTTP 密钥。构建密钥无法迁移。

## 认证方案

| 方案 | 发出的请求头 | VM 中的环境变量 | 要求 |
| :--- | :--- | :--- | :--- |
| `Bearer` | `Authorization: Bearer <value>` | `$NAME` | 必填值。 |
| `Basic` | `Authorization: Basic base64(<username>:<password>)` | `$NAME` 和 `$NAME_USERNAME` | 用户名必填（1–255 个可打印 ASCII 字符，不能含 `:`）。密码可选。 |
| `Custom header` | `<Header-Name>: <prefix><value>` | `$NAME` | 请求头名称必填（1–128 个 HTTP token 字符）。可选前缀最多 64 个可打印 ASCII 字符（不能以空格或 `{{` 开头）。 |

在 VM 内，像使用真实凭据一样把占位符环境变量传给 HTTP 客户端：

```bash
# Bearer
curl -H "Authorization: Bearer $VENDOR_API_TOKEN" https://api.vendor.example.com/v1/status

# Basic
curl -u "$ARTIFACT_REGISTRY_USERNAME:$ARTIFACT_REGISTRY" https://registry.acme.example.com/packages

# Custom header
curl -H "X-Api-Key: $ACME_API_KEY" https://api.acme.example.com/v1/projects
```

### 校验规则

* 主机必须是精确的完全限定域名（1–253 个字符，至少两个 DNS 标签）。不接受通配符、IP 字面量、协议、端口和路径。
* 密钥值必须是 1–4,096 个可打印 ASCII 字符，首尾不能有空格，并且格式化后的发出请求头值必须在 4,096 个字符以内。
* 自定义请求头名称不能使用逐跳（hop-by-hop）或成帧（framing）头：`host`、`content-length`、`transfer-encoding`、`connection`、`keep-alive`、`te`、`trailer`、`upgrade`，或任何 `proxy-*` 请求头。
* HTTP 密钥适用于其作用域内的所有仓库，无法缩小到特定仓库。选中 HTTP 密钥时，批量 **更改仓库（Change repositories）** 被禁用，而批量 **删除（Delete）** 可跨混合密钥类型使用。

## 网络访问与优先级

HTTP 密钥在所有[网络访问模式](https://docs.grok.com/build/agents-window/cloud-agent/security-network#access-modes)下都能工作：**允许所有网络访问（Allow all network access）**、**默认 + 允许列表（Default + allowlist）** 和 **仅允许列表（Allowlist only）**。

在 **默认 + 允许列表** 和 **仅允许列表** 模式下，HTTP 密钥不会扩大你的出口允许列表。还要把密钥的主机加入允许列表，否则对该主机的出站请求会在凭据注入之前被阻止。

作用域优先级与其他 Cloud Agent 密钥一致：对于相同的变量名，环境密钥覆盖个人密钥，个人密钥覆盖团队密钥。

## 限制

* 仅限托管的 Linux Cloud Agents。Windows Cloud Agent VM 不会接收 HTTP 密钥规则。
* 环境构建和 Dockerfile 构建不包含 HTTP 密钥。Dockerfile `RUN` 步骤使用[构建密钥（Build Secrets）](https://docs.grok.com/build/agents-window/cloud-agent/security-network#build-secrets)，环境 `install` 脚本需要凭据时使用运行时密钥。
* [自托管机器（Self-Hosted Machines）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#cli-reference)在用 `--sync-dashboard-secrets` 同步密钥时不包含 HTTP 密钥，因为来自自托管 worker 的流量不经过 Grok Build 的出口代理。
* 运行中的 agent 保留其启动时的 HTTP 密钥。要获取新增、删除或轮换后的 HTTP 密钥，请启动新的 agent。
* Cloud Agents API 目前还不能创建或更新 HTTP 密钥：[`GET /v1/secrets`](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#list-secrets) 会以 `type: "http_secret"` 列出它们，`DELETE` 可以删除它们，而 `PUT` 端点拒绝设置或修改 HTTP 密钥。

## 常见问题（FAQ）

**为什么固定证书的客户端在 HTTP 密钥主机上会失败？**

要替换 HTTP 请求头中的占位符，出口代理使用安装在 VM 系统信任库中的托管 CA，为带有 HTTP 密钥规则的主机终止 TLS。标准 TLS 客户端信任该 CA，而固定证书的客户端会拒绝代理提供的证书。没有 HTTP 密钥规则的主机不会被拦截。

**如果 agent 把占位符发送到其他域会发生什么？**

出口代理只对发往该密钥精确配置主机的请求注入真实凭据。发往其他任何域的请求，以及日志、转录（transcripts）和提交，都只包含 `cursor-http-secret-...` 占位符。

**创建 HTTP 密钥后可以更改其主机或方案吗？**

不可以。方案和主机在创建后不可变，HTTP 密钥也不能转换回运行时密钥或环境变量。请删除该密钥并新建一个。

## 相关页面

* [密钥与网络](https://docs.grok.com/build/agents-window/cloud-agent/security-network) 了解环境变量、运行时密钥、构建密钥和网络出口模式。
* [安全概览（Security overview）](https://docs.grok.com/build/agents-window/cloud-agent/security) 了解 Cloud Agent 隔离、加密和提示词注入防御。
* [OIDC 令牌](https://docs.grok.com/build/agents-window/cloud-agent/identity) 了解短期 JWT 和云角色联合。
* [Cloud Agents 设置](https://docs.grok.com/build/agents-window/cloud-agent/settings) 了解工作区管理员设置和环境管理。
