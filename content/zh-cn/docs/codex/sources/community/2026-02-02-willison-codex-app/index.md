---
title: "介绍 Codex 应用"
linkTitle: "Willison 谈 Codex 应用"
date: 2026-02-02
originalTitle: "Introducing the Codex app"
sourceUrl: "https://simonwillison.net/2026/Feb/2/introducing-the-codex-app/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客（链接评论），作者发布前有几天的预览权限，文中大段引用官方公告。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、日期行和页尾侧栏。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者评论 OpenAI 新发布的 macOS 版 Codex 应用：它是 Codex CLI 之上的界面，新增对 skills 的一等支持和用于定时任务的 Automations。应用用 Electron 和 Node.js 构建，Automations 的状态存在 SQLite 数据库里（作者列出了 automation_runs、automations、inbox_items 等表）；Automations 目前只在电脑开机时运行，云端版本「coming soon」。作者转述 OpenAI 的 Alexander Embiricos 在 Hacker News 上的说法：Windows 版需要时间，因为 Windows 的沙箱原语较少。作者认为 Codex 与 Claude Code 一样，本质上是披着编程工具外衣的通用 agent harness。

**保留理由**：给出官方公告之外的实现细节（Electron、SQLite 表结构）和 Windows 版延迟原因的出处。

---

**[介绍 Codex 应用](https://openai.com/index/introducing-the-codex-app/)**。OpenAI 刚为他们的 Codex 编程 agent 发布了一款新的 macOS 应用。我拿到了几天的预览权限——这是一个扎实的应用，在 Codex CLI agent 的能力之上提供了好用的界面，并增加了一些有意思的新功能，其中最突出的是对 [Skills](https://developers.openai.com/codex/skills) 的一等支持，以及用于运行定时任务的 [Automations](https://developers.openai.com/codex/app/automations)。

![一张 macOS 桌面应用的截图，深色侧边栏、浅色主内容区。左侧边栏显示导航项「New thread」「Automations」「Skills」，以及一个「Threads」分区，其中有两个项目文件夹：「local-codex-scratch」，任务为「Reply to greeting task 2h」和「List Codex.app contents 3h」；以及「shot-scraper」，任务为「Validate tests on dependency... 3h」、「Document shot-scraper CLI usage 18h」（高亮）和「Run this: uv run pytest -x 1d」。左下角显示「Personal」。顶栏显示「Document shot-scraper CLI usage shot-scraper」，以及「Open」和「Commit」下拉按钮。主内容区显示一段对话：用户消息「Build a skill describing how to use the shot-scraper CLI tool」，随后是助手回复：「I'll use the skill-creator skill, scan the repo for existing shot-scraper docs/commands, then draft a concise skill in this workspace and sanity-check it.」，然后「I've confirmed the skill-creator scripts exist. Next I'll inspect the CLI entrypoint and docs, then scaffold a skill under skills/ in this repo.」，然后「I've scaffolded skills/shot-scraper-cli/. I'll now replace the template SKILL.md with a task-focused skill and add a compact CLI reference under references/.」，然后「I'll run the skill packager/validator next to ensure the new skill structure is valid.」，然后「Done — I created and packaged the skill. Key outputs: • Skill definition: SKILL.md • Compact reference: cli-reference.md • Packaged skill: shot-scraper-cli.skill」。底部显示输入框，占位符为「Ask for follow-up changes」，下拉项「+ Custom Medium」，以及「Local」和「main」分支标识。](images/img-01-d25b03.jpg)

这个应用用 Electron 和 Node.js 构建。Automations 把状态记录在 SQLite 数据库中——用 `uvx datasette ~/.codex/sqlite/codex-dev.db` 探索时，它是这样的：

![浅灰色背景上的数据库结构文档，显示三张表：「automation_runs」（青色带下划线的链接），斜体列为「thread_id, automation_id, status, read_at, thread_title, source_cwd, inbox_title, inbox_summary, created_at, updated_at, archived_user_message, archived_assistant_message, archived_reason」，以及「1 row」；「automations」（青色带下划线的链接），斜体列为「id, name, prompt, status, next_run_at, last_run_at, cwds, rrule, created_at, updated_at」，以及「1 row」；「inbox_items」（青色带下划线的链接），斜体列为「id, title, description, thread_id, read_at, created_at」，以及「0 rows」。](images/img-02-97b0f5.jpg)

这里是该数据库在 [Datasette Lite](https://lite.datasette.io/?url=https%3A%2F%2Fgist.githubusercontent.com%2Fsimonw%2F274c4ecfaf959890011810e6881864fe%2Fraw%2F51fdf25c9426b76e9693ccc0d9254f64ceeef819%2Fcodex-dev.db#/codex-dev) 中的交互式副本。

公告让我们得以一窥 Codex 整体的一些使用数字——假日期间的激增值得注意：

> 自 GPT‑5.2-Codex 在 12 月中旬发布以来，Codex 的整体使用量已经翻倍；过去一个月里，有超过一百万开发者使用过 Codex。

Automations 目前有一项限制：只有在你的笔记本电脑开机时才能运行。OpenAI 承诺基于云的 Automations 很快就会推出，这将解除这一限制。

他们选择 Electron，是为了将来能面向其他操作系统，Windows 版「[coming very soon](https://news.ycombinator.com/item?id=46859054#46859673)」（很快就会推出）。OpenAI 的 Alexander Embiricos [在 Hacker News 的帖子里](https://news.ycombinator.com/item?id=46859054#46859693)指出：

> 我们还需要一些时间，才能在 Windows 上把真正可靠的沙箱做出来，因为那里的操作系统级原语更少。

和 Claude Code 一样，Codex 实际上是披着程序员工具外衣的通用 agent harness。OpenAI 在这里承认了这一点：

> Codex 建立在一条简单的原则上：一切由代码控制。agent 在推理和产出代码方面越强，它在各种技术与知识工作上的能力就越强。[...] 我们一直专注于把 Codex 打造成最好的编程 agent，这也为它成为能胜任编写代码之外的广泛知识工作任务的强 agent 打下了基础。

Claude Code 不得不[改名为 Cowork](https://simonwillison.net/2026/Jan/12/claude-cowork/) 才能更好地覆盖通用知识工作的场景。OpenAI 大概可以做到用 Codex 这一个名字兼顾两者。

OpenAI 还让 Codex 在免费套餐和 [Go](https://simonwillison.net/2026/Jan/16/chatgpt-ads/) 套餐上「限时」可用（更新：Sam Altman [说是两个月](https://x.com/sama/status/2018437537103269909)），在此期间他们还把付费用户的速率限制翻倍。
