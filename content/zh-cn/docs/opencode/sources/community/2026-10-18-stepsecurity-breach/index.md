---
title: "OpenCode 安全泄露：蒸馏攻击波及关联 AI 提供商的 Console 用户"
linkTitle: "泄露事件安全分析"
date: 2026-10-18
originalTitle: "OpenCode Security Breach: Distillation Attack Hit Console Users With Linked AI Providers. How to Find OpenCode on Developer Machines and Respond"
sourceUrl: "https://www.stepsecurity.io/blog/opencode-security-breach"
altUrls: []
author: "Ashish Kurmi"
publisher: "StepSecurity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；删去文末介绍自家 Dev Machine Guard 的推广段。

**内容摘要**：StepSecurity 于 2026 年 10 月 18 日发布的安全厂商分析。OpenCode 当日披露一起被其称作大规模蒸馏攻击的事件，影响 OpenCode Console 用户中的 1.4%，即关联了外部 AI 提供商的那部分用户，涉及提供商为 Anthropic、OpenAI 和 Google；公司称当天上午已邮件通知全部受影响用户，未收到邮件即未受影响，事件仍在进行，尚未公布根因或哪些数据被访问。文章指出 OpenCode 未公布受影响版本清单，影响取决于是否持有 Console 账户并关联了外部提供商，而非 CLI 的具体版本；关联凭据在 macOS 与 Linux 存于 `~/.local/share/opencode/auth.json`，Windows 存于 `%USERPROFILE%\.local\share\opencode\auth.json`。给出的处置步骤是：确认是否收到邮件、查看 `auth.json` 中关联了哪些提供商、轮换 Anthropic、OpenAI、Google 的 key 并检查用量中的异常请求。

**保留理由**：作为第三方安全厂商，明确区分 Console 与 CLI 的影响范围，给出凭据落盘的确切路径和可执行的清点、轮换步骤，补充了媒体报道与官方公告里没有的响应口径。

---

## 执行摘要

2026 年 10 月 18 日，开源 AI 编程智能体 OpenCode 披露了一起安全泄露事件，称其与所谓的大规模蒸馏攻击（distillation attack）有关。OpenCode 表示，此次泄露影响了 1.4% 的 OpenCode Console 用户，具体来说是那些关联了外部 AI 提供商（provider）的用户。被点名的提供商包括 Anthropic、OpenAI 和 Google。

OpenCode 表示已在 10 月 18 日上午通过电子邮件通知了每一位受影响用户。据该厂商称，如果你没有收到邮件，就说明你未受影响。事件仍在进行中，OpenCode 尚未公布根因，也未说明哪些数据被访问。

