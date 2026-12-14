---
title: "Cursor 确认安全事件：泄露的 Fireworks 密钥被用于投放恶意 Claude Code 扩展"
linkTitle: "安全事件与恶意扩展"
date: 2026-11-14
originalTitle: "Cursor confirms security breach led to malicious Claude Code extension"
sourceUrl: "https://www.bleepingcomputer.com/news/security/cursor-confirms-security-breach-led-to-malicious-claude-code-extension/"
author: "Lawrence Abrams"
publisher: "BleepingComputer"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 BleepingComputer 文章页，用 extract.py 抽取；删去作者栏、日期行、页内推广图与文末「Related Articles」列表。已翻译。

**内容摘要**：文章报道 Cursor 在 2026-11-13 的事故报告里确认，攻击者取得 Cursor 发给 Fireworks AI 的访问密钥后，从 Cursor 与该供应商共享的只读存储桶中复制了数据，其中包括 2025 年收集的历史编程 agent 轨迹；这些轨迹带有未删除的凭据，攻击者据此进入 Cursor 内部系统、窃取客户数据，并通过 Cursor 市场投放了被篡改的 Anthropic Claude Code 扩展（2.1.312、2.1.313）。该恶意扩展会安装持久化 SSH 后门，最多影响约 5,000 名开发者。文章把起始点追溯到 Fireworks AI 一侧的密钥泄露，并提到 Fireworks 之后也披露了自身的泄露事件。

**保留理由**：记录这次供应链事件的攻击链与影响范围，其中「agent 轨迹里残留凭据」是 harness 日志设计上的具体教训，可与 Cursor 自己的两份公告互相核对。

---

Cursor 确认安全泄露导致恶意 Claude Code 扩展

![Cursor](images/img-01-408643.webp)

Cursor 确认其遭遇了一起安全泄露，攻击者在从 AI 基础设施供应商 Fireworks AI 窃取凭据后，得以通过其市场分发一个恶意的 Claude Code 扩展。

这次泄露还让攻击者访问了内部系统并窃取了客户数据，包括历史的 AI 编程 agent 轨迹，其中含有未脱敏的凭据，这些凭据后来被用于入侵其他服务。

