---
title: "Pi：运行在 JupyterLite 终端里的编程智能体"
linkTitle: "JupyterLite 里的 Pi"
date: 2026-12-03
originalTitle: "Pi: A Coding Agent in the JupyterLite Terminal"
sourceUrl: "https://notebook.link/blog/pi-coding-agent"
author: "Jeremy Tuloup, Duc Trung Le"
publisher: "Notebook.link"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 产品形态, 安全]
products: [pi]
dateNote: "date 取页面 BlogPosting 的 datePublished（UTC；页面显示 December 3, 2026）。"
---

{{< source-info >}}

**收录说明**：Notebook.link（JupyterLite 托管服务）的厂商博客，作者为 QuantStack 的 Jeremy Tuloup 与 Duc Trung Le，介绍其 AI Assistant 加载项中的 Pi 浏览器集成。直接下载网页，用 extract.py 抽取正文；删去标题、日期、作者头像与简介，去掉标题的锚点符号；页面内嵌 3 段视频（页面未给标题），按原位置改为视频占位行（说明由收集者拟定），链接指向视频原地址；站内链接改为绝对地址。原文存为 original.md。

**内容摘要**：Notebook.link 团队介绍 Pi 已可在其 JupyterLite 终端中运行，整个 agent 在浏览器内执行，无需服务器或容器，项目文件位于 `/drive`。除文件工具与 bash 外，Pi 还可通过 `discover_commands` 和 `execute_command` 驱动 JupyterLab（创建 notebook、编辑和运行单元格、调整界面），单元格改动以 diff 呈现，可接受或拒绝；在写入或编辑文件、运行 shell 或执行列入 Commands requiring approval 的 JupyterLab 命令前，Pi 会询问并可选本次同意、本会话不再询问或拒绝。API key 由 Notebook.link 在页面外注入，JupyterLite 页面只有占位符，Pi 与内核都读不到密钥；会话、设置保存在项目内的 `.pi/agent`，并读取项目的 `AGENTS.md` 与 skills，沿用项目信任提示。目前仍属实验性：JupyterLite shell 没有 Python 和 Node.js，Python 代码只能经 notebook 内核运行，shell 命令串行且结束后才显示输出，Pi 的扩展与文件包不加载，浏览器还保留 `Ctrl+T`、`Ctrl+N`、`Ctrl+W` 快捷键；在普通 JupyterLite 站点可通过 `pip install jupyter-ai-pi-lite-terminal` 并按示例启用终端来添加 `pi` 命令。

**保留理由**：说明 Pi 在纯浏览器 JupyterLite 运行时的集成方式、JupyterLab 工具与密钥隔离机制及明确限制，并给出自行部署到 JupyterLite 站点的安装配置。

---

