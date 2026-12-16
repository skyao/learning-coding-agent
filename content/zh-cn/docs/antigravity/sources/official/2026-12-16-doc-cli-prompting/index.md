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
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 固定在终端底部的提示框及其交互方式：输入指令按 Enter 提交，按 Esc 可立即中止当前 agent 回合、关闭浮层并回到提示框。多行输入可用 Shift + Enter 或 Ctrl + J 换行，macOS Terminal 下按 Option + Enter（需勾选 Use Option as Meta key），或在行尾输入反斜杠后回车；也可在空提示框按 Ctrl + G 用 $EDITOR 或 /config 指定的编辑器编写后再导入。在提示框输入 @ 可加入文件或目录，或以 @ 加子 agent 名称直接向该子 agent 发消息；按 Ctrl + V（或终端原生粘贴）可附加媒体，支持 PNG、JPEG、GIF、WebP、BMP、TIFF、SVG 图像和 MP4、MOV、WebM、AVI 视频。

**保留理由**：汇总了 CLI 提示框在换行快捷键、$EDITOR 编辑、@ 提及子 agent 及可粘贴媒体格式上的具体规则。

---

提示与交互

适用于：Antigravity CLI

掌握主要交互模式、多行撰写工作流、会话中断控制以及终端媒体粘贴。

## 提示框

Antigravity CLI 具有固定在终端屏幕底部的提示面板。该面板处理标准用户输入、多行脚本以及直接粘贴媒体。

```text
───────────────────────────────────────────────────────────────────────────
> Describe your next engineering task here...
───────────────────────────────────────────────────────────────────────────
```

### 提交提示

要发起一个智能体回合，在提示面板中输入指令并按 Enter。智能体会立即分析当前目录工作区、读取所需配置，并开始制定执行计划。

### 中断活动会话

如果智能体启动了不想要的任务或在命令执行过程中陷入循环，按 Esc 立即停止会话。

注意

**通用退出**：Esc 键充当全局逃生出口。按 Esc 会立即取消任何活动智能体回合、关闭浮层面板，并将焦点返回干净的提示框。

## 多行撰写

对于复杂指令、结构化测试场景或多段落指令，使用内置的多行功能。

### 快速插入换行

你可以使用以下任意快捷键插入换行：

*   **标准**：按 Shift + Enter 或 Ctrl + J 在当前提示窗口中插入干净的换行，而不提交。
*   **macOS 终端回退**：如果你使用的是 Apple Terminal（默认不会转发 Shift + Enter），请按 Option + Enter。确保在 Terminal Preferences 配置文件中勾选**将 Option 用作 Meta 键（Use Option as Meta key）**。
*   **通用反斜杠转义**：在活动行末尾输入反斜杠 `\` 并按 Enter。CLI 会自动移除反斜杠并插入换行。

### 在 `$EDITOR` 中编辑提示

要在主开发编辑器中起草或编辑大量提示结构，请按以下步骤操作：

1.  在空提示面板中按 Ctrl + G。
2.  CLI 启动系统默认文本编辑器（如 `vim`、`nano` 或 `code`，通过 `/config` 或环境的 `$EDITOR` 变量配置）。
3.  在临时编辑器缓冲区中起草多行指令。
4.  保存并退出编辑器。CLI 会自动将编辑后的缓冲区直接导回终端提示框。

## 提及文件与子智能体

在提示框中输入 `@` 可将文件或目录加入提示，或以 `@` 加子智能体名称开头来直接向该子智能体发送消息。详情见[提及与引用](https://antigravity.google/docs/at-mentions?tab=cli)。

## 附加媒体

Antigravity CLI 支持直接从系统剪贴板粘贴富媒体格式。在提示面板中按 Ctrl + V（或终端原生粘贴）附加截图样稿或视频录制。

### 支持的文件类型

提示框支持以下媒体文件格式：

*   **图像**：PNG、JPEG、GIF、WebP、BMP、TIFF 和 SVG。
*   **视频**：MP4、MOV、WebM 和 AVI。

## 后续步骤

掌握交互模式后，探索提示基础与验证工作流：

*   **[提示与指令（Prompting and instructions）](https://antigravity.google/docs/learn/prompting)**：用目标、约束和检查把宽泛请求变成清晰规范。
*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：用 `@` 提及和 `/compact` 保持活动上下文精简。
*   **[验证与护栏（Verification and guardrails）](https://antigravity.google/docs/learn/verification-and-guardrails)**：在接受 diff 之前配好快速测试、浏览器检查和沙箱规则。
*   **[审查 artifact](https://antigravity.google/docs/cli/artifacts)**：学习检查和管理的文件编辑、计划和测试执行。
*   **[管理对话](https://antigravity.google/docs/cli/conversations)**：恢复先前的线程并 fork 活动会话。
*   **[后台任务与子智能体](https://antigravity.google/docs/subagents?tab=cli)**：监控异步后台智能体。
