---
title: "在 VS Code 里询问终端与打开的文件标签"
linkTitle: "VS Code 读取终端"
date: 2026-12-13
originalTitle: "Ask about your VS Code terminal"
sourceUrl: "https://claude.com/changelog/vs-code-reads-terminal-and-tabs"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 功能更新]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾「Earlier updates」列表。原文存为 original.md，头图已下载到 images/。

**内容摘要**：在 VS Code 扩展中，Claude 现在可以读取最近在集成终端里运行过的命令及其输出，以及当前在标签页中打开的文件。用户可以在聊天面板里直接问「为什么我的构建失败」，不必把错误复制进提示词。Auto（默认）、Plan 或 Bypass 权限模式下，Claude 可能不先询问就查询；Manual 或 Accept edits 模式下会先询问。用权限规则可以让每次查询都先审批，也可以关掉对最近终端命令、打开标签页或两者的访问。第三方 provider 或关闭 telemetry 等部分设置下不可用。

**保留理由**：记录 IDE 扩展新增的终端输出与打开标签页上下文读取，以及不同权限模式下的审批行为和可关闭的粒度。
