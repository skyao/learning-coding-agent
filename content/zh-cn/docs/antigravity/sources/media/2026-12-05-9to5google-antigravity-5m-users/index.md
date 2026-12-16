---
title: "Google Antigravity 重置 Gemini 额度并升级远程 agent，周活用户达 500 万"
linkTitle: "Antigravity 周活 500 万"
date: 2026-12-05
originalTitle: "Google Antigravity resets Gemini quota & upgrades remote agents, now has 5M users"
sourceUrl: "https://9to5google.com/2026/12/05/google-antigravity-5-million-users/"
altUrls: []
author: "Abner Li"
publisher: "9to5Google"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [商业与规模, 功能更新, 产品形态]
products: [antigravity]
dateNote: "页面显示日期为 2026-12-05；结构化发布时间为 UTC 2026-12-06，按页面标注日期记。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（div.post-content）；删去广告与页尾推荐，图片下载到 `images/`。原文存为 original.md。

**内容摘要**：Google 表示 Antigravity 已达到 500 万周活跃用户，并于当日下午重置了所有人的 Gemini 额度。报道援引此前信息称，Antigravity 日活跃用户增长超过 60%+，Google AI Ultra 付费订阅数翻倍以上，Gemini 应用使用量创历史新高，这些变化发生在 Gemini 4 系列于 10 月发布之后。Antigravity App 本周在左上角新增 Search settings 字段，便于直接搜索设置。远程 agent 更新增加了 /swarm 并行云 agent 团队、终端、Git 集成、初始化脚本、自定义技能上传、浏览器使用、80 多个新插件、自带凭据和定时自动化。

**保留理由**：报道汇总了 Antigravity 的 500 万周活跃用户与 Gemini 额度重置信息，并列出远程 agent 的多项新增能力，补充官方发布之外的规模化进展。

---

Google Antigravity 重置 Gemini 额度并升级远程 agent，现在拥有 500 万用户

![](images/img-01-0727f1.webp)

截图

在[昨天](https://9to5google.com/2026/12/04/gemini-4-neon-pushes-usage-to-all-time-highs-sundar-pichai-says/)分享最新的 Gemini 4 Neon 指标之后，Google 于周六[宣称](https://x.com/_mohansolo/status/2129336314948681895) Antigravity 已达到 500 万周活跃用户。

在宣布这一新数据的同时，Google 今天下午重置了所有人的 Gemini 额度。我们在周五得知，「Antigravity 的日活跃用户现在增长超过 60%+ 并且还在上升。」同样，自 Gemini 4 系列于 10 月推出以来，「Google AI Ultra 付费订阅数已翻倍以上，Gemini 应用使用量处于历史新高」。

Antigravity App 本周在左上角新增了一个「搜索设置（Search settings）」字段，让你不必再在不同菜单间来回导航。

![](images/img-02-9adf0a.webp)

周末前刚刚发布的[规模更大的更新](https://x.com/antigravity/status/2129018695574077667)让[远程智能体](https://9to5google.com/2026/11/06/google-antigravity-remote-agents-voice-mode/)（remote agents）能力大幅增强。与本地智能体一样，你现在可以访问：

- **/swarm**：「在共享看板上启动一支协调的并行云智能体团队，把编码、测试和验证分派给隔离的 worker。」
- **终端（Terminal）**：「直接进入运行中的云沙箱内的交互式 shell，与智能体并肩运行命令、检查文件并查看开发服务器。」
- **源代码管理 / Git 集成**：「逐文件审阅差异、暂存更改、编写提交信息，并直接推送到 GitHub，无需离开 Antigravity。」
- **设置脚本（Setup script，按仓库和项目限定范围）**：「每次新的云环境启动时自动安装运行时和依赖，范围限定在你的仓库或项目，使智能体从第一回合就能投入工作。」
- **上传你自己的技能（Upload your own skills）**：「在 Customizations > Skills 下上传个人 skill 文件夹，让你的工作流和指令跟随你进入每个云会话。」
- **浏览器使用（Browser use）**：「智能体在云沙箱内运行内置浏览器，以打开 Web 应用、点击操作流程、检查日志并直观验证 UI 更改。」
- **80 多个新插件**：Firebase、Flutter 及其他第三方集成。
- **自带凭据（Bring your own credentials）**：「传递环境变量或将 API 密钥存储为网络密钥，使其保持在沙箱之外，仅在请求允许的主机时由代理注入。」
- **定时自动化（Scheduled automations）**：「在后台按小时、每天或每周运行重复的云任务，即使你的笔记本电脑合上也可以。」

最后一项更新是冬季主题，你可以将鼠标悬停在右上角点击「隐藏雪花（Hide snow）」来移除它。
