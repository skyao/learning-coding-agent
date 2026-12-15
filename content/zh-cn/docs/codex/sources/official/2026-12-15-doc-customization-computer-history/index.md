---
title: "Codex 文档：Computer History（电脑活动历史）"
linkTitle: "Computer History"
date: 2026-12-15
originalTitle: "Computer History"
sourceUrl: "https://learn.chatgpt.com/docs/customization/computer-history"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Computer History 在 macOS 版 ChatGPT 桌面应用中对 Pro、Business 和 Enterprise 用户默认关闭，Pro 用户可自行开启，Business/Enterprise 需管理员先授权成员才能开启，且依赖 Memories、不支持 API key 或 Amazon Bedrock。该功能把用户跨应用和网站的活动转化为记忆和时间线，供 ChatGPT 与 Codex 引用，用于接续工作、查找近期工作、理解工作模式，并把重复流程转化为 skills 或 automations。它取代 Chronicle 研究预览但属于重建系统，使用交互事件和 macOS 辅助功能可获取的文本等上下文生成可审阅、可删除的摘要，不包含截图、不录制音频，也不包含隐私模式浏览活动。用户可控制哪些应用和网站参与、在菜单栏暂停或恢复采集、查看或清除历史；临时事件文件在 Mac 上最多保留 48 小时，生成的纯文本 Markdown 记忆文件位于 `$CODEX_HOME/memories/extensions/skysight/`（通常为 `~/.codex/memories/extensions/skysight/`）。OpenAI 表示会在服务器上处理临时事件文件以生成记忆，处理后不保留（法律要求除外）且不用于训练，页面还提示了提示注入风险和 token 用量。

**保留理由**：官方对 Computer History 取代 Chronicle 后的数据来源、本地存储路径与保留时间、权限层级和隐私边界的说明，记录了 ChatGPT/Codex 跨应用活动记忆的产品形态。

---

电脑活动历史（Computer History）

