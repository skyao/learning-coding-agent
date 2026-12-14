---
title: "Codex Security 进入研究预览"
linkTitle: "Codex Security 预览"
date: 2026-03-06
originalTitle: "Codex Security: now in research preview"
sourceUrl: "https://openai.com/index/codex-security-now-in-research-preview/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [发布, 安全, 开放与价格]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：OpenAI 推出应用安全 agent Codex Security，前身是 Aardvark，此前有一年的私测。它先生成可编辑的项目威胁模型，再在沙箱验证环境中对发现的问题进行验证并排序，最后给出结合系统上下文的修复补丁。早期数据显示，同一批仓库的噪声最多降低 84%，严重度被高估的发现减少 90% 以上，误报率在所有仓库上下降 50% 以上。过去 30 天内，它在 beta 外部仓库中扫描了超过 120 万次提交，发现 792 个 critical 和 10,561 个 high 级别问题，critical 出现于不到 0.1% 的提交。该功能面向 ChatGPT Pro、Enterprise、Business 和 Edu 客户通过 Codex web 提供，首月免费；文中还介绍了面向开源的 Codex for OSS 计划，向 OpenSSH、GnuTLS、GOGS 等项目报告漏洞，已分配 14 个 CVE。

**保留理由**：Codex Security 的官方发布说明，给出工作流程、规模数据和开源贡献的一手信息，是 Codex 向安全方向延伸的时间线证据。

---

Codex Security: now in research preview

今天，我们推出 Codex Security，这是我们的应用安全智能体（application security agent）。它会围绕你的项目构建深入的上下文，找出其他 agent 类工具漏掉的复杂漏洞，给出置信度更高的发现项和修复方案，在切实提升系统安全性的同时，让你免于为无关紧要的缺陷噪声所困。

在评估真实的安全风险时，上下文不可或缺，但大多数 AI 安全工具只是标出影响轻微的问题和误报，迫使安全团队把大量时间花在分诊（triage）上。与此同时，agent 正在加速软件开发，使安全评审日益成为关键瓶颈。Codex Security 同时应对这两个挑战。它把我们前沿模型的 agent 式推理与自动化验证结合起来，给出高置信度的发现项和可执行的修复方案，让团队能专注于真正重要的漏洞，更快交付安全的代码。

