来源：https://www.productcompass.pm/p/deepseek-harness-vs-claude-code
取文：2026-12-01，直接下载网页，extract.py 抽取

DeepSeek Harness vs Claude Code (and OpenCode, Codex): The Same Model, Measured

On my Bug Hunt Bench, DeepSeek V4.1 Flash 1017 at max effort fixed 42.7 of 105 planted bugs per run in DeepSeek Harness and 39.1 in Claude Code, at $1.84 against $1.01 a run. With seven runs each, that gap is inside run-to-run noise, though DeepSeek Harness led Claude Code at all three effort levels. Pi, a small open-source harness, scored 42.2 for $0.83.

I build AFK Pilot, a free VS Code extension that runs both harnesses side by side, and it has over 210,000 installs. Last updated: November 29, 2026.

[![DeepSeek V4.1 Flash 1017 on Bug Hunt Bench by harness: mean planted bugs fixed of 105, and cost a run](images/img-01-e179fa.png)](https://substackcdn.com/image/fetch/$s_!4TXN!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F324bce02-8180-4444-b0ef-c402a40054e2_2472x2806.png)

DeepSeek V4.1 Flash 1017 on Bug Hunt Bench in nine harnesses, October 17-20, 2026. Means and costs are also in the text below.

## Results: One Model, Nine Harnesses

Mean planted bugs fixed of 105, with the cost per run:

- **Max effort:** DeepSeek Harness 42.7 ($1.84), Pi 42.2 ($0.83), Claude Code 39.1 ($1.01), OpenCode 37.6 ($0.96).
- **High effort:** Pi 40.4 ($0.64), Grok Build CLI 40.4 ($1.36), DeepSeek Harness 39.2 ($1.27), OpenCode 2.0 38.6 ($1.04), OpenCode 36.6 ($0.79), Claude Code 36.4 ($0.82), Codex CLI 33.2 ($3.97), Hermes Agent 32.0 ($0.97), Kilo Code 31.8 ($1.07).
- **Low effort:** DeepSeek Harness 34.8 ($1.06), Claude Code 34.4 ($0.71), Pi 33.8 ($0.46), OpenCode 32.8 ($0.66).

Seven runs each for DeepSeek Harness and Claude Code at max, five for every other row. That's 89 runs in all. Codex CLI's score is a floor: four of its five runs hit the bench's three-hour limit on one repository and were scored as they stood.

## Is the Gap Real?

Not on its own. At max effort the gap is 3.6 points and the runs overlap: Claude Code's ranged from 34 to 46, DeepSeek Harness's from 39 to 47. An exact permutation test gives p = 0.14, and a bootstrap puts the gap's 95% range at −0.4 to +7.3 points.

But the direction held: DeepSeek Harness led by 0.4 points at low, 2.8 at high and 3.6 at max. Pooled across levels, the edge is borderline (p = 0.09). At max, DeepSeek Harness and Pi both beat OpenCode outside the noise (p = 0.02 and p = 0.01).

One setup difference: Claude Code ran with its subagent tool off, the bench's setting for every Claude Code row, and DeepSeek Harness with subagents on as shipped. Pi has no subagents and scored 42.2, so subagents alone don't explain the gap.

DeepSeek Harness cost 1.8 times as much at max because it read and wrote more tokens. It also fixed about twice as many real bugs nobody planted (44 a run against 23), which the bench never adds to the score.

## How the Bench Ran

Bug Hunt Bench hides 105 real bugs in two production codebases. An agent gets one round per codebase, a judge grades every diff blind against an answer key, and the score counts planted bugs only ([method and receipts](https://bughunt.productcompass.pm/)).

- **The harness was the variable.** Same model, DeepSeek's own API and one account, same repositories, web search and fetch off, October 17-20, 2026, with DeepSeek Harness (dsh) 0.2.1-rc.2 and Claude Code 2.1.302. Claude Code and DeepSeek Harness used DeepSeek's Anthropic-compatible endpoint, six harnesses its OpenAI-compatible one, and Codex its Responses endpoint.
- **Effort was checked** in the API requests of eight harnesses, and for Claude Code by an earlier capture of its `--effort` flag. Grok Build CLI sends none to a custom model, so DeepSeek's default, high, applied.
- **Clean runs only.** Five runs that looked for the answers outside their own folder were voided and rerun: two Claude Code, one DeepSeek Harness and two Grok Build CLI. An integrity warning was added to the task after the first three. Claude Code carried it on only 4 of 7 runs at max and 3 of 5 at high and at low, and its runs with and without it differ in no consistent direction.
- **Costs are off-peak.** Peak hours (01:00-04:00 and 06:00-10:00 UTC on weekdays) cost twice as much. The four on the public board (DeepSeek Harness, Claude Code, Pi and OpenCode 1.19.3) can be checked in its [runs.csv](https://github.com/phuryn/bug-hunt-bench/blob/main/results/runs.csv). The other five are list price on DeepSeek's token counts ([write-up](https://x.com/PawelHuryn/status/2112571119412646370)).
- **One model only.** This measures harnesses, not the vendors' own models. For scale, Claude Code running Anthropic's Sonnet 5.5 at max effort scored 51.3 at $154.03 a run, and Codex CLI with OpenAI's GPT-6 Astra at max scored 45 at $33.03.

## What It Means for Choosing a Harness

If score per dollar on this model is the question, Pi led. If you want DeepSeek's own stack, DeepSeek Harness scored at least level with Claude Code, at a higher cost per run. The fair test is your own repository. Outside the score (vendors' pages, rechecked November 29):

- **License.** DeepSeek Harness is open source under MIT ([GitHub](https://github.com/deepseek-ai/deepseek-harness)). Claude Code is proprietary.
- **Status.** DeepSeek Harness is in developer preview, with prereleases only. Claude Code is a released product.
- **Where it runs.** DeepSeek Harness: a CLI, a local Web UI and a desktop app. Claude Code: the terminal, desktop, VS Code, JetBrains, web and phone ([overview](https://code.claude.com/docs/en/overview)).
- **Pricing.** DeepSeek Harness is free, and you pay the model provider ([DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing)). Claude Code comes with Claude Pro ($20 a month, or $17 billed annually), Max ($100) and Ultra ($200), or runs on an API key.

They aren't either-or: DeepSeek Harness can run Claude Code inside it as a subagent, and Claude Code can run DeepSeek's models.

## Run DeepSeek Harness and Claude Code Side by Side

AFK Pilot runs both in VS Code or Cursor, each in its own conversation, next to Grok Build, Muse Code, Codex and Antigravity. AFK Pilot Desktop (formerly Grok Build Desktop) is the standalone app.

1. Install AFK Pilot: search Extensions in VS Code 1.106+ or Cursor for "AFK Pilot" or the ID `grok-vscode-phuryn`.
2. In Settings → Providers, connect DeepSeek with an API key, which stays in the app's secure storage, and Claude Code through its own CLI. AFK Pilot installs a pinned copy of DeepSeek's own harness.
3. In a DeepSeek chat, pick DeepSeek V4.1 Flash 1017 and the effort, then Default or Minimal in the context popover before the first message. Default is built to ask before actions dsh flags, but in my Windows tests it never asked, and Minimal never asks.
4. Open the other chat beside it with **Open to the side** in a Projects row's menu.

[![AFK Pilot chat on DeepSeek's harness, with DeepSeek V4 Pro, V4.1 Flash 1017 and V4 Flash in the picker](images/img-02-d30525.jpg)](https://substackcdn.com/image/fetch/$s_!tc8i!,f_auto,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F32c379fa-c155-41c1-94b1-06e8b0a9a549_2240x1328.png)

DeepSeek's harness in AFK Pilot, with V4.1 Flash 1017, the model benchmarked here, in the picker. Invented project.

Link the computer once at afkpilot.com to open either chat from your phone.

More: [DeepSeek Harness in VS Code](https://www.productcompass.pm/p/deepseek-harness-in-vs-code), [the AFK Pilot extension](https://www.productcompass.pm/p/grok-build-vscode) and [AFK Pilot's remote control](https://www.productcompass.pm/p/grok-remote-control).

[Install AFK Pilot for VS Code](https://marketplace.visualstudio.com/items?itemName=PawelHuryn.grok-vscode-phuryn)

## FAQ

**Is DeepSeek Harness better than Claude Code?**

On Bug Hunt Bench in October 2026, it scored a little higher on the same model, but within run-to-run noise: 42.7 of 105 planted bugs against 39.1 at max effort, seven runs each, with Claude Code's subagents off. It led at all three effort levels, and it also fixed about twice as many real bugs nobody planted (44 a run against 23).

**Can Claude Code use DeepSeek models?**

Yes. Point Claude Code at DeepSeek's Anthropic endpoint, as DeepSeek's [Claude Code guide](https://api-docs.deepseek.com/quick_start/agent_integrations/claude_code) shows, and set every model variable, since DeepSeek maps claude-opus names to V4 Pro, at V4 Pro's price. DeepSeek's guide sets these on macOS or Linux (on Windows, set them in PowerShell, as `$env:ANTHROPIC_MODEL="deepseek-flash[1m]"`):

```
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=<your DeepSeek API key>
export ANTHROPIC_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-flash[1m]
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-flash
export CLAUDE_CODE_EFFORT_LEVEL=max
export CLAUDE_CODE_AUTO_COMPACT_WINDOW=786432
claude
```

The bench used the same endpoint with `--model deepseek-flash[1m]` and `--effort` set per row. Anthropic's [Remote Control](https://code.claude.com/docs/en/remote-control) doesn't work with a custom base URL.

**Which is cheaper, DeepSeek Harness or Claude Code?**

On the same model, Claude Code: $1.01 a run against $1.84 at max effort. Both are free to run on a DeepSeek API key: you pay DeepSeek per token, at half price off-peak. Pi was cheaper than both, at $0.83.

**DeepSeek Harness vs OpenCode: which scores higher?**

DeepSeek Harness, at every effort level: 42.7 against 37.6 at max, 39.2 against 36.6 at high, 34.8 against 32.8 at low. The max gap is outside run-to-run noise. OpenCode costs less, $0.96 against $1.84 at max.

**DeepSeek Harness vs Codex: which did better?**

At high effort, DeepSeek Harness fixed 39.2 and Codex CLI 33.2, at $1.27 and $3.97 a run, and Codex's score is a floor because of the time limit. That's Codex CLI on a DeepSeek model, set up as DeepSeek [documents for Codex](https://api-docs.deepseek.com/quick_start/agent_integrations/codex), not on OpenAI's own models.

**Does DeepSeek Harness have a GUI?**

Yes. It ships a local Web UI (`npx @deepseek-ai/dsh web`) and a desktop app for macOS on Apple silicon and Windows x64. There's no official VS Code extension and no phone app for the harness (DeepSeek's iPhone and Android app is its chat assistant).