Computer History 在 macOS 上的 ChatGPT 桌面应用中对 ChatGPT Pro、Business 和 Enterprise 用户**默认关闭**。Pro 用户可以选择开启它。对于 Business 和 Enterprise 工作区，管理员必须明确授予访问权限，然后每个成员才能选择开启它。Computer History 还依赖 [Memories](https://learn.chatgpt.com/docs/customization/memories)，并且在使用 API key 或 Amazon Bedrock 时不可用。它可在受支持的地区使用，包括欧洲经济区（EEA）、瑞士和英国。

Computer History 会把你在各个应用和网站上的活动转化为记忆和时间线，供 ChatGPT 和 Codex 引用。你可以用自然语言询问近期的工作、从上次停下的地方继续、了解你工作方式的模式，并把重复的工作流转化为 skills 或自动化（automations）。

你的历史只会在你选择开启之后才开始记录。你可以控制哪些应用和网站参与，可以从 macOS 菜单栏查看和暂停收集，并可以随时检查或删除你的历史。

Computer History 取代了此前的 Chronicle 研究预览，但它是一个重建的系统，而不只是改名。它使用交互事件，以及通过 macOS 辅助功能可获取的文本和其他上下文，生成你可以审阅和删除的摘要。它不会在你的历史中包含截图，也不会录制音频，隐私模式下的网页浏览活动绝不会被包含。

> 插图：Computer History 时间线，显示活动摘要、参与贡献的应用，以及建议的 skills 和 automations

## Computer History 如何提供帮助

Computer History 提供近期活动作为上下文。当某个文件、Slack 对话、Google Doc 或其他来源更适合该任务时，ChatGPT 和 Codex 可以使用历史来识别该来源，然后直接读取它。

<section class="feature-grid mt-4">

### 从上次停下的地方继续

询问你休息前在做什么，而无需重新拼凑每个打开的应用、文档和下一步。

<ComputerHistoryThreadDemo client:load scenario="resume" />

</section>

<section class="feature-grid inverse">

### 查找近期工作

按你记得的方式提及某个文档、对话或任务。Computer History 可以使用活动时间线来识别你指的是哪个来源。

<ComputerHistoryThreadDemo client:load scenario="find" />

</section>

<section class="feature-grid">

### 复用工作流

当 Computer History 注意到可重复的工作时，时间线条目可以建议一个 skill 或自动化。审阅该建议，然后让 Codex 根据记录的工作流创建它。

<ComputerHistoryThreadDemo client:load scenario="workflow" />

</section>

## Computer History 如何工作

Computer History 从允许的应用和网站创建交互事件流。事件可以包括点击、输入、键盘快捷键、应用切换，以及 macOS 通过其辅助功能系统提供的上下文。Computer History 会定期把这些事件转化为文本摘要和本地记忆文件。

Computer History 不会在你的历史中包含截图，也不会录制麦克风输入或系统音频。隐私模式下的网页浏览活动绝不会被包含。

在 **Settings > Computer history > History** 中，时间线按日期和时间对摘要进行分组。每个条目可以显示：

- 活动的标题和文本摘要。
- 对该摘要有所贡献的应用。
- 当 ChatGPT 识别出可重复的工作时，建议的 skill 或自动化。
- 在 Finder 中显示记忆文件或删除该条目的操作。

选择 **Ask about your history** 开始与 Computer History 对话，或使用如下提示词：

- 「我上次休息前在做什么？」
- 「我今天早些时候找的那份提案文档在哪里可以找到？」
- 「给我一份我今天做过的任务清单及其状态。」
- 「准备一份我昨天所做事情的摘要，用于站会。」

## 权限与访问

Computer History 对工作区访问、个人选择加入、记忆以及包含在你的历史中的应用或网站使用各自独立的控制项：

- **工作区访问：** 在 Business 和 Enterprise 工作区中，Computer History 默认关闭，并且在管理员明确授予访问权限之前不可用。Enterprise 管理员可以在 [**Workspace Settings > Permissions & roles**](https://chatgpt.com/admin/settings)中使用 **Enable Computer History** 来向相应的工作区角色授予访问权限。
- **个人选择加入：** 授予工作区访问权限只是让成员能够选择开启 Computer History。它不会为任何人开启该功能。每个人都必须单独选择加入，包括 ChatGPT Pro 用户。
- **记忆：** Computer History 还依赖 [Memories](https://learn.chatgpt.com/docs/customization/memories)。使用 `/memories` 控制单个对话是否可以使用本地记忆或为以后的记忆做出贡献。
- **应用和网站：** 你的应用和网站权限决定哪些来源可以提供交互事件。你可以只允许特定来源，或排除你不希望包含的应用和网站 URL。

如果你的工作区角色没有访问权限，更改本地设置无法启用 Computer History。

## 开启 Computer History

Computer History 默认关闭。如果你使用 Business 或 Enterprise 工作区，请在开启前请管理员授予你访问权限。管理员的批准不会让你自动选择加入。

1. 打开 macOS 上的 ChatGPT 桌面应用。
2. 在 Settings 中的 **Integrations** 下，选择 **Computer history**。
3. 选择 **Turn on**，并查看隐私、权限和本地存储信息。
4. 如果出现提示，开启 **Memories**。Computer History 需要 Memories，以便跨聊天和任务使用活动上下文。
5. 选择哪些应用和网站可以为你的历史提供内容，然后按照任何 macOS 权限提示操作。

Computer History 不需要屏幕录制（Screen Recording）权限。如果该设置没有出现，请确认你的套餐支持 Computer History，并且如果你的工作区适用，确认工作区管理员已启用它。

## 控制包含的内容

你控制哪些应用和网站会为未来的历史提供内容，以及 Computer History 是否正在主动收集交互事件。

### 选择应用和网站

在 **Settings > Computer history > Permissions** 下，选择 Computer History 可以包含哪些应用和网站：

- **Exclude these apps** 和 **Exclude these websites** 会屏蔽你指定的应用或 URL，同时允许其他受支持的来源。
- **Include only these apps** 和 **Include only these websites** 只允许你明确选择的来源。

你也可以在历史时间线条目中单击某个应用图标，将该应用从未来的历史中排除。你之后可以再次将它包含进来。

隐私模式下的网页浏览活动绝不会被包含。更改应用或网站权限会影响未来的历史。要移除现有条目，请删除或清除它们。

### 暂停、恢复或停止收集

使用 Computer History 设置或 macOS 菜单栏来控制该功能何时收集活动：

- 选择 macOS 菜单栏中的 ChatGPT 图标并展开 Computer History 菜单，查看它捕获哪些活动并访问其控制项。
- 选择 **Pause** 停止收集新的交互事件，或在准备好重新开始时选择 **Resume**。
- 关闭 Computer History 以停止未来的活动收集。

Computer History 可能包含来自通信应用和网站的交互事件。除非事先获得他人的明确同意，否则在与他人的通信期间请将其关闭。考虑暂停它或排除包含敏感健康、财务或个人信息的应用。

当你暂停 Computer History 时，不会收集新的交互事件，但对先前事件正在进行中的摘要可能仍会继续，直到完成。

## 审阅和清除历史

打开 **Settings > Computer history > History** 查看 Computer History 已总结的内容。你可以在 Finder 中显示某个摘要的本地记忆文件、删除单个时间线条目，或清除最近 10 分钟、最近一小时、最近一天或全部历史。macOS 菜单栏还允许你清除最近某个应用的最近会话。

清除历史会删除相关的交互事件以及由它们创建的任何记忆。此操作无法撤销。

## 隐私与本地存储

Computer History 会将交互事件流临时存储在你的 Mac 上，以便 ChatGPT 和 Codex 生成记忆并构建建议的工作流。该事件流可以包括点击和输入等活动，以及通过 macOS 辅助功能可获取的文本和其他上下文。Computer History 不会在你的历史中包含截图，也不会录制麦克风输入或系统音频。隐私模式下的网页浏览活动绝不会被包含。

临时事件文件最多保留 48 小时。生成的记忆文件会保留在你的文件系统上，直到你删除或清除它们，你可以从 History 时间线中显示这些文件。

### Computer History 把我的数据存储在哪里？

Computer History 将交互事件临时保存在你的 Mac 上。事件文件隔离在 ChatGPT 的 [App Group](https://developer.apple.com/documentation/xcode/protecting-local-app-data-using-containers) 内，这会防止其他应用在未经明确许可的情况下访问它们。ChatGPT 和 Codex 会在 48 小时后删除这些事件文件。

Computer History 生成与 Codex 相同类型的本地记忆：你可以读取和修改的纯文本 Markdown 文件。这些文件存储在 `$CODEX_HOME/memories/extensions/skysight/` 下，通常解析为 `~/.codex/memories/extensions/skysight/`。

  <Alert
    client:load
    color="danger"
    variant="soft"
    description="Computer History 文件可能包含敏感信息。它们不会被 Computer History 加密，以你的 macOS 用户身份运行的其他程序可能能够访问它们。保护你的 Mac 账户，并排除你不希望包含的来源。"
  />

### 哪些数据会与 OpenAI 共享？

Computer History 在本地捕获交互事件，然后定期启动一个临时的 Codex 会话，使其可以访问交互事件流，以把你的活动总结为记忆。

OpenAI 在其服务器上处理临时事件文件以生成记忆，这些记忆随后存储在本地你的 Mac 上。OpenAI 在处理后不会保留这些事件文件，除非法律要求，也不会将它们用于训练。

当 ChatGPT 或 Codex 在未来的对话中使用某个记忆时，相关的记忆内容和交互事件可能会作为上下文包含在内。如果你的 [ChatGPT 数据控制](https://help.openai.com/en/articles/7730893-data-controls-faq)允许，这些对话内容可能会被用于改进 OpenAI 模型。记忆也遵循[与其他 Codex 记忆相同的对话级控制](https://learn.chatgpt.com/docs/customization/memories#control-memories-per-chat)。

### 提示注入风险

Computer History 会增加来自应用和网站内容的提示注入（prompt injection）风险。例如，如果你访问一个包含恶意指令的网站，ChatGPT 或 Codex 可能会遵循那些指令。

## Token 用量

Computer History 在总结活动和创建记忆时会使用 token。

## 故障排除

如果 Computer History 可用但无法启动：

1. 确认 **Memories** 已开启。
2. 打开 **Settings > Computer history**，根据显示的状态选择 **Finish setup**、**Resume** 或 **Try again**。
3. 如果该设置仍然不可用，退出并重新打开 ChatGPT 桌面应用。
