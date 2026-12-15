---
title: "远程智能体（Remote Agents）"
linkTitle: "远程智能体"
date: 2026-12-14
originalTitle: "Remote Agents"
sourceUrl: "https://antigravity.google/docs/remote-agents/"
altUrls: ["https://antigravity.google/docs/remote-agents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：远程智能体在 Google 托管的隔离云环境中运行会话与工具，关闭浏览器或设备休眠后仍可执行长任务。它仅向使用个人 Google 账户的 Google AI Pro 与 Google AI Ultra 订阅者逐步推出，不适用于免费版、Google AI Plus 或 Workspace/Cloud 商业账户。项目通过 Resources 附加 GitHub 仓库、Google Drive 文件与上传文件，支持 `.agents/environment.json` 安装脚本、`/env-setup`、Network secrets 与环境变量。远程会话有独立权限设置，默认预设为 Always proceed (Turbo)，且目前在 CLI 中不支持打印模式、`/diff`、`/fork` 等部分功能。

**保留理由**：给出远程智能体的订阅资格限制、云端资源与凭据/环境配置机制、独立权限预设及 CLI 尚不支持功能的明确清单。

---
