---
title: "子智能体（Subagents）"
linkTitle: "SDK 子智能体"
date: 2026-12-14
originalTitle: "Subagents"
sourceUrl: "https://antigravity.google/docs/sdk/subagents/"
altUrls: ["https://antigravity.google/docs/sdk/subagents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 中的子智能体把聚焦的子任务委派给运行在独立上下文窗口中的子智能体，并将提炼后的结果返回给父智能体。委托默认启用：LocalAgentConfig 上 CapabilitiesConfig.enable_subagents 默认为 True，BuiltinTools.INVOKE_SUBAGENT（wire 名 invoke_subagent）包含在 BuiltinTools.default() 中，未注册自定义 SubagentConfig 时可生成克隆父指令与工具访问权限的“self”子智能体。也可以用 types.SubagentConfig 定义静态专家子智能体，分别设置说明、能力、自定义 Python 工具、模型名和技能可见性；SubagentConfig.capabilities 为 None 时默认只给 BuiltinTools.read_only()。skills_config 支持继承、覆盖或禁用技能三种模式，CapabilitiesConfig.max_subagent_depth 默认为 None（只允许单层委托），可配置多级层级与 allowed_subagents 白名单。根智能体上的策略、生命周期钩子和 BudgetConfig 同样约束子智能体轨迹，Step 通过 depth、trajectory_id、parent_trajectory_id 携带层级元数据，trajectory_usages 按轨迹统计 token 用量。

**保留理由**：提供 SDK 编程接口下子智能体的具体配置参数、工具与技能隔离、多层级递归上限及轨迹与 token 统计方式，区别于 App 里的 Custom subagents 文档。

---
