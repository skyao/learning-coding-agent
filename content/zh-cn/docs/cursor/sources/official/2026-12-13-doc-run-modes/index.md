---
title: "运行模式（Run modes）"
linkTitle: "运行模式"
date: 2026-12-13
originalTitle: "Run modes"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/security/run-modes"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Run Modes 决定 agent 执行工具调用时何时停下来请求批准：Auto-review 让允许清单内的调用直接运行、shell 命令尽量放进沙箱、其余交给跑在 Grok Build 后端的分类器（可在本机做只读的 ReadFile、Grep、Glob、ListDir），另有确定性的 Allowlist 与全部自动的 Run Everything。分类器用小模型（目前 Gemini 3.5 Flash Lite，回退 Haiku），可用 `permissions.json` 的 `autoRun.allow_instructions` 与 `block_instructions` 写自然语言规则，团队 dashboard 配置优先于本机文件。沙箱默认给 workspace 读写、保护 `.git/config`、默认阻断网络；macOS 用 Seatbelt，Linux 用 Landlock 加 seccomp。Cloud Agents 不使用 Run Modes。

**保留理由**：一页讲清审批策略、沙箱与分类器三层如何叠加，以及 Auto-review 的分类器实现与失效时的降级路径，是 harness 权限模型最集中的说明。

---

运行模式（Run modes）

> [!NOTE]
> 在另一个界面上
>
> 本页介绍 Agents Window。终端界面的对应内容见[终端界面中的权限](/build/features/permissions)。

运行模式控制 Grok Build 的 agent 如何执行工具调用，以及 Grok Build 在什么时候打断你、请你批准。

用它来决定 agent 在 shell 命令、MCP 工具和 Fetch 调用上获得多大的自主权。对大多数人来说，最安全又实用的设置是 **Auto-review**（自动审查）。它会运行已知安全的调用，在可能时把 shell 命令放进沙箱（sandbox），并请分类器（classifier）审查其余的一切。

## 选择模式

在桌面应用中，打开 **Settings > Agents > Approvals & Execution**。

| 模式 | 无需询问即运行的内容 | 沙箱 | 分类器 | 适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **Auto-review**（自动审查） | 允许清单（allowlist）内的调用立即运行。其他 shell 命令在可能时于沙箱中运行。不使用沙箱的调用交给 Auto-review 分类器。 | 有，用于 shell 命令 | 有 | 你想减少提示，同时在风险较高的调用运行前经过安全审查。 |
| **Allowlist**（允许清单） | 允许清单中的动作无需批准即可运行。启用沙箱后，受支持的 shell 命令可以在沙箱中运行。 | 可选，用于 shell 命令 | 无 | 你想要确定性的行为，只信任少量重复执行的动作。 |
| **Run Everything**（全部运行） | 每个工具调用都自动运行。 | 无 | 无 | 你接受风险，想要零提示。 |

## Auto-review 如何工作

Auto-review 适用于 shell、MCP 和 Fetch 工具调用。Grok Build 按下面的顺序检查每个调用：

\[图：Auto-review 模式下 agent 动作的执行生命周期。在你的本机上，允许清单内的 shell、Fetch 和 MCP 调用在沙箱之外运行。其他 shell 命令在可能时于沙箱中运行。无法使用沙箱的 shell 命令、执行失败的沙箱化命令以及其他调用，交给 Grok Build 后端上的 LLM 分类器。分类器可以在你的机器上发起只读的 ReadFile、Grep、Glob 和 ListDir 调用。被允许的调用在沙箱之外运行。对于被拦截的调用，agent 会选择另一种做法，或请你批准该动作。]

一条 shell 命令如果在沙箱的文件与网络限制下能正常工作，就算作「可以在沙箱中运行」。需要更多访问权限的命令无法使用沙箱，例如需要完整网络访问、要在工作区（workspace）之外写入或执行特权操作的命令，因此它们转而交给分类器。

如果沙箱化的命令因沙箱限制而失败，例如出现权限错误，agent 可以在沙箱之外重新运行它。这次重跑由分类器审查。

