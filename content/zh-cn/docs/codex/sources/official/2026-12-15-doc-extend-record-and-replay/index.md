---
title: "Codex 文档：Record & Replay（录制并回放）"
linkTitle: "Record & Replay"
date: 2026-12-15
originalTitle: "Record & Replay"
sourceUrl: "https://learn.chatgpt.com/docs/extend/record-and-replay"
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

**内容摘要**：Record & Replay 在 macOS 上可用，要求 Computer Use 可用并已开启；它让用户在 Mac 上演示一个工作流并转化为可复用的 skill，适合重复性、依赖个人偏好或演示比文字描述更容易的流程。示例包括报销、预订车位、创建配置正确的问题、发布视频或下载周期性报告，生成的 skill 之后可配合 Computer Use、浏览器操作或已连接插件使用。开始方式是在 ChatGPT 桌面应用打开 **Plugins**，在 **+** 菜单选择 **Record a skill**，审阅并提交建议提示词，批准录制后执行工作流并在菜单栏、浮层或对话中停止；停止后 ChatGPT 或 Codex 会检查捕获的流程并起草 skill，说明何时使用、需要哪些输入、执行步骤及如何验证结果。若组织用 `requirements.toml` 管理 Codex，`[features].computer_use = false` 会同时禁用 Computer Use 和 Record & Replay。

**保留理由**：官方对 Record & Replay 入口、录制与回放流程、适用场景和组织级开关的说明，补充了通过演示生成 skill 的一手路径。

---

录制并回放（Record & Replay）

Record & Replay 在 macOS 上可用。Computer Use 也必须可用并已启用。

Record & Replay 让你在 Mac 上演示一个工作流，并把它转化为可复用的 skill。当工作流是重复性的、取决于你的偏好，或者演示比在提示词中描述更容易时，使用它。

例如，你可以录制你如何报销费用、预订停车位、创建一个配置正确的问题、发布视频或下载周期性报告。ChatGPT 或 Codex 可以把这一模式打包成一个 skill，之后你可以配合 Computer Use、浏览器操作、已连接的插件或它们的组合再次使用。

## 开始之前

选择一个你已经知道如何完成的工作流。当步骤稳定且成功标准清晰时，Record & Replay 效果最好。

## 开始录制

<WorkflowSteps>

1. 在 ChatGPT 桌面应用中打开 **Plugins**。
2. 打开 **+** 菜单。
3. 选择 **Record a skill**。
4. 查看建议的提示词，添加任何有用的上下文，然后提交。
5. 当对话请求允许录制你的操作时，在准备好演示工作流后批准该请求。
6. 在你的 Mac 上执行该工作流。
7. 完成后，从菜单栏或浮层停止录制，或者告诉对话你已经完成。

</WorkflowSteps>

在录制期间，ChatGPT 或 Codex 会观察学习该工作流所需的操作和窗口内容。录制会持续到你停止它。让录制聚焦于你希望该 skill 教授的任务。

停止录制后，ChatGPT 或 Codex 会检查捕获的工作流并起草一个 skill。该 skill 会说明何时使用该工作流、需要哪些输入、遵循哪些步骤以及如何验证结果。你也可以要求进一步改进。

## 回放工作流

开始一个新的 ChatGPT 或 Codex 对话，并让它使用生成的 skill。给它这次不同的值，例如要上传的文件、要创建的问题，或报告的日期范围。

产品会把该 skill 作为任务的可复用上下文。然后它可以用当前环境中可用的工具完成该工作流，包括 Computer Use、浏览器操作和已安装的插件。

## 获得更好录制效果的建议

- 让演示简短且完整。
- 在开始录制前，说明你的目标以及在不同 skill 使用中可能变化的具体输入。
- 使用真实输入，但避免秘密和敏感数据。
- 录制后完善 skill，指出重要的隐藏偏好，例如命名约定、字段默认值或决策点。
- 工作流完成后就停止录制，而不是继续录下无关的清理工作。

## 何时构建另一个插件

Record & Replay 是从演示的工作流创建 skill 的一种快速方式。如果你想在团队中分发一个独立的稳定包、捆绑多个 skills、包含 connectors、添加 MCP 服务器或管理安装元数据，请把该工作流打包成它自己的插件。请参阅[构建插件](https://developers.openai.com/plugins/build/plugins)。

## 故障排除

### 我看不到 Record & Replay

如果你的组织使用 `requirements.toml` 管理 Codex，`[features].computer_use` 要求也控制 Record & Replay。设置 `computer_use = false` 会使这两个功能都不可用。
