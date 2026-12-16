---
title: "App 故障排查"
linkTitle: "App 故障排查"
date: 2026-12-16
originalTitle: "App troubleshooting"
sourceUrl: "https://antigravity.google/docs/troubleshooting/"
altUrls: ["https://antigravity.google/docs/troubleshooting.md"]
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

**内容摘要**：本文汇总 Antigravity App 启动、登录和聊天错误等常见问题，开头提供症状到对应小节的速查表，并建议先更新到最新版本。启动问题包括白屏或黑屏（版本 2.0.11 修复过当时报告的杀毒或终端安全软件干扰）、启动超时或闪退（版本 2.39.0 和 2.40.0 修复了磁盘写满相关崩溃）、下载或更新失败。登录问题给出无法打开浏览器、登录后仍停留登录页、账号不能登录等处理办法，代理网络下 Windows 和 macOS 需 2.39.0 或更高版本、Linux 需设置 HTTPS_PROXY 和 NO_PROXY。聊天错误部分解释 Model unavailable, retrying 与 Agent execution terminated due to error 的成因和处理方式，最后说明可通过 Settings > Give Feedback、/feedback 或 Support 页面求助。

**保留理由**：把各类 App 故障按症状、原因和解决步骤整理成可操作清单，并记录相关修复版本和代理环境变量配置。

---

App 故障排查

修复启动 Antigravity App、登录以及聊天中可能看到的错误的常见问题。

## 快速参考

