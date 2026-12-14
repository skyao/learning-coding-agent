---
title: "agent 可以操作自己的电脑"
linkTitle: "agent 操作电脑"
date: 2026-02-24
originalTitle: "Cursor agents can now control their own computers"
sourceUrl: "https://cursor.com/blog/agent-computer-use"
author: "Jonas Nelle"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [运行环境, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；产品演示为 Mux 视频播放器，写成视频占位行并保留播放地址。

**内容摘要**：Cursor 发布新版云 agent，可从 Web、移动端、桌面应用、Slack 和 GitHub 使用；每个 agent 有独立虚拟机与完整开发环境，能测试自己的改动并产出视频、截图、日志等工件，用户也可以接管其远程桌面直接操作和修改。文章称 Cursor 内部合并的 PR 中已有 30% 以上由在云沙箱中自主运行的 agent 创建。内部用例包括：为插件页面每个组件加源码链接（agent 自行录屏点击验证、临时绕过功能开关再恢复、rebase 并压缩成一个提交）、从 Slack 发起复现剪贴板泄露漏洞、把静态的「Read lints」标签改成随诊断结果变化、花 45 分钟完整走查 cursor.com/docs。作者认为 agent 承担大部分实现后，开发者的角色更偏向定方向和决定发布什么。

**保留理由**：云 agent 带 VM 与工件这一形态的首发说明，含 30% 内部 PR 占比和从 Slack 触发、录屏自验的工作流实例。
