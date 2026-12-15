---
title: "改进版本控制体验"
linkTitle: "VCS 与终端面板"
date: 2026-08-24
originalTitle: "Improving the version control experience"
sourceUrl: "https://antigravity.google/blog/vcs-and-terminal/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [协作流程, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：在 Antigravity 2.0 右侧面板加入 Git 版本控制（VCS）控件和嵌入式终端标签页。侧边栏不只显示 Agent Edits（编辑工具产生的改动），还显示相对当前分支的所有改动，包括 Python 脚本、外部文本编辑器或 Bash 脚本对文件造成的修改。面板提供 Agent Edits、Uncommitted、Branch 视图切换，支持 split/unified diff 与 diff 搜索、暂存与取消暂存、提交（含自动生成提交信息预览），以及直接执行 Git 操作。嵌入式终端可用于运行测试、linter、构建工具和包管理等命令。

**保留理由**：说明 VCS 面板对非 agent 修改与相对 origin/main 分支差异的覆盖方式，以及交互细节和嵌入式终端。

---
