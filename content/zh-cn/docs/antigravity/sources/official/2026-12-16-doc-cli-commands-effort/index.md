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
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity CLI 中用于调整当前模型推理投入的 /effort 命令。切换档位后 CLI 会为当前会话切换到对应模型变体，并把选择保存为后续会话的默认值，状态行会在模型名旁显示当前档位。命令支持 low、medium、high、xhigh、max 五个级别，具体可选项取决于模型，多数可调模型提供 low、medium、high；对 Orchestrator 等固定推理预算的模型会提示不可调整。不带参数运行 /effort 会打开交互式 Set Effort 时间轴，用 ←/→ 切换、Enter 确认、Esc 取消，也可直接执行 /effort low 等传参，CLI 会分两阶段校验级别名及当前模型是否支持。在 -p/--print 无头模式下，agy -p "/effort" 为只读查询且不接受参数，--effort 标志仅作用于本次调用或本次交互会话，不修改已保存的默认值。

**保留理由**：提供 /effort 各档位适用的任务、按模型可用的级别、交互式操作与无头模式只读限制、参数校验提示等具体规则。

---

Effort 命令（/effort）

适用于：Antigravity CLI

调整当前活动模型的推理投入（reasoning effort）预算，以平衡响应速度和推理深度。

## 概述

`/effort` 命令控制当前所选模型在 Antigravity CLI 中每轮投入多少思考与推理。选择新的投入级别后，CLI 会在当前会话切换到该模型变体，并将你的选择持久保存为后续会话的默认值。

CLI 状态行会在所选模型名称旁显示当前投入级别，让你一眼就能查看当前配置。

## 支持的投入级别

CLI 识别以下投入级别，按从最轻到最重排序：

*   **`low`**：更快的响应和更轻的推理，适合快速查询、语法检查和简单编辑。
*   **`medium`**：为日常软件工程任务平衡速度和推理质量。
*   **`high`**：针对复杂架构、微妙 bug 调查和多文件重构的更深推理。
*   **`xhigh`**：超高推理，仅对发布 `xhigh` 变体的模型可用。
*   **`max`**：最高推理预算，仅对发布 `max` 变体的模型可用。

注意

你可选级别的集合取决于当前活动模型。多数可调模型提供 `low`、`medium` 和 `high`；只有部分模型还暴露 `xhigh` 或 `max`。如果你在使用固定推理预算的模型（如 [Orchestrator](https://antigravity.google/docs/models#orchestrator)）时运行 `/effort`，CLI 会报告当前模型无法调整 effort。

## 交互式更改投入级别

不带参数运行 `/effort` 打开交互式**设置 Effort（Set Effort）**时间轴仪表，预定位在当前投入级别：

```text
/effort
```

### 导航控件

使用以下按键调整时间轴仪表：

| 键 | 操作 |
| --- | --- |
| ← / → | 在模型可用的投入级别之间滑动选择器。 |
| Enter | 确认高亮的投入级别并将其保存为默认值。 |
| Esc | 取消并返回提示框，不更改投入级别。 |

## 直接设置投入级别

要立即切换投入级别而不打开交互式选择器，传入目标级别作为参数：

```text
/effort low
/effort medium
/effort high
```

CLI 分两阶段校验参数：

*   如果该级别不是可识别的投入名称，CLI 会列出有效名称（例如 `Invalid effort "turbo" (valid: low, medium, high, xhigh, max)`）。
*   如果该级别有效但当前模型不提供，CLI 会列出该模型可用的级别（例如 `<model> has no "max" effort (available: low, medium, high)`）。

## 在无头模式下检查或覆盖投入级别

在无头模式（`-p` 或 `--print`）下，你可以检查当前活动模型的推理投入配置，或为单次运行覆盖投入级别：

*   **检查当前投入级别**：运行 `agy -p "/effort"`（或加上 `--output-format json`）打印当前活动模型的投入是否可调，以及当前和可用的投入层级：
    
    ```bash
    agy -p "/effort"
    agy -p "/effort" --output-format json
    ```
    
    在无头模式下，`/effort` 为只读且不接受参数。运行 `agy -p "/effort low"` 会失败并提示 `/effort takes no arguments`。
    
*   **为单次运行覆盖投入级别**：在 shell 中运行提示时传入 `--effort` 标志：
    
    ```bash
    agy -p "Summarize the changes in the last commit" --effort low
    ```
    

注意

与交互式 `/effort <level>` 命令不同，`--effort` 标志仅适用于本次调用，不会更改设置中保存的默认值。你也可以在启动交互会话时传入它（例如 `agy --effort low`），仅在该会话中使用不同的投入级别。

## 后续步骤

探索有关模型选择和状态栏定制的相关文档：

*   **[模型](https://antigravity.google/docs/models)**：了解支持的模型和推理能力。
*   **[状态行命令（`/statusline`）](https://antigravity.google/docs/cli/commands/statusline)**：自定义模型和投入指示器在状态栏中的显示方式。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令和键盘快捷键。
