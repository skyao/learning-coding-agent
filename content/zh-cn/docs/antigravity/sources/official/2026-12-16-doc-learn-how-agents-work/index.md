---
title: "AI agent 如何工作"
linkTitle: "AI agent 如何工作"
date: 2026-12-16
originalTitle: "How AI agents work"
sourceUrl: "https://antigravity.google/docs/learn/how-agents-work/"
altUrls: ["https://antigravity.google/docs/learn/how-agents-work.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：AI agent 把推理模型与工具结合，能读文件、改代码、运行终端命令和检查实时浏览器，从而观察真实反馈并反复迭代直到任务通过。文档给出五步 agent 循环：检查上下文、规划下一步、调用工具、读取结果、迭代或结束，并用一个跨夏令时与闰年边界的计费日期 bug 示例说明。除了内建工具，agent 通过 MCP 连接外部工具（全局配置 `~/.gemini/config/mcp_config.json`、项目配置 `.agents/mcp_config.json`），可从 Marketplace 安装插件包，还可在 `.agents/hooks.json` 或 `~/.gemini/config/hooks.json` 配置 PreToolUse 与 PostToolUse 钩子。文档用表格比较 Single agent、Orchestrator、Subagents、Swarm（`/swarm`）、Dynamic workflows（`/run-workflow`）、Boost（`/boost`）和 Teamwork（`/teamwork`）七种模式的工作原理、适用场景、可用界面与所需套餐，并说明并行 worker 各自使用全新上下文窗口、空闲 swarm worker 不消耗 token。

**保留理由**：用一张表把七种 agent 模式（从单 agent 到 Orchestrator、Subagents、Swarm、Dynamic workflows、Boost、Teamwork）的机制、适用场景、支持界面和套餐并列对比，是其他单篇机制文档没有的总览。

---

AI agent 如何工作

普通聊天模型只能在回复中建议代码。**AI agent** 将推理模型与工具配合使用：读取文件、编辑代码、运行终端命令和检查实时浏览器。这让 agent 能够观察真实反馈并迭代，直到任务通过。

---

## agent 循环

当你给 Antigravity 一个任务时，agent 会通过重复循环来工作，而不是一次性猜出全部答案：

1.  **agent 检查上下文。** 它读取相关文件、搜索符号，并检查你的工作区规则和提示约束。
2.  **agent 规划下一步。** 它选择要更改哪些文件或下一步运行哪条诊断命令。
3.  **agent 调用工具。** 它编辑文件、运行测试命令、查询 MCP 服务器，或在浏览器中打开页面。
4.  **agent 读取结果。** 它检查该工具调用的编译器诊断、测试断言、控制台输出或屏幕截图。
5.  **agent 迭代或完成。** 它修复任何失败并重复，直到验证通过，然后总结差异供你审查。

### 示例：通过循环修复一个 bug

下面是一个计费日期 bug 如何走完这五个步骤：

1.  **检查**：agent 读取 `src/billing/renewal.ts` 和 `tests/renewal.test.ts`，追踪续费日期在哪里发生偏移。
2.  **规划**：它发现一个本地午夜的 `Date` 调用在跨越夏令时切换时会出错。
3.  **调用工具**：它将计算更新为 UTC，并运行 `npm test -- tests/renewal.test.ts`。
4.  **读取结果**：一个边界情况测试在 2 月 29 日闰年滚动时失败。
5.  **迭代并完成**：它限制月末日期，重新运行测试直到通过，然后交回差异。

---

## 工具、MCP 和钩子

内置工具涵盖本地文件、代码搜索、终端命令和浏览器检查。对于问题跟踪器、数据库或云文档等外部上下文，agent 通过 [Model Context Protocol（MCP）](https://antigravity.google/docs/mcp) 连接：

*   **标准化外部工具**：MCP 让 agent 能够发现并调用外部工具，而无需为每个服务编写自定义粘合代码。
*   **全局与工作区配置**：在 `~/.gemini/config/mcp_config.json` 中配置全局 MCP 服务器，或在 `.agents/mcp_config.json` 中配置项目范围的服务器。
*   **精选插件包**：从 [Marketplace](https://antigravity.google/docs/marketplace) 或 [Build with Google](https://antigravity.google/docs/build-with-google) 安装由技能、MCP 服务器、规则、agent 和钩子组成的预构建包。
*   **确定性的生命周期钩子**：在 `.agents/hooks.json` 或 `~/.gemini/config/hooks.json` 中配置 [Hooks](https://antigravity.google/docs/hooks)，在 `PreToolUse` 和 `PostToolUse` 时运行 shell 脚本。可用它们自动格式化文件或阻止有风险的命令。

---

## 选择 agent 模式

大多数日常任务在单个对话中运行效果最好。当工作异常困难、可清晰拆分到多个文件或需要独立审查时，可使用专门的编排器；或者参阅 [选择 agent 模式](https://antigravity.google/docs/learn/choosing-an-agent-pattern) 了解图示、并排对比和演练：

| 模式 | 工作原理 | 最适合 | 界面 | 套餐 |
| --- | --- | --- | --- | --- |
| **单 agent（Single agent）** | 一个对话按顺序读取、编辑和验证。 | 聚焦的 bug 修复、单模块编辑和快速原型。 | 所有界面 | 所有套餐 |
| **[Orchestrator](https://antigravity.google/docs/models#orchestrator)** | 在一个对话内将规划模型与更快的执行模型配对。 | 日常功能开发和更低延迟的多文件调试。 | App、CLI | 付费的 Pro、Ultra、Enterprise |
| **[子 agent（Subagents）](https://antigravity.google/docs/subagents)（内置与自定义）** | 主 agent 将限定范围的任务（`research`、`browser` 或 `.agents/agents/*.md`）委派给隔离的子会话。 | 深度代码库研究、浏览器检查或可复用的审计角色。 | App、CLI、IDE 扩展 | 所有套餐 |
| **[Swarm（`/swarm`）](https://antigravity.google/docs/swarm)** | 协调者在共享实时看板上将工作拆分给命名 worker 和 `@verifier`。 | 可清晰拆分到独立文件或包的广泛任务。 | App、CLI、Remote Agents | 所有套餐 _（预览）_ |
| **[动态工作流（`/run-workflow`）](https://antigravity.google/docs/dynamic-workflows)** | agent 编写并运行一个协调 `parallel()` 和 `pipeline()` agent 的 Python 脚本。 | 跨多个文件的分发式审计或可重复的分阶段流水线。 | App、CLI、Python SDK | 所有套餐 |
| **[Boost（`/boost`）](https://antigravity.google/docs/boost)** | 多 agent 流水线，worker 实现、质疑、修复并重新验证解决方案。 | 困难的 bug、竞态条件和复杂算法。 | App、CLI、IDE 扩展 | 付费套餐 |
| **[Teamwork（`/teamwork`）](https://antigravity.google/docs/teamwork)** | 先进行范围界定访谈，然后在 `~/teamwork_projects/` 中进行里程碑编排（`Critic`、`Challenger`、`Auditor`）。 | 多里程碑迁移、模拟和多日项目。 | App、CLI、IDE 扩展 | 付费套餐 |

并行 agent 与配额

每个并行 worker 都在自己全新的上下文窗口中运行，防止上下文膨胀。空闲的 `/swarm` worker 在看板上休眠而不消耗 token。活跃的并行 worker 仍会比单个对话更快地消耗模型配额。

将聚焦的单 agent 提示与可在任意仓库中尝试的并行 `/swarm` 提示进行比较：

```prompt
Find all TODO and FIXME comments in this repository, group them by directory, and list the top three with the highest bug risk without editing any files.
```

```prompt
/swarm Audit this repository's tests and docs in parallel: have @test-audit list untested edge cases, @docs-audit check README commands against project scripts, and @verifier cross-check both reports on the board.
```

---

## 你保留控制权的地方

agent 承担繁重工作，而你掌控架构和发布标准：

*   **提前定义边界**：通过清晰的提示、[Rules](https://antigravity.google/docs/rules)、[Hooks](https://antigravity.google/docs/hooks) 和 [Permissions](https://antigravity.google/docs/permissions)。
*   **审查计划和差异**：在接受编辑或运行敏感命令之前。
*   **保持验证客观**：将任务锚定到自动化测试和视觉检查。

---

## 后续步骤

[

Learn 中的下一节

验证与防护栏

了解如何结合测试、实时浏览器检查、钩子和沙箱来确保 agent 编辑安全。

](https://antigravity.google/docs/learn/verification-and-guardrails/)[

多 agent

Swarm (/swarm)

在共享看板上运行并行的命名 worker 和独立验证者。

](https://antigravity.google/docs/swarm/)[

构建指南

构建可玩的 3D 浏览器世界

观看四个并行 swarm worker 和 /browser 构建并验证一个实时 Three.js 应用。

](https://antigravity.google/docs/learn/build-3d-browser-world/)
