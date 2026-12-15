---
title: "用自主 Agent 守护代码库安全"
linkTitle: "自主安全 Agent"
date: 2026-03-16
originalTitle: "Securing our codebase with autonomous agents"
sourceUrl: "https://cursor.com/blog/security-agents"
author: "Travis McPeak"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 协作流程, 扩展机制]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面开头链接到 MP4 的动图/海报改写为视频占位行。

**内容摘要**：Cursor 过去九个月 PR 速度提升 5x，用 Cursor Automations 构建持续发现并修复漏洞的安全 agent 群。发布四类安全自动化模板：Agentic Security Review 在新 PR 上做安全审查并可阻断 CI；Vuln Hunter 把代码分段扫描存量漏洞；Anybump 通过可达性分析、运行测试并在通过后开 PR 修复依赖漏洞；Invariant Sentinel 每日用子 agent 验证安全与合规不变量并结合 memory 对比漂移。配套的安全 MCP 以 serverless Lambda 按需运行，负责持久化数据、用 Gemini Flash 2.5 分类器对语义相同发现去重、统一输出 Slack 消息；安全 agent 每周评审 3,000+ 内部 PR，发现 200+ 漏洞。所有安全工具变更通过 Terraform 走标准评审与部署。

**保留理由**：提供 Cursor 内部安全 agent 群的具体架构、四个模板的工作流，以及安全 MCP 的去重与统一输出机制。

---

用自主智能体守护我们的代码库安全

Travis McPeak

[视频：页面开头的演示动图（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-securing-codebase-og-r3.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-securing-codebase-og-r3.mp4)

过去九个月中，我们的 PR 速度提升了 5 倍。基于静态分析或僵化代码所有权的安全工具仍然有帮助，但在这样的规模下还不够。我们通过使用 [Cursor Automations](https://cursor.com/blog/automations) 来适应，它使我们能够快速构建一支安全智能体（security agents）队伍，持续识别并修复代码库中的漏洞。

![安全智能体每周审查 3,000+ 个内部 PR，捕获 200+ 个漏洞](images/img-01-fcfc11.png)![安全智能体每周审查 3,000+ 个内部 PR，捕获 200+ 个漏洞](images/img-02-b17408.png)

今天，我们发布四个新的[自动化模板](https://cursor.com/marketplace#automations)，其中包含我们发现最有帮助的安全智能体的确切蓝图。其他安全团队可以自定义这些模板，构建自动解决广泛安全问题的智能体。

## 自动化架构

要让智能体对安全有用，它们需要两项功能，Cursor Automations 两者都提供。

第一项是开箱即用的集成，用于接收 webhook、响应 GitHub 拉取请求以及监控代码库变化。这使在后台运行的智能体知道何时该站出来采取行动。

第二项是丰富的智能体运行框架（agent harness）和环境。自动化由[云智能体（cloud agents）](https://cursor.com/docs/cloud-agent)驱动，这赋予它们云智能体可访问的所有工具、技能和可观测性。

为了让自动化对安全特定用例更强大，我们构建了一个安全 MCP 工具，并将其部署为无服务器 Lambda 函数，在需要时按需可用，其余时间不运行。

该 MCP 的参考代码可在[这里](https://github.com/mcpeak/cursor-security-automation)获取，它有三个用途：

1. **持久化数据。** 智能体使用该 MCP 存储数据，以便我们跟踪和衡量随时间变化的安全影响。我们使用这些数据不断完善何时以及如何触发自动化。
2. **去重。** 我们对每次变更运行多个审查智能体，由于它们的发现由 LLM 生成，不同智能体可能用不同词汇描述同一个底层问题。为避免重复工作，该 MCP 允许智能体部署一个由 Gemini Flash 2.5 驱动的分类器，判断两个语义上不同的发现是否描述同一个问题。
3. **一致的输出。** 智能体通过该 MCP 报告它们发现的每个漏洞，该 MCP 发送格式一致的 Slack 消息，并处理进一步操作，例如忽略或暂缓处理某个发现。

有了这个基础，下文详述的四个安全自动化各自叠加了自己的工作流和触发逻辑。我们使用 Terraform 确保所有安全工具变更都经过标准的审查和部署流程。

## Agentic Security Review

在内部，我们已经在使用 Bugbot 审查 PR 的代码质量和一般问题，包括一些安全发现。但通用审查工具对安全并不理想，因为它无法针对我们特定的威胁模型进行提示调优，而且我们需要能够专门因安全发现而阻止 CI，而不是因每个一般代码质量问题就阻止。

鉴于此，我们构建了一个专用的自动化，称为 [Agentic Security Review](https://cursor.com/marketplace/automations/find-vulnerabilities)。起初，我们让它把发现转发到一个由安全团队监控的私有 Slack 频道。

![显示 Agentic Security Review 安全发现的 Slack 频道](images/img-03-1cf63b.png)

Agentic Security Review 把发现发送到由安全团队监控的私有 Slack 频道。

一旦我们确信它正在识别真实问题，就开启了 PR 评论，然后实现了一个阻断性门禁检查（blocking gate check）。过去两个月里，Agentic Security Review 已在数千个 PR 上运行，阻止了数百个问题进入生产环境。

## Vuln Hunter

在 Agentic Security Review 于新代码上取得成功后，我们将智能体指向了现有代码库。[Vuln Hunter](https://cursor.com/marketplace/automations/scan-codebase-vulnerabilities) 是一个自动化，它将代码划分为逻辑片段，并搜索每个片段中的漏洞。我们的团队对发现进行分类，通常进行修复，经常使用 Slack 中的 @Cursor 生成 PR。

## Anybump

依赖打补丁非常耗时，以至于大多数安全团队最终放弃并将其推给工程团队，然后积压在待办事项中。我们创建了一个名为 Anybump 的自动化，几乎完全自动化了其中绝大部分工作。

[Anybump](https://cursor.com/marketplace/automations/remediate-dependency-vulnerabilities) 运行可达性分析（reachability analysis），将漏洞缩小到确实有影响的那些，然后追踪相关代码路径、运行测试、检查是否破坏，并在测试通过后打开 PR。PR 合并后，Cursor 的金丝雀部署流水线会在任何内容进入生产环境之前提供最终安全门。

![Anybump 打开的用于修补有漏洞依赖的 GitHub 拉取请求](images/img-04-e2ae7c.png)

Anybump 在测试通过后自动打开 PR 修补有漏洞的依赖。

## Invariant Sentinel

[Invariant Sentinel](https://cursor.com/marketplace/automations/monitor-engineering-invariants) 每日运行，监控是否偏离一组安全和合规属性。它将仓库划分为逻辑片段，并启动子智能体根据一组不变量验证代码。

分析后，智能体使用自动化的记忆（memory）功能将当前状态与先前运行进行比较。如果检测到偏离，它会重新验证以确保正确性，然后更新其记忆并向安全团队发送 Slack 报告，包含变更描述和具体代码位置作为证据。

由于该自动化在完整的开发环境中运行，智能体可以编写并执行代码来验证自己的假设，补充传统的功能、单元和集成测试。

## 更多自动化即将到来

安全领域充满应用自动化的机会，这四个只是我们计划开展工作的开始。我们已经在扩展它们，以涵盖漏洞报告接收、隐私合规监控、值班告警分类和访问权限配置。

在每种情况下，智能体都为我们提供了手动无法达到的规模的覆盖范围和一致性。
