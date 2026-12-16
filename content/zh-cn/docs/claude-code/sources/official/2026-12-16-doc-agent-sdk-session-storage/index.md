---
title: "文档：将会话持久化到外部存储"
linkTitle: "会话外部存储"
date: 2026-12-16
originalTitle: "Persist sessions to external storage"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/session-storage"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 默认把会话转录以 JSONL 文件写到本地 `~/.claude/projects/`，`SessionStore` 适配器可将这些转录镜像到自定义的对象存储、键值存储或数据库，使在一台主机创建的会话可在另一台工作目录匹配的主机上恢复。`SessionStore` 必须实现 `append` 和 `load`，并可选实现 `listSessions`、`listSessionSummaries`、`delete` 和 `listSubkeys`；`SessionKey` 包含 `projectKey`、`sessionId` 和可选的 `subpath`。SDK 采用双写架构：子进程总是先把每批转录写入本地磁盘，再转发给适配器的 `append()`；从存储恢复会话时，本地副本会在运行结束时删除。两个 SDK 仓库提供 S3、Redis 和 Postgres 的参考适配器，并附带一致性测试套件，TypeScript 套件需 Agent SDK v0.3.345 或更高；镜像写入失败时最多重试两次、总计最多 3 次尝试，仍失败则丢弃该批并发出 `{ type: "system", subtype: "mirror_error" }` 消息；SDK 从不自动删除存储中的数据，保留策略由适配器负责；与 `persistSession: false` 或文件检查点（`enableFileCheckpointing`/`enable_file_checkpointing`）组合使用会在启动时抛错。

**保留理由**：给出 `SessionStore` 接口定义、双写与恢复机制、缓存与凭据限制、重试和去重规则、参考适配器及一致性测试方法，是自建外部会话存储的实现依据。

---

> 将 Agent SDK 的会话转录（session transcripts）镜像到你自己的对象存储、键值存储或数据库，让其他主机能够恢复你的会话。

默认情况下，SDK 把会话转录以 JSONL 文件写到本地文件系统的 `~/.claude/projects/` 下。`SessionStore` 适配器（adapter）让你把这些转录镜像到自己的后端，例如对象存储、键值存储或数据库，从而让在一台主机上创建的会话可以在另一台运行匹配工作目录的主机上恢复。

使用会话存储（session store）的常见原因：

* **多主机部署。** 无服务器函数（serverless functions）、自动扩缩容的工作进程（autoscaled workers）和 CI 运行器（CI runners）不共享文件系统。共享存储让各副本可以恢复彼此的会话。
* **持久性。** 本地容器是短暂的。外部存储能在重启和重新部署后保留。
* **合规与审计。** 把转录保存在你已经在治理的存储中，使用你自己的保留规则、加密和访问控制。

## `SessionStore` 接口

`SessionStore` 是一个对象，包含两个必需方法 `append` 和 `load`，以及四个可选方法。SDK 调用 `append` 在查询期间写入转录条目，调用 `load` 读回它们以进行恢复。

```typescript TypeScript
// Exported from @anthropic-ai/claude-agent-sdk as
// SessionStore, SessionKey, SessionStoreEntry, SessionSummaryEntry.

type SessionKey = {
  projectKey: string;
  sessionId: string;
  subpath?: string;
};

type SessionStore = {
  // Required
  append(key: SessionKey, entries: SessionStoreEntry[]): Promise<void>;
  load(key: SessionKey): Promise<SessionStoreEntry[] | null>;

  // Optional
  listSessions?(
    projectKey: string,
  ): Promise<Array<{ sessionId: string; mtime: number }>>;
  listSessionSummaries?(projectKey: string): Promise<SessionSummaryEntry[]>;
  delete?(key: SessionKey): Promise<void>;
  listSubkeys?(key: {
    projectKey: string;
    sessionId: string;
  }): Promise<string[]>;
};

type SessionSummaryEntry = {
  sessionId: string;
  mtime: number;
  data: Record<string, unknown>;
};
```

