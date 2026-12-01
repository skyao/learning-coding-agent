---
title: "Pi 文档：安全运行 Pi"
linkTitle: "安全运行"
date: 2026-09-29
originalTitle: "Run Pi safely"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md"
altUrls: ["https://docs.pi.dev/latest/security"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [安全]
products: [pi]
updatedAt: "提交 8562bcf66a（2026-09-29）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/security.md；文档站 docs.pi.dev/latest/security 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：文档要求把模型生成的命令和代码视为不可信：Pi 以启动它的账户权限读写和执行文件，不会在每次工具调用前请求批准，扩展、包安装器、语言服务器等子进程权限相同。提示注入可经文件、注释、命令输出等影响模型；项目信任（project trust）只控制启动时加载哪些项目资源，不构成安全边界，观察对话记录、审查改动同样不是。文档比较三种运行方式（直接运行、整体放进容器/虚拟机/沙箱、仅内置工具放进隔离环境），称整体隔离通常是最强的实用方案。项目信任保护 `.pi/settings.json`、`.pi/mcp.json`、`.pi/extensions` 等资源，决策顺序为命令行 `--approve`/`--no-approve`、扩展的 `project_trust` 事件、已保存决定、`defaultProjectTrust`（默认 `"ask"`），保存在 `~/.pi/agent/trust.json`；`AGENTS.md`、`CLAUDE.md` 等上下文文件不受项目信任约束。

**保留理由**：给出 Pi 官方对安全边界的明确表述（无内置沙箱、项目信任的范围和例外、哪些情形不算安全漏洞），是判断 Pi 安全模型的直接依据。
