---
title: "生成式 UI 命令（/generative_ui）"
linkTitle: "生成式 UI 命令"
date: 2026-12-16
originalTitle: "Generative UI command (/generative_ui)"
sourceUrl: "https://antigravity.google/docs/commands/generative-ui/"
altUrls: ["https://antigravity.google/docs/commands/generative-ui.md"]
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

**内容摘要**：`/generative_ui` 让 Antigravity App 的 agent 用可交互的 HTML 构件回答，而不是只靠文字描述；CLI 不提供该命令。每个构件是单个 HTML 文件，作为对话的 artifact 保存，默认在侧边面板打开，紧凑的小图表可以内联出现在回复中，内联高度上限为 500 像素。该命令运行内置 skill，因此 agent 在需要视觉展示时也可自行使用；构件采用 App 主题颜色，可在侧面板以完整高度打开并导出。构件在隔离框架中运行，不能访问用户文件或 App 其余部分、不能嵌入其他网页，也不能加载外部脚本（Tailwind CSS 脚本除外），图表用 HTML、SVG 或 canvas 绘制；内容在 agent 构建时写入 HTML，代码或数据变化后需让 agent 更新构件。

**保留理由**：说明 `/generative_ui` 生成的 HTML 构件的内联与独立面板两种放置方式、500 像素高度限制以及沙箱、外部脚本和静态快照等具体行为约束。

---

生成式 UI 命令（/generative_ui）

适用于：Antigravity App

让智能体为你展示答案，而不只是描述它。使用 `/generative_ui`，智能体会构建一个交互式构件（widget，例如图表、图形或分步讲解），作为 HTML 产物保存在对话中，供你在侧边面板中打开。紧凑的构件也可以内联出现在对话中。

注意

生成式 UI（Generative UI）在 Antigravity App 中可用。Antigravity CLI 不包含 `/generative_ui`，也无法显示构件。

## 概述

有些答案用视觉方式更容易理解：一个请求如何穿过中间件、两张数据库表如何关联，或改变一个值如何影响结果。借助生成式 UI，智能体在给出解释的同时，用一个可以点击交互的构件来回答。

当你使用 `/generative_ui` 时，智能体会：

