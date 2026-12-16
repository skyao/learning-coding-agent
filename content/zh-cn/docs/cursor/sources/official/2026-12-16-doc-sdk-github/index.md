---
title: "GitHub Agents"
linkTitle: "GitHub Agents"
date: 2026-12-16
originalTitle: "GitHub agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/github"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：GitHub agent 由仓库事件唤醒，读取最新 PR 与 CI 状态后可写回评审、评论、检查或推送，同一 PR 的每次唤醒继续同一个会话。连接 GitHub 后，`cursorAccount` 复用该连接处理事件和 API 调用，无需公网 webhook URL、GitHub App 或个人访问令牌。可声明 `onPullRequest`、`onComment`、`onIssue`、`onCheckSuite`、`onCheckRun`、`onWorkflowRun`、`onStatus` 和 `onEvent` 等钩子，钩子返回 `{ auth }`、`{ task }` 或 `null`，还可在确定性代码中用 `ctx.github.getOctokit()`、`ctx.thread.post()` 等调用 GitHub。文档给出 PR 评审、回复提及、CI 失败打标签、观看仓库配置，以及按 PR 合并短时间事件的示例（示例用 3 秒防抖）；可用 `agent-sdk github replay` 回放事件，并支持 GitHub Enterprise Server 与自建 webhook，托管主机上签名错误的投递会返回 `401`。

**保留理由**：记录了 GitHub 事件唤醒与会话延续机制、各类钩子返回值、确定性代码调用方式、事件批量处理及回放和自建 webhook 配置。

---

GitHub 智能体（GitHub agents）

GitHub 智能体（GitHub agent）由仓库事件唤醒，读取最新的 PR 和 CI 状态，然后写回评审、评论、检查项或推送。同一个拉取请求（pull request）的每次唤醒都会延续同一个会话，因此 PR 的打开、后续评论和 CI 结果共享同一段对话。

在 Grok Build Settings 或 [grok.com/dashboard](https://grok.com/dashboard) 中为你关心的仓库连接 GitHub，然后用 `agent-sdk login` 让主机登录。`cursorAccount` 会为事件和 API 调用复用这一连接，因此你不需要公网 webhook URL、GitHub App 或个人访问令牌（personal access token）。

如果需要完整的评审器或 issue 分诊器（issue triager），请从[评审与分诊模板](https://docs.grok.com/build/agents-window/agent-sdk/templates/reviews)开始。

## 评审拉取请求

当有人打开拉取请求或将其标记为可供评审时，智能体会开始一个回合（turn），读取变更，并以评审的形式发布结论。

```typescript
// bot/channels/github.ts
import { defaultGitHubAuth, githubChannel } from "@grok/agent-sdk/channels/github";

export default githubChannel({
  // Skip the agent's own comments so replies don't re-trigger it.
  botName: "my-agent",
  cursorAccount: { repos: ["acme/checkout"] },
  onPullRequest: (ctx, pr) => {
    if (pr.draft) {
      return null;
    }
    if (pr.action !== "opened" && pr.action !== "ready_for_review") {
      return null;
    }
    // `auth` starts a model turn running as the sender.
    return { auth: defaultGitHubAuth(ctx) };
  },
});
```

```typescript
// bot/tools/submit_review.ts
import { parseGitHubPrContinuationKey } from "@grok/agent-sdk/channels/github";
import { defineTool } from "@grok/agent-sdk/tools";
import { z } from "zod";

export default defineTool({
  description:
    "Post the review decision on this session's pull request. Call once.",
  inputSchema: z.object({
    verdict: z.enum(["approve", "request_changes"]),
    summary: z
      .string()
      .describe("One or two sentences explaining the verdict."),
  }),
  async execute({ verdict, summary }, ctx) {
    if (ctx.session.purpose === "eval") {
      return { posted: false, reason: "eval" };
    }
    const ref = parseGitHubPrContinuationKey(ctx.session.continuationKey ?? "");
    if (ref === undefined) {
      throw new Error("submit_review requires a GitHub pull request session");
    }

    let event: "APPROVE" | "REQUEST_CHANGES" = "REQUEST_CHANGES";
    if (verdict === "approve") {
      event = "APPROVE";
    }
    const octokit = await ctx.host.github.getOctokit();
    await octokit.rest.pulls.createReview({
      owner: ref.owner,
      repo: ref.repo,
      pull_number: ref.number,
      event,
      body: summary,
    });
    return { posted: true, pr: `${ref.owner}/${ref.repo}#${ref.number}` };
  },
});
```

事件只告诉你拉取请求发生了变化。请在回合中读取标题、文件和检查项。

## 回复提及

`onComment` 取代默认的 `@botName` 门控。当评论是发给这个智能体的时候返回一个回合，然后从工具中发布回复。

```typescript
onComment: (ctx, comment) => {
  if (!comment.body.includes("@my-agent")) {
    return null;
  }
  return { auth: defaultGitHubAuth(ctx) };
},
```

```typescript
// bot/tools/reply.ts
import { parseGitHubPrContinuationKey } from "@grok/agent-sdk/channels/github";
import { defineTool } from "@grok/agent-sdk/tools";
import { z } from "zod";

