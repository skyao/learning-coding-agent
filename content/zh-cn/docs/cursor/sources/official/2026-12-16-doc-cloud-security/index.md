---
title: "安全概览（Security overview）"
linkTitle: "安全概览"
date: 2026-12-16
originalTitle: "Security overview"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/security"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 运行环境, 开放与价格]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Cloud Agents 在 Grok Build 云的隔离 VM 中运行，一次运行经历 Start、Provision、Run、Persist、Hand off、Recycle 六个阶段，空闲后按生命周期计时器休眠再删除 VM 资源，PR 除非要求 draft 否则以 ready for review 打开。访问通过 Cursor GitHub 或 GitLab App 授予：管理员在组织级安装并只选择指定仓库，用户再连接各自的 Git 账号，Cloud Agent 只能访问触发用户原本可访问的仓库，不会扩权，团队可用 Protected Git Scopes 锁定 Git 组织。隔离上每个 agent 有独立 VM，运行时工作区基于 Firecracker microVM，Cloud Agent VM 运行在与 Grok Build 其他生产基础设施分离的 AWS 账户；传输使用 TLS 1.2 或更高，静态使用 AES-256 和每 agent 密钥，Enterprise 团队可映射客户管理的 KMS 密钥（CMEK/BYOK）。数据保留方面，运行工作区空闲后自动回收，VM 快照在 30 天不活动后自动删除，会话状态默认无限期保留且可按需删除，secrets 保留至手动删除；云 agent 运行在 Privacy Mode 下，不支持 Legacy Privacy Mode。Cloud Agents 会自动运行终端命令，原文列出的缓解层包括网络出口控制、Runtime Secrets 脱敏、HTTP secrets 代理注入、`.cursorignore` 文件排除、人工审查 PR 和 HSM 背书的 Ed25519 签名提交。

**保留理由**：记录云 agent 的访问授权链、隔离与加密机制、四类数据的保留期限、隐私模式和提示注入风险控制。

---

安全概览

云智能体（Cloud Agents）运行在 Grok Build 云中的隔离虚拟机里。要对照你的安全要求评估它们，请先了解智能体运行时会发生什么、访问权限如何授予、代码和数据存放在哪里、它们如何隔离与加密，以及你在每个阶段有哪些控制措施。

