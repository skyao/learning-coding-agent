---
title: "Codex 文档：插件"
linkTitle: "插件"
date: 2026-12-04
originalTitle: "Plugins"
sourceUrl: "https://learn.chatgpt.com/docs/plugins"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 产品形态]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增「Check a plugin in an existing Codex Cloud chat」小节（在 Cloud 会话中检查插件，Cloud 与本地共享公共插件目录，Cloud 无法访问仅本机安装的插件），加入 Capture 说明与 ChatGPT Work 改为 ChatGPT 的措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面新增 **Check a plugin in an existing Codex Cloud chat** 一节：可在当前对话中问 Codex「Which plugin tools are available here?」或针对具体任务提问，例如“Can you search Google Drive in this chat? Don't run a search.”。本地与 Cloud 对话共享公开插件目录，Codex Cloud 可使用在当前工作区为账户安装并启用的受支持插件；若缺少工具，可在同一工作区的 **Plugins** 标签查看 **Installed** 或工作区标签、安装并在提示时连接服务，再在同一对话重试或新建 Cloud 对话。页面提醒桌面云对话也不能让云环境访问仅安装在本机的插件、本地文件、凭证或桌面工具，并列出检查插件启用、管理员控制、连接账户权限和云环境权限的排查项。概述中还加入 Capture 示例，并保留插件四类组成、通用插件目录、Apple Messages、API key 可用性、卸载和构建插件等原有内容。

**保留理由**：新增 Codex Cloud 对话中检查、安装和排查插件工具的官方步骤，并补充 Capture 插件示例。
