---
title: "Jupyter 笔记本"
linkTitle: "Jupyter 笔记本"
date: 2026-12-16
originalTitle: "Jupyter notebooks"
sourceUrl: "https://antigravity.google/docs/jupyter-notebooks/"
altUrls: ["https://antigravity.google/docs/jupyter-notebooks.md"]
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

**内容摘要**：介绍 Antigravity App、Antigravity CLI 和 Antigravity IDE 中对 Jupyter 笔记本（.ipynb）的支持。App 在侧边栏原生查看器中打开 .ipynb，支持标准 nbformat v4 及旧的 v3（worksheets）格式，渲染 Markdown、带执行计数和语法高亮的代码单元以及图像、文本和错误输出，可在 Preview 与 Raw 视图间切换，JSON 损坏或结构无效时自动回退到 Raw 并禁用 Preview。可在渲染后的单元上添加行内评论，评论锚定到 .ipynb 中对应行并附着到下一条消息；Review 面板和 /diff 在计算差异前会剥离单元输出。CLI 中可用 @ 引用笔记本路径，让 agent 创建或修改 .ipynb，并通过 jupyter nbconvert --to notebook --execute --inplace 或 papermill 执行；IDE 中可在交互式笔记本界面选择本地或远程内核运行单元。

**保留理由**：说明各端对 .ipynb 的查看器渲染支持范围、Preview/Raw 回退行为、评论锚定方式以及差异比较时剥离输出的具体机制。
