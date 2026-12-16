---
title: "网络控制"
linkTitle: "网络控制"
date: 2026-12-16
originalTitle: "Network controls"
sourceUrl: "https://docs.grok.com/build/agents-window/security/network-controls"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Grok Build 有两种方向相反的网络控制：入站的 IP allowlist 限制成员可从哪些地址登录和调用，出站的 Network access control 限制 agent 可连接的地址；IP allowlist 和团队网络访问列表仅在 Enterprise 计划提供。IP allowlist 最多 1,000 条 IPv4/IPv6 地址或 CIDR 条目，不接受域名和覆盖全部地址的范围，新列表默认开启 Shadow mode，关闭并确认 Enforce 后才真正拒绝列表外请求并返回 403；组织策略启用并执行后会替换各团队自己的 allowlist。Agent 网络访问的团队列表包括沙箱允许目的地、始终阻止的 Blocked domains and IPs 以及 Cloud Agent 允许目的地，Cloud Agent 还有 Allow all network access、Defaults + team allowlist、Team allowlist only 三种模式，其中 Team allowlist only 需 Enterprise，企业团队默认锁定网络策略，其他团队默认不锁定。组织可维护最多 50,000 个域名、最大 8 MB 的域名阻止列表，对新创建、fork 和重建的 Cloud Agent 生效，运行中的 agent 保持启动时的策略；自托管机器使用自身的网络、防火墙和代理。

**保留理由**：记录了 IP allowlist、组织阻止列表和 Agent 网络访问策略的条目上限、生效模式、默认锁定与适用范围边界。

---

网络控制

