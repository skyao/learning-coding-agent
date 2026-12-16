---
title: "允许列表与拒绝列表"
linkTitle: "允许列表与拒绝列表"
date: 2026-12-16
originalTitle: "Allowlist and denylist"
sourceUrl: "https://antigravity.google/docs/ide/allowlist-denylist/"
altUrls: ["https://antigravity.google/docs/ide/allowlist-denylist.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity 浏览器子代理的 Browser Actuation Rules，可预先设置允许或拒绝子代理打开网站及下载文件的域名。子代理访问无规则的站点时会弹出 Allow executing actions on this URL? 提示，选项包括本次任务允许、本会话允许、始终允许该域名加入允许规则以及拒绝。内置浏览器代理触发文件下载时（v2.31.0+）会显示 Allow the browser agent to download a file? 提示，data: 和 blob: 下载始终要求一次性批准，可执行或活动标记文件类型自动阻止。规则分为 Execute URLs（execute_url）和 Download files（download_url）两类，可在 Antigravity App（v2.30.0+）或 Antigravity IDE（v2.6.0+）设置中的 Browser Actuation Rules 编辑。规则匹配域名及其常规子域名、不匹配路径，跨源重定向每一跳都会检查，Deny 优先于 Allow（包括 Turbo 权限预设下），localhost 按端口隔离，Google 敏感子域名需单独显式规则且登录和支付主机保持阻止；组织管理员设置的域名以 Organization Allowed Domains (Read-Only) 只读显示。

**保留理由**：列出 Browser Actuation Rules 的两类规则、优先与匹配规则（含按端口隔离 localhost 和 Google 敏感子域名例外）以及相关版本号，其他资料未提供。

---

允许列表与拒绝列表

适用于：Antigravity App、IDE 扩展、Antigravity IDE

当[浏览器子智能体](https://antigravity.google/docs/browser)要打开某个你尚未允许的域名下的网站，或从其中下载文件时，Antigravity 会先询问你。要提前决定，请向 **Browser Actuation Rules** 添加规则：允许子智能体无需询问即可打开或下载的网站，以及拒绝它绝不能使用的网站。

## 当子智能体打开网站或下载文件时

当子智能体尝试打开没有规则的网站上的页面时，Antigravity 会提示 **Allow executing actions on this URL?**，并要求你从以下选项中选择：

| 选项 | 作用 |
| --- | --- |
| **Yes, allow this time** | 在当前子智能体任务的剩余时间内允许该网站。 |
| **Yes, allow** _domain_ **in this conversation** | 允许该网站直到本次对话结束。 |
| **Yes, always allow** _domain_ | 将该网站的允许规则添加到你的 Browser Actuation Rules。 |
| **No** | 拒绝该请求。你可以告诉智能体改做什么。 |

当内置浏览器智能体触发文件下载（`v2.31.0+`）时，会弹出匹配的 **Allow the browser agent to download a file?** 提示，为该域名提供仅本次运行、本对话或始终允许的选项（`data:` 和 `blob:` 下载始终要求一次性批准，可执行文件或活动标记文件类型会被自动阻止）。参见[权限与安全护栏](https://antigravity.google/docs/browser#permissions-and-safety-guardrails)。

## 编辑规则

要打开 **Browser Actuation Permissions**：

*   **Antigravity App**（`v2.30.0+`）：前往 **Settings** > **Browser**，在 **Browser Subagent** 部分中点击 **Browser Actuation Rules** 旁边的 **Edit**。
*   **Antigravity IDE**（`v2.6.0+`）：点击状态栏中的 **Antigravity** 并选择 **Open Settings** > **Browser**（或从命令面板运行 **Antigravity: Open Settings**），然后点击 **Browser Actuation Rules** 旁边的 **Edit**。

![Antigravity App 设置中的 Browser Actuation Permissions 屏幕，显示带 Add 按钮的 Execute URLs 和 Download files 卡片](images/img-01-0199b4.png)

可以配置两个独立的规则列表：

*   **Execute URLs**（`execute_url`）：允许、会询问或拒绝浏览器子智能体打开并与之交互的网站。
*   **Download files**（`download_url`）：浏览器子智能体可以从中下载文件的网站。

在 **Execute URLs** 或 **Download files** 旁边，点击 **Add**，选择 **Allow**、**Ask** 或 **Deny**，然后输入一个网站，如 `https://example.com` 或 `localhost:3000`。要更改或删除规则，点击其旁边的 **Edit** 或 **Remove**。

## 规则如何匹配

*   **域名与子域名**：规则匹配该域名及其常规子域名。它不匹配路径，因此 `example.com` 的规则也覆盖 `docs.example.com` 以及两者上的每个页面。在智能体与目标交互之前，每一跳跨源重定向都会被检查。
*   **拒绝优先**：对于同一网站，**Deny** 规则优先于 **Allow** 规则，包括在 **Turbo** 权限预设下。
*   **按端口隔离的 `localhost`**：回环地址（`localhost`、`127.0.0.1`、`[::1]`）按端口匹配——`localhost:3000` 的规则不覆盖 `localhost:8080`。输入不带端口的 `localhost` 可匹配 `localhost` 上的所有端口。
*   **敏感的 Google 子域名**：持有敏感账号或工作区数据的 Google 资源——例如 `accounts.google.com`、`myaccount.google.com`、`mail.google.com`、`docs.google.com`、`drive.google.com`、`calendar.google.com`、`chat.google.com`、`colab.research.google.com` 和 `console.cloud.google.com`——始终需要各自显式的规则。`google.com` 或 `cloud.google.com` 的规则不覆盖它们（即使添加，登录和支付主机仍禁止智能体操作）。
*   **直接读取 URL**：这些规则适用于浏览器子智能体。主智能体不打开浏览器标签页而直接读取的网页由[权限](https://antigravity.google/docs/permissions)中的 **Network Access Rules**（`read_url`）控制。

## 组织设置的规则

如果组织的管理员设置了浏览器子智能体可以使用的域，子智能体就不能打开任何其他网站。管理员的域会以 **Organization Allowed Domains (Read-Only)** 显示在 Browser Actuation Rules 下，而且除非你添加允许规则，Antigravity 在打开它们之前仍会询问。如果管理员禁用了浏览器子智能体，设置的 **Browser Subagent** 部分会显示一条通知而不是规则。
