---
title: "Codex 文档：定价"
linkTitle: "定价"
date: 2026-12-04
originalTitle: "Pricing"
sourceUrl: "https://learn.chatgpt.com/docs/pricing"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [开放与价格, 商业与规模]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增 ChatGPT 与 Codex 共享 usage allowance 的说明（Instant 文本回复不计入）；模型列表与费率加入 GPT-6.3 Astra，价格表与速度倍率更新，Business 的 Fast 在 2026-12-31 前按 Standard 费率，音频与视频按输入 token 计费，USD 用量计费加入 GPT-6.3 Astra；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面开头新增说明：若 Plus、Pro 或 Business 套餐在 ChatGPT 与 Codex 之间共享额度，Instant 的文本回复不计入，而 ChatGPT 切换到更高推理或生成图片时该步骤计入。模型选项加入 GPT-6.3 Astra，Plus 每五小时本地消息数估计为 18-150；个人档为 Free $0、Go $8、Plus $20、Pro 从 $100（另有 $200、$500 档）每月，Business 为每用户每月 $20（年付，月付 $25）。Fast 速度倍率表加入 GPT-6.3 Astra（2x，GPT-6.2 Astra/Sol 也为 2x），Ultrafast 下 GPT-6.2 Astra/Sol 的包含额度为 6x、credits/PAYG 在 2027-02-28 前按 3x、2027-03-01 起按 6x，GPT-6 Astra 与 GPT-6.1 Sol 为 8x / 6x；ChatGPT Business 的 Fast 在 2026-12-31 前沿用 Standard 费率。Token 费率表中 GPT-6.3 Astra 每百万输入 token 为 200 credits、缓存输入 10 credits、输出 1,000 credits；USD 计费下 GPT-6.3 Astra 与 GPT-6.2 Astra 每百万输入 $8、缓存输入 $0.40、输出 $40，GPT-6.2 Sol 为 $2/$0.10/$10。页面仍保留各套餐的常见问题、功能可用性矩阵，以及音频与视频按输入 token 计费等细节。

**保留理由**：更新了 2026-12 时点共享用量、GPT-6.3 Astra、Fast/Ultrafast 速度倍率和 token/USD 价格的官方记录，补全了旧摘要没有的新模型与 2027 年计费时间点。

---

定价

如果你的 Plus、Pro 或 Business 套餐在 ChatGPT 与 Codex 之间共享用量额度，Instant 上的文本回复不计入其中。如果 ChatGPT 切换到更高的推理强度或生成图片，即使你是从 Instant 开始的，该步骤也会计入。请在 **Settings** > **Usage** 中查看剩余额度和重置时间。

