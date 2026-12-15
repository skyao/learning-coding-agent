---
title: "策略与沙箱（Policies and sandboxing）"
linkTitle: "策略与沙箱"
date: 2026-12-14
originalTitle: "Policies and sandboxing"
sourceUrl: "https://antigravity.google/docs/sdk/policies/"
altUrls: ["https://antigravity.google/docs/sdk/policies.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [安全, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 通过声明式策略控制智能体可运行的工具、对敏感操作要求人工确认，并用操作系统级沙箱限制 shell 命令。LocalAgentConfig、LiteRTAgentConfig 和 LocalOpenAIAgentConfig 默认使用 policy.confirm_run_command() 拒绝 run_command、允许其余工具，同时启用工作区路径约束并对 .env、写入 .git 等敏感操作要求确认。规则构建器 policy.allow、deny、ask_user 支持 when 谓词，可传入参数字典、Pydantic 模型或完整 ToolCall；预设包括 confirm_run_command、safe_defaults、workspace_only、deny_all、allow_all。policy.auto() 返回 AutoPolicy，对 run_command 和 read_url_content 做执行前安全评估，每个配置最多一条。策略按工具/服务器与决策的具体度分层评估，先匹配者生效，显式规则下未匹配调用按失败关闭处理。OS 级命令沙箱通过 RunCommandConfig 的 enable_sandbox（默认 False）开启，timeout_seconds 为 None 时使用默认 600 秒，并可用 agent.sandbox_status 检查沙箱可用状态。

**保留理由**：详细列出 SDK 策略规则构建器、预设、评估优先级与 OS 沙箱配置字段及失败处理方式，是其他资料页未展开的 SDK 侧安全机制。

---