export default defineTool({
  description: "Post a comment on this session's pull request.",
  inputSchema: z.object({
    body: z.string().describe("Markdown to post on the PR timeline."),
  }),
  async execute({ body }, ctx) {
    if (ctx.session.purpose === "eval") {
      return { posted: false, reason: "eval" };
    }
    const ref = parseGitHubPrContinuationKey(ctx.session.continuationKey ?? "");
    if (ref === undefined) {
      throw new Error("reply requires a GitHub pull request session");
    }

    const octokit = await ctx.host.github.getOctokit();
    await octokit.rest.issues.createComment({
      owner: ref.owner,
      repo: ref.repo,
      issue_number: ref.number,
      body,
    });
    return { posted: true };
  },
});
```

该工具从会话中读取拉取请求，因此模型永远不用挑选评论发到哪里。

## 排查失败的检查项

当 CI 失败时，这个钩子（hook）用宿主代码（host code）给拉取请求打标签，不启动模型回合。如果希望智能体读取日志并决定如何处理，则改为返回 `{ auth: defaultGitHubAuth(ctx) }`。

```typescript
onCheckSuite: (ctx, suite) => {
  if (suite.conclusion !== "failure") {
    return null;
  }
  // `task` runs host code instead of a model turn.
  return { task: () => labelFailure(ctx, suite) };
},
```

```typescript
async function labelFailure(ctx, suite) {
  const pr = suite.pullRequests[0];
  if (pr === undefined) {
    return;
  }
  const octokit = await ctx.github.getOctokit();
  await octokit.rest.issues.addLabels({
    owner: ctx.repository.owner,
    repo: ctx.repository.name,
    issue_number: pr.number,
    labels: ["ci-failed"],
  });
}
```

## 事件

为每个应唤醒智能体的事件声明一个钩子：`onPullRequest`、`onComment`、`onIssue`、`onCheckSuite`、`onCheckRun`、`onWorkflowRun`、`onStatus`，以及兜底的 `onEvent`。每个钩子返回 `{ auth }`、`{ task }` 或 `null`，具体见[处理函数结果](https://docs.grok.com/build/agents-window/agent-sdk/reference/channels#handler-results)。

## 选择监视的仓库

上面的示例通过 `cursorAccount: { repos: [...] }` 列出仓库，而且同一个通道（channel）中的每个仓库都必须属于同一个 GitHub 所有者（owner）。如果不想把列表写进源码，可设置 `cursorAccount: true` 并向 `agent-sdk serve` 传入 `--repo`。无论哪种情况，托管部署都会监视你传给 `agent-sdk deploy` 的仓库。

```text
agent-sdk serve --dir . --cursor-events \
  --repo acme/checkout --repo acme/payments
