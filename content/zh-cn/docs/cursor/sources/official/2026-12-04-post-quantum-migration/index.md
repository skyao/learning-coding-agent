---
title: "用 Grok Build 加速后量子密码迁移"
linkTitle: "后量子密码迁移"
date: 2026-12-04
originalTitle: "Migrate to Post-Quantum Cryptography with Grok Build"
sourceUrl: "https://grok.com/news/post-quantum-migration-with-grok-build"
reprintUrl: "https://web.archive.org/web/20261209214819/https://grok.com/news/post-quantum-migration-with-grok-build"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 功能更新, 开放与价格]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:48:19 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:48:19 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。

**内容摘要**：在 12 月 2 日 NSA 敦促组织立即加速向后量子密码（PQC）迁移的背景下，Grok Build 推出 Post-Quantum Upgrade Project 模板，由协调智能体对照建议的六项行动审计代码库、生成迁移计划并开出升级 PR。该模板会标记弱算法（包括 P-384 和 P-521 之外的椭圆曲线、EdDSA、废弃的 Diffie-Hellman 组以及低于 3072 位的 RSA 密钥），并要求迁移到 TLS 1.3、后量子或混合密钥交换、后量子 CA 与根信任、重签证书与软件包、更新依赖及处置无法升级的系统。Security Review 智能体现在会标记削弱后量子保护的 PR，Vulnerability Remediation 则扫描整个仓库并为现有缺口提出补丁。截至 2026 年 12 月 2 日有效的付费 Teams 和 Enterprise 组织在 2027 年 1 月 31 日前从该模板启动项目，每个组织可获得一次性 $1,000 Grok 额度，额度仅用于该项目内的 Grok 模型用量、发放后 30 天内有效。前向部署工程师可帮助连接云环境、执行初始审计和搭建项目工作流。

**保留理由**：提供 PQC 迁移的六步审计流程、Grok Build 安全智能体更新、额度优惠与适用条款细节。

---

12 月 2 日，[NSA 敦促各组织](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)立即加速向后量子密码（post-quantum cryptography，PQC）迁移。

大多数工程团队都把 PQC 迁移视为一项耗时数年的工作。以下是 Grok Build 如何帮助团队更快完成迁移：

1. **后量子升级项目（Post-Quantum Upgrade Project）：** 一个[新的 Grok Build 项目模板](https://cursor.com/projects/templates/pqc)协调智能体审计你的代码库、制定按优先级排序的迁移计划，并开出升级 PR 供你的团队协作和评审。现有的付费 Teams 和 Enterprise 组织如果从新的 Grok Build 项目模板启动项目，每个组织将**获得一次性 $1,000 的额度赠额**，用于抵扣 Post-Quantum Upgrade Project 内的 Grok 模型用量。
2. **更新的安全智能体：** 安全评审（Security Review）现在能拦截削弱后量子保护的 PR，漏洞修复（Vulnerability Remediation）则会扫描整个仓库，并为现有缺口提出补丁。
3. **前向部署工程（Forward-Deployed Engineering，FDE）快速通道：** 我们的前向部署工程师可以协助团队连接云环境、执行初始审计，并在 Grok Build 中启动迁移。

## [后量子升级项目（Post-Quantum Upgrade Project）](#post-quantum-upgrade-project)

打开[后量子升级项目模板](https://cursor.com/projects/templates/pqc)并选择你的云环境。协调智能体（coordinator agent）将与你的团队配合，逐项落实该建议中的六项行动：

1. **清点密码学的使用位置**，覆盖 TLS、IPsec、SSH、证书、代码签名和身份凭据，以及各自依赖的算法。建议中指出的弱算法（包括 P-384 或 P-521 之外的椭圆曲线、EdDSA、已废弃的 Diffie-Hellman 组，以及低于 3072 位的 RSA 密钥）会被自动标记。
2. **将 TLS 迁移到 1.3**，在可用时采用后量子或混合密钥交换，并移除较弱的回退方案。
3. **建立后量子证书颁发机构和信任根**，或确定提供这些设施的供应商。
4. **重新签发证书，并重新签名**软件、固件和更新包，使用经批准的算法。
5. **更新依赖项和产品**以启用 PQC，然后移除非 PQC 默认设置。正如该建议所说：「不要保留非 PQC 的默认设置。」Wait handle quoted statement as controversial? Not really. Just translate with 「」.
6. **对暂时无法升级的部分进行分类处置**，为每个受阻系统记录缓解计划。

该项目会产出一份可执行的迁移计划，其中智能体可以直接实施的改动会以拉取请求的形式呈现，供你的团队评审。

### [Teams 与 Enterprise 的额度](#credits-for-teams-and-enterprises)

符合条件的付费 Teams 和 Enterprise 套餐在从[后量子升级项目模板](https://cursor.com/projects/templates/pqc)启动项目时，每个组织可获得一次性的 $1,000 Grok 额度赠额，用于覆盖初始审计和第一轮修复。额度将在 PQC 项目启动后立即应用到你的账户，并适用于该项目内 30 天内的 Grok 模型用量。$1,000 用完后，额外的 token 用量将按量收费。

## [安全智能体的更新](#updates-to-security-agents)

如果后续某个拉取请求悄悄重新引入降级，迁移一次并不够。Grok Build 的安全评审（Security Review）智能体现在会标记削弱后量子保护的 PR，包括 TLS、SSH 或 IPsec 降级、移除混合密钥交换，以及在可用后量子选项的敏感路径上新增仅依赖经典算法的加密。

安全评审评估的是 PR 差异，而我们已把同样的检查带入漏洞修复（Vulnerability Remediation）智能体，用于全仓库扫描。漏洞修复会找出代码库中现存的弱密码学用法，并提出针对性补丁，让遗留路径不被遗漏。

## [前向部署工程支持](#forward-deployed-engineering-support)

对于环境复杂或受监管的组织，我们的前向部署工程师可以帮助你连接云环境、执行初始的跨仓库审计，并在 Grok Build 中搭建后量子升级项目工作流。

请联系你的客户团队；如果你是 Grok Build 的新用户或没有专属代表，可以[联系我们的销售团队](https://grok.com/contact-sales)开始。

## [今天就开始迁移](#start-your-migration-today)

行业范围的密码学迁移（例如从 SHA-1 到 SHA-256，以及从 TLS 1.0 到 1.3）历来需要数年时间。审计每一项服务、升级每一个依赖项、防止回归进入生产环境，都需要多年的手动工程工作。

后量子密码的时间表更紧，而且今天记录下的加密流量将来可能会被解密。这次的不同之处在于，你的团队不必手工梳理和修补每一个仓库。

打开[后量子升级项目模板](https://cursor.com/projects/templates/pqc)，今天就审计你的代码库并生成迁移计划。

**适用条款**

**优惠条款：** 本优惠适用于截至 2026 年 12 月 2 日有效的付费 Teams 和 Enterprise 组织，且须在 2027 年 1 月 31 日前从[后量子升级项目模板](https://cursor.com/projects/templates/pqc)启动项目。每个客户组织可获得一次 $1,000 额度。额度仅适用于后量子升级项目内的 Grok 模型用量，发放后 30 天到期，无现金价值，且不可转让。额度用完后，客户将为额外的 token 用量付费。本优惠受约束该账户的条款约束。我们可能随时修改或终止本优惠。
