---
title: "安全评审（Security Review）"
linkTitle: "安全评审"
date: 2026-12-15
originalTitle: "Security review"
sourceUrl: "https://docs.grok.com/build/agents-window/security-review"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Security Review 在 PR 合并前检查安全 bug、风险模式和漏洞；Security Reviewer agents 运行在 Automations 上，`/review-security` 或 `/review` skill 可在本地推送前从自己的 agent 运行同样评审（可用范围包括 Grok Build 3.7+、web app 和 legacy CLI `cursor-agent`）。支持 Origin、GitHub、GitLab、Bitbucket Cloud，不支持 Bitbucket Data Center 和 Azure DevOps Services；支持 Git 触发器和可单独开关的内置安全检查，并可写自定义威胁模型。威胁模型文件放在 `.grok/SECURITY_REVIEW.md` 或 `.grok/security_review/` 下的 Markdown（无对应文件时仍读取旧 `.grok_build/`），始终从 PR 目标分支尖端读取而非 PR 本身，单次评审所有文件合计最多 100,000 字符。保存 agent 前至少需启用一个工具或 MCP；计费走团队 usage pool 和共享团队 service account，指标为 Vulnerabilities found、Issues fixed 和 Resolution rate，是否修复由 LLM 审阅增量 diff 判断。

**保留理由**：记录 `/review-security` 与 `/review` 的版本门槛、威胁模型文件与 100,000 字符上限、源控制平台支持矩阵及团队计费和指标定义。

---

安全评审（Security Review）

