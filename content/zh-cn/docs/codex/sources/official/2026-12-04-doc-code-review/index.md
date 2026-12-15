---
title: "Codex 文档：代码评审"
linkTitle: "代码评审"
date: 2026-12-04
originalTitle: "Code review"
sourceUrl: "https://learn.chatgpt.com/docs/code-review"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 产品形态]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增「Show a visual change with Capture」小节（安装 Capture 插件，在 Codex 中录制演示视频或截图并附到 PR），另有 ChatGPT Work 改为 ChatGPT 的措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面在 PR 评审部分新增 **Show a visual change with Capture**：从 **Plugins** 安装 Capture 后，可在 Codex 对话中描述项目变更并请求一段短视频或截图；也可从新建的 GitHub pull request 的 **Summary** 中选择 **Record a demo**，Codex 会安装 Capture 并开始新对话录制草稿视频。页面给出 `@Capture` 示例提示词，并提醒分享前检查视频或截图中的隐私内容，若在 pull request 中可让 Codex 将其添加进去。其余内容保持原有说明：Code Review 插件展示 PR 描述、变更文件、评论和检查，支持 GitHub 与 GitLab merge request，提供自动云端评审与本地 `/review`，评审面板支持行内评论以及按 diff、文件或 hunk 暂存、取消暂存或还原。

**保留理由**：新增 Capture 可视演示的官方入口与工作流，补充了代码评审中视频或截图辅助说明变更的能力。
