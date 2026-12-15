---
title: "浏览器工具（Browser）"
linkTitle: "浏览器（Browser）"
date: 2026-12-15
originalTitle: "Browser"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/tools/browser"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent 可控制内嵌浏览器测试应用、审计可访问性、把设计转为代码，并读取 console 日志和网络流量；日志写入文件供 grep 选择性读取，截图接入文件读取工具，还会提示检测运行中的开发服务器和正确端口。工具包括 Navigate、Click、Type、Scroll、Screenshot、Console Output 和 Network Traffic（网络流量目前仅在 Agent panel 可用），浏览器状态按 workspace 持久化 cookies、`localStorage`/`sessionStorage` 和 IndexedDB。安全上每会话生成随机认证 token、每标签页分配唯一随机 ID，浏览器工具默认需审批，可配为 Manual approval、Allow-listed actions 或 Auto-run，allow/block list 位于 Settings > Agents > Auto-Run。企业可在 MCP Configuration 中开关 browser features 并配置 origin allowlist（留空允许所有来源），但链接点击、重定向和 JavaScript 客户端导航仍可越过该限制。

**保留理由**：记录浏览器工具清单、按 workspace 隔离的持久化范围、审批模式，以及企业 origin allowlist 的配置与绕过边界。

---

浏览器（Browser）

Agent 可以控制网页浏览器来测试应用、审计可访问性、把设计转化为代码等。凭借对控制台日志和网络流量的完全访问，Agent 可以调试问题并自动化全面的测试工作流。

\[图片：Agent 在 Agents Window 中驱动浏览器：它打开应用，点击进入注册，输入邮箱并提交，读取控制台中的错误，修复注册代码，然后再次成功提交。]

> [!NOTE]
>
> 对企业客户，浏览器控制由 MCP 允许列表或拒绝列表管理。

## 原生集成

Agent 会在聊天中显示浏览器操作（如截图和动作），也会显示浏览器窗口本身，可以放在独立窗口中，也可以放在内联窗格中。

浏览器工具经过优化，更加高效并减少 token 用量，同时：

* **高效的日志处理**：浏览器日志写入文件，Agent 可以 grep 并选择性读取。Agent 无需在每次操作后总结冗长输出，只读取自己需要的相关行。这既保留了完整上下文，又最大程度减少 token 用量。
* **图像视觉反馈**：截图直接与文件读取工具集成，因此 Agent 以图像而非文本描述查看浏览器状态。这能更好地理解视觉布局和 UI 元素。
* **智能提示**：Agent 会收到关于浏览器日志的额外上下文，包括总行数和预览片段，帮助它就检查什么做出明智决定。
* **开发服务器感知**：Agent 会被提示检测正在运行的开发服务器并使用正确端口，而不是启动重复的服务器或猜测端口号。

你可以使用 Browser，无需安装或配置任何外部工具。

## 浏览器能力

Agent 可以访问以下浏览器工具：

**Navigate**

访问 URL 并浏览网页。Agent 可以通过访问 URL、跟随链接、在历史中后退和前进以及刷新页面，在网络上任意导航。

**Click**

与按钮、链接和表单元素交互。Agent 可以识别页面元素并与之交互，对任何可见元素执行单击、双击、右键单击和悬停操作。

**Type**

在输入字段和表单中输入文本。Agent 可以填写表单、提交数据，并与表单字段、搜索框和文本区域交互。

**Scroll**

在长页面和内容中导航。Agent 可以滚动以显示更多内容、查找特定元素，并浏览冗长的文档。

**Screenshot**

捕获网页的视觉表示。截图帮助 Agent 理解页面布局、验证视觉元素，并为你提供浏览器操作的确认。

**Console Output**

读取浏览器控制台消息、错误和日志。Agent 可以监控 JavaScript 错误、调试输出和网络警告，以排查问题并验证页面行为。

**Network Traffic**

