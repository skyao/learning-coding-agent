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
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Computer History 在 macOS 版 ChatGPT 桌面应用中对 Pro、Business 和 Enterprise 用户默认关闭，Pro 用户可自行开启，Business/Enterprise 需管理员先授权成员才能开启，且依赖 Memories、不支持 API key 或 Amazon Bedrock。该功能把用户跨应用和网站的活动转化为记忆和时间线，供 ChatGPT 与 Codex 引用，用于接续工作、查找近期工作、理解工作模式，并把重复流程转化为 skills 或 automations。它取代 Chronicle 研究预览但属于重建系统，使用交互事件和 macOS 辅助功能可获取的文本等上下文生成可审阅、可删除的摘要，不包含截图、不录制音频，也不包含隐私模式浏览活动。用户可控制哪些应用和网站参与、在菜单栏暂停或恢复采集、查看或清除历史；临时事件文件在 Mac 上最多保留 48 小时，生成的纯文本 Markdown 记忆文件位于 `$CODEX_HOME/memories/extensions/skysight/`（通常为 `~/.codex/memories/extensions/skysight/`）。OpenAI 表示会在服务器上处理临时事件文件以生成记忆，处理后不保留（法律要求除外）且不用于训练，页面还提示了提示注入风险和 token 用量。

**保留理由**：官方对 Computer History 取代 Chronicle 后的数据来源、本地存储路径与保留时间、权限层级和隐私边界的说明，记录了 ChatGPT/Codex 跨应用活动记忆的产品形态。
