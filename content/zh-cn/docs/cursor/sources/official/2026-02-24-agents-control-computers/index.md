---
title: "agent 可以操作自己的电脑"
linkTitle: "agent 操作电脑"
date: 2026-02-24
originalTitle: "Cursor agents can now control their own computers"
sourceUrl: "https://cursor.com/blog/agent-computer-use"
author: "Jonas Nelle"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [运行环境, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/；产品演示为 Mux 视频播放器，写成视频占位行并保留播放地址。

**内容摘要**：Cursor 发布新版云 agent，可从 Web、移动端、桌面应用、Slack 和 GitHub 使用；每个 agent 有独立虚拟机与完整开发环境，能测试自己的改动并产出视频、截图、日志等工件，用户也可以接管其远程桌面直接操作和修改。文章称 Cursor 内部合并的 PR 中已有 30% 以上由在云沙箱中自主运行的 agent 创建。内部用例包括：为插件页面每个组件加源码链接（agent 自行录屏点击验证、临时绕过功能开关再恢复、rebase 并压缩成一个提交）、从 Slack 发起复现剪贴板泄露漏洞、把静态的「Read lints」标签改成随诊断结果变化、花 45 分钟完整走查 cursor.com/docs。作者认为 agent 承担大部分实现后，开发者的角色更偏向定方向和决定发布什么。

**保留理由**：云 agent 带 VM 与工件这一形态的首发说明，含 30% 内部 PR 占比和从 Slack 触发、录屏自验的工作流实例。

---

Cursor agent 现在可以操作自己的电脑

Jonas Nelle 与 Alexi Robbins

agent 的能力上限取决于它运行的环境。如果无法使用自己正在创建的软件，agent 就会撞到天花板。

过去几个月，我们在内部通过给 agent 分配带有完整开发环境的独立虚拟机来解决这个问题，并让它们能够测试自己的改动并产出工件（artifact，包括视频、截图和日志），以便你快速验证它们的工作。

今天，我们推出新版 [Cursor 云 agent（cloud agents）](https://cursor.com/agents)，可从你工作的任何地方使用，包括 Web、移动端、桌面应用、Slack 和 GitHub。云 agent 会自行接入你的代码库，并产出可合并的 PR，附带演示其改动的工件。你也可以控制 agent 的远程桌面，使用修改后的软件并自己动手编辑，而无需在本地检出分支。

自我们从 Tab 自动补全转向与 agent 同步协作以来，这是软件构建方式最大的一次转变。在 Cursor 内部合并的 PR 中，现在有超过 30% 由在云沙箱中自主运行的 agent 创建。

![内部合并 PR 中 30% 现由云 agent 创建](images/img-01-8fc005.png)![内部合并 PR 中 30% 现由云 agent 创建](images/img-retry-01.png)

### 自主性的下一层级

本地 agent 让开始生成代码变得容易，但它们很快会遇到冲突，并彼此（也与你）争夺你电脑的资源。云 agent 通过给每个 agent 一个隔离的 VM 消除了这一限制，因此你可以并行运行许多个。

云 agent 还可以在自己的沙箱中直接构建并操作软件，使它们能够迭代到验证自己的输出为止，而不是把第一次尝试就交出去。下面的视频展示了我们早先关于增强计算机操作研究的一个概念验证。

你可以看到 agent 在浏览器中浏览网页、操作电子表格等工具、解读数据并做出决策，以及在复杂的 UI 环境中解决问题。

[视频：产品演示 2（Mux 播放 ID wrHAsAFQOCOtSFRUI74jyRu00nJObZQh1fDVXWbUmOCY）](https://stream.mux.com/wrHAsAFQOCOtSFRUI74jyRu00nJObZQh1fDVXWbUmOCY.m3u8)

agent 录下了自己在 VM 中与桌面应用交互的过程。

### 在 Cursor 内部使用云 agent

过去一个月，我们一直在内部使用云 agent，它改变了我们构建软件的方式。我们不再把任务拆成小块并对 agent 微观管理，而是委派更有雄心的任务，让它们自行运行。

以下是我们使用云 agent 的几种方式：

**构建新功能**

我们用云 agent 帮助构建[插件](https://cursor.com/docs/plugins)，我们最近在 [Cursor Marketplace](https://cursor.com/marketplace) 上推出了它。以下是我们的一条提示词：

> For each component displayed in a given plugin's page, we'd like to include a link to the source code. For skills, commands, rules, and subagents - that's the .md file. For hooks, it's the hooks.json. For mcps, it's the .mcp.json or the manifest where it's defined. As we index all the components of a plugin, keep track of the source file and construct links to that file by way of the underlying github url. Surface this to the frontend and have our frontend link out to github using this icon. Test w/ `https://github.com/prisma/cursor-plugin` locally

agent 实现了该功能，然后录下自己导航到导入的 Prisma 插件并点击每个组件以验证 GitHub 链接。

[视频：产品演示 3（Mux 播放 ID YDsJJOXi2B00ymllL9ft202lX2wNwGs3Nn0001sjmNGreiE）](https://stream.mux.com/YDsJJOXi2B00ymllL9ft202lX2wNwGs3Nn0001sjmNGreiE.m3u8)

agent 录下了自己点击按钮以验证它们链接到正确的源文件。

为本地测试，agent 临时绕过了限制市场页面的功能开关，然后在推送前恢复。它 rebase 到 main，解决了合并冲突，并压缩成单个提交。

**复现漏洞**

我们从 Slack 启动了一个云 agent，提示词是 "Please triage and explain this vulnerability to me in great detail"，后面跟着一段对剪贴板窃取漏洞的描述。当 agent 完成运行时，它在 Slack 线程中回复了关于自己完成了什么的摘要。

![云 agent 复现漏洞](images/img-03-0ba35f.png)

agent 构建了一个 HTML 页面，通过一个暴露的 API 利用该漏洞。它启动了一个后端服务器在本地托管演示页面，并在 Cursor 的应用内浏览器中加载该页面。

视频工件展示了完整的攻击流程：agent 把一个测试 UUID 复制到系统剪贴板，在 Cursor 的浏览器中加载演示页面，点击按钮窃取并显示该 UUID。它还截了一张显示剪贴板窃取成功的截图，并把演示 HTML 文件提交到仓库。

[视频：产品演示 4（Mux 播放 ID VRdPu00jtteEepfoVPQtPrItzi7wisScyUwWGsFSjnq4）](https://stream.mux.com/VRdPu00jtteEepfoVPQtPrItzi7wisScyUwWGsFSjnq4.m3u8)

agent 录下了自己走完整个攻击流程以演示该漏洞。

**处理小修复**

我们让一个云 agent 把静态的「Read lints」标签替换为随 lint 结果变化的动态标签。它为零诊断实现了「No linter errors」，为 N 条诊断实现了「Found N errors」，样式与现有 CSS 匹配。

agent 在 Cursor 桌面应用中测试了两种情况：一个含多个类型错误的文件，和一个没有错误的干净文件。视频工件展示了 agent 验证干净文件有一个展开分组并显示「No linter errors」。

[视频：产品演示 5（Mux 播放 ID HMZCQtw1wjMt8gbNJ8bu8leUCOGIpZnKcJMqcUb3dmo）](https://stream.mux.com/HMZCQtw1wjMt8gbNJ8bu8leUCOGIpZnKcJMqcUb3dmo.m3u8)

agent 录下了自己展示它正确实现了 lint 标签的修复。

**测试 UI**

我们启动了一个云 agent 来检查 [cursor.com/docs](https://cursor.com/docs) 上一切是否正常工作。它花了 45 分钟完整走查我们的文档站。agent 提供了它测试过的所有功能的摘要，包括侧边栏、顶部导航、搜索、复制页面按钮、分享反馈对话框、目录和主题切换。

[视频：产品演示 6（Mux 播放 ID PumvDfhxFARi119W02Ay5PzzGQOCbWiPDhkAYUt4TwNc）](https://stream.mux.com/PumvDfhxFARi119W02Ay5PzzGQOCbWiPDhkAYUt4TwNc.m3u8)

agent 录下了自己在 Cursor 文档站测试 UI 的过程。

既然 agent 能处理大部分实现工作，我们发现开发者的角色更多是设定方向和决定发布什么。

### 接下来

[视频：产品演示 1（Mux 播放 ID B006e9hulodnlhryxf59bzuDVBPU8dFdmSabnuVSpnlM）](https://stream.mux.com/B006e9hulodnlhryxf59bzuDVBPU8dFdmSabnuVSpnlM.m3u8)

我们正在朝[自驾驶代码库（self-driving codebases）](https://cursor.com/blog/self-driving-codebases)的未来构建，在那里 agent 会合并 PR、管理发布并监控生产。我们将从一个开发者用 agent 生成 diff 的世界，走向 agent 端到端交付经过测试的功能的世界。

要完全实现这一转变，需要改进工具、模型和交互模式。我们近期的重点是在许多 agent 之间协调工作，并构建能从过往运行中学习、随着经验积累变得更有效的模型。

从 [cursor.com/onboard](http://cursor.com/onboard) 开始，观看 agent 自行配置并录制演示。或到[文档](https://cursor.com/docs/cloud-agent)了解更多。