监控页面发出的 HTTP 请求和响应。Agent 可以跟踪 API 调用、分析请求负载、检查响应状态码，并诊断网络相关问题。此功能目前仅在 Agent panel 中可用，布局（layout）中即将推出。

## 会话持久化

浏览器状态根据你的工作区在 Agent 会话之间持久保留。这意味着：

* **Cookies**：认证 cookie 和会话数据在浏览器会话之间保持可用
* **本地存储（Local Storage）**：存储在 `localStorage` 和 `sessionStorage` 中的数据会持久保留
* **IndexedDB**：数据库内容在会话之间保留

浏览器上下文按工作区隔离，确保不同项目保持独立的存储和 cookie 状态。

## 用例

### Web 开发工作流

Browser 与 Figma 和 Linear 等工具一起集成到 Web 开发工作流中。关于把 Browser 与设计系统、项目管理工具和组件库一起使用的完整指南，见 [Web 开发 cookbook](https://docs.grok.com/build/agents-window/guides/web-development)。

### 可访问性改进

Agent 可以审计并改进 Web 可访问性，以满足 WCAG 合规标准。

```text
@browser Check color contrast ratios, verify semantic HTML and ARIA labels, test keyboard navigation, and identify missing alt text
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=%40browser%20Check%20color%20contrast%20ratios%2C%20verify%20semantic%20HTML%20and%20ARIA%20labels%2C%20test%20keyboard%20navigation%2C%20and%20identify%20missing%20alt%20text)

### 自动化测试

Agent 可以执行全面的测试套件并捕获截图用于视觉回归测试。

```text
@browser Fill out forms with test data, click through workflows, test responsive designs, validate error messages, and monitor console for JavaScript errors
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=%40browser%20Fill%20out%20forms%20with%20test%20data%2C%20click%20through%20workflows%2C%20test%20responsive%20designs%2C%20validate%20error%20messages%2C%20and%20monitor%20console%20for%20JavaScript%20errors)

### 设计转代码

Agent 可以把设计转化为带响应式布局的可运行代码。

```text
@browser Analyze this design mockup, extract colors and typography, and generate pixel-perfect HTML and CSS code
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=%40browser%20Analyze%20this%20design%20mockup%2C%20extract%20colors%20and%20typography%2C%20and%20generate%20pixel-perfect%20HTML%20and%20CSS%20code)

### 根据截图调整 UI 设计

Agent 可以通过识别视觉差异并更新组件样式来改进现有界面。

```text
@browser Compare current UI against this design screenshot and adjust spacing, colors, and typography to match
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=%40browser%20Compare%20current%20UI%20against%20this%20design%20screenshot%20and%20adjust%20spacing%2C%20colors%2C%20and%20typography%20to%20match)

## 安全

Browser 作为安全 Web 视图运行，并由作为扩展运行的 MCP 服务器控制。多层保护让你免受未授权访问和恶意操作。Grok Build 的 Browser 集成也已通过多家外部安全审计机构的审查。

### 认证与隔离

浏览器实现了多项安全措施：

* **Token 认证**：Agent 布局在每个浏览器会话开始前生成随机认证 token
* **标签页隔离**：每个浏览器标签页获得唯一随机 ID，以防跨标签页干扰
* **基于会话的安全**：每个新浏览器会话都会重新生成 token

### 工具审批

浏览器工具默认需要你的审批。在 Agent 执行每个操作前审查它。这可以防止意外的导航、数据提交或脚本执行。

你可以在 Agent Settings 中配置审批设置。可用模式：

| 模式 | 描述 |
| :--- | :---------- |
| **Manual approval** | 逐个审查并批准每个浏览器操作（推荐） |
| **Allow-listed actions** | 与允许列表匹配的操作自动运行；其他操作需要审批 |
| **Auto-run** | 所有浏览器操作立即执行而无需审批（请谨慎使用） |

### 允许列表与阻止列表