*   **构建网页**：每个构件是单个 HTML 文件，带有自己的样式和 JavaScript，作为对话的[产物](https://antigravity.google/docs/artifacts)保存。
*   **选择显示位置**：默认情况下，构件是一个独立产物，你在侧边面板中打开它。紧凑的构件（例如小型图表或绘图）也可以内联出现在智能体的回复中。
*   **匹配你的主题**：构件使用 Antigravity App 的主题颜色，因此与你的浅色或深色主题相匹配。

`/generative_ui` 运行一个内置[技能](https://antigravity.google/docs/skills)，因此当视觉展示有帮助时，即使不使用该命令，智能体也可以使用生成式 UI，例如当你要求「一个可以点击交互的图表」时。

## 创建构件

在消息框输入 `/generative_ui`，后跟你想看到的内容。你也可以输入 `/` 并从菜单中选择 **generative\_ui**。

```prompt
/generative_ui Show a simple left-to-right diagram of a request going from the client through requireApiKey and the bookmarks router to the database, with a toggle for a valid or invalid API key. Use icons, short labels, and no code.
```

在本例中，智能体读取相关代码，构建一个紧凑的构件，并将其嵌入回复中。该图表展示请求的每个阶段，从客户端经过 `requireApiKey` 和书签路由到数据库。一个开关在有效和无效 API 密钥之间切换。使用有效密钥时，请求到达数据库并获得 `200 OK` 响应：

![嵌入 Antigravity App 智能体回复中的请求流构件，Valid Key 与 Invalid Key 开关设为 Valid Key，四个阶段分别以图标表示 Client、requireApiKey、Bookmarks Router 和 Database，由标着 Valid key、Allowed 和 Query 的箭头相连，响应栏显示 200 OK](images/img-01-fb09a8.png)

回复末尾有一张构件产物的卡片，显示其标题和简短摘要。

## 选择内联或独立

默认情况下，智能体将构件作为独立产物分享。仅当构件紧凑且用于说明周围内容时，才会将其内联嵌入。下表比较两种放置方式：

| 放置方式 | 出现位置 | 最适合 |
| --- | --- | --- |
| 独立产物（默认） | 在侧边面板中，最高可使用面板的完整高度 | 仪表板、模拟和应用原型 |
| 内联构件 | 在智能体的回复中，最高 500 像素高 | 小型图表、绘图和讲解 |

要自行选择放置方式，请在请求中说明。例如，要获得内联构件：

```prompt
/generative_ui Show which status code each bookmarks route returns as an inline widget
```

要获得独立产物：

```prompt
/generative_ui Build a multi-tab dashboard of bookmark activity with sample data as a standalone artifact
```

## 在侧边面板中打开构件

每个构件都会保存为 HTML 产物，包括内联构件。要打开它，点击对话中的产物卡片。构件会在侧边面板中打开，你可以在那里以完整尺寸使用它。在本例中，开关设为无效密钥，因此请求在 `requireApiKey` 处停止并返回 `401 Unauthorized` 响应，永远不会到达路由或数据库：

![同一个请求流构件在 Antigravity App 侧边面板中作为产物打开，开关设为 Invalid Key，因此 requireApiKey 阶段显示 401 Rejected，其后的箭头标为 Blocked，Bookmarks Router 和 Database 阶段显示 Skipped，响应栏显示 401 Unauthorized](images/img-02-2ab6f0.png)

对话的产物也列在对话右上角 **Overview** 面板中的 **Artifacts** 下。要保存 HTML 文件的副本，点击产物顶部的 **More actions**（三点菜单），然后点击 **Export Artifact**。导出的文件不包含 Antigravity App 的主题颜色，因此在浏览器中打开时外观可能有所不同。

## 你可以要求什么

生成式 UI 适用于任何在看到并与之交互时会更清晰的内容：

*   **代码与架构图**：可以点击查看的请求流、调用路径、状态机和数据模型。
*   **数据可视化**：你提供的数据或智能体计算出的数据的图表和绘图。
*   **交互式讲解**：展示改变一个值如何影响结果的分步演示和控件。
*   **UI 原型与样机**：在构建之前试玩想法的可点击布局。

例如，要可视化一个数据模型：

```prompt
/generative_ui Visualize the users and bookmarks tables and how they relate
```

要在智能体回复中绘制示例数据图表：

```prompt
/generative_ui Chart how many bookmarks each user has saved, using sample data, as an inline widget
```

要在构建之前为某个界面做原型：

```prompt
/generative_ui Build a clickable prototype of a bookmark manager screen as a standalone artifact
```

## 构件如何工作

构件具有以下行为和限制：

*   **可交互**：按钮、标签页、滑块和其他控件在构件内部运行。使用它们不会向智能体发送消息。
*   **自适应尺寸**：内联构件会增高以适应内容，最高 500 像素。更高的内容在构件内部滚动。如需更多空间，点击构件的产物卡片在侧边面板中打开（可使用面板完整高度），或要求提供独立产物。
*   **沙箱化**：每个构件在隔离的框架中运行。它无法访问你的文件或 Antigravity App 的其余部分，也无法嵌入其他网页。
*   **无外部脚本**：构件无法加载其他站点的脚本，用于样式的 Tailwind CSS 脚本除外。智能体改用 HTML、SVG 或 canvas 绘制图表和图形，而不是外部图表库。
*   **时间点快照**：构件从代码或数据中显示的任何内容，都会在智能体构建它时写入 HTML。在你的代码或数据发生变化后，请让智能体更新该构件。

## 后续步骤

探索相关文档：

*   [产物](https://antigravity.google/docs/artifacts)：了解智能体如何分享计划、差异和其他交付物供你审阅。
*   [MCP Apps](https://antigravity.google/docs/mcp-apps)：将可复用的交互式 HTML 视图附加到插件或 MCP 服务器内的 MCP 工具。
*   [智能体技能](https://antigravity.google/docs/skills)：了解技能如何扩展智能体以及如何调用它们。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
