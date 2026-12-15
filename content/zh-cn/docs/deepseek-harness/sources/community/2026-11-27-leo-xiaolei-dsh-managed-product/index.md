---
title: "DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品"
linkTitle: "DSH 定制与工程落地"
date: 2026-11-27
sourceUrl: "https://x.com/leo_xiaolei/status/2126227692915953900"
author: "刘老板（@leo_xiaolei）"
publisher: "刘老板（@leo_xiaolei，X）"
language: zh
fidelity: 转载全文
translation: 不需要
collectedAt: 2026-12-15
tags: [扩展机制, 安全, 产品形态]
products: [deepseek-harness]
reprintUrl: "https://www.jxxy.net/ai/articles/leo-xiaolei-deepseek-harness-plugin-to-managed-product-2126227692915953900/"
dateNote: "原文发布日期 2026-11-27（转载页标注）；转载页更新时间 2026-12-03。"
---

{{< source-info >}}

**收录说明**：作者刘老板（@leo_xiaolei）2026-11-27 在 X 发布的长文，由觉醒AI知识库 2026-12-03 转载完整全文，转载页注明作者与原文地址。直接下载转载页，用 extract.py 抽取；删去页面标签、更新时间、推广与专题卡片、重复的原文信息区；图片下载到 images/。原文直接存于分隔线下。

**内容摘要**：这篇长文基于 @deepseek-ai/dsh 0.2.3-alpha.2（截至 2026 年 11 月 26 日，macOS Apple Silicon 实测），覆盖 Cordis 插件树与四层 Patch、指令/人设/技能与预设白名单隔离、MCP 接入与 tools/pre-execute 拦截、Web 协议接管后端、模型安全网关与 Prefix Cache 成本工程、审计评测以及 Electron 受管桌面端封装。文中指出截至 2026 年 11 月 26 日 npm 上已发布的 48 个版本全部带 alpha 或 rc 后缀（latest 为 0.2.2-rc.5，最新为 0.2.3-alpha.2），SAFETY.md 明示未做安全审计，实测沙箱只限制写操作、不限制读磁盘和联网。文章还列出默认配置下三条数据外传通道（OTLP 遥测、每次最多 8 MiB 的 session-log-deepseek、产品分析插件）及关闭方式，并披露默认会扫描 ~/.agents/skills、$DSH_HOME/cordis.patch.yml 可插入任意绝对路径插件等实测坑。

**保留理由**：提供 0.2.3-alpha.2 版本的一手实测与完整企业封装方案，涵盖 MCP 安全拦截、Web 后端接管、成本治理、配置锁定和打包踩坑，补充工程落地与安全细节。

---

DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品

基于 @deepseek-ai/dsh 0.2.3-alpha.2 实测，从 Cordis 插件树与四层 Patch 讲起，拆解指令与技能隔离、MCP 接入与安全拦截、Web 协议后端接管、模型安全网关与 Prefix Cache 成本工程，以及 Electron 受管桌面端封装方案与踩坑速查。

![DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品](images/img-01-7f3fbb.jpg)

> 面向 Agent 底座工程师、架构师与技术负责人。本文基于 @deepseek-ai/dsh 0.2.3-alpha.2（截至 2026 年 11 月 26 日，macOS Apple Silicon 实测），从底层 Cordis 插件机制讲起，完整拆解指令与技能隔离、MCP 与执行流水线安全、Web 协议后端接管、模型安全网关、全链路打点可观测以及 Electron 受管桌面端封装的工程方案与踩坑记录。

同样的基座模型，换一套 Agent Harness，任务成功率可以差出一大截。LangChain 在 2026 年 2 月公布的 Terminal Bench 2.0 评测里，只改 Harness 不换模型，得分就从 52.8% 提到了 66.5%。

Harness 是包在模型外面、让模型真正能干活的那层工程软件。它管五件事：驱动「思考—调工具—看结果」的主循环，提供文件、命令和外部系统工具，编排送进上下文的内容，拦截高风险动作并交给人审批，以及把完整会话持久化下来。

DeepSeek Harness（命令行 dsh，下文简称 DSH）是 DeepSeek AI 以 **MIT 协议**开源的 Agent Harness。它的架构设计可以浓缩成一句话：**Everything is a plugin**。模型适配、工具、会话存储，甚至智能体主循环本身，全都是底层 Cordis 框架上的插件，全部可以通过配置替换。

但在把它搬进生产环境之前，有三个前提必须摆在桌面上：

1. **它仍处在 Developer Preview 阶段**。截至 2026 年 11 月 26 日，npm 上已发布的 48 个版本全部带 alpha 或 rc 后缀（latest 标签指向 0.2.2-rc.5，最新为 0.2.3-alpha.2），近三个月平均每 1–2 周发一版，存在不兼容改动。依赖里必须锁死精确版本号。
2. **官方没有做过安全审计**。仓库里的 SAFETY.md 明确写着：内置的沙箱、审批和权限只能降低风险，不能当作生产级安全隔离软件。实测也确认，它的系统沙箱**只限制写操作，不限制读磁盘，也不限制联网**。
3. **存在同名第三方包**。PyPI 上的 deepseek-harness 和 dsh 都不是官方包，官方 Python SDK 的包名是 deepseek-harness-sdk。

