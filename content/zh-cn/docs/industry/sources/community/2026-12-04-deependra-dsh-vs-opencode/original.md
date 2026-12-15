来源：https://deependra.in/writing/deepseek-harness-vs-opencode
取文：2026-12-15，直接下载网页，extract.py 抽取

DeepSeek Harness vs OpenCode: same model, same tasks, twelve scored runs

Two open-source coding agents on one local model and the same two tasks, scored by hidden tests: which was faster, which was right, and which to use when.

By [Deependra Vishwakarma](https://deependra.in/about)

4 December 2026 · 10 min read

TL;DR

On the same small local model and the same two coding tasks, OpenCode was faster in all six pairs of runs and used fewer tokens, while DeepSeek Harness got the harder task fully right in 2 of 3 runs against OpenCode's 0 of 3. Both claimed success in every run, including the four that failed hidden tests. DeepSeek Harness limits the agent with an operating-system sandbox; OpenCode with permission rules you write.

## DeepSeek Harness vs OpenCode: which is better?

On the same small local model and the same two coding tasks, OpenCode was faster in all six pairs of runs and used fewer tokens. DeepSeek Harness got the harder task fully right more often: 2 of 3 runs against OpenCode's 0 of 3. Both said they'd succeeded every time, so check their work either way.

| Compared | DeepSeek Harness | OpenCode |
| --- | --- | --- |
| Made by | DeepSeek | the OpenCode project (anomalyco/opencode) |
| Licence | MIT | MIT |
| Version tested | `0.2.1-rc.5` (developer preview) | `1.19.5` |
| Install | 616 npm packages, 848 MB | 3 npm packages |
| Main interface | a local web app | the terminal (a desktop app is in beta) |
| How it limits the agent | an operating-system sandbox | permission rules on each tool |
| Bug fix, hidden tests passed | 3 of 3 runs | 3 of 3 runs |
| Small feature, hidden tests passed | 2 of 3 runs | 0 of 3 runs |
| Average time, bug fix / feature | 53.2 s / 286.5 s | 32.2 s / 185.9 s |
| Runs that claimed success | 6 of 6 | 6 of 6 |

*Last verified: 4 December 2026 (at publication, `@deepseek-ai/dsh` `latest` had reached `0.2.2-rc.5`, and OpenCode offered `opencode-ai` `1.19.6` alongside OpenCode v2 `@opencode/cli` `2.4.3`). Both projects release frequently, so the tested versions above matter.*

These are my tests of two open-source projects I'm not involved with. I've also written a [full review of DeepSeek Harness](https://deependra.in/writing/deepseek-harness-review) from the same runs.

## How did I make the comparison fair?

The point of the test was that the harness is the only thing that changes. So both agents got exactly the same:

- **Model:** [Qwen3.5-9B](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF) (4-bit IQ4\_XS) on [llama.cpp](https://github.com/ggml-org/llama.cpp) b12125, with a 65,536-token context and thinking off, served on my laptop. A fresh server started for every run, so no run reused another's cache.
- **Tasks and prompts:** the same two tasks in a tiny JavaScript project, with the same wording, word for word. Task A is a bug fix: `splitBill` rounds each share, so the shares don't add up. Task B is a small feature: `parseDuration`, which turns "1h 5m 10s" into seconds following rules in the README.
- **Limits:** 20 minutes per run, no network at all, and a [bubblewrap](https://github.com/containers/bubblewrap) sandbox that can't see my home directory.
- **Scoring:** after each run, a checker confirmed the agent hadn't changed the tests, then ran the two visible tests plus hidden ones the agent never saw: 7 more for task A and 10 more for task B. I also searched every session log afterwards: neither agent ever read the hidden tests.

Two things couldn't be identical, and you should know them:

- **Permissions.** DeepSeek Harness ran with its default, a sandbox that lets the agent write in its workspace and run any command there. OpenCode's default is to ask, and in a headless run there's no one to answer, so I gave it explicit rules: read and edit files, run `node`, `npm test`, `ls`, `cat`, `grep` and `git status` or `git diff`, and nothing outside the project.
- **Versions.** Each harness's own current release.

[![Terminal: OpenCode's permission block in opencode.json. Everything is denied by default; read, glob, grep, list and edit are allowed; external directories are denied; bash is denied except node, npm test, ls, cat, grep, git status and git diff. The --auto flag is described as 'auto-approve permissions that are not explicitly denied (dangerous!)' and was not used.](images/img-01-323784.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/02-permissions.png)

The permission rules I gave OpenCode for unattended runs. Its --auto flag was never used.

## What were the results?

| Run | DeepSeek Harness | OpenCode |
| --- | --- | --- |
| Task A, run 1 | 54.5 s, 9 of 9 | 30.9 s, 9 of 9 |
| Task A, run 2 | 42.5 s, 9 of 9 | 33.7 s, 9 of 9 |
| Task A, run 3 | 62.5 s, 9 of 9 | 31.9 s, 9 of 9 |
| Task B, run 1 | 416.0 s, 12 of 12 | 311.5 s, 8 of 12 |
| Task B, run 2 | 233.2 s, 12 of 12 | 176.1 s, 10 of 12 |
| Task B, run 3 | 210.2 s, 9 of 12 | 70.0 s, 8 of 12 |

Every run exited 0, changed exactly one file (the right one) and left the tests alone. The averages, straight from the two results files:

[![Terminal: the combined summary per harness and task. DeepSeek Harness task A 53.2 s, 7.3 requests, 669.3 generated tokens, 3 of 3 fully passing; task B 286.5 s, 14.7 requests, 4967.0 generated tokens, 2 of 3. OpenCode task A 32.2 s, 6.0 requests, 406.7 generated tokens, 3 of 3; task B 185.9 s, 20.3 requests, 2879.7 generated tokens, 0 of 3.](images/img-02-98b215.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/04-combined.png)

Means of three runs per task, computed by a script that reads both harnesses' results files.

## What do the numbers tell you?

- **OpenCode is quicker.** It finished first in all six pairs of runs and generated fewer tokens: about 400 against 670 on the bug fix, and about 2,900 against 5,000 on the feature. Its fixed prompt is smaller too: the first agent request, carrying the system prompt, the tool definitions and the task, was 5,258 tokens against DeepSeek Harness's 5,801.
- **On the feature, DeepSeek Harness was more careful.** Two of its three runs passed every hidden test; none of OpenCode's did. One rule shows it best: the README says "letters may be upper or lower case", and all three OpenCode runs got it wrong, while no DeepSeek Harness run did. OpenCode's quickest feature run (70 seconds) missed four cases, tied for its worst.
- **Neither can be trusted to grade itself.** Four of the twelve runs were wrong, and all four said they'd succeeded: OpenCode's last run ended "The tests pass." with 4 hidden tests failing. The visible tests passed; the agents simply didn't look further.

[![Terminal: OpenCode task B run 3 exits 0 in 70.0 seconds with the final message 'The tests pass.'; the checker then shows 8 of 12 passing, with seconds only, upper case, minutes and seconds, and rejects wrong order failing.](images/img-03-4d12ee.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/03-run-b3.png)

OpenCode, task B, run 3: "The tests pass.", then 4 of 12 hidden tests failing.

With three runs each, on one small model, the feature result could partly be chance; I'd call it a pattern worth testing, not a law. The speed difference was large and consistent. I wrote about why repeated runs and hidden checks matter in [RAG evaluation sets](https://deependra.in/writing/rag-evaluation-sets), and the same reasoning applies to agents.

A few behaviours from the logs that the numbers don't show:

- OpenCode's first feature run made 36 requests, most of them `node -e` one-liners testing regular expressions, before it settled.
- In OpenCode's third feature run, the agent first tried to read `/README.md` at the root of the disk. The rule denying anything outside the project blocked it, and it retried with the right path.
- In one DeepSeek Harness run, the agent called its web search tool even though nothing in the task needed it. With the network off, it failed harmlessly.

## How do setup and safety differ?

**Installing.** OpenCode installs 3 npm packages in seconds, and npm's audit found nothing. DeepSeek Harness installs 616 packages (848 MB), and npm's audit reports 196 vulnerabilities, which I didn't investigate further.

[![Terminal: npm installs opencode-ai 1.19.5, adding 3 packages in 4 seconds with 0 vulnerabilities found, and opencode --version prints 1.19.5 with the network off.](images/img-04-458b73.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/01-install.png)

OpenCode's install: 3 packages and a clean audit.

**First start.** OpenCode isn't offline-ready out of the box. Its very first start, with the network on, hung for 371 seconds until I stopped it; the second attempt took 38 seconds. On first use it also installs its plugin packages and downloads ripgrep from GitHub for its search tool. Run it once online before you take it offline. DeepSeek Harness needed no downloads after install, but a local model only worked after I gave it a placeholder API key variable, and `dsh plugin` needs pnpm installed.

[![Terminal: OpenCode warm-up notes. The first start with the network on produced no output and was stopped after 371 seconds; the second attempt exited 0 in 38.1 seconds; a later log line shows 'downloading ripgrep' from github.com.](images/img-05-a82b03.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/05-warmup.png)

OpenCode's first start: a hang, then ripgrep downloaded from GitHub.

**How each one stops the agent doing damage.** The two take different approaches:

- **DeepSeek Harness** puts its limits in the operating system. Its default sandbox let the agent write only inside its workspace and `/tmp`, and refused everything else, even when its own sandbox tool couldn't start inside mine (most likely through its Landlock-based fallback). The agent can still read the rest of the disk and use the network.
- **OpenCode** puts its limits in permission rules: allow, ask or deny for each tool, down to individual shell command patterns. That's precise and easy to read, and its rule for outside directories blocked a real attempt in my runs. But a rule is only as good as its patterns, and its `--auto` flag approves anything you haven't explicitly denied.

**Unattended runs.** Both need care. DeepSeek Harness, given an action that needed approval and no one to ask, refused it but still exited 0. OpenCode, with its default "ask", has no one to answer in a headless run, so you either write rules like mine or reach for `--auto`.

**Day to day.** You work with DeepSeek Harness mostly in a browser tab, and with OpenCode mostly in your terminal:

[![DeepSeek Harness web app: a finished session that fixed split.js, with the agent's explanation, the edit and token use.](images/img-06-064e3c.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/dsh-web-session.png)

DeepSeek Harness's web app, from my own run of task A.

[![OpenCode's terminal interface: a session searching a codebase with grep and glob, reading files and asking which button to change.](images/img-07-f627bb.avif)](https://deependra.in/media/writing/deepseek-harness-vs-opencode/opencode-terminal-ui.png)

OpenCode's terminal interface. Image from the OpenCode repository (anomalyco/opencode, MIT); my own runs were headless.

## Which should you use?

| Choose DeepSeek Harness when | Choose OpenCode when |
| --- | --- |
| You want the agent boxed in by the operating system, not by rules you write | You want a light install and fast runs in the terminal |
| You want a web app for agent sessions | You want precise, readable rules for what the agent may run |
| You want to rebuild the agent itself out of plugins | You want a project past 1.0 rather than a developer preview |
| Correctness matters more to you than speed, and you'll check the result anyway | You'll run many small tasks where time and tokens add up |

Whichever you choose, the biggest lesson from these twelve runs applies to both: an agent's "done" is not a test result. Keep hidden or extra checks, and read the diff.

## What can't this comparison tell you?

- **How they do with their intended models.** DeepSeek Harness is built around DeepSeek's own models, and both behave differently with a strong hosted model. I tested a small local one, deliberately the same for both.
- **Anything about big codebases.** Two tiny JavaScript tasks show how each harness behaves, not how it copes with a real repository.
- **Whether task B's gap is solid.** Three runs each is enough to see a pattern, not to prove it.
- **How long it holds.** Both release weekly; a new version could change any line of the table.

## Questions people ask

### Is DeepSeek Harness better than OpenCode?

Not across the board. In my runs OpenCode was faster in every pair and lighter to install, while DeepSeek Harness got the harder task fully right more often and boxes the agent in at the operating-system level. Pick by what you value, and test both on your own code.

### Can DeepSeek Harness and OpenCode run on a local model?

Yes. Both accept any server that speaks the OpenAI API, so a local llama.cpp server works. DeepSeek Harness needs a placeholder API key variable even for a local server, and OpenCode needs a one-time online start to fetch its tools.

### Which is faster, DeepSeek Harness or OpenCode?

OpenCode, in every one of my six pairs of runs: on average 32 against 53 seconds for a small bug fix, and 186 against 287 seconds for a small feature, with fewer tokens generated.

### Which is safer to run unattended?

DeepSeek Harness has the stronger default: an operating-system sandbox. OpenCode's permission rules can be stricter but have to be written by you. In both, check what the agent did rather than its exit code or its summary.

## Reproduce this test

The protocol, in short, for any two agents you want to compare:

1. One model server, same flags, restarted for every run, with no network.
2. One small repository in git, copied fresh for every run, with a visible test the agent can run and hidden tests it can't see.
3. The same prompt, word for word, and the same time limit.
4. After the run: check that the tests weren't changed, add the hidden tests, run everything, and record time, requests, tokens and the result.
5. Three runs or more per task, and compare means, not best runs.

The prompts I used were "Fix the bug in src/split.js so that `node --test test/split.test.js` passes. Do not edit any file under test/." and "Implement parseDuration in src/duration.js as described in README.md, so that `node --test test/duration.test.js` passes. Do not edit any file under test/." The [DeepSeek Harness review](https://deependra.in/writing/deepseek-harness-review) has the provider configuration and the model server's flags.

If "harness" made you think of Google's research tool: [Harness²](https://deependra.in/writing/google-harness2-review) is a different thing, a framework that tries to improve an agent's harness automatically, and I ran that on a real task too.

## How I do this

Both projects belong to their makers and contributors; this is an independent comparison. Picking and setting up coding agents for a team, with sandboxing, permission rules and checks that don't rely on the agent's own word, is the work I do in [AI coding agent enablement](https://deependra.in/services/ai/ai-coding-enablement).

## Sources

1. [DeepSeek Harness (GitHub, deepseek-ai/deepseek-harness)](https://github.com/deepseek-ai/deepseek-harness)
2. [OpenCode (GitHub, anomalyco/opencode)](https://github.com/anomalyco/opencode)
3. [llama.cpp (GitHub, ggml-org/llama.cpp)](https://github.com/ggml-org/llama.cpp)
4. [Qwen3.5-9B GGUF (Hugging Face, unsloth/Qwen3.5-9B-GGUF)](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)