agent-sdk deploy --dir . \
  --cursor-events-repo acme/checkout \
  --cursor-events-repo acme/payments
```

每次部署都会替换之前的列表，因此每次都要传入所有仓库。可以使用 [`agent-sdk deployment update`](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli#replace-event-repositories) 更改列表而无需重新部署。

## 通过 `ctx` 从确定性代码调用 GitHub

使用 `cursorAccount` 时，钩子（`ctx.github.getOctokit()`）和工具（`ctx.host.github.getOctokit()`）共享同一份凭据（credential）。钩子还可以使用 `ctx.thread.post()`、`ctx.repository` 和 `ctx.conversation`。

这个钩子读取拉取请求，跳过 draft，并在模型回合开始前发布消息：

```typescript
onPullRequest: async (ctx, pr) => {
  if (pr.action !== "opened") {
    return null;
  }
  const octokit = await ctx.github.getOctokit();
  const { data } = await octokit.rest.pulls.get({
    owner: ctx.repository.owner,
    repo: ctx.repository.name,
    pull_number: pr.number,
  });
  if (data.draft) {
    return null;
  }
  await ctx.thread.post(`Reviewing ${pr.url}`);
  return { auth: defaultGitHubAuth(ctx) };
},
```

## 批量处理事件

GitHub 可能在几秒内为一个拉取请求发送许多事件。按拉取请求合并（coalesce）它们：

```typescript
const pending = new Map();

function enqueue(pr, flush) {
  const key = `${pr.owner}/${pr.repo}#${pr.number}`;
  const existing = pending.get(key);
  if (existing !== undefined) {
    clearTimeout(existing);
  }
  pending.set(
    key,
    setTimeout(() => {
      pending.delete(key);
      flush();
    }, 3_000)
  );
}
```

让这个缓冲区在重启后仍然保留，并在拉取请求关闭时将其丢弃。

## 用回放测试

`agent-sdk github replay` 会读取一个你有权限访问的拉取请求，并向你的通道发送 GitHub 形状的事件。

```text
agent-sdk github replay https://github.com/acme/checkout/pull/42 --dir . --action opened

# Replay everything the channel listens for, with CI failing
agent-sdk github replay acme/checkout#42 --dir . --events '*' --conclusion failure

# Save the payloads as fixtures instead of posting them
agent-sdk github replay acme/checkout#42 --dir . --events '*' --dry-run --fixtures-dir fixtures/github
```

## 其他宿主环境

同样的钩子也适用于 GitHub Enterprise Server，以及在你已经自行接收 GitHub webhooks 时的 github.com。将通道指向你的服务器：

```typescript
export default githubChannel({
  api: {
    apiBaseUrl: "https://github.example.com/api/v3",
  },
  credentials: {
    token: { secretName: "GITHUB_TOKEN" },
    webhookSecret: { secretName: "GITHUB_WEBHOOK_SECRET" },
  },
});
```

为 `https://<your-host>/<slug>/v1/channels/github` 添加一个仓库 webhook，并使用同一个 secret。在 Grok Build 托管环境中，缺少签名或签名错误的投递会收到 `401`，永远不会到达你的智能体。事件拉取和 `github replay` 只能访问 github.com，因此请用保存的 fixtures 测试 Enterprise Server。

将每个凭据写成 `{ secretName: "NAME" }`。本地运行时，通道会读取同名的环境变量；在 Grok Build 托管环境中，则会读取同名的部署 secret。要在部署中设置这些 secret，见[添加出口与 secret](https://docs.grok.com/build/agents-window/agent-sdk/deployment#add-egress-and-secrets)。

## 相关页面

* [构建 PR 评审器](https://docs.grok.com/build/agents-window/agent-sdk/quickstart)涵盖完整流程。
* 让编码智能体按照 `agent-sdk-github` skill 执行 GitHub 配置步骤。
