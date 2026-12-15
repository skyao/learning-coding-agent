来源：https://openagents.org/blog/posts/2026-12-08-how-ai-coding-agents-work-one-task
取文：2026-12-15，直接下载网页后用脚本抽取正文

How AI Coding Agents Actually Work: One Task, Step by Step

We traced OpenCode 2.4.6 on one bug fix: seven model calls, about 47,000 tokens read and 875 written to change one line. How an agent works, step by step.

We gave a coding agent one short request: "The checkout total is wrong when a discount code is used. Find the bug, fix it, and make sure the tests pass." Fourteen seconds later it was done, and the screen summed the job up in a few grey lines: nine reads, two commands, one edit.

Those lines hide almost everything. How many times did the agent call the AI model, and how much text did it send to change one line of code? The agent is **OpenCode**, which is open source (MIT license, more than 230,000 stars on GitHub), so we could read exactly how it works. This post is the written version of the video.

[Watch on YouTube](https://youtube.com/watch?v=EZL5RUR5Bok)

**How the recordings were made:** OpenCode 2.4.6 (released December 8, 2026), the free model Big Pickle that OpenCode offers, and a toy Python shopping-cart project we wrote with one planted bug (ten tests, two failing). Each recording is a single run. This is not a benchmark.

## One agent task at a glance

|  |  |
| --- | --- |
| Agent | OpenCode 2.4.6 (source read at tag v2.4.6, commit `9f37636`) |
| Request | Two sentences, 22 words |
| Calls to the model | 7 (plus one small background call that names the session, left out of the numbers) |
| Tool requests | 12: 9 reads, 2 commands, 1 edit |
| Time | 14.1 seconds |
| Tokens read by the model | 46,982, of which 43,648 were cached |
| Tokens written by the model | 875 |
| Change made | One line in `shopcart/pricing.py` |
| Same token counts at Claude Sonnet 5.5 list prices | About 2.1 to 3.3 cents with caching, 10.3 cents without |

## What is an AI agent? A model in a loop

A plain chatbot gets a question and returns an answer. It cannot look at your files or run anything. An agent is the same kind of model with two additions. It gets **tools**: small actions it can ask for, such as "read this file" or "run this command". And it runs in a **loop**: the model asks for a tool, the program around it runs the tool and sends back the result, and the model is called again, until it answers without asking for anything.

![The agent loop: the model asks for a tool, the harness runs it and returns the result, and the model is called again.](images/img-01-65db83.jpg)

Anthropic describes agents as "typically just LLMs using tools based on environmental feedback in a loop."

The model itself never touches your computer. It only writes text. The program around it, called the **harness**, does the reading, editing and running. OpenCode is a harness, and its loop is short (`packages/core/src/session/runner/llm.ts`, condensed):

```
while (true) {
  const next = yield* advanceToStep()
  if (next._tag !== "Ready") return next
  const continuing = yield* runStep(next.context, step, ...)
  step++
  at = continuing ? { _tag: "Continue", step } : { _tag: "BetweenTurns" }
}
```

One pass is one call to the model, plus the tools it asked for. **Takeaway: agent = model + tools + a loop.**

## What the model sees before you type: system prompt, tools and AGENTS.md

You pay for everything the model reads, on every call. Our request was 22 words, but the first call carried 5,026 input tokens (a token is a piece of a word; a thousand tokens is roughly 750 words). The harness puts three main things in front of your message every time:

1. **A system prompt**, a standing instruction on how to behave. OpenCode's basic version (`packages/core/src/session/runner/prompt/system.txt`) is 16 lines, though some models get a longer one. It begins: "You are an AI agent running in OpenCode, a coding agent harness."
2. **The tool manuals.** For every tool: a name, when to use it, and the exact fields to fill in.
3. **Your project's own rules.** OpenCode looks for a file called `AGENTS.md` in your project and adds it to the prompt. Ours:

```
# Project rules
- Keep money as integer cents. Never use floats for prices, tax or totals.
- Do not add dependencies. Standard library only.
- Keep the public API (`Cart`, `Item`, `checkout_total`) stable.
- Do not change the tests to make them pass; fix the code.
- Run the tests with `python3 -m unittest -q` before finishing.
```

This file is one of the cheapest ways to make an agent better at your project. Without an `AGENTS.md`, OpenCode reads `CLAUDE.md` instead. Only then comes your message, and after it everything the agent reads and does.

![What one call to the model contains: system prompt, tool manuals, project rules, then your message and the history so far.](images/img-02-a33dac.jpg)

**Takeaway: the model is handed thousands of tokens before your first word, on every call.**

## Agent tools: read, search, edit and a full shell

| Tool | What it does |
| --- | --- |
| `read` | Return a file, or list a folder |
| `glob` | Find files by name pattern |
| `grep` | Search inside files |
| `edit` | Replace text in an existing file |
| `write` | Create or replace a whole file |
| `shell` | Run a command in your terminal |

These are the six core tools (there are more, such as web fetch and web search). To use one, the model writes a small structured note: tool `read`, path `shopcart/pricing.py` (shortened from our session). The harness reads the file and puts the content back into the conversation.

Tools have limits built in: read output is "limited to 2,000 lines and 50 KiB per page", so big files are read in pages. And the docs are blunt about the powerful one: "Shell has the host user's filesystem, process, and network authority". It can do whatever you can do.

**Takeaway: the model decides, the tools act, and the shell tool is the wide-open one.**

## One real task, traced call by call

After a session, `opencode session export` writes every call, tool request, result and token count to one file. Ours holds one user message and seven calls to the model. "Cached" input is text the model provider had already seen; more on that in the cost section.

| Call | What the model asked for | New input tokens | Cached input tokens | Output tokens |
| --- | --- | --- | --- | --- |
| 1 | Read the project folder (6 entries came back) | 34 | 4,992 | 51 |
| 2 | Three reads at once: `shopcart/`, `tests/`, `README.md` | 127 | 4,992 | 115 |
| 3 | Five reads at once: three source files and both test files (153 lines of Python) | 543 | 4,992 | 203 |
| 4 | Run the tests: `python3 -m unittest -q` (2 failures) | 1,942 | 5,504 | 154 |
| 5 | One edit to `shopcart/pricing.py` (1 replacement) | 396 | 7,424 | 139 |
| 6 | Run the tests again (10 tests, OK) | 171 | 7,808 | 52 |
| 7 | Nothing: a written summary, so the loop ends | 121 | 7,936 | 161 |
| Total | 12 tool requests | 3,334 | 43,648 | 875 |

A model can request several tools in one turn; OpenCode's system prompt tells it to run independent tool calls in parallel. It read before it touched anything. In call 4 it wrote: "The bug is in checkout\_total: tax is charged on the full subtotal instead of the discounted amount." Then it ran the tests to confirm before fixing anything.

![Trace card of call 4: the model names the bug, then asks to run the tests, which fail twice.](images/img-03-0332cd.jpg)

The fix in call 5 (condensed):

```
 def checkout_total(cart, code=None):
     subtotal = cart.subtotal_cents()
     discount = discount_cents(subtotal, code)
-    tax = tax_cents(subtotal)
+    tax = tax_cents(subtotal - discount)
     return subtotal - discount + tax
```

We ran the task a second time from the same starting point, through OpenCode's command-line mode (`opencode run`), with Big Pickle selected both times.

|  | Run 1 | Run 2 |
| --- | --- | --- |
| Calls to the model | 7 | 6 |
| Tool requests | 12 | 11 |
| How it read the files | read tool | shell commands |
| The fix | 1 line changed | 2 lines replaced by 3 |
| Tests after | 10 pass | 10 pass |

So don't expect an agent to take the same road twice. **Takeaway: an agent takes small steps and looks at the result of each one before choosing the next.**

## How agents edit files, and how undo works

The edit tool does not say "change line 39". It says: find this exact text and replace it with this new text. Per the docs, "the old text must match exactly once unless replaceAll is true." With no match, or two, the edit is refused and the model must retry with more of the surrounding lines.

So when an agent fails an edit, reads the file again and retries, its picture of the file was out of date and the tool refused to guess. OpenCode's error (`packages/core/src/tool/plugin/edit.ts`) shows the closest lines it found.

If the change is simply wrong, OpenCode takes a snapshot of your project before each call to the model and another when that step is done, so it knows which files each step changed. `/undo` puts those files back, together with the conversation. Two limits: snapshots need a Git repository, and they only cover files. Commits, branches, databases and processes are not captured.

**Takeaway: files can be rolled back. Side effects can't.**

## Agent permissions: allow, ask, deny, and no sandbox

Every action goes through a gate with three possible answers: **allow**, **ask** (wait for a human) or **deny**. You write the rules, and "the last matching rule wins".

The default surprised us. Out of the box, OpenCode's main agent, Build, allows everything: commands, edits, even files outside your project. The one exception is the read tool opening `.env` files, where passwords and keys usually live (`packages/schema/src/agent.ts`):

```
permissions: [
  { action: "*", resource: "*", effect: "allow" },
  { action: "read", resource: "*.env", effect: "ask" },
  { action: "read", resource: "*.env.*", effect: "ask" },
  { action: "read", resource: "*.env.example", effect: "allow" },
],
```

![OpenCode's default permission policy: allow everything, ask before the read tool opens .env files.](images/img-04-52525d.jpg)

In our recording the agent ran the test command twice and edited a file without a single permission prompt. There is also no sandbox. `SECURITY.md` says: "OpenCode does not sandbox the agent" and "If you need true isolation, run OpenCode inside a Docker container or VM."

That default makes the agent fast to use, and the rules your job. The docs' example for `opencode.jsonc`: ask before commands, allow the harmless ones, never push.

```
"permissions": [
  { "action": "shell", "resource": "*",            "effect": "ask"   },
  { "action": "shell", "resource": "git status *", "effect": "allow" },
  { "action": "shell", "resource": "git diff *",   "effect": "allow" },
  { "action": "shell", "resource": "git push *",   "effect": "deny"  },
]
```

A second built-in agent, Plan, explores and proposes and is blocked from the edit tools. Given the same request, it found the bug, proposed the fix and wrote: "I can't edit files in this mode." Nothing was changed. Plan is not a sealed box either: it can still run shell commands. Treat it as a habit: plan first, then switch to Build.

**Takeaway: the agent has your access. Set the rules first.**

## Agent memory: the whole conversation, re-sent every call

The model has no memory between calls. Call 7 knew what call 3 had read because the harness sends the whole conversation again each time. In our task the input grew from 5,026 tokens on the first call to 8,057 on the last.

![Input tokens sent on each of the seven calls, growing from about 5,000 to about 8,000.](images/img-05-37e748.jpg)

Every model has a limit on how much it can read at once, the **context window**. Our task used 4% of it; a long session can fill it. OpenCode then summarises the older conversation and keeps the most recent part word for word (about 15,000 tokens by default). This is **compaction**, and the docs are honest about it: "Compaction is lossy." If your agent forgets a decision from an hour ago, this may be why.

A second technique is **subagents**. The main agent hands a side job to a helper that starts with a fresh context, and only its short report comes back.

**Takeaway: long sessions cost more and remember less. For a new task, start a new session.**

## What an agent task costs: tokens read, tokens written and prompt caching

Across the seven calls the model read 46,982 tokens and wrote 875. That is more than 50 tokens read for every token written. In our run, 43,648 of the tokens read (93%) were marked as cached.

The start of every call is identical to the call before. The provider can recognise that, reuse work it has already done and charge much less for that part. OpenCode is built with this in mind (`packages/ai/src/cache-policy.ts`): for providers that need it, it marks where the unchanged part ends, and it avoids rewriting the start of the conversation. Whether a cache hit happens is up to the provider.

Our model was free, so we priced the same token counts at a paid rate from OpenCode's own price list (read December 8, 2026):

| Claude Sonnet 5.5 | Price per 1M tokens |
| --- | --- |
| Input (new) | $2.00 |
| Input (cached read) | $0.10 |
| Input (written to cache) | $2.50 |
| Output | $10.00 |

Cached reading is 20 times cheaper than new input. Our seven calls, including cache-write fees:

| Scenario | Cost |
| --- | --- |
| With caching, cache already warm | about 2.1 cents |
| With caching, cold start | about 3.3 cents |
| Without caching | about 10.3 cents |

![The same seven calls priced with a warm cache, a cold start and no caching.](images/img-06-63b623.jpg)

Same task, three to five times the price. A few cents sounds like nothing, but this was a toy project and a 14-second task, and a different model would use a different number of tokens. Real sessions run for many more steps on bigger files, and every extra step re-reads everything before it.

## What this means for you: five practical things

1. **Write an `AGENTS.md`.** A few short rules are cheap, and they can save whole steps.
2. **Give the agent a way to check itself**, such as tests. Without one, it can only tell you it thinks it's done.
3. **Set permissions before you need them**, especially for shell commands, and work in Git so that undo works.
4. **One task, one session.** You'll usually pay less, and the agent will remember more.
5. **Look at the cached-read price**, not just the headline number. For agent work, that's most of the tokens you buy.

On free models, check the data policy first. OpenCode's docs say that during Big Pickle's free period, "collected data may be used to improve the model." Fine for a toy project; think twice with your company's code.

## FAQ

### What is an AI coding agent?

A language model plus tools plus a loop. The model asks for a tool, such as reading a file or running a command. A program around it, the harness, runs the tool and sends back the result, and the model is called again until it answers without asking for anything.

### How many times does an agent call the model for one task?

In our recording, OpenCode 2.4.6 called the model seven times and made twelve tool requests to fix a one-line bug in 14.1 seconds. A second run of the same task took six calls. These are single runs on a toy project, not a benchmark.

### Why do AI agents use so many tokens?

The model has no memory between calls, so the harness re-sends the whole conversation every time. In our task the model read 46,982 tokens and wrote 875: more than 50 tokens read for every token written.

### What is prompt caching and how much does it save?

The start of every call is identical to the call before, so a provider can reuse work it has already done and charge less for that part. At Claude Sonnet 5.5 list prices, our seven calls come to about 2.1 to 3.3 cents with caching and about 10.3 cents without.

### Is OpenCode sandboxed, and does it ask before running commands?

There is no sandbox: SECURITY.md says "OpenCode does not sandbox the agent" and points to a Docker container or VM for true isolation. By default the Build agent allows everything; only the read tool asks before opening .env files.
