---
title: "审阅 Artifacts"
linkTitle: "审阅 Artifacts"
date: 2026-12-16
originalTitle: "Reviewing artifacts"
sourceUrl: "https://antigravity.google/docs/cli/artifacts/"
altUrls: ["https://antigravity.google/docs/cli/artifacts.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：Artifacts 是 agent 为完成任务并汇报进展生成的结构化交付物，包括 Markdown 实施计划、代码 diff、架构图和视觉媒体文件。CLI 在 TUI 中通过 Artifact Picker 和详情查看器两层界面审阅这些产出；agent 产出或修改文件时状态栏提示 `/artifact to review`，在输入框按 Ctrl + R 打开选择面板。选择面板支持 y/n 逐个批准或拒绝、Shift + A / Shift + R 批量处理、p 预览 12 行内容，媒体文件集中在可折叠的 Media 抽屉中用系统原生查看器打开。详情查看器支持行级评论、Mermaid 图在 Kitty 图形、ASCII 字符画和原始代码间切换，并按 Esc 保存审阅状态并提交回 agent 线程。

**保留理由**：给出 CLI artifact 审阅界面的完整按键表、选择面板与详情查看器的交互细节（行级评论、Mermaid 渲染模式、媒体抽屉），这些在通用 artifacts 文档中没有。

---

审阅产物（Artifacts）

适用于：Antigravity CLI

在将编辑应用到本地文件系统之前，审核生成的代码、审阅实施提议、附加行级反馈评论，并验证视觉媒体资产。

## 协作与共同引导

**产物（artifact）** 是智能体为完成任务并向你传达其进度与思考而创建的结构化交付物。产物包括丰富的 Markdown 大纲（例如实施计划）、代码 diff、架构图和视觉媒体文件。

随着智能体在更长时间内以更高自主性工作，产物支持异步协作。你不需要同步地仔细监控每次单独的工具执行。相反，你在关键里程碑处审阅高层交付物。

由于自主智能体有时可能偏离方向或产生幻觉方案，产物工作流充当关键的交互式共同引导（co-steering）机制。根据你的配置，智能体会在中间里程碑处暂停，允许你检查提议的计划或代码编辑、提供内联评论，并在任何更改实际写入本地文件系统之前引导智能体改变方向。

TUI 将这些资产划分为两个交互层：

*   **产物选择器覆盖层（Artifact picker overlay）**：一个高层检查清单菜单，包含审阅状态标记、快速预览开关和可折叠文件夹。
*   **产物详情查看器（Artifact detail viewer）**：一个全屏代码审核界面，支持内联评论、语法高亮和图表缩放。

## /artifact 概览

当智能体生成或修改文件时，TUI 状态栏中会更新一条通知（`/artifact to review`）。在输入框内按 Ctrl + R 打开全屏 **产物选择器（Artifact Picker）** 面板。

```text
                                                                                                    10 artifacts · /artifact to review
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
>
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
Action required (10 left)
› [ ] new release_notes.md   open  approve reject
  utils.py
  [ ] new performance_report.md
  api_client.py
  config_manager.py
  [ ] new user_guide.md
  run_tests.py
  data_processor.py
  [ ] new system_architecture.md
  [ ] new project_overview.md

Keyboard: ↑/↓ Navigate  y/n Approve/reject  shift+a Approve all  p Preview  esc Done
```

### 交互快捷键

使用以下专用面板控件审核文件检查清单：

| 按键 | TUI 命令 | 操作行为 |
| --- | --- | --- |
| ↑ / ↓ | `navigation.up` / `navigation.down` | 在条目列表中上下滚动高亮选择。 |
| h / l | `navigation.left` / `navigation.right` | 聚焦并在内联行按钮之间切换：**打开（open）**、**批准（approve）** 和 **拒绝（reject）**（← / → 也可用）。 |
| p | `—` | 切换**快速内联文件预览（quick inline file preview）**。这会在所选行正下方直接打开一个截断为 12 行并缩进的代码块预览。 |
| y | `confirm.yes` | 立即批准高亮的文件。状态标记更新为绿色对勾（`✓ approved`）。 |
| n | `confirm.no` | 立即拒绝高亮的文件。状态标记更新为红色叉号（`✗ rejected`）。 |
| Shift + A | `—` | 用一个操作批量批准所有待处理的可操作文件。 |
| Shift + R | `—` | 用一个操作批量拒绝所有待处理的可操作文件。 |
| Enter | `cli.enter` | 执行当前聚焦的按钮。如果聚焦的是 `open` 按钮，则启动全屏详情查看器。 |
| Esc | `cli.escape` | 保存你当前的审阅状态，将批准/拒绝提交回智能体线程，并将焦点返回到输入框。 |

### 代码文件与视觉媒体

为了组织工作区资产，选择器按格式类型分隔文件：

*   **可操作代码文件**：需要明确批准的标准编程代码、配置文件和计划 Markdown 文件。
*   **可折叠媒体抽屉（Collapsible media drawer）**：视觉资产文件（例如 PNG、JPG、WebP、SVG、MP4 或 WebM 媒体）被分组到专用的 **媒体（Media）** 抽屉标题下。使用以下操作与媒体项交互：
    *   高亮 **媒体** 标题行并按 Enter 展开或折叠抽屉列表。
    *   高亮特定媒体项并按 Enter 在操作系统的原生媒体查看器中打开该文件。

* * *

## 查看产物

要启动对文件代码结构或提议逻辑的详细审核，选择 `open`（或直接在某个高亮的代码行上按 Enter）打开 **产物详情查看器（Artifact Detail Viewer）**。

```text
implementation_plan.md
>   1      Implementation Plan: Alpha-Centauri Telemetry Scaling Engine
    2
    3     This document provides a highly detailed, step-by-step engineering implementation plan to upgrade the Alpha-Centauri
    4     telemetry ingestion pipeline. It outlines current gaps, proposed architecture improvements, execution timelines, risks,
    5     and verification procedures.
    6     ──────
    7     ## 1. Executive Summary
    8
    9     As sensor deployments scale from 100 to 10,000 active nodes, the existing synchronous Python-based ingestion system (
   10     data_processor.py ) faces critical CPU and write latency bottlenecks.
   11
   12     This implementation plan details the migration to an asynchronous, remote-buffered pipeline utilizing distributed
   13     message
   14     queues, multi-threaded worker pools, and an optimized column-oriented storage layer.
   15     ──────
   16     ## 2. Current Architecture vs. Target Architecture
   17
   18     ### Gap Analysis
   19
   20      Feature    | Existing (v1.2)   | Target (v2.0)     | Gap to Resolve
   21     ------------|-------------------|-------------------|---------------------------
   22      Concurrency| Sync, 1-thread    | Async, concurrent | Cannot scale peak bursts
   23      Buffer     | None (direct API) | Message Queue     | Outage data loss
   24      Storage    | Flat JSON         | Columnar CNS      | Slow queries, high consumption
   25      Config     | Load on launch    | Dynamic polling   | Requires restarts to update
   26
   27     ### Architectural Schema
   28
   29         Ingestion Layer │ Buffering Layer │ Processing Layer │ Storage Layer
   30
   31         ┌────────────┐    ┌────────────┐
   32         │ "Sensor 1" │    │ "Sensor 2" │
   33         └────────────┘    └────────────┘
   34                │ HTTP POST           │ HTTP POST
   35                ▼                 ▼
   36         ┌─────────────────┐
   37         │ "Load Balancer" │
   38         └─────────────────┘
   39                  │
   40                  ▼
   41         ┌───────────────────────┐    ┌───────────────────────┐
   42         │ "Ingestion Gateway A" │    │ "Ingestion Gateway B" │
   43         └───────────────────────┘    └───────────────────────┘
   44                     │ Publish                    │ Publish
   45                     ▼                            ▼
   46         ┌─────────────────────────────┐
   47         │ "Distributed Message Queue" │
   48         └─────────────────────────────┘
   49                        │ Stream Consume
   50                        ▼
   51         ┌────────────────────┐    ┌────────────────────┐
   52         │ "Worker Process 1" │    │ "Worker Process 2" │
   53         └────────────────────┘    └────────────────────┘
   54                    │ Read Config               │ Read Config
   55                    ▼                         ▼
   56         ┌──────────────────────────┐    ┌──────────────────────────┐
   57         │ "Dynamic Config Service" │    │ "Columnar Storage (CNS)" │
  [0%  L1  1-57/135]

  ↑/↓ scroll · pgup/pgdown page · shift+g bottom · g top · c comment · m raw mermaid · ctrl+=/ctrl+- zoom 100%
  l hide lines · esc close
```

### 审核与导航

使用以下键盘快捷键在详情查看器中导航：

*   **滚动**：使用 `j`/`k`（或标准方向键）逐页或逐行滚动。
*   **边界跳转**：按 `g` 跳到文件顶部，按 Shift + G 直接跳到底部。
*   **切换装订线**：按 `l` 打开或关闭行号装订线（gutter），以便更简洁地呈现原始代码。

### 细粒度行评论

如果特定代码块需要修正，请按以下步骤操作：

1.  导航并将光标定位到目标行。
2.  按 `c` 打开一个直接附加到该行的内联多行文本编辑器缓冲区。
3.  起草描述性反馈，并按 Esc 保存并提交评论。该行会更新为带有视觉评论指示符（`💬`）。
4.  要删除当前反馈，将光标定位到有评论的行并按 `d`。

### 自定义 Mermaid 图表渲染

如果活动文档包含结构化系统流程图、数据库关系或架构布局，请使用以下控件：

*   **循环切换渲染模式（`m`）**：按 `m` 循环切换以下视觉渲染模式：
    *   **Kitty 图形图像（Kitty graphics image）**：在兼容 Kitty 的终端模拟器中将图表原生渲染为内联图形。
    *   **ASCII 字符画（ASCII box art）**（默认）：将图表渲染为干净、高性能且兼容所有 shell 的文本艺术。
    *   **原始代码（Raw code）**：显示原始 Markdown 代码块围栏（fences）。
*   **缩放图形**：当 Kitty 图形图像模式激活时，按 Ctrl + \= 放大并缩放图像，按 Ctrl + \- 缩小。

按 Esc 关闭详情查看器并返回主选择清单。

## 后续步骤

配置设置偏好并审阅智能体自主性参数：

*   **[管理对话（Managing conversations）](https://antigravity.google/docs/cli/conversations)**：恢复之前的会话并分叉分支。
*   **[设置、渲染与快捷键（Settings, rendering, and keybindings）](https://antigravity.google/docs/settings?tab=cli)**：自定义键盘热键和视觉缓冲区。
*   **[权限与沙箱（Permissions and sandbox）](https://antigravity.google/docs/sandbox?tab=cli)**：配置安全参数和限制列表。
