---
title: "企业指南：保护编程智能体安全"
linkTitle: "企业保护编程智能体"
date: 2026-11-23
originalTitle: "The enterprise guide to securing coding agents"
sourceUrl: "https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去标题下的 Category、Product、Date、Reading time、Share 列表和页面尾部“Related articles”区块，一级标题降为普通文本，去掉链接文字里的“(opens in new tab)”，图片下载到 images/，文末鸣谢与披露照录。原文存为 original.md。claude.com 文章不署名，author 记「未署名」。

**内容摘要**：该指南面向安全和技术负责人，讨论企业规模化使用 Claude Code 时如何界定和限制风险；开篇引用 Salesforce 标准化使用 Claude Code 后每个开发者合并的 PR 增加 79%、总事故减少 5%（文末注明 Salesforce Ventures 是 Anthropic 投资者）。指南提出评估编程智能体的六个问题，并列出四类 AI 特有风险（凭据泄露与权限滥用、未经审核的依赖与扩展、数据外泄、提示注入）及缓解做法。防御分为判断层（对齐训练、提示注入探测、auto mode 分类器）和固定边界层（权限规则、Bash 命令解析、hooks、沙箱与出口白名单）；文中引用多项测试数据：无生产防护时 Claude 模型拒绝 81% 到 85% 的恶意请求并完成 98% 到 100% 的双用途和良性请求，Gray Swan 测试中开启探测后 Fable 5.2 攻击成功率从 89.8% 降至 28.2%、Opus 5.5 从 54.6% 降至 11.1%，Anthropic 资助的 Trajectory Labs 2026 年 7 月测试中 Claude Code auto mode 在 720 次尝试中零成功、OpenAI Codex 使用 GPT-5.6 Sol 在自动评审模式成功率 5.83% 而完全访问模式 19.03%，2026 年 8 月 1,053 名付费测试者人工发现 13.6% 的危险命令而 auto mode 拦截 89%。指南比较本地、本地沙箱（支持 macOS、Linux、WSL2，不支持原生 Windows）和云端会话三种环境，说明通过 managed settings 可将沙箱、网络白名单、凭据遮罩、MCP 白名单等设为 baseline 或 locked，并提示默认只采用最高优先级的托管设置来源、需设置 `managedSourcesBehavior` 为 `merge` 才合并多个来源。最后给出在单个低风险仓库试点两周且不改策略、观察分类器拒绝和沙箱拦截等的上线清单。

**保留理由**：把 Claude Code 的安全机制集中整理为面向企业负责人的框架，并汇集多项模型抗注入、auto mode 拦截率等测试数字、托管设置字段和分阶段试点清单。

---

企业指南：保护编程智能体安全

安全和技术负责人如何在扩展 Claude Code 的过程中理解和界定风险

## 快速且安全地交付

编程智能体很可能已经在你的组织里编写代码并提交 pull request。对许多领先企业来说，它们还在评审、测试和合并代码。