这次泄露是在周五发布的一份[新事件报告](https://cursor.com/blog/security-incident-update)中披露的，报告解释了攻击者如何在 10 月 29 日通过 Cursor 的市场分发[恶意版本的 Anthropic Claude Code 扩展](https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/)。

这次攻击使最多 5,000 名开发者暴露于安装了持久化 SSH 后门的恶意软件之下。

Cursor 是一款基于 Microsoft 开源的 Visual Studio Code（VS Code）构建的 AI 驱动代码编辑器，让开发者能够借助 AI 助手编写、修改和调试软件。

据 Cursor 称，攻击始于攻击者取得存储在 Fireworks AI 上的一个访问密钥，Fireworks AI 是用于 AI 模型训练和推理的第三方供应商。

攻击者利用暴露的密钥，从 Cursor 用于与 Fireworks 共享信息的只读存储桶中复制了数据。

该存储桶包含历史的 AI 编程 agent 轨迹，大多来自 2025 年，收集自未启用 Privacy Mode（隐私模式）且其数据可用于模型训练的用户。其中一些轨迹含有未脱敏的 API 凭据，使攻击者得以访问 Cursor 的其他系统。

Cursor 称，不到 0.05% 的用户有编程 agent 轨迹暴露，而不到 0.01% 的客户有 API 凭据被泄露。

利用暴露的凭据，攻击者从 Cursor 的多个软件即服务（SaaS）工具中窃取了数据，包括：

- 归档的非生产 Cursor 源码仓库，其中一些含有业务联系信息。
- 有限的客服信息和邮件往来。
- 产品用量指标和客户联系详情。
- 部分 AI 编程 agent 对话的摘要。
- 客户此前与 Cursor 支持团队共享的凭据。

Cursor 称其监控系统检测到了未授权活动，促使公司撤销 Fireworks 访问密钥、轮换暴露的凭据，并调查其他未授权访问。

随着调查推进，Cursor 作为预防措施暂时关闭了一些内部和产品服务。

然而，攻击者已经获得了一个允许他们通过 Cursor 市场分发扩展的凭据。

10 月 29 日，攻击者使用该凭据在 Cursor 的 VS Code 扩展市场上发布了 Anthropic Claude Code 扩展的恶意副本。

Cursor 解释说：「10 月 29 日，攻击者利用从我们内部系统泄露数据中窃取的凭据，把 Anthropic Claude Code 扩展的恶意、未经授权副本直接放到了用于提供 Cursor VS Code 扩展市场服务的缓存上。」

这次攻击没有危及 Anthropic 的正版扩展，也没有危及 Open VSX——Cursor 使用的扩展市场。

这些恶意扩展（版本 2.1.312 和 2.1.313）在 Cursor 移除它们之前可供获取约 11 小时。

正如 BleepingComputer [此前报道](https://www.bleepingcomputer.com/news/security/malicious-claude-code-extension-on-cursor-planted-ssh-backdoors/)的那样，攻击者修改了正版的 Claude Code 扩展，以执行恶意 JavaScript，试图在开发者电脑上安装持久化 SSH 后门。

该恶意软件收集系统信息、安装攻击者控制的 SSH 密钥、尝试启用 SSH 访问，并配置持久化机制以维持远程访问。

然而，安全研究人员发现了编码错误，这些错误很可能使后门在 SSH 尚未启用的许多 Windows 和 macOS 系统上无法工作。

Cursor 估计，在暴露窗口内请求了受影响扩展版本的最多 5,000 名用户可能收到了恶意构建。

该公司称其生产基础设施、官方应用发布、客户代码仓库，以及启用了 Privacy Mode 的用户所属的代码和提示词均未受影响。

Cursor 称它已将所有推理流量迁离 Fireworks、撤销并轮换了暴露的凭据、重建了扩展市场，并作为预防措施重新部署了生产基础设施。

在攻击期间安装或更新到受影响的 Claude Code 扩展的客户，被建议遵循 [Cursor 的修复指引](https://cursor.com/blog/security-notice-claude-code-extension)。

## 黑色十月

这起事件发生在一波针对 AI 开发者平台的攻击浪潮之中，网络安全公司 Wiz 将其称为[「黑色十月」（Black October）](https://www.wiz.io/blog/black-october-for-ai-developer-platforms)。

这些攻击针对开发基础设施以窃取认证凭据，尤其是那些提供 AI 模型访问权限的凭据。

被盗凭据被用于未授权的 AI 推理，给受影响客户带来巨额账单，一些事件还与尝试进行 AI 模型蒸馏有关。

这些攻击影响了许多公司，包括 [Railway](https://www.bleepingcomputer.com/news/apple/railway-breach-leads-to-740-000-in-fraudulent-ai-charges/)、Northflank、Lightning AI、[OpenCode](https://www.bleepingcomputer.com/news/security/opencode-hack-exposes-api-keys-amid-ai-distillation-attacks/) 和 [Warp](https://www.bleepingcomputer.com/news/security/warp-discloses-breach-exposing-ai-agent-logs-user-telemetry-data/)。

在 Railway，攻击者窃取了客户认证密钥，这些密钥后来被用于产生约 74 万美元的欺诈性 AI 费用。OpenCode 也报告了 API 密钥暴露和未授权的 AI 使用。

Fireworks AI 也受到影响，在 10 月[披露了多起安全泄露](https://www.bleepingcomputer.com/news/security/fireworks-ai-discloses-new-breach-after-cloud-provider-hack/)，其中一起涉及暴露的 API 密钥和 token，另一起中攻击者通过一个失陷的第三方云供应商访问了开发机器。

Fireworks 的这几起事件也影响了其他客户，包括 [Notion](https://www.bleepingcomputer.com/news/security/notion-says-fireworks-breach-exposed-customer-ai-chat-transcripts/)，后者最近披露来自少数工作区的 AI 聊天记录被暴露。
