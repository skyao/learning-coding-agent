---
title: "DeepSeek Harness v0.2.0-rc.1 发布说明（0.2.0 系列汇总）"
linkTitle: "0.2.0 版本说明"
date: 2026-09-28
sourceUrl: "https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.0-rc.1"
author: "DeepSeek Harness 团队"
publisher: "DeepSeek"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-01
tags: [功能更新, 产品形态, 安全]
products: [deepseek-harness]
dateNote: "date 取 GitHub Release 的发布时间 2026-09-28T12:36:21Z（UTC）。GitHub 上所有版本均标为预发布（pre-release）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取得 Release dsh-v0.2.0-rc.1 的说明。该说明是 0.2.0 系列首个候选版本的汇总，按 tracking.md「开源产品」的做法以系列汇总版本为节点收录，不逐个小版本建页。原文为中英双语，只收中文部分，删去开头的语言切换链接；中文部分的 HTML 小节标题改为 Markdown 三级标题。

**内容摘要**：0.2.0 系列首个候选版本，汇总自 v0.1.7-rc.2 以来的变更，条目较少。体验方面：桌面更新提示补全版本、下载和重试说明，创造模式完善插件开发指引并提供体验技能，使用 DeepSeek 账号模型的会话无需额外 API Key 即可网页搜索。修复方面：Windows 内置沙箱新增权限诊断技能，并可在限定目录内做带备份、可恢复的权限修复；工具调度异常后，已执行但结果未知的操作会提示先核实副作用而不盲目重试。其他变更：自动化任务改由可选插件包提供。

**保留理由**：只有这一页标明 0.2.0 系列与桌面端更新提示、Windows 沙箱权限诊断技能、工具调度异常后的副作用核实提示出现的版本，是 0.1.7 到 0.2.1 之间的过渡节点。

---

作为 `0.2.0` 系列的首个候选版本，本版本汇总了自 `v0.1.7-rc.2` 以来的主要用户和开发者相关变更。

### 🎨 体验优化

- 优化对话进行中和完成状态的实时动画、用时信息、过程信息间距。 @yixiangihsiang, @imccyu
- 改善会话在图片失效后自动重传并继续请求的可靠性。 @CreatixChu
- 桌面更新提示补全版本、下载和重试说明。 @liyao
- 无标题的历史会话统一显示「未命名」，重命名时提供空白输入。 @liyao
- 改善插件管理界面、内置插件界面布局及交互，改善安装引导。 @ZiyaZhang, @Yifffan
- 改善深色主题下的开关色彩区分度。 @Yifffan
- 改善 Office 与 PDF 预览的文字选区在浅色、深色主题下的清晰度。 @yudshj
- 改善插件配置保存操作的等待时间。 @turtle1999
- 创造模式完善插件开发指引，并提供体验技能。 @turtle1999
- 使用 DeepSeek 账号模型的会话无需配置额外 API Key 即可进行网页搜索。 @lsdsjy

### 🐛 问题修复

- Windows 内置沙箱新增权限诊断技能，可定位部分访问被拒原因，并在限定目录内进行带备份、可恢复的权限修复。 @Elevator14B
- 修复工具调度异常后对话无法继续的问题；已执行但结果未知的操作会提示先核实副作用，不盲目重试。 @tianyicui
- 修复桌面端弹窗、菜单和浮动面板避让标题栏，改善小窗口和全屏切换时的内容遮挡及操作问题。 @yudshj
- 修复 Windows 中「在文件资源管理器中打开」或定位文件可能打开隐藏窗口、操作无响应的问题。 @yudshj
- 修复 macOS 桌面端缺少录音权限、影响麦克风授权的问题。 @LegGasai
- 修复 Safari 在回答输出中刷新页面后无法恢复回复的问题。 @grllll
- 修复部分 Linux 环境在缺少可选原生预构建包时的 npm 安装失败。 @turtle2099

### ⚠️ 其他变更

- 自动化任务改由可选插件包提供。 @Chinesezjc, @ZiyaZhang
- 调整工作过程展示在不同初始化路径的默认值 @imccyu

This first release candidate for `0.2.0` summarizes the major user- and developer-facing changes since `v0.1.7-rc.2`.
