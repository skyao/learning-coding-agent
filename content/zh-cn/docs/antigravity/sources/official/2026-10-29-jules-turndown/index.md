---
title: "Jules 关停通知"
linkTitle: "Jules 关停"
date: 2026-10-29
originalTitle: "Jules Turndown"
sourceUrl: "https://jules.google/docs/changelog/2026-10-29/"
altUrls: []
author: "Google Jules 团队"
publisher: "Google"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [发布, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载 Jules 更新日志条目页，用 extract.py 抽取正文；删去页面日期行与导航。原文存为 original.md，已翻译。

**内容摘要**：Google 宣布 Jules 将于 2026 年 12 月 31 日关停，用户须在 2026 年 11 月 11 日前完成会话，此后至年底 Jules 转为只读。用户可将 Jules 中的账户设置、环境变量、计划任务、连接仓库、记忆、设置脚本及每个会话的提示、计划、活动日志和代码补丁导出到本地文件夹。代码、分支和 PR 仍留在 GitHub，导出仅覆盖 Jules 内的配置和历史；导出需安装 Jules Tools（npm install -g @google/jules）并登录，再在 Antigravity CLI 等 CLI 编码智能体中运行给出的导出提示与脚本。数据保存至 ~/jules-export，其中 env-variables.json 含环境变量值，应保持私密；使用 GitHub 集成者需先连接 GitHub 账号，否则不含仓库数据。

**保留理由**：提供 Jules 关停的精确时间表、只读切换与可迁移数据范围，并附官方导出提示和脚本，是收集资料中唯一的关停一手说明。

---

Jules 关停

我们写信通知你，作为我们统一智能体编程工作的一部分，Jules 将于 2026 年 12 月 31 日关停。你可以在 2026 年 11 月 11 日之前继续完成会话。2026 年 11 月 11 日之后，我们将把 Jules 转为只读，直到年底。

当我们推出 Jules 时，它是一个实验，旨在了解异步编程智能体如何帮助你处理积压工作并更快交付。你用它所构建的东西教会了我们智能体开发的走向，这些经验正在塑造整个 Google 的产品，包括我们智能体优先的平台 Google Antigravity。

你现在可以把 Jules 知道的关于你工作的所有内容导出到本地文件夹：账户设置、环境变量、计划任务、连接的仓库、记忆、设置脚本，以及每个会话，包括其提示、计划、完整活动日志和代码补丁。

你的代码、分支和拉取请求已经存在于 GitHub 中，因此它们会留在原地。导出涵盖存储在 Jules 内部的配置和历史。

要导出，请安装 [Jules Tools](https://jules.google/docs/cli/reference) 并登录：

终端窗口

```
npm install -g @google/jules

jules login
```

然后从你的主目录打开一个 CLI 编程智能体，例如 [Antigravity CLI](https://antigravity.google/product/antigravity-cli)，并粘贴下面的导出提示。该智能体会检查你的设置、运行导出，并告诉你保存了什么。

显示导出提示

导出提示

```
I want to export all my data from Google Jules into a local folder: settings, environment

variables, scheduled tasks, connected repos, memories, setup scripts, and every session (prompt,

plan, full activity log, and code patches). Please do this in order:

1. Setup

- Check whether the Jules CLI is installed (`which jules`). If it isn't, install it with

`npm install -g @google/jules`. If npm isn't installed, tell me and stop.

- Check whether I'm logged in: `security find-generic-password -s jules-cli -a default`

on macOS (metadata only, without -w), or `secret-tool lookup service jules-cli username default`

on Linux. If there's no entry, ask me to run `! jules login` myself. It's an interactive

browser sign-in, so don't try to run it for me. Wait until I say it's done.

- Run `jules remote list --repo`. If it fails with a 401 and asks about GitHub, tell me to

connect my GitHub account at

https://github.com/apps/google-labs-jules/installations/select_target and wait for me to

confirm. If I've never used Jules with GitHub repos, I can skip this; the export will just

have no repo data.

2. Export: save the script below to a file and run it from my home directory. Then tell me what

was exported (the counts it prints) and the full path of the folder. Don't print my access

token or the values in env-variables.json.

Problems someone else already ran into:

- The Jules CLI stores its login in the macOS Keychain (service "jules-cli", account "default")

as "go-keyring-base64:<base64 JSON>". The script decodes that. The access token expires about

an hour after login; if you get 401s on every call, run any `jules` command or ask me to run

`! jules login` again.

- If ListSources returns 401 "missing required authentication credential" but the other calls

work, my GitHub account isn't connected to Jules (see step 1).

- Settings, env vars, repos and memories come from an internal `$rpc` endpoint. Sessions come

from REST endpoints under https://aida.googleapis.com/v1/swebot (/tasks, /tasks/{id},

/tasks/{id}/activities), which are what the CLI itself uses. Both are undocumented, so if a

call starts returning 404/400, tell me which one rather than guessing at fixes.

- The repo list doesn't include setup scripts or test commands; the script recovers them from

each session's code output (repoMetadata). Empty memories responses ({}) just mean there are

no memories.

- The API may return a few more sessions than `jules remote list --session` shows (older ones).

That's expected.
```

```python
import base64, json, pathlib, re, subprocess, sys, urllib.error, urllib.parse, urllib.request

def get_token():

for cmd in [["security", "find-generic-password", "-s", "jules-cli", "-a", "default", "-w"],

["secret-tool", "lookup", "service", "jules-cli", "username", "default"]]:

try:

out = subprocess.check_output(cmd, stderr=subprocess.DEVNULL).decode().strip()

if out.startswith("go-keyring-base64:"):

out = base64.b64decode(out.split(":", 1)[1]).decode()

if out: return json.loads(out)["access_token"]

except Exception: pass

p = pathlib.Path.home() / ".jules/cache/oauth_creds.json"

if p.exists(): return json.loads(p.read_text())["access_token"]

sys.exit("Run `jules login` first.")

TOKEN = get_token()

HEADERS = {"Authorization": f"Bearer {TOKEN}", "Content-Type": "application/json"}

RPC = "https://aida.googleapis.com/$rpc/language_labs.aida.swebot.proto.SweBotService"

REST = "https://aida.googleapis.com/v1/swebot"

OUT = pathlib.Path("./jules-export"); OUT.mkdir(exist_ok=True)

errors = []

def rpc(m, b=None):

req = urllib.request.Request(f"{RPC}/{m}", data=json.dumps(b or {}).encode(), headers=HEADERS, method="POST")

with urllib.request.urlopen(req, timeout=60) as r: return json.loads(r.read().decode() or "{}")

def get(path, **params):

q = ("?" + urllib.parse.urlencode(params)) if params else ""

with urllib.request.urlopen(urllib.request.Request(f"{REST}{path}{q}", headers=HEADERS), timeout=60) as r:

return json.loads(r.read().decode() or "{}")

def paged(fetch, key):

items, token = [], None

while True:

resp = fetch(token)

items += resp.get(key, [])

token = resp.get("nextPageToken")

if not token: return items

def safe(s): return re.sub(r"[^a-zA-Z0-9._-]", "_", s)

def dump(path, obj): path.parent.mkdir(parents=True, exist_ok=True); path.write_text(json.dumps(obj, indent=2))

# Account-level data

dump(OUT / "user-settings.json", rpc("GetUserSettings"))

dump(OUT / "env-variables.json", rpc("ListEnvironmentVariables"))

dump(OUT / "scheduled-tasks.json", rpc("ListScheduledTasks"))

# Repos (sources) and their memories

sources = paged(lambda t: rpc("ListSources", {"pageSize": 100, **({"pageToken": t} if t else {})}), "sources")

dump(OUT / "sources.json", sources)

mem_repos = 0

for src in sources:

sid = src.get("sourceId") or src.get("id") or src.get("name", "").removeprefix("sources/")

try:

mems = paged(lambda t: rpc("ListMemories", {"sourceId": sid, "pageSize": 100, **({"pageToken": t} if t else {})}), "memories")

except urllib.error.HTTPError as e:

errors.append(f"memories {sid}: HTTP {e.code}"); continue

if mems:

mem_repos += 1

d = OUT / "repos" / safe(sid)

dump(d / "memories.json", mems)

(d / "memories.md").write_text("# Memories\n\n" + "\n".join(

f"- {m.get('Fact') or m.get('fact') or m.get('content')}" for m in mems if not m.get("archived")) + "\n")

# Sessions: full detail, activity log, patches, and a readable summary

sessions = paged(lambda t: get("/tasks", pageSize=100, **({"pageToken": t} if t else {})), "tasks")

dump(OUT / "sessions.json", sessions)

setup = {}  # latest setup script / test command seen per repo

patches = 0

for s in sorted(sessions, key=lambda s: s.get("createdAt", "")):

tid = s["id"]; d = OUT / "sessions" / tid

try:

task = get(f"/tasks/{tid}").get("task", {})

acts = paged(lambda t: get(f"/tasks/{tid}/activities", pageSize=100, **({"pageToken": t} if t else {})), "activitySteps")

except urllib.error.HTTPError as e:

errors.append(f"session {tid}: HTTP {e.code}"); continue

dump(d / "session.json", task)

dump(d / "activities.json", acts)

commits = [o["gitCommit"] for o in task.get("outputs", []) if "gitCommit" in o]

for i, c in enumerate(commits, 1):

if c.get("patch", {}).get("unidiff"):

(d / f"patch-{i}.diff").write_text(c["patch"]["unidiff"]); patches += 1

meta = c.get("repoMetadata", {})

if meta.get("environmentSetupScript") or meta.get("testCommand"):

setup[task.get("sourceId") or meta.get("name") or tid] = meta

plan = task.get("latestPlan", {}).get("steps", [])

kinds = {}

for a in acts:

for actor, v in a.items():

if isinstance(v, dict):

for k in v: kinds[f"{actor}.{k}"] = kinds.get(f"{actor}.{k}", 0) + 1

lines = [f"# {task.get('title') or s.get('suggestedTitle') or tid}", "",

f"- **ID:** {tid}", f"- **Repo:** {task.get('sourceId', '')}",

f"- **Status:** {task.get('taskStatus', '')}", f"- **Created:** {task.get('createdAt', '')}",

f"- **Completed:** {task.get('completedAt', '')}", "", "## Prompt", "", task.get("description", ""), ""]

if plan: lines += ["## Latest plan", ""] + [f"{p.get('index', 0) + 1}. {p.get('title', '')}" for p in plan] + [""]

if commits: lines += ["## Code outputs", ""] + [

f"- `patch-{i}.diff`: {c.get('title') or (c.get('commitMessage') or '').split(chr(10))[0]} (branch `{c.get('gitBranchName', '')}`)"

for i, c in enumerate(commits, 1)] + [""]

if pub := task.get("latestPublish", {}).get("commitInfo"):

lines += ["## Published", "", f"- Commit `{pub.get('commitId', '')}` on `{pub.get('branchName', '')}`", ""]

lines += ["## Activity", "", f"{len(acts)} steps (full log in `activities.json`):", ""] + [f"- {k}: {n}" for k, n in sorted(kinds.items())]

(d / "summary.md").write_text("\n".join(lines) + "\n")

for sid, meta in setup.items():

d = OUT / "repos" / safe(sid); d.mkdir(parents=True, exist_ok=True)

if meta.get("environmentSetupScript"): (d / "setup.sh").write_text(meta["environmentSetupScript"] + "\n")

if meta.get("testCommand"): (d / "test-command.txt").write_text(meta["testCommand"] + "\n")

print(json.dumps({"repos": len(sources), "repos_with_memories": mem_repos, "sessions": len(sessions),

"patches": patches, "repos_with_setup_or_test": len(setup),

"error_count": len(errors), "errors": errors[:10]}, indent=2))

print(f"Exported all Jules data to {OUT.resolve()}")
```

你的数据落在 `~/jules-export`：连接的仓库在 `sources.json`，每个仓库一个文件夹，包含其设置脚本、测试命令和记忆；你的设置、环境变量和计划任务保存为 JSON；每个会话一个文件夹，包含便于阅读的 `summary.md`、完整活动日志及其差异。

`env-variables.json` 包含你的环境变量值，因此请保持导出文件夹私密，不要放入你的仓库中。如果你将 Jules 与 GitHub 配合使用，请确保你的 [GitHub 账户已连接](https://github.com/apps/google-labs-jules/installations/select_target)，否则导出不会包含仓库数据。