[Pi](https://pi.dev) 是一个用于终端的最小化编程智能体。它读取和编辑文件、运行 shell 命令，并把会话保存为普通文件。

Pi 现在可用于 [Notebook.link](https://notebook.link) 的 JupyterLite 终端。它完全在 Web 浏览器中、紧挨着你的 notebook 运行，无需设置任何服务器或容器。只需打开一个终端并输入 `pi`：

[视频：Pi 在 Notebook.link 的 JupyterLite 终端中运行](https://notebook.link/blog/img/Blog/pi-coding-agent/pi-terminal.mp4)

## 处理 Notebook

Pi 操作项目的文件，终端在 `/drive` 下显示这些文件。它自带编程智能体的常用工具，外加一些 JupyterLab 特有的工具：

- `read`、`write`、`edit`、`ls`、`find` 和 `grep` 用于处理文件
- `bash` 用于在 JupyterLite 终端的 shell 中运行命令
- `discover_commands` 和 `execute_command` 用于驱动 JupyterLab：创建 notebook、编辑和运行单元格、打开文件等

由于内核也运行在浏览器中，Pi 通过它们运行代码。当 Pi 更改一个单元格时，notebook 会把该更改显示为 diff，你可以接受或拒绝。

## 驱动 JupyterLab

同样的 JupyterLab 命令让 Pi 可以访问界面的其余部分，从主题到面板布局：

[视频：Pi 通过 JupyterLab 命令操作界面](https://notebook.link/blog/img/Blog/pi-coding-agent/pi-drives-lab.mp4)

Pi 在写入或编辑文件、运行 shell 命令，或运行列入 **需要批准的命令（Commands requiring approval）** 设置的 JupyterLab 命令之前会询问。对于每个请求，你可以回答：

- **是**，仅本次调用
- **是，且不再询问**，对该工具（或该 JupyterLab 命令）有效，直到会话结束
- **否**，这会停止运行，让你告诉 Pi 改为做什么

## 开始使用

要在 Notebook.link 上使用 Pi：

1. 用提供商的 API key 配置 [AI 助手（AI Assistant）加载项](https://notebook.link/docs/advanced-features/ai-assistant)，例如 OpenRouter、Anthropic、OpenAI 或 Mistral AI
2. 在你的项目的**插件（Add-ons）**部分打开 **AI 助手（AI Assistant）**
3. 打开项目，然后从启动器打开一个**终端（Terminal）**并输入 `pi`
4. 运行 `/model` 选择你的提供商中的某个模型

无需在终端中输入 API key，因为 Pi 直接使用该加载项的提供商。

你的 API key 同样不会进入 JupyterLite。JupyterLite 页面只有一个占位符，Notebook.link 在页面之外把密钥添加到请求中。因此，Pi 和在核心里运行的代码都无法读取你的密钥。

## 命令、模型与会话

浏览器中的 Pi 与电脑终端中的 Pi 具有相同的界面，包括其命令、模型选择和思考级别。输入 `/` 列出命令：

[视频：Pi 在浏览器终端中的命令与模型选择界面](https://notebook.link/blog/img/Blog/pi-coding-agent/pi-commands.mp4)

Pi 将其会话和设置作为文件保存在项目的 `.pi/agent` 文件夹中。运行 `pi -c` 继续最近的会话，或运行 `pi -r` 选择要恢复的会话。

Pi 还会读取 `AGENTS.md` 文件，以及 `.agents/skills` 和 `.pi/skills` 中的技能（skills），与它在你的电脑上所做的一样。这使得可以把针对智能体的说明和技能与项目的 notebook 一起共享。在加载项目的 `.pi` 和 `.agents` 文件夹之前，Pi 会询问你是否信任它。

## 工作原理

Pi 用 TypeScript 编写，通常配合 Node.js 运行。[jupyter-ai-pi-lite](https://github.com/jupyter-ai-contrib/jupyter-ai-pi-lite) 项目则让它在浏览器中运行，基于 [JupyterLite 终端](https://github.com/jupyterlite/terminal)及其 [cockle](https://github.com/jupyterlite/cockle) shell。

`pi` 命令显示 Pi 自身的交互式界面，并保留 Pi 的智能体循环：上下文压缩、技能、提示模板、引导（steering）和后续消息（follow-up messages）。Pi 的文件工具作用于 JupyterLab 文件，其 `bash` 工具在 cockle 中运行命令。

该项目建立在 [jupyter-ai-lite](https://github.com/jupyterlab/jupyter-ai-lite) 之上，后者提供了在浏览器中配合 Jupyter 运行的 AI 智能体的构建模块。

## 当前限制

这仍是实验性的，一些事情与在你的电脑上不同：

- JupyterLite 终端的 shell 没有 Python 或 Node.js。Pi 改为通过 notebook 和内核运行 Python 代码。
- shell 命令一次运行一个，并在结束时显示其输出。
- Pi 扩展和来自文件的包在浏览器中不会加载。
- 浏览器保留一些快捷键，例如 `Ctrl+T`、`Ctrl+N` 和 `Ctrl+W`。在 macOS 之外，Pi 改用 `Alt` 快捷键。

## 在你自己的 JupyterLite 站点中使用 Pi

Pi 并非 Notebook.link 专属。要把 `pi` 命令添加到自己的 JupyterLite 站点，请在构建环境中安装以下包：

```
pip install jupyter-ai-pi-lite-terminal
```

然后在 `jupyter-lite.json` 文件中启用终端：

```
{  
  "jupyter-lite-schema-version": 0,  
  "jupyter-config-data": {  
    "terminalsAvailable": true  
  }  
}
```

在普通 JupyterLite 站点中，在 Pi 里运行 `/login` 来添加 API key。密钥随后存储在浏览器中。更多细节请查看[文档](https://github.com/jupyter-ai-contrib/jupyter-ai-pi-lite/blob/main/docs/index.md)。

## 试一试

在 [Notebook.link](https://notebook.link) 上打开一个项目，打开 AI 助手（AI Assistant）加载项，打开终端并输入 `pi`！

欢迎在 [jupyter-ai-pi-lite 仓库](https://github.com/jupyter-ai-contrib/jupyter-ai-pi-lite) 中提供反馈、提交 issue 和 pull request。

## 致谢

非常感谢 Mario Zechner 以及 [Pi](https://github.com/earendil-works/pi) 的贡献者创造了这样一个好用的编程智能体。

感谢 Ian Thomas 创造了 JupyterLite 终端和 cockle，使在浏览器中运行 Pi 成为可能。感谢 Duc Trung Le 在 Notebook.link 中集成 Pi，以及 Nicolas Brichet 对 jupyter-ai-pi-lite 和 jupyter-ai-lite 的贡献。💛
