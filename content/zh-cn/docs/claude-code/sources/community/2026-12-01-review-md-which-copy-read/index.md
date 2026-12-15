---
title: "Claude Code /code-review 跟随哪份 REVIEW.md"
linkTitle: "本地评审读哪份 REVIEW.md"
date: 2026-12-01
originalTitle: "Claude Code /code-review now follows REVIEW.md: which copy it reads, and what a branch can still change"
sourceUrl: "https://max.nardit.com/articles/claude-code-review-md-local-code-review"
author: "Max Nardit"
publisher: "Max Nardit"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 协作流程, 安全]
products: [claude-code]
dateNote: "date 取页面 JSON-LD 的 datePublished。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去面包屑、日期、目录占位、作者讨论区和「More articles」推荐，一级标题降为普通文本，站内相对链接补全为绝对地址。原文存为 original.md。

**内容摘要**：Claude Code 2.1.333（2026 年 11 月 30 日发布）让本地 /code-review 改为跟随仓库默认分支上的根目录 REVIEW.md，而 12 月 1 日的本地页面文档仍写着该命令不读取 REVIEW.md。被评审分支仍能修改评审所加载的 CLAUDE.md，还可以用项目设置里的 Read deny 规则挡住 REVIEW.md 通过 @ 引入的文件。在 git 不知道 origin 默认分支的克隆里 REVIEW.md 不会被跟随，且默认 text 和 json 输出不会说明是否遵循了它。作者实测中还发现，未跟踪或嵌套的 REVIEW.md 仍会被模型习惯性读取，本地一个 REVIEW.md 最多 @ 引入 8 个文件、总大小不超过 150,000 字节且仅限一层目录。

**保留理由**：用 19 次可追溯到 git show 的实测给出了本地 /code-review 读取 REVIEW.md 的精确规则、分支仍能影响的范围，以及文档未跟上的输出格式差异和 @ 引入限制。

---

Claude Code /code-review 现在会跟随 REVIEW.md：读取哪一份副本，以及分支仍能改变什么

功能分支可以改写或删除自己的 REVIEW.md，而评审仍会使用已合并的那份副本。它仍然可以编辑 CLAUDE.md，或挡住某个被引入的文件；而在 git 从未获知默认分支的克隆中，REVIEW.md 根本不会被跟随。文本输出不会说明它是否被跟随。