- **包含的用量**：你的 ChatGPT 套餐包含一定的用量额度。见
  [套餐选项](#pricing-options)和[包含的用量](#included-usage)。
- **Credits 与按用量付费**：符合条件的套餐可以用 credits 或按美元计费的用量（USD usage-based billing）扩展用量。见 [token 费率](#token-rates)和
  [速度倍率](#speed-multipliers)。
- **API 密钥计费**：API 密钥会话使用单独的 [API 定价](https://developers.openai.com/api/docs/pricing)，
  而不动用你的 ChatGPT 额度。API 价格无法用来估算包含的任务数。

## 套餐选项

<ContentSwitcher
  id="codex-pricing-plans"
  initialValue="individual"
  options={[
    {
      label: "个人",
      value: "individual",
    },
    {
      label: "Business / Enterprise",
      value: "business-enterprise",
    },
  ]}
>
  

    

      <PricingCard
        name="Free"
        subtitle="在快速编码任务上体验 Codex 的能力。"
        price="$0"
        interval="/month"
        ctaLabel="获取 Free"
        ctaHref="https://chatgpt.com/plans/free/"
      >
        - 桌面应用中以 Standard 速度使用 GPT-6 Luna，以实际推送为准
      </PricingCard>
      <PricingCard
        name="Go"
        subtitle="用 Codex 处理轻量的编码任务。"
        price="$8"
        interval="/month"
        ctaLabel="获取 Go"
        ctaHref="https://chatgpt.com/plans/go"
      >
        - 桌面应用中以 Standard 速度使用 GPT-6 Luna，以实际推送为准
      </PricingCard>
      <PricingCard
        name="Plus"
        subtitle="支撑每周几次专注的编码会话。"
        price="$20"
        interval="/month"
        ctaLabel="获取 Plus"
        ctaHref="https://chatgpt.com/explore/plus?utm_internal_source=openai_developers_codex"
      >

        - 在网页、CLI、IDE 扩展和 iOS 上使用 Codex
        - 云端集成，例如自动代码评审和 Slack
          集成
        - [模型选项](#feature-availability)包括 GPT-6.3 Astra、
          GPT-6.2 Sol 和 GPT-6 Luna
        - 用 [ChatGPT credits](#credits-overview)灵活扩展用量
        - 随 Plus 套餐提供的其他 [ChatGPT 功能](https://chatgpt.com/pricing)

      </PricingCard>
      <PricingCard
        name="Pro"
        subtitle="选择适合你用量的 Pro 套餐。"
        priceEyebrow="起价"
        price="$100"
        interval="/month"
        ctaLabel="获取 Pro"
        ctaHref="https://chatgpt.com/explore/pro?utm_internal_source=openai_developers_codex"
        highlight="包含 Plus 的一切，以及："
        footnoteLabel="比较各 Pro 套餐与使用限额。"
        footnoteHref="https://help.openai.com/en/articles/9793128-about-chatgpt-pro-plans"
      >

        - 每月 $100、$200 或 $500 USD 的套餐
        - [Ultrafast](https://learn.chatgpt.com/docs/agent-configuration/speed#ultrafast-mode)（在符合条件的档位上）
        - 随 Pro 套餐提供的其他 [ChatGPT 功能](https://chatgpt.com/pricing)

      </PricingCard>
      <PricingCard
        name="API Key"
        subtitle="适合 CI 等共享环境中的自动化。"
        price=""
        interval=""
        ctaLabel="了解更多"
        ctaHref="/codex/auth"
        highlight=""
      >

        - 在 CLI、SDK 或 IDE 扩展中使用 Codex
        - 没有云端功能（GitHub 代码评审、Slack 等）
        - 模型可用性取决于你的密钥可用的 API 模型
        - 按 [API 定价](https://developers.openai.com/api/docs/pricing)为 Codex 用量付费

      </PricingCard>
    

  

  

    

      <PricingCard
        name="Business"
        subtitle="把 Codex 带入你的初创公司或成长中的企业。"
        price="$20"
        interval="/ user / month*"
        ctaLabel="获取 Business"
        ctaHref="https://chatgpt.com/team-sign-up"
        footnoteLabel="*2 名及以上用户，按年计费。按月计费时为每用户每月 $25。"
      >

        - 在桌面和手机应用中使用 ChatGPT 和 Codex
        - 更大的虚拟机，更快运行云端对话
        - 用 [ChatGPT credits](#credits-overview)灵活扩展用量
        - 安全、专属的工作区，带有必要的管理控制、SAML SSO
          和 MFA
        - 默认不用你的业务数据训练。[了解
          更多](https://openai.com/business-data/)
        - 随 Business 套餐提供的其他 [ChatGPT 功能](https://chatgpt.com/pricing)

      </PricingCard>
      <PricingCard
        name="Enterprise & Edu"
        subtitle="以企业级功能为整个组织开通 Codex。"
        interval=""
        ctaLabel="联系销售"
        ctaHref="https://chatgpt.com/contact-sales?utm_internal_source=openai_developers_codex"
        highlight="包含 Business 的一切，以及："
      >

        - 优先处理请求
        - 企业级的安全与控制，包括 SCIM、EKM、用户
          分析、域名验证和基于角色的访问控制
          （[RBAC](https://help.openai.com/en/articles/11750701-rbac)）
        - 通过 [Compliance
          API](https://chatgpt.com/public/admin/api-reference#tag/Codex%20Tasks) 提供审计日志和用量监控
        - 数据保留和数据驻留控制
        - 随 Enterprise 套餐提供的其他 [ChatGPT 功能](https://chatgpt.com/pricing)

      </PricingCard>
    

    

      <PricingCard
        class="codex-pricing-card--span-two"
        name="API Key"
        subtitle="适合 CI 等共享环境中的自动化。"
        price=""
        interval=""
        ctaLabel="了解更多"
        ctaHref="/codex/auth"
        highlight=""
      >

        - 在 CLI、SDK 或 IDE 扩展中使用 Codex
        - 没有云端功能（GitHub 代码评审、Slack 等）
        - 模型可用性取决于你的密钥可用的 API 模型
        - 按 [API 定价](https://developers.openai.com/api/docs/pricing)为 Codex 用量付费

      </PricingCard>
    

  

</ContentSwitcher>

## 包含的用量

<a id="what-are-the-usage-limits-for-my-plan"></a>

你能发送的消息数取决于所用的模型、任务的大小与
复杂程度，以及你是在本地还是云端运行任务。
小脚本或例行函数可能只消耗额度的一小部分，
而更大的项目、长时间运行的任务，或需要
智能体保持更多上下文的延长会话，每条消息的消耗会显著更多。

看起来相似的任务也可能消耗不同数量的额度。模型
选择、上下文、推理、工具使用、检索和缓存都会影响用量，
所以仅凭提示词长度并不是可靠的估算依据。

比较 [GPT-6.3 Astra](https://learn.chatgpt.com/docs/models?surface=app#app-gpt-63-astra) 和
[GPT-6.2 Sol](https://learn.chatgpt.com/docs/models#app-gpt-62-sol)，或查看[全部模型](https://learn.chatgpt.com/docs/models)。

下面的估计值给出 Plus 和
标准 Business 每个五小时时段的本地消息数。Pro 套餐目前没有五小时限制。云端任务
可能比本地消息消耗更多额度。用量取决于模型
和任务。这些估计值不是固定的消息上限；请查看你的
[用量面板](#where-can-i-see-my-current-usage-limits)了解当前限额
和重置时间。

<TableWrapper class="w-full">
  <thead class="whitespace-nowrap">
    <tr>
      <th scope="col">模型</th>
      <th scope="col" style="text-align:center">
        Plus
      </th>
      <th scope="col" style="text-align:center">
        标准 Business
      </th>
    </tr>
  </thead>
  <tbody class="whitespace-nowrap">
    <tr>
      <td>GPT-6.3 Astra</td>
      <td style="text-align:center">18-150</td>
      <td style="text-align:center">18-150</td>
    </tr>
    <tr>
      <td>GPT-6.2 Astra</td>
      <td style="text-align:center">6-50</td>
      <td style="text-align:center">6-50</td>
    </tr>
    <tr>
      <td>GPT-6.2 Sol</td>
      <td style="text-align:center">17-180</td>
      <td style="text-align:center">17-180</td>
    </tr>
    <tr>
      <td>GPT-6 Astra</td>
      <td style="text-align:center">5-45</td>
      <td style="text-align:center">5-45</td>
    </tr>
    <tr>
      <td>GPT-6.1 Sol</td>
      <td style="text-align:center">15-160</td>
      <td style="text-align:center">15-160</td>
    </tr>
    <tr>
      <td>GPT-6.1 Terra</td>
      <td style="text-align:center">35-285</td>
      <td style="text-align:center">35-285</td>
    </tr>
    <tr>
      <td>GPT-6 Sol</td>
      <td style="text-align:center">15-150</td>
      <td style="text-align:center">15-150</td>
    </tr>
    <tr>
      <td>GPT-6 Luna</td>
      <td style="text-align:center">350-3,000</td>
      <td style="text-align:center">350-3,000</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="3" style="text-align:center">
        本地消息和云端对话共享你套餐的用量额度。可能还适用
        每周限额。
      </td>
    </tr>
    <tr>
      <td colspan="3" style="text-align:center">
        采用灵活定价的 Enterprise/Edu 用户没有固定的速率限制。
        用量随 [credits](#credits-overview) 规模变化。
      </td>
    </tr>
    <tr>
      <td colspan="3" style="text-align:center">
        未采用灵活定价的 Enterprise 和 Edu 套餐，在大多数功能上与 Plus
        有相同的每席位使用限额。GPT-6.3 Astra 的使用限额在这些套餐上有所不同。
      </td>
    </tr>
  </tfoot>
</TableWrapper>

一旦这些功能的定价生效，使用限额就与其他智能体功能共享。
目前这包括 Plus 和 Pro 上的 [ChatGPT for
Excel](https://help.openai.com/articles/20001063)。

从你的订阅中支取的 GPT-6.1 Sol 用量，在 Codex 或 ChatGPT 中都不收
长上下文附加费。

## 速度倍率

速度倍率是相对于同一模型 Standard 模式的倍数（在适用的前提下）。Credits / PAYG 指购买的 credits 和 Enterprise 按用量付费的
用量。

<ContentSwitcher
  id="codex-pricing-speed"
  initialValue="fast"
  ariaLabel="速度定价"
  options={[
    { label: "Fast", value: "fast" },
    { label: "Ultrafast", value: "ultrafast" },
  ]}
>
  

    

Fast

在 ChatGPT Business 上，Fast 在 2026 年 12 月 31 日之前沿用 Standard 费率。

| 模型                                                                                                                                                           | 包含的用量 | Credits / PAYG |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | -------------- |
| GPT-6.3 Astra                                                                                                                                                   | 2x             | 2x             |
| GPT-6.2 Astra<br />GPT-6.2 Sol                                                    | 2x             | 2x             |
| GPT-6.1 Sol<br />GPT-6.1 Terra                                                    | 2.5x           | 2x             |
| GPT-6 Astra<br />GPT-6 Sol<br />GPT-6 Luna | 2.5x           | 2x             |

  

  

    

Ultrafast

| 模型                                                                                                        | 包含的用量 | Credits / PAYG |
| ------------------------------------------------------------------------------------------------------------ | -------------- | -------------- |
| GPT-6.2 Astra<br />GPT-6.2 Sol | 6x             | 3x\* / 6x      |
| GPT-6 Astra                                                                                                  | 8x             | 6x             |
| GPT-6.1 Sol                                                                                                  | 8x             | 6x             |

\* 对于 GPT-6.2 Astra 和 GPT-6.2 Sol，用购买的 credits 支付的符合条件超额用量，以及符合条件的 Enterprise 按用量付费用量，在 2027 年 2 月 28 日之前按 Standard 费率的 3 倍计算。从 2027 年 3 月 1 日（太平洋时间）起，两者都按 6 倍计算。
包含的用量全程保持为 6 倍。

  

</ContentSwitcher>

请查看你的[用量面板](#where-can-i-see-my-current-usage-limits)了解当前限额和重置时间。关于支持的模型、套餐资格和管理员控制，见[速度](https://learn.chatgpt.com/docs/agent-configuration/speed)。

## Token 费率

<a id="what-are-tokens-and-credits"></a>

Token 是 ChatGPT 读写的小块信息单位。你的
提示词、文件、对话历史、工具结果和 ChatGPT 的应答都
使用 token。

Credits 是用于为基于 credits 的套餐上的符合条件用量付费的单位。
达到包含的限额后，可用的 credits 让你能继续
工作。Credits 的购买价格和适用的折扣取决于你的套餐
或协议。

下面的费率针对 Standard 速度，以每百万输入
token、缓存输入 token 和输出 token 的 credits 计。[进一步了解
token](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)。

GPT-6.2 Sol 和 GPT-6.2 Sol Work 在 Standard 速度下具有相同的 token 费率。

使用 GPT-6.3 Astra 时，音频和视频使用输入 token。对于视频，采样的帧计为图片输入。任何被处理的音频按每秒 20 个输入 token 计费。没有单独的视频费用。

Codex 的 credits 计费不单独收缓存写入费。API 密钥用量遵循
[API 定价](https://developers.openai.com/api/docs/pricing)。

请查看你的[用量面板](#where-can-i-see-my-current-usage-limits)，了解
你套餐的当前限额。

少数 Enterprise 客户应继续使用旧版费率卡，直到我们把你们迁移到新的按 token 计费的方式。更多信息请
[联系 OpenAI
销售](https://chatgpt.com/contact-sales?utm_internal_source=openai_developers_codex)。

  <table>
    <thead>
      <tr>
        <th scope="col">每 1M token 的 credits</th>
        <th scope="col" style="text-align:center">
          输入 token
        </th>
        <th scope="col" style="text-align:center">
          缓存输入 token
        </th>
        <th scope="col" style="text-align:center">
          输出 token
        </th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>GPT-6.3 Astra</td>
        <td style="text-align:center">200 credits</td>
        <td style="text-align:center">10 credits</td>
        <td style="text-align:center">1,000 credits</td>
      </tr>
      <tr>
        <td>GPT-6.2 Astra</td>
        <td style="text-align:center">200 credits</td>
        <td style="text-align:center">10 credits</td>
        <td style="text-align:center">1,000 credits</td>
      </tr>
      <tr>
        <td>GPT-6 Astra</td>
        <td style="text-align:center">250 credits</td>
        <td style="text-align:center">25 credits</td>
        <td style="text-align:center">1,250 credits</td>
      </tr>
      <tr>
        <td>GPT-6.2 Sol</td>
        <td style="text-align:center">50 credits</td>
        <td style="text-align:center">2.5 credits</td>
        <td style="text-align:center">250 credits</td>
      </tr>
      <tr>
        <td>GPT-6.1 Sol</td>
        <td style="text-align:center">50 credits</td>
        <td style="text-align:center">2.5 credits</td>
        <td style="text-align:center">250 credits</td>
      </tr>
      <tr>
        <td>GPT-6.1 Terra</td>
        <td style="text-align:center">25 credits</td>
        <td style="text-align:center">1.25 credits</td>
        <td style="text-align:center">125 credits</td>
      </tr>
      <tr>
        <td>GPT-6 Sol</td>
        <td style="text-align:center">50 credits</td>
        <td style="text-align:center">5 credits</td>
        <td style="text-align:center">250 credits</td>
      </tr>
      <tr>
        <td>GPT-6 Luna</td>
        <td style="text-align:center">2.5 credits</td>
        <td style="text-align:center">0.25 credits</td>
        <td style="text-align:center">12.5 credits</td>
      </tr>
      <tr>
        <td>GPT-5.6 Sol</td>
        <td style="text-align:center">125 credits</td>
        <td style="text-align:center">12.5 credits</td>
        <td style="text-align:center">750 credits</td>
      </tr>
      <tr>
        <td>Daybreak Blue</td>
        <td style="text-align:center">125 credits</td>
        <td style="text-align:center">12.5 credits</td>
        <td style="text-align:center">750 credits</td>
      </tr>
      <tr>
        <td>Daybreak Red</td>
        <td style="text-align:center">312.5 credits</td>
        <td style="text-align:center">31.25 credits</td>
        <td style="text-align:center">1875 credits</td>
      </tr>
      <tr>
        <td>GPT-5.6 Terra</td>
        <td style="text-align:center">50 credits</td>
        <td style="text-align:center">5 credits</td>
        <td style="text-align:center">300 credits</td>
      </tr>
      <tr>
        <td>GPT-5.6 Luna</td>
        <td style="text-align:center">5 credits</td>
        <td style="text-align:center">0.5 credits</td>
        <td style="text-align:center">30 credits</td>
      </tr>
      <tr>
        <td>GPT-6 Rosalind Research *</td>
        <td style="text-align:center">250 credits</td>
        <td style="text-align:center">25 credits</td>
        <td style="text-align:center">1,250 credits</td>
      </tr>
      <tr>
        <td>GPT-5.5 Rosalind Research</td>
        <td style="text-align:center">125 credits</td>
        <td style="text-align:center">12.5 credits</td>
        <td style="text-align:center">625 credits</td>
      </tr>
      <tr>
        <td>GPT-5.5 Rosalind Discovery</td>
        <td style="text-align:center">125 credits</td>
        <td style="text-align:center">12.5 credits</td>
        <td style="text-align:center">625 credits</td>
      </tr>
      <tr>
        <td>GPT-Image-2 (image)</td>
        <td style="text-align:center">200 credits</td>
        <td style="text-align:center">50 credits</td>
        <td style="text-align:center">750 credits</td>
      </tr>
      <tr>
        <td>GPT-Image-2 (text)</td>
        <td style="text-align:center">125 credits</td>
        <td style="text-align:center">31.25 credits</td>
        <td style="text-align:center">250 credits</td>
      </tr>
    </tbody>
    <tfoot>
      <tr>
        <td colspan="4" style="text-align:center">
          一个使用 GPT-6.2 Sol 的典型 Codex 任务可能消耗 2–15 credits。
        </td>
      </tr>
      <tr>
        <td colspan="4" style="text-align:center">
          对于 Standard 速度下按美元计费的用量，GPT-6.3 Astra 和
          GPT-6.2 Astra 每百万输入 token 各为 $8，每百万
          缓存输入 token 为 $0.40，每百万输出 token 为 $40。GPT-6.2 Sol
          的每百万输入、缓存输入和输出 token
          分别为 $2、$0.10 和 $10。可用性
          和计费细节见[速度](https://learn.chatgpt.com/docs/agent-configuration/speed)。
        </td>
      </tr>
      <tr>
        <td colspan="4" style="text-align:center">
          使用 Daybreak 需要 [Trusted Access for
          Cyber](https://learn.chatgpt.com/docs/cyber-safety#trusted-access-for-cyber) 审批。
          Daybreak Blue 使用 GPT-5.6 Sol 的 credits 费率。Daybreak Red 需要
          单独审批和置备。
        </td>
      </tr>
    </tfoot>
  </table>

\* GPT‑6 Rosalind Research 的促销价格至少持续到 2026 年 12 月 31 日。

GPT-5.6 Sol 针对购买 credits 的促销至少持续到
2026 年 11 月 21 日，现已结束。对于过去的用量，仍适用当时
生效的费率。

[进一步了解 ChatGPT Plus 和
Pro 中的 credits。](https://help.openai.com/en/articles/12642688)

[进一步了解 ChatGPT Business、Enterprise 和
Edu 中的 credits。](https://help.openai.com/en/articles/11487671-flexible-pricing-for-the-enterprise-edu-and-business-plans)

关于 Business 和 Enterprise/Edu 的 credits 计费，请使用[基于 credits 的费率卡](https://help.openai.com/en/articles/11481834-chatgpt-rate-card-business-enterpriseedu-credit-based-pricing)。如果你的 Enterprise 协议规定按美元计费的使用量，请改用 [Enterprise 美元费率卡](https://help.openai.com/en/articles/20001415-chatgpt-rate-card-enterprise-token-based-pricing)和你的协议。工作区管理员还可以查看 [ChatGPT 用量与成本](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-usage-and-cost#understand-tokens-and-credits)。

## 邀请朋友和同事

符合条件的用户可以从应用左下角的个人资料菜单发送 Codex 邀请。在符合条件的个人套餐上选择 **Invite a friend**，或在符合条件的 Business 工作区中选择 **Invite a coworker**，输入收件人的电子邮件地址，然后发送邀请。

邀请对话框会显示当前的奖励、收件人要求、邀请限额，以及你套餐或促销的奖励过期时间。个人和 Business 的推荐计划有各自独立的奖励和资格规则。ChatGPT Enterprise 目前不提供推荐。

Business 的推荐使用单独的共享工作区 credits 奖励；发送邀请前请查看[当前条款](https://help.openai.com/en/articles/20001271)。

## 常见问题

### Sites 收费多少？

Sites 在符合条件的套餐上以公开测试版提供。可用性取决于你所在的地区和工作区设置。

我们计划从 2027 年 1 月 1 日起在应用中显示你的 Sites 托管用量。托管在 2027 年 1 月 31 日之前免费。我们计划从 2027 年 2 月 1 日起，对 Plus、Pro 和 Business 客户超出每月额度的托管用量收费。Enterprise 的计费遵循你组织的协议。

套餐额度、托管费率和每月成本估算见 [Sites 用量与成本](https://learn.chatgpt.com/docs/sites/usage-and-cost)。

### Voice 收费多少？

桌面端的 Voice 使用你现有的 Codex 用量预算，每分钟 $0.05。

GPT-Live 负责管理实时对话。处理你任务的模型按其适用的 token 费率单独计费。Voice 和任务共享你套餐的使用
限额。

对于采用基于 credits 计费的 Business、Edu 和 Enterprise 工作区，桌面语音每分钟花费 1.25 credits。Plus 和 Pro 用户消耗额外 credits 时也适用这一费率。桌面端的 ChatGPT Voice 不能通过 API
密钥使用。

<SkydivePricingDraft />

### 达到使用限额时会发生什么？

如果你在一个 Codex 回合中达到限额，请查看[用量
面板](https://chatgpt.com/codex/settings/usage)了解限额何时重置。如果你用完了 Plus、Pro 或 Business 的共享额度，你仍然可以在 ChatGPT 的 Instant 上开始文本对话。

在 Plus 和 Pro 上，如果你在达到包含限额后继续使用 Codex，符合条件的请求可以自动使用[你已有的
credits](https://help.openai.com/en/articles/12642688)。你也可以购买更多
credits，而无需更改套餐。

采用[灵活
定价](https://help.openai.com/en/articles/11487671-flexible-pricing-for-the-enterprise-edu-and-business-plans)的 Business、Edu 和 Enterprise 套餐可以购买额外的工区 credits 继续工作。

所有用户也可以使用 API 密钥运行额外的本地对话，用量按
[标准 API 费率](https://platform.openai.com/docs/pricing)计费。

<a id="image-generation-usage-limits"></a>

### 图片生成如何计入使用限额？

Codex 内置的图片生成计入与本地消息和云端对话相同的限额。平均而言，生成一张图片消耗的额度是不含图片的相似回合的 3–5 倍，具体取决于图片质量和尺寸。达到包含限额后，你可以在符合条件的套餐上使用
[credits](#credits-overview)。

Free 套餐不包含 Codex 内置的图片生成。你仍然可以在
[ChatGPT 中创建图片](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq)，
但适用单独的限额。

如果你使用 API 密钥运行 Codex，则适用 [API 定价](https://developers.openai.com/api/docs/pricing)，
而不是你的 ChatGPT 限额。

### 在哪里查看我当前的使用限额？

你可以在[用量
面板](https://chatgpt.com/codex/settings/usage)中找到当前限额。如果你想在活动的 Codex CLI 会话中查看剩余限额，可以使用 `/status`。

每一两周查看一次面板，了解你的消耗节奏和剩余
容量。如果用量高于预期，可以考虑更小的模型或
更紧的任务范围是否仍能产生有用的结果。

### 什么算作 Code Review 用量？

Code Review 用量仅在 Codex 通过 GitHub 运行评审时计入，例如当你在拉取请求中标记 `@Codex` 请求评审，或为你的仓库启用自动评审时。在本地或在 GitHub 之外运行的评审计入你的总体使用限额。

### 我能做什么让使用限额维持更久？

上面的本地消息数是估计值；token 表列出每百万 token 的 credits 费率。要让用量额度维持更久，可以试试这些
建议：

- **控制提示词的规模。** 给智能体的指示要精确，
  但去掉不必要的上下文。
- **限制素材来源。** 只提供相关的文件，并尽可能
  缩小来源或日期范围。
- **让输出匹配需求。** 明确受众、格式和长度，把
  必须做的工作与可选的改进分开。
- **减小 AGENTS.md 的规模。** 如果你在较大的项目上工作，
  可以通过[在仓库中嵌套 AGENTS.md
  ](https://learn.chatgpt.com/docs/agent-configuration/agents-md#layer-project-instructions)来控制注入多少上下文。
- **限制使用的 MCP 服务器数量。** 每个
  [MCP](https://learn.chatgpt.com/docs/extend/mcp) 服务器都会给你的消息增加更多上下文，消耗更多
  你的限额。不需要时请禁用 MCP 服务器。

关于如何选择和界定任务，见[高效使用
ChatGPT](https://learn.chatgpt.com/docs/prompting#use-work-efficiently)。

## 功能可用性

GPT-6.3 Astra 和 GPT-6.2 Sol 在 Plus、Pro、Business、Enterprise 和 Edu 上可用，覆盖网页、手机和桌面的 ChatGPT，以及 Codex 应用和 CLI。随着 GPT-6.3 Astra 推出，请查看模型选择器，或在 Codex CLI 中使用 `/model` 查看你可以使用哪些模型。

在受管工作区中，访问取决于[工作区模型设置](https://learn.chatgpt.com/docs/enterprise/workspace-model-availability)。
API 密钥的访问遵循 [API 模型可用性](https://developers.openai.com/api/docs/models)。

[GPT-6.1 Terra](https://learn.chatgpt.com/docs/models?surface=app#app-gpt-61-terra) 在 Plus、Pro、Business、Enterprise 和 Edu 套餐的 ChatGPT 和 Codex 中可用于支持的任务。它不支持
阿联酋（UAE）推理驻留。你可以选择的模型取决于你的工作区和管理员控制。

<CodexPlanFeatureMatrix
  data={{
    plans: [
      { id: "plus", shortLabel: "Plus", label: "ChatGPT Plus" },
      { id: "pro", shortLabel: "Pro", label: "ChatGPT Pro" },
      {
        id: "business",
        shortLabel: "Business",
        label: "ChatGPT Business",
      },
      {
        id: "enterprise",
        shortLabel: "Enterprise",
        label: "Enterprise / Education",
      },
      { id: "api", shortLabel: "API Key", label: "API Key" },
    ],
    sections: [
      {
        title: "访问与使用界面",
        features: [
          {
            name: "Codex 云端",
            href: "/codex/cloud",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "网页版 ChatGPT 中的多步任务",
            href: "/codex/use-chatgpt-for-work",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "用于本地对话的 ChatGPT 桌面应用",
            href: "/codex/app",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "Codex CLI",
            href: "/codex/cli",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "IDE 扩展",
            href: "/codex/ide",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "Codex SDK、`codex exec` 与可脚本化工作流",
            shortName: "Codex SDK 与脚本化",
            href: "/codex/codex-sdk",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "用于受信自动化的 Codex 访问令牌",
            shortName: "自动化访问令牌",
            href: "/codex/enterprise/access-tokens",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "ChatGPT for Excel",
            href: "https://help.openai.com/articles/20001063",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
        ],
      },
      {
        title: "模型与多模态",
        features: [
          {
            name: "GPT-6.3 Astra 和 GPT-6.2 Sol",
            href: "/codex/models",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "GPT-6.1 Terra",
            href: "/codex/models?surface=app#app-gpt-61-terra",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "GPT-6 Sol 和 Luna",
            href: "/codex/models",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "Fast 模式",
            href: "/codex/agent-configuration/speed",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "Ultrafast（符合条件的 Pro、Enterprise 和 Edu 套餐）",
            href: "/codex/agent-configuration/speed#ultrafast-mode",
            availability: {
              plus: "unavailable",
              pro: "available",
              business: "unavailable",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "图片生成与编辑",
            href: "/codex/image-generation?surface=app",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "语音听写",
            href: "/codex/prompting#use-voice-dictation",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "ChatGPT Voice",
            href: "/codex/features/voice",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "网页搜索",
            href: "/codex/web-search?surface=app",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
        ],
      },
      {
        title: "本地功能",
        features: [
          {
            name: "Composer 预测（beta）",
            href: "/codex/features/composer-predictions",
            availability: {
              plus: "unavailable",
              pro: "limited",
              business: "unavailable",
              enterprise: "unavailable",
              api: "unavailable",
            },
          },
          {
            name: "用 `/review` 做本地代码评审",
            shortName: "本地代码评审",
            href: "/codex/prompting#do-a-local-code-review",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "审批请求的自动评审",
            href: "/codex/sandboxing/auto-review",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "沙箱与权限控制",
            href: "/codex/permissions",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "项目与独立的定时任务",
            shortName: "定时任务",
            href: "/codex/automations",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "定时任务",
            href: "/codex/automations",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "工作树与内置 Git 工具",
            shortName: "内置 Git 工具",
            href: "/codex/environments/git-worktrees",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "本地环境与可重复动作",
            shortName: "可重复动作",
            href: "/codex/environments/local-environment",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "Appshots",
            href: "/codex/appshots",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "unavailable",
              api: "available",
            },
          },
        ],
      },
      {
        title: "浏览器与远程控制",
        features: [
          {
            name: "内置浏览器预览与评论",
            shortName: "内置浏览器",
            href: "/codex/browser?surface=app",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "浏览器中的 Computer Use",
            href: "/codex/browser?surface=app#app-computer-use-in-the-browser",
            availability: {
              plus: "limited",
              pro: "limited",
              business: "limited",
              enterprise: "limited",
              api: "limited",
            },
          },
          {
            name: "在 Chrome 中使用 ChatGPT",
            shortName: "Chrome 浏览器控制",
            href: "/codex/chrome-extension",
            availability: {
              plus: "limited",
              pro: "limited",
              business: "limited",
              enterprise: "limited",
              api: "limited",
            },
          },
          {
            name: "Computer Use",
            href: "/codex/computer-use",
            limitedFootnote: "region",
            availability: {
              plus: "limited",
              pro: "limited",
              business: "limited",
              enterprise: "limited",
              api: "limited",
            },
          },
          {
            name: "Record & Replay（macOS）",
            shortName: "Record & Replay",
            href: "/codex/extend/record-and-replay",
            limitedFootnote: "region",
            availability: {
              plus: "limited",
              pro: "limited",
              business: "limited",
              enterprise: "limited",
              api: "limited",
            },
          },
          {
            name: "SSH 远程连接",
            shortName: "SSH 远程",
            href: "/codex/remote-connections#connect-to-an-ssh-host",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "手机远程控制",
            href: "/codex/remote-connections",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "ChatGPT Web 中的浏览器",
            href: "/codex/browser?surface=web",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
        ],
      },
      {
        title: "定制与扩展",
        features: [
          {
            name: "用 `AGENTS.md` 自定义指示",
            shortName: "自定义指示",
            href: "/codex/agent-configuration/agents-md",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "技能（Skills）",
            href: "/codex/build-skills",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "插件",
            href: "/codex/plugins",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "limited",
            },
            limitedFootnote: "plugins",
          },
          {
            name: "插件共享",
            href: "https://developers.openai.com/plugins/build/plugins#share-a-local-plugin-with-your-workspace",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "连接器（Connectors）",
            href: "/codex/plugins",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "MCP",
            href: "/codex/extend/mcp",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "子代理与自定义代理",
            shortName: "子代理",
            href: "/codex/agent-configuration/subagents",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "记忆",
            href: "/codex/customization/memories",
            availability: {
              plus: "limited",
              pro: "limited",
              business: "limited",
              enterprise: "limited",
              api: "limited",
            },
          },
          {
            name: "电脑历史（Computer History）",
            href: "/codex/customization/computer-history",
            availability: {
              plus: "unavailable",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
        ],
      },
      {
        title: "云端与集成",
        features: [
          {
            name: "Codex 云端对话",
            shortName: "云端对话",
            href: "/codex/cloud",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "云端环境与安装脚本",
            shortName: "云端环境",
            href: "/codex/environments/cloud-environment",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "云端智能体的互联网访问控制",
            shortName: "互联网控制",
            href: "/codex/cloud/internet-access",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "Sites",
            href: "/codex/sites",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "GitHub 代码评审与自动 PR 评审",
            shortName: "GitHub PR 评审",
            href: "/codex/third-party/github",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "Slack 云端集成",
            shortName: "Slack 集成",
            href: "/codex/third-party/slack",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "Linear 云端集成",
            shortName: "Linear 集成",
            href: "/codex/third-party/linear",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
        ],
      },
      {
        title: "管理、安全与分析",
        features: [
          {
            name: "SAML SSO、MFA 与工作区用户管理",
            shortName: "工作区管理",
            href: "/codex/enterprise/admin-setup",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "`requirements.toml` 托管配置",
            shortName: "`requirements.toml` 配置",
            href: "/codex/enterprise/managed-configuration",
            availability: {
              plus: "available",
              pro: "available",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "云端托管的配置策略",
            shortName: "云端托管策略",
            href: "/codex/enterprise/managed-configuration#cloud-managed-requirements",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "available",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "ChatGPT 工作区 RBAC 与自定义角色",
            shortName: "RBAC 与角色",
            href: "/codex/enterprise/roles-and-workspace-permissions",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "SCIM、EKM 与域名验证",
            shortName: "SCIM、EKM 与域名",
            href: "/codex/enterprise/admin-setup#enterprise-grade-security-and-privacy",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "企业数据保留与驻留控制",
            shortName: "保留与驻留",
            href: "/codex/enterprise/admin-setup#enterprise-grade-security-and-privacy",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "默认不用 API 或业务数据训练",
            shortName: "默认不训练",
            href: "https://openai.com/business-data/",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "available",
              enterprise: "available",
              api: "available",
            },
          },
          {
            name: "分析面板",
            href: "/codex/enterprise/workspace-analytics",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "分析 API",
            href: "/codex/enterprise/analytics-api",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "Compliance API 与审计日志",
            shortName: "合规与审计日志",
            href: "/codex/enterprise/compliance-api",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
          {
            name: "已连接 GitHub 仓库的 Codex Security",
            shortName: "Codex Security",
            href: "/codex/security",
            availability: {
              plus: "unavailable",
              pro: "unavailable",
              business: "unavailable",
              enterprise: "available",
              api: "unavailable",
            },
          },
        ],
      },
    ],
  }}
/>

<div
  id="codex-plan-region-limits"
  className="not-prose mt-3 text-sm text-secondary"
>
  <sup>*</sup> 该功能目前仅限特定地区。请查阅
  各功能的文档，了解地理限制的更多信息。

<div
  id="codex-plan-plugin-limits"
  className="not-prose mt-1 text-sm text-secondary"
>
  <sup>†</sup> 部分第一方插件不可用。