```python Python
# Exported from claude_agent_sdk as
# SessionStore, SessionKey, SessionStoreEntry, SessionSummaryEntry.

class SessionKey(TypedDict):
    project_key: str
    session_id: str
    subpath: NotRequired[str]

class SessionStore(Protocol):
    # Required
    async def append(
        self, key: SessionKey, entries: list[SessionStoreEntry]
    ) -> None: ...
    async def load(self, key: SessionKey) -> list[SessionStoreEntry] | None: ...

    # Optional — omit or raise NotImplementedError
    async def list_sessions(
        self, project_key: str
    ) -> list[SessionStoreListEntry]: ...
    async def list_session_summaries(
        self, project_key: str
    ) -> list[SessionSummaryEntry]: ...
    async def delete(self, key: SessionKey) -> None: ...
    async def list_subkeys(self, key: SessionListSubkeysKey) -> list[str]: ...

class SessionSummaryEntry(TypedDict):
    session_id: str
    mtime: int
    data: dict[str, Any]
```

`SessionKey` 用于定位一份转录。`projectKey` 是工作目录的稳定且文件系统安全的编码，`sessionId` 是会话 UUID，当条目属于子代理（subagent）转录或附属文件（sidecar file）而不是主对话时，会设置 `subpath`。

因为 `projectKey` 编码了工作目录，所以要从与原始运行时匹配的工作目录对存储进行恢复或继续。在 TypeScript 中，如果你在查询的 [`env` 选项](https://code.claude.com/docs/en/agent-sdk/typescript#options) 中在 `CLAUDE_CONFIG_DIR` 旁边设置了 [`CLAUDE_CODE_PROJECT_DIR_NAME`](https://code.claude.com/docs/en/sessions#name-the-project-directory-yourself)，SDK 就会改用该名称来为查询的条目以及它的 `resume` 和 `continue` 查找生成键。由于 `listSessions` 和 `deleteSession` 等独立辅助函数不接受 `env` 并读取进程环境，也要在宿主进程环境中设置 `CLAUDE_CONFIG_DIR` 和同一名称。需要 Agent SDK v0.3.234 或更高版本。

把 `subpath` 当作不透明的键后缀；它遵循磁盘上的布局，例如 `subagents/agent-<id>`。当 `subpath` 为未定义时，键指向主转录。

| 方法 | 必需 | 调用时机 |
| :- | :- | :- |
| `append` | 是 | 每批转录条目写入本地之后。条目是 JSON 安全的对象，在本地 JSONL 中每行一个。 |
| `load` | 是 | 设置 `resume` 时或在 `continue: true` 解析出存储中最新的会话后、子进程启动之前调用；当列表操作回退到 `listSessionSummaries` 时每个会话调用一次。如果会话未知，返回 `null`。 |
| `listSessions` | 否 | 由 `listSessions({ sessionStore })` 以及带 `continue: true` 的 `query()`/`startup()` 调用。如果未定义，`continue: true` 会抛错，`listSessions({ sessionStore })` 也会抛错，除非实现了 `listSessionSummaries`。 |
| `listSessionSummaries` | 否 | 由 `listSessions({ sessionStore })` 调用，用于在一次调用中读取所有会话的元数据。在 `append` 内部维护摘要。如果未定义，列表操作会回退到 `listSessions` 加每个会话一次 `load`。 |
| `delete` | 否 | 由 `deleteSession({ sessionStore })` 调用。删除主键（不带 `subpath`）必须级联删除该会话的所有子键，并同时移除该会话的摘要条目，这样已删除的会话就不再出现在 `listSessionSummaries` 中。如果未定义，删除是空操作（no-op），适合只追加（append-only）的后端。 |
| `listSubkeys` | 否 | 恢复期间用于发现子代理转录。如果未定义，只恢复主转录。 |

在 `SessionSummaryEntry` 中，`mtime` 是附属文件（sidecar）的存储写入时间，必须与 `listSessions` 返回的 `mtime` 值共用同一个时钟源。`data` 是 SDK 拥有的不透明状态；原样持久化，不要解释它。

在 `append` 中，对每一批条目调用导出的 `foldSessionSummary` 辅助函数（Python 中为 `fold_session_summary`）来构建条目。跳过键中带 `subpath` 的批次；子代理转录不得计入主会话的摘要。该折叠函数从不设置 `mtime`：在持久化时打上时间戳，在 TypeScript 中通过 `options.mtime` 参数，在 Python 中则覆盖返回条目上的该字段。同一会话的并发 `append` 调用可能在附属文件上产生竞态，因此要用事务、比较并交换（compare-and-swap）或按会话的锁来串行化读取-折叠-写入；折叠本身是纯函数。

关于 SDK 如何处理 `load` 返回的转录，见[从存储恢复](#resume-from-the-store)。

## 快速开始

SDK 附带一个用于开发和测试的 `InMemorySessionStore`。下面的示例在挂载该存储的情况下运行一次查询，从结果消息中捕获会话 ID，然后在第二次 `query()` 调用中从存储恢复。第二次调用传入同一个存储实例加上 `resume`，因此 SDK 从存储而不是本地文件系统加载转录：

```typescript TypeScript
import { query, InMemorySessionStore } from "@anthropic-ai/claude-agent-sdk";

const store = new InMemorySessionStore();

let sessionId: string | undefined;
try {
  for await (const message of query({
    prompt: "List the TypeScript files under src/",
    options: { sessionStore: store },
  })) {
    if (message.type === "result") {
      sessionId = message.session_id;
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, sessionId was already captured by the loop
  // above; connection or process failures yield no result message.
  console.error(`Session ended with an error: ${error}`);
}

// Resume from the store. The agent has full context from the first call.
for await (const message of query({
  prompt: "Summarize what those files do",
  options: { sessionStore: store, resume: sessionId },
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

```python Python
import asyncio
from claude_agent_sdk import (
    ClaudeAgentOptions,
    InMemorySessionStore,
    ResultMessage,
    query,
)

store = InMemorySessionStore()


async def main():
    session_id = None
    try:
        async for message in query(
            prompt="List the Python files under src/",
            options=ClaudeAgentOptions(session_store=store),
        ):
            if isinstance(message, ResultMessage):
                session_id = message.session_id
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, session_id was already captured by the
        # loop above; connection or process failures yield no result message.
        print(f"Session ended with an error: {error}")

    # Resume from the store. The agent has full context from the first call.
    async for message in query(
        prompt="Summarize what those files do",
        options=ClaudeAgentOptions(session_store=store, resume=session_id),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

第二次查询会打印第一次查询所涉及文件的摘要，这表明智能体带着来自存储的完整上下文恢复了。

## 编写你自己的适配器

针对你的后端实现 `append` 和 `load`。如果你希望 `listSessions()`、单次调用的元数据读取、`deleteSession()` 和子代理恢复能针对该存储工作，还要加上 `listSessions`、`listSessionSummaries`、`delete` 和 `listSubkeys`。

传给 `append` 的条目类型为 `SessionStoreEntry`（一个 `{ type: string; ... }` 对象）。把它们当作不透明的 JSON 安全值：按顺序持久化，并从 `load` 中以相同顺序返回。`load` 返回的条目必须与追加的条目深度相等；不要求字节级相等的序列化，因此会重排对象键的后端（例如二进制 JSON 列类型）也没问题。

## 参考实现

两个 SDK 仓库都在 [`examples/session-stores/`](https://github.com/anthropics/claude-agent-sdk-typescript/tree/main/examples/session-stores)（TypeScript）和 [`examples/session_stores/`](https://github.com/anthropics/claude-agent-sdk-python/tree/main/examples/session_stores)（Python）下包含可运行的参考适配器。每种存储类型对应一个适配器，各自展示 `append` 和 `load` 如何映射到该类后端。它们没有作为包发布；把与你后端最接近的类型的适配器复制到你的项目中，安装你后端的客户端，然后进行适配。

| 存储类型 | 存储模型 | 示例适配器 |
| :- | :- | :- |
| 对象存储 | 每次 `append()` 一个分片文件；`load()` 列出分片、排序并拼接。 | S3（[TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript/tree/main/examples/session-stores/s3)，[Python](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/session_stores/s3_session_store.py)） |
| 键值存储 | 每份转录一个列表，`append()` 向其推入、`load()` 按范围读取，外加一个有序的会话索引。 | Redis（[TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript/tree/main/examples/session-stores/redis)，[Python](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/session_stores/redis_session_store.py)） |
| 关系数据库或文档存储 | 每个条目一行或一个文档，以 JSON 存储，并按插入时分配的键排序。 | Postgres（[TypeScript](https://github.com/anthropics/claude-agent-sdk-typescript/tree/main/examples/session-stores/postgres)，[Python](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/session_stores/postgres_session_store.py)） |

每个适配器接受一个预先配置好的客户端实例，因此凭据、TLS、区域和连接池都由你控制。下面的示例把对象存储适配器接入 `query()`，然后在另一台主机上从它恢复：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";
import { S3Client } from "@aws-sdk/client-s3";
import { S3SessionStore } from "./S3SessionStore"; // copied from examples/session-stores/s3

const bucket = process.env.TRANSCRIPT_BUCKET;
if (!bucket) {
  throw new Error(
    "Set the TRANSCRIPT_BUCKET environment variable to the name of an S3 bucket your AWS account owns"
  );
}

const store = new S3SessionStore({
  bucket,
  prefix: "transcripts",
  client: new S3Client({ region: "us-east-1" }),
});

for await (const message of query({
  prompt: "Hello!",
  options: { sessionStore: store },
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}

// Later, possibly on a different host:
for await (const message of query({
  prompt: "Continue where we left off",
  options: { sessionStore: store, resume: "previous-session-id" },
})) {
  // ...
}
```

### 校验你的适配器

两个 SDK 都附带一个一致性测试套件（conformance suite），用于断言 `append`、`load` 及可选方法必须满足的行为契约。当可选方法未实现时，其测试会自动跳过。

要运行 TypeScript 套件，从 `@anthropic-ai/claude-agent-sdk/testing` 导入 `runSessionStoreConformance` 函数。在测试文件中按 `runSessionStoreConformance(() => new MyStore(), { test })` 调用它。第一个参数返回一个空存储，`test` 函数来自你的测试运行器。需要 Agent SDK v0.3.345 或更高版本。

要用 pytest 运行 Python 套件，先安装 pytest：

```bash
pip install pytest
```

然后在测试文件中把你的适配器作为无参工厂函数传给套件，`run_session_store_conformance` 会为每个契约调用一次以构建全新的存储：

```python Python
import pytest
from claude_agent_sdk.testing import run_session_store_conformance


@pytest.mark.anyio
async def test_my_store_conformance():
    await run_session_store_conformance(MyRedisStore)
```

如本例所示直接传入 `MyRedisStore` 类，在构造函数不接受参数时可行。对于接受预配置客户端的适配器，改为传入构造该存储的 lambda。由于各契约会复用相同的会话键，工厂返回的每个存储都必须以空存储开始，因此让 lambda 每次调用都提供隔离的后端存储，例如全新的内存伪实现、唯一键前缀或新的测试数据库。

## 行为说明

### 双写架构

Claude Code 子进程总是先把每批转录条目写到本地磁盘，然后 SDK 把同一批条目转发到你存储的 `append()`，因此存储是本地转录的镜像，而不是本地转录的替代品。哪一份副本在运行结束后仍然存在，取决于运行的启动方式：

* **全新会话，或存储中没有该会话内容时的恢复**：在你配置目录下的本地转录会在运行结束后保留，存储则收到一份副本。
* **从存储[恢复](#resume-from-the-store)的运行**：本地副本在运行结束时删除，因此存储保存着唯一持久副本。

如果你不希望全新会话在本地磁盘留下转录，在 `options.env` 中把 `CLAUDE_CONFIG_DIR` 设为新的私有临时目录。从存储恢复的运行本来就会删除本地副本，因此不需要这一设置。在 TypeScript 中，还要把 `process.env` 展开进 `env`，因为 [`env` 选项](https://code.claude.com/docs/en/agent-sdk/typescript#options)会替换子进程环境。

如果你把 `CLAUDE_CONFIG_DIR` 设为临时目录，并通过 [claude.ai 登录](https://code.claude.com/docs/en/authentication.md#credential-management)或用户 `settings.json` 中的 [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper) 进行认证，运行会以 `Not logged in` 失败。要认证该运行，可以设置长期令牌、设置 API key，或复制你的配置文件：

* **长期令牌**：如果你以自己的 Claude 订阅运行智能体，在 `env` 中把 `CLAUDE_CODE_OAUTH_TOKEN` 设为来自 [`claude setup-token`](https://code.claude.com/docs/en/authentication#generate-a-long-lived-token) 的令牌。
* **API key**：在 `env` 中设置 `ANTHROPIC_API_KEY`。
* **配置文件**：如果你通过常用配置目录中的文件登录，例如 OAuth 凭据或用户 `settings.json` 中的 `apiKeyHelper`，把这些文件复制到临时目录。

有两个选项与镜像冲突，与存储组合使用时 SDK 会在启动时抛错：

* TypeScript 中的 **`persistSession: false`**：关闭镜像所依赖的本地写入。Python SDK 没有等价选项。
* **文件检查点（File checkpointing）**，TypeScript 中为 `enableFileCheckpointing`，Python 中为 `enable_file_checkpointing`：把文件备份直接写到本地磁盘，SDK 不会把它们镜像到存储。

### 从存储恢复

当你传入 `resume`，或 TypeScript 中的 `continue: true` / Python 中的 `continue_conversation=True`，并同时传入存储时，SDK 会在启动子进程之前向存储请求转录：

* **`resume`**：SDK 请求你传入 ID 对应的会话。
* **`continue: true`** 或 **`continue_conversation=True`**：SDK 请求存储中最新的会话。

当存储返回转录时，SDK 会将其写入临时配置目录，让子进程在 `CLAUDE_CONFIG_DIR` 指向该目录的情况下运行，并在运行结束时删除该目录。该次运行写入的本地转录也会随之删除，这就是为什么在这条路径上存储保存着唯一的持久副本。

SDK 还会用你真实配置目录中的文件初始化该临时目录。复制的文件因语言而异：

* **TypeScript**：凭据、`.claude.json` 以及你的用户 `settings.json`。它会从 `settings.json` 中去掉在临时配置目录下会出问题的键：`enabledPlugins`、`extraKnownMarketplaces`、它的 [`additionalMarketplaces`](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces) 别名，以及文件 `env` 块中的任何 `CLAUDE_CONFIG_DIR`。在 Agent SDK v0.3.232 之前，SDK 不会去掉该别名。在设置中配置的认证（例如 [`apiKeyHelper`](https://code.claude.com/docs/en/settings-reference#apikeyhelper)）在从存储恢复时可以工作。在 Agent SDK v0.3.222 之前，TypeScript SDK 只复制凭据和 `.claude.json`。
* **Python**：只复制凭据和 `.claude.json`，因此通过用户 `settings.json` 中 `apiKeyHelper` 认证的应用在从存储恢复时会以 `Not logged in` 失败。托管设置或项目设置中的 `apiKeyHelper` 仍然有效，因为 Claude Code 从 `CLAUDE_CONFIG_DIR` 不影响的位置读取那些文件。

当存储中该会话没有任何内容时，SDK 改为在你的真实配置目录下运行，结果取决于你传入的选项：

* **`resume`**：两个 SDK 都会把 ID 传给子进程，子进程像没有存储时一样恢复本地转录。
* TypeScript 中的 **`continue: true`**：SDK 启动新会话。
* Python 中的 **`continue_conversation=True`**：SDK 继续最新的本地会话。

### 镜像写入是尽力而为

如果 `append()` 拒绝（reject），SDK 会以短暂的退避最多再重试该批次两次，总共最多三次尝试。超时的调用不会重试，因为原始调用可能仍然落地。由于重试的批次可能重新投递已经落地的条目，在你的 `append()` 实现中按 `entry.uuid` 去重，并保留所有没有 `uuid` 的条目。

如果该批次仍然失败，SDK 会记录错误，向迭代器发出 `{ type: "system", subtype: "mirror_error" }` 消息，丢弃该批次，并继续查询。存储故障不会中断智能体，因为子进程先写入本地。监控 `mirror_error` 以检测存储数据丢失。在[从存储恢复](#resume-from-the-store)的运行中，被丢弃的批次在运行结束后没有任何存留副本。

### `getSessionMessages` 返回压缩后的消息链

`getSessionMessages({ sessionStore })` 返回智能体在恢复时将看到的链接消息链。自动压缩（auto-compaction）之后，较早的轮次会被摘要替换，因此存储中保存 503 条原始条目的会话从 `getSessionMessages` 可能只返回 18 条消息。要获取完整的原始历史（包括压缩前的轮次和元数据条目），直接调用 `store.load(key)`。

### `forkSession` 不是字节级复制

`forkSession({ sessionStore })` 读取源条目，重写每个 `sessionId` 字段并重新映射消息 UUID，然后把转换后的条目追加到新键下。适配器层面的复制或 `CopyObject` 捷径会生成仍然引用旧会话 ID 的转录，因此 SDK 不使用这种捷径。

### 子代理转录

子代理转录镜像在 `subpath: "subagents/agent-<id>"` 下。`listSubagents({ sessionStore })` 要求适配器实现 `listSubkeys`；`getSubagentMessages({ sessionStore })` 在可用时使用它，未定义时回退到直接使用子路径。恢复也会调用 `listSubkeys` 以还原子代理文件；没有它，只会物化主转录。

### 保留

SDK 从不自行从你的存储中删除数据。保留是适配器的责任：根据你的合规要求，使用后端的过期或生命周期机制，或运行定期清理。

`CLAUDE_CONFIG_DIR` 下的本地转录由 `cleanupPeriodDays` 设置独立清扫，遵循[保留清扫规则](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)。[从存储恢复](#resume-from-the-store)的运行不会留下本地转录，因此对这类运行来说，存储的保留就是唯一的保留。

## 支持的接口

以下 TypeScript SDK 函数接受 `sessionStore` 选项，并在提供时针对存储而不是本地文件系统操作：

* [`query()`](https://code.claude.com/docs/en/agent-sdk/typescript#query)
* [`startup()`](https://code.claude.com/docs/en/agent-sdk/typescript#startup)
* [`listSessions()`](https://code.claude.com/docs/en/agent-sdk/typescript#listsessions)
* [`getSessionInfo()`](https://code.claude.com/docs/en/agent-sdk/typescript#getsessioninfo)
* [`getSessionMessages()`](https://code.claude.com/docs/en/agent-sdk/typescript#getsessionmessages)
* [`renameSession()`](https://code.claude.com/docs/en/agent-sdk/typescript#renamesession)
* [`tagSession()`](https://code.claude.com/docs/en/agent-sdk/typescript#tagsession)
* [`deleteSession()`](https://code.claude.com/docs/en/agent-sdk/typescript)
* [`forkSession()`](https://code.claude.com/docs/en/agent-sdk/typescript#forksession)
* [`listSubagents()`](https://code.claude.com/docs/en/agent-sdk/typescript)
* [`getSubagentMessages()`](https://code.claude.com/docs/en/agent-sdk/typescript)

在 Python SDK 中，在 [`ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) 中设置 `session_store` 即可针对存储运行 `query()`。其余操作各有一个以存储为参数的 Python 函数：`list_sessions_from_store()`、`get_session_info_from_store()`、`get_session_messages_from_store()`、`list_subagents_from_store()`、`get_subagent_messages_from_store()`、`rename_session_via_store()`、`tag_session_via_store()`、`delete_session_via_store()` 和 `fork_session_via_store()`。`startup()` 没有 Python 等价物。[Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md#functions)中记录的独立函数（例如 `list_sessions()`）读取本地会话文件。

## 相关资源

* [处理会话](https://code.claude.com/docs/en/agent-sdk/sessions.md)：不使用自定义存储进行继续、恢复和分叉
* [托管 SDK](https://code.claude.com/docs/en/agent-sdk/hosting.md)：多主机环境的部署模式
* [TypeScript `Options`](https://code.claude.com/docs/en/agent-sdk/typescript#options)：完整选项参考
* [参考实现](#reference-implementations)：两个 SDK 仓库中对象存储、键值存储和数据库的可运行示例适配器
