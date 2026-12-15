---
title: "浏览器使用"
linkTitle: "浏览器使用"
date: 2026-12-14
originalTitle: "Browser use"
sourceUrl: "https://antigravity.google/docs/browser/"
altUrls: ["https://antigravity.google/docs/browser.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity 智能体可打开网页、与运行中的应用交互、检查控制台错误和失败的网络请求、截图并在完成任务前验证视觉修复。App 内置浏览器智能体在 v2.30.0+ 面向个人 Google 账号（Free、Plus、Google AI Pro、Google AI Ultra）逐步推出，无需额外浏览器或设置，但不适用于企业账号和 SSH 工作区窗口；CLI、App 的企业账号及 IDE 中则通过 /browser 调用基于本地 Chrome v144+ 与 Chrome DevTools MCP 的浏览器子智能体。每个 browser 子智能体使用独立上下文窗口，默认运行在 Gemini Flash 模型上，若 Flash 配额耗尽则停止并询问用户而非自动切换模型。App 内置浏览器支持并行标签页（每个子智能体独占标签且不能操作他人标签）、不抢占焦点、Stop 接管按钮以及登录暂停后恢复的交接流程，并维护按 Antigravity 账号隔离的持久 Cookie 配置。安全护栏包含 execute_url 站点导航审批（localhost 按端口隔离、敏感 Google 子域需独立规则）、单次文件上传确认（每次最多 20 个文件、每个 50 MiB、总计 100 MiB，即使在 Turbo 下也需确认）、download_url 下载审批与可执行/脚本/活动标记文件类型自动拦截，以及禁止凭据/支付/CAPTCHA 输入、屏蔽付款与登录 iframe、剥离日志中的 Cookie 与认证头等始终生效的保护。

**保留理由**：对比各入口的浏览器后端与配置要求，说明子智能体模型与配额行为、并行标签与登录接管细节，以及上传配额、下载类型黑名单、Turbo 例外项等具体安全限制。

---
