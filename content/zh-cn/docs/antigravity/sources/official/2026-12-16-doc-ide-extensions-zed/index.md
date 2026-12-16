---
title: "Zed 编辑器扩展"
linkTitle: "Zed 扩展"
date: 2026-12-16
originalTitle: "Zed"
sourceUrl: "https://antigravity.google/docs/ide/extensions/zed/"
altUrls: ["https://antigravity.google/docs/ide/extensions/zed.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Antigravity 可直接集成到 Zed 编辑器中。安装前提是 macOS 或 Linux 上的 Zed 0.140.0 或更高版本，以及拥有任意 Antigravity 套餐（含免费版）或 Gemini Enterprise 的 Google 账号。安装时在命令面板打开 agent: open settings，进入 External Agents > Add > Install from Registry 搜索并安装 Antigravity，然后在 Agent Panel 中登录。升级自早期 ACP 扩展版本后，Zed 改用 Antigravity CLI 的 ACP 服务器（agy acp），升级后登录一次即可自动导入已有会话；权限沿用 CLI 权限模型。

**保留理由**：提供 Zed 扩展的版本与账号前提、具体安装步骤，以及迁移到 agy acp 后会话自动导入的说明。

---

Zed

Antigravity 直接集成到 **Zed** 编辑器中，在你原生的 Rust 驱动工作流中提供高性能的智能体式编辑体验。

* * *

## 前提条件

安装扩展前，请确保满足以下前提条件：

*   **Zed**：macOS 或 Linux 上的 0.140.0 或更高版本。
*   **Antigravity 授权（entitlement）**：拥有任意 Antigravity 套餐（包括免费层）或 **Gemini Enterprise** 的 Google 账号。

* * *

## 安装与设置

按照以下步骤在 Zed 中安装 Antigravity：

1.  打开 Zed。
2.  打开命令面板（macOS 上为 Cmd + Shift + P，Linux 和 Windows 上为 Ctrl + Shift + P）。
3.  输入 `agent: open settings` 并按 Enter。
4.  导航到 **External Agents** > **Add** > **Install from Registry**。
5.  搜索 **Antigravity**。
6.  点击 **Install**。
7.  打开 **Agent Panel**，点击 **+**，在 **External Agents** 下选择 **Antigravity**，并在提示时使用你的 Google 账号或 **Gemini Enterprise** 凭据登录。

![Zed 中的 Antigravity](images/img-01-d350bd.png)

注意

**从更早的 ACP 扩展版本升级？** Zed 现在运行在 Antigravity CLI 的 ACP 服务器（`agy acp`）上。更新后在提示时登录一次即可；重新打开已有对话时会自动导入。

* * *

## 权限与文件访问

Zed 中的 Antigravity 使用 Antigravity CLI 的权限模型来控制智能体可以访问哪些文件、目录和工具。

要配置允许/拒绝规则或限制对敏感文件的访问，参见[权限](https://antigravity.google/docs/permissions?tab=cli)。

* * *

## 后续步骤

*   **[Agent Client Protocol (ACP)](https://antigravity.google/docs/ide/extensions/acp)**：了解 ACP 会话、钩子、标志、自定义 `agy acp` 设置和故障排查。
*   **[钩子](https://antigravity.google/docs/hooks?tab=cli)**：在工具调用、模型调用和轮次之前或之后运行自定义脚本。
*   **[Gemini Enterprise](https://antigravity.google/docs/enterprise)**：配置企业登录、许可证选择和治理。
