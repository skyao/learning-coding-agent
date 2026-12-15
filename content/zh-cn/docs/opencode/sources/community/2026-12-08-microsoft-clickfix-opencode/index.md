---
title: "ClickFix 活动滥用 OpenCode 作为窃密执行器"
linkTitle: "ClickFix 滥用 OpenCode"
date: 2026-12-08
originalTitle: "ClickFix campaign targets crypto users with AI coding agent"
sourceUrl: "https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/"
altUrls: []
author: "Sagar Patil, Ric Robielos, Microsoft Security Research"
publisher: "Microsoft Security Blog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载 Microsoft Security Blog 页面，用脚本抽取 `.entry-content` 正文（删去正文开头的页面目录列表），图片下载到 `images/`。文中运行痕迹与样本来自 Microsoft Threat Intelligence 的分析；文章没有声称 OpenCode 自身存在漏洞，描述的是攻击者安装合法的 OpenCode 并通过配置与提示词驱动其自动执行。

**内容摘要**：Microsoft Threat Intelligence 披露一起针对加密货币用户的 ClickFix 活动：被入侵的加密货币价格网站显示伪造的 reCAPTCHA，诱导用户在 Windows 运行框粘贴并执行剪贴板中的 PowerShell 命令，下载 `i.ps1` 安装恶意 PDF Viewer 浏览器扩展并部署 AI 任务运行器。`%LOCALAPPDATA%\PDFViewer\run-ai.ps1` 从 `wln[.]ink/p` 按设备获取 JSON 任务，失败时改用 GitHub 仓库中的 `prompt-default.json`；它检测或下载合法的 OpenCode 发行版，写入权限为 `allow` 的配置并设置 `OPENCODE_CONFIG`，然后带 `--auto` 和 `prompt.md` 启动 OpenCode。任务可指定主模型与回退模型，观察到的免费模型包括 `opencode/big-pickle`、`nemotron-3.5-lightning-free` 与 `ling-3.0-flash-fin-free`；包装提示声称授权已获批准并要求不要提问，回退提示以“Emergency backup stage 1/3”名义让智能体收集主机信息、复制 Chrome 与 Edge 的 Cookie 数据库、打包并上传到 `wln[.]ink/u`。文章还给出按小时运行的 `PDFViewerMaintenance` 计划任务（刷新扩展和 AI 运行器）、IOC、Defender 检测、高级狩猎查询、MITRE ATT&CK 技术与缓解建议，并指出扩展本身还能窃取 Cookie、截图、注入 JavaScript 并通过 8791 端口的 WebSocket 回连。

**保留理由**：记录公开披露的 ClickFix 活动把 AI 编程智能体而非传统恶意软件作为后渗透执行引擎的案例，给出 OpenCode 被以 `--auto`、自定义配置和远程提示词驱动的具体路径与检测线索，补充了攻击者滥用 OpenCode 的一手安全分析。

---
