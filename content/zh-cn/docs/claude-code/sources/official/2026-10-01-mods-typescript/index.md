---
title: "用 mods 定制 Claude Code"
linkTitle: "Mods：TypeScript 扩展"
date: 2026-10-01
originalTitle: "Customize Claude Code with mods"
sourceUrl: "https://claude.com/resources/articles/claude-code-mods"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 发布, 安全]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：mods 是改变 Claude Code 行为的小型 TypeScript 函数，可改写提示词、增加界面、替换内置功能或添加新功能，可自己编写或让 Claude Code 编写，随插件分发，在 CLI 和桌面应用中可用。Claude Code 每做一件事都会发出事件（调用工具、请求权限、绘制界面片段等），mod 可在事件之前、之后、替代或包裹它执行，例如改写提示、拦截重试工具调用、批准或拒绝权限请求、在 Claude 读取前遮蔽工具输出中的密钥。多个 mod 按加载顺序运行；内置 /diff 现在是 mod，计划把更多内置功能迁为 mod。mods 不在沙箱中运行，与 Claude Code 有相同的本机权限。Team 和 Enterprise 计划及有托管设置的机器上，内置 mod sec-default 最先加载，阻止用户安装的 mod 覆盖权限 deny 规则；管理员可通过插件市场的允许或屏蔽控制。

**保留理由**：说明 mods 相对 hooks 的能力扩展（可改写事件、绘制界面、替换内置功能）、事件模型与加载顺序，以及不在沙箱、由 sec-default 和插件管控的安全边界。
