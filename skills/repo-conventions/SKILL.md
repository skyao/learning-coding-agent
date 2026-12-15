---
name: repo-conventions
description: 编程智能体学习笔记仓库的通用约定：git 提交与推送、路径写法、本机 shell 的坑。收集、翻译、分析各阶段都适用；开始任何一项工作前读一遍。由 learning-personal-agent 的同名 skill 复制而来（2026-12-01），随仓库保存，换机器、换用户也能看到。
---

# 仓库通用约定

**来源说明（2026-12-01）**：本仓库的 skill 由 learning-personal-agent 的同名 skill 改造而来。文中带日期、提到 Muse、Poke、WorkBuddy 等产品的经验，是在那个仓库里积累的，作为做法的依据保留；本仓库自己的经验以后照样加日期写进来。

收集（`skills/collect-sources/`）、分析（`skills/analyze/`）等 skill 只写各自阶段的流程；几个阶段都会遇到的约定写在这里。新发现的通用经验也写在这里，不写进某台机器的本地记忆：用户会在不同机器上、用不同用户操作这个仓库，本地记忆换环境后就没有了（用户 2026-11-14 决定）。

## 提交与推送

- 直接在 `main` 上提交、推送（这个仓库的习惯）。提交信息用「阶段: 内容」格式，如 `collect: muse 5 篇`、`analysis: workbuddy 总览与 11 个主题`、`sources: …（某某分析中发现）`、`analyze: progress.md 记入…`。资料页的修改与分析页、进度文件分开提交。
- 多个会话可能同时在同一工作区改文件（2026-12-15 收集 DeepSeek Harness 时，工作区里出现其他会话尚未提交的 pi、codex、industry 改动）。提交时只 `git add` 本次改动的具体路径，不要用 `git add -A` 或通配把别的会话的未提交文件带进来。
- **推送被拒时先 fetch 再 rebase。** 常有多个会话同时往 `main` 推送（例如一个会话在分析，另一个在收集）。推送被拒（non-fast-forward）时：
  1. `git fetch`，用 `git log --oneline HEAD..@{u}` 和 `git diff --stat HEAD...@{u}` 看远端多了什么；
  2. 确认远端改动与本次改动的文件不重叠后，`git rebase @{u}` 再推送；不用 merge，不用 force；有重叠时停下来告诉用户；
  3. 分析阶段 rebase 之后，重新运行 `inventory.py product <product> --new`：远端新收的 industry 资料可能涉及正在分析的产品。
  4. 报告里告诉用户远端有并行提交。

  依据：2026-11-13 WorkBuddy 分析提交时推送被拒，原因是远端多了另一个会话的 Muse 收集提交；按上面的做法 rebase 后推送成功，`--new` 仍为 0 篇。

## 路径

- 不在 skill、任务说明、脚本里写死 home 路径（如 `/home/sky`、`/home/claude`）。写 `$HOME/...` 或相对仓库根目录的路径；Python 脚本里用 `os.path.expanduser("~")`，或者从脚本自身位置推出仓库根目录（用户 2026-11-14 决定，此前 home 路径变动导致子 agent 读错目录）。
- 临时文件放会话的临时目录（scratchpad），不放进仓库。并行的子 agent 共用同一个临时目录，文件名要带上区分用的前缀。

## 构建

- **`npm run build` 报 `binary with name "npx" not found` 时，先看 `node_modules/` 在不在。** 这个报错来自 Hugo 的 PostCSS 管道：本仓库的 `postcss-cli` 是 devDependency，`node_modules/.bin` 里没有时就退到用 `npx` 装，找不到就报这句，与 npx 本身是否可用无关。在仓库根目录跑 `npm install`（几十秒）后重跑即可，`node_modules/` 不进仓库（2026-11-28 批量翻译后校验时遇到）。

## 本机 shell 的坑

