---
title: "Claude Code 云端会话：实战指南"
linkTitle: "云端会话实战指南"
date: 2026-10-06
originalTitle: "Claude Code in the cloud: a field guide to cloud sessions"
sourceUrl: "https://claude.dev/blog/claude-code-in-the-cloud/"
author: "Addy Osmani"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境, 协作流程]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本，图片下载到 images/。原文存为 original.md。

**内容摘要**：文章介绍 Claude Code 云端会话（cloud session）：每个任务在独立的全新虚拟机中运行，仓库被克隆到新分支，可从 claude.ai/code、移动端、桌面端、终端和 Slack 启动。云端会话包含在 Pro、Max、Team、Enterprise 套餐中，不另收云端机器费用，使用与 Claude Code 其余部分相同的用量限额。作者用小型示例仓库 tidepool 演示四个真实云端会话：三个会话在 16 秒内先后启动，分别耗时 61、65、72 秒，在首个启动后 87 秒全部完成，其中修复 flaky 测试的会话连续运行测试套件 40 次零失败，更新文档的会话找出 5 处文档错误，日志重构的会话新增 5 个测试；第四个从手机发起的提问发现潮汐预测在时间窗口边界漏检的 bug。云端会话的 GitHub token 不进入虚拟机而由代理持有，仓库内的 `CLAUDE.md`、skills 等配置随仓库带入而个人 `~/.claude` 不会，空闲虚拟机会被回收，规格约为 4 vCPU、16 GB 内存、30 GB 磁盘。文章还列出适合云端会话的七类工作流（并行清理积压、反复验证修复、桌面规划后云端构建再用 `--teleport` 拉回终端、手机跟进、处理 CI 失败与评审意见、定时或事件触发的 routine、运行不完全信任的代码）以及首次连接 GitHub 的常见问题排查和云端环境配置建议。

**保留理由**：基于真实会话给出云端会话的完整操作指南，补充了本地与云端的取舍、七类适用工作流、GitHub 连接排错和隔离细节。

---