对 shell 命令来说，沙箱是叠加在运行模式之上的一层。它控制受支持的终端命令在哪里运行，而不决定该模式是否使用 Auto-review 分类器。

分类器运行在 Grok Build 后端。为了判断一个调用，它可以在你的机器上发起只读的 `ReadFile`、`Grep`、`Glob` 和 `ListDir` 调用，例如读取该命令要运行的脚本。

当分类器拦截某个调用时，Grok Build 可以尝试另一种做法。如果 agent 认为尽管分类器那样说，这个动作仍然合理，Grok Build 会向你显示批准提示。

> [!WARNING]
> Auto-review 不是安全边界
>
> 分类器可能出错。它可能放行一个你本会拦截的调用，也可能拦截一个你本会放行的调用。

### Auto-review 分类器的要求

Auto-review 的分类器运行在 Grok Build 管理的小模型上。目前它使用 [Gemini 3.5 Flash Lite](/build/agents-window/models/gemini-3-5-flash-lite)，回退模型是 Haiku。

企业的[模型访问控制](/build/agents-window/enterprise/model-and-integration-management#model-access-control)对两者都适用。要为团队保留 Claude 4.5 Haiku 的允许状态。允许它会保持 **Settings > Agents > Approvals & Execution** 中的 Auto-review 可用；当 Gemini 3.5 Flash Lite 被阻止时，Auto-review 的每次审查都用它。阻止 Claude 4.5 Haiku 可能使那里的 Auto-review 失效，即使团队运行模式包含它。此时成员改用 Allowlist。

如果 Auto-review 置灰，在 [Team Settings → Models](https://grok.com/dashboard/workspace-settings?section=models) 中启用 Claude 4.5 Haiku，完全退出并重新打开 Grok Build，然后再检查 Approvals & Execution。

> [!NOTE]
>
> Gemini 3.5 Flash Lite 在 Grok Build 中只作为 Auto-review 的模型提供。因此，为组织启用它并不会让编码 agent 可以用到它。

### 配置 Auto-review

Auto-review 要工作得好并不需要配置。如果有你总想手动审查的特定动作，用平实的英语描述它们。

最简单的设置方法是让 Grok Build 的 agent 来做。对它说类似「我希望每条 AWS CLI 命令都先经过批准」这样的话，它就会替你编辑 `permissions.json`。

你也可以自己编辑该文件。Auto-review 从两个位置读取 `permissions.json`：

| 位置 | 作用范围 |
| :--- | :--- |
| `~/.cursor/permissions.json` | 作用于你机器上的所有项目目录。 |
| `<project-dir>/.cursor/permissions.json` | 作用于单个项目目录。当项目应共享同一份指引时，把它提交到仓库。 |

如果两个文件都存在，Grok Build 会把它们合并。你的个人指令和项目指令都会生效。

团队也可以在 dashboard 中定义一份全局的 Auto-review 配置。一旦定义了团队配置，它优先，Grok Build 会忽略用户级和项目级的文件。

两个本地文件使用相同的 schema。每条指令都是一句平实的英语，因此像「我希望每条 AWS CLI 命令都先经过批准」这样的请求可以直接对应到 `block_instructions`：

```json
{
  "autoRun": {
    "allow_instructions": [],
    "block_instructions": [
      "Every AWS CLI command should go through approval first.",
      "Every command that modifies Kubernetes resources should go through approval first."
    ]
  }
}
```

* `allow_instructions` 描述 Auto-review 应倾向于放行的动作。
* `block_instructions` 描述 Auto-review 应倾向于拦截的动作，好让 agent 选择另一条路径，或请你批准。

关于策略设计的更多内容，见[用 Auto-review 治理 agent 自主权](https://cursor.com/blog/agent-autonomy-auto-review)。

## 沙箱

沙箱让 Grok Build 能在不给予终端命令完整机器访问权限的情况下运行它们。沙箱化的命令可以在你的项目中工作，但不能自由读取受保护的文件、在批准的路径之外写入，或访问任意的网络目的地。

工程实现细节见[为本地 agent 实现安全沙箱](https://cursor.com/blog/agent-sandboxing)。

> [!NOTE]
> permissions.json 和 sandbox.json 做不同的事
>
> `permissions.json` 主管哪些调用由 Auto-review 自动运行、哪些由它审查。`sandbox.json` 控制沙箱化的命令能触及什么，例如网络域名和额外的可读或可写路径。开始使用时两个文件都不是必需的。

| 访问项 | 终端命令的默认沙箱行为 |
| :--- | :--- |
| **工作区文件** | 工作区内的读和写权限。`.cursorignore` 可以让 agent 看不到某些文件。 |
| **受保护路径** | Grok Build 保护 `.git/config`、`.git/hooks`、`.vscode`、`.cursorignore` 以及敏感的 Grok Build 配置文件等路径。 |
| **网络** | 默认阻止，然后由你的网络模式与 [`sandbox.json`](/build/agents-window/reference/sandbox) 放开。 |
| **临时文件** | 当[读取权限](#read-access)设为 **System** 时，沙箱化的命令可以写宿主机的 `/tmp` 和平台临时目录。当读取权限设为 **Workspace** 时，它们改为在 `$TMPDIR` 下获得该项目的私有临时文件夹，且该文件夹在命令之间保留文件。在 `sandbox.json` 中把 `disableTmpWrite` 设为 `true`，可在两种模式下都关闭临时文件写入。在 Linux 上用 Workspace 时，在 `sandbox.json` 中把 [`privateTmp`](/build/agents-window/reference/sandbox#temporary-files) 设为 `true`，可让沙箱化命令内部的 `/tmp` 指向同一个私有文件夹。 |

有些命令需要完整的系统访问权限，会绕过沙箱。当某个命令在沙箱之外运行时，Grok Build 会给出提示，并请你批准。

### 沙箱配置

用 `sandbox.json` 文件自定义沙箱行为：

| 位置 | 作用范围 |
| :--- | :--- |
| `~/.cursor/sandbox.json` | 作用于你机器上的所有项目目录。 |
| `<project-dir>/.cursor/sandbox.json` | 作用于单个项目目录。当项目应共享同一套沙箱规则时，把它提交到仓库。 |

Grok Build Nightly 改为从 `~/.cursor-nightly/sandbox.json` 读取每用户文件。旧版 CLI（`cursor-agent`）始终读取 `~/.cursor/sandbox.json`。项目级文件在每个构建中都会生效。对于 Grok Build 终端界面（`grok`），在 [`config.toml`](/build/settings/reference#sandbox-configtoml) 的 `[sandbox]` 下配置沙箱。

如果两个文件都存在，Grok Build 会把它们合并，项目级文件优先。团队管理员策略和 Grok Build 硬编码的安全规则再叠在上面，因此本地文件无法削弱这些保护。

用 `sandbox.json` 控制网络策略、额外的可读或可写路径、临时目录写入和共享的构建缓存。完整的 schema 见 [`sandbox.json` 参考](/build/agents-window/reference/sandbox)。

### 读取权限

读取权限（Read access）控制 agent 能否不经先问你而读取你工作区之外的文件。它涵盖 agent 的文件读取与搜索，以及在沙箱中运行的终端命令。

> [!NOTE]
>
> 读取权限需要 Grok Build 3.23 或更高版本。

在 **Settings > Agents > Approvals & Execution > Read Access** 中设置它：

| 模式 | 行为 |
| :--- | :--- |
| **System** | agent 可以不经批准读取工作区之外的文件。这是默认值。 |
| **Workspace** | agent 可以在工作区内自由读取。工作区之外的内容都需要你批准，除非它在你读取允许清单里。 |

选择 **Workspace** 时：

* **读取工作区之外的文件会先询问。** 批准卡片会显示完整路径，以及 Grok Build 为什么要询问。点 **Allow** 让这次读取通过。
* **搜索停留在边界之内。** Grep 结果会跳过工作区之外以及不在你读取允许清单中的文件。
* **沙箱化的命令看到的机器更少。** 在 macOS 和 Linux 上，沙箱化的命令可以读取工作区、你的读取允许清单，以及常用工具运行所需的系统路径，例如系统库、工具链和证书存储。命令获得的是该项目的私有临时目录（`$TMPDIR` 指向它），而不是宿主机的临时目录。在 Linux 上，对于直接写入 `/tmp` 的工具，在 `sandbox.json` 中把 [`privateTmp`](/build/agents-window/reference/sandbox#temporary-files) 设为 `true`，可让沙箱化命令内部的 `/tmp` 指向同一个目录。`privateTmp` 打开期间，宿主机 `/tmp` 内的读取允许清单路径对沙箱化的命令隐藏。

工作区边界还包括本项目在 `~/.cursor/projects` 下的文件夹，以及 `~/.cursor` 中的 skills、rules 和 plugins 文件夹。

读取权限在 **Run Everything** 模式下不适用，该模式不加检查地运行每个调用，因此该模式下这个设置是隐藏的。

#### 读取允许清单

在同一设置区域，把 agent 可以在工作区之外读取的路径加入 **Read Allowlist**。在 Auto-review 中，展开 **Allowlist Options** 就能找到它。该列表只在读取权限为 **Workspace** 时生效。

* **文件夹（Folders）。** 像 `/opt/shared/design-tokens` 这样的绝对文件夹路径允许其下的一切。
* **通配模式（Globs）。** 像 `~/notes/*.md` 这样带 `*` 的模式允许它匹配到的文件。沙箱化的命令无法匹配通配模式，因此它们获得对该模式父文件夹的读取权限。
* **主目录（Home directory）。** `~` 展开为你的主目录。

#### 在 `sandbox.json` 中配置读取权限

在 `sandbox.json` 中设置 `readBoundary` 和 `additionalReadPaths`，可以按机器或按项目配置读取权限：

```json
{
  "readBoundary": "workspace",
  "additionalReadPaths": ["/opt/shared/design-tokens", "~/notes/*.md"]
}
```

`sandbox.json` 中的值会替换 Grok Build 设置中的值，且项目文件优先于每用户文件。设置界面会显示该值由哪个文件控制。

在旧版 CLI（`cursor-agent`）中，在 `cli-config.json` 里设置 `sandbox.readBoundary`，并在 `permissions.allow` 中为允许清单添加 `Read(...)` 条目；`sandbox.json` 会覆盖这两者。对于 Grok Build 终端界面（`grok`），在 [`config.toml`](/build/settings/reference#sandbox-configtoml) 的 `[sandbox]` 下配置沙箱，并参阅[终端界面中的权限](/build/features/permissions)。

#### 团队读取策略

Enterprise 套餐的管理员可以在 [Team Settings > Security & automation](https://grok.com/dashboard/workspace-settings?section=security-and-automation) 中为团队设置读取策略，或为[组织分组](/build/agents-window/enterprise/organization-groups#auto-run-and-smart-auto)设置。打开 **Read Controls**，然后选择一种模式：

* **System** 把选择留给每位成员。
* **Workspace** 为每位成员打开 Workspace。他们的该设置会显示为由管理员控制，批准卡片会说明这次读取需要按团队的读取策略获得批准。

使用 **Workspace** 时，团队的 **Read Allowlist** 会加到每位成员自己的列表上。关闭 **Read Control User Extensions**，则只应用团队列表，忽略成员设置和 `sandbox.json` 中的路径。

### 沙箱在你的平台上如何工作

**macOS**

Grok Build 通过 `sandbox-exec` 使用 Seatbelt。生成的沙箱配置文件为整棵子进程树限制文件访问、网络访问和其他进程行为。

**要求**

* Grok Build v2.0 或更高版本
* 无需额外设置

**Linux**

Grok Build 使用 Landlock 和 seccomp。Landlock 施加文件系统限制。Seccomp 阻止不安全的系统调用。

**要求**

* **Kernel 6.2 或更高版本**，并支持 Landlock v3（`CONFIG_SECURITY_LANDLOCK=y`）
* 已启用**非特权用户命名空间**

如果你的内核不满足这些要求，Grok Build 退回到运行命令前先请求批准。

**AppArmor 配置（仅限远程环境和旧版 CLI）**

本地桌面安装无需配置。Grok Build 桌面包自带所需的 AppArmor 配置文件。

有些发行版通过 AppArmor 限制用户命名空间，而远程环境和独立的旧版 CLI（`cursor-agent`）不自带该配置文件。如果那里创建沙箱失败并报用户命名空间权限错误，请安装适合你的发行版的 AppArmor 包。

Debian / Ubuntu：

```bash
curl -fsSL https://downloads.cursor.com/lab/enterprise/cursor-sandbox-apparmor_0.6.0_all.deb -o cursor-sandbox-apparmor.deb
sudo dpkg -i cursor-sandbox-apparmor.deb
```

RHEL / Fedora：

```bash
curl -fsSL https://downloads.cursor.com/lab/enterprise/cursor-sandbox-apparmor-0.6.0-1.noarch.rpm -o cursor-sandbox-apparmor.rpm
sudo rpm -i cursor-sandbox-apparmor.rpm
```

安装后，重启 Grok Build 或你的 CLI 会话，沙箱才会工作。

### 环境变量

Grok Build 会向每个沙箱化的子进程注入环境变量。这些变量可供你在沙箱内运行的脚本、构建工具和自动化使用。

| 变量 | 平台 | 说明 |
| :--- | :--- | :--- |
| `CURSOR_SANDBOX` | macOS、Linux | 当进程在沙箱内运行时，设为 `"seatbelt"`（macOS）或 `"native"`（Linux）。 |
| `CURSOR_ORIG_UID` | macOS、Linux | 启动 Grok Build 的用户的 UID，在沙箱施加任何命名空间或身份变更之前捕获。 |
| `CURSOR_ORIG_GID` | macOS、Linux | 启动 Grok Build 的用户的 GID，在沙箱变更身份之前捕获。 |
| `CURSOR_SANDBOX_LANDLOCK_STATUS` | Linux | 报告生效的沙箱后端：`fully_enforced`（Landlock）、`bubblewrap`（Bubblewrap 回退）。用于诊断。 |

> [!WARNING]
> Linux：沙箱内的 UID 可能与你真实的用户不一致
>
> 在 Linux 上，沙箱会创建一个用户命名空间，并把进程重新映射为该命名空间内的 UID 0
> （root）。这意味着沙箱化命令中的 `id -u` 和 `$UID` 返回 0，而不是你的宿主机用户 ID。如果你的脚本或自动化需要宿主机用户 ID，例如用于设置文件所有者或向
> Docker 传 `--user`，请改为读取 `CURSOR_ORIG_UID` 和 `CURSOR_ORIG_GID`。

#### Docker 与容器自动化

自动化规则和脚本中的一种常见做法，是运行需要与宿主机用户身份一致的 Docker 容器。由于沙箱在 Linux 上重映射了 UID，依赖 `$(id -u)` 会得到错误的值。改用 `CURSOR_ORIG_*` 变量：

```bash
docker run --rm \
  --user "${CURSOR_ORIG_UID:-$(id -u)}:${CURSOR_ORIG_GID:-$(id -g)}" \
  -v "$PWD:/work" -w /work \
  my-image build
```

`${CURSOR_ORIG_UID:-$(id -u)}` 这个回退保证了该命令在沙箱之外也能工作——在沙箱之外，这些变量没有设置。

### 网络访问

选择沙箱化的终端命令如何访问网络：

| 模式 | 行为 |
| :--- | :--- |
| **sandbox.json Only**（仅 sandbox.json） | 网络限于你 `sandbox.json` 允许清单中的域名。不加入 Grok Build 的默认值。 |
| **sandbox.json + Defaults**（sandbox.json 加默认值） | 你的允许清单加上 Grok Build 为常用包管理器和语言工具内置的默认值。这是默认设置。 |
| **Allow All**（全部允许） | 无论 `sandbox.json` 如何，沙箱内允许所有网络访问。 |

**查看默认允许的域名**

```text
*.cloudflarestorage.com
*.docker.com
*.docker.io
*.googleapis.com
*.githubusercontent.com
*.gvt1.com
*.public.blob.vercel-storage.com
*.yarnpkg.com
alpinelinux.org
anaconda.com
apache.org
apt.llvm.org
archive.ubuntu.com
archlinux.org
awscli.amazonaws.com
azure.com
binaries.prisma.sh
bitbucket.org
centos.org
cloudflarestorage.com
cocoapods.org
codeload.github.com
cpan.org
crates.io
debian.org
dl.google.com
docker.com
docker.io
dot.net
dotnet.microsoft.com
eclipse.org
fedoraproject.org
files.pythonhosted.org
fonts.gstatic.com
gcr.io
ghcr.io
github.com
gitlab.com
golang.org
google.com
goproxy.io
gradle.org
haskell.org
hashicorp.com
hex.pm
index.crates.io
java.com
java.net
json-schema.org
json.schemastore.org
k8s.io
launchpad.net
maven.org
mcr.microsoft.com
metacpan.org
microsoft.com
mise.run
nodejs.org
npm.duckdb.org
npmjs.com
npmjs.org
nuget.org
oracle.com
packagecloud.io
packages.microsoft.com
packagist.org
pkg.go.dev
playwright.azureedge.net
ppa.launchpad.net
proxy.golang.org
pub.dev
public.blob.vercel-storage.com
public.ecr.aws
pypa.io
pypi.org
pypi.python.org
pythonhosted.org
quay.io
registry.npmjs.org
registry.yarnpkg.com
repo.maven.apache.org
ruby-lang.org
rubygems.org
rubyonrails.org
rustup.rs
rvm.io
security.ubuntu.com
sh.rustup.rs
sourceforge.net
spring.io
static.crates.io
static.rust-lang.org
sum.golang.org
swift.org
ubuntu.com
visualstudio.com
yarnpkg.com
ziglang.org
```

## 其他保护

运行模式和沙箱不是仅有的安全控制。即使某个模式本来会自动运行，下面这些保护也可以要求批准：

| 保护 | 作用 |
| :--- | :--- |
| **浏览器保护（Browser Protection）** | 阻止 agent 自动运行浏览器工具。 |
| **文件删除保护（File-Deletion Protection）** | 阻止 agent 自动删除文件，包括 `rm` 命令。 |
| **外部文件保护（External-File Protection）** | 阻止 agent 自动在工作区之外创建、修改或删除文件。 |

## 团队控制

管理员可以覆盖其用户可用的模式、为终端命令配置沙箱网络规则、设置[团队读取策略](#team-read-policy)，以及更多。所有这些设置都在 web dashboard 中提供。

团队设置优先于个人和项目配置。当你想要一套对所有人一致的基线时使用它们。如果你为团队启用 Auto-review，要在[模型访问控制](/build/agents-window/enterprise/model-and-integration-management#model-access-control)下保留一个[分类器需要的模型](#auto-review-model-requirements)处于允许状态。

## 变更日志

| Grok Build 版本 | 日期 | 变更 |
| :--- | :--- | :--- |
| **3.23** | 2026 年 10 月 1 日 | [读取权限](#read-access)新增 Workspace 模式：agent 在工作区之外读取文件前会先询问，并配套读取允许清单与团队读取策略。 |
| **3.6** | 2026 年 5 月 29 日 | [Auto-review](https://cursor.com/changelog/auto-review) 作为推荐的默认设置发布。 |
| **3.5** | 2026 年 5 月 22 日 | **Ask Every Time** 被弃用。新用户无法选择它。要得到相同行为，请使用允许清单为空的 **Allowlist**。**Run in Sandbox** 并入启用沙箱的 **Allowlist**。 |

> [!NOTE]
> Cloud Agents 不使用运行模式
>
> 运行模式适用于本地 agent。Cloud Agents 在自己的专用机器内运行，因此 agent 从不会请你批准某个动作。
