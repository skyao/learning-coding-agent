---
title: "Pi 文档：RPC 模式"
linkTitle: "RPC 模式"
date: 2026-11-04
originalTitle: "RPC Mode"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/rpc.md"
altUrls: ["https://docs.pi.dev/latest/rpc"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [产品形态]
products: [pi]
updatedAt: "提交 b2cb629237（2026-11-04）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/rpc.md；文档站 docs.pi.dev/latest/rpc 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：RPC 模式让 Pi 作为长驻子进程运行，通过 stdin/stdout 上的 JSON 记录（JSONL）控制，用于跨语言集成、进程隔离、IDE 和自定义界面，启动方式为 `pi --mode rpc --no-session`。协议有四类记录：stdin 命令、stdout 的 `response`、会话事件、双向的扩展 UI 记录；命令可带可选字符串 `id`，响应会重复该 `id`。帧格式要求每条记录一个完整 JSON 对象并以 LF 结尾，不能用会把 `U+2028`/`U+2029` 当分隔符的读行器（如 Node.js `readline`）；`prompt` 响应成功只表示提示被接受、排队或已处理，要等 `agent_settled` 才表示 Pi 不会再自动继续。文档还说明了错误响应、关闭流程（关闭 stdin 或 SIGTERM/SIGHUP 触发有序关闭，第二个信号立即退出）、一个 Python 最小客户端，以及对进程内集成建议改用 SDK。

**保留理由**：给出 Pi 作为子进程被外部程序驱动的协议细节（帧、关联、生命周期、关闭），是理解 Pi 与 SDK 两条嵌入路径差异的一手依据。
