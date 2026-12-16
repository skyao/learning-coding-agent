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

## 引言

2026 年 12 月 9 日的 Codex CLI 0.175.0 中，加入了**从脚本在云端运行 Codex 的 `codex exec --cloud`**。

> 使用 `codex exec --cloud` 从脚本运行云端任务，恢复已有的云端线程，并以 JSON 流式输出结果。  
> （[Codex 更新日志](https://developers.openai.com/codex/changelog/) 0.175.0）

此前 `codex exec` 是在自己的 PC 内运行的。加上 `--cloud` 后，会在 **OpenAI 侧的云端工作环境**中执行命令。

本文总结从 Windows PC 实际运行 3 次后了解到的情况。

- 尝试的环境：Windows 11 / Codex CLI 0.178.0 / 用 ChatGPT Plus 登录
- （文章草稿使用了 AI）

## 先给结论

![用图解说明 `codex exec --cloud` 会发生什么](images/img-01-9ac732.png)  
*图解是用 Codex 的图像生成制作的*

| 尝试的事 | 结果 | 花费时间 |
| --- | --- | --- |
| 让它调查云端环境 | Linux / Python 3.12 / 3 个 CPU | 约 37 秒 |
| 传入本地的 2 个 Python 脚本并执行 | 得到与 PC **完全相同的结果** | 约 2 分 16 秒 |
| 从上次继续同一对话 | 上次创建的文件**仍然存在** | 约 18 秒 |

即使不连接 GitHub 仓库也能运行。

## 准备：升级到 0.175.0 以上

```
npm install -g @openai/codex@latest
codex --version   # codex-cli 0.178.0
```

有一个注意点。在 0.175.0 中，**原有的 `codex cloud` 和 `codex apply` 已被删除**。

> 移除了旧版 `codex cloud` 和 `codex apply` 命令。非交互式的云端运行请使用 `codex exec --cloud`。

照旧文章输入 `codex cloud` 也不会运行，请使用 `codex exec --cloud`。

## 尝试 1：调查云端内部

```
$null | codex exec --cloud --json --skip-git-repo-check "日本語で答えて。このクラウド環境で python3 -c 'import platform,sys;print(platform.platform(), sys.version)' と nproc を実行し、結果をそのまま教えて。"
```

返回的答案（JSON 的最后一条消息）：

```
Linux-6.18.64-x86_64-with-glibc2.41 3.12.14 (main, Aug 25 2026, 14:00:49) [Clang 22.1.3 ]
3
```

即使从 Windows PC 输入，运行的是 **Linux 的云端环境**。

> 在 PowerShell 中开头加上了 `$null |`。不加的话 Codex 有时会等待后续输入而停住。加上后也会显示 `Reading additional input from stdin`，但会继续前进。

## 尝试 2：传入本地脚本在云端运行

这是正题。

本地有 2 个用于整理销售 CSV 并汇总到 Excel 的 Python 脚本（制作示例数据的 `make_sample.py` 和汇总的 `report.py`）。  
我试了**不在 PC 上安装 pandas**，在云端确认是否能运行。

文件可以**通过标准输入（stdin）一起传入**。`codex exec` 在同时有提示词和 stdin 时，会把 stdin 作为 `<stdin>` 块追加到请求文中。

```
$src = "=== make_sample.py ===`n" + (Get-Content -Raw make_sample.py) +
       "`n=== report.py ===`n" + (Get-Content -Raw report.py)

$src | codex exec --cloud --json --skip-git-repo-check "日本語で答えて。stdin の2つのPythonファイルを作業用フォルダに保存し、pandas と openpyxl を入れて、make_sample.py → report.py の順に実行して。report.py の出力をそのまま貼り、できた xlsx のシート名一覧を確かめて教えて。コードは直さないで。"
```

返回的答案：

```
読み込み 6 ファイル / 302 行
集計に使った行 281 / 要確認 21(理由: {'重複の疑い(同じ内容の行)': 9, '空行': 6, '金額が空': 6})
売上合計 1,492,500 円 → /workspace/output/売上レポート.xlsx
```

```
['月別', '商品別', '担当別', '明細', '要確認']
```

**与在 Windows PC 上运行时一分钱都不差、结果相同**。  
pandas 和 openpyxl 据说云端环境一开始就装有。

我感觉到，**不用搭建环境就能委托确认**「在自己 PC 上能跑，在别的环境也能跑吗？」很方便。

## 尝试 3：从上次继续

`codex exec --json` 的第一行会输出对话的 ID。

```
{"type":"thread.started","thread_id":"6b222b4d-...."}
```

把这个 ID 传给 `codex exec resume --cloud`，就能继续同一个云端对话。

```
$null | codex exec resume --cloud --json --skip-git-repo-check <thread_id> "さっきの /workspace はまだ残っている？ ls /workspace/output の結果と、売上レポート.xlsx の「月別」シートの中身を表で見せて。"
```

```
はい、/workspace はまだ残っています。

| 月 | 本店 | 駅前店 | 合計 | 前月比 |
|---|---:|---:|---:|---:|
| 2026-10 | 247,400 | 277,000 | 524,400 | |
| 2026-11 | 246,600 | 207,900 | 454,500 | -13.3% |
| 2026-12 | 257,900 | 255,700 | 513,600 | +13.0% |
```

上次创建的文件仍然存在，**没有重新创建而是直接读取**了。18 秒返回。

## 注意到的事

- **`--json` 中没有输出在云端执行的命令**  
  本地的 `codex exec --json` 中，执行的命令也会逐条输出。而在云端，输出的只有 Codex 的消息。执行了什么只能阅读 Codex 的报告。
- **token 数显示为 0**  
  最后的 `turn.completed` 的 `usage` 全是 0。云端的用量似乎在这里看不到。
- **生成文件的接收方式尚未确认**  
  答案中出现了 `sandbox:/workspace/output/売上レポート.xlsx` 这样的链接，但没找到从 CLI 下载到 PC 的方法。
- **注意发送的内容**  
  通过 stdin 传入的文件会发送到云端。含有业务数据或机密信息的文件不要传入。本次只有虚构数据。

## 总结

- 通过 `codex exec --cloud`，**可以从脚本在云端运行 Codex**（0.175.0 以后）
- 旧的 `codex cloud` / `codex apply` 已不能使用
- 本地文件**可以通过 stdin 传入**。不连接仓库也能运行
- 用 `codex exec resume --cloud <thread_id>` 可以从上次继续，工作文件夹也会保留
- 为确认「在别的环境也能跑吗」而不用搭建环境就能使用，这是最让人高兴的

上一篇文章写了从 Claude Code 向 Codex 委托工作的方法。  

<https://zenn.dev/job/articles/claude-codex-handoff>

<https://zenn.dev/job/articles/claude-codex-handoff>  
接下来想试试从 Claude Code 调用 `codex exec --cloud`，在 **PC 之外**确认的形式。