认清这三点，工程基调就定了：**所有定制尽量做在官方扩展点上，靠外围启动程序与网关补齐企业管控，把升级成本锁在可控范围内。**

## 一、底层架构与配置机制：Cordis 插件树、四层 Patch 与四条路线

DSH 的运行模型非常克制，只有五个核心抽象：plugin（导出 apply(ctx) 的 TS/JS 模块，卸载时自动清理监听与工具）、bundle（带 dsh.bundle.patch 的 npm 包，研发和分发单位）、profile（$DSH\_HOME/profiles/<名> 目录，用户启动单位）、patch（YAML 数组，用 insert 追加插件或按 id 覆盖已有行）以及 agent preset（写在 patch 里的一组插件行，定义角色的人设、工具白名单与技能）。

所有运行形态都由唯一的 dsh 命令通过切换 profile 驱动——web、headless、sdk、acp 共享同一个第一层组合包 dsh-base。

![DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品 配图](images/img-02-d520f0.jpg)

排查任何「配置写了却没生效」的问题，先跑一条黄金命令：

```
dsh --profile web --dump-config
```

它会打印出当前 profile 合成后的完整插件树。官方文档明确承诺，这里打印出来的每一行，都能用你自己的 patch 换掉。动手写 patch 时记住两条最容易踩的规则：

- **按行覆盖，整块替换 config**。DSH 不做深度合并。修改内置插件（比如 llm-pi-ai 或内置预设 preset-standard）时，必须把仍需保留的字段全部重写，否则丢字段不报错。
- **项目目录没有自动发现的 patch**。项目级配置只能通过命令行 —patch <路径> 显式传入。另外，cordis.patch.yml 如果只剩注释或空文件会直接导致启动失败，要置空这一层必须写 []。

四条定制路线的工程权衡

- **路线一（纯配置）**：只写 AGENTS.md、技能、MCP 和 profile patch。升级代价最低，最适合在项目初期验证「模型加上这套业务指令和工具，到底能不能把目标任务做成」。
- **路线二（自有组合包）**：开发原生 Cordis 插件与自定义预设，打成 npm bundle 通过 dsh plugin —profile <名> add <包> 分发。能实现代码级权限拦截和自定义工具，但仍沿用官方界面，用户也能自己改配置。
- **路线三（自有外壳 + DSH 后端子进程）**：自研 Electron 或 Web 专属交互界面，把 dsh web 藏在 127.0.0.1 随机端口后面当本地子进程。能拿到完整的品牌、贴合业务的交互界面和启动期配置锁定，靠薄适配层与契约测试抵御官方版本迭代。**做面向非技术用户的受管产品，这是最稳妥的路线。**
- **路线四（Fork 源码）**：直接分叉仓库。DSH 一两周一发版，一旦分叉，每次升级都要自己合并冲突，维护成本会像滚雪球一样越滚越大。遇到扩展点搞不定的事，优先尝试插件替换、外移到启动程序/网关/MCP，最后才考虑分叉。

## 二、核心定制层一：指令、人设、技能与预设白名单

### 1. 指令文件：AGENTS.md 当地图写，别塞成百科全书

插件 @deepseek-ai/dsh-agent-instructions 在每次会话首次请求前，会按「用户全局（$DSH\_HOME/AGENTS.md → ~/.agents/AGENTS.md）→ 项目根（含 .git 的最近上级目录）逐层向下到当前工作目录的 AGENTS.md / CLAUDE.md → 同层 .local.md」的顺序合并成一条持久消息。任务读写更深子目录的文件后，下一轮会自动增量带上该层的指令文件。

dsh-base 默认给用户链和项目链各划了 maxBytes: 65536（64 KB）的上限，超出时会先丢弃更外层的文件，再截断最里层文件。但 64 KB 是上限，不该当目标——指令文件每轮都占上下文，写得越长，模型漏掉规则的概率越高。OpenAI 在 Harness Engineering 实战里给出的经验是把根目录 AGENTS.md 压在 **100 行左右**，做成一张「约定、禁区、验证方式 + 详细文档索引」的地图，具体操作规程下沉到按需加载的技能里。

### 2. 人设与预设白名单：从 minimal 往上加

内置 standard 预设通过 @deepseek-ai/dsh-persona 写死了 “You are a coding agent powered by the {{model}} model.”。做非编程产品（法务、财务、运营工作台）时必须换掉 prefix，否则模型会按程序员习惯给输出。

自建预设时，**最安全的做法是把预设当白名单，从 minimal 往上加工具**，而不是从 standard 往下减。下面是一个受控业务评审角色的完整 patch 示例：

