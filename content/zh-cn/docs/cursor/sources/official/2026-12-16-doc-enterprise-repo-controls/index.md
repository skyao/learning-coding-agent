---
title: "按仓库划分的控制项"
linkTitle: "按仓库划分的控制项"
date: 2026-12-16
originalTitle: "Per-repository controls"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/per-repository-controls"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：页面按作用域列出 Grok Build 控制项的位置：仓库、仓库组（保存的 Cloud Agent 环境）、团队、设备和组织。仓库级控制包括 `.cursor/rules/` 项目规则、`.cursor/hooks.json` 项目 hooks、`.cursor/sandbox.json` 沙箱设置、`.cursor/permissions.json` 中的 `autoRun`、`.cursor/environment.json`、Bugbot 仓库设置与 `.cursor/config/bugbot.yaml`、`.cursor/BUGBOT.md`。仓库组级控制包括保存环境的网络访问模式与允许列表及环境密钥；团队级包括仓库阻止/允许列表、团队网络策略、团队与个人密钥、团队规则、团队 hooks、团队 Auto-review 配置和 Bugbot 团队规则；设备级包括 MDM hooks 文件，组织级包括 Protected Git Scopes。页面最后给出多作用域叠加规则：规则冲突时团队规则优先于项目规则，hooks 中任何 `deny` 优先于 `ask`、`ask` 优先于 `allow`，密钥取最具体来源等。

**保留理由**：把所有控制项映射到仓库、环境、团队、设备和组织作用域，并列出跨作用域冲突的判定优先级。
