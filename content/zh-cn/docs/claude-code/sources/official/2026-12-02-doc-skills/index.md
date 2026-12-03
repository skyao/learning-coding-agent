---
title: "用 skills 扩展 Claude"
linkTitle: "Skills"
date: 2026-12-02
originalTitle: "Extend Claude with skills"
sourceUrl: "https://code.claude.com/docs/en/skills"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Skill 是带 YAML 前置元数据的 `SKILL.md` 文件，Claude 在相关时自动使用，用户也可用 `/skill-name` 直接调用；skill 正文只在使用时载入，而描述常驻上下文。自定义命令已合并进 skills，`.claude/commands/` 下的旧文件仍可用。skill 按企业、个人、项目、嵌套目录、附加目录、插件和 claude.ai 账号等位置加载；`disable-model-invocation` 和 `user-invocable` 控制由谁调用，`context: fork` 让 skill 在子智能体中运行，`allowed-tools` 在调用当轮预批准工具。skill 描述与 `when_to_use` 合计在列表中截断到 1,536 字符，列表总预算为模型上下文窗口的 1%；自动压缩后每个 skill 保留前 5,000 token，所有重附加 skill 共用 25,000 token。skill 遵循 Agent Skills 开放标准，并附带 `/doctor`、`/code-review`、`/batch` 等内置 skill。

**保留理由**：给出 skill 的文件格式、加载位置与优先级、调用控制，以及描述列表预算和压缩后保留额度，用于研究 skills 作为扩展机制对上下文的影响。
