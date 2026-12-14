---
title: "Rollouts 与 Security Review"
linkTitle: "Rollouts"
date: 2026-09-23
originalTitle: "Bots for the last mile: Rollouts, Security Review"
sourceUrl: "https://cursor.com/blog/rollouts-and-security-reviewer"
author: "Rustam Lalkaka"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [协作流程, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。开头演示 GIF 写成一行视频占位并保留 MP4 原地址。

**内容摘要**：Cursor 发布两个软件开发 bot：Rollouts 跟踪一次改动从 PR 到生产的全过程，合并前读 diff 写出监控计划，部署后对照部署前基线比较指标，发现回归时按配置通知作者、暂停渐进发布或开出待批准的 revert PR；Security Reviewer 在每个 PR 上结合整个代码库阅读改动，报告漏洞并给出解释与修复建议。Rollouts 的强项包括捕捉只影响单区域单端点的回归、区分预期效果与回归、在合并前指出缺失的埋点；接下来会加入 feature flag 集成和对 release train、deploy freeze 的感知。Security Reviewer 覆盖注入、认证授权缺失、提交到源码的密钥、不安全反序列化与未校验跳转、引入已知漏洞的依赖、基础设施不安全默认值等类别，每条发现带严重级别、攻击路径与一键修复。文中称其把平均评审时间从 4.8 分钟降到 3.8 分钟，评论接受率从 45–50% 提升到 60–70%。两者即日起在 Teams 与 Enterprise 套餐提供。

**保留理由**：给出了「最后一公里」两个 bot 的具体工作机制、Rollouts 的监控计划与回归处置路径，以及评审时长和评论接受率这组内部效果数据，是 Cursor 自动化代码交付链条的关键一环。

---

最后一公里的 bot：Rollouts 与 Security Review

Rustam Lalkaka

[视频：页面开头的演示动图（原为 GIF，链接到 MP4，地址 https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-two-new-bots-shipping-code-safely-2-anim-20260922-175532-2400-crf24-CmDwm0m8BSyJm0Z1GRVT0rpmgmmvOs.mp4）](https://ptht05hbb1ssoooe.public.blob.vercel-storage.com/assets/blog/og/blog-two-new-bots-shipping-code-safely-2-anim-20260922-175532-2400-crf24-CmDwm0m8BSyJm0Z1GRVT0rpmgmmvOs.mp4)

今天我们发布两个软件开发 bot，帮助你更快地把安全、可靠的代码送到生产环境。

- **Rollouts** 跟踪一次改动从 PR 到生产的全过程，标记回归，并采取行动恢复正常状态。
- **Security Reviewer** 发现并修复你代码库中的安全问题。

## 我们为什么做这些

写代码不再是慢的那一环。没有变快的是 PR 提交之后的一切：确认代码安全、盯部署、判断一次延迟上升是真是假、弄清十一个改动里是哪一个弄坏了结账流程。

这类工作困难、重复，并且需要大量上下文。听起来正是该由 bot 来做的工作！

我们说过，我们正朝着能自行运转的代码库建设。Rollouts 与 Security Review 自主处理每个软件团队都希望自己有更多专业知识和时间去做的常见任务。

## Rollouts

Rollouts 跟踪一次改动，从 PR 打开的那一刻，直到你确信它在生产环境正常工作的那一刻。

连接源码管理、你的部署系统和你的遥测（Datadog、Grafana、Honeycomb，或者你的指标和 trace 所在的任何地方）。合并前，Rollouts 读取 diff 并写出一份监控计划：它看到的风险、这次改动预期产生的影响，以及你的埋点无法告诉它是否奏效的地方。如果计划漏了什么，可以编辑它。

部署后，Rollouts 把计划中的信号与部署前基线做比较。发现回归时，它会告诉你怀疑是哪个改动，以及它打算怎么做。取决于你的配置，这可能是在通知作者、暂停渐进式发布（progressive rollout），或开出一个等待批准的 revert PR。

它今天做得好的三件事：

- 它能在全局告警触发之前，抓住局限于某一区域内某一个端点的回归
- 它把预期效果与回归区分开，所以一次有意的峰值不会把任何人叫醒
- 它在合并前指出缺失的埋点，而这正是坏的改动未被注意的最常见原因

即将推出：feature flag 集成，让 Rollouts 可以直接增加和减少流量；以及对发布列车（release train）和部署冻结（deploy freeze）的感知。

## Security Reviewer

Security Reviewer 在每个 PR 上运行，结合整个代码库阅读改动，报告漏洞并附上解释和建议的修复。

![Security Reviewer 把平均评审时间从 4.8 分钟降到 3.8 分钟，并把评论接受率从 45–50% 提升到 60–70%](images/img-02-c5ba4a.png)

静态分析靠模式匹配：它标记 SQL 调用附近的每一处字符串拼接，却漏掉了某次重构后不再执行的授权检查。Security Review 像安全工程师那样读代码：用户输入从哪里进入，最终落在哪里，途中经过了什么。

开箱即用地检查：

- SQL、命令、模板和 LDAP 各处的注入
- 新增和变更路由上缺失或失效的认证与授权
- 提交到源码中的密钥和凭据
- 不安全的反序列化和未校验的跳转
- 引入已知漏洞的依赖变更
- 基础设施和配置中的不安全默认值

每条发现都有严重级别、攻击路径和一键修复。

## 开始使用

Rollouts 和 Security Reviewer 即日起在 Teams 与 Enterprise 套餐中提供。在[自动化（automations）](https://cursor.com/automations)标签页中启用任一 bot 即可开始。
