---
title: "我用 Codex CLI 和 GPT-5.2 在 4.5 小时内把 JustHTML 从 Python 移植到 JavaScript"
linkTitle: "用 Codex 移植 JustHTML"
date: 2025-12-15
originalTitle: "I ported JustHTML from Python to JavaScript with Codex CLI and GPT-5.2 in 4.5 hours"
sourceUrl: "https://simonwillison.net/2025/Dec/15/porting-justhtml/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [实测评测, 开放与价格]
products: [codex]
updatedAt: "2026-01-11"
dateNote: "原文 2026-01-11 在文末补充了更新。"
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客，作者自己的项目记录。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、标题后的日期行和页尾侧栏；文末 2026-01-11 补充的更新照录。原文存为 original.md，图片下载到 images/。待翻译。

**内容摘要**：作者用 Codex CLI（--yolo）和 GPT-5.2，把 Emil Stenström 的纯 Python HTML5 解析库 JustHTML 移植成 JavaScript 库，用 html5lib-tests 作为测试集：先让 agent 读代码写 spec.md、实现第一个里程碑、配置 GitHub Actions，再让它「do the rest, commit and push often」。全程约 4 小时、八条提示，产出约 9,000 行 JavaScript、43 次提交，通过 9,200 个测试。用量为 1,464,295 输入 token、97,122,176 缓存输入 token、625,563 输出 token，按 API 价格估算 29.41 美元，实际包含在 20 美元/月的 ChatGPT Plus 中，中途用尽一次五小时额度。作者的结论是：能把问题归约为可靠的测试集，就可以放手让 agent 循环运行；同时提出版权与伦理等问题。

**保留理由**：长时间自主运行的一手案例，给出完整的 token 用量、额度窗口和以测试集驱动 agent 循环的做法。