```
- insert:
    - id: preset-doc-review
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: doc-review
        name: 文档合规评审
        description: 仅在指定工作区读取文件并按团队清单输出评审结论
        order: 10
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              prefix: 你是企业合规评审助手，基于 {{model}} 运行。只依据工作区文件与核对清单作答，不虚构条款。
          - id: instructions
            name: '@deepseek-ai/dsh-agent-instructions'
          - id: skills
            name: '@deepseek-ai/dsh-skill-filesystem'
            config:
              includeDefaultRoots: false
              bundledSkillDir: '/abs/path/to/app/skills'
          - id: tool-read
            name: '@deepseek-ai/dsh-tool-read'
```

这里有四个容易踩的细节：

- Web 形态下，读 AGENTS.md 和加载技能的插件由预设挂载，minimal 默认没挂，自建预设时要自己加上。
- description 必须写普通字符串。实测中写成 !!js 表达式会导致预设加载失败，建会话报 agent-preset/not-found。
- DSH 没有按文件定义子代理的机制，子代理角色同样用预设表达。在 dsh-tool-subagent 行里用 allowedAgentPresets 划定可委派的角色白名单，用 maxDepth: 0 可彻底禁止委派。
- 已有会话会锁定启动时的预设快照，改完预设必须开新会话验证。

### 3. 技能隔离：产品化分发必须关掉默认扫描目录

技能（SKILL.md）平时只向模型暴露 name（仅支持 kebab-case，不能用中文）和 description（上限 500 字符，要写「什么情形下用」而不是「这是什么」），模型判定需要时才调用 skill 工具读正文，修改正文也不用重启。

DSH 扫描技能有 6 级优先级，由高到低依次是：项目 .dsh/skills → 项目 .agents/skills → customSkillDirs → ~/.dsh/skills → ~/.agents/skills → bundledSkillDir（或环境变量 DSH\_BUNDLED\_SKILL\_DIR）。

**随产品分发技能时，除了把目录指到 bundledSkillDir，务必同时给 skill-filesystem 配置 includeDefaultRoots: false，并在启动环境把 DSH\_AGENTS\_HOME 指向空目录。** 实测中如果没关默认扫描目录，DSH 会加载用户机器上其他工具留在 ~/.agents/skills 的技能，模型甚至直接调起其中一个外部技能去操作用户正带着登录态的浏览器。

至于跨会话记忆，DSH 目前没有内置实现。工程上按复杂度分三档：把记忆落成工作区里的 Markdown 文件（透明、可进 Git，适合大多数场景）；通过 dsh-mcp-client 接第三方记忆 MCP 服务器；或者写原生插件对接企业现有知识库。无论哪种方案，记住**不要把未经审核的网页或外部文档内容自动写入记忆**，否则等于给后续所有会话埋入持久化提示注入。

## 三、核心定制层二：MCP 接入、工具执行流水线与安全边界

### 1. 接入 MCP 服务器：静态固化 vs 运行时管理

DSH 提供两个 MCP 插件：@deepseek-ai/dsh-mcp-client 用于产品化静态固化（写在 patch 或某个预设里，用户无法在设置页乱改，还能按角色隔离）；@deepseek-ai/dsh-mcp-manager 用于开放工具，允许用户在界面增删全局服务器。

配置本地 stdio 与远程 streamable-http 服务器的最小写法：

```
- insert:
    - id: mcp-feishu
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: feishu
        transport: stdio
        command: npx
        args: ['-y', '@corp/feishu-mcp-server']
        failOnStartupError: true
        toolLoading: on-demand
        env:
          FEISHU_APP_TOKEN: !!js process.env.FEISHU_APP_TOKEN

    - id: mcp-erp
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: erp
        transport: streamable-http
        url: https://erp-mcp.corp.internal/mcp
        failOnStartupError: true
        headers:
          Authorization: !!js '`Bearer ${process.env.ERP_TOKEN}`'
```

四个工程细节必须留意：

1. **敏感环境变量默认会被剥离**。拉起本地 MCP 子进程时，名字含 KEY、PASSWORD、SECRET、TOKEN 以及所有 DSH\_\* 变量都会被清掉，需要的凭据必须在 env 里显式传进去。
2. **核心服务器把 failOnStartupError 设为 true**。默认值是 false，服务器起不来时 Agent 会静默缺工具继续跑，线上排障极难察觉。
3. **工具多时开启 toolLoading: on-demand**。模型先只看 160 字符以内的工具目录，按需拉取完整 schema。Anthropic 实测这招能把 MCP 工具定义的上下文消耗从 150,000 token 压到 2,000 token。
4. **注意文档与实际 ID 的差异**。在 Web 形态里用 patch 覆盖 MCP 管理器时，实际行 id 是 mcp-manager，官方 README 例子里写的是 mcp，动手前先 —dump-config 核对。同时注意 MCP 2026-07-28 规范已改为无状态，自研服务器建议按新规范实现。