浏览器工具与 Grok Build 的[安全护栏（security guardrails）](https://docs.grok.com/build/agents-window/agent/security)集成。配置哪些浏览器操作自动运行：

* **允许列表（Allow list）**：指定跳过审批提示的可信操作
* **阻止列表（Block list）**：定义应始终被阻止的操作
* 通过以下位置访问设置：**Settings > Agents > Auto-Run**

允许/阻止列表系统提供尽力而为的保护。由于提示词注入和其他问题，AI 行为可能不可预测。请定期审查自动批准的操作。

> [!WARNING]
>
> 切勿在不受信任的代码或不熟悉的网站上使用自动运行模式。Agent 可能在你不知情的情况下执行恶意脚本或提交敏感数据。

### 浏览器上下文

浏览器在 Grok Build 中作为窗格打开，通过 MCP 工具赋予 Agent 完全控制。

## 推荐模型

Grok Build 推荐使用 Sonnet 5.5 和 Auto 以获得最佳性能。

## 企业用法

对企业客户，浏览器功能通过在 MCP 控制下切换可用性来管理。管理员对每个 MCP 服务器以及浏览器访问有精细控制。

### 为企业启用浏览器

要为你的企业团队启用浏览器能力：

1. 导航到你的 [Settings Dashboard](https://grok.com/dashboard/workspace-settings)
2. 转到 **MCP Configuration**
3. 切换「browser features」

配置完成后，你组织中的用户将根据你的 MCP 允许列表或拒绝列表设置访问浏览器工具。

### 来源允许列表

企业管理员可以配置来源允许列表（origin allowlist），限制 Agent 可以自动导航到哪些站点以及 MCP 工具可以在哪些来源上运行。这为安全和合规提供了对浏览器访问的精细控制。

> [!NOTE]
>
> Browser Origin Allowlist 功能必须先为你的组织启用，然后才会出现在你的仪表板中。请联系你的 Grok Build 客户团队申请访问。

#### 配置

要配置来源允许列表：

1. 导航到你的 [Admin Dashboard](https://grok.com/dashboard/workspace-settings)
2. 转到 **MCP Configuration**
3. 检查 **Browser access control** 让合适的成员使用浏览器自动化
4. 打开 **Browser origin allowlist**
5. 输入你想允许的来源，每行一个（例如 `http://localhost:3000`、`https://internal.example.com`）

> [!NOTE]
>
> 将允许列表留空以允许所有来源。每行输入一个来源。

\[图片：MCP 配置显示浏览器访问控制设为所有成员，以及浏览器来源允许列表，其中三个来源每行一个]

#### 行为

配置来源允许列表后：

* **自动导航**：Agent 只能使用 `browser_navigate` 工具访问与允许列表中来源匹配的 URL
* **MCP 工具执行**：MCP 工具只能在允许列表中的来源上运行
* **手动导航**：用户仍可手动把浏览器导航到任何 URL，包括允许列表之外的来源（用于查看文档或检查外部站点）
* **工具限制**：一旦浏览器位于不在允许列表中的来源，浏览器工具（click、type、navigate）会被阻止，即使用户是手动导航到那里的

#### 边缘情况

来源允许列表提供尽力而为的保护。请注意以下行为：

* **链接导航**：如果 Agent 点击允许域名上的链接并导航到未允许的来源，该导航会成功
* **重定向**：如果 Agent 导航到允许的来源，而该来源随后重定向到未允许的来源，该重定向会被允许
* **JavaScript 导航**：从允许来源到未允许来源的客户端导航（通过 `window.location` 或类似方式）会成功

> [!WARNING]
>
> 来源允许列表限制 Agent 的自动导航，但无法阻止所有导航路径。请定期审查允许列表，并考虑允许访问可能重定向或链接到外部站点的域名所带来的安全影响。

## 相关

* [浏览器工具帮助](https://docs.grok.com/build/agents-window/help/ai-features/browser)
