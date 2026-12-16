---
title: "实测 codex exec --cloud：不装环境在云端运行 Python"
linkTitle: "云端 codex exec 实测"
date: 2026-12-16
originalTitle: "Codex CLI の新機能 `codex exec --cloud` を試した｜PCに何も入れずにクラウドで Python を動かす"
sourceUrl: "https://zenn.dev/job/articles/codex-exec-cloud"
author: "makoto（job）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [功能更新, 产品形态, 运行环境]
products: [codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-16）。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人实测文章（日文），作者在文中注明草稿使用了 AI；测试环境为 Windows 11、Codex CLI 0.178.0、ChatGPT Plus 登录。通过 Zenn 文章 API 取正文（body_html 转 Markdown）；删去文末作者卡片、讨论区与目录等网页元素，原文中的链接卡片还原为链接，提示框还原为引用块。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：2026年12月9日发布的 Codex CLI 0.175.0 新增 `codex exec --cloud`，可从脚本在 OpenAI 云端工作环境执行任务，并恢复已有 Cloud thread、以 JSON 流式输出结果。作者在 Windows 11、Codex CLI 0.178.0、ChatGPT Plus 环境下实际运行 3 次：查看云端环境为 Linux / Python 3.12 / 3 个 CPU，耗时约 37 秒；通过 stdin 传入 2 个 Python 脚本在云端执行，结果与本地 PC 完全一致（销售合计 1,492,500 日元、5 个工作表），耗时约 2 分 16 秒；用 `thread_id` 执行 `codex exec resume --cloud` 继续会话，上次生成的文件夹仍然保留，约 18 秒返回。文章还指出 0.175.0 删除了旧的 `codex cloud` 与 `codex apply`，并记录了 `--json` 不显示云端执行的命令、token 用量全部显示为 0、从 CLI 下载生成文件的方法尚未确认、通过 stdin 传入的内容会被发送到云端等限制。

**保留理由**：提供了在 Windows 与 ChatGPT Plus 条件下实际操作 `codex exec --cloud` 的逐次记录、通过 stdin 传文件与恢复会话的具体命令和耗时，以及 JSON 输出缺少命令与用量、文件回传未解决等官方变更说明之外的一手细节。

---
