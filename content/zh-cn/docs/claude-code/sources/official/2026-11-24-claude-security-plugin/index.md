---
title: "Claude Security 插件支持结果分诊"
linkTitle: "安全插件支持结果分诊"
date: 2026-11-24
originalTitle: "Claude Security plugin triages findings"
sourceUrl: "https://claude.com/changelog/claude-security-plugin-triages-findings"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 协作流程, 扩展机制]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾“Earlier updates”列表。原文存为 original.md。

**内容摘要**：Claude Code 的 Claude Security 插件现在可以对已有的扫描结果列表进行分诊：它从现有扫描器读取 SARIF 文件，检查每项结果，并按修复顺序返回其判定有效的项；用户应检查被拒绝的项，并只使用来自可信来源的列表。该插件现在还分析仓库的攻击面，并在 GitHub Actions 中评审 pull request；PR 评审通过插件自带的 GitHub Action 运行，需要 GitHub.com 上由 GitHub 托管的 Linux runner 以及 Claude API 或第三方提供商，不能用 Claude 订阅登录。文中提示仅应在信任所有可推送者的仓库使用 PR 评审，因为 PR 中的文本或代码可影响扫描、让扫描运行该代码并使用 job 凭据，公共仓库的结果可能泄露真实漏洞。GitHub Action 默认在 fork 的 PR 上失败，示例工作流中 Dependabot 的 PR 无扫描通过，仓库分支的草稿 PR 在标记为 ready for review 前也通过；建议的补丁或修复需用户自行审查和应用。插件运行于付费套餐、Claude API、Amazon Bedrock、Google Cloud 的 Agent Platform 或 Microsoft Foundry，Pro 套餐需先在 `/config` 中开启 dynamic workflows；安装命令为 `/plugin install claude-security@claude-plugins-official`。

**保留理由**：说明安全插件对 SARIF 结果分诊、攻击面分析和 PR 评审的用法及安全限制，补充了安全与协作流程的官方细节。

---