### 2. 沙箱真相、Rule of Two 与 tools/pre-execute 拦截

DSH 用两个旋钮控权限：沙箱模式管「能写哪里」，审批策略管「要不要问人」。Web 形态实际提供三个权限预设（包 README 只写了两个，dsh-base 又加了一个）：read-only（只读 + ask）、workspace-write（默认，工作区可写 + 越界 ask）、danger-full-access（不限制 + never）。

特别注意：**approval-policy: never 的语义是「不问人，直接拒绝越界操作」**，不是「全部放行」。把它和受限沙箱搭配，是无人值守 CI 流水线最稳妥的组合。

更重要的是看清系统沙箱（macOS Seatbelt / Linux bubblewrap+Landlock / Windows ACL 受限令牌）的真实边界：

- **管写**：严格限制在会话创建时绑定的工作目录，会话建立后目录不可改。
- **不管读**：三个操作系统上，整个磁盘对用户可读的文件（包括 ~/.ssh、各类本地密钥）Agent 全都能读。
- **不管网络**：官方文档明说网络不在沙箱范围内，也没有内置域名白名单。Windows 上沙箱甚至只报告部分生效。

读磁盘加联网，就构成了数据外泄通道。设计产品权限边界时，直接拿 Meta 的 **Agents Rule of Two** 做红线校验：在同一个会话里，**「处理不可信外部输入（网页/邮件/外部文档）」「访问敏感本地或内网数据」「改变状态或对外通信」这三项最多同时占两项**。默认配置的 DSH 三项全占，定制产品时必须通过工具白名单、网络出口代理或容器隔离有意去掉一项。

需要比预设更细的权限规则时，DSH 没有声明式规则文件，必须写原生插件监听 tools/pre-execute。整个工具执行流水线的顺序是：

```
记录调用 → tools/pre-execute → 守卫（只能拒绝） → 执行 → tools/post-execute → 记录结果
```

监听器返回联合类型 PreToolDecision（来自 packages/core/tools/src/contracts.ts）：

```
type PreToolDecision =
  | { kind: 'allow' }
  | { kind: 'deny'; reason: string }
  | { kind: 'cancel' }
  | { kind: 'ask'; reason?: string; displayReason?: { en: string } }
```

写安全规则时遵守两条铁律：

- **绝不把安全拦截写在钩子兼容桥里**。DSH 对 Claude Code / Codex 钩子只提供实验性兼容桥，它的失败模式是 **Fail-Open（出错直接放行）**；原生插件监听器抛错则是 **Fail-Closed（阻断执行）**。
- **不要试图用正则解析命令行字符串来拦文件写入**。模型有一百种等价 shell 写法绕过字符串匹配，对命令行工具，可靠的写边界只能是沙箱，不是正则。

## 四、核心定制层三：用自有界面接管 DSH 后端

要把 DSH 装进你自己的桌面或 Web 产品外壳（路线三），先选对通信协议：

```
| 能力维度 | Web 协议（`dsh web`） | SDK（`--profile sdk`） | ACP（`--profile acp`） |
| :--- | :--- | :--- | :--- |
| 传输通道 | HTTP RPC + 单条 WebSocket 复用流 | stdio JSON-RPC | stdio ACP v1 |
| 逐字流式输出 | 支持（`assistant-stream`） | 不支持 | 不支持 |
| 会话列表与历史分页 | 完整支持（`beforeSeq`） | 部分支持 | 部分支持 |
| 中止运行中任务 | 支持（`session/cancel`） | 协议里没有 | 支持 |
| 适用场景 | **自有交互式产品界面** | 后端服务、批处理、评测 | 接入 IDE 编辑器 |
```

只要你要做带逐字流式输出和随时打断的交互式产品，目前只有 dsh web 这一套协议够用。下面这张时序图完整标出了鉴权、多路复用流、审批反查以及三个实测深坑：

![DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品 配图](images/img-03-30618c.jpg)

下面是一段在 0.2.3-alpha.2 上实测跑通的最小 Node.js 适配层原型（不调模型，演示换 Cookie、建工作区、建会话、读状态与事件日志）：

