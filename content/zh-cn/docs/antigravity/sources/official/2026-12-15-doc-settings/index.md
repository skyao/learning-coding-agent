---
title: "设置"
linkTitle: "设置"
date: 2026-12-15
originalTitle: "Settings"
sourceUrl: "https://antigravity.google/docs/settings/"
altUrls: ["https://antigravity.google/docs/settings.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档汇总 Antigravity App、CLI 与独立 IDE 的设置体系：App 分为全局、项目、独立会话等作用域，提供 Request Review（默认）、Auto 与 Turbo 权限预设以及 Knowledge Work/Software Engineering 两种界面布局，可选的上下文与配额指示器在上下文使用达到 80% 时改变颜色。CLI 将偏好保存在 `~/.gemini/antigravity-cli/settings.json`，只写入非默认值、以 `0600` 权限一次性替换保存，启动时校验失败会显示 Settings Error 并给出三种处理选项；文档还列出 `/config` 面板、渲染模式、仅存于 JSON 的键及默认值（如 `historySize` 为 2000）、键位配置与三个受保护的导航键。IDE 部分说明终端与文件访问边界、严格模式、终端沙箱（macOS 用 Seatbelt，Linux 用内核命名空间，当前默认关闭）以及开启严格模式后沙箱自动启用并拒绝网络。

**保留理由**：系统收录三端设置项、版本门槛、CLI 配置读写与错误恢复规则、键位和沙箱开关，是分析权限边界、配置持久化机制和安全默认值的直接依据。
