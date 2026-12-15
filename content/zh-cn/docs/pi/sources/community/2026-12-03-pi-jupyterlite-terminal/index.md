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
translation: 待翻译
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
