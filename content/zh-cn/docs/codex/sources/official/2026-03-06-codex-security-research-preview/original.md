来源：https://openai.com/index/codex-security-now-in-research-preview/
取文：2026-12-04，直接下载

Codex Security: now in research preview

Today we’re introducing Codex Security, our application security agent. It builds deep context about your project to identify complex vulnerabilities that other agentic tools miss, surfacing higher-confidence findings with fixes that meaningfully improve the security of your system while sparing you from the noise of insignificant bugs.

Context is essential when evaluating real security risks, but most AI security tools simply flag low-impact findings and false positives, forcing security teams to spend significant time on triage. At the same time, agents are accelerating software development, making security review an increasingly critical bottleneck. Codex Security addresses both challenges. By combining agentic reasoning from our frontier models with automated validation, it delivers high-confidence findings and actionable fixes so teams can focus on the vulnerabilities that matter and ship secure code faster.

Formerly known as [Aardvark⁠](https://openai.com/index/introducing-aardvark/), Codex Security began last year as a private beta with a small group of customers. In early internal deployments, it surfaced a real SSRF, a critical cross-tenant authentication vulnerability, and many other issues which our security team patched within hours. Early deployments with external testers helped us improve how users provide relevant product context and move from onboarding to securing their code. We also significantly improved the quality of our findings over the course of the beta: scans on the same repositories over time show increasing precision, in one case cutting noise by 84% since initial rollout.  We’ve reduced the rate of findings with over-reported severity by more than 90%, and false positive rates on detections have fallen by more than 50% across all repositories. These improvements help Codex Security better align reported severity with real-world risk and reduce unnecessary triage burden for security teams, and we expect the signal-to-noise ratio to continue to improve.

Starting today, Codex Security is rolling out in research preview to ChatGPT Pro, Enterprise, Business, and Edu customers via Codex web with free usage for the next month.

[视频：Codex Security demo video](https://vimeo.com/1170858651)

## How Codex Security works

Codex Security leverages OpenAI’s frontier models and the Codex agent. It can reduce noise and accelerate remediation by grounding vulnerability discovery, validation, and patching in system-specific context.

1. **Build system context and create an editable threat model:** After configuring a scan, it analyzes your repository to understand the security-relevant structure of the system and generates a project-specific threat model that can capture what the system does, what it trusts, and where it is most exposed. Threat models can be edited to keep the agent aligned with your team.
2. **Prioritize and validate issues:** Using the threat model as context, it searches for vulnerabilities and categorizes findings based on expected real-world impact in your system. Where possible, it pressure-tests findings in sandboxed validation environments to distinguish signal from noise. Users can see this analysis in the validated findings. When Codex Security is configured with an environment tailored to your project, it can validate potential issues directly in the context of the running system. That deeper validation can reduce false positives even further and enable the creation of working proof-of-concepts, giving security teams stronger evidence and a clearer path to remediation.
3. **Patch issues with full system context:** Finally, Codex Security proposes fixes to the discovered issues that align with system intent and surrounding behavior. This enables patches that can improve security while minimizing regressions, making them safer to review and land. Users can filter the findings so they stay focused on what matters most to their team and has the highest security impact.

Codex Security can also learn from your feedback over time to improve the quality of its findings. When you adjust the criticality of a finding, it can use that feedback to refine the threat model and improve precision on subsequent runs as it learns what matters in your architecture and risk posture.

It’s designed to operate at scale and surface the highest-confidence findings with easy-to-accept patches. Over the last 30 days, Codex Security scanned more than 1.2 million commits across external repositories in our beta cohort, identifying 792 critical findings and 10,561 high-severity findings. Critical issues appeared in under 0.1% of scanned commits, showing that the system can identify security impacting issues in large volumes of code while minimizing noise to reviewers.

## Supporting the open source community

Open source software forms the foundation of modern systems, including our own. We’ve been using Codex Security to scan the open-source repositories we rely on most, sharing high impact security findings we identify with maintainers to help strengthen that foundation.

In our conversations with maintainers, a consistent theme emerged: the challenge isn’t a lack of vulnerability reports, but too many low-quality ones. Maintainers told us they need fewer false positives and a more sustainable way to surface real security issues without creating additional triage burden. These conversations helped shape how we’re supporting the open source community with Codex Security. Rather than generating large volumes of speculative findings, we are building a system that prioritizes high-confidence issues that maintainers can act on quickly.

As part of this work, we reported critical vulnerabilities to a number of widely used open-source projects including [OpenSSH](https://github.com/openssh/openssh-portable/commit/c991273c18afc490313a9f282383eaf59d9c13b9), [GnuTLS](https://lists.gnupg.org/pipermail/gnutls-help/2025-July/004883.html), [GOGS](https://github.com/gogs/gogs/security/advisories/GHSA-p6x6-9mx6-26wj), [Thorium](https://www.cve.org/CVERecord?id=CVE-2025-35430) libssh, PHP, and Chromium, and more. Fourteen CVEs have been assigned with dual reporting on two — we’ve shared some examples in the Appendix.

We recently started onboarding an initial cohort of open-source maintainers into Codex for OSS, our program to support the ecosystem with free ChatGPT Pro and Plus accounts, code review, and Codex Security. Projects like vLLM have already used Codex Security to find and patch issues as part of their normal workflow.

We plan to expand the program in the coming weeks so more maintainers have a direct path to better security, stronger review workflows, and support for the open-source work the ecosystem depends on. If you’re an open-source maintainer and interested, [please get in touch⁠](https://openai.com/form/codex-for-oss).

## Get started

We’ll be rolling out Codex Security access to ChatGPT Enterprise, Business, and Edu customers over the coming days. Check out [our docs](https://developers.openai.com/codex/security) to learn more about setting up Codex Security for your team.

## Appendix

Examples of high impact OSS vulnerabilities discovered by Codex Security:

- GnuTLS certtool Heap-Buffer Overflow (Off-by-One) — [CVE-2025-32990](https://www.cve.org/CVERecord?id=CVE-2025-32990)
- GnuTLS Heap Buffer Overread in SCT Extension Parsing — [CVE-2025-32989](https://www.cve.org/CVERecord?id=CVE-2025-32989)
- GnuTLS Double-Free in otherName SAN Export — [CVE-2025-32988](https://www.cve.org/CVERecord?id=CVE-2025-32989)
- 2FA Bypass GOGS — [CVE-2025-64175](https://github.com/advisories/GHSA-p6x6-9mx6-26wj)
- Unauth bypass GOGS — [CVE-2026-25242](https://github.com/advisories/GHSA-fc3h-92p8-h36f)
- Path traversal (arbitrary write) — download\_ephemeral, download\_children (agent) — [CVE-2025-35430](https://www.cve.org/CVERecord?id=CVE-2025-35430)
- LDAP injection (filters & DN) — LdapUserMap::new / get\_unix\_info / basic\_auth\_ldap — [CVE-2025-35431](https://www.cve.org/CVERecord?id=CVE-2025-35430)
- Unauthenticated DoS & mail abuse — resend\_email\_verification — [CVE-2025-35432](https://www.cve.org/CVERecord?id=CVE-2025-35432) , [CVE-2025-35436](https://nvd.nist.gov/vuln/detail/CVE-2025-35436)
- Session not rotated on password change — User::update\_user — [CVE-2025-35433](https://www.cve.org/CVERecord?id=CVE-2025-35433)
- Disabled TLS verification — Elasticsearch client — [CVE-2025-35434](https://www.cve.org/CVERecord?id=CVE-2025-35433)
- DoS: division by zero — /api/streams/depth/.../{split} — [CVE-2025-35435](https://www.cve.org/CVERecord?id=CVE-2025-35435)
- gpg-agent stack buffer overflow via PKDECRYPT --kem=CMS (ECC KEM) — [CVE-2026-24881](https://www.cve.org/CVERecord?id=CVE-2026-24881)
- Stack-based buffer overflow in TPM2 PKDECRYPT for RSA and ECC due to missing ciphertext length validation — [CVE-2026-24882](https://www.cve.org/CVERecord?id=CVE-2026-24881)
- CMS/PKCS7 AES-GCM ASN.1 params stack buffer overflow — [CVE-2025-15467](https://www.cve.org/CVERecord?id=CVE-2026-24881)
- PKCS#12 PBMAC1 PBKDF2 keyLength overflow + MAC bypass — [CVE-2025-11187](https://www.cve.org/CVERecord?id=CVE-2025-11187)

## Author

OpenAI