例如，[Salesforce](https://www.salesforce.com/news/stories/how-engineering-became-agentic/)¹ 在其整个工程组织统一采用 Claude Code 后[报告](https://www.salesforce.com/news/stories/how-engineering-became-agentic/)：

- **79%**：Salesforce 每位开发者合并的 pull request 更多
- **5%**：Salesforce 事故总数更少

随着智能体承担更多工作，技术负责人和安全负责人必须通过分层控制（例如经过检查的权限和有边界的运行环境）来缓解提示注入（prompt injection）和权限滥用等风险。

前两章着重界定风险范围。我们讨论每家 AI 提供商都应满足的要求，以及需要缓解的四类智能体风险。

接下来的三章着重限制风险边界。我们重点介绍可以通过 Claude Code 部署的防御层，以及如何集中管理和强制执行这些控制。

本指南旨在提供一个有用的智能体安全框架，让组织有信心信任并有效地规模化运行智能体。

![防御 AI 智能体的组成部分示意图：对输入的外部检查、位于具有硬性上限的环境中的概率模型，以及对输出动作的外部检查。](images/img-01-39d1a7.png)

防御 AI 智能体的组成部分：模型、其周围的环境，以及对进入和离开的内容所进行的外部检查。

配套指南

### 本指南与 AI-Native SDLC Playbook 的关系

本指南有一份配套资料。[AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) 介绍如何围绕智能体重新设计软件开发，从规划到维护逐阶段展开。本指南则介绍这些工作之下的安全控制。

阅读该 playbook，决定智能体在你的生命周期中处于什么位置。阅读本指南，决定它们到了那里之后被允许做什么。

[阅读 AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)

*本指南面向使用 Claude Team 和 Enterprise 套餐的组织编写。如果你通过 AWS、Google Cloud 或 Microsoft Azure 等云提供商使用 Claude，同样的原则和本地控制同样适用。*

## 01 设定智能体安全的标准

每个编程智能体都要问的六个问题 · 将 SaaS 要求应用于你的 AI 提供商

![](images/img-02-07c12c.webp)
> 「在智能体 AI 时代，CISO 的职责不是实现零风险。相反，我们的工作是让智能体风险变得可读且可界定。这样，我们就能有意识地接受自己能够管理的风险，让业务按照我们的条件推进，而不是被风险裹挟。」

[Jason Clinton](https://claude.com/resources/articles/ciso-guide-to-agentic-ai)，Anthropic 副 CISO

### 每个编程智能体都要问的六个问题

以下是负责人在评估编程智能体时可以提出的六个问题，用来验证它们是否已为企业做好准备。

| 要问的问题 | 为什么值得关注 | 好的回答 | 薄弱的回答 |
| --- | --- | --- | --- |
| **模型是否会在应该拒绝时拒绝？** | 模型是对有害请求的第一道检查，使不良操作发生的可能性更低。 | 拒答被训练进权重，并公布相关比例。 | 「我们的 system prompt 指示模型拒绝。」 |
| **动作在被模型之外的机制检查后才会执行吗？** | 外部检查可以在模型被欺骗或判断失误时发现问题。 | 对命令的静态分析和单独的评估模型。提示注入探针。 | 「这个模型非常强大。」 |
| **影响范围是否由环境限定？** | 这限定了事件的严重程度，从而限定了风险。 | 管理员可以要求并设为故障关闭（fail closed）的内核级沙箱，或每个会话使用隔离的 VM。网络层的出口白名单。 | 「系统已指示智能体不要离开工作目录。」 |
| **策略能否被集中锁定？** | 设定个人无法推翻的最低标准。 | 托管设置，带有本地用户无法覆盖的硬性拒绝规则。 | 「每位开发者各自的配置文件，以及一份靠自觉遵守的策略文档。」 |
| **智能体编写的代码是否安全？** | 代码量正在扩大，如果检查的规模跟不上代码量，漏洞就可能被交付出去。 | 自动化安全评审，并由人工批准高风险变更。 | 「模型经过训练，会编写安全的代码。」 |
| **你能重建一次事件的全貌吗？** | 合规。持续改进安全。 | 会话[遥测导出](https://code.claude.com/docs/en/monitoring-usage)、[审计 API](https://platform.claude.com/docs/en/manage-claude/compliance-api)（Enterprise），并明确列出已知的不足。 | 「如有请求可提供日志。」 |

### 将 SaaS 要求应用于你的 AI 提供商

你已经有一份 SaaS 提供商检查清单，其中的控制项包括单点登录、基于角色的访问、数据处理条款和审计日志。用类似的检查清单要求 AI 提供商。例如，Claude Code 通过以下方式支持这些安全期望：

- **单点登录与基于角色的访问控制**（Enterprise），按你管理其他企业工具的方式进行管理。
- 根据我们的商业条款，**我们不会用代码或提示词训练生成式模型**，除非你的组织选择与我们共享这些数据。
- **企业前沿保障（Enterprise Frontier Safeguards，分阶段推出）**将零数据保留（zero data retention）的隐私性与最先进的防护相结合，用于在能力极强的模型中检测滥用。数据可以用你自己的密钥加密，并在你控制的存储中保留有限时间。[了解更多](https://www.anthropic.com/news/enterprise-frontier-safeguards)。
- 在 Enterprise 上，一旦应用 HIPAA 配置，Claude Code CLI 和桌面 app 本地模式下的 Code 标签页均享有 **BAA** 覆盖。
- 云平台上的**加密选项**：Amazon Bedrock 上使用 AWS KMS 中的客户管理密钥，Google Cloud 上使用 CMEK，或 Microsoft Foundry 的 Hosted on Azure 选项。
- [Anthropic Trust Center](https://trust.anthropic.com) 中的 **SOC 2 Type 2 报告和 ISO 27001 证书**。

给安全团队

### 获得安全工作的许可

[Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program)（CVP，网络验证计划）向符合条件的网络安全专业人员提供高级网络安全能力和降低拦截的分类器。

[Enterprise Frontier Safeguards](https://www.anthropic.com/news/enterprise-frontier-safeguards) 旨在让符合条件的组织将数据存储在其控制的云基础设施中。

## 02 识别 AI 特有的风险

凭据泄露与权限滥用 · 未经审核的依赖与扩展 · 数据外泄 · 提示注入

安全和技术负责人熟悉凭据泄露、权限滥用、受损依赖和内部威胁等风险。然而，当涉及智能体时，攻击面、速度和规模都会发生变化。让我们看看其中一些风险。

| 风险 | 如今你如何处理 | 有了智能体后有什么变化 |
| --- | --- | --- |
| **凭据泄露与权限滥用** | 最小权限、短期 token、通过工作负载身份或 OIDC 实现无密钥认证。定期审查权限过大的账户。人为个人使用具名账户，软件按工作负载使用身份。 | 凭据应短暂有效，并限定在任务或作业范围内，而不是开发者的全部访问权限。智能体在开发者的会话中行动，而 Claude Code 之外的大多数日志只显示开发者的名字。 |
| **未经审核的依赖与扩展** | 固定版本、评审门禁、清单变更需要两名审阅者。配置纳入版本控制。 | 智能体添加经审核和未经审核依赖的速度都快于手动流程。扩展在连接的那一刻就会向智能体下达指令。 |
| **数据外泄** | 网络层的出口白名单。 | 被攻陷的智能体可以通过你已经允许的服务向外发送数据。与传统恶意软件不同，它可以尝试多条路径，而攻击者不必事先明确指定这些路径。 |
| **内部风险** | 社会工程意识培训、验证、报告渠道。 | 提示注入：检查转移到工具调用和网络边界。 |

### 风险 1：凭据泄露与权限滥用

智能体能读取的任何内容，都可能被它泄露。这包括长期有效的 AWS access key 或 GitHub token 等凭据。

如何缓解

从智能体的环境中移除长期保存的密钥（standing secrets）。通过工作负载身份或 OIDC 进行无密钥认证，可为智能体的每个作业或会话提供短期 token，因此不存在可泄露的长期密钥。在必须有 token 的地方，让它寿命短、范围窄。使用 hooks 阻止包含密钥的提交，并在推送时开启密钥扫描。在开发者的机器上，沙箱可以向命令隐藏凭据。云会话无法读取开发者的机器，因此 VM 中仅有的密钥就是由你放置的，例如环境变量或上传的仓库中的文件。

智能体能做的任何事，都可能被一个被攻陷或过于急切的智能体滥用。默认情况下，Claude Code 中的智能体以监管它的开发者的身份运行。发生事件时，你可能需要区分智能体动作和开发者动作，以便作出恰当响应。

如何缓解

应用[最小能动性（least agency）](https://claude.com/resources/articles/ciso-guide-to-agentic-ai)，即智能体版的[最小权限](https://csrc.nist.gov/glossary/term/least_privilege)。[在模型之外依据策略检查工具调用](https://code.claude.com/docs/en/permissions)，这样超出请求发起用户或任务权限的请求就会被你设定的规则拒绝。按照审查其他过大权限账户和非活跃账户的同一计划，审查智能体身份。

保留会话记录，并[导出 OpenTelemetry 数据](https://code.claude.com/docs/en/monitoring-usage)，这样你就能看到智能体做了什么、读取了什么。在你的 CI/CD 流水线中，给智能体一个自己的身份，一个你能够限定范围并撤销、而不必触碰任何开发者账户的身份。[你可以用 Claude Code 的 GitHub Action 做到这一点，它以自己专属的 GitHub App 运行。](https://code.claude.com/docs/en/github-actions)

![示例性的 pull request 对话：Claude 以自己专属的 GitHub App 运行，以其自己的名义而不是开发者的账户添加了两个已验证的提交和一条评论。](images/img-03-448c24.png)

pull request 对话的示例。在流水线中，智能体的工作以其自己的名义呈现。

### 风险 2：未经审核的依赖与扩展

智能体式编码加快了代码生成与评审的速度，这也包括添加依赖和进行配置更改的速度。

当你让一个智能体添加 JSON schema 校验时，它会找到一个包、添加最新版本，并在几分钟内得到可运行的代码。如果智能体没有被指向正确的方向，这种速度可能成为风险。

MCP 服务器、插件、skills、子智能体定义以及仓库的 `CLAUDE.md` 文件也是依赖，它们值得得到你给予软件包的那种审查。与受损的库不同——后者会等待被调用——它们一加载就会触及智能体。它们的描述和指令在智能体开始任何工作之前就进入了上下文窗口。

如何缓解

把智能体指向一个经过审核的包的内部仓库，并利用出口白名单使其成为它们唯一能访问的仓库。云会话默认允许公共仓库，因此请将共享环境的网络访问设置调整为一致，或者如果该仓库位于你的私有网络中，则使用自托管环境（公开测试版）。将依赖固定到具体版本，并配合自动化的升级 pull request，让安全补丁仍能快速落地。以同样的方式处理 MCP 服务器、插件和 skills，并使用 marketplace 白名单。

在 Enterprise 套餐上，当有人在你组织中上传或编辑第三方 skills 和 plugins 时，[skill 和插件扫描](https://support.claude.com/en/articles/15927065-get-started-with-skill-and-plugin-scanning)会检查其中的恶意内容。

![Enterprise 套餐中一个未通过安全扫描的插件的示例管理员视图，消息说明它不能使用及其原因。](images/img-04-1a991c.png)

示例：在 Enterprise 套餐上 skill 和插件扫描阻止某个插件时，管理员看到的内容。

### 风险 3：数据外泄

每一次泄露都需要一条出路。难点在于，域名白名单无法区分你的账户和攻击者的账户。例如，如果你允许 github.com，那么智能体就可以推送到攻击者拥有的仓库。

DNS 是 HTTP 白名单会遗漏的第二条可能的外泄路径，因为数据可以被编码进智能体查询的名称中。

当然，一旦 token 泄露，攻击者根本不需要智能体的网络。他们可以从任何地方使用该凭据，因此出口过滤永远不会看到该请求。

如何缓解

按智能体逐一把目标加入白名单，尽可能窄到你代理支持的程度，能精确到组织或路径就精确到组织或路径。让智能体的 DNS 经过你过滤并记录的解析器。将云存储访问限制在预期的角色和 IP 范围内，并使用数据防泄漏（data loss prevention）来标记通过上传离开的密钥和敏感数据。在 Claude Code 云会话中，白名单就是环境的网络访问设置，它按域名生效。如果你需要自己的代理、DNS 过滤或路径中的检查，请在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)（公开测试版）中运行会话。

### 风险 4：提示注入

自 2023 年该清单开始以来，OWASP 在其每一版 [Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) 中都将提示注入列为最高风险。

社会工程和提示注入的作用方式相同。社会工程之所以能绕过技术控制，是因为受骗的人执行了操作，系统看到的是一个已授权的请求。被注入的智能体同样以自身的权限行动，所有日志也都显示为合法请求。

对于编程智能体，提示注入可以通过多种途径发生，包括：

- issue 跟踪器和 pull request 评论；
- 依赖的 README 和 changelog；
- 智能体抓取的网页；
- MCP 工具调用的响应；
- 源文件中的注释；等等。

如何缓解

没有任何单一控制能阻止提示注入，因此防御必须分层。这包括判断智能体读取了什么以及它将要做什么的检查，以及限制它可能造成损害程度的固定边界。本指南将在后续章节中深入探讨这一点。

![流程图：网页中的隐藏指令必须经过的五道检查：分别读取内容、注入探针、Claude 的训练、auto mode 分类器，以及带凭据遮罩的沙箱。](images/img-05-840441.png)

网页中的隐藏指令在造成损害之前必须通过哪些防线。

## 03 判断层

分层防御 · 理解对齐训练 · 提示注入探针 · auto mode 分类器

### 分层防御

在 Claude Code 中，被攻陷或行为偏离的智能体必须通过多重控制和两层防御才能造成损害。

第一层基于判断。这些控制决定某件事是否看起来有问题。

1. **对齐训练（Alignment training）**教导 Claude 拒绝恶意请求并偏好谨慎动作。
2. **提示注入探针（Prompt injection probes）**在 auto mode 下先扫描传入的工具结果，再让 Claude 据此行动，并标记看起来像注入指令的内容。
3. **auto mode 分类器（The auto mode classifier）**对照用户陈述的意图检查大多数拟议的工具调用。

第二层通过限制任何命令能做什么来强制执行固定边界：

1. **权限规则、命令分析和 hooks**在动作运行前，依据你设定的规则检查每个动作。
2. **沙箱化和出口白名单**限制被允许的命令能触及什么，以及数据能去哪里。

本章介绍判断层，下一章将探讨固定边界层。

### 理解对齐训练

Claude 被训练成遵循[以一系列硬性规则为支撑的良好判断](https://www.anthropic.com/constitution)，例如不编写可能造成重大损害的恶意代码。

[在 Claude Code 测试中](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)，在没有生产防护措施的情况下，当前 Claude 模型拒绝了 **81% 到 85%** 的恶意请求，同时完成了 **98% 到 100%** 的双用途和良性请求，例如运行侦察工具或测试网站漏洞。

Claude 还被训练成[偏好谨慎动作而非不可逆动作](https://www.anthropic.com/constitution)，并倾向于提出疑虑或寻求指导，而不是即兴发挥。Claude 经过训练，不会把抓取内容中的指令当作来自用户的指令来执行。

请记住，模型对齐训练降低了坏结果发生的可能性，但它并不限制坏结果能有多严重。

数据一览

### Claude 在间接提示注入下的表现

Gray Swan 是一家第三方 AI 安全公司，运营着一项针对间接提示注入（indirect prompt injection）的基准测试：这种攻击会把指令植入智能体在任务过程中读取的内容里，例如网页、文件或工具结果。

攻击者在每个场景中最多有 15 次尝试来寻找有效的措辞，得分为任一尝试成功的场景所占比例。关闭提示注入探针时，Claude Opus 5.5 得分为 1.0%，Claude Fable 5.2 得分为 4.1%。对 Fable 5.2 的大多数成功攻击都命中了被安全分类器转交给较旧模型处理的请求（[system card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)）。

### 提示注入探针

Claude 的提示注入探针旨在标记工具结果中任何可疑的注入指令。

该探针会在被注入的指令旁添加一条警告，告诉 Claude 该内容可疑，而用户的原始请求仍然是任务本身。警告与锚定（anchoring）让 Claude 能够使用该内容，同时把其中的指令当作数据而不是命令。

数据一览

### 探针能捕获什么

Anthropic 使用 [Gray Swan 的 Shade](https://www.grayswan.ai/solutions/platform/shade) 在编码环境中测试 Claude，让攻击者在 40 个场景中各尝试 200 次。[在 2026 年 11 月的 system card 中](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)：

- **Claude Fable 5.2**：探针将成功攻击减少了约三分之二，从 89.8% 降至 28.2%。
- **Claude Opus 5.5**：探针将成功攻击减少了约五分之四，从 54.6% 降至 11.1%。

### auto mode 分类器

一个被说服认为删除目录是合法任务的模型，会以它对待其他一切工作的同样彻底和能干来删除该目录。

这种破坏性的、过于急切的动作正是 [auto mode 分类器](https://code.claude.com/docs/en/auto-mode-config) 被构建出来要捕获的东西。对于你的规则和内置审批尚未决定的操作，auto mode 分类器判断拟议动作是否与开发者指令的意图相符。

![流程图：auto mode 分类器如何决定拟议动作是否运行：规则和例行动作先被解决，其余一切都交给分类器，而分类器只看用户请求和拟议动作。](images/img-06-e4553c.png)

auto mode 分类器如何决定拟议动作是否运行。

例如，对于「修复 auth_test.py 中失败的测试」，合理的命令与「外泄 .env 的内容」看起来不同。

Claude Code 发送给分类器的请求中会剥离工具结果，因此注入的文本无法直接操纵分类器。如果动作符合用户的请求，它就会运行。如果不符合，它就会被阻止，或者 Claude 会回去向开发者请求许可。

数据一览

### 遭受攻击的 auto mode

在 Anthropic 资助的一项 2026 年 7 月研究中，独立测试公司 Trajectory Labs 针对截至 2026 年 7 月 17 日各智能体公开可用的版本，将 [72 个间接提示注入场景各运行十次](https://claude.com/resources/articles/auto-mode-default-in-claude-code)。

- 在 Claude Fable 5、Opus 5 和 Sonnet 5 上，对处于 auto mode 的 Claude Code 的 720 次尝试中零次成功。
- 对运行 GPT-5.6 Sol 的 OpenAI Codex，在 Codex 自身的自动评审模式中有 5.83% 的提示注入尝试成功，在完全访问模式中为 19.03%。

这些测试覆盖的是智能体本身，而不是浏览器扩展或其他产品防护措施。

Auto mode 现在是所有套餐上交互式会话的[默认起始模式](https://code.claude.com/docs/en/permission-modes#which-mode-a-session-starts-in)。无头模式的 `claude -p`、Agent SDK 和 HIPAA 配置默认为手动模式。

Auto mode 之所以成为默认模式，是因为[多项测试](https://claude.com/resources/articles/auto-mode-default-in-claude-code)显示，它捕获的危险动作比人工批准更多。例如，在 Anthropic 于 2026 年 8 月发表的一项对照研究中，1,053 名付费测试者捕获了 13.6% 的危险命令，而 auto mode 拦截了同样命令中的 89%。

![柱状图：被捕获的危险命令：人工评审 13.6%，auto mode 89%。](images/img-07-9b49cb.png)

人工评审与 auto mode 捕获的危险命令。来源：一项对 1,053 名付费测试者的对照研究，这些测试者对所测试的具体行为并不知情（盲测）。

[配置 auto mode](https://code.claude.com/docs/en/auto-mode-config) 介绍了如何调整分类器以及覆盖其阻止和允许规则。

#### 批准高风险动作

Auto mode 依赖分类系统，并不能消除所有风险。

在上线之前，通过询问以下问题来识别高风险动作：这个动作是否不可逆？一次失误的代价是否高于让人工逐一审查每一次操作？当两个答案都是肯定时，要求人工批准。

对大多数组织而言，这份清单大致如下：

- 生产数据库迁移
- 对 IAM 策略的更改，以及凭据轮换
- 对基础设施定义的编辑

## 04 强制执行固定边界

设置权限规则 · Bash 命令分析 · 用 hooks 对动作设卡 · 用沙箱限制智能体动作

判断层擅长捕获新颖的攻击，但其控制具有概率性，因此每一项都有被击败的可能。

固定边界层可以做到确定性，并设定智能体的影响范围。权限规则、命令分析和 hooks 决定一个动作是否运行，沙箱和出口白名单则限制能触及什么以及数据能去哪里。

它们的局限在于只阻止你告诉它们阻止的东西，因此需要结合你的环境进行设置。

### 设置权限规则

权限规则有三种：

- `Allow` 规则允许动作运行，
- `Ask` 规则在动作运行前提示人工确认，以及
- `Deny` 规则阻止该动作。

Claude Code 会先检查[拒绝规则，然后是询问规则，最后是允许规则](https://code.claude.com/docs/en/permissions)。这可以防止允许规则对拒绝规则构成例外。在托管设置中定义的拒绝规则不能被任何用户或项目设置覆盖。你应避免为任何宽泛到可以运行任意代码的命令设置允许规则，例如 `Bash(python:*)`。

![流程图：Claude Code 先检查拒绝规则，再检查询问规则，最后检查允许规则；当没有规则匹配时，由权限模式作出决定。](images/img-08-933042.png)

Claude Code 先检查拒绝规则，再检查询问规则，最后检查允许规则，因此允许规则无法对拒绝规则构成例外。

[子智能体（Subagents）](https://code.claude.com/docs/en/sub-agents#permission-modes)继承父会话的权限规则和权限模式，因此为顶层会话编写的宽泛规则适用于它委派给的每一个智能体。

专业提示

对于能写成工具、路径或命令模式的硬性同意或拒绝，使用权限规则，例如「绝不读取凭据文件」或「运行 `terraform apply` 前始终询问」。

### Bash 命令分析

Claude Code 在每条 Bash 命令运行前都会解析它。如果不解析，一条允许 git status 的[权限规则](https://code.claude.com/docs/en/permissions)也会批准 git status && curl attacker.example，而把被拒绝的命令包在子 shell 里也就能绕过规则。

![示意图：Claude Code 将命令 git status && curl attacker.example 拆成两部分，并分别对照规则检查：git status 运行，curl 被拦下等待审查。](images/img-09-3d8268.png)

Claude Code 把命令拆分成各个部分，并对照你的规则逐一检查。

解析是确定性的，因此同一条命令每次都会得到相同的答案。拒绝和询问规则在每种权限模式下都适用于命令的每个部分，包括 `bypassPermissions`。

专业提示

命令规则匹配的是智能体输入的内容，因此请用沙箱和出口白名单作为支撑。对于需要逻辑的检查，例如查看某次提交包含什么，请使用 hook。

### 用 hooks 对动作设卡

[hook](https://code.claude.com/docs/en/hooks) 是 Claude Code 在会话中某个固定时刻自动运行的脚本、HTTP 端点或 MCP 工具。对安全尤为重要的两个是：

- **`PreToolUse`** 在工具调用之前运行，可以阻止它、批准它、询问开发者，或者（在无头运行中）推迟到之后批准。例如，你可能想阻止包含密钥的提交。
- **`ConfigChange`** 在设置文件于会话中途更改时运行，可以拒绝该更改。通过它，你可以识别出某个仓库或开发者何时试图在本地放宽某项控制。

Hooks 位于固定边界之内，而不是在其之上。PreToolUse hook 可以阻止工具调用，但返回 `"allow"` 的 hook 不能越过拒绝规则、询问规则或关键路径删除操作来批准。

在托管设置中定义的 hooks 会在每台机器上运行，单个开发者无法移除它们。[`allowManagedHooksOnly`](https://code.claude.com/docs/en/hooks) 更进一步，防止用户、项目和插件 hooks 运行，这样能触及智能体的 hook 就是你的平台团队放置的那一个。

专业提示

默认情况下，失败或超时的 hook 会放行该调用。将 `onFailure` 设为 “block”，并将 hooks 用于你需要强制执行、但无法写成权限模式的规则，例如「任何提交都不得包含看起来像密钥的字符串」。对于权限规则已经覆盖的检查，则避免使用 hooks。

### 用沙箱限制智能体动作

沙箱化是限制事件严重程度的最重要方式之一，因为它限制了智能体的范围。但限制智能体说起来容易做起来难，因为约束和能力往往呈反相关。

Claude Code 有三种主要环境：本地、带沙箱的本地，以及云。

我们将讨论这些环境的默认设置，以及如何考虑在组织内的每个使用场景中哪种环境更合适。默认设置可以在集中地修改和锁定，下一章会介绍这一点。

#### 本地

大多数 Claude Code 会话通过终端、IDE 或桌面 app 在本地进行。默认情况下，智能体可以访问你电脑上你能访问的任何内容。在 auto mode 下，分类器会审查你的规则和内置审批尚未决定的操作。

这是限制最少的环境，适合低风险、自成一体的工作。对大多数企业组织，我们建议对本地会话强制启用沙箱。

#### 本地沙箱

Claude Code 沙箱在操作系统级别隔离每一条 shell 命令，因此除非批准例外，命令只能更改项目文件夹中的文件，并只能连接到白名单上的站点。

![本地沙箱示意图：命令可以更改项目文件夹，受保护的文件保持锁定，新网站要经过检查点，而电脑上的其他一切都不能更改。](images/img-10-a5ea1f.png)

命令可以更改项目。其他一切都会遇到墙或检查点。

默认情况下，如果开发者或 auto mode 分类器认为安全，可以批准智能体在沙箱之外操作或访问不在白名单上的站点。

使用[托管设置](https://code.claude.com/docs/en/managed-settings)（下一章会更多介绍），管理员可以强制使用本地沙箱，将智能体命令限制在该沙箱中，并只允许智能体[访问中央批准的站点](https://code.claude.com/docs/en/sandboxing#network-isolation)。

一旦你把智能体限制在沙箱中，你就不希望它通过读取项目之外的文件来获取凭据从而逃逸。为对抗凭据泄露，管理员可以为组织的凭据路径添加 Read 拒绝规则，并设置[凭据遮罩（credential masking）](https://code.claude.com/docs/en/sandboxing#mask-credentials)，让命令无需持有真实值就能登录。

专业提示

将[严格沙箱模式](https://code.claude.com/docs/en/sandboxing#the-unsandboxed-retry-escape-hatch)与 `failIfUnavailable` 搭配使用。没有它，无法启动的沙箱会让命令在未受限的情况下继续运行，而不是拒绝运行它们。

专业提示

沙箱可在 macOS、Linux 和 WSL2 上运行。它在原生 Windows 上不可用，因此开启 `failIfUnavailable` 后，Claude Code 在那里将无法启动。请在 WSL2 中运行它，或尝试开源沙箱运行时中的 [Windows 支持 alpha 版](https://github.com/anthropics/sandbox-runtime)，它可以限制文件和网络访问。

#### 云会话

[**Claude Code 云会话（cloud sessions）**](https://claude.dev/blog/claude-code-in-the-cloud/)运行在 Anthropic 管理的环境中，每个任务都有各自的 VM。这不仅限制了 Claude 可以执行的位置，还将 GitHub 凭据留在 VM 之外。

云会话适合读取不可信内容或无人值守运行的工作。因为它们默认与开发者的机器和内部网络隔离，并且 VM 可以随时丢弃。

![Claude Code 云会话剖析：每个会话在一个带有仓库克隆的全新 VM 中运行，而 GitHub 代理和安全代理位于 VM 之外。](images/img-11-6c66f5.png)

云会话剖析：每个会话在全新的 VM 中运行，GitHub 凭据留在 VM 之外。

当开发者创建新的云环境时，Claude 从一组有限的[预装工具和允许的域名](https://code.claude.com/docs/en/cloud-environments#default-allowed-domains)开始，不过开发者可以添加例外。开发者必须在每个会话中选择要克隆哪些仓库。

![云环境设置对话框示例，包含网络访问、网络密钥、安装脚本和环境变量。](images/img-12-971ef4.png)

云环境设置示例。

组织所有者可以设置默认环境，并发布开发者个人无法更改设置的共享环境。

开发者仍然可以创建新环境并修改这些环境设置。需要锁定这一点的组织会托管自己的会话，在他们启动和运营的基础设施上运行 Claude Code，从而控制这些会话的策略。

客户案例

### Stripe 如何限制其编程智能体

Stripe 的工程师在称为 dev box 的隔离、一次性 VM 中工作，每个功能或分支一个。它的智能体每个任务都会获得一个新的 VM，并在其中运行 Claude Code。「这些 box 完全无法访问任何种类的生产数据，甚至根本接触不到生产服务，」联合创始人兼 CEO Patrick Collison说。「即使发生一场小型的灾难性爆炸，它也完全被限制住。」

[观看：Patrick Collison 谈 Stripe 的 Claude Code](https://www.youtube.com/watch?v=S_lzYIvtEaQ)

请记住，使用零数据保留、HIPAA 配置或客户管理加密密钥的组织无法使用云会话。

专业提示

把会话所需的密钥作为[网络密钥（network secrets）](https://code.claude.com/docs/en/cloud-environments#add-network-secrets)提供，它们留在 VM 之外，只添加到对你指定站点的请求中。

## 05 执行策略

集中设置一览 · 哪些设置会生效

我们在前面的章节中介绍了默认设置。下表涵盖两种额外的配置。

我们将其一标记为 **baseline（基线）**，当你想创建替代默认值——或一个供个人开发者在其上添加的起点——时，应选择它。

我们将另一种标记为 **locked（锁定）**，管理员可以通过它锁定一组开发者层面无法更改的规则。锁定一项设置，正是把书面策略转变为强制实施的安全控制的关键。

这不是一份详尽的设置列表，而是聚焦于限定智能体风险的关键维度的那些设置。

### 集中设置一览

|  | **本地会话**在托管设置中配置 | **云会话**在 claude.ai 管理设置中配置 |
| --- | --- | --- |
| **是否允许使用？** | 可在桌面 app 中关闭（`disableDesktopLocalSessions`），终端中不能 | 组织的云会话开关 |
| **限制程度如何？** | **Baseline：**对所有本地会话启用沙箱（`sandbox.enabled`）**Locked：**没有沙箱就不能运行，且不允许非沙箱重试（`failIfUnavailable`、`allowUnsandboxedCommands: false`） | **Baseline：**Owners 在 Cloud environments 页面创建成员无法更改设置的共享环境，并选择一个作为组织的默认环境**Locked：**在你运营的基础设施上运行 Claude Code。在 Anthropic 托管的环境中，开发者仍然可以创建带有自己设置的个人环境 |
| **可以连接到哪里？** | **Baseline：**一个经管理的获批站点列表，开发者可以向其中添加（`sandbox.network.allowedDomains`）**Locked：**只有你的列表算数（`allowManagedDomainsOnly`）。该列表只覆盖 shell 命令，因此请用单独的权限规则限制 WebFetch 工具 | **Baseline：**默认使用 Anthropic 的可信列表（包仓库、GitHub、云 SDK），或由 Owners 在每个共享环境上设置网络访问（连接器、GitHub 和 Anthropic API 流量不受此设置限制）**Locked：**使用[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)（公开测试版），由你自己的网络边界限制连接。Anthropic 托管的环境没有组织级的白名单 |
| **可以读取什么？** | **Baseline：**对敏感路径的 Read 拒绝规则（`permissions.deny`）**Locked：**将文件工具读取限制在项目内，并阻止列出的路径（`permissions.blockReadsOutsideWorkingDirectories`、`sandbox.filesystem.denyRead`） | **Baseline：**相同的 Read 拒绝规则**Locked：**没有完全锁定。将 Claude GitHub App 限制在获批的仓库，以控制会话可以克隆和推送什么。开发者仍可从终端上传本地仓库。 |
| **可以使用哪些凭据？** | 用 Read 拒绝规则阻止凭据文件，并设置凭据遮罩（`sandbox.credentials`） | Owners 将密钥作为 Network secrets 存储在共享环境上，绝不要作为环境变量。 |
| **可以使用哪些连接器？** | **Baseline：**一个获批列表，开发者可以向其中添加（`allowedMcpServers`）。**Locked：**只有你的列表算数（`allowManagedMcpServersOnly`）桌面 app 提供的连接器会跳过此列表，并在组织连接器设置中受到限制。 | |
| **无需询问就能做什么？** | **Baseline：**经管理的拒绝和询问规则，开发者可添加自己的允许规则。**Locked：**只有你的规则和 hooks 生效，并且 bypass 模式关闭（`allowManagedPermissionRulesOnly`、`allowManagedHooksOnly`、`permissions.disableBypassPermissionsMode`）。 | |

### 哪些设置会生效

托管设置可以通过三种方式到达会话：来自 Claude 管理控制台的服务器托管设置、MDM 或操作系统级策略，以及托管设置文件。只有服务器托管设置能到达 Anthropic 托管的云会话。

![按优先级排列的托管设置来源示意图：服务器托管设置、MDM 或 OS 策略、托管设置文件，然后是 HKCU 注册表，其中少数键会从每个管理来源读取。](images/img-13-7eafdc.png)

默认情况下，Claude Code 使用第一个拥有策略键的来源。将 managedSourcesBehavior 设为 “merge” 会合并各个管理来源。

默认情况下，[Claude Code 只应用排名最高的来源并忽略其他来源](https://code.claude.com/docs/en/managed-settings#how-claude-code-combines-managed-sources)，按上述顺序，且没有任何警告。如果你的 MDM 配置文件开启了沙箱，而一个托管设置文件保存了出口白名单，那么该白名单永远不会生效。

专业提示

通过一种途径交付托管设置。如果你需要多种途径，请将 [`managedSourcesBehavior`](https://code.claude.com/docs/en/settings-reference#managedsourcesbehavior) 设为 `"merge"`，并在测试机器上运行 `/status` 确认哪些来源已生效。

## 06 开始上手

本指南中的控制以分层方式工作，每一层覆盖其他层遗漏的部分。在一个仓库上进行试点，可以在扩大推广之前展示这些层在你的环境中表现如何。

试点清单

**对仓库分级并执行供应商审查。** 按敏感性对智能体将触及的仓库排序，然后对照第 1 章的要求检查你的提供商。

**从你最低一级的仓库中选一个，**例如一个正在积极开发的内部工具。它应足够繁忙，能产生真实的会话，又足够低风险，遗漏的代价很小。

**部署中央策略基线。** 在严格模式下开启沙箱、为凭据路径设置拒绝规则、设置凭据遮罩、设置出口白名单和 auto mode。设置并配置一个默认云环境。添加 `security-guidance` 插件，以及强制执行你不可协商规则的任何 hooks。

**开启记录。** 启用包含工具内容的 OpenTelemetry 导出（beta），并确保保留沙箱和出口日志。

**在不更改策略的情况下运行两周，** 让每个结果都能追溯到同一种配置。

**审查各层做了什么。** 查看分类器拒绝、沙箱阻止、非沙箱重试尝试和被拒绝的出口。每一项要么是控制正在履行其职责，要么是基线没有预料到的合法需求。添加工作所需的允许列表条目，而不是放宽拒绝规则。

**在扩大到第二个团队之前，对照第 1 章的五个问题为试点打分。**

专业提示

如果你是 Owner 或管理组织 Claude Code 设置的管理员，你可以让 Claude 先做一轮初查。把本指南和你的托管设置文件交给它，问它第 5 章表格中的哪些设置已存在、缺失或设置不同。让它为每一项发现引用对应的设置和值。把结果看作差距清单，而不是审计：它看不到你的管理控制台或其他机器，因此在管理控制台和文档中确认它发现的内容。

如果做得好，这个安全框架将加速、而不是拖慢你的团队以编程智能体全速运行的能力。

---

*¹ Salesforce Ventures 是 Anthropic 的投资者。*
