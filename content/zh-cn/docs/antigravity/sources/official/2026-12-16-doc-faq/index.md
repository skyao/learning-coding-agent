---
title: "常见问题（FAQ）"
linkTitle: "常见问题"
date: 2026-12-16
originalTitle: "FAQ"
sourceUrl: "https://antigravity.google/docs/faq/"
altUrls: ["https://antigravity.google/docs/faq.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [开放与价格, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：FAQ 解答个人 Google 账号、Google Workspace 账号和 Gemini Enterprise 账号的登录资格、年龄需满 18 岁、地区可用性清单及各地区 Google One AI 计划限制。Workspace 组织可通过 Gemini Team plans（最多 200 个席位，Team Premium 用量为 5 倍）或 Gemini Admin Console 的预付费按量计费接入，个人账号可升级 Google AI Pro 或 Google AI Ultra；工作账号使用 Claude 等第三方模型需启用按量计费。条款禁止把 Antigravity 权益或凭据用于第三方软件、转售或共享账号，但允许通过 headless 模式 `agy -p` 从其他 harness 调用。FAQ 还列出支持的语言和框架、App 支持 worktrees，以及 agent 运行时阻止电脑休眠。

**保留理由**：集中列出地区可用清单、Workspace 与 Enterprise 账号套餐资格，以及 Antigravity 账号在第三方 harness 和第三方模型上的使用边界。

---

常见问题（FAQ）

## 为什么我无法使用个人 Google 账号登录？

个人 Google 账号（例如 `@gmail.com` 地址）可以在任意个人计划（包括免费层）上使用 Google Antigravity_（Gemini Team 计划等商业计划和 Google Workspace 按量计费（pay-as-you-go）需要工作账号）_。如果登录失败，请检查以下各项：

*   **位置**：你的账号必须关联到 Antigravity 可用的国家或地区。请参阅[Google Antigravity 的地理可用范围是什么？](#what-is-google-antigravitys-geographical-availability)以检查你的国家。
*   **年龄**：Antigravity 不向 18 岁以下的用户开放。如果你认为这是错误，请参阅[为什么我的年龄未验证？](#why-is-my-age-unverified)。
*   **账号类型**：由组织管理的工作或学校账号（例如 Google Workspace 账号）不是个人 Google 账号。请参阅[我可以使用我的 Google Workspace 账号使用 Antigravity 吗？](#can-i-use-antigravity-with-my-google-workspace-account)

## 我可以使用我的 Google Workspace 账号使用 Antigravity 吗？

可以。Google Workspace 订阅不包含 Antigravity 使用量、更高的速率限制或 AI 额度（AI credits）——即使你的组织订阅了包含 Gemini 功能的 Workspace 计划。Workspace 组织可以通过以下两种方式获得 Antigravity，而无需 Google Cloud 项目：

*   **[Gemini Team plans](https://antigravity.google/docs/teams)** _（最多 200 个席位，任何团队或企业均可使用，无论是否使用 Google Workspace）_：**Team Standard** 或 **Team Premium**（用量为 5 倍），按用户用量与 Gemini 智能体（agent）共享（参见[计划与定价](https://antigravity.google/pricing?tab=business)）。[Antigravity 服务条款](https://antigravity.google/terms)约束使用，并且默认情况下，你的公司数据不会用于训练 AI 模型。
*   **[按量计费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)** _（无需席位许可，无席位上限；需要 Google Workspace 账号）_：Workspace 超级管理员开启**按量计费**，并在 [Gemini Admin Console](https://gemini.admin.google.com) 中购买共享的**预付额度（prepaid credits）**，这样开发者就可以依据 [Antigravity 服务条款](https://antigravity.google/terms)使用其 `@yourcompany.com` 账号登录。

需要超过 200 个席位、区域数据驻留（`us` 或 `eu`）、API 密钥或池化的每席位配额的机构，还可以连接 [Google Cloud 项目](https://antigravity.google/docs/gemini-api)或部署 [Gemini Enterprise](https://antigravity.google/docs/enterprise)。有关设置和登录步骤，请参阅 [Google Workspace 账号](https://antigravity.google/docs/workspace)。

## 在哪里可以找到 Google Workspace 用户的更多信息？

有关 Workspace 专属 FAQ，包括资格、管理员设置和计划管理，请访问 [Google Workspace 帮助中心](https://knowledge.workspace.google.com/admin/generative-ai/gemini-for-business/set-up-antigravity)。

## 为什么我无法使用企业账号登录？

如果你通过 Gemini Enterprise 订阅使用 Antigravity，你的组织管理员必须先授予你的账号访问权限，你才能登录。如果登录失败，请检查以下各项：

*   **商业或企业计划**：使用你的工作账号，通过 **Continue with Google** 登录（或 **Use enterprise SSO (Workforce Identity Federation)**）。管理员必须为你分配 **Gemini Enterprise** 或 **[Gemini Team 计划](https://antigravity.google/docs/teams)** 许可证（或启用带预付额度的 [Google Workspace 按量计费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)）。如果 **Select plan** 上显示 **No plan found**，请选择 **Get access through my organization** 或联系你的管理员。
*   **AI 开发者工具**：在 Gemini Enterprise 中，AI 开发者工具可能默认处于关闭状态。管理员必须为你的订阅所在区域启用它们。
*   **身份**：如果你的电子邮件地址存在于多个身份提供商中，请使用与你的 Gemini Enterprise 许可证匹配的身份登录。
*   **产品**：商业和企业登录适用于 Antigravity App、Antigravity CLI 和 Antigravity IDE 扩展。在你的管理员启用后，**[Gemini Team 计划](https://antigravity.google/docs/teams)** 还支持 Web 上的 **[Remote Control](https://antigravity.google/docs/remote-control)** 和 **[Remote Agents](https://antigravity.google/docs/remote-agents)**。Antigravity Web 不支持 **Gemini Enterprise** 账号，独立消费者版 Antigravity IDE 仅适用于个人 Google 账号。

如果你的组织使用 Google Workspace 而没有 Gemini Enterprise，请改为参阅 [Google Workspace 账号](https://antigravity.google/docs/workspace)。有关 Gemini Enterprise 设置步骤和更多故障排查，请参阅[企业版故障排查](https://antigravity.google/docs/business/troubleshooting#common-sign-in-and-license-issues)。

## 我如何使用工作账号访问第三方模型？

对于**工作和商业账号**（Google Workspace、Gemini Team 计划、Gemini Enterprise 和 Google Cloud），Claude 等第三方合作伙伴模型不包含在免费层或 **Gemini Team 计划**的基础配额中。你的组织必须处于**启用了按量计费的计划**上：

*   **Google Workspace（无论是否搭配 Gemini Team 计划）**：管理员在 [Gemini Admin Console](https://gemini.admin.google.com) 中开启**按量计费**并添加预付额度（**Usage & spend**），然后在 **Developer tools > Antigravity** 下启用第三方模型（参见 [Google Workspace 账号](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)）。用量直接通过你组织的预付额度余额计费。
*   **独立的 Gemini Team 计划（Team Standard 或 Team Premium）**：基础计划配额仅涵盖 Google Gemini 模型。要解锁第三方模型，管理员需在 [Gemini Admin Console](https://gemini.admin.google.com) 中启用带预付额度的**按量计费**（参见 [Gemini Team 计划](https://antigravity.google/docs/teams)）。免费试用期内无法使用按量计费和第三方模型。
*   **Google Cloud 和 Gemini Enterprise**：将 Antigravity 连接到启用了按量计费的合格 Google Cloud 计费项目（参见 [Gemini Enterprise 计划](https://antigravity.google/docs/enterprise)或 [Gemini API](https://antigravity.google/docs/gemini-api)）。对于在 Gemini Admin Console 中管理的 Gemini Enterprise，管理员可以在功能可用后启用第三方模型并接受 Google Cloud 第三方模型条款。

个人 Google 账号与资格

*   **个人 Google 账号（Google One）**：**Google AI Pro** 和 **Google AI Ultra** 订阅遵循独立的消费者模型可用范围——参见[计划](https://antigravity.google/docs/plans)和[模型](https://antigravity.google/docs/models)。
*   **Workspace 资格**：直接在线购买的 Google Workspace 客户可以自助启用按量计费。开具发票、经经销商购买、教育和非营利组织应联系其 Google 销售代表或经销商。

## 为什么我的年龄未验证？

目前，Antigravity 不向 18 岁以下的用户开放。如果你符合最低年龄要求，可以[验证你的年龄](https://myaccount.google.com/age-verification)以继续使用 Antigravity。

## Google Antigravity 的地理可用范围是什么？

Google Antigravity 在以下国家和地区可用。如果你不在其中任何一个国家或地区，目前无法使用 Google Antigravity：

注意

**重要**：请查看 [Google 服务条款](https://policies.google.com/terms)页面中列出的国家。如果国家有误，你可以[提交请求](https://policies.google.com/country-association-form)更改你所关联的地区。

Gemini Team 计划与 Google Workspace 按量计费的可用性

为了维护平台的可靠性、容量和安全性，**Gemini Team 计划**（**Team Standard** 和 **Team Premium**）以及 Gemini Admin Console 中的**按量计费**仅面向特定地区的合格组织开放。不受支持地区的组织可以通过 Google Cloud 控制台部署 [Gemini Enterprise 计划](https://antigravity.google/docs/enterprise)，或改为通过 Gemini API 连接 [Google Cloud 项目](https://antigravity.google/docs/gemini-api)。

**美洲（51 个国家和地区）：**

*   美属萨摩亚
*   安圭拉
*   安提瓜和巴布达
*   阿根廷
*   阿鲁巴
*   巴哈马
*   巴巴多斯
*   伯利兹
*   百慕大
*   玻利维亚
*   巴西
*   英属维尔京群岛
*   加拿大
*   加勒比荷兰
*   开曼群岛
*   智利
*   哥伦比亚
*   哥斯达黎加
*   库拉索
*   多米尼克
*   多米尼加共和国
*   厄瓜多尔
*   萨尔瓦多
*   福克兰群岛
*   格陵兰
*   格林纳达
*   危地马拉
*   圭亚那
*   海地
*   洪都拉斯
*   牙买加
*   墨西哥
*   蒙特塞拉特
*   尼加拉瓜
*   巴拿马
*   巴拉圭
*   秘鲁
*   波多黎各
*   圣巴泰勒米
*   圣基茨和尼维斯
*   圣卢西亚
*   圣皮埃尔和密克隆
*   圣文森特和格林纳丁斯
*   南乔治亚
*   苏里南
*   特立尼达和多巴哥
*   特克斯和凯科斯群岛
*   美国
*   乌拉圭
*   美属维尔京群岛
*   委内瑞拉

**欧洲（47 个国家和地区）：**

*   阿尔巴尼亚
*   亚美尼亚
*   奥地利
*   阿塞拜疆
*   比利时
*   波斯尼亚和黑塞哥维那
*   保加利亚
*   克罗地亚
*   塞浦路斯
*   捷克共和国
*   丹麦
*   爱沙尼亚
*   法罗群岛
*   芬兰
*   法国
*   格鲁吉亚
*   德国
*   直布罗陀
*   希腊
*   根西岛
*   匈牙利
*   冰岛
*   爱尔兰
*   马恩岛
*   意大利
*   泽西岛
*   科索沃
*   拉脱维亚
*   列支敦士登
*   立陶宛
*   卢森堡
*   马耳他
*   黑山
*   荷兰
*   北马其顿
*   挪威
*   波兰
*   葡萄牙
*   罗马尼亚
*   塞尔维亚
*   斯洛伐克
*   斯洛文尼亚
*   西班牙
*   瑞典
*   瑞士
*   乌克兰（受支持的领土）
*   英国

**非洲（56 个国家和地区）：**

*   阿尔及利亚
*   安哥拉
*   贝宁
*   博茨瓦纳
*   布基纳法索
*   布隆迪
*   佛得角
*   喀麦隆
*   中非共和国
*   乍得
*   科摩罗
*   科特迪瓦
*   刚果民主共和国
*   吉布提
*   埃及
*   赤道几内亚
*   厄立特里亚
*   斯威士兰
*   埃塞俄比亚
*   加蓬
*   冈比亚
*   加纳
*   几内亚
*   几内亚比绍
*   肯尼亚
*   莱索托
*   利比里亚
*   利比亚
*   马达加斯加
*   马拉维
*   马里
*   毛里塔尼亚
*   毛里求斯
*   摩洛哥
*   莫桑比克
*   纳米比亚
*   尼日尔
*   尼日利亚
*   刚果共和国
*   卢旺达
*   圣赫勒拿
*   圣多美和普林西比
*   塞内加尔
*   塞舌尔
*   塞拉利昂
*   索马里
*   南非
*   南苏丹
*   苏丹
*   坦桑尼亚
*   多哥
*   突尼斯
*   乌干达
*   西撒哈拉
*   赞比亚
*   津巴布韦

**亚洲（44 个国家和地区）：**

*   巴林
*   孟加拉国
*   不丹
*   英属印度洋领地
*   文莱
*   柬埔寨
*   圣诞岛
*   科科斯（基林）群岛
*   香港
*   印度
*   印度尼西亚
*   伊拉克
*   以色列
*   日本
*   约旦
*   哈萨克斯坦
*   科威特
*   吉尔吉斯斯坦
*   老挝
*   黎巴嫩
*   澳门
*   马来西亚
*   马尔代夫
*   蒙古
*   尼泊尔
*   阿曼
*   巴基斯坦
*   巴勒斯坦
*   菲律宾
*   卡塔尔
*   沙特阿拉伯
*   新加坡
*   韩国
*   斯里兰卡
*   台湾
*   塔吉克斯坦
*   泰国
*   东帝汶
*   土耳其
*   土库曼斯坦
*   阿拉伯联合酋长国
*   乌兹别克斯坦
*   越南
*   也门

**大洋洲和南极洲（27 个国家和地区）：**

*   南极洲
*   澳大利亚
*   库克群岛
*   斐济
*   关岛
*   赫德岛
*   基里巴斯
*   马绍尔群岛
*   密克罗尼西亚
*   瑙鲁
*   新喀里多尼亚
*   新西兰
*   纽埃
*   诺福克岛
*   北马里亚纳群岛
*   帕劳
*   巴布亚新几内亚
*   皮特凯恩群岛
*   萨摩亚
*   所罗门群岛
*   托克劳
*   汤加
*   图瓦卢
*   美国本土外小岛屿
*   瓦努阿图
*   瓦利斯和富图纳

## 为什么我没有资格使用 Google One AI 计划？

以下地区目前无法使用 Google One AI 计划：

*   南极洲
*   文莱
*   加勒比荷兰
*   库拉索
*   刚果民主共和国
*   斯威士兰
*   福克兰群岛（马尔维纳斯群岛）
*   法罗群岛
*   格陵兰
*   根西岛
*   赫德岛和麦克唐纳群岛
*   马恩岛
*   泽西岛
*   科索沃
*   黑山
*   新喀里多尼亚
*   皮特凯恩群岛
*   刚果共和国
*   圣巴泰勒米
*   圣赫勒拿、阿森松和特里斯坦-达库尼亚
*   圣基茨和尼维斯
*   圣文森特和格林纳丁斯
*   圣多美和普林西比
*   南乔治亚和南桑威奇群岛
*   南苏丹
*   苏丹
*   冈比亚
*   土耳其
*   美国本土外小岛屿
*   美属维尔京群岛
*   瓦利斯和富图纳

## Google Antigravity 对数据收集的立场是什么？

请参阅[服务条款](https://antigravity.google/terms)。你可以随时在 **Settings** 面板中选择退出数据收集。

## 如何使用 Google Cloud 项目登录？

若要使用你自己的 Google Cloud 项目按 token 付费，请按照[按量计费](https://antigravity.google/docs/gemini-api)操作。若要使用 Gemini Enterprise 许可证登录，请按照 [Gemini Enterprise 计划](https://antigravity.google/docs/enterprise)操作。

## 如何获得支持？

查看我们[支持页面](https://antigravity.google/support)上的社区。

## 如何提交法律通知或监管问询？

若要提交法律通知、监管问询，或根据适用当地法律举报内容，请使用 Google 的[法律问题排查工具](https://support.google.com/legal/troubleshooter/1114905?hl=en#ts=1115658)。

## 模型速率限制是什么？

更多详情请参阅[计划](https://antigravity.google/docs/plans)文档。

## 如何升级到付费 Google AI 计划？

付费的 **Google AI Pro** 和 **Google AI Ultra** 订阅仅面向个人 `@gmail.com` 消费者账号（不适用于 Google Workspace 或企业账号——工作账号请参阅[商业计划与定价](https://antigravity.google/pricing?tab=business)）。它们包含更高的配额权益，以及免费试用中可能不包含的额外前沿模型（详情请参阅[计划](https://antigravity.google/docs/plans)）。要升级：

*   **免费版或 Google AI Plus 用户**：在 [Google One](https://one.google.com/ai) 上订阅付费的 **Google AI Pro** 或 **Google AI Ultra** 计划。
*   **Google AI Pro 试用用户**：[提交请求取消试用](https://one.google.com/support)并切换为付费的 **Google AI Pro** 计划，或直接在 [Google One](https://one.google.com/ai) 上升级为付费的 **Google AI Ultra** 计划。对于通过第三方合作伙伴、Pixel Pass 或 Google Fi 获得的会员资格，请[了解如何管理第三方订阅](https://support.google.com/googleone/answer/15801606)。

## 我可以在我的 Antigravity 账号中使用第三方软件（如 Hermes、OpenClaw、OpenCode 或 Claude Code）吗？

**Google AI Ultra** 计划可以与你的 Antigravity 登录相互独立，用于在参与计划的第三方应用（如 Hermes、OpenClaw、OpenCode 等）中通过 Google 登录进行 Gemini 推理。要了解如何操作，请参阅[在参与计划的应用程序中使用 Google AI Ultra 计划](https://aistudio.google.com/docs/google-ai-plan-in-other-apps)。如果你没有 Google AI Ultra 计划，可以在 [Google One](https://one.google.com/ai) 上订阅，或通过 [Gemini API 密钥](https://aistudio.google.com/apikey)从 Google AI Studio 或 Gemini Platform API 直接连接 Gemini 模型。

根据我们的[服务条款](https://antigravity.google/terms)，你不得在官方 Antigravity 运行时（runtime）之外，直接在第三方软件、工具或服务中使用 Antigravity 权益或凭据（如 OAuth token）。你也不得修改或绕过 Antigravity 运行时，将 Antigravity 运行时框架（harness）改用作外部智能体循环或推理后端的裸模型代理，或在多个用户之间共享、汇集或转售个人权益。

通过受支持的接口运行未经修改的 Antigravity 运行时框架是允许的——包括用第三方 UI 封装它（例如通过 [Agent Client Protocol](https://antigravity.google/docs/cli/acp)）、从另一个 harness 将其作为工具或子代理（subagent）调用、以[无头模式](https://antigravity.google/docs/cli/headless)使用 Antigravity CLI，或通过受支持的自定义和扩展机制（如自定义 agent、[MCP 服务器](https://antigravity.google/docs/mcp)、[技能（skills）](https://antigravity.google/docs/skills)、[规则（rules）](https://antigravity.google/docs/rules)、[钩子（hooks）](https://antigravity.google/docs/hooks)、[插件（plugins）](https://antigravity.google/docs/plugins)或受支持的提示扩展）对其进行配置。

违规可能导致你的 Antigravity 访问权限被暂停（并提供申请重新启用的途径），且不会影响你更广泛的 Google 账号。

## 我可以在另一个 harness 中使用 Antigravity CLI 的无头模式，或共享账号吗？

可以，根据我们的[服务条款](https://antigravity.google/terms)，以[无头模式](https://antigravity.google/docs/cli/headless)（`agy -p`）运行未经修改的 Antigravity CLI——包括从另一个 harness 将其作为工具或子代理调用——是允许的。但是，不允许将 Antigravity 运行时框架改用作外部智能体循环的裸模型代理，或在多个用户之间共享、汇集或转售个人权益。

## Google Antigravity 支持哪些编程语言和框架？

Google Antigravity 在 Antigravity App、Antigravity CLI、Antigravity IDE 和 [Antigravity IDE 扩展](https://antigravity.google/docs/ide/extensions)中支持任何公开的基于文本的编程语言或框架。支持的语言和框架包括：

*   Angular
*   C
*   C++
*   C#
*   COBOL
*   Dart
*   FORTRAN
*   Go
*   Java
*   JavaScript
*   Kotlin
*   Node
*   PHP
*   PL/I
*   Python
*   React
*   Ruby
*   Rust
*   Spring
*   SQL 和数据库过程语言，如 PL/SQL 和 T-SQL
*   Swift / Objective-C
*   TypeScript
*   Visual Basic / VB.NET

## Google Antigravity 目前支持工作树（worktrees）吗？

支持，你可以在 Antigravity App 中使用工作树。

## 我的电脑进入休眠时会发生什么？

如果有智能体正在运行，Antigravity 会阻止你的电脑进入休眠。