| 你看到的现象 | 前往 |
| --- | --- |
| 启动时出现空白或黑色窗口 | [App 显示空白窗口](#app-shows-a-blank-window) |
| 启动时 App 超时或关闭 | [App 无法完成启动](#app-doesnt-finish-starting) |
| 安装或更新期间下载失败，或 App 停止更新 | [下载或更新失败](#download-or-update-fails) |
| 浏览器不打开、登录始终未完成，或你的账号无法登录 | [登录未完成](#sign-in-doesnt-finish) |
| 工作网络下登录超时 | [代理后面登录超时](#sign-in-times-out-behind-a-proxy) |
| **模型不可用，正在重试** | [模型不可用，正在重试](#model-unavailable-retrying) |
| **智能体执行因错误而终止** | [智能体执行因错误而终止](#agent-execution-terminated-due-to-error) |

提示

许多启动和登录问题已在近期版本中修复。在尝试任何其他操作之前，请先从[下载页面](https://antigravity.google/download)更新到最新版本。

* * *

## App 显示空白窗口

### 症状

App 打开后是空白或黑色窗口，并且从不加载。

### 原因

一个已知原因是防病毒或终端安全软件在 App 加载时对其进行干扰。版本 2.0.11 修复了当时报告的那些情况。

### 解决方案

1.  从[下载页面](https://antigravity.google/download)更新到最新版本。
2.  如果你使用防病毒或终端安全软件，请在其中允许 Antigravity。
3.  完全退出 App 并再次打开。
4.  如果在最新版本上窗口仍为空，你无法访问应用内反馈表单，因此请改为从[支持页面](https://antigravity.google/support)获取帮助。macOS 上的 Gemini Enterprise 用户可以在[为支持收集诊断日志（Collect diagnostic logs for support）](https://antigravity.google/docs/business/troubleshooting#collect-diagnostic-logs-for-support)中找到 App 日志路径。

* * *

## App 无法完成启动

### 症状

App 在启动时超时，或在你打开后立即关闭。

### 原因

App 在你的计算机上运行后台服务。如果安全软件阻止该服务或你的磁盘已满，启动可能会失败。

### 解决方案

1.  完全退出 App 并再次打开。
2.  如果你使用防病毒或终端安全软件，请检查它是否阻止了 Antigravity。
3.  释放磁盘空间。版本 2.39.0 修复了 App 写日志时磁盘已满导致的崩溃，版本 2.40.0 修复了更多由磁盘已满引起的问题。
4.  从[下载页面](https://antigravity.google/download)更新到最新版本。

* * *

## 下载或更新失败

### 症状

安装或更新 App 时因下载错误而失败，或 App 停止更新。

### 原因

下载被中断，或你网络上的防火墙或代理阻止了 App 用于检查和下载更新的主机。当更新主机被阻止时，App 停止更新且不显示错误。

### 解决方案

*   直接从[下载页面](https://antigravity.google/download)下载最新安装程序并安装。
*   在工作网络上，请管理员允许[网络允许列表与 mTLS 端点（Network allowlists and mTLS endpoints）](https://antigravity.google/docs/business/networking#network-allowlists-and-mtls-endpoints)中列出的更新和下载主机。

* * *

## 登录未完成

### 症状

点击登录时浏览器不打开，浏览器提示你已登录后 App 仍停留在登录屏幕，或 App 提示你的账号无法登录。

### 解决方案

*   **如果浏览器不打开，** 选择 **复制登录链接（Copy sign-in link）**，将链接粘贴到浏览器中，并在那里完成登录。
*   **如果登录后 App 一直等待，** 在登录屏幕选择 **返回（Back）** 并再次登录。
*   **如果 App 提示你的账号无法登录，** 检查你账号类型对应的账号要求：
    *   个人 Google 账号：[为什么我不能用个人 Google 账号登录？](https://antigravity.google/docs/faq#why-cant-i-sign-in-with-my-personal-google-account)
    *   Google Workspace 账号：[我能否使用 Google Workspace 账号使用 Antigravity？](https://antigravity.google/docs/faq#can-i-use-antigravity-with-my-google-workspace-account)
    *   Gemini Enterprise：使用 **使用企业账号（Use Business Account）** 登录，并参阅[常见登录与许可证问题](https://antigravity.google/docs/business/troubleshooting#common-sign-in-and-license-issues)。
*   **如果登录仍然失败，** 选择登录屏幕上的 **登录遇到问题？（Having trouble signing in?）** 链接，并发送包含你日志的报告。

* * *

## 代理后面登录超时

### 症状

在使用代理的工作网络上，登录或对 Antigravity 的请求超时。

### 解决方案

*   **Windows 和 macOS：** 更新到 2.39.0 或更高版本。App 使用你的系统代理设置。
*   **Linux：** 设置 `HTTPS_PROXY` 环境变量（对于应跳过代理的主机设置 `NO_PROXY`），然后从同一终端启动 App，以便它读取这些变量。
*   如果你的网络仍然阻止连接，请管理员允许[网络允许列表与 mTLS 端点](https://antigravity.google/docs/business/networking#network-allowlists-and-mtls-endpoints)中列出的主机。

* * *

## 聊天中的错误

### 模型不可用，正在重试

模型暂时繁忙或连接出现短暂问题，因此 Antigravity 会自动重试并显示倒计时。达到套餐的使用限额时，会改为显示单独的限额消息。如果重试持续失败，选择其他模型并重试。

### 智能体执行因错误而终止

该轮次因 Antigravity 无法恢复的错误（例如连接中断）而停止。请再次发送你的消息。如果同一对话中持续发生，请开始新对话。当你[发送反馈](#get-help)时，如果消息中显示了 **错误 ID（Error ID）**，请一并附上。

* * *

## 获取帮助

如果这些步骤未能解决问题，前往 **设置** > **提供反馈（Give Feedback）**，或在消息框中输入 `/feedback`。描述发生了什么，并保持 **附加 Antigravity 服务器日志（Attach Antigravity server logs）** 处于开启状态。日志有助于团队找出问题所在。

如果 App 无法打开到足以发送反馈，请访问[支持页面](https://antigravity.google/support)。

## 后续步骤

*   **[CLI 故障排查](https://antigravity.google/docs/cli/troubleshooting)**：修复 Antigravity CLI 中的 PATH、密钥环（keyring）、剪贴板和更新问题。
*   **[Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)**：设置企业登录和网络允许列表。
*   **[FAQ](https://antigravity.google/docs/faq)**：检查哪些账号可以登录以及 Antigravity 在哪些地区可用。
