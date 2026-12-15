---
title: "Codex 文档：Fast 与 Ultrafast 模式"
linkTitle: "Fast 与 Ultrafast 模式"
date: 2026-12-15
originalTitle: "Fast and Ultrafast modes"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/speed"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [模型, 开放与价格]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：在 ChatGPT 和 Codex 中，Fast 与 Ultrafast 在同一模型上比 Standard 更快生成 token，但会消耗更多套餐额度或 credits。Fast 支持 GPT-6.3 Astra、Codex 中的 GPT-6.2 Sol 和 ChatGPT 中的 GPT-6.2 Sol Work，ChatGPT 登录时 Codex CLI 与 IDE 扩展也可用；Ultrafast 在 GPT-6.2 Astra 及支持的 Sol 版本上最高达到 Standard 的 4.5 倍，GPT-6 Astra 在 Codex 中最高 8 倍。Pro $200 只能用 Codex 的 GPT-6.2 Sol 开启 Ultrafast，Pro $500 两款模型均可用；Enterprise 和 Edu 需相应协议或套餐，且 Ultrafast 是默认关闭的独立权限。Codex CLI 用 `/fast` 或 `/ultrafast` 切换，API key 登录按 API token 费率计费；页面还记录 GPT-5.5 于 2026-10-14 从面向 ChatGPT 登录用户的 Codex 退役。

**保留理由**：官方对 Fast 与 Ultrafast 两种速度模式的适用模型、套餐与工作区权限、CLI 控制和计费边界的完整说明，是此前费率页面之外专门解释速度模式的资料。

---

Fast 与 Ultrafast 模式

> 插图：动态星空图展示 Ultrafast 模式。

在 ChatGPT 和 Codex 中，同一模型下 **Fast** 和 **Ultrafast** 生成 token 的速度比 **Standard** 更快。两者都可能消耗你套餐中更多的额度或 credits。

## 在输入框中选择速度

要在 ChatGPT 中配合 Sol 使用 Fast 或 Ultrafast，请选择滑块上方的模型名称，打开 **Older Models**，然后选择 **GPT-6.2 Sol Work**。ChatGPT 中默认的 **GPT-6.2 Sol** 使用 Standard 速度。如果你的工作区只给你 **Work Local** 访问权限，那么滑块上的 Sol 设置已经使用 GPT-6.2 Sol Work。

在网页端 ChatGPT 或 Codex 桌面应用中，打开输入框里的模型或推理强度（effort）选择器。你看到的速度选项取决于你的套餐和权限。

- 如果 **Ultrafast** 对你可用，选择闪电图标打开速度菜单，然后选择一种速度。
- 如果你的选项只有 **Standard** 和 **Fast**，选择闪电图标会立即在两者之间切换。

在高级选择器中，选择 **Speed**。在移动端 ChatGPT 中，打开模型选择器并使用速度设置。

> 插图：带有 Standard、Fast 和 Ultrafast 的 GPT-6.2 Astra 速度选择器。

## Fast 模式

Fast 模式可用于 GPT-6.3 Astra、Codex 中的 GPT-6.2 Sol 以及 ChatGPT 中的 GPT-6.2 Sol Work。有关受支持模型的完整列表及其用量倍率，请参阅 [Fast 定价](https://learn.chatgpt.com/docs/pricing?codex-pricing-speed=fast#speed-multipliers)。

使用 ChatGPT 登录时，你也可以在 Codex CLI 和 IDE 扩展中使用 Fast。

<a
  id="astra-ultrafast"
  className="block scroll-mt-[var(--docs-scroll-offset)]"
></a>

## Ultrafast 模式

<a
  id="gpt-62-speed-options"
  className="block scroll-mt-[var(--docs-scroll-offset)]"
></a>

在 GPT-6.2 Astra 和受支持的 GPT-6.2 Sol 版本上，Ultrafast 生成 token 的速度最高可达同一模型 Standard 的 4.5 倍。对于 Sol，在 ChatGPT 中使用 **GPT-6.2 Sol Work**，或在 Codex 中使用 **GPT-6.2 Sol**。在 ChatGPT 或 Codex 应用的[输入框](#choose-a-speed-in-the-composer)中选择 Ultrafast，或使用 [Codex CLI](#codex-cli-controls)。

- **Pro。** 在 Pro $200 上，Ultrafast 仅适用于 Codex 中的 GPT-6.2 Sol。在 Pro $500 上，两种模型都可用。Ultrafast 先使用你套餐包含的额度，然后使用任何可用的 credits。[比较 ChatGPT Pro 档位](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)。
- **Enterprise 和 Edu。** 在符合条件的工作区中，两种模型都支持 Ultrafast。如果你没有看到它，请让你的工作区所有者检查[模型访问权限和 Ultrafast 权限](#ultrafast-plan-and-workspace-requirements)。

用量取决于你的套餐和你选择的速度。有关包含的用量、购买的 credits 和符合条件的按量付费费率，请参阅 [Ultrafast 定价](https://learn.chatgpt.com/docs/pricing?codex-pricing-speed=ultrafast#speed-multipliers)。

GPT-6 Astra 和 GPT-6.1 Sol 在 Pro $500 以及符合条件的 Enterprise 和 Edu 套餐上也支持 Ultrafast。在 Codex 中，GPT-6 Astra 使用 Ultrafast 时生成 token 的速度最高可达其 Standard 的八倍。

<a id="availability-and-billing-details"></a>

### Ultrafast 套餐和工作区要求

Enterprise 工作区需要基于 credit 或基于美元用量的协议。Edu 工作区需要基于 credit 的套餐。

工作区所有者必须启用[他们希望成员使用的 GPT-6.2 模型](https://learn.chatgpt.com/docs/enterprise/workspace-model-availability#gpt-62-astra-and-gpt-62-sol-in-enterprise-and-edu)。Ultrafast 是单独的权限，默认关闭。所有者可以在[工作区权限](https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions)中为选定用户或整个工作区启用它。[按用户支出的控制](https://learn.chatgpt.com/docs/enterprise/usage-limits)适用。

对于 GPT-6.2 Astra、GPT-6.2 Sol 和 GPT-6 Astra，Ultrafast 仅支持推理数据在美国驻留（inference residency）。对于 GPT-6.1 Sol，它还支持欧洲（EEA 和瑞士）。

## Codex CLI 控制

在 CLI 中，输入 `/` 查看你的模型可用的命令。使用 `/fast` 或 `/ultrafast` 选择速度。再次输入当前生效的命令可回到 Standard。CLI 会保存你的选择。要在页脚显示 Fast 模式，请使用 `/statusline`。

## API 计费

当你使用 API key 登录 Codex 时，你按 API token 费率付费。ChatGPT credit 倍率仅在用 ChatGPT 登录时适用。有关受支持的模型、请求配置和定价，请参阅 [API 中的 Ultrafast 模式](https://developers.openai.com/api/docs/guides/ultrafast-mode)。

## 退役与迁移

[GPT-5.5 已从 Codex 退役](https://learn.chatgpt.com/docs/models#gpt-55-retirement)，适用于使用 ChatGPT 登录的用户，时间为 2026 年 10 月 14 日 PDT 中午（UTC 19:00）。
