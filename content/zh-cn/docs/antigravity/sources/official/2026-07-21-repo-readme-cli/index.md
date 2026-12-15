---
title: "Antigravity CLI"
linkTitle: "Antigravity CLI"
date: 2026-07-21
originalTitle: "Antigravity CLI"
sourceUrl: "https://github.com/google-antigravity/antigravity-cli/blob/main/README.md"
altUrls: []
author: "Google Antigravity 团队"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 扩展机制]
products: [antigravity]
updatedAt: "79c2db5f04"
dateNote: "date 取仓库 README.md 最后一次提交的日期；updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：经 GitHub raw 取仓库根目录 README.md；原文存为 original.md，待翻译。

**内容摘要**：Antigravity CLI 将 Antigravity 2.0 的多步推理、多文件编辑、工具调用和持久历史带到终端，面向键盘驱动工作流和远程 SSH 会话，资源开销较低。与 Antigravity 2.0 相比，CLI 侧重速度、键盘效率和低开销，使用 TUI，适用于 SSH/远程会话；两者共用同一核心智能体引擎，设置与权限双向同步，并可将终端会话导出到 GUI 继续工作。安装提供 macOS/Linux、Windows PowerShell 和 Windows CMD 脚本，安装后运行 agy 启动；认证使用系统 keyring，必要时回退到 Google Sign-In，本地自动打开浏览器，SSH 会话会打印授权 URL，/logout 清除凭据。README 提示 AI 编码智能体存在自主执行代码、数据外泄、提示注入和供应链风险，使用即同意 Google 收集 Interactions 数据，可在设置中选择退出。

**保留理由**：提供官方 CLI 的安装、认证、与 2.0 共享引擎和设置以及终端会话导出细节，补充公告页没有的操作层面信息。

---
