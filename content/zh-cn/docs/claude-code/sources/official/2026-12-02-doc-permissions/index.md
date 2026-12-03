---
title: "配置权限"
linkTitle: "权限规则配置"
date: 2026-12-02
originalTitle: "Configure permissions"
sourceUrl: "https://code.claude.com/docs/en/permissions"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Claude Code 用分层权限系统平衡能力与安全：只读操作无需批准，Bash 命令、文件修改、WebFetch、WebSearch 默认需要批准，选择「不再询问」时规则保存到仓库根目录的 `.claude/settings.local.json`。规则分 allow、ask、deny 三类，按 deny、ask、allow 的顺序求值，首个匹配决定结果，更具体的 allow 规则无法给 deny 开例外；规则由 Claude Code 而非模型执行。Bash 规则能识别复合命令（`&&`、`||`、`;`、`|` 等），会剥离 `timeout`、`time`、`nice`、`nohup`、`stdbuf` 等固定包装命令后再匹配。PreToolUse hook 的 allow 决定不能绕过 deny 和 ask 规则，退出码 2 的 hook 会在规则求值前拦截调用。权限与沙箱互补，沙箱在操作系统层限制 shell 命令；托管设置中的 deny 无法被其他层级或 `--allowedTools` 覆盖。

**保留理由**：提供权限规则的语法、求值优先级、与 hooks 和沙箱的交互以及托管设置的覆盖关系，是研究权限控制与企业管控的细节来源。
