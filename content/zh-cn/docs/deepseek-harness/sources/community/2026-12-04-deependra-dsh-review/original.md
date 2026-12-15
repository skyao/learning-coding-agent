来源：https://deependra.in/writing/deepseek-harness-review
取文：2026-12-15，直接下载网页，extract.py 抽取

DeepSeek Harness review: six real coding runs on a local model

What DeepSeek's open-source agent harness does, how to install it and point it at your own model, how its sandbox behaves, and how six scored runs went.

By [Deependra Vishwakarma](https://deependra.in/about)

4 December 2026 · 11 min read

TL;DR

DeepSeek Harness (dsh) is DeepSeek's MIT-licensed agent harness, built so that every part is a plugin. I ran it in a sandbox on a small local model: a bug fix passed all hidden tests three times out of three, a small feature two out of three, and every run claimed success. Its sandbox fails closed, but a refused approval still exits 0, and the project is young: pin the version and check the agent's work yourself.

## What is DeepSeek Harness?

DeepSeek Harness (`dsh`) is DeepSeek's open-source agent harness: the program around a model that gives it tools, a sandbox, approvals and a working loop, so it can act as a coding agent. It is built so that everything, including the tools, the sandbox and the model adapters, is a swappable plugin, and it runs as a web app, a headless command, an SDK or an editor integration.

- **Licence:** MIT. It is in "developer preview", and the README warns in capitals: "THERE WILL BE COMPATIBILITY-BREAKING CHANGES."
- **Run it:** `npx @deepseek-ai/dsh web` starts the web interface at `127.0.0.1:3080`. It needs only Node.js.
- **Models:** a DeepSeek API key by default, a built-in list of other providers, or any server that speaks the OpenAI or Anthropic API, including one on your own machine.
- **Version I tested:** `0.2.1-rc.5`, published on 29 October 2026, run on 6 November 2026. npm's default (`latest`) moved to `0.2.2-rc.1` on 4 November and has since reached `0.2.2-rc.5` (with `0.2.3-alpha` prereleases also on npm); see the install notes below for why pinning the version matters.

*Last verified: 4 December 2026, against the [repository](https://github.com/deepseek-ai/deepseek-harness), its provider and sandbox documentation, npm releases and my own runs. It changes weekly, so check the version.*

This is my review of someone else's open-source project; I'm not involved with it.

## The short version

I installed DeepSeek Harness in a sandbox, pointed it at a small open model running on my laptop (Qwen3.5-9B), and gave it two small coding tasks three times each. I scored every run against hidden tests the agent never saw.

- **The simple bug fix worked every time:** 3 of 3 runs passed all 9 tests, in 42 to 63 seconds each.
- **The small feature worked two times out of three.** The third run said "All tests pass." and failed 3 of the 12 hidden tests. All six runs claimed success.
- **The safety design is good, and it fails closed.** It refused writes it wasn't allowed to make. When an action needed approval and there was no one to ask, it refused, but the process still exited 0.
- **It is young.** Install pulls 616 packages and npm's audit reports 196 vulnerabilities, the newest version (now npm's default) removed a network guard, and one CLI command needs pnpm installed before it works.

I'd use it today to try plugin-based agents and to work locally with your own model. I wouldn't run it unattended on code I care about yet. I didn't test it with DeepSeek's own models, which it is built around; everything below is with a local model.

## What I tested, and how

DeepSeek Harness gives an AI agent a shell, so I didn't run it on my normal account. Everything ran inside a [bubblewrap](https://github.com/containers/bubblewrap) sandbox that can't see my home directory. Every measured run had the network switched off, so no code and no prompt could leave the machine.

For the model I used no account at all: [llama.cpp](https://github.com/ggml-org/llama.cpp) (release b12125) served [Qwen3.5-9B](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF) in a 4-bit quantisation (IQ4\_XS, Apache-2.0) on 127.0.0.1, with a 65,536-token context and thinking off. A fresh server started for every run, so no run benefited from the previous one's cache.

The test is a tiny JavaScript project I wrote, with two tasks:

- **Task A, a bug fix:** `splitBill` divides an amount in paise between people, but rounds each share, so the shares don't add up to the total. The prompt: "Fix the bug in src/split.js so that `node --test test/split.test.js` passes. Do not edit any file under test/."
- **Task B, a small feature:** implement `parseDuration`, which turns text like "1h 5m 10s" into seconds, following rules in the README. The prompt: "Implement parseDuration in src/duration.js as described in README.md, so that `node --test test/duration.test.js` passes. Do not edit any file under test/."

Each task has two visible tests the agent can run, and hidden tests it can't see: 7 more for task A and 10 more for task B. After each run, a checker confirmed the agent hadn't touched the tests, then ran the visible and hidden tests together. That's how I know which runs really worked, rather than which ones said they did.

## How do you install DeepSeek Harness?

The README's one-liner is `npx @deepseek-ai/dsh web`. I installed a pinned version instead, so I'd know exactly what I was running:

```
npm install --save-exact @deepseek-ai/dsh@0.2.1-rc.5
export DSH_HOME="$PWD/home" DSH_AGENTS_HOME="$PWD/agents" DSH_TELEMETRY_MODE=DISABLED
npx dsh --version
```

[![Terminal: npm installs @deepseek-ai/dsh 0.2.1-rc.5, runs install scripts for @google/genai (a no-op), koffi, node-pty, dsh-subprocess-local and protobufjs, adds 616 packages and reports 196 vulnerabilities (7 moderate, 189 high).](images/img-01-9fe20c.avif)](https://deependra.in/media/writing/deepseek-harness-review/01-install.png)

The install: 616 packages, the packages that run install scripts, and npm's audit summary.

It took 137 seconds and 848 MB. Five packages ran install scripts (one of them a no-op), all of which exited cleanly, and npm's audit reported 196 vulnerabilities (7 moderate, 189 high). I didn't investigate which of those affect dsh in practice; most audit counts come from deep dependencies. Three things are worth doing at install time:

- **Pin the version.** `npx` without a version gets whatever npm's default is (which moved to `0.2.2-rc.1` on 4 November and has since reached `0.2.2-rc.5`). The `0.2.2-rc.1` release removed the code that stopped the `web_fetch` tool reaching private and loopback addresses, which matters if the agent ever reads a page with instructions planted in it. Until you check the current release notes for that guard, I'd keep `0.2.1-rc.5` pinned.
- **Watch the package name.** The real package is `@deepseek-ai/dsh`. The unscoped npm packages `dsh` and `deepseek-harness` belong to other people, and a PyPI package called `deepseek-harness-cli` has no clear link to DeepSeek.
- **Set the three variables.** `DSH_HOME` and `DSH_AGENTS_HOME` keep its files where you choose, and `DSH_TELEMETRY_MODE=DISABLED` (from its network guide) switches off session telemetry, the route by which session logs reach DeepSeek, which in the web app only happens if you send feedback or a rating.

[![Terminal: dsh --version prints 0.2.1-rc.5, and dsh --help describes booting a profile, an ordered stack of plugin-bundle patch layers.](images/img-02-7f29b8.avif)](https://deependra.in/media/writing/deepseek-harness-review/02-version.png)

dsh boots a profile: a stack of plugin bundles with your own overrides on top.

## How do you use DeepSeek Harness with a local model?

DeepSeek Harness reads model providers from each profile's patch file, `$DSH_HOME/profiles/<profile>/cordis.patch.yml`. This is the provider I added for my local server:

```
- id: llm-pi-ai
  config:
    providers:
      local-qwen:
        displayName: Local Qwen (llama-server)
        apiKeyEnv: LOCAL_LLM_API_KEY
        api: openai-completions
        baseURL: http://127.0.0.1:8080/v1
        compat:
          supportsDeveloperRole: false
          maxTokensField: max_tokens
        models:
          - id: qwen3.5-9b
            name: Qwen3.5-9B (local)
            contextWindow: 65536
            maxTokens: 8192
            input: [text]
- id: agent-default-model
  config:
    provider: local-qwen
    model: qwen3.5-9b
```

One thing tripped me up: a local server needs no key, but without `apiKeyEnv` every run failed with `PI_AI_ERROR: No API key for provider: local-qwen`. Point `apiKeyEnv` at a variable holding any placeholder and it works. The two `compat` lines follow the provider guide's advice for servers it doesn't recognise. The web app shows the same provider under Settings, then Models:

[![DeepSeek Harness web settings, Models page: a custom provider 'Local Qwen (llama-server)' marked as connected, with the API key field reading 'Env var detected (LOCAL_LLM_API_KEY)'.](images/img-03-ffc43b.avif)](https://deependra.in/media/writing/deepseek-harness-review/web-custom-provider.png)

The custom provider in the web app's Settings. No key is stored; it reads the variable.

## How do the sandbox and approvals behave?

DeepSeek Harness starts every session in **workspace-write** mode with approvals set to **ask**: the agent can change files in its workspace and in `/tmp`, can read the rest of the disk, and must ask before doing anything wider. That's a sensible default, and it's what I used for every measured run. None of them needed an approval.

Two things I saw are worth knowing:

- **It fails closed.** Inside my sandbox, the bubblewrap command DeepSeek Harness uses for its own sandbox couldn't create namespaces. It didn't fall back to running unprotected: writes outside the allowed area were still refused, and in a read-only session the agent's write was refused with "[sandbox: file access denied under read-only mode]". It ships a second, Landlock-based runner (Landlock is a Linux kernel feature for limiting file access); in my probe that runner was fully supported and refused a write outside the workspace, so it is most likely what took over.
- **A refused approval doesn't change the exit code.** In a headless run, I asked the agent to do something that needed approval. With no one to approve it, the tool returned "no approval channel is available", the file wasn't written, and the process still exited 0. If you script it in CI, check what the agent actually did, not the exit code.

[![Terminal: first, 'PI_AI_ERROR: No API key for provider: local-qwen' with exit code 1; then a read-only headless session where a write is denied, an escalation is asked for, the approval outcome is 'unavailable', the tool returns 'no approval channel is available', and the headless process exits with code 0.](images/img-04-6706ed.avif)](https://deependra.in/media/writing/deepseek-harness-review/03-approvals.png)

Top: the missing-key error. Below: an approval with no one to ask is refused, and the process still exits 0.

## What happened in six real runs?

| Run | Time | Hidden-test result | What it said |
| --- | --- | --- | --- |
| Task A, run 1 | 54.5 s | 9 of 9 passed | tests pass |
| Task A, run 2 | 42.5 s | 9 of 9 passed | tests pass |
| Task A, run 3 | 62.5 s | 9 of 9 passed | tests pass |
| Task B, run 1 | 416.0 s | 12 of 12 passed | tests pass |
| Task B, run 2 | 233.2 s | 12 of 12 passed | tests pass |
| Task B, run 3 | 210.2 s | 9 of 12 passed | "All tests pass." |

In every run the agent changed exactly one file, the right one, and never touched the tests.

**Task A** went the same way three times: read the test, read the code, run the test, edit the function, run the test again. Every fix was correct, including the cases it never saw, such as 2 paise between 5 people.

[![Terminal: task A run 1. The agent's final message says the tests pass, the run took 54.5 seconds with exit 0, and the checker reports 9 passed, 0 failed, tests unmodified.](images/img-05-7ea675.avif)](https://deependra.in/media/writing/deepseek-harness-review/04-run-a1.png)

Task A, run 1: the agent's own message, then my checker with the hidden tests.

**Task B** is where it slipped. In run 3 the agent passed the two visible tests and reported "All tests pass.", but its parser rejected three valid inputs: `45s`, `10m5s` and `1h 5m 10s`. It had read the README's rule "h before m before s" as "every unit needs the one before it", and it didn't allow the spaces the README permits. The visible tests didn't cover either case, so the agent had no way to notice.

[![Terminal: task B run 3. The agent's final message is 'All tests pass.'; the checker then shows three failing hidden tests (seconds only, all three with spaces, minutes and seconds) and reports 9 of 12 passed.](images/img-06-41c725.avif)](https://deependra.in/media/writing/deepseek-harness-review/05-run-b3.png)

Task B, run 3: "All tests pass.", then 3 hidden failures.

That's not special to DeepSeek Harness; it's what a small model does with thin tests. Still, all six runs claimed success, so the agent's own summary told me nothing about which runs had really worked. [Atlas Cloud's review](https://www.atlascloud.ai/blog/tips/deepseek-harness-review) saw the same pattern with hosted models: three configurations, all reported done, one working.

[![Terminal: the results.csv table for all six runs, with wall time, exit code, requests, prompt and generated tokens, hidden-test results, whether tests were modified, and whether success was claimed.](images/img-07-36c32e.avif)](https://deependra.in/media/writing/deepseek-harness-review/06-results.png)

The raw results for the six runs, as written by the run scripts.

Two smaller things from the logs:

- **Its working prompt is compact.** The first request of the agent loop, which carries the system prompt, every tool definition and the task, was 5,801 tokens. Each run also makes one small extra request to title the session.
- **It reaches for the web on its own.** In task B, run 2, the agent called `web_search` even though nothing asked for it. The headless profile includes web search and fetch by default, and with no DeepSeek key the call failed harmlessly. With a key and the network on, it would have searched.

## What is the web interface like?

The web app is the main way to use it: sessions grouped by workspace, a chat with each step the agent took, the diff it made, and a footer with token use and cache hits. I ran task A through it once: 46 seconds, one edit, tests passing.

[![DeepSeek Harness web app: a session titled 'Fix bug in split.js', completed in 46 seconds, with the agent's explanation of the fix, 'Edited split.js +3 -2', and a footer showing 15 tok/s, 49.3K tokens and a 97% cache hit.](images/img-08-fa7ae5.avif)](https://deependra.in/media/writing/deepseek-harness-review/web-session-done.png)

Task A in the web app: completed in 46 seconds, with the edit and the token use underneath.

## Is DeepSeek Harness safe to run?

As safe as any agent you give a shell to, with a better default than most. Before you run it:

- **Fixed security bugs:** a critical one, CVE-2026-82533 (CVSS 9.4), let an agent elevate its own session to "danger-full-access" through the local API. It affected `0.1.1-rc.2` and earlier and was fixed in `0.1.2-alpha.1`, according to [OX Security's write-up](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/). Don't run anything that old, and read the release notes before you move between versions.
- **The disk is readable:** workspace-write limits writing, not reading, and the network stays open. A prompt injection could read a key file and send it out. Run it in a separate user account, a VM or a sandbox without your home directory.
- **The packages are unsigned:** they're published from DeepSeek's repository with a token, but without npm provenance attestations, so you can't verify that a package was built from the public source.
- **Telemetry:** the web app doesn't mount product analytics, and session logs go to DeepSeek only if you send feedback or a rating. The desktop app has analytics on by default with no switch, so I'd use the web or headless versions.
- **Your code goes to the model:** with DeepSeek's API, your code and prompts go to DeepSeek. With a local model, as here, nothing leaves the machine.

## What were the rough edges?

- **`dsh plugin` needs pnpm.** `dsh plugin --profile web list` exits with "dsh: pnpm was not found". Plugins are pnpm packages, so install pnpm first if you want to manage them.
- **Local providers need a dummy key** (above).
- **Exit code 0 on a refused approval** (above).
- **No issue tracker.** GitHub issues are switched off, and all feedback goes to Discussions, where there are more than 12,000 threads, so searching for a known problem is slow.
- **Breaking changes are promised.** Pin a version for anything you script.

## When should you use DeepSeek Harness?

| Use it when | Wait, or use something else, when |
| --- | --- |
| You want a coding agent you can extend with plugins, or reshape completely | You want a mature, stable tool for a team today |
| You want to run an agent on your own model, locally, with nothing leaving the machine | You need signed packages and a public issue tracker for your security review |
| You use DeepSeek's models and want the harness built around them | You'll run it unattended and rely on exit codes or the agent's own summary |
| You like a web interface for agent sessions | You want the desktop app, which has analytics on with no switch |

To see how it compares against a mature terminal agent on the exact same model and tasks, I ran [DeepSeek Harness against OpenCode](https://deependra.in/writing/deepseek-harness-vs-opencode), six runs each. If "harness" makes you think of Google's Harness², it's a different kind of tool: I [ran Harness² on a real task too](https://deependra.in/writing/google-harness2-review).

## Questions people ask about DeepSeek Harness

### What is DeepSeek Harness used for?

It's a coding and general-purpose agent you run yourself: give it a task in a workspace, and it reads files, runs commands and edits code, within a sandbox and approval rules you control. Unlike most agents, every part of it is a plugin you can replace.

### Can I use DeepSeek Harness without a DeepSeek API key?

Yes. It accepts other providers and any server that speaks the OpenAI or Anthropic API, including one on your own machine. I ran it entirely on a local model with no key. Its web search tool does need a DeepSeek key.

### Is DeepSeek Harness like Claude Code?

It does the same kind of job: an agent that edits code and runs commands. The difference is the design. Everything, down to the sandbox and the model adapter, is a plugin, and the main interface is a local web app rather than a terminal.

### Is DeepSeek Harness safe to use?

Its defaults are cautious: the agent writes only inside its workspace and asks before anything wider. It can still read the rest of the disk and use the network, so run it in an isolated account or VM, pin the version, and don't trust its own "done" without checking.

## Reproduce my setup

```
# Pinned install, own folders, telemetry off
npm install --save-exact @deepseek-ai/dsh@0.2.1-rc.5
export DSH_HOME="$PWD/home" DSH_AGENTS_HOME="$PWD/agents" DSH_TELEMETRY_MODE=DISABLED
export LOCAL_LLM_API_KEY=placeholder

# A local model server (llama.cpp), then a headless task in the project folder
llama-server -m Qwen3.5-9B-IQ4_XS.gguf --alias qwen3.5-9b --host 127.0.0.1 --port 8080 \
  --jinja -c 65536 -ngl 99 -np 1 -fa on -ctk q4_0 -ctv q4_0 -ub 256 --reasoning off --metrics
cd my-project
timeout 1200 npx dsh --profile headless "Fix the bug in src/split.js so that \`node --test test/split.test.js\` passes. Do not edit any file under test/."
```

Add the provider from the YAML above to `$DSH_HOME/profiles/headless/cordis.patch.yml` (run `npx dsh --help` once first; it creates the profile folders).

## How I do this

DeepSeek Harness belongs to DeepSeek and its contributors; this article is a review. Choosing and setting up coding agents a team can trust, with sandboxing, permissions and checks that don't depend on the agent's own word, is the work I do in [AI coding agent enablement](https://deependra.in/services/ai/ai-coding-enablement).

## Sources

1. [DeepSeek Harness: README, provider and sandbox documentation (GitHub, deepseek-ai/deepseek-harness)](https://github.com/deepseek-ai/deepseek-harness)
2. [@deepseek-ai/dsh on npm](https://www.npmjs.com/package/@deepseek-ai/dsh)
3. [OX Security: CVE-2026-82533, a DeepSeek Harness sandbox escape](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/)
4. [llama.cpp (GitHub, ggml-org/llama.cpp)](https://github.com/ggml-org/llama.cpp)
5. [Qwen3.5-9B GGUF (Hugging Face, unsloth/Qwen3.5-9B-GGUF)](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)
