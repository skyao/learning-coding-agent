---
title: "/effort 命令"
linkTitle: "/effort 命令"
date: 2026-12-16
originalTitle: "Effort command (/effort)"
sourceUrl: "https://antigravity.google/docs/cli/commands/effort/"
altUrls: ["https://antigravity.google/docs/cli/commands/effort.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [模型, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 中用于调整当前模型推理投入的 /effort 命令。切换档位后 CLI 会为当前会话切换到对应模型变体，并把选择保存为后续会话的默认值，状态行会在模型名旁显示当前档位。命令支持 low、medium、high、xhigh、max 五个级别，具体可选项取决于模型，多数可调模型提供 low、medium、high；对 Orchestrator 等固定推理预算的模型会提示不可调整。不带参数运行 /effort 会打开交互式 Set Effort 时间轴，用 ←/→ 切换、Enter 确认、Esc 取消，也可直接执行 /effort low 等传参，CLI 会分两阶段校验级别名及当前模型是否支持。在 -p/--print 无头模式下，agy -p "/effort" 为只读查询且不接受参数，--effort 标志仅作用于本次调用或本次交互会话，不修改已保存的默认值。

**保留理由**：提供 /effort 各档位适用的任务、按模型可用的级别、交互式操作与无头模式只读限制、参数校验提示等具体规则。