Codex Security 的前身是 [Aardvark⁠](https://openai.com/index/introducing-aardvark/)，去年它作为私测项目启动，客户是小范围的少数几家。在早期的内部部署中，它发现了真实的 SSRF、一个严重的跨租户身份认证漏洞，以及许多其他问题，这些问题都由我们的安全团队在数小时内修补。与外部测试者的早期部署帮助我们改进了用户提供相关产品上下文的方式，也改进了从接入到开始保护代码的流程。整个 beta 期间，我们还大幅提升了发现项的质量：对同一批仓库的多次扫描显示精度持续提高，其中一个案例中噪声自初始上线以来降低了 84%。我们把严重度被高估的发现项比例降低了 90% 以上，所有仓库的检测误报率下降了 50% 以上。这些改进帮助 Codex Security 让报告的严重度更贴近现实世界的风险，减轻安全团队不必要的分诊负担，我们预计信噪比还会继续提升。

从今天起，Codex Security 以研究预览形式向 ChatGPT Pro、Enterprise、Business 和 Edu 客户开放，通过 Codex web 提供，接下来一个月免费使用。

[视频：Codex Security 演示视频](https://vimeo.com/1170858651)

## Codex Security 的工作方式

Codex Security 依托 OpenAI 的前沿模型和 Codex agent。它把漏洞的发现、验证和修补都建立在系统特定的上下文之上，从而降低噪声、加快修复。

1. **构建系统上下文并创建可编辑的威胁模型：** 配置一次扫描后，它会分析你的仓库，理解系统中与安全相关的结构，并生成项目专属的威胁模型，用来刻画系统做什么、信任什么、在哪里暴露最多。威胁模型可以编辑，以让 agent 与你的团队保持一致。
2. **对问题排序并验证：** 以威胁模型为上下文，它搜索漏洞，并按照在你的系统中预期的现实影响对发现项分类。在可能的情况下，它会在沙箱验证环境中对发现项做压力测试，以区分信号与噪声。用户可以在已验证的发现项中看到这一分析。当 Codex Security 配置了贴合你项目的环境时，它可以直接在运行中的系统上下文里验证潜在问题。这种更深入的验证能进一步减少误报，并能生成可用的概念验证，为安全团队提供更有力的证据和更清晰的修复路径。
3. **结合完整系统上下文修补问题：** 最后，Codex Security 会针对已发现的问题提出修复方案，这些方案与系统意图和周边行为保持一致。这样得到的补丁能在提升安全性的同时尽量减少回归，让评审和合入更安全。用户可以筛选发现项，从而专注于对团队最重要、安全影响最大的问题。

Codex Security 还可以随着时间从你的反馈中学习，提升发现项的质量。当你调整某个发现项的严重程度时，它能利用这一反馈来完善威胁模型，并在后续运行中提高精度，因为它逐渐了解你的架构和风险态势中什么才是重要的。

它的设计目标是规模化运行，给出置信度最高的发现项和易于接受的补丁。在过去 30 天里，Codex Security 扫描了 beta 队列中外部仓库的超过 120 万次提交，识别出 792 个 critical 级别的发现项和 10,561 个 high 严重度级别的发现项。critical 级别问题出现在不到 0.1% 的已扫描提交中，这表明该系统能够在大量代码中识别出影响安全的问题，同时尽量减少给评审者带来的噪声。

## 支持开源社区

开源软件构成了现代系统的基石，也包括我们自己的系统。我们一直在用 Codex Security 扫描我们最依赖的开源仓库，并把发现的高影响安全问题分享给维护者，帮助夯实这一基石。

在与维护者的交流中，一个反复出现的主题是：问题不在于缺少漏洞报告，而在于低质量的报告太多。维护者告诉我们，他们需要更少的误报，以及一种更可持续的方式来暴露真实的安全问题，同时不增加额外的分诊负担。这些交流影响了我们用 Codex Security 支持开源社区的方式。我们不是去生成大量推测性的发现项，而是在构建一个优先关注高置信度问题的系统，让维护者能迅速采取行动。

作为这项工作的一部分，我们向若干被广泛使用的开源项目报告了 critical 级别的漏洞，包括 [OpenSSH](https://github.com/openssh/openssh-portable/commit/c991273c18afc490313a9f282383eaf59d9c13b9)、[GnuTLS](https://lists.gnupg.org/pipermail/gnutls-help/2025-July/004883.html)、[GOGS](https://github.com/gogs/gogs/security/advisories/GHSA-p6x6-9mx6-26wj)、[Thorium](https://www.cve.org/CVERecord?id=CVE-2025-35430) libssh、PHP 和 Chromium 等。已有 14 个 CVE 被分配，其中两个是双重报告——附录中给出了一些例子。

我们最近开始让第一批开源维护者接入 Codex for OSS，这是我们的一个计划，通过免费的 ChatGPT Pro 和 Plus 账号、代码评审和 Codex Security 来支持生态。像 vLLM 这样的项目已经在日常流程中使用 Codex Security 来发现和修补问题。

我们计划在未来几周扩大该计划，让更多维护者有一条直接途径获得更好的安全性、更强的评审流程，以及对这个生态所依赖的开源工作的支持。如果你是开源维护者并且感兴趣，[请联系我们⁠](https://openai.com/form/codex-for-oss)。

## 开始使用

在接下来的几天里，我们会逐步向 ChatGPT Enterprise、Business 和 Edu 客户开放 Codex Security 的使用权限。查看[我们的文档](https://developers.openai.com/codex/security)，了解如何为你的团队配置 Codex Security。

## 附录

Codex Security 发现的高影响开源漏洞示例：

- GnuTLS certtool 堆缓冲区溢出（差一错误，Off-by-One）— [CVE-2025-32990](https://www.cve.org/CVERecord?id=CVE-2025-32990)
- GnuTLS 解析 SCT 扩展时堆缓冲区越界读取 — [CVE-2025-32989](https://www.cve.org/CVERecord?id=CVE-2025-32989)
- GnuTLS 导出 otherName SAN 时的双重释放 — [CVE-2025-32988](https://www.cve.org/CVERecord?id=CVE-2025-32989)
- GOGS 的 2FA 绕过 — [CVE-2025-64175](https://github.com/advisories/GHSA-p6x6-9mx6-26wj)
- GOGS 的未认证绕过 — [CVE-2026-25242](https://github.com/advisories/GHSA-fc3h-92p8-h36f)
- 路径遍历（任意写入）— download\_ephemeral、download\_children（agent）— [CVE-2025-35430](https://www.cve.org/CVERecord?id=CVE-2025-35430)
- LDAP 注入（过滤器与 DN）— LdapUserMap::new / get\_unix\_info / basic\_auth\_ldap — [CVE-2025-35431](https://www.cve.org/CVERecord?id=CVE-2025-35430)
- 未认证的 DoS 与邮件滥用 — resend\_email\_verification — [CVE-2025-35432](https://www.cve.org/CVERecord?id=CVE-2025-35432) , [CVE-2025-35436](https://nvd.nist.gov/vuln/detail/CVE-2025-35436)
- 修改密码后会话未轮换 — User::update\_user — [CVE-2025-35433](https://www.cve.org/CVERecord?id=CVE-2025-35433)
- 禁用 TLS 验证 — Elasticsearch 客户端 — [CVE-2025-35434](https://www.cve.org/CVERecord?id=CVE-2025-35433)
- DoS：除以零 — /api/streams/depth/.../{split} — [CVE-2025-35435](https://www.cve.org/CVERecord?id=CVE-2025-35435)
- gpg-agent 通过 PKDECRYPT --kem=CMS（ECC KEM）导致的栈缓冲区溢出 — [CVE-2026-24881](https://www.cve.org/CVERecord?id=CVE-2026-24881)
- TPM2 PKDECRYPT 中因缺少密文长度校验导致的 RSA 与 ECC 栈缓冲区溢出 — [CVE-2026-24882](https://www.cve.org/CVERecord?id=CVE-2026-24881)
- CMS/PKCS7 AES-GCM ASN.1 参数栈缓冲区溢出 — [CVE-2025-15467](https://www.cve.org/CVERecord?id=CVE-2026-24881)
- PKCS#12 PBMAC1 PBKDF2 keyLength 溢出 + MAC 绕过 — [CVE-2025-11187](https://www.cve.org/CVERecord?id=CVE-2025-11187)

## 作者

OpenAI