```
// 启动后端：dsh web --no-open --port 0
// 把 stdout 打印出的 http://127.0.0.1:<port>/?token=<token> 作为命令行参数传入
const url = new URL(process.argv[2])
const token = url.searchParams.get('token')
const origin = url.origin

// 1. 换 Cookie，必须设 redirect:'manual' 才能拿到 302 响应里的 Set-Cookie
const r = await fetch(`${origin}/connect?token=${token}&interactions=answer`, {
  redirect: 'manual',
})
if (r.status !== 302) throw new Error(`/connect failed: ${r.status}`)
const cookie = r.headers.getSetCookie().map(line => line.split(';', 1)[0]).join('; ')

// 2. 一次性 RPC 调用封装
let rpcSeq = 0
const call = async (method, args = {}) => {
  const res = await fetch(`${origin}/api/${method}`, {
    method: 'POST',
    headers: { 'content-type': 'application/json', cookie },
    body: JSON.stringify({
      type: 'client-request',
      rpcId: String(++rpcSeq),
      method,
      payload: { args },
    }),
  })
  const data = await res.json()
  if (!data.result?.ok) {
    throw new Error(`${method} failed: ${data.result?.error?.code}`)
  }
  return data.result.value
}

// 3. 建工作区、显式指定预设建会话、读取状态与历史事件
const { workspace } = await call('workspace/create', {
  request: { path: '/abs/path/to/workspace' },
})
const { sessionId } = await call('session/create', {
  request: { workspaceId: workspace.workspaceId, agentPreset: 'doc-review' },
})
console.log(await call('session/state', { request: { sessionId } }))
const { records } = await call('session/events', {
  request: { address: { kind: 'session', sessionId } },
})
for (const rec of records) console.log(rec.event.seq, rec.event.type)
```

把这套链路搬进生产环境时，务必做好四项工程防护：

1. **建一层薄适配层**：业务界面代码里严禁出现任何 DSH 原生方法名（如 session/prompt）和事件名（如 turn/end）。Web 协议目前没有任何向后兼容承诺（0.2.1-rc.3 和 0.2.2-rc.2 都发生过破坏性改动），顶层 args 字段必须与随包类型声明 lib/typert.remote-client.d.ts 严格一致。
2. **给适配层配不调模型的契约测试**：鉴权、建会话、切权限、读历史、session/cancel 全都不花 Token。每次升级 DSH 先跑一遍，几秒钟就能定位协议破坏点。
3. **审批交互做足降噪与反查**：Anthropic 的统计显示，人工对手动审批的接受率高达 93%，弹窗一多用户就会闭眼点同意；而配合沙箱能砍掉 84% 的审批弹窗。弹窗触发时，主进程用 callId 从缓存的 tool/call 里捞出参数，翻译成用户看得懂的主句，把原始命令折叠在详情里，且必须给出「等待确认」状态与停止按钮。
4. **后端独立进程组管理**：通过脚本或版本管理器拉起后端时，只给外层进程发终止信号会留下僵尸后端进程。启动时让后端自成进程组，退出时向整个进程组发信号。

## 五、企业级拼图一：接入模型安全网关与 Prefix Cache 成本工程

DSH 原生不带员工身份、预算上限和内容合规审计。而按 RFC 8252 第 8.5 节的定论，**任何打进客户端安装包的模型 API Key，无论怎么混淆或加密，安全上都等同于公开**——客户端跑在用户本机，拆包就能取出密钥和解密逻辑。

企业级部署必须把所有模型流量收口到独立部署的**模型安全网关**，让网关替 DSH 承担六项职责：

![DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品 配图](images/img-04-adf61e.jpg)

对接安全网关的 llm-pi-ai Patch 配置

DSH 的模型适配器每次请求都会重读配置，无需重启。客户端只需把当前员工通过企业 SSO（系统浏览器 + 授权码 PKCE，存在 Electron safeStorage 钥匙串里）换到的短期令牌注入环境变量 CORP\_AGENT\_TOKEN：

```
- id: llm-pi-ai
  config:
    providers:
      corp-gateway:
        displayName: Corp Security Gateway
        apiKeyEnv: CORP_AGENT_TOKEN          # 主进程按当前登录员工注入，厂商 Key 永不出网关
        api: openai-completions              # 可选 openai-responses / anthropic-messages / google-generative-ai
        baseURL: https://ai-gateway.corp.internal/v1
        headers:
          X-Client-App: corp-agent-desktop
        compat:
          supportsDeveloperRole: false       # 关键：防非 OpenAI 网关拒收 developer 角色
          maxTokensField: max_tokens         # 关键：防网关不认 max_completion_tokens
        models:
          - id: corp-work-fast               # 网关侧抽象的模型组名，屏蔽底层厂商变更
            name: 业务高速版
            contextWindow: 1048576
            input: [text, image]             # 仅在确认网关支持多模态透传时开启
            compat:
              thinkingFormat: deepseek       # 关键：显式控制思考开关并回传 reasoning_content
            reasoningEfforts:
              off:
              high: high
              max: max
```

网关对接最常见的四个排障点