Grok Build 有两种网络控制。IP 允许列表（IP allowlist）限制你的成员可以从哪里访问 Grok Build。网络访问设置限制 agent 可以访问什么。两者都位于组织或团队[仪表板](https://grok.com/dashboard)的 **Security** 页面。

IP 允许列表和团队网络访问列表在 Enterprise 计划中提供。

| 控制项 | 方向 | 限制内容 |
| :--- | :--- | :--- |
| **入站 IP 允许列表（Ingress IP Allowlist）** | 入站 | 可以为你的团队登录 Grok Build 并调用它的地址。 |
| **网络访问控制（Network access control）** | 出站 | agent 可以连接的目的地。 |

这些控制与让你的网络能够访问 Grok Build 的防火墙规则相互独立。防火墙规则见[网络配置](https://docs.grok.com/build/agents-window/enterprise/network-configuration)。

## IP 允许列表

IP 允许列表是一组 IP 地址和 CIDR 范围。它不接受域名。当它强制生效时，除非下列请求来自其中的某个地址，否则 Grok Build 会拒绝这些请求。

### 适用范围

强制生效的允许列表会拒绝来自列表外地址的以下请求：

* **登录。** 从桌面应用、网页、TUI 和移动端登录，以及刷新现有会话。
* **仪表板。** 查看和更改团队设置。
* **API 请求。** 使用属于该团队的密钥或令牌调用 Grok Build API。
* **可信签发方交换。** 每次[可信签发方](https://docs.grok.com/build/agents-window/security/trusted-issuers)令牌交换，都会按该令牌所属成员所在的团队和组织的列表进行检查。
* **Cloud Agents。** 启动和管理 Cloud Agents，以及调用自动化自身的 webhook URL。

属于多个团队的人会按每个团队的列表分别检查。

被拒绝的请求返回 `403`，消息中会指出该地址和团队。如果 Grok Build 无法读取某个列表，请求返回 `503`，可以重试。成员从被阻止的网络在网页上打开 Grok Build 时，会看到一条提示，说明其网络不在团队的 IP 允许列表中。

### 设置允许列表

1. **添加你的地址**

   找到 **Ingress IP Allowlist**。在 **Allowed Addresses** 下，选择 **Add** 或 **New entry**。要一次添加多个地址，使用 **Paste Addresses** 或 **Paste a list**。每行输入一个地址或 CIDR 范围，每行后面可选地跟一段描述。

2. **对照你的出口地址检查列表**

   将列表与你办公室、VPN、CI 和集成的出口地址进行比较，补齐缺失的地址。

3. **启用列表**

   打开 **Limit access by IP address**。新列表默认开启**影子模式（Shadow mode）**，此时仍允许来自列表外地址的请求。要让列表强制生效，关闭**影子模式**并使用**强制生效（Enforce）**确认。此后，对于团队中的每一位成员（包括你），[适用范围](#what-it-applies-to)下列出的请求只要来自列表外地址就会被拒绝。

条目遵循以下规则：

* 接受 IPv4 和 IPv6 地址及 CIDR 范围，例如 `203.0.113.0/24`。
* 一个列表最多容纳 1,000 个条目。每个条目可以带一段描述。
* 不允许覆盖所有地址的范围，例如 `0.0.0.0/0` 或 `::/0`。要允许所有地址，请关闭列表。
* 已打开但没有任何条目的列表不会生效，所有地址都被允许。

要以编程方式读取或替换团队的允许列表，请使用 [Admin API](https://docs.grok.com/build/agents-window/account/teams/admin-api#ip-allowlist)（`GET /settings/ip-allowlist` 和 `PUT /settings/ip-allowlist`）。

### 避免把自己锁在外面

Grok Build 在你保存时会检查你自己的地址。如果强制生效该列表会阻止你正在保存时使用的地址，保存会被拒绝。请先添加你的地址。

该检查只覆盖执行保存的管理员。在启用列表之前，要为其他所有人做好安排：

* **远程和出差的成员。** 加入你的 VPN 或安全 Web 网关的出口地址，并要求成员通过这些地址连接。
* **自动化。** 加入使用团队 API 密钥或服务账户调用 Grok Build 的 CI runner、脚本和服务器的地址。
* **可信签发方。** 加入为你的成员交换令牌的任何[可信签发方](https://docs.grok.com/build/agents-window/security/trusted-issuers)的服务器地址。
* **位于第二个网络上的第二位管理员。** 保留一位可以在你的主要出口地址变化时修改列表的管理员。

如果在启用列表后成员被阻止，位于允许地址上的管理员可以编辑列表或关闭 **Limit access by IP address**。

### 组织 IP 允许列表

组织可以为其关联的每个团队设置一套 IP 策略。组织管理员在组织的 **Security** 页面管理它。

当组织策略已开启并强制生效时，它会替换各团队自己的允许列表。此时团队管理员会将其视为只读的**组织 IP 允许列表（Organization IP Allowlist）**，无法从团队中修改它。

### Origin

强制生效的允许列表也适用于 Origin：通过 SSH 和 HTTPS 的 git、[Origin API](https://docs.grok.com/build/agents-window/api/origin)、[Origin MCP](https://docs.grok.com/build/agents-window/api/origin/mcp) 以及文件下载。Origin 会按以下列表检查请求：

* **所属团队的列表。** 每个请求都必须通过其指明的仓库或 namespace 所属团队的列表，无论发送者是谁。
* **请求者自己的列表。** 来自团队成员和服务账户的请求，无论发往何处，还必须通过该团队自己的列表。

被拒绝的 Origin API 请求返回 `PermissionDenied`（HTTP 403），Origin 无法确定地址的请求也是如此。如果 Origin 无法读取某个列表，它会在最长十分钟内沿用上次读取的副本，之后拒绝该列表所检查的请求。来自 Grok Build 自身服务的请求（例如 Grok Build 网络上的 Cloud Agents）不受检查。

要让已安装的应用从其自己的服务器发出请求时能够通过，请开启 **Trust IP addresses declared by installed apps**。这样，当安装访问令牌或安装用户令牌从其应用声明的出口 IP 范围发起调用时，团队列表也会放行。这覆盖安装在该团队 namespace 上的所有应用，包括之后安装的应用。它仅适用于团队自己的列表，不适用于其他凭据、[Get Repo Tarball](https://docs.grok.com/build/agents-window/api/origin#get-repo-tarball) 或文件下载。

## Agent 网络访问

agent 会运行发出网络请求的命令。网络访问设置决定这些命令可以到达哪些目的地。它们适用于两个地方：Grok Build 和旧版 CLI（`cursor-agent`）中运行 agent 命令的沙箱，以及 Grok Build 托管的 Cloud Agents 前方的出口代理。它们不配置 Grok Build 终端 UI（`grok`），后者在 [`config.toml`](https://docs.grok.com/build/settings/reference#sandbox-configtoml) 中使用 `[sandbox]`。

### 团队列表

Enterprise 团队管理员在团队 **Security** 页面的 **Network access control** 下管理这些列表：

| 列表 | 适用于 | 效果 |
| :--- | :--- | :--- |
| **沙箱允许目的地（Sandbox allowed destinations）** | agent 在 Grok Build 和旧版 CLI（`cursor-agent`）中运行的命令 | 如果你添加任何条目，agent 只能访问这些目的地，而不再使用 Grok Build 的默认列表和成员自己的列表。 |
| **阻止的域名和 IP（Blocked domains and IPs）** | 沙箱 | 始终被阻止，即使在其他地方被允许。Cloud Agents 不使用此列表。 |
| **Cloud Agent 允许目的地（Cloud agent allowed destinations）** | Grok Build 托管的 Cloud Agents | 在 Cloud Agent 的出口代理处应用。一个条目可以在一个端口上允许一个公网 IPv4 地址或范围。 |

这些列表也可能被标为 **Sandbox Allowed Destinations**、**Cloud Agent Egress Allowed Destinations** 和 **Blocked Domains/IPs**。

**Cloud agent egress uses the sandbox allowlist** 会让 Cloud Agents 使用沙箱列表。关闭它会为 Cloud Agents 分配自己的列表。

成员批准完整网络访问的命令会跳过团队的列表。要阻止成员这样批准，请限制可用的 [run modes](https://docs.grok.com/build/agents-window/agent/security/run-modes#team-controls)。

### Cloud Agent 访问模式与锁定

Cloud Agents 还有网络访问模式。对团队而言，**Network access policy** 提供 **Allow all network access**、**Defaults + team allowlist** 和 **Team allowlist only**。**Team allowlist only** 在 Enterprise 计划中提供。成员和已保存的环境对自己的允许列表也有相同的选择。

**Lock network access policy** 会把团队设置应用到每位成员和每个已保存的环境，使两者都无法覆盖它。在 Enterprise 团队中，除非管理员关闭，该锁定默认开启。在其他团队中，除非管理员开启锁定，成员或环境的设置优先于团队默认值。

每种模式、优先级规则和锁定详见 [Cloud Agent 网络访问](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)。

### 组织网络阻止列表

组织管理员可以为组织中的每个团队维护同一份阻止列表。Grok Bot 计算机和 Grok Build 托管的 Cloud Agents 会阻止该列表中的域名。要在沙箱中按地址阻止，请使用团队的 **Blocked domains and IPs** 列表。

在组织的 **Security** 页面，在 **Network blocklist** 下导入每行一个域名的 `.txt` 文件，然后打开 **Enforce network blocklist**。

当 **Enforce network blocklist** 开启时，该列表适用于每个团队的 Grok Bot 计算机和 Grok Build 托管的 Cloud Agents。它在各团队自己的被阻止站点之外额外生效。团队管理员会将其视为**组织网络阻止列表（Organization network blocklist）**，无法移除其条目。

对于 Cloud Agents，请注意以下限制：

* **仅限新 agent。** 新建、fork 和重建的 Cloud Agents 会应用该列表。运行中的 agent 保持其启动时使用的策略。
* **主机名匹配。** 当团队允许所有网络访问时，Cloud Agents 按主机名匹配被阻止的站点。当你需要严格边界时，请使用 **Team allowlist only**。

#### 文件格式与限制

文件为纯 UTF-8 文本，最多包含 50,000 个域名，每行一个。文件最大 8 MB。

* **子域名。** 每个域名会同时阻止其所有子域名。开头的 `*.` 是可选的，含义相同。
* **仅限纯域名。** 写 `example.com`，不要写 `https://example.com`。协议方案、URL 路径和下划线会被拒绝。
* **注释。** 以 `#` 开头的行是注释。要在域名后添加说明，在 `#` 前放一个空格。注释最长 200 个字符。

```text
# Phishing domains
example.com
*.example.net # covers example.net too
```

只要有一行无效，整个文件都会被拒绝。错误会按行列明问题。

要更新列表，请重新上传完整文件。每次上传都会替换之前的列表。

### 自托管机器

这些设置适用于 Grok Build 托管的 Cloud Agents。[自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted)上的 agent 使用机器自身的网络、防火墙和代理。

## 相关

* [Cloud Agent 网络访问](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)
* [沙箱网络访问](https://docs.grok.com/build/agents-window/agent/security/run-modes#network-access)
* [网络配置](https://docs.grok.com/build/agents-window/enterprise/network-configuration)
* [私有连接](https://docs.grok.com/build/agents-window/cloud-agent/private-connectivity)
* [安全概览](https://docs.grok.com/build/agents-window/security)
