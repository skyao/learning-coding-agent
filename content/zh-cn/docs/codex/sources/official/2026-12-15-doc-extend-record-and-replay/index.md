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
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Record & Replay 在 macOS 上可用，要求 Computer Use 可用并已开启；它让用户在 Mac 上演示一个工作流并转化为可复用的 skill，适合重复性、依赖个人偏好或演示比文字描述更容易的流程。示例包括报销、预订车位、创建配置正确的问题、发布视频或下载周期性报告，生成的 skill 之后可配合 Computer Use、浏览器操作或已连接插件使用。开始方式是在 ChatGPT 桌面应用打开 **Plugins**，在 **+** 菜单选择 **Record a skill**，审阅并提交建议提示词，批准录制后执行工作流并在菜单栏、浮层或对话中停止；停止后 ChatGPT 或 Codex 会检查捕获的流程并起草 skill，说明何时使用、需要哪些输入、执行步骤及如何验证结果。若组织用 `requirements.toml` 管理 Codex，`[features].computer_use = false` 会同时禁用 Computer Use 和 Record & Replay。

**保留理由**：官方对 Record & Replay 入口、录制与回放流程、适用场景和组织级开关的说明，补充了通过演示生成 skill 的一手路径。
