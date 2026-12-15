来源：https://kingy.ai/blog/cursor-grok-build-agents-window-test
取文：2026-12-15，直接下载

Cursor is now Grok Build. We tested its rewritten Agents Window

Curtis Pyke

MacBook Pro, Apple M4 Pro, 24 GB RAM, macOS 26.3

Two saved 100-line replies. Eight profiled switches and 20 a

No incremental spend. Fixture chat and coding turns used inc

Run 2026-11-30 · checked 2026-11-30


[Full receipt and files](#kingy-receipt)

Lauren Tan says the Grok Build team used a swarm of coding agents to build the first prototype of the window people use to manage coding agents. The rewrite took about six weeks to reach what Tan called “full parity.” We opened the old and new windows on the same Mac and found a more specific story. Chromium recorded shorter click events in Beta. The destination marker appeared later in Beta’s sampled frames. In a follow-up with a separate window recorder, Default also showed the saved reply sooner on this Mac. Beta’s mention picker missed a file in a second workspace folder that Default found. [Lauren Tan’s account](https://x.com/poteto/status/2127474814063645003)

If you mainly work in one repository, the beta is worth trying on a spare project. We recovered an unfinished local worktree chat and completed its task. If you rely on `@` mentions across multiple workspace folders, keep the Default window handy. On version 3.32.24, we could switch back under **Settings → Beta → Agents Window Type**.

## What the team rebuilt in six weeks

Cursor became the Grok Build desktop app on November 30. The rewrite covered the Agents Window, where you open, steer and review agent sessions. The familiar editor still ships alongside it. SpaceXSI says it moved heavy work onto worker threads and separated the new window from the editor’s VS Code internals. The rewritten window launched in open beta. [SpaceXSI launch announcement](https://grok.com/news/cursor-is-now-grok-build)

Tan credits the initial prototype to the engineer posting as @paulr\_co. In her account, he used Grok Build Projects to start parallel agents on the prototype, then the wider team joined through the multiplayer version of Projects to bring it to parity and polish it. They reused Dune, the client framework behind Grok Bot. In her AI Engineer talk, Tan describes Dune’s enforceable architecture and how the Grok Bot team verifies changes. SpaceXSI’s announcement confirms the team used a shared project for the rewrite. The six-week estimate and parity assessment come from Tan. [Tan’s post](https://x.com/poteto/status/2127474814063645003) · [Tan’s AI Engineer talk](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) · [SpaceXSI launch announcement](https://grok.com/news/cursor-is-now-grok-build)

## A faster click still left us looking at the old chat

SpaceXSI says the new Agents Window is three times as responsive and singles out switching between long chats. The launch announcement gives that multiplier without a reproducible test method. We tested that interaction in Grok Build 3.32.24 on an Apple M4 Pro MacBook Pro. We alternated between two saved chats, each with a 100-line reply and a unique final marker. Chromium’s Performance panel recorded eight switches in Default and eight in Beta. There was no model generation during those switches. [SpaceXSI’s performance claim](https://grok.com/news/cursor-is-now-grok-build) · [Chromium interaction timing](https://web.dev/articles/manually-diagnose-slow-interactions-in-the-lab)

| Default window | Beta window |
| --- | --- |
| Click event · **74 ms** | Click event · **24 ms** |
| First sampled new-chat frame · **60 ms** | First sampled new-chat frame · **182 ms** |

Each value is the median of eight switches.

![Eight switches per mode. Median click event durations were 74 and 24 ms. First sampled destination frames were at 60 and 182 ms, Default then Beta.](images/img-01-276995.webp)

*Kingy.ai measurements, November 30, 2026. The second row shows filmstrip samples. The chat could have appeared between recorded frames.*

Beta’s median click event lasted about one-third as long in this pilot. Every Beta switch had a post-click frame that still showed the previous chat. In one switch, Chromium reported a 21 ms click event, and the first saved frame with the destination marker came at 215 ms. Default also had a slow switch. Its first trial showed a loading spinner, with the destination marker first recorded at 393 ms. We kept that trial in the result.

The spacing between screenshots varied. In Beta, the gap between the last captured frame showing the old chat and the first showing the destination marker ranged from 69 to 251 ms. That leaves the exact display time and the ranking of the two window modes on that endpoint unresolved.

### Follow-up: Default showed the saved reply sooner on this Mac

We reran the switch test with a separate Mac window recorder. On the same build and Mac, we kept the window size fixed, docked DevTools below the chat, closed the Changes pane and alternated between the same two saved replies. We measured 12 controlled switches per mode, first in Beta and then in Default. No model generated a new reply.

| Default window | Beta window |
| --- | --- |
| **75–97 ms** | **120–157 ms** |

Each range brackets the sample median from Chromium’s click timestamp to the appearance of the last line of the destination reply. For each switch we checked the last captured frame without that line and the first that showed it. The median gap between those frames was 23 ms in Default and 21 ms in Beta. Beta had one gap of 290 ms, which we kept in the analysis.

Default showed the destination marker sooner in this matched run. Starting the clock at pointer-down gave the same ordering. The test measured the captured app window on one Mac with DevTools running, so the result applies to these chats and this setup.

## The worktree survived. The file picker missed a folder

We started a chat in Default 3.32.23 on a disposable Git worktree, where an uncommitted function was waiting for a test. The app applied a queued update during the mode change. In Beta 3.32.24, we found the old chat by searching for its title. It opened on the same branch with the earlier transcript visible. A follow-up in that chat added just the requested test. We inspected the diff and ran the two unit tests independently. Both passed, and the uncommitted function remained intact.

The multi-folder workspace gave us a different result. In Default, typing the second file’s name after `@` brought up the file. Beta found `summary.py` in the first folder, but a search for the unique file in the second folder returned no file result. We saw the difference on 3.32.24 and repeated the Beta lookup after reopening it. Cursor support had described the same limitation in an earlier beta and suggested pasting the file’s path into the prompt. [Cursor support’s account and workaround](https://forum.cursor.com/t/agents-window-mention-finds-no-files-in-the-other-workspace-roots-multi-root-code-workspace-with-3-31-11-migration-and-beta-view/179118/7)

**Follow-up, November 30.** We reversed the two folders in the same workspace on 3.32.24. Beta then found `pilot-second-root-only.md` in the folder we moved to first place. It returned “No results” for `summary.py`, which had moved to second place. In this test, the miss followed the folder order.

With the original folder order restored, we pasted the second-root file’s absolute path into a Beta chat and asked for the first line. The session showed a read of `pilot-second-root-only.md` and returned the line verbatim. If a file is missing from the picker, try giving the agent its full path in the prompt.

Receipt2026-11-30

Tested
:   Two saved 100-line replies. Eight profiled switches and 20 accessibility marker checks per mode, plus one local worktree handoff and a two-folder lookup.

Machine
:   MacBook Pro, Apple M4 Pro, 24 GB RAM, macOS 26.3

Runner
:   Grok Build 3.32.24 Default and Beta Agents Window, built-in Chromium DevTools

Settings
:   Same two saved replies, DevTools docked, screenshots on. Viewport proportions differed.

Grading
:   Chromium click event durations, manually checked filmstrip markers, verified Git diff and independently rerun unit tests.

Cost
:   No incremental spend. Fixture chat and coding turns used included Grok 4.7 High usage.

Dates
:   run 2026-11-30 · checked 2026-11-30

[Cursor switching and accessibility checks (ZIP)](https://kingy.ai/wp-content/uploads/2026/12/cursor-grok-build-agents-window-test-evidence.zip)

## Limits

This was one Mac, two synthetic histories and one local worktree. DevTools was docked for both recordings, and the captured viewport proportions differed. We measured two sequential blocks and kept all eight scored switches in each mode. Default also displayed a shell-environment warning during its capture. The pilot leaves cold startup, RAM use, long-running cloud agents and cross-platform behavior open.

A separate local MCP probe failed to expose the fixture tool in either mode. That made it an inconclusive check for the reported `envFile` issue. [Earlier beta MCP report](https://forum.cursor.com/t/agents-window-beta-mcp-envfile-is-ignored-for-stdio-servers-works-in-the-ide/179426)

For a real upgrade decision, reopen the chat you need, inspect the pending diff and try attaching a file from every folder you use. In this build, that last check told us more about switching to Beta than the speed multiplier did.

**Test files:** [download our raw results](https://kingy.ai/wp-content/uploads/2026/12/cursor-grok-build-agents-window-test-evidence.zip) (zip, 22 KB, 19 files), with a README that maps each file to the figures on this page. Screenshots are not included. The file-picker findings are written notes only.