Security Review 在合并前检查拉取请求（pull request）中的安全 bug、风险模式（risky patterns）和漏洞。Security Reviewer agent 运行在 [Automations](https://docs.grok.com/build/agents-window/cloud-agent/automations) 上，`/review-security` 技能则可以在你推送前从自己的 agent 运行同样的评审。

要扫描已经合并的代码并修补发现的问题，请使用[漏洞修复（Vulnerability Remediation）](https://docs.grok.com/build/agents-window/vulnerability-remediation)。

## 设置

打开 [Automations 中的 Security Review 页面](https://cursor.com/automations/from-cursor/security-review) 来创建和配置 Security Reviewer agent。Security Reviewer agent 需要 Cloud Agents。

### 源控制支持

Security Reviewer 支持位于 Origin、GitHub、GitLab 和 Bitbucket Cloud 上的仓库。

| 源控制提供商 | Security Review | Bugbot |
| :---------------------- | :-------------- | :----- |
| [Origin](https://docs.grok.com/build/agents-window/origin) | 支持 | 支持 |
| [GitHub](https://docs.grok.com/build/agents-window/integrations/github) | 支持 | 支持 |
| [GitLab](https://docs.grok.com/build/agents-window/integrations/gitlab) | 支持 | 支持 |
| [Bitbucket Cloud](https://docs.grok.com/build/agents-window/integrations/bitbucket) | 支持 | 支持 |
| [Bitbucket Data Center](https://docs.grok.com/build/agents-window/integrations/bitbucket#setup) | 不支持 | 在 Teams 和 Enterprise 上支持；仅限自动评审；不支持 `bugbot run`、`cursor review` 或 Autofix |
| [Azure DevOps Services](https://docs.grok.com/build/agents-window/integrations/azure-devops) | 不支持 | 支持（公开测试版） |

### 触发器

Security Reviewer agent 支持基于 Git 的 Automations 触发器，包括拉取请求和合并请求事件。使用这些触发器在代码变更时运行安全检查。

\[图：Security Reviewer 的基于 Git 的触发器配置：anyone 在 4 个仓库中对应的 pull request opened 和 pull request pushed，下方为 Add trigger]

### 安全检查

Security Reviewer 包含内置的安全检查。根据你希望每个 agent 评审的内容，启用或禁用各项检查。

### 自定义指令

使用自定义指令为每个 agent 提供更多上下文。你可以描述要优先关注的问题类型、说明项目特定的安全预期，或定义 agent 应如何行事。

### 自定义威胁模型

把威胁模型文件签入仓库，用于描述仓库各部分的威胁模型，例如信任边界、哪些输入是不可信的，或哪些行为按设计就是安全的。把它们放在 `.grok/` 文件夹中：一个 `SECURITY_REVIEW.md` 文件、`security_review/` 下任意深度的 Markdown 文件，或两者兼有。这些文件覆盖包含该 `.grok/` 文件夹的目录。Security Reviewer 始终包含根目录的文件，以及被改动文件所在目录及其所有上级目录中的文件。

```text
.grok/SECURITY_REVIEW.md                # Always included
.grok/security_review/auth.md           # Always included
services/
  payments/
    .grok/SECURITY_REVIEW.md            # Included when reviewing payments files
```

如果某个目录的 `.grok/` 文件夹中没有任何威胁模型文件，Security Reviewer 仍会读取它以前使用的 `.grok_build/` 文件夹。

Security Reviewer 从拉取请求目标分支的顶端读取这些文件，从不从拉取请求本身读取，因此拉取请求无法改变自己受评审时所依据的威胁模型。对威胁模型文件的编辑在合并后才会应用于打开的拉取请求。

一次评审所有文件合计最多包含 100,000 个字符。文件从根目录向下加载。跨越上限的那个文件会被裁剪以适配，之后的文件则被略过。

### 工具与 MCP

在保存 Security Reviewer 之前，它至少需要一个工具或 MCP。使用工具和 MCP 把它连接到你的团队跟踪安全工作的系统。

* 把漏洞发送到 Slack 频道、问题跟踪器或其他已连接的系统。
* 添加自定义指令，说明 agent 应在何时以及如何使用每个 MCP。
* 在报告发现的问题之前，让 agent 从工具或 MCP 获取额外上下文。

### 环境设置

此解决方案同时使用 Grok Build 托管的托管服务（managed hosting）和 Cloud Agents。如果团队[要求使用自托管机器（Self-Hosted Machines）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#triggering-pool-agents)，扫描仍停留在 Cloud Agents 上。（译注：原文为 "If a team requires Self-Hosted Machines then scans remain on Cloud Agents"，意为即使团队要求自托管，安全扫描仍运行在 Cloud Agents 上。）

## 在你的 agent 中运行

使用 `/review-security` 或 `/review` 技能，在你推送代码前从自己的 agent 运行 Security Review。

**评审哪些 diff：**默认情况下，`/review-security` 评审你的分支改动：相对于基础分支的每一处改动，包括已提交和未提交的改动。如果你想要更窄范围的反馈，可以要求它只评审你未提交的改动。

**对比哪个分支：**`/review-security` 与你的默认基础分支对比。当你的基础分支不是默认分支（例如 `main`）时，告诉 agent 要与哪个分支对比，或让它从上下文推断。

\[图：从 agent 输入中运行评审技能：输入了 /review，并从评审技能中选择了 /review-security。]

> [!NOTE]
>
> `/review` 和 `/review-security` 在 Grok Build 3.7+、[Grok Build Web 应用](https://cursor.com/agents)以及旧版 CLI（`cursor-agent`）中可用。

## 计费

Security Reviewer agent 按团队用量层级计费：

* 用量计入团队的用量池（usage pool）。
* agent 运行在共享的团队服务账号下，因此不会影响任何单个用户的用量。

## 分析统计

[Automations 中的 Security Review 页面](https://cursor.com/automations/from-cursor/security-review)跨 agent 运行跟踪三项关键指标：

* **发现漏洞数（Vulnerabilities found）**：agent 报告的安全发现数量。
* **已修复问题数（Issues fixed）**：在报告之后得到解决的发现数量。
* **解决率（Resolution rate）**：已报告的发现中被修复的百分比。

为了判断某个问题是否已修复，Grok Build 使用 LLM 评审增量 diff，并评估被标记的问题是否得到解决。

## 查看运行记录

Automations 中的 Security Review 页面为你的 Security Reviewer agent 列出**最近运行（Recent Runs）**。使用运行历史查看 agent 何时运行、使用了哪些工具、最终状态以及耗时。

打开一次运行，可检查底层的 Cloud Agent，了解 agent 所做事情的更多细节。在 Grok Build 托管服务上运行的评审没有 Cloud Agent；打开它显示的是该评审会话的只读视图。

\[图：Automations 中 Security Reviewer 的运行历史：最近运行列表，包含每次运行的触发时间、使用的工具、正在运行还是已成功，以及耗时]

## 相关页面

* [漏洞修复（Vulnerability Remediation）](https://docs.grok.com/build/agents-window/vulnerability-remediation)静态扫描你的代码库并修补已确认的漏洞。
* [Bugbot](https://docs.grok.com/build/agents-window/bugbot)在合并前检查拉取请求中的 bug。
* [Rollouts](https://docs.grok.com/build/agents-window/rollouts)在每次拉取请求部署时进行监控，并报告它在各个环境中的健康状况。