```
| 报错 / 现象 | 根因 | 处理方式 |
| :--- | :--- | :--- |
| 网关拒绝全部请求，或仅推理模型失败 | 未知 baseURL 默认按新版 OpenAI 发 `developer` 角色和 `max_completion_tokens` | 配 `compat.supportsDeveloperRole: false` 和 `maxTokensField: max_tokens` |
| 多轮工具调用到第二轮报 400 | DeepSeek 要求带 `tools` 的请求原样回传每轮 `reasoning_content`；**网关若开启响应侧脱敏可能误删该字段** | 配 `thinkingFormat: deepseek`，并核对网关不清洗 `reasoning_content` |
| 选了 `off` 但模型仍在输出思考链 | 空的 `off` 不发推理开关字段，服务端默认开启思考 | 同上，设 `thinkingFormat: deepseek` 显式关闭 |
| 带图片请求失败后，该会话后续一直失败 | 端点不支持图片，但失败的图片留在了会话历史里 | 从模型 `input` 移除 `image` 并重开新会话 |
```

Prefix Cache 工程：为什么缓存命中率决定成本

按 DeepSeek 官方价格（2026-11-26 查阅，单位美元/百万 token，写成「低谷 / 高峰」，工作日北京时间 9:00–12:00 与 14:00–18:00 为高峰，其余低谷半价）：

- deepseek-flash（DeepSeek-V4.1-Flash-1017，1M 上下文，支持图片）：缓存命中 **0.003 / 0.006**，未命中 **0.15 / 0.30**，输出 **0.60 / 1.20**——命中与未命中相差 **50 倍**。
- deepseek-v4-pro（DeepSeek-V4-Pro-0813，1M 上下文，不支持图片）：缓存命中 **0.022 / 0.044**，未命中 **0.66 / 1.32**，输出 **1.98 / 3.96**——相差 **30 倍**。

一次真实的 10 轮对话实测（输入未命中 6.1 万、命中 18.3 万、输出 0.25 万 token），按 deepseek-flash 高峰价算，保住缓存仅花 **0.022 美元**；如果前缀失效导致缓存全未命中，同样任务要花 **0.076 美元**，直接贵出 3.4 倍。

工程上保住 Prefix Cache 只需守住四条纪律：会话中途绝不动态切换底层模型；系统提示前缀不放动态变化内容（如秒级时间戳）；工具列表顺序保持确定且中途不增删；网关代理请求时不改写、不重排历史消息前缀。同时把响应 usage 里的 prompt\_cache\_hit\_tokens 做成实时监控指标。

> **自建网关供应链提醒**：若基于开源组件（如 Envoy AI Gateway + LiteLLM 等）自建安全网关，生产环境务必锁死版本号并做制品校验。2026 年 10 月 21 日，LiteLLM 发布流程被入侵，1.107.0 版本携带窃取凭据的恶意代码，盲追 latest 风险极高。

## 六、企业级拼图二：全链路打点、审计与自动化评测

### 1. Step 0：先堵住三条默认数据外传通道

默认配置下，除去模型调用本身，DSH 还有三条数据出站路径。企业部署前必须先全部关掉，并用 —dump-config 复核：

1. **会话反馈遥测（OTLP）**：默认 FEEDBACK\_ONLY（用户点反馈时上传脱敏完整会话）。启动环境设 DSH\_TELEMETRY\_DISABLED=1（任意非空值即关）或 DSH\_TELEMETRY\_MODE=DISABLED。
2. **会话日志随模型请求上传**：默认开启（每次最多附带 8 MiB）。用 patch 把 session-log-deepseek 的 enabled 设为 false。
3. **产品分析插件**：官方桌面端开启分析时才挂载，自建外壳不挂即可。

另外注意网络代理的一个隐蔽坑：DSH 只在启动时读 HTTPS\_PROXY / HTTP\_PROXY / NO\_PROXY，不读系统代理设置，**且不支持 SOCKS 代理**（NO\_PROXY 也不支持 CIDR）。配了 SOCKS 代理时它会直接跳过代理直连目标地址，在要求强制过代理的内网里要特别防范。

### 2. 三层联动打点与审计补位

DSH 本地会话日志存在 $DSH\_HOME/sessions/ 下，当前格式是追加写入的 session.v4.jsonl.zstd（官方 README 仍写着 v3，如需明文可配 compression: ‘none’，也可换用 @deepseek-ai/dsh-session-persistence-sqlite）。它完整记录了工具调用、审批和权限切换，但缺两样企业审计必需的东西：**员工身份**（只有匿名 ID）和**审批人**（approval/decided 只有编号和结果）。

完整的生产级打点架构把三层数据通过 session\_id + trace\_id + user\_id 串成一张宽表：

![DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品 配图](images/img-05-8d7033.jpg)

两个实现细节：

- **去重与脱敏**：通过 DSH\_TELEMETRY\_OTLP\_URL 对接自建 OTLP 收集器（如 MIT 开源的 Langfuse），或写原生 Cordis 插件用 ctx.otel 导出事件时，因为导出是尽力而为（best-effort），接收端必须按 (sessionId, schemaVersion, seq) 去重；并遵循 OpenTelemetry GenAI 语义约定，消息正文、工具参数和结果默认不采集（opt-in）。
- **审批身份落库**：用户在外壳界面点击「允许」或「拒绝」时，由主进程顺手把「谁、什么时候、批准了哪个 callId」写入集中审计日志，彻底补齐本地日志的匿名缺口。

