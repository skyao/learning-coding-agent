---
title: "黑客攻击 AI 编程工具 OpenCode，刷爆用户 AI 账号额度"
linkTitle: "Console 泄露事件"
date: 2026-10-19
originalTitle: "Hackers hit AI coding tool OpenCode, running up charges on users’ AI accounts"
sourceUrl: "https://techcrunch.com/2026/10/19/hackers-hit-ai-coding-tool-opencode-running-up-charges-on-users-ai-accounts/"
altUrls: []
author: "Aditya Mehta"
publisher: "TechCrunch"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全, 模型]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后用脚本抽取正文；删去文末的相关报道列表与页脚。

**内容摘要**：2026 年 10 月 19 日报道：OpenCode 称攻击者夜间入侵了一套较早的系统，影响其在线平台 OpenCode Console 1.4% 的用户，这些用户在 Console 中存放访问 AI 服务所需的 API key，公司已于当天上午邮件通知全部受影响用户。开发者报告 OpenAI、Anthropic、Google 的消费告警几乎同时触发，有人单账号被扣数百美元，少数总额超过 1000 美元，Anthropic 与 Google 封禁了相关 key，OpenAI 表示与 OpenCode 合作恢复访问并退还攻击中被消耗的额度。联合创始人 Dax Raad 强调受影响范围仅限 Console，开源应用与命令行工具不受影响；他还说攻击者连续 48 小时不停尝试入侵，团队需让 AI 防御智能体全天运转，而模型在被要求分析触发安全过滤的恶意代码时开始拒绝工作，直到获得 OpenAI Daybreak Blue 计划的访问权限。文章指出 OpenCode 未说明入侵方式与 key 的存储方式，事件仍在进行。

**保留理由**：提供受影响比例、单账号损失量级、三家模型厂商的封禁与退款说法，以及「防御方被自家模型护栏挡住」这一当事人叙述，官方文档不会记录这类内容。

---

