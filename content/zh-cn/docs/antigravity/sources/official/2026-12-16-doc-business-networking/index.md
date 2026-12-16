---
title: "网络配置与端点"
linkTitle: "网络配置与端点"
date: 2026-12-16
originalTitle: "Networking and endpoints"
sourceUrl: "https://antigravity.google/docs/business/networking/"
altUrls: ["https://antigravity.google/docs/business/networking.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Google Cloud 上 Google Antigravity 的区域部署位置、企业防火墙与 mTLS 允许列表以及 Private Service Connect (PSC) 路由配置。多区域数据驻留端点 us 和 eu 及 PSC 仅适用于 Google Cloud 托管的 Gemini Enterprise 和 Google Cloud 项目部署，Gemini Team 套餐、Google Workspace 按量付费和 Gemini Admin Console 部署目前运行在 global 端点。列出 Antigravity App、Antigravity CLI (agy) 和 IDE 扩展在 TCP 443 端口需放行的 OAuth/SSO、编排服务、Gemini Platform API、Discovery Engine、客户端服务及更新安装器主机名表格，使用 us 或 eu 时仍需保持全局端点 businessaicode.googleapis.com 和 cloudcode-pa.googleapis.com 可达。还说明屏蔽 daily-cloudcode-pa.googleapis.com 和 aicode.googleapis.com 以阻止个人 Google 账号登录的做法，以及为 us 或 eu 区域配置 PSC 区域端点、私有 Cloud DNS 区域并保留全局端点路由的步骤。

**保留理由**：提供了企业环境按区域配置防火墙允许列表和 mTLS 端点的完整主机名清单、阻止个人账号的域名以及 PSC 配置步骤，其他页面没有这些具体网络细节。

---

网络配置与端点

为 Google Cloud 上的 Google Antigravity 配置区域部署位置、企业防火墙与双向 TLS（mTLS）允许列表，以及 Private Service Connect（PSC）路由。

部署范围

多区域数据驻留端点（**`us`** 和 **`eu`**）和 **Private Service Connect（PSC）** 适用于 **Google Cloud 托管**的 [Gemini Enterprise](https://antigravity.google/docs/enterprise) 和 [Google Cloud 项目](https://antigravity.google/docs/gemini-api) 部署。**[Gemini Team 套餐](https://antigravity.google/docs/teams)**、**[Google Workspace 按量付费](https://antigravity.google/docs/workspace)** 和 **Gemini Admin Console** 部署目前运行在 **`global`** 端点上。

## 区域端点

对于在 Google Cloud 控制台中管理的 **Gemini Enterprise** 套餐，Antigravity CLI、Antigravity App 和 IDE 扩展支持多区域部署端点，以满足区域数据驻留要求：

| 区域 | 位置 ID | 支持的能力 |
| --- | --- | --- |
| **全球** | `global` | 文本生成、代码推理、多模态、图像生成 |
| **美国**（多区域） | `us` | 文本生成、代码推理、多模态 |
| **欧盟**（多区域） | `eu` | 文本生成、代码推理、多模态 |

注意

图像生成仅在 **`global`** 部署端点上可用。

完整的端点规格请参阅 [Google Cloud 部署端点文档](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/locations#global)。

## 网络允许列表与 mTLS 端点

如果你的组织使用企业防火墙、代理或上下文感知访问规则限制出站开发者流量，请为 Antigravity App、Antigravity CLI（`agy`）和 Antigravity IDE 扩展在 TCP 端口 `443` 上允许以下端点：

| 服务与协议 | 允许的主机名（TCP 端口 443） |
| --- | --- |
| **OAuth、SSO 与 BYOID / WIF 登录**（标准 HTTPS） | `accounts.google.com`  
`oauth2.googleapis.com`  
`auth.cloud.google` _（BYOID/WIF）_  
`sts.googleapis.com` _（BYOID/WIF）_  
`antigravity.google` |
| **AI 开发者工具编排 — 全球、美国、欧盟**（标准 HTTPS） | `businessaicode.googleapis.com`  
`businessaicode.us.rep.googleapis.com`  
`businessaicode.eu.rep.googleapis.com` |
| **AI 开发者工具编排**（双向 TLS） | `businessaicode.mtls.googleapis.com` |
| **Gemini Platform API — 全球、美国、欧盟**（标准 HTTPS） | `aiplatform.googleapis.com`  
`*-aiplatform.googleapis.com`  
`aiplatform.us.rep.googleapis.com`  
`aiplatform.eu.rep.googleapis.com` |
| **Gemini Platform API**（双向 TLS） | `aiplatform.mtls.googleapis.com` |
| **Discovery Engine — 全球、美国、欧盟**（标准 HTTPS） | `discoveryengine.googleapis.com`  
`us-discoveryengine.googleapis.com`  
`eu-discoveryengine.googleapis.com` |
| **Discovery Engine — 全球、美国、欧盟**（双向 TLS） | `discoveryengine.mtls.googleapis.com`  
`us-discoveryengine.mtls.googleapis.com`  
`eu-discoveryengine.mtls.googleapis.com` |
| **客户端服务、设置与项目发现**（标准 HTTPS） | `cloudcode-pa.googleapis.com`  
`cloudresourcemanager.googleapis.com`  
`www.googleapis.com` |
| **App 与 CLI 更新和安装程序**（标准 HTTPS） | `antigravity-hub-auto-updater-974169037036.us-central1.run.app`  
`antigravity-cli-auto-updater-974169037036.us-central1.run.app`  
`storage.googleapis.com`（路径 `/antigravity-public/`） |

注意

**所有区域都需要全局端点**：即使使用 `us` 或 `eu` 多区域位置，客户端在登录期间也会连接全局端点（`businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com`），以发现分配的许可证并加载模型目录，然后再将推理流量路由到 `*.<location>.rep.googleapis.com`。请确保所有区域都能访问这两个全局端点。

注意

**更新端点**：Antigravity App 在 `antigravity-hub-auto-updater-974169037036.us-central1.run.app` 检查更新，CLI 从 `antigravity-cli-auto-updater-974169037036.us-central1.run.app` 更新和安装。两者都从 `storage.googleapis.com/antigravity-public/` 下载发布文件。如果这些端点被阻止，`agy update` 会因连接错误而失败，App 也会停止更新且不显示错误。

## 阻止使用个人 Google 账号登录

请勿为 Gemini Team 套餐或 Workspace 按量付费屏蔽这些域名

屏蔽 `daily-cloudcode-pa.googleapis.com` 和 `aicode.googleapis.com` 也会屏蔽 **[Gemini Team 套餐](https://antigravity.google/docs/teams)** 和 **[Google Workspace 按量付费](https://antigravity.google/docs/workspace)** 套餐（以及个人 Google 账号），因为这些套餐依据 [Antigravity 服务条款](https://antigravity.google/terms)运行，并使用相同的端点。只有当你的组织完全使用 **[Gemini Enterprise](https://antigravity.google/docs/enterprise)** 或依据 [Google Cloud 服务条款](https://cloud.google.com/terms)计费的 **[Google Cloud 项目](https://antigravity.google/docs/gemini-api)** 时，才应用此屏蔽。

对于 **Gemini Enterprise** 和 **Google Cloud 项目**部署（受 Google Cloud 服务条款管辖），Antigravity 会将个人消费级套餐会话与 Gemini Enterprise 或 Google Cloud 项目会话路由到不同的 API 域名。要阻止企业网络或受管理工作站上的用户使用个人 Google 账号或消费级套餐，请在 DNS 过滤器、企业防火墙或代理处阻止对消费级端点的出站访问，同时保持 `cloudcode-pa.googleapis.com` 和上述企业端点允许：

*   `daily-cloudcode-pa.googleapis.com`
*   `aicode.googleapis.com`

由于此屏蔽在域名（DNS 或 TLS SNI）层面运作，因此不需要第 7 层 SSL 拦截 Web 代理。对于通过企业代理或网关路由流量的组织，请参阅 Google Cloud 文档中的[为 Antigravity 配置企业网关](https://docs.cloud.google.com/gemini/enterprise/docs/ai-developer-tools/deploy-enterprise-gateway)。

## 用于区域端点的 Private Service Connect（PSC）

当你选择 `us` 或 `eu` 位置时，Antigravity 会连接多区域端点（`*.<location>.rep.googleapis.com`），例如 `businessaicode.us.rep.googleapis.com` 和 `aiplatform.us.rep.googleapis.com`。

全局 Private Google Access VIP（`private.googleapis.com` 和 `restricted.googleapis.com`）以及全局 Private Service Connect（PSC）端点提供的是针对 `*.googleapis.com` 的单级通配符 TLS 证书，无法匹配多级的 `*.<location>.rep.googleapis.com` 子域名。如果你的网络在 `us` 或 `eu` 位置通过 PSC、Private Google Access 或 VPC Service Controls 私有路由 Google API，请完成以下步骤：

1.  **创建 PSC 区域端点**：在你的 VPC 中为所选区域使用的每个多区域 API 配置 [Private Service Connect 区域端点](https://docs.cloud.google.com/vpc/docs/access-regional-google-apis-endpoints)（`businessaicode.<location>.rep.googleapis.com`，以及在使用按量付费计费或应用默认凭据时的 `aiplatform.<location>.rep.googleapis.com`）。
2.  **配置私有 Cloud DNS 区域**：为每个区域主机名创建私有 Cloud DNS 区域（例如 `businessaicode.us.rep.googleapis.com.`），并添加指向保留的内部区域 PSC IP 地址的 `A` 记录。
3.  **保持全局端点经由你的全局端点路由**：通过你的[全局 PSC 端点](https://docs.cloud.google.com/vpc/docs/configure-private-service-connect-apis)或 Private Google Access 配置路由 `businessaicode.googleapis.com` 和 `cloudcode-pa.googleapis.com`，以便初始许可证发现和模型目录请求能够成功。

## 相关页面

[管理员控制与安全](https://antigravity.google/docs/business/security)配置 VPC Service Controls（VPC-SC）、审计日志记录和人在回路中的工具权限。

[故障排查](https://antigravity.google/docs/business/troubleshooting)解决区域 x509 TLS 证书不匹配和连接错误。