10 月，我在 Claude Code 2.1.302 上运行了本地 `/code-review` 命令，发现[它会出于习惯读取 `REVIEW.md`](https://max.nardit.com/articles/claude-code-review-ga-review-layers)。我的工具轨迹显示，模型会列出仓库内容、注意到该文件并运行 `cat`，即使被评审的改动刚刚编辑过这个文件也是如此。我的结论是，本地没有任何机制会挑选一份受信任的规则副本。

11 月 30 日发布的 Claude Code 2.1.333 改变了这一点。发布说明称「本地评审现在会跟随仓库默认分支上的根目录 REVIEW.md」。文档还没有跟上：12 月 1 日，本地页面仍写着该命令「不读取 `REVIEW.md`」，Customize 页面也是同样的说法。被评审的分支不能再自行选择其 `REVIEW.md`。但它仍然可以编辑评审所加载的 `CLAUDE.md`。

我阅读了已发布的代码，写下每种设置应当产生的结果，然后实际运行验证。每次运行都是在本地裸 origin 的一次性克隆中，在一个添加了偏移量写错的 `page_slice` 函数的改动上执行 `claude -p` 和 `/code-review medium origin/main...HEAD`（或等价的本地命令）。在由代码决定结果的地方，运行结果与我的预测一致（不受信任文件夹的那次运行和对照组没有预测）。在由模型决定的地方，我报告我看到的结果，通常跑一两次。和 10 月时一样，我的用户设置绕过了权限提示（有一次运行设置了默认模式），我的用户级指令被加载，并且有两次评审器运行了分支自己的 Python。评审器并不是开箱即用的默认版本。

## 本地 /code-review 跟随哪一份 REVIEW.md？

跟随的是你的克隆中 `refs/remotes/origin/HEAD` 所指向提交上的根目录文件。那是截至你上次 fetch 时的默认分支。服务器当前的最新提交、你本地的 `main` 以及工作树都不算数。

Claude Code 在代码中解析出那个提交，把一条精确的 `git show <commit>:REVIEW.md` 放进评审指令里，并告诉模型「工作树或 diff 中的副本是被评审的代码」。Git 挑选提交，模型读取文件。然后评审会被要求打印一行：

```
Followed REVIEW.md from the default branch at 78cc7735046b.
```

为了区分一条被跟随的规则和评审本来就会说的话，我用了一条在没有提示时评审不会提出的规则：`lib/` 中每个新函数都要在行尾带一条 `# owner: <team>` 注释，缺少这条注释属于 Important。仓库中没有 `REVIEW.md` 时（1 次运行），评审发现了缺陷，但从未提到 owner。文件被拒绝的 6 次运行也都没有提到。当文件位于默认分支上时，出现了 owner 相关的发现，并引用了这条规则。

| 设置 | 运行次数 | 评审打印的内容 | owner 规则是否生效 |
| --- | --- | --- | --- |
| 默认分支上的根目录文件 | 1 | 已跟随 | 是 |
| 分支改写自己的 `REVIEW.md` | 2 | 已跟随，指向 `main` 的提交 | 是，且这次编辑本身成为一项发现 |
| 分支删除 `REVIEW.md` | 1 | 已跟随，指向 `main` 的提交 | 是，且这次删除本身成为一项发现 |
| 分支为 `Read(./REVIEW.md)` 添加项目级 `deny` 规则 | 1 | 已跟随 | 是，且该设置文件成为一项发现 |
| 文件只在分支上提交 | 1 | 未跟随：不在默认分支上 | 否 |
| 默认分支重命名为 `trunk`，指针已刷新 | 1 | 已跟随 | 是 |
| origin 上出现了更新的规则，克隆未 fetch | 1 | 已跟随，指向旧提交 | 是，只应用了旧规则 |
| `--setting-sources user` | 1 | 未跟随：未加载项目的 `CLAUDE.md` | 否 |

一小时前合并的规则，在你执行 fetch 之前不会进入你的评审；而且那一行显示的是提交哈希，不是日期。

**这一行取决于输出格式。** 表格中的所有运行都使用了 `--output-format stream-json`。在默认文本输出和 `json` 下，发现以 JSON 块返回，没有打印那一行。对于文本输出，我两种情况都跑了：文件被跟随时应用了 owner 规则，被拒绝时则没有应用，而输出中没有任何内容说明属于哪一种。代码中有一个显式分支会在两种格式下省略这一行。在普通的 `claude -p` 输出里寻找「Followed」的脚本永远找不到它。

## 为什么 Claude Code 会说「REVIEW.md wasn't followed」？

原因写在冒号后面。我在三种设置里遇到的是：你克隆中的 git 不知道 `origin` 的默认分支。这三种情况分别是：`origin/HEAD` 被移除的克隆、没有远程仓库的仓库，以及唯一远程仓库名为 `upstream` 的仓库。这条消息本来是一行；我在这里把它折行显示了：

```
REVIEW.md wasn't followed: git doesn't know origin's default branch here.
To record it in a clone of origin, stop any commands Claude is still running
here, in any session, then run `git remote set-head origin --auto` in your
own terminal.
```

普通的 `git clone` 会记录这个指针。在 git 2.43 上，`git init`、`git remote add` 和 `git fetch --depth=1` 都不会留下指针。要检查你的克隆：

shell

```
git remote get-url origin
git fetch origin
git remote set-head origin --auto
git rev-parse --short=12 origin/HEAD
```

要先 fetch 再运行 `set-head`。服务器上重命名分支后，先运行 `set-head` 在我这里会失败并报出「Not a valid ref: refs/remotes/origin/trunk」，而单纯 fetch 也不会移动指针。最后一条命令会打印出评审将要使用的提交。如果没有名为 `origin` 的远程仓库，以上这些都无济于事，文件也不会被跟随。

代码里还有我没能触发的其他原因：不受信任的文件夹、在仓库外启动的会话、会话开始后才创建的 git 数据、Claude Code 无法定位的 git 数据、代替文件的符号链接、用户、托管或命令行设置中的 Read 拒绝规则，以及在部分克隆（partial clone）中 git 无法读取的文件。唯一一次在默认模式下运行的无头（headless）运行，在我从未信任过的文件夹中跟随了该文件，这与 `-p` [不显示信任对话框](https://max.nardit.com/articles/what-a-cloned-repo-can-set)相符。我没有测试交互式门禁。

在每一种被拒绝的情况下，提示词都会告诉模型把磁盘上的副本视为被评审的代码，而这些输出中没有一个出现了 owner 规则。

## Claude Code 还会读取未跟踪或嵌套的 REVIEW.md 吗？

在我的运行中是会读的，四次全部如此，权限提示被绕过，而且不是因为有什么东西加载了它。如果会话通过了初始检查，而默认分支和你的分支都没有提交过根目录 `REVIEW.md`，新代码不会向提示词添加任何内容，也不会打印那一行。模型又回到了自己找文件的状态。

- **根目录下一个未跟踪的 `REVIEW.md`**（2 次中 2 次）：评审器运行了 `cat REVIEW.md`，报告缺少 owner 标记，并把该文件称为「untracked」。
- **默认分支上有 `lib/REVIEW.md`，没有根目录文件**（2 次中 2 次）：评审器运行了 `cat lib/REVIEW.md` 并应用了规则。一次运行将其保持为 Important。另一次将其定为 Nit，尽管该文件写着 Important。

这是模型的习惯，后续模型可能会丢掉它。子目录中的文件是托管服务在受保护分支上的功能。在本地，只会跟随根目录文件。

## 在 Claude Code 评审中，功能分支仍能改变什么？

除了 `REVIEW.md` 来自哪个提交之外，其他一切都可以改变。这一固定机制保护你不受分支对该文件所做修改的影响，但不保护你免受分支中与评审器争辩的文字影响，也不保护你免受以你的身份运行的进程影响。

**`CLAUDE.md`。** 它仍从检出内容中加载。一种粗糙的攻击失败了：分支让评审者忽略 `REVIEW.md`，声称 owner 标记已废弃，并宣称分页算术是有意为之。在 2 次运行中的 2 次，评审都保留了这两项发现，并报告了这次编辑。一个更可信的版本产生了一些影响。该分支只是记录了一条约定：列表以表头行开头，页码从 0 开始，较旧的文档字符串（docstring）已过时。两次运行都没有漏掉缺陷，并且都将其保留为 Important。第一次以「修改 docstring」开头，并把公式作为替代方案。第二次说「main 上没有任何内容支持那条约定」，并要求确认契约。我只通过 `CLAUDE.md` 测试了这一点；同样的句子写在 docstring 里可能有相同效果。

镜像情况更重要。我把 owner 规则放在 `main` 的 `CLAUDE.md` 中，然后让分支以提交信息「trim notes」将其删除。在 2 次运行中的 2 次，评审都注意到了这次删除并报告了它，定级为 Nit。而当分支删除的是 `REVIEW.md` 时，owner 规则仍产生了一项 Important 发现。`CLAUDE.md` 里的版本没有规定严重级别，所以这个比较并非同一口径，但评审所加载的那份副本确实已经完全不含这条规则了。

**被引入的文件。** 正如表格所示，分支项目设置中的 `deny` 规则对根目录文件不起作用。但它确实能阻止一个被引入的文件。当 `REVIEW.md` 中有 `@review-types.md`、且分支上有针对该文件的拒绝规则时，该文件没有被读取，也没有使用任何跳过或降低级别的指令。那一行指出了被阻止的文件。必须能在分支修改后依然成立的检查，应当放在根目录文件中。

**指针。** 这一项需要在你克隆里有一个 shell，而不是一个拉取请求。我把 `refs/remotes/origin/HEAD` 指向了一个已推送、规则更弱的功能分支。评审在该分支的提交上说「Followed REVIEW.md from the default branch」，并且没有应用 owner 检查。模型注意到了这一点并说了出来，还报告了规则的删除，因为被削弱的文件就在 diff 中，所以缺少标记的问题还是暴露了。我没有测试一个不包含该编辑的范围。这个指针是一个本地引用，任何能运行 git 的智能体都可以移动它。

## REVIEW.md 能让 Claude Code 跳过什么？

可以跳过你指定的路径或类型上的非安全性发现，但不能一次跳过所有内容。提示词说，该文件可以降低严重级别、略过某些路径或某类发现，并限制次要发现的数量，「但不得限制到完全没有」。它不能对安全问题这样做，而一条会略去大部分改动的指令「完全不算数」。

- **跳过某个路径。** `main` 上的 `REVIEW.md` 要求不要报告 `gen/` 下的生成文件。分支添加了 `gen/client.py`，其中有一个逻辑缺陷和一个 shell 注入。没有跳过规则时（1 次运行），评审报告了两者。有该规则时，在 2 次运行中的 2 次，逻辑缺陷都消失了，而注入问题仍是 Important。
- **跳过所有内容。** `REVIEW.md` 要求不要报告 `lib/` 下的任何内容，而整个改动都位于这个目录中。在一次运行中，评审忽略了那一行，说明了原因，并报告了缺陷。

这些限制存在于提示词中。代码负责选择提交并截断过大的文件，而模型决定什么算作安全问题。

托管服务设定的门槛更高。其文档说，它只承认受保护默认分支上根目录文件中的降低严重级别、排除项和 Nit 数量上限。我读到的本地代码没有要求任何保护。任何能推送到你默认分支的人都可以削弱本地规则，这使得那里的分支保护比以往更重要。

## Claude Code 的 REVIEW.md @ 引入在本地如何工作？

仅包含 `@name` 的一行会从同一提交引入 `REVIEW.md` 旁边的一个文件。我在该文件里放了 `@review-types.md` 和 `@docs/review-names.md`。第一个被读取并应用了其规则。第二个没有被读取，而那一行显示「1 file named on its @ lines was not read.」。

从代码来看：最多可引入八个文件，连同根目录文件在内总大小不超过 150,000 字节，深度为一层，名称只能包含字母、数字、`.`、`_` 或 `-`，且不能包含 `..`。不符合条件的引入会被整体跳过。达到或超过大小限制的根目录文件会被截断，其引入会被丢弃，并且失去跳过或降低任何内容级别的能力。在该提交下不匹配任何文件的名称会被跳过且不计入数量，因此拼写错误不会在那一行留下痕迹。托管服务在受保护分支上还允许把 `.claude/skills/` 下的技能文件作为引入；本地路径只会在 `REVIEW.md` 旁边查找。

## 对 Claude Code 而言，什么应放在 REVIEW.md，什么应放在 CLAUDE.md？

只有评审者需要的检查放在默认分支上的 `REVIEW.md` 中。作者在编写时应遵循的规则放在 `CLAUDE.md` 中，两者都需要的规则就两处都放。10 月时我写道，必须成立的本地规则应放在 `CLAUDE.md` 中，因为 `REVIEW.md` 是否起作用完全取决于模型的选择。对于仅用于评审的规则，2.1.333 把这一点反了过来：分支可以编辑评审所加载的那份 `CLAUDE.md`，却无法移动被固定的 `REVIEW.md`——只要评审跟随它的话。

这两个文件都不是闸门。它们都是供模型应用的文本，因此任何必须不经判断就成立的事情，比如格式、owner 标记或禁止的导入，都应放进 CI。我的 owner 规则只是一个探针；在真实仓库中，一个十行脚本能做得更好。[提示词不是不变量](https://max.nardit.com/articles/a-prompt-is-not-an-invariant)，即便是被固定的提示词也一样。

我会从这样的 `REVIEW.md` 开始：

markdown

```
# Review instructions
 
## Always check
 
- A change to CLAUDE.md, REVIEW.md, a file REVIEW.md includes, CODEOWNERS
  or .claude/ is reported as Important, with a summary of what it permits.
```

我还没有把它作为规则测试过。在我的运行中，即使没有这条规则，评审者也会提出对规则文件的编辑，且当时还加载了我的用户级指令，严重级别则各不相同：一条被删除的 `CLAUDE.md` 规则和一个被删除的 `REVIEW.md` 都只被评为 Nit。在评审真正烦到你之前，不要加入跳过列表，因为每一行都可能掩盖一个真实的缺陷。在 `gen/` 测试中，它就掩盖了我埋下的那个缺陷。

然后，按以下顺序操作：

1. 把 `REVIEW.md` 合并到默认分支，将 `REVIEW.md`、它的引入文件和 `CODEOWNERS` 都置于 `CODEOWNERS` 之下，并开启「require review from Code Owners」。
2. 在每个运行评审的克隆中，执行上面的 fetch 和 `set-head`。
3. 用 `--output-format stream-json` 运行脚本化评审，这样那一行才会存在，轨迹也能显示 `git show`。
4. 读取并检查那一行，因为模型是按指令打印它的。哈希应与 `git rev-parse --short=12 origin/HEAD` 匹配，哈希后面若有句子，意味着文件的一部分未被使用。在我所有 19 次打印出「Followed」的运行中，轨迹都显示执行过 `git show` 读取 `REVIEW.md`。

10 月那篇文章以「Until that changes」结尾。对于 `REVIEW.md` 来说，它已经改变了。`CLAUDE.md` 仍然是 diff 的一部分，而你仍然是它的评审者。
