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
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 扩展机制]
products: [antigravity]
updatedAt: "79c2db5f04"
dateNote: "date 取仓库 README.md 最后一次提交的日期；updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：经 GitHub raw 取仓库根目录 README.md；原文存为 original.md，已翻译。

**内容摘要**：Antigravity CLI 将 Antigravity 2.0 的多步推理、多文件编辑、工具调用和持久历史带到终端，面向键盘驱动工作流和远程 SSH 会话，资源开销较低。与 Antigravity 2.0 相比，CLI 侧重速度、键盘效率和低开销，使用 TUI，适用于 SSH/远程会话；两者共用同一核心智能体引擎，设置与权限双向同步，并可将终端会话导出到 GUI 继续工作。安装提供 macOS/Linux、Windows PowerShell 和 Windows CMD 脚本，安装后运行 agy 启动；认证使用系统 keyring，必要时回退到 Google Sign-In，本地自动打开浏览器，SSH 会话会打印授权 URL，/logout 清除凭据。README 提示 AI 编码智能体存在自主执行代码、数据外泄、提示注入和供应链风险，使用即同意 Google 收集 Interactions 数据，可在设置中选择退出。

**保留理由**：提供官方 CLI 的安装、认证、与 2.0 共享引擎和设置以及终端会话导出细节，补充公告页没有的操作层面信息。

---

Antigravity CLI

Antigravity CLI 理解你的代码库，经你许可进行编辑，并执行命令——直接在终端中完成。

- **官方文档**：[antigravity.google/docs/cli/overview](https://antigravity.google/docs/cli/overview)
- **官方网站**：[antigravity.google/product/antigravity-cli](https://antigravity.google/product/antigravity-cli)

![Antigravity CLI 演示](agy-cli-demo.gif)

---

Antigravity CLI 将 Antigravity 2.0 的核心能力（多步推理、多文件编辑、工具调用和持久历史）直接带到你的终端。它针对键盘驱动的工作流和远程 SSH 会话进行了优化，资源开销极低。

---

## 功能概览

| 功能 | Antigravity CLI | Antigravity 2.0 |
| :--- | :--- | :--- |
| **主要侧重** | 速度、键盘效率、低开销 | 全面性、可视化编排、项目管理 |
| **界面** | 终端用户界面（TUI） | 完整的丰富 GUI 应用 |
| **工作流** | SSH/远程会话、键盘优先 | 本地工作区、重度编排 |
| **智能体引擎** | 共享核心智能体引擎 | 共享核心智能体引擎 |

---

## 集成

- **共享智能体引擎**：两个界面运行在同一个核心智能体引擎上。改进会自动应用于两者。
- **共享设置**：偏好设置和权限双向同步。
- **会话导出**：将会话从终端导出到 Antigravity 2.0 GUI 以继续工作。

---

## 安装

### macOS / Linux
```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

### Windows PowerShell
```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

### Windows CMD
```cmd
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
```

## 用法

安装后，运行以下命令启动 Antigravity CLI：

```bash
agy
```

---

## 身份验证

CLI 通过系统 keyring 进行身份验证，若不存在活动会话则回退到 Google Sign-In。

- **本地**：自动打开默认浏览器。
- **远程 / SSH**：检测 SSH 会话并打印授权 URL，以在本地完成登录。
- **退出登录**：运行 `/logout` 清除已保存的凭据。

> [!NOTE]
> 企业访问请在入门引导期间连接你的 GCP 项目。详情见 Enterprise 页面。

---

## 服务条款与数据使用

> [!WARNING]
> AI 编码智能体已知存在某些安全风险，包括自主代码执行、数据外泄、提示注入和供应链风险。请确保监控并核实智能体采取的所有操作。

使用 Antigravity CLI 即表示你同意帮助改进产品，允许 Google 根据 Google 服务条款和 Google 隐私政策收集和使用你的 Interactions 数据。你可以随时通过设置选择退出。

### 法律与隐私链接

- **服务条款**：[antigravity.google/terms](https://antigravity.google/terms)
- **隐私政策**：[policies.google.com/privacy](https://policies.google.com/privacy)