### 3. 四层测试与自动化评测（看 pass^k 而不是 pass@k）

把测试分成不花钱的前三层和调模型的第四层：

```
| 层级 | 验证内容 | 调模型吗 | 运行时机 |
| :--- | :--- | :---: | :--- |
| **配置断言** | `--dump-config` 校验：禁用项已关、工具仅在白名单、遥测已关、指向安全网关 | 不调 | 每次提交 |
| **单元测试** | 原生插件逻辑、`tools/pre-execute` 权限分支、启动前配置重建逻辑 | 不调 | 每次提交 |
| **契约测试** | 启动真实后端跑鉴权、建会话、切权限、取消任务、读历史 | 不调 | 每次提交 & 升级 DSH |
| **端到端评测** | 20–50 个真实业务任务（`dsh --profile headless --json`）+ 越界安全用例 | 调 | 发版前 & 换模型/改提示 |
```

跑无界面评测时，记得用 —patch 给 headless profile 挂上和产品完全一致的预设、技能与网关配置，并用独立的临时 DSH\_HOME 保证干净起点。评测坚持两条原则：**评最终环境状态（文件与数据结果对不对），不死卡工具调用路径；面向生产用户看 pass^k（连续 k 次全对），不只看 pass@k（k 次里蒙对 1 次）。**

## 七、生产级受管桌面端封装与高频踩坑速查

如果你走路线三，用 Electron 封装自有界面与 DSH 后端子进程，整套信任边界结构如下：

![DeepSeek Harness 深度定制与工程落地实战：从插件架构到生产级受管产品 配图](images/img-06-21c622.jpg)

### 1. 堵死配置锁定的真实漏洞

仅靠命令行传入最高优先级的 —patch 并不能锁死受管客户端。实测发现一个官方文档没提到的缺口：**只要用户能修改 $DSH\_HOME/cordis.patch.yml，就能在里面 insert 一行指向任意绝对路径的新插件（等于执行任意代码）**，你的 —patch 只能覆盖已知 id 的行，拦不住未知 id 的新行。

受管产品的启动程序必须做齐五件事：

1. 把 DSH\_HOME 设到产品专属数据目录，把 DSH\_AGENTS\_HOME 指向空目录。
2. **每次启动 DSH 前，清空并从安装包只读目录重建 cordis.patch.yml 和整个 profile 目录**。
3. 在配置里禁用 hmr 热更新，防止运行中改文件生效。
4. skill-filesystem 强制 includeDefaultRoots: false。
5. 在 CI 配置断言里检查 —dump-config 输出。

当然，客户端防御的是误改和随手篡改；真正必须守住的身份、模型权限和预算上限，必须放在服务端的模型安全网关。

### 2. Electron 安全窗口、Fuses 与随包运行时

渲染进程只加载随包本地页面，并开启严格隔离：

```
const win = new BrowserWindow({
  webPreferences: {
    contextIsolation: true,
    sandbox: true,
    nodeIntegration: false,
    preload: path.join(__dirname, 'preload.js'), // 仅通过 contextBridge 暴露窄函数
    devTools: false,                             // 发布版关闭
  },
})
```

同时配置内容安全策略（CSP），禁止新开窗口和任意导航；「选择工作文件夹」由主进程弹出系统选择框，拒绝用户选整个主目录、磁盘根目录或系统目录。

打包阶段还有五个实测硬坑：

- **Electron Fuses 与 runAsNode 取舍**：编译期翻转 enableCookieEncryption: true、enableNodeOptionsEnvironmentVariable: false、enableNodeCliInspectArguments: false、enableEmbeddedAsarIntegrityValidation: true、onlyLoadAppFromAsar: true。如果直接用 ELECTRON\_RUN\_AS\_NODE 复用内置 Node 跑 DSH，就不能关闭 runAsNode；如需彻底关闭，可评估改用 utilityProcess 拉起后端。
- **Node 版本精准对齐**：DSH 0.2.3-alpha.2 要求 Node >= 24.22.3（0.2.2-rc.5 要求 >= 24.9.0）。Electron 43、44、45 内置 Node 恰好都是 24.22.3，升级任意一方前必须双向核对。
- **随包 Python 运行时**：智能体处理办公文档或数据时常会写 Python 脚本，不要指望用户机器配好了环境。推荐随包打入 python-build-standalone（install only stripped 版）并按目标平台架构预装业务库，启动后端时把随包 Python 塞在 PATH 最前，并设 PYTHONDONTWRITEBYTECODE=1（防止向只读安装目录写 .pyc 破坏代码签名）。一个带 DSH、Python 和办公库的 macOS 应用，裁剪无关平台原生包、.map、.d.ts 后（\**切勿删 *.md，技能和指令都是 Markdown**），包体可从 2.0 GB 压到约 1.4 GB，dmg 约 390 MB。
- **extraResources 静默丢 node\_modules**：electron-builder 的 extraResources 复制目录时会不声不响地丢掉名为 node\_modules 的子目录和空目录。务必改在 afterPack 钩子里自行复制并校验关键文件存在。
- **macOS 签名公证与开发痕迹清理**：从 macOS Sequoia 起，右键/按住 Control 点「打开」已无法绕过未公证拦截；正式分发必须用 Developer ID 证书 + Hardened Runtime + notarytool 公证（包内每一个随包二进制、.so 和原生 Node 模块都必须有效签名）。发布前记得自定义菜单、改 app.userAgentFallback、用 plutil -remove 删掉 Info.plist 里多余的麦克风/摄像头键、补齐六个文件夹的中文隐私说明（保留 LICENSE.electron.txt 等开源合规文件），并对成品全量扫描 .env\*、令牌前缀与开发机密钥值。

