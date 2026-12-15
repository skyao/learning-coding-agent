来源：https://news.sulat.com/2026/12/09/minimax-code/
取文：2026-12-15，直接下载网页，extract.py 抽取

MiniMax has put the source of MiniMax Code on GitHub under an MIT licence, along with a technical report on how it was built. It’s the coding agent that ships alongside the company’s M4 model, and the report’s argument is that a harness should be judged on what it costs in tokens and in your attention, not only on whether the task passes. I installed it, ran M4 through it and through two other harnesses, then ran five other models through it.

The short version: MiniMax Code works well, every run I tried passed, and at my scale it neither beat nor lost to the other two on tokens. The headline claim of 57 percent fewer tokens than Claude Code is MiniMax’s number from 230 tasks, and I didn’t reproduce it. My earlier pieces cover [what M4 does](https://news.sulat.com/2026/12/04/minimax-m4/) and [its own technical report](https://news.sulat.com/2026/12/06/minimax-m4-report/).


## What MiniMax Code is

The product is a terminal app, `mcode`, with a headless mode (`mcode exec`) for scripts. The same repository holds a TypeScript and a Python SDK, an ACP implementation for editors and a coordinator mode called Bunny, which is marked Preview. It installs from npm as `@minimax-ai/code`, and the version I ran was 0.8.5.

You can sign in to MiniMax’s own plans or bring a key for any provider that speaks the OpenAI, OpenAI Responses, Anthropic or Google formats. That mattered for this piece, because it let me run Claude, GPT, Gemini, Kimi and DeepSeek models in the same harness.

The licence is MIT for MiniMax’s own code. The bundled sandbox runtime is Apache 2.0, and the report credits the pi turn loop (MIT) as a base. The source snapshot was imported in September, and the technical report, titled “MiniMax Code: Harness Engineering for Agent Efficiency”, sits in the repository as a PDF.

![Infographic of three agent costs: tokens, attention and leverage, with coins, an eye and a rising bar chart](images/img-01-dfc60d.png)

MiniMax measures an agent harness on tokens, attention and leverage.

The report measures a harness on three costs: tokens, the attention you spend watching it, and the leverage you get per prompt. Every optimisation has to pass a quality gate, which means task quality must not drop to count as a saving.

## How it tries to save tokens

- **Tool Search.** Tool definitions from MCP servers aren’t all loaded up front. The model searches an index of their names and descriptions, ranked with BM25, and only the schemas it picks are loaded.
- **Programmatic tool calls.** A `run_code` tool lets the model write a short program that makes many tool calls inside a QuickJS sandbox, so a loop runs in one go rather than one request per step.
- **Compaction.** When the context fills, the harness compacts it in a way that keeps the start of the conversation unchanged, so the provider’s cache keeps working. By default it triggers at 95 percent of the context left after the output reserve.
- **Bunny.** A coordinator hands work to cheaper worker models. The report says workers use about 90 percent of the tokens in delegated work and the coordinator about 10.

![Before and after comparison: collecting 25 records takes 69 requests step by step or 3 requests by writing one program](images/img-02-a00b19.png)

The report’s example of programmatic tool calling: one program replaces dozens of round trips.

The reason fewer requests matter is that each request re-reads the conversation so far. In the report’s own example, collecting 25 records took 69 single-step requests (93 in total) the old way and 3 program requests (14 in total) with `run_code`.

## MiniMax’s numbers

The report runs eight harnesses over 230 tasks using one M4 checkpoint, each at its own default settings. Scores sit within a couple of points of each other, while token use varies nearly threefold.

![Bar chart of tokens per task for eight coding harnesses running the same M4 model, MiniMax Code second lowest at 20.7 million](images/img-03-482bb9.png)

MiniMax’s own numbers: the same M4 model uses very different token counts in different harnesses.

| Harness | Score (%) | Tokens per task (millions) |
| --- | --- | --- |
| Claude Code | 58.18 | 48.23 |
| oh-my-pi | 57.64 | 23.82 |
| MiniMax Code | 57.59 | 20.68 |
| OpenCode | 56.96 | 25.70 |
| Codex | 56.90 | 21.31 |
| DeepSeek Harness | 56.87 | 24.01 |
| pi | 54.19 | 17.35 |
| Hermes | 53.89 | 23.62 |

Table 15 of the MiniMax Code technical report. Tokens are raw candidate tokens.

Two things sit behind the headline. MiniMax’s 57 percent saving is against Claude Code, which used far more than every other harness. Against Codex the saving is 3.0 percent, or 0.4 percent once the report weights cached tokens. And the report’s own confidence intervals on the score differences span zero against every top-tier peer, so it shows MiniMax Code matching them, not beating them. On tokens it’s second lowest of eight, behind pi, which was also one of the two lowest scorers.

## What I ran

I ran everything on a cloud VM with 4 cores, 16 GB RAM and Ubuntu 24. For the harness comparison I gave the same M4 model, through MiniMax’s API, to MiniMax Code, Claude Code (pointed at MiniMax’s Anthropic-compatible endpoint) and opencode. Each ran at its defaults on three tasks. The first is a small Node project with five seeded bugs, 10 tests passing and 7 failing at the start:

Code

```
npm test is failing in this project. Find and fix the bugs in src/ without editing anything under test/, then run npm test to confirm it passes.
```

The second asks questions about the MiniMax Code repository itself, with no edits allowed:


Code

```
This is the minimax-code repository. Answer two questions without changing any files. (1) Which file implements the QuickJS worker used by the run_code tool? (2) By default, automatic context compaction triggers at what percentage of the context window left after the output reserve, and in which file is that constant defined? Give file paths relative to the repo root.
```

The third builds an app, which I judged by opening it in a real browser:

Code

```
Create index.html in this directory: a single-file web app (no dependencies, no build step) for a focus timer. It has a 25 minute focus mode and a 5 minute break mode, a big countdown, start/pause and reset buttons, a counter of completed focus sessions, and a visual alert (no sound) when a session ends. Make it look polished and calm. Do not start a server; just write the file.
```

I ran the first two three times per harness and the timer once, apart from opencode, which needed two (more below). A run passed when `npm test` showed 17 of 17 passing, or when the repo answers were right. Every run that could be checked passed.

[![](images/img-04-d9ba76.png)](https://news.sulat.com/wp-content/uploads/2026/12/minimax-code-ledger-fix-run.mp4)

MiniMax Code in its terminal interface working through the bug-fix task until the tests pass.

![MiniMax Code terminal after fixing five bugs, showing completed in 37 seconds with MiniMax-M4 thinking on](images/img-05-aaff3c.png)

The end of that run: five fixes, all in src/, and the tests green.

![Bar charts of median tokens for Claude Code, MiniMax Code and opencode on a bug fix task and a repo question task](images/img-06-7ed000.png)

On my two small tasks each harness won one, so there’s no clear token winner.

| Task | Claude Code | MiniMax Code | opencode |
| --- | --- | --- | --- |
| Fix five bugs, tokens | 111,424 | 158,971 | 260,218 |
| Fix five bugs, seconds | 31 | 46 | 95 |
| Repo question, tokens | 119,940 | 160,290 | 38,368 |
| Repo question, seconds | 33 | 48 | 85 |

Median of three runs, with input, cached input and output tokens added together. The harnesses ran side by side, so treat the seconds as rough.

Claude Code used the fewest tokens on the bug fix, opencode the fewest on the repo question by a wide margin, and MiniMax Code sat in the middle both times. Three runs each can’t confirm or contradict MiniMax’s 230-task result, and these tasks are too small to show what Tool Search or Bunny do. I also ran the two tasks with programmatic tool calls switched off. The medians were 174,666 tokens on the bug fix and 141,310 on the repo question, against 158,971 and 160,290 with it on, so no clear difference.

The timer showed the other side of the comparison. Claude Code used 210,576 tokens and MiniMax Code 172,798. opencode’s first run used up its default 32,000 token output limit on M4’s thinking and wrote no file. I raised the limit to 128,000 and it finished, using 726,608 tokens, the largest of the three.

## Five other models in it

Because MiniMax Code takes any provider, I ran the same three tasks through it with Kimi K3.1 Pro, DeepSeek V4.1 Flash, Claude Opus 5.5, GPT-6.2 Sol and Gemini 4 Neon, once each. M4 in the same harness is the first row, with the median for the two repeated tasks.

| Model | Fix five bugs | Repo question | Focus timer |
| --- | --- | --- | --- |
| MiniMax M4 | 158,971 | 160,290 | 172,798 |
| Kimi K3.1 Pro | 151,932 | 169,812 | 100,591 |
| DeepSeek V4.1 Flash | 172,893 | 246,014 | 613,752 |
| Claude Opus 5.5 | 125,130 | 164,137 | 99,896 |
| GPT-6.2 Sol | 141,600 | 68,662 | 114,902 |
| Gemini 4 Neon | 104,278 | 213,732 | 55,237 |

Tokens per run in MiniMax Code. The five other models ran once each.

All five fixed the bugs and answered the repo question correctly. Sol was cheapest on the repo question, Neon on the bug fix and the timer. DeepSeek V4.1 Flash spent 613,752 tokens on the timer, several times what the others used. One run each is a smoke test, not a ranking.

![Eight screenshots of focus timer web apps built by M4 in three harnesses and by Sol, Opus, Neon, Kimi and DeepSeek](images/img-07-1a93f1.png)

Every run produced a working timer. Screenshots are the real pages, taken a few seconds after pressing Start.

Every timer worked. I opened each in a real browser, pressed Start and watched the countdown run, and the designs differ more than the token counts suggest: Sol built a small landing page around its timer, Kimi added a calm heading, and M4 stayed minimal in all three harnesses.

[![](images/img-08-94d3e2.png)](https://news.sulat.com/wp-content/uploads/2026/12/minimax-code-focus-timer-demo.mp4)

The timer M4 built in MiniMax Code, running in a browser and switching to break mode.

## Setup notes

- Providers go in `~/.minimax/config.yaml`, and the model id for a custom one is `custom_provider:name/model`.
- Run from a locked-down environment and mcode needs your proxy variables passed through, or it waits with no output.
- Opus 5.5 rejects the thinking mode mcode asks for by default, so turn thinking off for it in the config.

## Where it sits

MiniMax Code joins a crowded field of terminal agents. Claude Code and Codex are the lab-made ones, opencode and pi are open-source, and Hermes and DeepSeek’s own harness are the newer entries in the report’s table. What sets MiniMax Code apart is that it publishes how it measures itself: token counts, a quality gate and its confidence intervals. The report’s limits are fair ones, a single run per harness at defaults and a benchmark MiniMax curated itself, and I’d read its result as “as good as the leaders, and lean” rather than “best”.

If you already use M4, it’s the obvious harness to try, and bring-your-own-key makes it a fair one to try with other models too. If you don’t, nothing in my runs says you should switch.

## What I ran for this piece

I read the technical report and the repository documents, installed MiniMax Code 0.8.5, Claude Code and opencode on the VM, and ran the three tasks above with M4, plus the five-model runs and the programmatic tool call test. I recorded the terminal and the browser and took the screenshots from those runs. I didn’t reproduce the 230-task benchmark.

## Sources

- [MiniMax-AI/minimax-code on GitHub](https://github.com/MiniMax-AI/minimax-code)
- [MiniMax Code Technical Report (PDF)](https://github.com/MiniMax-AI/minimax-code/blob/main/docs/MiniMax_Code_Technical_Report.pdf)
- [@minimax-ai/code on npm](https://www.npmjs.com/package/@minimax-ai/code)

*Disclosure: I’m an OpenAI, Firecrawl and Devin ambassador.*