配置参考（包括机密类型、网络访问模式和出口 IP 范围）见[机密与网络（Secrets & Network）](https://docs.grok.com/build/agents-window/cloud-agent/security-network)。若要使用 OIDC 令牌在不依赖长期密钥的情况下将 VM 联合到 AWS、GCP、Azure 或自定义验证器，见 [OIDC 令牌（OIDC tokens）](https://docs.grok.com/build/agents-window/cloud-agent/identity)。

> [!NOTE]
>
> 认证、子处理者（subprocessor）和架构见[信任中心（Trust Center）](https://trust.cursor.com/)，你在整个 Grok Build 中可掌控的控制措施见[安全与隐私加固](https://docs.grok.com/build/agents-window/enterprise/security-hardening)。Grok Build 符合 SOC 2 Type 2，并承诺每年至少由信誉良好的第三方进行一次渗透测试。

## 云智能体如何工作

云智能体是在 Grok Build 云中的虚拟机里运行、而不是在开发者笔记本电脑上运行的编码智能体（coding agent）。VM 持有完整的开发环境：克隆的仓库、已安装的依赖、配置好的机密（secret）以及网络访问。

一次运行会经过以下阶段：

1. **开始（Start）。** 用户或集成从 Web 应用、IDE、CLI、API、Slack 或关联的 issue 或拉取请求启动任务。
2. **准备（Provision）。** Grok Build 为该智能体准备一台隔离 VM，并将已授权的仓库克隆进去。
3. **运行（Run）。** 智能体在 VM 内运行代码和工具，并将进度、输出和产物（artifact）流式传回给用户。
4. **持久化（Persist）。** 对话状态、元数据和产物被保存到托管存储，以便你查看和恢复这次运行。
5. **交接（Hand off）。** 智能体推送分支并打开拉取请求，供人工在任何合并发生之前评审。除非你要求创建 draft，否则拉取请求会以可供评审（ready for review）的状态打开。
6. **回收（Recycle）。** 运行空闲后，VM 运行时资源先休眠（hibernate），再按生命周期计时器删除。

## 访问与授权

云智能体通过 Cursor GitHub 或 GitLab App 访问你的代码，而不是通过任何个人的凭据。

* **管理员安装应用。** 启用云智能体需要 Grok Build 和你的 Git 提供商（Git provider）两侧的管理员权限。管理员在你的 Git 组织上安装 Cursor 应用，并只授予你选择的仓库的访问权限。
* **用户连接自己的账号。** 应用安装后，每个想启动智能体的用户都要连接自己的 Git 账号。这是在组织级安装之上的第二层、按用户划分的权限层。
* **访问权限是继承的，绝不会被扩大。** 云智能体只能访问触发它的用户原本就能访问的仓库。启动智能体绝不会授予该用户原本没有的仓库访问权限。

团队管理员还可以更进一步，使用[受保护的 Git 范围（Protected Git Scopes）](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#protected-git-scopes)把某个 Git 组织锁定到你的 Grok Build 组织，这样只有你的团队可以在其仓库上启动云智能体。

Grok Build 员工无权访问云智能体 VM 内的代码。访问尝试受到 Grok Build 安全团队监控。

## 隔离与基础设施

每个智能体都在自己的 VM 边界内运行，而不是共享的进程沙箱中。一个智能体看不到另一个智能体的代码、环境或状态。

* **每个智能体独立 VM。** 每个智能体都获得专用的环境，与其他智能体和其他用户隔离。
* **微虚拟机（microVM）隔离。** 运行时工作区运行在基于 Firecracker 的 microVM 基础设施上。
* **账户级隔离。** 云智能体 VM 运行在与 Grok Build 其余生产基础设施分离的 AWS 账户中，因此代码执行环境与 Grok Build 的其他服务被隔开。

## 加密

Grok Build 对云智能体数据的传输和静态存储都进行加密。

* **传输中。** 服务间和服务与客户端之间流量使用 TLS 1.2 或更高版本。
* **静态存储。** 使用 AES-256 和每智能体独立密钥，因此每个智能体的会话数据都用各自的密钥加密。
* **客户管理的密钥。** Enterprise 团队可以为云智能体的服务端加密映射客户管理的 KMS 密钥（CMEK/BYOK），从而由你控制密钥轮换和访问。见[数据加密](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance#data-encryption)。

## 存储哪些数据、存放在哪里以及保留多久

云智能体会涉及四类数据。每一类数据都存储在不同位置，并遵循各自的保留规则。

| 数据 | 包含内容 | 存放位置 | 保留期限 |
| :--- | :--- | :--- | :--- |
| **运行时工作区（Runtime workspace）** | 正在运行的运行所检出的仓库、构建产物和工具执行上下文 | 隔离的云智能体 VM | 运行空闲后自动回收；当你发送后续提示时计时器会刷新 |
| **VM 快照（VM snapshots）** | VM 磁盘（包括克隆的代码）的时间点副本，用于无需重新克隆即可启动和恢复 | 活动 VM 之外的快照与缓存层，已加密 | 不活动滚动 30 天后过期；每次启动或恢复都会延长，之后自动删除 |
| **对话状态（Conversation state）** | 构成对话记录的提示、模型响应、工具调用、diff 上下文和演示产物 | Grok Build 后端，使用每智能体密钥加密 | 默认无限期保留，以便你回看和恢复运行；可按需删除 |
| **机密与令牌（Secrets and tokens）** | 你配置的云智能体机密、OAuth 令牌和 API 凭据 | Grok Build 后端中的加密凭据存储 | 保留至你将其删除或移除 |

[删除智能体 API（Delete Agent API）](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#delete-an-agent-permanently)可按需删除智能体的对话记录和产物。快照无法按需删除；它们遵循上面的 30 天不活动窗口。Enterprise 团队还可以通过[保留策略](https://docs.grok.com/build/agents-window/cloud-agent/security-network#cloud-agent-retention-policies)为对话保留期设置上限。保留与删除的完整细节见[数据保留](https://docs.grok.com/build/agents-window/cloud-agent/security-network#data-retention)。

## 隐私与模型数据

云智能体在[隐私模式（Privacy Mode）](https://cursor.com/privacy-overview)下运行。开启隐私模式后，Grok Build 绝不会用云智能体访问的代码或其运行产生的提示与响应来训练模型。大多数模型还在 Grok Build 的零数据保留协议下运行，因此提供商不会存储或训练这些请求与响应。逐模型的细节和例外见[隐私与数据治理](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance)。

> [!TIP]
>
> 云智能体不支持旧版隐私模式（Legacy Privacy Mode），因为智能体在运行时需要把代码和环境数据存储在云端。请在组织范围内强制启用标准隐私模式，使每次运行都继承其零数据保留保证。

## 自主性与提示注入

云智能体会自动运行终端命令，因此可以反复迭代测试，而不必每一步都停下来等待批准。这比前台智能体（foreground agent）更自主，也改变了风险模型：在智能体读取的内容中植入指令的攻击者（即提示注入（prompt-injection）攻击）可能试图让智能体把代码外泄（exfiltrate）到外部主机。见 [OpenAI 对云智能体提示注入风险的说明](https://platform.openai.com/docs/codex/agent-network#risks-of-agent-internet-access)。

遏制这一风险的层次：

* **网络出口控制。** 将出站流量限制为默认集合加你的允许列表（allowlist），或仅限你的允许列表，使被攻陷的智能体无处发送数据。Enterprise 管理员可以在组织范围内锁定该策略。见[网络访问](https://docs.grok.com/build/agents-window/cloud-agent/security-network#network-access)。
* **脱敏的运行时机密。** 将机密标记为[运行时机密（Runtime Secrets）](https://docs.grok.com/build/agents-window/cloud-agent/security-network#runtime-secrets)，这样它们的值会从对话记录、工具输出和提交中剔除，永远不会到达模型。
* **由代理注入的 HTTP 机密。** 将 API 令牌存为 [HTTP 机密（HTTP secrets）](https://docs.grok.com/build/agents-window/cloud-agent/http-secrets)，使 VM 只持有不起作用的占位符，而在向所配置主机发出的请求中，由出口代理在 VM 之外注入真实值。
* **文件排除。** 将敏感路径添加到 [`.cursorignore`](https://docs.grok.com/build/agents-window/reference/ignore-file)，使其不进入智能体的上下文。
* **人工介入的交接。** 智能体打开拉取请求供评审。在有人评审该变更之前，不会合并任何内容。
* **签名提交。** 智能体的每次提交都用由 HSM 支持的 Ed25519 密钥签名，并在 GitHub 上显示「Verified」徽章，因此智能体编写的变更可追溯，并能满足签名提交的分支保护要求。见[签名提交](https://docs.grok.com/build/agents-window/cloud-agent/security-network#signed-commits)。

如需更深层的防御，可将这些措施与[钩子（hooks）](https://docs.grok.com/build/agents-window/hooks)配合，在智能体生命周期节点强制执行策略并记录活动，并让 [Bugbot](https://docs.grok.com/build/agents-window/bugbot) 或 [Security Review](https://docs.grok.com/build/agents-window/security-review) 在智能体输出交付前进行审查。

## 风险考量

| 风险 | 缓解措施 |
| :--- | :--- |
| **完整代码库位于云端** | 每个智能体隔离的 VM、AES-256 加密，以及按生命周期计时器自动删除 VM 和快照。 |
| **第三方或内部人员访问** | Grok Build 员工无权访问智能体 VM 中的代码，访问尝试受到监控。VM 运行在与 Grok Build 其他服务分离的 AWS 账户中。 |
| **智能体自主性** | 范围受仓库和触发用户的访问权限约束。对外访问仅限配置的工具和终端命令，受网络出口控制约束，并通过拉取请求接受评审。 |
| **网络访问与外泄** | 默认开启互联网访问，但可限制为允许列表中的域，乃至仅限允许列表，并可在组织范围内锁定。 |
| **机密暴露** | 加密的机密存储、从模型中排除的脱敏运行时机密、在出口代理处注入的 [HTTP 机密](https://docs.grok.com/build/agents-window/cloud-agent/http-secrets)、限定于 Docker 构建的仅构建期机密，以及用于短时云联合的 [OIDC 令牌](https://docs.grok.com/build/agents-window/cloud-agent/identity)。 |

## 可审计性

云智能体活动会被记录并可归属到具体来源。

* **会话日志。** 运行会被记录，团队管理员可以从[云智能体仪表盘](https://grok.com/dashboard/cloud-agents)查看活动。
* **可归属的变更。** 智能体创建的每次提交和拉取请求都会被归属并显示在你的 Git 历史中，且带有已签名、已验证的提交。
* **审计日志。** 认证和管理事件会流入你的[审计日志](https://docs.grok.com/build/agents-window/enterprise/compliance-and-monitoring#audit-logs)，Enterprise 团队可将其流式传输到 SIEM、webhook 或 S3。
* **运行诊断。** 内置的 [Grok Build Cloud MCP](https://docs.grok.com/build/agents-window/cloud-agent/capabilities#grok-build-cloud-mcp)会公开一次运行的对话记录、运行事件、环境详情和设置日志。

## 数据删除

| 机制 | 删除内容 | 方式 |
| :--- | :--- | :--- |
| **存档（Archive）** | 从仪表盘隐藏智能体 | 在[仪表盘](https://grok.com/dashboard/cloud-agents)中存档 |
| **删除智能体 API** | 智能体的对话记录和产物 | [删除智能体 API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#delete-an-agent-permanently) |
| **快照过期** | VM 快照和缓存的代码 | 不活动 30 天后自动删除 |
| **保留策略（Enterprise）** | 早于所选窗口的对话 | [保留策略](https://docs.grok.com/build/agents-window/cloud-agent/security-network#cloud-agent-retention-policies) |
| **账户删除** | 账户及其关联数据 | [删除账户](https://docs.grok.com/build/agents-window/help/account-and-billing/delete-account) |

## 常见问题（FAQ）

**云智能体比本地智能体更不安全吗？**

它们有着不同的风险画像，而不是更差。在带出口限制和最小权限的隔离沙箱中无人值守地运行智能体，可能比开发者的笔记本电脑更严格，后者通常拥有完全互联网访问和提升的权限。

**Grok Build 会永久存储整个仓库吗？**

不会。Grok Build 会克隆仓库来运行智能体，该克隆可以保存在 VM 快照中以加快后续启动，但不会无限期保留。快照在不活动 30 天后删除。

**云智能体能访问开发者无权访问的仓库吗？**

不能。访问权限由触发它的开发者的 Git 访问权限决定。云智能体无法访问开发者原本没有权限的仓库。

**你可以限制云智能体访问哪些仓库吗？**

可以。云智能体只能访问你通过 Git 提供商连接授权的仓库。你可以控制哪些仓库可用，管理员可以用[受保护的 Git 范围](https://docs.grok.com/build/agents-window/enterprise/model-and-integration-management#protected-git-scopes)锁定范围。

**云智能体能读取机密和凭据吗？**

通过仪表盘中的 Secrets 标签页配置机密。它们静态时用 KMS 加密，传输中加密，并在运行时作为环境变量注入。将敏感值标记为[运行时机密](https://docs.grok.com/build/agents-window/cloud-agent/security-network#runtime-secrets)，使其不进入对话记录、工具输出和提交。作为实践，请将机密排除在仓库之外；如果敏感文件必须放在仓库中，请将它们加入 [`.cursorignore`](https://docs.grok.com/build/agents-window/reference/ignore-file)。对于云角色，请从 VM 铸造 [OIDC 令牌](https://docs.grok.com/build/agents-window/cloud-agent/identity)，而不是存储长期访问密钥。

**你可以审计云智能体活动吗？**

可以。会话会被记录，管理员可以从仪表盘查看活动，智能体创建的每次提交和拉取请求都会在你的 Git 历史中归属到来源。Enterprise 团队可以将审计日志流式传输到 SIEM。

**数据如何删除？**

从仪表盘存档智能体，或使用[删除智能体 API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#delete-an-agent-permanently)移除其对话记录和产物。完整账户删除和 Enterprise 保留策略会按更大的时间范围删除数据。

## 相关页面

* [机密与网络](https://docs.grok.com/build/agents-window/cloud-agent/security-network)：机密类型、网络访问模式、出口 IP 范围和签名提交。
* [HTTP 机密](https://docs.grok.com/build/agents-window/cloud-agent/http-secrets)：无需在 VM 内暴露值即可由出口代理注入凭据。
* [OIDC 令牌](https://docs.grok.com/build/agents-window/cloud-agent/identity)：短期 JWT 和云联合。
* [隐私与数据治理](https://docs.grok.com/build/agents-window/enterprise/privacy-and-data-governance)：数据流、隐私模式和加密。
* [安全与隐私加固](https://docs.grok.com/build/agents-window/enterprise/security-hardening)：你在整个 Grok Build 中配置的控制措施。
* [信任中心](https://trust.cursor.com/)：认证、子处理者和架构。

> [!NOTE]
>
> 本页内容不取代 [MSA](https://cursor.com/terms/msa)、[DPA](https://cursor.com/terms/dpa) 或其他有约束力的合同条款。