- **临时函数别用一两个字母的名字。** 用户的 zsh profile 把 `g` 等短名字定义成了别名，写 `g(){ ...; }` 会报 `defining function based on alias 'g'` 和 `parse error near '()'`，整条命令都不执行。用 `chk`、`vrf` 这类名字（2026-11-13 WorkBuddy 分析中遇到）。
- **`grep` 是 ugrep。** 带长上下文的中文正则会超出复杂度限制；核对用 `/usr/bin/grep` 或 Python（2026-11-12 Muse 分析中遇到）。
- **zsh 里单独的 `=` 开头的词会被展开。** `echo ===` 报 `=== not found`，整条命令中止（zsh 把 `=word` 当成命令路径展开）。分隔线写 `echo ---` 或加引号 `echo '==='`（2026-11-14 Poke 分析中遇到）。
- **变量别叫 `path`。** zsh 的 `path` 数组和 `PATH` 是绑在一起的，在函数或命令里写 `path=...` 会把 `PATH` 换掉，之后的 `mkdir`、`ls` 全部报 `command not found`。同理不用 `cdpath`、`fpath`、`manpath`。用 `pth`、`url_path` 这类名字（2026-11-28 WorkBuddy 收集中遇到）。
- **zsh 不按空格拆分未加引号的变量。** `for p in "a 1" "b 2"; do set -- $p` 在 zsh 里 `$1` 是整串 `a 1`，后续命令拿到错的参数。成对的值用 zsh 的多变量 for：`for id ts in a 1 b 2; do …; done`（2026-12-01 DeepSeek Harness 收集中遇到）。
- **自动模式下部分抓取会被权限拦下。** 2026-12-01 DeepSeek Harness 收集时，Claude Code 的自动模式拒绝了两类操作：从付费墙页面（SCMP）的内嵌数据里取正文，以及用 Wayback 快照取 403 站点的页面。前者不再尝试；后者用户已长期授权（2026-12-01：抓取资料时总是允许用 Wayback，见 source-page.md「原站拒绝自动访问时」），被拦时先说明这项授权再试一次；本机可在 `.claude/settings.local.json`（不进仓库，换机器要重新加）的 `permissions.allow` 里加 `"Bash(curl * https://web.archive.org/*)"` 和带引号地址的同一写法 `"Bash(curl * \"https://web.archive.org/*\")"`，减少被拦（2026-12-01 加上）。仍被拒时不绕过，把这些资料列进报告，请用户在对话里明确说一句允许（例如「允许用 Wayback 抓取那三篇」）；用户这样说之后同样的命令就放行了。仍被拒时，请用户用 `! <命令>` 自己运行下载命令。2026-12-04 Codex 第二批：查询快照（`archive.org/wayback/available`）和下载快照都被拦，向权限判断说明长期授权后重试仍被拦；用户在对话里说「允许用 Wayback 抓取这 6 篇，以后不用再问」后放行。本机允许规则补了查询接口 `"Bash(curl * https://archive.org/wayback/*)"`（带引号地址同理）。被拦的命令是带 `for` 循环、变量拼地址的复合命令；写成每行一条、地址写全的 `curl` 更容易匹配允许规则。
- **`rm` 的目标别用变量拼。** Claude Code 的安全检查会拦下 `rm -f $D/$1/images/$fn` 这类目标含变量展开的删除（变量为空时可能变成删根目录），而且不能靠权限规则放行。写字面路径，或按提示写成 `"${D:?}"` 的形式（2026-12-01 Pi 收集中遇到）。
- **批量清理脚本只处理本轮新建的目录。** 用通配（如 `industry/sources/*/2026-0[789]-*`）批量改 `original.md` 时，会顺带改到别的产品已入库的页面。先列出本轮新建目录（`git status --short` 中的 `??`）再处理；改完用 `git status` 确认没有已入库文件变成 `M`（2026-12-01 Pi 收集时误改了 DeepSeek 批次两篇，已用 `git checkout` 恢复）。
- 这几条取决于机器配置，换机器后不一定成立；遇到新的差异就补在这里。
