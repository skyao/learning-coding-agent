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
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity App、Antigravity CLI 和 Antigravity IDE 中对 Jupyter 笔记本（.ipynb）的支持。App 在侧边栏原生查看器中打开 .ipynb，支持标准 nbformat v4 及旧的 v3（worksheets）格式，渲染 Markdown、带执行计数和语法高亮的代码单元以及图像、文本和错误输出，可在 Preview 与 Raw 视图间切换，JSON 损坏或结构无效时自动回退到 Raw 并禁用 Preview。可在渲染后的单元上添加行内评论，评论锚定到 .ipynb 中对应行并附着到下一条消息；Review 面板和 /diff 在计算差异前会剥离单元输出。CLI 中可用 @ 引用笔记本路径，让 agent 创建或修改 .ipynb，并通过 jupyter nbconvert --to notebook --execute --inplace 或 papermill 执行；IDE 中可在交互式笔记本界面选择本地或远程内核运行单元。

**保留理由**：说明各端对 .ipynb 的查看器渲染支持范围、Preview/Raw 回退行为、评论锚定方式以及差异比较时剥离输出的具体机制。

---

Jupyter 笔记本

适用于：Antigravity App、Antigravity CLI、Antigravity IDE

在对话旁直接查看 Jupyter 笔记本（`.ipynb`），在渲染的单元与原始 JSON 之间切换，对特定单元留下行内评论，并与智能体协作创建、更新和运行笔记本。

## Antigravity App

在 Antigravity App 中，`.ipynb` 文件会在侧面板的原生笔记本查看器中打开，让你无需离开对话即可阅读 Markdown 文档、带语法高亮的代码单元和单元输出。

### 打开笔记本

要在侧面板中打开 `.ipynb` 文件，请执行以下任一操作：

*   点击对话中的 `.ipynb` 文件链接或 `@` 提及标签。
*   点击侧面板标题栏中的 **+**，选择 **Open File**，然后搜索 `.ipynb` 文件。
*   打开 **Overview** 面板，从文件列表中选择 `.ipynb` 文件。

![Antigravity App 的右侧面板中打开 agile\_classifiers.ipynb，标题栏中显示 Preview 和 Raw 切换开关，渲染的 Markdown 标题、带 Python 语法高亮和文本输出的代码单元 1，以及带行内 ROC 曲线图的代码单元 2](images/img-01-a11dd0.png)

### 笔记本查看器渲染的内容

查看器支持标准 `nbformat` v4 笔记本以及旧版 `nbformat` v3（`worksheets`）笔记本：

| 元素 | 渲染方式 |
| --- | --- |
| **Markdown 单元** | 格式化的 Markdown，包括标题、列表、链接、行内代码、表格，以及相对于笔记本目录解析的图片。 |
| **代码单元** | 执行计数行号栏（`[1]`、`[2]`，未执行时为 `[ ]`）紧邻使用笔记本语言元数据（默认为 Python）进行语法高亮的代码。 |
| **图像输出** | 行内 `image/png`、`image/jpeg` 和 `image/gif` 图表与图形。 |
| **文本输出** | 标准输出（`stdout`）、标准错误（`stderr`）和纯文本执行结果（`text/plain`）。 |
| **错误输出** | 以错误样式高亮显示的异常名称、消息和回溯。 |

### 在 Preview 和 Raw 视图之间切换

使用侧面板标题栏中的 **Preview** / **Raw** 切换开关，在渲染后的笔记本单元与底层 `.ipynb` JSON 文本之间切换。

如果 `.ipynb` 文件包含格式错误的 JSON 或无效的笔记本结构，Antigravity 会自动回退到 **Raw** 视图，并禁用 **Preview** 按钮，同时用工具提示说明解析错误。

### 评论笔记本单元

你可以在渲染后的笔记本单元上留下行内评论，向智能体指出特定的代码或 Markdown：

1.  将鼠标悬停在某个单元上，或在渲染后的笔记本中选择若干行，然后点击 **Add inline comment**（**+**）。
2.  输入你的反馈并点击 **Add Comment**。

评论会锚定到 `.ipynb` 文件底层中对应的行，并附加到你发给智能体的下一条消息上。

### 审阅笔记本差异

当你在 **Review** 面板中检查更改，或在已修改的 `.ipynb` 文件上切换 **Show Diff** 时，Antigravity 会在计算对话轮次差异前剥离单元输出，使差异聚焦于你的代码和 Markdown 编辑，而不是庞大的输出负载。

### 使用智能体处理笔记本

你可以让智能体读取、创建、更新或执行你的工作区中的笔记本：

*   **引用笔记本**：输入 `@` 后跟笔记本名称（例如 `@analysis.ipynb`）以将其附加到提示词。
*   **创建或更新单元**：让智能体添加分析步骤、重构函数或生成新的 `.ipynb` 文件。
*   **执行笔记本**：让智能体从终端运行笔记本（例如使用 `jupyter nbconvert --to notebook --execute --inplace` 或 `papermill`），并总结结果输出或错误。

## Antigravity CLI

在 Antigravity CLI 中，你可以从终端会话引用、检查、创建、更新和运行 Jupyter 笔记本（`.ipynb`）：

*   **引用笔记本**：输入 `@` 后跟 `.ipynb` 文件的路径（例如 `@notebooks/analysis.ipynb`）以将其包含在提示词中。
*   **创建或编辑笔记本**：让智能体生成新的 `.ipynb` 文件，或更新现有单元和元数据。
*   **运行笔记本**：让智能体通过 `jupyter nbconvert --to notebook --execute --inplace <notebook.ipynb>` 或 `papermill` 执行单元，并报告输出。
*   **检查差异**：运行 `/diff` 审阅 `.ipynb` 文件的更改；Antigravity 会从轮次差异中剥离单元输出，使代码和 Markdown 更改保持易读。

## Antigravity IDE

在 Antigravity IDE 中，你可以直接在编辑器的交互式笔记本界面中打开 `.ipynb` 文件，以编辑单元、选择本地或远程 Jupyter 内核，并在侧面板中与智能体协作的同时交互式地运行单元：

*   **交互式执行**：在编辑器中运行单个单元或整个笔记本，并内联检查丰富的输出。
*   **智能体协作**：在智能体侧面板中引用活动笔记本，以请求新的单元、调试帮助或重构。

## 后续步骤

*   在[提及与引用](https://antigravity.google/docs/at-mentions)中了解如何引用文件并引用选中内容。
*   在[审阅更改](https://antigravity.google/docs/review-changes)中检查工作区编辑。
*   在[功能](https://antigravity.google/docs/features)中探索其他能力。
