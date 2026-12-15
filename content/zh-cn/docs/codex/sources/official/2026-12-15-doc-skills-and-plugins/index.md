---
title: "Codex 文档：Skills 与插件"
linkTitle: "Skills 与插件"
date: 2026-12-15
originalTitle: "Skills & Plugins"
sourceUrl: "https://learn.chatgpt.com/docs/skills-and-plugins"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Skills 和 plugins 帮助 ChatGPT 与 Codex 以正确的指令、资源和工具完成可重复工作，减少每次对话重复粘贴相同提示词、模板、要求或流程的需要。Skill 是为特定任务或工作流打包指令与支持资源的可复用工作流，可包含名称和描述、工作流指令以及模板、示例、品牌指南、schema 或已连接工具等资源；ChatGPT 支持用 @ 提及 skill，Codex 支持用 $ 提及，页面给出使用 skill-creator 构建、测试、安装并复用 skill 的步骤。Plugin 是可安装的捆绑包，可包含 skills 和提供工具、可选自定义 ChatGPT UI 的 MCP servers，也可包含面向 Codex 运行时（包括 ChatGPT 和 Codex）的 lifecycle hooks，且 ChatGPT 与 Codex 共享一个通用 plugin 目录。页面建议需要聚焦任务的可复用指令时用 skill，需要可安装且可结合已连接服务或其他工具的包时用 plugin，并链接了 Record & Replay、自定义 GPT 迁移以及插件构建、MCP server 构建和公开提交等指南。

**保留理由**：官方页面集中说明 skills 与 plugins 的定义、组成、调用方式和适用分工，并给出构建、安装、迁移与提交入口。

---

Skills 与插件（Plugins）

Skills（技能）和 plugins（插件）帮助 ChatGPT 与 Codex 借助正确的指令、资源和工具完成可重复的工作。它们减少了在每次对话中粘贴相同提示词、模板、要求或流程的需要。

[观看：ChatGPT 中的插件](https://www.youtube.com/watch?v=pKwRNdDtai0)

- **skill（技能）**为特定任务或工作流打包指令与支持资源。
- **plugin（插件）**是一个可安装的捆绑包，可以包含 skills 和模型上下文协议（Model Context Protocol，MCP）服务器。MCP 服务器提供工具，并可选择性地包含自定义的 ChatGPT UI。插件还可以包含面向 Codex 运行时（包括 ChatGPT 和 Codex）的[生命周期钩子（lifecycle hooks）](https://learn.chatgpt.com/docs/hooks)。

## 使用 skills 完成可重复的工作

Skill 是可复用的工作流，为 ChatGPT 或 Codex 提供针对特定任务的指导。它可以记录你执行重复性工作的现有方式，使这两个产品在该任务出现时都遵循同样的流程。

Skill 可以组合：

- 一个名称和描述，帮助 ChatGPT 和 Codex 识别该 skill 何时适用。
- 工作流指令，定义流程和预期结果。
- 支持资源，例如模板、示例、品牌指南、schema 或已连接的工具。

当好的结果依赖于可重复的方法时，skills 最有用。例如，一个 skill 可以准备每日简报、评审文档、制作演示文稿、应用团队写作规范，或每周从相同的已连接工具中收集信息。

使用 skills 可以提高一致性，让团队最佳实践在工作流中可用，并共享标准流程，而不是依赖未被记录的知识。

当你的请求与其目的匹配时，ChatGPT 和 Codex 可以选择一个 skill。你也可以显式选择一个。ChatGPT 支持 `@` 提及，而 Codex 支持 `$` 提及来调用 skills。

## 构建 skills

你可以先从把一个你已经重复执行的任务转变为面向 ChatGPT 和 Codex 的聚焦操作手册（playbook）开始。适合作为首批 skill 的包括每周更新、活动简报、会议跟进，或任何步骤和格式应保持一致的任务。

要构建一个有用的 skill：

1. **选择一个聚焦的任务。** 记下你通常从哪里开始，例如文件、链接或笔记，以及完成的结果应该是什么样。
2. **描述工作流。** 在 ChatGPT 中，从 `@skill-creator` 开始；在 Codex 中，使用 `$skill-creator`。说明目标、要遵循的步骤、预期格式，以及该 skill 应始终包含或避免的任何内容。有模板或好的示例时一并添加。
3. **审查并试用草稿。** 检查指令，用一个贴近实际的请求测试该 skill，如果结果遗漏了某个步骤或偏离了你想要的格式，就进行修改。
4. **安装并复用。** 一旦该 skill 启用，ChatGPT 或 Codex 就可以在相关请求中使用它，或者你也可以显式选择它。如果你的工作区设置允许，你还可以与队友共享它。

有关构建 skills 的更多细节，见下方我们的专门指南。

[构建 skills](https://learn.chatgpt.com/docs/build-skills)

用 ChatGPT 和 Codex 创建、测试并共享可复用的 skills。

## 使用 plugins 获取工具和共享工作流

插件让可复用的能力更容易安装和共享。一个 plugin 可以将 skills 与 MCP 服务器组合起来，以获取来自 GitHub、Google Drive 或 Slack 等服务的工具和上下文。

ChatGPT 和 Codex 共享同一个通用的 plugin 目录。当你想添加已有工作流而不是自己构建时，可以浏览它。安装 plugin 后，直接描述任务，或者使用你所处界面的调用语法显式选择一个 plugin 或其捆绑的 skill。

[了解如何安装和使用 plugins](https://learn.chatgpt.com/docs/plugins)。

## 在 skill 和 plugin 之间选择

当你需要针对聚焦任务的可复用指令时，使用 skill。当你想要一个可安装的包、能将指令与已连接服务或其他工具组合时，使用 plugin。

要在 ChatGPT 中通过对话构建 plugin，见[构建 plugins](https://learn.chatgpt.com/docs/build-plugins)。

要迁移现有的 custom GPT 工作流？见[将 custom GPT 迁移为 plugins](https://learn.chatgpt.com/docs/migrate-custom-gpts)，了解工作区准备、迁移、测试和共享。

你还可以用 [Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay) 演示工作流，它会将录制内容转变为可复用的 skill。要打包并分发你自己的捆绑包，见[构建 plugins](https://developers.openai.com/plugins/build/plugins)。

如果你的 plugin 需要连接某项服务或提供 MCP 工具，见[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)。当你的 plugin 准备好接受公开评审时，见[提交 plugins](https://developers.openai.com/plugins/deploy/submission)。

关于可复用工作流的更多示例，见 [OpenAI Academy 中的 Using skills](https://openai.com/academy/skills/)。
