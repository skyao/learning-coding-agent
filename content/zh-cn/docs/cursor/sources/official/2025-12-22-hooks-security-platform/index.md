---
title: "面向安全和平台团队的 Hooks"
linkTitle: "Hooks 安全生态"
date: 2025-12-22
originalTitle: "Hooks for security and platform teams"
sourceUrl: "https://cursor.com/blog/hooks-partners"
author: "Michael Feldstein, Michael Scherr & Travis McPeak"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 介绍 hooks 能力及生态合作伙伴：hooks 可在 agent 循环的特定阶段前后运行自定义脚本，用于观察、阻止或修改行为。合作伙伴覆盖 MCP 治理、代码安全、依赖扫描、agent 安全与密钥管理，包括 MintMCP、Oasis Security、Runlayer、Corridor、Semgrep、Endor Labs、Snyk 和 1Password。文中逐家说明其接入方式，例如 MintMCP 使用 beforeMCPExecution 和 afterMCPExecution hooks、Endor Labs 拦截包安装、1Password 在执行 shell 命令前校验所需环境文件是否已挂载。文末提供企业部署联系入口和 hooks 集成提交表单。

**保留理由**：列出了 hooks 的合作伙伴名单、各自覆盖的安全场景和使用的 hook 方式。

---

面向安全和平台团队的钩子（Hooks）

Michael Feldstein, Michael Scherr & Travis McPeak

今年早些时候，我们发布了 [钩子（hooks）](https://cursor.com/docs/hooks)，让组织可以用自定义脚本观察、控制和扩展 Cursor 的智能体循环（agent loop）。钩子在智能体循环的指定阶段之前或之后运行，可以观察、阻止或修改行为。

我们看到许多客户使用钩子将 Cursor 连接到他们的安全工具、可观测性平台、密钥管理器和内部合规系统。

为了更容易上手，我们正与已构建 Cursor 钩子支持的生态系统供应商合作。

## 钩子合作伙伴

我们的合作伙伴覆盖 MCP 治理、代码安全、依赖扫描、智能体安全和密钥管理。

### MCP 治理与可见性

**MintMCP** 使用 beforeMCPExecution 和 afterMCPExecution 钩子构建完整的 MCP 服务器清单、监控工具使用模式，并在响应到达 AI 模型之前扫描其中的敏感数据。

[将 MintMCP 与 Cursor 集成 ↗](https://www.mintmcp.com/blog/mcp-governance-cursor-hooks)

**Oasis Security** 将其 Agentic Access Management 平台扩展到 Cursor，使用钩子对 AI 智能体操作执行最小权限策略，并在企业系统中维护完整审计轨迹。

[将 Oasis Security 与 Cursor 集成 ↗](https://www.oasis.security/blog/cursor-oasis-governing-agentic-access)

**Runlayer** 使用钩子包装 MCP 工具并与其 MCP 代理（broker）集成，使组织能够集中控制和查看所有智能体与工具之间的交互。

[将 Runlayer 与 Cursor 集成 ↗](https://www.runlayer.com/blog/cursor-hooks)

### 代码安全与最佳实践

**Corridor** 在代码编写过程中就代码实现和安全设计决策向智能体提供实时反馈。

[将 Corridor 与 Cursor 集成 ↗](https://corridor.dev/blog/corridor-cursor-hooks/)

**Semgrep** 使用钩子自动扫描 AI 生成的代码是否存在漏洞，向智能体提供实时反馈，要求重新生成代码，直到安全问题解决。

[将 Semgrep 与 Cursor 集成 ↗](https://semgrep.dev/blog/2025/cursor-hooks-mcp-server)

### 依赖安全

**Endor Labs** 使用钩子拦截包安装并扫描恶意依赖，在拼写诱惑（typosquatting）和依赖混淆（dependency confusion）这类供应链攻击进入代码库之前加以阻止。

[将 Endor Labs 与 Cursor 集成 ↗](https://www.endorlabs.com/learn/bringing-malware-detection-into-ai-coding-workflows-with-cursor-hooks)

### 智能体安全与保障

**Snyk** 将 Evo Agent Guard 与钩子集成，实时审查智能体操作，检测并防止提示词注入和危险工具调用等问题。

[将 Snyk 与 Cursor 集成 ↗](https://snyk.io/blog/evo-agent-guard-cursor-integration/)

### 密钥管理

**1Password** 使用钩子验证来自 1Password Environments 的所有必需环境文件在 shell 命令执行前已正确挂载，从而实现即时密钥访问，而无需将凭据写入磁盘。

[将 1Password 与 Cursor 集成 ↗](https://marketplace.1password.com/integration/cursor-hooks)

---

要部署具有企业功能和优先支持的 Cursor，[与我们的团队交流](https://cursor.com/contact-sales?source=hooks-partners-blog)。

如果你想提交你的钩子集成，请[填写此表单](https://docs.google.com/forms/d/e/1FAIpQLSd8iXLQqoUoFXngRrUv7YpBaBVJarKP3pYFY11kmX4BwoyTew/viewform)。
