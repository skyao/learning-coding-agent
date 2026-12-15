---
title: "CLI 最佳实践"
linkTitle: "CLI 最佳实践"
date: 2026-12-15
originalTitle: "CLI best practices"
sourceUrl: "https://antigravity.google/docs/cli/best-practices/"
altUrls: ["https://antigravity.google/docs/cli/best-practices.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：总结 Antigravity CLI 的工作流、提示架构与本地配置建议。建议先建立本地验证循环（单元测试、构建命令或格式化脚本），复杂改动按探索、规划、执行分阶段推进；用 @ 补全路径、Ctrl+V 附上截图或录屏等视觉证据。在工作区根目录放置 GEMINI.md 或 AGENTS.md 规则文件，并按项目风险配置权限：auto 模式在终端沙箱中运行命令，或设置 toolPermission 为 request-review（默认）、proceed-in-sandbox、strict（覆盖 auto 模式）。TUI 会话中用 Esc 及时中断，用 /rewind 回退、/compact 在里程碑间压缩、/fork 分支实验并在失败时用 /resume 切回。自动化方面可用 -p 运行非交互命令并让主 agent 派生并发后台子 agent。

**保留理由**：提供 CLI 的验证循环、探索-规划-执行流程、权限预设对比（request-review / proceed-in-sandbox / strict 与 auto 的关系）以及会话纠偏与脚本化建议。

---

CLI 最佳实践

适用于：Antigravity CLI

掌握工作流、提示词架构和本地配置选择，在保持稳健控制的同时最大化 agent 的速度与效率。

## 建立验证循环

确保自主 agent 做出可靠、正确修改的最有效方法，是为 agent 提供本地验证机制（例如单元测试、构建命令或格式化脚本）。

在要求 agent 实现代码更改之前，遵循以下步骤：

1.  确保你的工作区目录已准备好测试套件。
2.  如果测试不存在，指示 agent _首先_编写一个标准测试块。
3.  一旦 agent 提出代码，指示它运行本地测试命令来验证其工作。
4.  观察 agent 执行命令，并根据测试输出自动迭代。

```text
> Implement feature X in main.py. Run npm test afterward to verify the build.
```

## 探索、规划、再执行

当复杂更改被划分为明确的探索、规划和执行阶段时，自主本地 agent 的准确率最高：

*   **探索（Exploration）**：在编写任何更改之前，让 agent 解释目标代码库如何解决某个特定问题，或某个接口定义在哪里。
*   **规划（Planning）**：请求实现计划。agent 在实现计划产物中列出目标文件、所需依赖和逻辑覆盖。
*   **执行（Execution）**：你批准结构化计划后，指示 agent 应用编辑。

```text
> Explore how our router resolves `/docs/:page`. Write down an implementation plan to add `/docs/best-practices`.
```

## 丰富提示上下文

为本地 agent 提供高保真线索，缩小推理边界并最小化 token 开销。

### 目标文件自动补全

在提示词框中输入 `@` 打开路径建议，然后选择一个文件或目录将其加入提示词。agent 收到完整路径，因此确切知道你说的是哪个文件或目录。详情见[提及与引用](https://antigravity.google/docs/at-mentions?tab=cli)。

### 附加视觉证据

如果你在调试视觉 UI 问题、渲染 bug 或前端布局不一致，截取屏幕截图或录制视频，复制它，然后在提示词框内按 Ctrl + V 附加。agent 会查看该媒体文件来诊断问题。

## 配置工作区环境

优化本地工作站规则和安全边界，使之匹配你的工程流程。

### 编写代码库规则文件

在工作区根目录创建 `GEMINI.md` 或 `AGENTS.md` 文件，概述具体的目录标准、样式范式、测试命令参数和弃用警告。agent 在启动时自动解析这些规则，并在建议更改前参考它们。

### 建立结构化权限

为减少提示，切换到 [`auto` 模式](https://antigravity.google/docs/cli/modes)，它在[终端沙箱](https://antigravity.google/docs/sandbox)内运行 shell 命令，并自动评估需要在沙箱外运行的命令。否则，根据项目风险级别调整 `~/.gemini/antigravity-cli/settings.json` 中的 `toolPermission`：

*   **`request-review`**（`toolPermission` 的默认值）：在 `auto` 模式之外，执行任何写操作、Bash 命令或远程网络调用前提示你。
*   **`proceed-in-sandbox`**：在 `auto` 模式之外，将终端执行限制在沙箱隔离环（sandbox containment ring）内，使沙箱内命令自主运行，而沙箱外命令提示审查。
*   **`strict`**：对所有非读取操作始终提示（覆盖 `auto` 模式），提供完整的逐行透明度。

```json
{
    "toolPermission": "proceed-in-sandbox",
    "enableTerminalSandbox": true
}
```

## 主动管理 TUI 会话

使用主动会话导航工具，从工程死胡同中恢复，或纠正中间 agent 循环的方向。

### 及早纠偏（Esc）

如果你看到 agent 执行错误的搜索模式，或编写的代码偏离你的意图，立即按下全局逃生键 Esc 中断回合，重新获得对干净提示词输入框的焦点。

### 用 `/rewind` 回退历史

如果 agent 连续做了几次更改并引入构建错误，你不需要丢弃会话。输入 `/rewind`（或 `/undo`）将对话线程回退到之前的稳定检查点。

### 在里程碑之间用 `/compact` 压缩

在长会话中完成探索阶段或完成子任务后，运行 [`/compact`](https://antigravity.google/docs/commands/compact)（或 `/compact <next-step>`），将较早的回合总结为检查点，使后续回合在更精简的上下文窗口中运行。

### 用 `/fork` 分支实验

如果你不确定最佳实现路径，遵循以下步骤：

1.  达到稳定的基线线程。
2.  输入 `/fork` 创建一个复制的并行会话。
3.  在分支会话中测试你的推测性代码修改。
4.  如果该方案失败，运行 `/resume` 切回稳定的主分支。

## 自动化与脚本

Antigravity CLI 设计为在标准 shell 管道工具中无缝运行。

### 运行非交互命令（`-p`）

要自动化快速查询或将 agent 集成到 Git hooks 中，使用一次性提示词标志 `-p`：

```bash
agy -p "Review this git diff and draft a conventional commit message"
```

### 使用并行 subagents 扇出

对于大规模扫描或多文件重构，指示主 agent 派生并发的后台 subagents。agent 管理器自主处理后台线程，而你可以继续在主屏幕工作。

## 相关资源

了解如何建立持久的 agent 习惯、配置设置以及自定义视觉布局：

*   **[提示与指令](https://antigravity.google/docs/learn/prompting)**：在任何 Antigravity 界面中组织目标、约束、规则和 skills。
*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：保持活跃上下文聚焦，并干净地压缩长会话。
*   **[验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)**：结合单元测试、浏览器检查、权限和沙箱。
*   **[设置、渲染与键位绑定](https://antigravity.google/docs/settings?tab=cli)**：自定义键盘热键和缓冲区。
*   **[权限与沙箱](https://antigravity.google/docs/sandbox?tab=cli)**：强制执行文件系统隔离。
*   **[插件与 skills](https://antigravity.google/docs/plugins?tab=cli)**：创建你自己的自定义斜杠命令。