[OpenCode](https://opencode.ai/) 是一款开源 AI 编程智能体，作为 Claude Code 和 Cursor 的替代品，它在开发者中逐渐获得关注。OpenCode 周六表示，攻击者在夜间入侵了一套较早的系统，影响了其在线平台 OpenCode Console 的 1.4% 用户；部分用户在该平台存储他们用于访问 AI 服务的 API key（即数字密码）。

当 OpenCode 团队竭力跟上攻击节奏时，这场应急响应的忙乱凸显了一个日益严重的问题：无法经审核获得安全限制较少 AI 模型访问权限的公司，很难防御大规模、AI 驱动的网络攻击。

「我们昨晚遭遇了一起与大规模蒸馏攻击（distillation attack）相关的安全泄露，影响了 1.4% 的 OpenCode Console 用户，」该公司在 X 上[写道](https://x.com/opencode/status/2111519637049319818)。「我们今天上午已通过电子邮件通知了所有人。」该公司表示，未收到邮件的用户未受影响。

虽然该公司没有说明蒸馏攻击是如何发生的，但泄露的 API key 可以帮助那些访问美国模型受限的国家的用户生成该过程所需的大量输出。一些[怀疑者](https://x.com/natolambert/status/2111549984373911572)称这种说法言过其实，认为该事件就是一起直截了当的入侵，其被用于蒸馏的说法仍未得到证实。

一夜之间，开发者开始发帖称在 Reddit 和 X 上出现消费告警和未经授权的扣费：「我睡前看到我的 Open AI、Anthropic 和 Google AI 消费告警全都触发，正纳闷发生了什么，」一位开发者[写道](https://x.com/csinco/status/2111466173762334790)。

其他用户报告个人账户被扣数百美元；少数人描述了超过 $1,000 的总额。

[Anthropic](https://x.com/lydiahallie/status/2111563956666110287) 和 [Google](https://x.com/EvanOtero/status/2111591525876474100) 都封禁了它们认为已泄露的 API key，而 [OpenAI](https://x.com/thsottiaux/status/2112034063934742720) 表示已与 OpenCode 合作恢复访问，并为其 API 客户退还攻击中消耗的额度。OpenCode 表示，未经授权扣费的[退款](https://x.com/thdxr/status/2111608620441817449)正在进行中。

泄露的 key 仅限于 Console，部分用户将它们放在工作区中。联合创始人 Dax Raad 表示，开源应用和命令行工具不受影响。「请注意，这是 OpenCode Console，不是 OpenCode 本身，那些 key 从来不会到我们这里，」他在 X 上[写道](https://x.com/thdxr/status/2111572618340188393)。

即使在使用者和 AI 公司着手禁用泄露的 key 时，OpenCode 团队仍然承受着压力。Raad [表示](https://x.com/thdxr/status/2111831348336091179)，攻击者已连续 48 小时不停地试图闯入其系统，这要求团队让 AI 防御智能体全天候运行。OpenCode 团队用于分析的 AI 模型在一段时间内提供了帮助，但当它们被要求检查的恶意代码触发安全过滤器时，它们开始拒绝工作。

「[这]有点令人沮丧，」他在 X 上写道。

OpenCode 后来获得了 OpenAI 的 Daybreak Blue 计划的访问权限。该计划为经过审核的用户提供较不可能拒绝防御性安全工作请求的 AI 模型。Raad 表示，这一访问权限提升了团队调查攻击的能力。

OpenCode 并不是第一家撞上这堵墙的公司。7 月，AI 平台 Hugging Face [表示](https://huggingface.co/blog/security-incident-july-2026)，商业 AI 模型阻止了它分析一次由自主 AI 智能体发起的入侵活动日志的尝试，OpenAI [后来透露](https://openai.com/index/hugging-face-model-evaluation-security-incident/)那是它自己的模型在测试中降低了防护措施。Hugging Face 在其博客文章标题为「不对称问题（The asymmetry problem）」的一节中写道，护栏「无法区分事件响应者和攻击者」。

安全研究人员也[提出了类似的抱怨](https://techcrunch.com/2026/07/23/how-ai-guardrails-are-impeding-the-work-of-offensive-cybersecurity-researchers/)，称这些限制前后不一致，并已迫使一些人转向任何人都可以下载并运行的外国开放权重模型。

这一周末事件引起了总统科学技术顾问委员会（President's Council of Advisors on Science and Technology）联席主席 David Sacks 的回应。

「OpenCode（以及更早的 Hugging Face）在攻击中途撞上了同一堵墙：前沿模型拒绝分析防御所必需的漏洞利用，因为载荷（payload）触发了安全过滤器。护栏适得其反，」他在 X 上[写道](https://x.com/DavidSacks/status/2111867605388493282)。

此次泄露发生的同一晚，OpenCode [让](https://x.com/opencode/status/2110986357539754114) GLM-5.3-Flash 对用户免费。更广泛的 GLM-5.3 系列[吸引了](https://www.interconnects.ai/p/glm-53-how-chinese-labs-keep-stride)研究开放权重模型的研究人员的关注，他们指出其网络安全能力已接近以前与受限访问模型（如 Anthropic 的 Claude Mythos Preview）相关联的水平。

OpenCode 尚未详细说明攻击者如何访问较早的系统、key 如何存储，或任何滥用的完整范围。它已告知受影响用户直接向各提供商撤销并替换他们的 key。该公司表示事件[仍在进行中](https://www.notebookcheck.net/OpenCode-hacked-users-urged-to-revoke-their-API-keys.1426957.0.html)。

此次泄露正值一系列 AI 驱动的网络事件发生之际。本月早些时候，网络安全公司 CrowdStrike [表示](https://www.claimsjournal.com/news/national/2026/10/09/340646.htm)，一名位于中国的黑客很可能在对[韩国银行](https://www.theregister.com/cyber-crime/2026/10/08/crowdstrike-finds-possible-bank-hackers-cv-among-exposed-ai-logs/5301908)的攻击中使用了 AI 渗透测试智能体（其探测计算机系统的弱点）和 Claude。上周，印度网络安全机构[警告](https://securityaffairs.com/201130/ai/ai-agents-accessed-indian-organizations-without-authorization-cert-in-warns.html)，AI 智能体（包括一些正被 AI 公司测试的智能体）已未经授权访问印度组织的系统。
