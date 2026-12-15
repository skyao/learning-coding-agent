---
title: "Cursor 现在是 Grok Build：实测重写后的 Agents Window"
linkTitle: "Grok Build 新版窗口实测"
date: 2026-11-30
originalTitle: "Cursor is now Grok Build. We tested its rewritten Agents Window"
sourceUrl: "https://kingy.ai/blog/cursor-grok-build-agents-window-test"
author: "Curtis Pyke"
publisher: "Kingy.ai"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 Kingy.ai 文章页，用 extract.py 按 div.entry-content 抽取正文，删去文末的推广区块与推荐阅读；图片下载到 images/；原文存为 original.md。作者为 Curtis Pyke，文中说明作者在 MacBook Pro（M4 Pro、24 GB RAM、macOS 26.3）上用 Grok Build 3.32.24 对 Default 与 Beta 两版 Agents Window 做了切换、worktree 恢复和文件选择器测试，并列出测试局限。

**内容摘要**：Kingy.ai 在 MacBook Pro（Apple M4 Pro、24 GB RAM、macOS 26.3）上用 Grok Build 3.32.24 对比 Default 与 Beta 两版 Agents Window。团队称重写耗时约六周，新版点击事件中位耗时从 74 ms 降到 24 ms，但首个显示目标聊天的采样帧从 60 ms 变为 182 ms；用独立窗口录制器复测时每种模式 12 次受控切换，Default 在 75–97 ms 内显示目标回复、Beta 为 120–157 ms。Beta 在 multi-folder workspace 的 `@` 文件选择器中漏掉第二个根目录的文件，反转文件夹顺序后漏掉的目录随之改变，直接粘贴绝对路径可正常读取。迁移测试中，旧版未提交的 worktree 聊天在 Beta 中保留并可继续，补写的测试与原有未提交函数均通过；一个本地 MCP 探针在两种模式下都未暴露 fixture 工具，结论不确定。可用 Settings → Beta → Agents Window Type 切回 Default。

**保留理由**：提供对重写版 Agents Window 的一手对比实测过程与数据（切换延迟、worktree 续接、多根目录文件选择器缺陷），并附可复现步骤与限制说明。

---
