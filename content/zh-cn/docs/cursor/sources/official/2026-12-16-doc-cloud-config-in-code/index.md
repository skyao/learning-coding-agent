---
title: "在代码中配置 Cloud Agent 环境（.cursor/environment.json）"
linkTitle: "代码中的环境配置"
date: 2026-12-16
originalTitle: "Configuration in code"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在仓库中提交 `.cursor/environment.json` 即可把 Cloud Agent 环境的基础镜像和脚本保存在代码中，字段与 Cloud Agents 控制台相同，支持 `baseInstall`、`install`、`start`、`terminals`、`image` 等。新建环境默认将 environment.json location 设为 None (skip environment.json)，需要手动选择该文件，而首次为单个仓库创建保存环境且仓库有有效文件时会自动指向它。指向文件后控制台设置为只读，团队和组织基础配置仍会先运行；Build 使用环境默认分支上的配置，特性分支改动需提交推送后在分支上启动 agent。环境解析顺序为个人保存环境、团队保存环境、仓库中的 `.cursor/environment.json`，自托管机器上的运行不会读取该文件。

**保留理由**：记录了 environment.json 的字段、读取条件与默认值、解析优先级和分支构建行为。
