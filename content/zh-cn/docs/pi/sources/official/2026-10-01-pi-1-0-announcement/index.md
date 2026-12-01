---
title: "Pi 1.0 发布"
linkTitle: "Pi 1.0 发布"
date: 2026-10-01
originalTitle: "Pi 1.0"
sourceUrl: "https://earendil.com/posts/pi-1-0/"
author: "Earendil"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [发布, 功能更新]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。页面中的终端回放组件由脚本渲染，改为指向回放数据文件的占位行，章节说明照录。原文存为 original.md。待翻译。

**内容摘要**：Earendil 宣布发布 Pi 1.0，称每周有数十万人使用 Pi。1.0 新增七项：Codemode（原生支持 MCP，以及 Jev 等非 LLM 模型和图像模型）、扩展可注册虚拟模型、延迟工具加载（deferred tool loading）、Anthropic 模型的缓存预热、对话中途系统消息、新 TUI 主题、默认全屏模式。文章称 Pi 只在某项功能经受检验后才考虑采用。同日发布实验性包 Pi Durable，面向更持久、可从不同入口访问、支持长时间运行的场景，二者均为 MIT 许可。给出 `curl -fsSL https://pi.dev/install.sh | sh` 与 Windows 安装命令，以及 `npm install @earendil-works/pi-durable ...`；文末附演示录像章节：Pi 为自己写出一个先用 Claude Opus 规划、再由 GPT 实现、由 Jev 判断切换时机的虚拟模型。

**保留理由**：1.0 的正式发布声明，列出 1.0 范围、发布日期和与 Pi Durable 的分工，是确定 Pi 1.0 内容的出处。
