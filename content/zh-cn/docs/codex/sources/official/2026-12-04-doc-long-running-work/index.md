---
title: "Codex 文档：长时间运行的工作"
linkTitle: "长时间运行"
date: 2026-12-04
originalTitle: "Long-running work"
sourceUrl: "https://learn.chatgpt.com/docs/long-running-work"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 多智能体]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增 Persistent mode 整节（默认关闭，桌面应用设置中开启，GPT-6.3 Astra 的无穷按钮，/persistent 与 /goal 的关系，等待新输入、可视化迭代与引导等），另有 ChatGPT Work 改为 ChatGPT 的措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面新增桌面应用的 **Persistent mode**：Codex 可在看到改进机会时持续迭代而无需等待新提示，但某些任务会消耗显著更多 token、可能更早达到用量上限；该模式默认关闭，需在 **Settings > General** 开启，随后模型选择器出现无穷按钮（∞），选择 GPT-6.3 Astra 并打开该按钮后选择器显示 **Persistent**，推理强度固定。与依赖轮次间提醒恢复未完成工作的原 `/goal` 流程相比，Persistent mode 可在同一轮中根据反馈继续推进；在支持的模型上 `/persistent` 和 `/goal` 都会开启 Persistent mode，仍需保留原有权限和审批策略。Persistent mode 还能让任务保持打开以等待新输入，应用显示 **Resting** 时不消耗模型 token，自行恢复后检查变化并行动；页面举例同一 Navier–Stokes 方程证明动画请求中 Persistent mode 用了约 25 分钟、Ultra mode 用了 7 分钟。其他内容仍包括其他模型上用 `/goal` 启动 Goal mode、目标写法的 Outcome/Constraints/Verification 三要素、暂停/恢复/编辑/清除目标、独立上下文与 worktrees，以及 **Prevent sleep while running**。

**保留理由**：新增 Persistent mode 的官方用法、与 `/goal` 的区别及成本提示，并保留长任务定义完成标准、权限和并行的完整说明。