OpenCode 在 X 上[发布](https://x.com/opencode/status/2111516673953935833)了以下声明：

> 「我们昨晚遭遇了一起与大规模蒸馏攻击相关的安全泄露，影响了 1.4% 的 OpenCode Console 用户。我们今天上午已通过电子邮件通知了所有人。事件仍在进行中，因此目前无法分享更多细节，但我们正在与 Anthropic、OpenAI 和 Google 合作进行修复。」

![](images/img-01-ffa9ba.png)

以上就是目前公开信息的全部内容。有几点值得注意：

- 影响范围仅限于 OpenCode Console 用户，而非所有安装了 OpenCode CLI 的人。
- 受影响的子集关联了外部提供商。OpenCode 点名了 Anthropic、OpenAI 和 Google。
- OpenCode 称已向每位受影响用户发送邮件。如果没有收到邮件，OpenCode 称你未受影响。
- 事件仍在进行中，并且该厂商尚未公布根因。

为何这很重要：开发者将 AI 提供商账户关联到 OpenCode，使 agent 能够代表他们调用模型。如果这些关联凭据被泄露，攻击者可以针对受害者的提供商账户进行推理（inference）。这会表现为意外支出，并视提供商而定，还可能访问这些密钥能触及的任何数据。大多数安全团队没有一份清单列出哪些开发者运行哪些 AI 编程智能体，因此首要任务是查明谁安装了 OpenCode。

## 受影响版本

OpenCode 尚未公布受影响版本列表。根据厂商声明，此次泄露关联的是绑定了外部提供商的 OpenCode Console 账户，而不是 OpenCode CLI 的某个特定版本。这意味着，开发者机器上安装的版本本身并不能说明该开发者是否受影响。

真正重要的是开发者是否拥有 OpenCode Console 账户，以及是否在其上关联了 Anthropic、OpenAI 或 Google 提供商。OpenCode 将关联的提供商凭据存储在开发者机器上：macOS 和 Linux 上位于 `~/.local/share/opencode/auth.json`，Windows 上位于 `%USERPROFILE%\.local\share\opencode\auth.json`。如果该文件存在并列出某个提供商，则该开发者已关联提供商，应被视为可能受影响，直到 OpenCode 的邮件确认其未受影响。

如果 OpenCode 公布受影响版本或缩小影响范围，我们将更新本节。

## 社区用户的恢复步骤

如果你不是 StepSecurity 客户，以下是查找你环境中 OpenCode 并作出响应的办法。两种查找方式都是免费的。

**手动查找 OpenCode。** 在每台开发者机器上检查 OpenCode 二进制文件及其数据目录。在 macOS 和 Linux 上：

`which opencode  
ls ~/.opencode/bin/opencode  
ls ~/.config/opencode  
ls ~/.local/share/opencode/auth.json`

在 Windows 上，检查 PATH 中是否有 `opencode.exe`，并查看 `%USERPROFILE%\.config\opencode` 和 `%USERPROFILE%\.local\share\opencode`。如果其中任何一项存在，则安装了 OpenCode。手动检查适用于少数机器，但依赖每位开发者运行命令并回报结果。

**或者使用开源的 Dev Machine Guard 查找 OpenCode。** StepSecurity Dev Machine Guard 是开源的，对社区用户免费。它会扫描开发者机器上的 AI 编程智能体、MCP 服务器、IDE 扩展和有风险的包管理器设置，并且开箱即可检测 OpenCode。

1. 从 [GitHub 发布页面](https://github.com/step-security/dev-machine-guard/releases)下载适合你平台的二进制文件。无需账户或注册。
2. 运行它。在 macOS、Windows 或 Linux 上，扫描只需几秒钟。
3. 查看输出中的 **AI 智能体与工具（AI Agents and Tools）** 部分。如果安装了 OpenCode，它会连同版本、二进制路径和配置目录一起列在那里。

源码位于 [github.com/step-security/dev-machine-guard](https://github.com/step-security/dev-machine-guard)。

**然后，对每一位安装了 OpenCode 的开发者：**

1. **检查来自 OpenCode 的邮件。** OpenCode 称已在 10 月 18 日上午通过邮件通知了每位受影响用户。据厂商称，没有邮件意味着未受影响。
2. **检查关联了哪些提供商。** 运行 `cat ~/.local/share/opencode/auth.json`（或打开上面提到的 Windows 路径）。该文件中列出的每个提供商都是值得轮换的凭据。
3. **轮换关联的 API 密钥。** 轮换任何曾经连接到 OpenCode 或 OpenCode Console 的 Anthropic、OpenAI 或 Google API 密钥。然后查看各提供商的用量仪表盘，寻找开发者未发起的请求。

## StepSecurity 企业客户的恢复步骤

StepSecurity 客户可以在控制台中回答「谁安装了 OpenCode？」，而无需让开发者运行任何东西，而且该事件已在威胁中心（Threat Center）中跟踪。

### Dev Machine Guard

企业客户通过其 MDM 在开发者机器上部署 Dev Machine Guard，每台机器都会向 StepSecurity 控制台报告其清单。打开你所在组织的「编码工具（Coding Tools）」页面，将 `your-org` 替换为你的组织名称：

`https://app.stepsecurity.io/dev-machine-guard/your-org/coding-tools?search=opencode`

该页面已筛选为 OpenCode，并显示有多少设备安装了它。点击 **OpenCode**，该行会展开，准确显示你的环境中有哪些用户、哪些设备正在运行 OpenCode，以及每台设备上安装的版本。如果你想为事件响应团队获取 CSV，请使用导出按钮。

![](images/img-02-ceb9c2.png)

![](images/img-03-69d81e.png)

如果你尚未推出 Dev Machine Guard，请使用控制台中位于 `https://app.stepsecurity.io/dev-machine-guard/your-org/install-script` 的、针对操作系统的安装脚本进行部署。一旦机器上报，编码工具页面就会自行填充。

Dev Machine Guard 会告诉你谁安装了 OpenCode CLI。它不会告诉你开发者是否有 OpenCode Console 账户，或关联了哪些提供商。对于清单上的每位开发者：

1. **检查来自 OpenCode 的邮件。** OpenCode 称已在 10 月 18 日上午通过邮件通知了每位受影响用户。据厂商称，没有邮件意味着未受影响。
2. **检查关联了哪些提供商。** 在 macOS 或 Linux 上运行 `cat ~/.local/share/opencode/auth.json`，或在 Windows 上打开 `%USERPROFILE%\.local\share\opencode\auth.json`。该文件中列出的每个提供商都是值得轮换的凭据。
3. **轮换关联的 API 密钥。** 轮换任何曾经连接到 OpenCode 或 OpenCode Console 的 Anthropic、OpenAI 或 Google API 密钥。然后查看各提供商的用量仪表盘，寻找开发者未发起的请求。

### 威胁中心

所有 StepSecurity 客户都可以访问控制台中的威胁中心。我们已为此次事件添加了一条威胁条目。其中包含厂商声明、严重程度、状态，以及一个「我是否受影响？」章节，可直接链接到你所选组织的 OpenCode 设备列表。随着 OpenCode 分享更多信息，我们将更新该条目。

![](images/img-04-4155f3.png)

要找到它，请从控制台左侧菜单打开威胁中心，然后查找「OpenCode 安全泄露（OpenCode Security Breach）」。如果你已部署 Dev Machine Guard，「我是否受影响？」章节中的链接会带你前往上述同一个编码工具页面。如果尚未部署，该条目会链接到你组织的安装脚本。

## 结论

OpenCode 已确认一起影响关联了 AI 提供商的 Console 用户的泄露事件，已通过邮件通知这些用户，并表示事件仍在进行中。在厂商公布更多信息之前，所有人的实际应对方式都相同：查明谁安装了 OpenCode，检查他们是否关联了提供商，并轮换已关联的密钥。
