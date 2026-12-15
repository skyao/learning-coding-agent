---
title: "走查（Walkthrough）"
linkTitle: "走查报告"
date: 2026-12-14
originalTitle: "Walkthrough"
sourceUrl: "https://antigravity.google/docs/walkthrough/"
altUrls: ["https://antigravity.google/docs/walkthrough.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：走查是智能体在完成并验证任务后写出的 Markdown 产物 `walkthrough.md`，概述改动、已检查内容和验证结果。通常覆盖摘要、按文件或功能分组的改动（带可点击文件与行范围链接）、测试内容和验证结果四个领域，布局与标题不固定。智能体在任务完成后创建它，后续相关编辑会更新同一文件；在 Antigravity App 中可从对话里的 Walkthrough 卡片或 Overview 面板打开，CLI 中运行 `/artifact` 或按 Ctrl + R 打开。与实施计划不同，走查不构成阻塞式审核关卡，可通过内联评论或 `.agents/rules/` 下的工作区规则要求补充证据。

**保留理由**：给出走查产物 `walkthrough.md` 的四类内容结构、创建与更新时机、CLI 入口，以及它与实施计划在是否阻塞执行上的区别和用工作区规则约束证据的具体做法。

---

走查（Walkthrough）

适用于：Antigravity App、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

走查是 agent 在完成并验证任务后写出的 Markdown [产物](https://antigravity.google/docs/artifacts)（`walkthrough.md`）。它概述改动了什么、检查了什么，以及验证产生了什么结果，让你无需实时跟随对话的每一步就能审查结果。

## 走查包含哪些内容

走查通常涵盖四个方面：

*   **摘要**：简要概述任务完成了什么，以及你工作区的最终状态。
*   **所做更改**：按文件或功能领域分组的关键编辑，带有指向新建或修改文件及行范围的可点击链接。
*   **测试内容**：agent 执行的测试、边界情况、手动检查或浏览器流程。
*   **验证结果**：agent 运行的确切验证命令及其观察到的输出，例如测试通过/失败摘要、构建输出，或针对 UI 更改嵌入的截图和录屏。

布局和标题并不固定。agent 会根据任务调整结构——例如，在聚焦的代码更改中把测试说明合并到修改文件列表中，省略不适用的章节，或者围绕屏幕、图表和标注说明来组织视觉或研究类的走查。

![在 Antigravity App 侧边面板中打开的走查，显示针对 GET /v1/bookmarks/ 端点的「所做更改」和「验证结果」章节，其中包含 5 项测试通过的 npm test 输出，旁边是生成该走查的对话](images/img-01-9b6769.png)

## 走查的创建或更新时机

*   **任务完成后**：agent 在完成并验证任务后创建 `walkthrough.md`。当你使用 [`/plan`](https://antigravity.google/docs/plan) 进行规划时，验证后生成走查是工作流的一部分；你也可以在任何多步骤任务后请 agent 编写一份走查。
*   **后续工作期间**：当你在同一对话中请求相关的后续编辑或额外检查时，agent 会更新现有的 `walkthrough.md`，而不是创建第二个走查文件。
*   **在哪里打开**：点击对话中的**走查**卡片，或在[概览面板](https://antigravity.google/docs/side-panel#the-overview-panel)的**产物**下选择**走查**，即可在侧边面板标签页中打开它。在 Antigravity CLI 中，运行 [`/artifact`](https://antigravity.google/docs/cli/artifacts)（或按 Ctrl + R）以在终端产物查看器中打开 `walkthrough.md`。

## 截图与录屏

对于浏览器和 UI 任务，agent 可以将截图（以及可用时的录屏）直接嵌入走查中，让你可以结合代码和测试输出一起验证视觉更改：

*   **使用 `/plan` 时**：当你使用 [`/plan`](https://antigravity.google/docs/plan) 进行规划时，系统会指示 agent 在走查中嵌入截图（以及可用时的录屏），以展示 UI 更改和用户流程。
*   **按需**：在任何对话中，请 agent 在浏览器中验证某个页面，并把其构建或检查内容的截图嵌入走查。
*   **媒体如何嵌入**：agent 将每张图片或视频录制保存或复制到对话的产物目录，并使用 Markdown 媒体语法在 `walkthrough.md` 中链接它们，这些媒体会在 Antigravity App 侧边面板中内联渲染。录屏是否可用取决于你的浏览器后端，以及浏览器子智能体是否与该页面进行了交互；详情请参阅[浏览器使用](https://antigravity.google/docs/browser#compare-browser-modes-across-surfaces)和[截图](https://antigravity.google/docs/screenshots)。

![在 Antigravity App 中打开的题为「Google Antigravity 首页走查」的走查，内嵌一张题为「Google Antigravity 首页主视觉区」的 antigravity.google 首页主视觉区浏览器截图，一段概述主视觉区的说明，以及「关键功能与平台入口」章节的开头](images/img-02-e9b7e2.png)

## 要求更多或不同的证据

与[实施计划](https://antigravity.google/docs/implementation-plan)不同，走查是一种信息性摘要，而不是阻塞式的审查关卡——它的卡片不会用**继续（Proceed）**按钮暂停执行（在 Antigravity CLI 的 `/artifact` 选择器中，`walkthrough.md` 也不需要批准或拒绝决定）。当你希望获得更有力的证明、遗漏的边界情况或不同的证据时，可以在走查上留下内联评论，或通过工作区规则设定长期要求。

### 对走查发表评论

使用内联产物评论，请求锚定到走查中某段落的特定后续检查：

1.  在侧边面板中打开**走查**。
    
2.  高亮你想要展开的行或章节（例如**验证结果**块），然后点击**评论**（或按 c）。
    
3.  输入你想要的额外证据，然后点击**添加评论**：
    
    ```text
    Add a test for an expired API key returning 401 and include the updated npm test output here.
    ```
    
4.  你待处理的评论会作为标签（如 **1 条评论**）出现在消息框上方。发送一条后续消息——例如 `Address the comment and update the walkthrough.`——agent 就会运行额外检查并刷新 `walkthrough.md`。
    

有关内联产物评论如何附加到你下一条消息的截图，请参阅[实施计划](https://antigravity.google/docs/implementation-plan)。

### 用工作区规则要求特定证据

如果你的团队期望每个任务都提供相同的验证证明，请在 `.agents/rules/` 下创建[工作区规则](https://antigravity.google/docs/rules)，让 agent 自动遵循你的检查清单，而无需提醒。

例如，保存 `.agents/rules/walkthrough-evidence.md`，包含 YAML frontmatter：

```markdown
---
trigger: model_decision
description: "Apply whenever creating or updating a walkthrough artifact after completing a task."
---

# Walkthrough verification evidence

Whenever you create or update a walkthrough, include:

- The exact test, lint, and build commands you ran along with their pass/fail summary.
- At least one edge-case check covering invalid input or an empty state.
- Desktop and 390px mobile screenshots embedded directly in the walkthrough for any UI change.
- A plain-language summary at the top for reviewers who aren't reading the code diff.
```

使用 `trigger: model_decision` 会在 agent 创建或更新走查时按需加载规则。若要把指令注入每一轮，请改为设置 `trigger: always_on`，或直接把检查清单加入 `AGENTS.md`。

## 阅读走查

走查的设计目标是即使你不写代码也易于阅读——例如，如果你是一名产品设计师、产品经理或财务经理，正在审查一个已完成的任务：

*   **从摘要开始**：在查看细节之前，先检查顶部章节是否描述了你所要求的结果。
*   **检查内嵌视觉内容**：内联查看截图、图表和录屏，无需在本地运行应用即可确认布局、文案或数字。
*   **浏览验证结果中的通过与失败**：查看验证输出（如 `tests 5 | pass 5 | fail 0`），了解实际检查了什么。你不需要阅读**审查**标签页中的代码差异——如果某个场景或数字看起来未经核实，请高亮该部分并在内联评论中用直白语言请 agent 确认。

## 相关页面

*   [产物](https://antigravity.google/docs/artifacts)：跨界面介绍计划、走查、差异和媒体产物。
*   [实施计划](https://antigravity.google/docs/implementation-plan)：在 agent 编辑文件前审查和评论计划。
*   [计划（`/plan`）](https://antigravity.google/docs/plan)：使用结构化规划，在实现前生成计划，在实现后生成走查。
*   [规则](https://antigravity.google/docs/rules)：使用 `.agents/rules/*.md` 或 `AGENTS.md` 编写持久的工作区和全局指令。
*   [截图](https://antigravity.google/docs/screenshots)：将浏览器截图保存为产物，并留下区域评论。
