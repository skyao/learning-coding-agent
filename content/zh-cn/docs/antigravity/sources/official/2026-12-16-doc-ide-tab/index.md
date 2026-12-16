---
title: "Antigravity IDE 的 Tab 与导航"
linkTitle: "IDE Tab 与导航"
date: 2026-12-16
originalTitle: "Antigravity IDE: Tab and navigation"
sourceUrl: "https://antigravity.google/docs/ide/tab/"
altUrls: ["https://antigravity.google/docs/ide/tab.md"]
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

**内容摘要**：这篇文档介绍 Antigravity IDE 的两个核心编辑导航工具：Supercomplete 和 Tab-to-Jump。Supercomplete 在当前光标附近给出代码建议，支持跨文件修改、灰色插入与红色删除线的行内预览、补全缺失 import，按 Tab 接受、Esc 忽略。Tab-to-Jump 在预测的下一个编辑位置行尾显示 Tab to Jump 标签，按 Tab 即跳转；状态栏的 Tab Settings 可开关编辑器内 Tab 建议、设置 Tab Speed 为 Fast（默认）或 Slow，以及开关 Tab to Jump。

**保留理由**：给出 Supercomplete 与 Tab-to-Jump 的行为规则和 Tab Settings 的默认值（Tab Speed 默认 Fast），是该类编辑辅助功能的具体操作说明。

---

Antigravity IDE：Tab 与导航

适用于：Antigravity IDE

本指南介绍核心的导航与补全工具：**超级补全（Supercomplete）** 和 **Tab 跳转（Tab-to-Jump）**。

## 超级补全（Supercomplete）

超级补全会在你当前光标位置附近的一个区域内提供代码建议。

![main.py 中在给 greet 添加标点参数后的 Supercomplete：它为参数建议默认值「!」，并把 f-string 中硬编码的 ! 替换为 punctuation](images/img-01-475acc.png)

### 工作原理

超级补全包含以下能力：

*   **文件范围建议**：建议可以修改整个文档中的代码，同时处理更改变量名或更新不同函数定义等任务。
*   **行内预览**：建议的插入内容会以灰色文本显示在编辑器中，建议的删除内容会以红色高亮并加删除线。
*   **缺失的导入**：超级补全还可以建议在文件顶部添加缺失的导入。
*   **接受**：按 Tab 接受更改，或按 Esc 忽略它们。

## Tab 跳转（Tab-to-Jump）

Tab 跳转是一种流畅的导航工具，会建议文档中下一个合乎逻辑的光标移动位置。

![main.py 中在第 1 行和第 4 行将 math 重命名为 math\_lib 后，第 9 行末尾显示 Tab to Jump 标签，该行的 math.e 仍使用旧名称](images/img-02-ec7341.png)

### 工作原理

Tab 跳转的工作方式如下：

*   **导航**：在 Antigravity 预测你下一次编辑的行尾会出现 **Tab to Jump** 标签，例如在你接受一条建议之后。
*   **接受**：按 Tab 立即将光标移动到该位置。

## 设置

要自定义这些功能，请点击状态栏中的 **Tab Settings**：

*   **编辑器中的建议**：开启或关闭编辑器中的 Tab 建议。
*   **Tab 速度**：控制建议的响应速度：
    *   `Fast`：快速连续地提供建议。这是默认值。
    *   `Slow`：等待更多上下文后再给出建议。
*   **Tab 跳转**：开启或关闭 Tab 跳转。
