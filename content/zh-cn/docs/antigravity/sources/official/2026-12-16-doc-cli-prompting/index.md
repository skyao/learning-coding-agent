---
title: "提示与交互"
linkTitle: "提示与交互"
date: 2026-12-16
originalTitle: "Prompting and interaction"
sourceUrl: "https://antigravity.google/docs/cli/prompting/"
altUrls: ["https://antigravity.google/docs/cli/prompting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 固定在终端底部的提示框及其交互方式：输入指令按 Enter 提交，按 Esc 可立即中止当前 agent 回合、关闭浮层并回到提示框。多行输入可用 Shift + Enter 或 Ctrl + J 换行，macOS Terminal 下按 Option + Enter（需勾选 Use Option as Meta key），或在行尾输入反斜杠后回车；也可在空提示框按 Ctrl + G 用 $EDITOR 或 /config 指定的编辑器编写后再导入。在提示框输入 @ 可加入文件或目录，或以 @ 加子 agent 名称直接向该子 agent 发消息；按 Ctrl + V（或终端原生粘贴）可附加媒体，支持 PNG、JPEG、GIF、WebP、BMP、TIFF、SVG 图像和 MP4、MOV、WebM、AVI 视频。

**保留理由**：汇总了 CLI 提示框在换行快捷键、$EDITOR 编辑、@ 提及子 agent 及可粘贴媒体格式上的具体规则。
