---
title: "Pi 文档：虚拟模型"
linkTitle: "虚拟模型"
date: 2026-09-28
originalTitle: "Virtual Models"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/virtual-models.md"
altUrls: ["https://docs.pi.dev/latest/virtual-models"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [模型, 扩展机制]
products: [pi]
updatedAt: "提交 540e174c72（2026-09-28）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/virtual-models.md；文档站 docs.pi.dev/latest/virtual-models 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。已翻译。

**内容摘要**：虚拟模型（virtual model）是由扩展注册的可选模型，每次请求由路由器（router）映射到一个实际模型和思考等级，用户只需选择一个模型；它出现在 `/model`、`--model` 等处，可挂在任意 provider 下，如 `openai-codex/auto`。文档区分「选择」（记入 `model_change` 和 `thinking_level_change` 条目）与「分发」（记入每条 assistant 消息），provider 只收到实际模型；上下文用量和压缩按产生最新响应、或本次路由到的实际模型的限制计算。`route(request, ctx)` 在每次请求前运行，请求原因 `reason` 分 `user`、`continuation`、`retry`、`direct` 四类；对 `continuation` 返回 `previous`、对 `retry` 返回 `failed` 可保持提示词缓存有效，中途换模型会丢失缓存。路由器可返回 `state`，由 Pi 存在会话分支上，随分支和压缩保留；示例 `jev-router.ts` 先用 Jev 分类器选定的强模型规划并做首次编辑，再一次性切到更便宜的模型，接受一次缓存未命中。

**保留理由**：这是虚拟模型机制的完整接口说明，包括选择与分发的分离、缓存与重试语义、路由状态的存放，版本说明和 1.0 公告里只有一行带过。

---

虚拟模型（Virtual Models）

虚拟模型（virtual model）是一种可选模型，它会为每个请求挑选一个实际模型。可以用它按任务、成本或对话状态来路由。例如，路由器可以把快速问题发给小模型，把难题发给大模型，而用户只选择一个模型。

从[扩展](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md)注册虚拟模型。它们会像其他模型一样出现在 `/model`、`--model`、限定范围的模型（scoped models）和设置中。虚拟模型可以列在任意 provider 下，包括拥有实际模型的 provider，例如 `openai-codex/auto`。

## 选择与分发

虚拟模型选择一个模型和一个思考等级。路由器在每次请求时把这一配对映射为一个实际配对：

```
selected (virtual model, virtual level)  ->  dispatched (physical model, physical level)
jev/auto:low                             ->  anthropic/claude-sonnet-4-5:high
```

虚拟思考等级是路由器的输入。它的含义由路由器决定；它不必对应推理预算。

Pi 把这两个配对分开保存：

| | 选择 | 分发 |
|---|---|---|
| 记录在 | `model_change` 和 `thinking_level_change` 条目 | 每条 assistant 消息：`provider`、`api`、`model`、`thinkingLevel` |
| 可见为 | `ctx.model`、`ctx.thinkingLevel`、`PI_MODEL`、`PI_REASONING_LEVEL`、`/model` | 每个响应的 assistant 消息 |

Provider 只会收到实际模型。Assistant 消息标明了实际模型，因此跨不同实际模型重放对话，效果与手动切换模型后相同。恢复会话时，会从最新的 `model_change` 条目恢复虚拟选择。如果该虚拟模型已不再注册，Pi 回退到最后作答的实际模型。

在交互模式下，页脚会在选择旁边显示被路由到的模型，例如 `auto • high → gpt-5.6-luna • medium`。`/session` 会列出每个实际模型的成本。

上下文用量使用产生最新响应的实际模型的限制，即使该响应是在切换到虚拟模型之前产生的。如果没有这样的响应，则使用虚拟模型上声明的限制（如果有）。压缩（compaction）检查同样的限制，并且再次检查每个请求被路由到的模型的限制。如果该模型的上下文窗口对对话来说太小，Pi 会在发送请求前进行压缩；路由仍保持路由器所选的样子。

## 注册虚拟模型

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.registerVirtualModel({
    provider: "router",
    id: "auto",
    name: "Auto",
    thinkingLevels: ["low", "high"],
    route(request, ctx) {
      // Tool follow-ups and retries stay on the model that handled the turn.
      const sticky = request.failed ?? request.previous;
      if (request.reason !== "user" && sticky) {
        return { model: sticky.model, thinkingLevel: sticky.thinkingLevel ?? "medium" };
      }
      const id = request.thinkingLevel === "high" ? "claude-sonnet-4-5" : "claude-haiku-4-5";
      return { model: ctx.modelRegistry.find("anthropic", id)!, thinkingLevel: "medium" };
    },
  });
}
```

- `provider` 是模型所列在的 provider。它可以是任意 provider ID。一个 provider 可以在它的实际模型旁边列出多个虚拟模型。在实际的 provider 上，只有当该 provider 拥有凭据时虚拟模型才可用。在没有任何 provider 使用的 ID 下，它始终可用。
- `id` 不能是该 provider 某个实际模型的 ID。如果之后目录刷新添加了相同 ID 的实际模型，虚拟模型会把它隐藏。
- `thinkingLevels` 列出可供选择的等级。默认为 `["off"]`。
- `contextWindow` 和 `maxTokens` 在第一个响应之前显示。未设置的限制为未知。
- `input` 列出可供选择的输入类型。默认为文本和图像；不支持图像的实际模型会收到占位符。

注册遵循与 `pi.registerProvider()` 相同的排队和重新加载规则。再次注册相同的 provider 和 ID 会替换虚拟模型。`pi.unregisterVirtualModel(provider, id)` 会移除它；`pi.unregisterProvider()` 不会。SDK 代码可以不通过扩展注册：`modelRuntime.registerVirtualModel(definition)`。

## 路由请求

`route(request, ctx)` 在每次使用虚拟模型的请求之前运行，并返回 `{ model, thinkingLevel }`。模型可以是目录中任何实际模型，只要其 provider 有凭据；用 `ctx.modelRegistry` 查找它。虚拟模型不能路由到另一个虚拟模型。Pi 会把思考等级钳制到返回模型支持的范围内。

| 字段 | 含义 |
|---|---|
| `model`、`thinkingLevel` | 所选的虚拟模型和等级 |
| `reason` | 请求被发起的原因，见下文 |
| `previous` | `messages` 中最近一次成功响应的实际模型和思考等级 |
| `failed` | 对于 `retry`：失败请求的实际模型、思考等级和 assistant `message`，该消息已不在 `messages` 中。该消息带有 `stopReason` 和 `errorMessage`。路由本身失败时不存在 |
| `state` | 此会话分支上最后一次返回的路由器状态，见下文 |
| `messages` | 此请求的对话，包括系统消息 |
| `signal` | 请求的中止信号 |

| `reason` | 请求 |
|---|---|
| `user` | 用户写下一条消息后的第一个请求，包括 steering 和 follow-up 消息 |
| `continuation` | agent 循环中的任何其他请求，例如工具结果或扩展消息之后 |
| `retry` | 请求失败后的自动重试，包括因上下文溢出而压缩之后 |
| `direct` | 在 agent 循环之外发起的请求，例如压缩摘要或扩展调用 `ctx.modelRegistry.streamSimple()` |

对 `continuation` 返回 `previous`、对 `retry` 返回 `failed`，可以保持提示词缓存和思考签名有效。在轮次之间切换模型是允许的，但会丢失提示词缓存。重试也可以切换到另一个模型，例如当 `failed.message.errorMessage` 报告某个 provider 过载或上下文溢出时。

如果 `route()` 抛出异常，或返回一个虚拟模型或没有凭据的模型，请求会以错误响应结束。

## 保留路由状态

`route()` 可以在模型旁边返回 `state`。Pi 把它存储在会话分支上，并在后续请求中作为 `request.state` 传回。用它来记录转录中没有记录的决定，例如分类器结果或路由阶段：

```typescript
pi.registerVirtualModel<{ phase: "plan" | "build" }>({
  provider: "router",
  id: "phased",
  name: "Phased",
  route(request, ctx) {
    const state = request.state ?? { phase: "plan" };
    const id = state.phase === "plan" ? "claude-opus-4-5" : "claude-haiku-4-5";
    return { model: ctx.modelRegistry.find("anthropic", id)!, thinkingLevel: "medium", state };
  },
});
```

- 状态必须可 JSON 序列化。返回 `undefined` 或 `request.state` 本身会保持当前状态。
- Pi 会把任何其他返回的对象作为新状态存储，在请求发送之前，即使它等于当前状态。只在状态变化时返回新对象。如果请求随后失败，状态仍保持存储。
- 状态跟随会话树，因此分叉和 `/tree` 导航会看到其分支的状态。它能在压缩后保留。
- `direct` 请求没有状态，Pi 忽略它们返回的状态。

转录已经记录了选择和每个被分发的模型，`ctx.sessionManager.getBranch()` 会暴露两者。

路由器可以通过 `ctx.modelRegistry` 调用其他模型，例如 `ctx.modelRegistry.classify()` 配合 `ctx.modelRegistry.findOfType("classifier", provider, id)` 得到的分类器模型。这次调用会增加本轮第一个 token 之前的延迟。

完整的路由器见 [`jev-router.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/examples/extensions/jev-router.ts)。它在一个由 Jev 分类器选定的强 OpenAI Codex 模型上规划，让该模型做第一次编辑，然后一次性切换到更便宜的模型，接受一次提示词缓存未命中。它把阶段保留为路由器状态。