### 3. 高频踩坑排查速查表

```
| 现象 | 真实原因 | 解决方式 | 来源 |
| :--- | :--- | :--- | :---: |
| 改了一个配置字段，同插件其他设置全丢了 | patch 按行整体替换 `config`，不做深度合并 | 把该行仍需保留的字段全部重写 | 官方 |
| 建会话报 `agent-preset/not-found` | 预设的 `description` 写成了 `!!js` 表达式 | 改为普通字符串；建会话显式传 `agentPreset` | 实测 |
| `--from-default-profile` 把已有配置全清了 | 它会删掉同名旧 profile 目录及已装依赖 | 只在新建 profile 时使用 | 官方 |
| 无界面模式报缺密钥，但界面里明明填过 | `headless` 不读界面保存的 `.credentials.yaml` | 通过环境变量或 `.env` 提供密钥 | 官方 |
| 第二条 WS 返回 409，断线后全员 401 | 单 Cookie 仅绑单条连接，断线即作废 | 缓存启动令牌，断线重新 `/connect` 换 Cookie | 官方 |
| 任务卡死不动且不报错 | 等待审批且无客户端应答；审批永不超时 | 界面显式展示等待态与停止按钮；监控用 `interactions=none` | 实测 |
| 命令失败了但界面显示成功 | 沙箱拦截或非零退出时 `tool/result.isError` 仍为 `false` | 适配层同时解析返回文本判断成败 | 实测 |
| 模型调了外部工具的技能操作本机浏览器 | 默认扫描 `~/.agents/skills` | 设 `includeDefaultRoots: false` 并隔离 `DSH_AGENTS_HOME` | 实测 |
| 拦了浏览器工具，模型还是访问了目标网址 | 模型改用网页抓取工具或 `curl` 绕过 | 在网络出口代理/防火墙拦截，不要逐工具硬拦 | 实测 |
| `codesign --verify` 报资源缺失 | 未签名导致包里残留失效的 Electron 原签名 | 内部试用至少做 ad-hoc 签名（`mac.identity: "-"`） | 实测 |
```

### 4. 与同类底座的定位对照：把核心资产做在开放标准上

把 DSH 放在 2026 年 11 月的主流 Harness 版图里看，它的位置非常清晰：

```
| 维度 | DeepSeek Harness (`0.2.3-alpha.2`) | Claude Code (`2.1.332`) | Codex CLI (`0.172.0`) |
| :--- | :--- | :--- | :--- |
| 许可与开放度 | **MIT 开源**，全插件树可替换 | 闭源 | 开源 |
| 开放标准支持 | `AGENTS.md` / `SKILL.md` / MCP / ACP | `CLAUDE.md` / Skills / MCP | `AGENTS.md` / Skills / MCP |
| 权限与沙箱 | 3 预设 + 代码插件；沙箱只管写，不管读和网 | 多档 + 声明式规则；文件与网络隔离 | 审批 + 命令规则 + 审阅代理 |
| 企业受管配置 | 无（需外壳启动重建 + 网关补齐） | `managed-settings.json` / MDM | `requirements.toml` / MDM |
| 嵌入兼容承诺 | Web / SDK / ACP 均无兼容承诺 | Agent SDK | `app-server` 承诺向后兼容 |
```

DSH 的本质是用团队自身的工程投入，换取 **MIT 开源的完全控制权、极致的插件可塑性和极低的模型推理成本**。

最后留一条架构解耦铁律：**真正值钱的定制资产是 AGENTS.md、业务 SKILL.md 和内部系统 MCP 服务器**——这三样都已进入 Agentic AI Foundation（AAIF）开放标准，跨主流 Harness 通用。把所有业务逻辑沉淀在这三层开放约定里，把绑定在 DSH 上的插件、Patch 和 Web 协议适配层做得尽可能薄。这样无论未来 DSH 怎么迭代、或者哪天需要迁移到 OpenCode / Goose 等其他底座，你积累的业务资产都能原样带走。
