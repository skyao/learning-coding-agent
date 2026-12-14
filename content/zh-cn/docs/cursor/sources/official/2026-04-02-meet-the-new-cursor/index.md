---
title: "Cursor 3：面向 agent 的统一工作区"
linkTitle: "Cursor 3 新界面"
date: 2026-04-02
originalTitle: "Meet the new Cursor"
sourceUrl: "https://cursor.com/blog/cursor-3"
author: "Michael Truell"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [发布, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；该页的产品演示为 Mux 视频播放器，抽取后写成视频占位行并保留播放地址，没有可下载的图片。

**内容摘要**：文章发布 Cursor 3，一个围绕 agent 从零构建的统一工作区，而不是在 VS Code 分支上继续加功能。新界面天然支持多仓库，本地与云 agent 都列在侧栏，包括从移动端、Web、桌面、Slack、GitHub 和 Linear 发起的会话；云 agent 的演示与截图体验也接入了桌面应用。本地与云之间可快速搬移会话：需要自己改和测时把云会话拉到本地，想让任务在离线或合上笔记本后继续时把本地会话推到云。界面另提供新的 diff 视图用于编辑、审阅、暂存、提交和管理 PR，同时保留文件浏览与完整 LSP 跳转、内置浏览器和市场插件。文中把 Composer 2 称为自家前沿编码模型、使用额度高，并说明按 `Cmd+Shift+P -> Agents Window` 可试用。

**保留理由**：Cursor 3 新界面的官方定位与功能清单，记录了产品从 IDE 转向 agent 工作区的节点，以及本地/云会话互转的具体交互。

---

认识新版 Cursor

Michael Truell & Sualeh Asif

软件开发正在改变，Cursor 也在改变。

过去一年，我们从手动编辑文件，转向与编写我们大部分代码的 agent 协作。随着我们进入[软件开发的第三个时代](https://cursor.com/blog/third-era)——成队的 agent 自主工作、持续交付改进——我们创造软件的方式也将继续演进。

我们正朝着这个未来建设，但要让它成真还有大量工作要做。工程师仍在微观管理单个 agent，努力跟踪不同的对话，并在多个终端、工具和窗口之间跳来跳去。

**我们推出 Cursor 3，一个用 agent 构建软件的统一工作区。** 新的 Cursor 界面让 agent 产出的工作更清晰，把你提升到更高的抽象层级，同时在你需要时可以深入细节。它更快、更干净、也更强大：多仓库布局、本地与云 agent 之间的无缝交接，以及随时切回 Cursor IDE 的选项。

## Cursor 3 有什么新东西

我们最初构建 Cursor 时，选择 fork VS Code 而不是做一个扩展，这样就能塑造自己的界面。到了 Cursor 3，我们又往前走了一步：从零构建了这个围绕 agent 的新界面。

### 所有 agent 集中在一处

新界面天然支持多工作区，让人和 agent 可以跨不同仓库工作。

### 并行运行多个 agent

与 agent 协作现在容易得多。所有本地和云 agent 都出现在侧栏，包括你从移动端、Web、桌面、Slack、GitHub 和 Linear 发起的那些。

云 agent 会生成工作的演示和截图供你验证。这和在 [cursor.com/agents](https://cursor.com/agents) 上得到的体验相同，现在已集成进桌面应用。

[视频：产品演示 2（Mux 播放 ID MbzkSlxi00401DojnK02hRv5KvvG02gefbAVqlyXPrq02dUY）](https://stream.mux.com/MbzkSlxi00401DojnK02hRv5KvvG02gefbAVqlyXPrq02dUY.m3u8)

### 本地与云之间交接的新交互

我们让 agent 在不同环境之间的搬移变得非常快。

当你想在自己的电脑上修改和测试时，可以把 agent 会话从云搬到本地。[Composer 2](https://cursor.com/blog/composer-2) 是我们自己的前沿编码模型，使用额度高，非常适合快速迭代。

[视频：产品演示 3（Mux 播放 ID rLI00h9VY01wkHOBtlYS2Qo7hwQYyQZdUAaKEH02i42hy00）](https://stream.mux.com/rLI00h9VY01wkHOBtlYS2Qo7hwQYyQZdUAaKEH02i42hy00.m3u8)

反过来，你也可以把 agent 会话从本地搬到云，让它在离线时继续运行，或者好让你去做下一个任务。这对耗时较长的任务尤其有用——否则你合上笔记本，它们就会被打断。

[视频：产品演示 4（Mux 播放 ID FLecyOH6DuHcjjhp4o0100yRg9Btlb5M7Y1nJAQzrPJf8）](https://stream.mux.com/FLecyOH6DuHcjjhp4o0100yRg9Btlb5M7Y1nJAQzrPJf8.m3u8)

### 从提交到合并的 PR

新的 diff 视图用更简单的界面让你更快地编辑和审阅改动。准备好后，你可以暂存、提交并管理 PR。

[视频：产品演示 5（Mux 播放 ID biAMUlQFZttEFGwnJAegRjmqBtk02lTV2fQ2MEVfcvpE）](https://stream.mux.com/biAMUlQFZttEFGwnJAegRjmqBtk02lTV2fQ2MEVfcvpE.m3u8)

## 在 Cursor 最好的特性之上构建

Alpha 用户告诉我们，他们喜欢 Cursor 3 的很多地方在于它把 IDE 最好的部分与我们近期在 agent 优先界面中交付的能力结合起来。

### 用文件理解代码

随时通过查看文件深入细节，并在编辑器中借助完整的 LSP 跳转到定义。

[视频：产品演示 6（Mux 播放 ID iW8i21zk5hy00LP4NLuDYBk5INfgVnUw6aeDKOjgJ32g）](https://stream.mux.com/iW8i21zk5hy00LP4NLuDYBk5INfgVnUw6aeDKOjgJ32g.m3u8)

### 内置浏览器

Cursor 可以使用内置[浏览器](https://cursor.com/docs/agent/tools/browser)打开、浏览本地网站并对其发送提示。

[视频：产品演示 7（Mux 播放 ID SUtXsaFq4FV5xh5014P5wAU163tGojX4zoHQH009jWAbI）](https://stream.mux.com/SUtXsaFq4FV5xh5014P5wAU163tGojX4zoHQH009jWAbI.m3u8)

### Cursor 市场上的插件

浏览数百个[插件](https://cursor.com/docs/plugins)，它们通过 MCP、skill、子 agent 等扩展 agent 的能力。一键安装，或搭建自己的私有插件[团队市场](https://cursor.com/docs/plugins#team-marketplaces)。

[视频：产品演示 8（Mux 播放 ID lbKgS0200DGdWs00x401tDEaxtxX1lc1yzFZtqw00oTWPib8）](https://stream.mux.com/lbKgS0200DGdWs00x401tDEaxtxX1lc1yzFZtqw00oTWPib8.m3u8)

## 用 AI 编码的最佳方式

[视频：产品演示 1（Mux 播放 ID wZDJp401r5Xnqz6JK1CpvMiI6x76Pj6zXi5CFUooC6TM）](https://stream.mux.com/wZDJp401r5Xnqz6JK1CpvMiI6x76Pj6zXi5CFUooC6TM.m3u8)

借助 Cursor 3，我们已经把基础构件——模型、产品和运行时——准备到位，可以构建更自主的 agent 和更好的团队协作。我们也会继续投入 IDE，直到代码库能够自行运转。

这不会是构建软件的界面最后一次改变。更强的编码模型将解锁新的交互方式。我们很期待继续构建、简化并改造 Cursor，让它成为用 AI 编码的最佳方式。

升级 Cursor，输入 `Cmd+Shift+P -> Agents Window` 即可试用新界面。或者在我们的[文档](https://cursor.com/docs/agent/agents-window)中了解更多。
