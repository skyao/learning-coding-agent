来源：https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-11/?lang=en
取文：2026-12-14，直接下载网页，extract.py 抽取；删去分类链接、作者与日期信息、封面图和页尾分享链接

FRIDAY Claude Code news, 11 December 2026: a new safety check for auto mode, backslashes on Windows and /ship on Windows

Auto mode's built-in safety check is ending and a check on the server takes over. Also this week: four releases, Bash on Windows follows Git Bash, the /ship watch works on Windows and npm on Node 18 and 20 gave a version from June.

**FRIDAY Claude Code news, 11 December 2026.** Auto mode's built-in safety check is ending. Since 2.1.339, Claude Code warns sessions that don't yet get its replacement, a check on Anthropic's server. On Windows, Bash has treated backslashes the way Git Bash does since 2.1.340, and the `/ship` watch now works on native Windows too. Since [last week's overview](https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en), four releases came out (2.1.339, 2.1.340, 2.1.341 and 2.1.345) with 393 changelog lines between them.

> Checked on 11 December 2026 against the Claude Code changelog, the release dates on npm, the official documentation at code.claude.com and Anthropic's announcements. I use Claude Code 2.1.341 on Windows 11 myself. The descriptions come from those sources; I have not tested every feature myself. This article was written with help from Claude Code.

**Short answer.** If you have one minute, remember these three points. They are my selection, not an official ranking. One: if you use auto mode through a gateway or proxy, check whether your session gets the check on the server. Since 2.1.345, auto mode also no longer approves sandboxed Bash commands by itself. Two: on Windows you no longer need a hook that doubles backslashes. Since 2.1.341, Bash refuses most commands that such a hook has changed. Three: if you install Claude Code with npm on Node.js 18 or 20, run `claude --version` to see what you really have. According to the changelog, you got 2.1.197 there, a version from June.

## What became of last week's announcements?

Four points from the previous overview have moved on, and one date I gave has shifted.

### The /ship watch now works on native Windows

Last week the [/ship documentation](https://code.claude.com/docs/en/ship-command) still said "On native Windows, no watch starts." That sentence is gone. The prerequisites now say: "For a watch on native Windows, Git for Windows and Claude Code v2.1.339 or later". When Claude acts during a watch without a message from you, it writes its git commands on Windows as `git -c core.hooksPath=//./NUL push`. Your own git hooks don't run then. This week's changelogs don't mention `/ship` or `/steward`; the change is only in the documentation.

### /code-review and REVIEW.md: docs and cloud updated

Last week I wrote that the changelog said `/code-review` reads your `REVIEW.md`, while the documentation said the opposite. That has been put right. The [local code review](https://code.claude.com/docs/en/code-review-local) page now says the review follows the `REVIEW.md` at the root of your `origin` remote's default branch (from 2.1.333) and the ones in most subdirectories with committed changes, when you pass a commit range or no target (from 2.1.334). 2.1.341 also fixes `/code-review` ignoring the file in cloud sessions.

### The new look in VS Code is now on by default

Last week you had to switch on the extension's new look yourself. Since 2.1.339, new installs start with it. If you don't want it, turn off `claudeCode.newLook` in the settings. Existing installs keep their current setting, as far as the changelog and documentation show.

### Auto-compact near 400K: the complaint is still open

The 2.1.334 default has not been reverted. The issue asking for the old behaviour back, [#113413](https://github.com/anthropics/claude-code/issues/113413), is still open and had eight reactions on 11 December. A second report joined it, [#116109](https://github.com/anthropics/claude-code/issues/116109), about long sessions that run over several days. One improvement: a size you pick with `/autocompact` is now kept for most later cloud sessions on the same model. In the terminal and VS Code that needs 2.1.340 or later. And 2.1.341 writes the summary directly, without a draft first. That makes `/compact`, auto-compact and `/rewind` faster.

### Correction: Projects for Team turns on from 17 December, not 9 December

Last week I wrote, based on the announcement, that Projects would turn on by default for eligible Team organizations from 9 December. Anthropic's [help article](https://support.claude.com/en/articles/18672918) now gives a different date: "On Team plans, Projects starts turning on by default December 17, 2026". To keep it off, click "Keep disabled" before that date. I could not find when or why the date moved.

Managed marketplaces are still waiting for their automatic updates. 2.1.339 through 2.1.345 have no line about it, and the [documentation on loading plugins](https://code.claude.com/docs/en/plugins/loading) still gives "off for every other marketplace" as the default. Of the ten GitHub issues I mentioned last week, two are closed: [#113427](https://github.com/anthropics/claude-code/issues/113427) about the workspace trust check in VS Code (on 9 December, as completed) and [#113634](https://github.com/anthropics/claude-code/issues/113634) (as a duplicate). The other eight are still open.

## Which versions came out and how do you update?

The newest version under the npm label `latest` is 2.1.341. Version 2.1.345 has been under `next` since 10 December and also has a regular release on GitHub. Version numbers 2.1.338 and 2.1.342 through 2.1.344 did not appear on npm. You see your own version with `claude --version` and update with `claude update`.

| Version | On npm (UTC) | Date in the docs | Lines in the changelog | Label on 11 Dec |
| --- | --- | --- | --- | --- |
| 2.1.339 | Mon 7 Dec, 19:41 | 7 December | 123 | none |
| 2.1.340 | Tue 8 Dec, 20:08 | 8 December | 75 | none |
| 2.1.341 | Wed 9 Dec, 18:20 | 9 December | 90 | `latest` |
| 2.1.345 | Thu 10 Dec, 19:01 | 10 December | 105 | `next` |

I counted the lines in CHANGELOG.md myself: 393 in total, less than half of last week's 978. A quarter is about the VS Code extension (71 lines), almost a tenth about self-hosted runners (31 lines). The `stable` label still points to 2.1.332, as it did on 4 December. The [setup documentation](https://code.claude.com/docs/en/setup) describes stable as "typically about one week old, skipping releases with major regressions". If you're on stable, you don't have the CLI changes from this overview or last week's yet.

## What is changing in auto mode?

Auto mode's built-in safety check is going away. Until now, Claude Code sent a separate request of its own to a classifier to judge whether an action is safe. Its replacement is a check that Anthropic's server does as part of the ordinary model requests. Since 2.1.339, Claude Code warns sessions that connect to Anthropic directly or through a gateway and don't get that check yet. The changelog and the documentation give no end date.

Whether your session already has the check on the server shows in `/status`: `Auto mode server` then reads `Enabled`. According to the [permission modes documentation](https://code.claude.com/docs/en/permission-modes), sessions with a direct connection get it as Anthropic rolls it out, with minimum versions per session type. Through Bedrock, Vertex, Foundry or a gateway, Claude Code asks for it by default. It most often goes wrong with an LLM gateway or proxy that doesn't pass on the request for the check, or its result. If no result arrives, Claude Code denies the action rather than run it unchecked. If you run a gateway yourself, let the request and the result through. Until that's sorted, the documentation recommends Manual mode, and allow rules for the actions Claude may take in `-p` runs.

As long as the check on the server doesn't reach your session, Claude Code falls back on its own classifier requests, which are billed as token usage. On a Pro, Max, Ultra or Team plan you never see that notice. On other accounts it starts with "We're changing auto mode to no longer charge for classifier requests in Claude Code. However, this session isn't eligible." According to the [documentation on those charges](https://code.claude.com/docs/en/auto-mode-classifier-billing), the API will at some point stop accepting those fallback requests. After that, in an interactive terminal session you approve every action auto mode would check yourself, with the message `Auto mode can't check actions in this session, so this one needs your approval`. That only stops once the gateway lets the check through and you restart Claude Code; `/clear` isn't enough.

Hooks are affected too. A hook that changes an action's input after the server has reviewed it can cause the action to be denied with no verdict. In the terminal and in VS Code, on a direct connection to the Anthropic API, the message then contains: `a hook changed this call's input after auto mode reviewed it`. Since 2.1.339, Claude Code warns sessions that connect directly or through a gateway about what will change for such hooks.

Auto mode also got these changes this week:

- Since 2.1.345, sandboxed Bash commands are checked like any other command. `sandbox.autoAllowBashIfSandboxed` no longer approves them in auto mode, and an ask rule on all of `Bash` asks for these commands too.
- Approvals from hooks of skills, commands and agents no longer count in auto mode (2.1.345). Hooks in your own settings and in plugins can still approve.
- Browser and simulator actions from MCP servers, such as Playwright clicks, are blocked when the safety check flags them, even if a rule allows them (2.1.340).
- In auto mode, Claude is told to stop only the programs it started itself, unless you ask it to stop another (2.1.341).
- When the check can't run, auto mode asks you more often instead of refusing (2.1.339).
- Auto mode blocked ordinary work as if it were a way around a tool that Claude Code itself had turned off, such as PowerShell on Windows. 2.1.345 fixes that.

## What's new for Windows users?

The change with the most consequences, in my view: since 2.1.340, Bash commands treat backslashes the way Git Bash does. The changelog comes with a concrete task: "check skills and instructions for commands with two backslashes in a row". If you wrote paths such as `C:\\Users\\...` in a skill, in CLAUDE.md or in your own instructions to work around the old behaviour, that is now wrong.

2.1.341 goes one step further. Bash there refuses most commands whose backslashes a `PreToolUse` hook has doubled. The changelog: "Remove such a hook: since 2.1.340 it isn't needed, and it can make `rm` delete the wrong files". If you use such a hook as a workaround, remove it.

Also for Windows:

- `/ship` and `/steward` can start a watch, with Git for Windows and 2.1.339 or later (see above).
- Since 2.1.341, Bash commands ask before they write, move or delete shortcuts (`.lnk`) and system files.
- Temp paths use long names where `%TEMP%` has a short 8.3 name (2.1.339). Hooks and permission rules that name the short path should name the long one too.
- A `.claude.json` that was online-only in a cloud drive and couldn't be read got replaced with default settings. 2.1.339 fixes that.
- Memory use per session is about a quarter lower (2.1.340).
- Fixed in 2.1.345: garbled output in Japanese, Chinese and Korean, slow downloads and zip commands in PowerShell, and subagents and workflows failing after sleep.
- Fixed in 2.1.340: commands that hung on an unreachable network drive or over SSH, and tools of local Python MCP servers hanging when they started another program.

The new protection of logins in the sandbox, below, doesn't apply to native Windows: the Bash sandbox runs on macOS, Linux and WSL2.

## Why can't a sandboxed command read your SSH key anymore?

Since 2.1.341, the sandbox hides common credential locations from sandboxed commands. According to the [sandboxing documentation](https://code.claude.com/docs/en/sandboxing), these include `~/.ssh` (except `known_hosts`, `allowed_signers` and `*.pub` files), `~/.aws` and `~/.config/gcloud`. A sandboxed `git push` over SSH or an `aws` command can suddenly fail because of it.

To make one location readable again, use `sandbox.filesystem.allowRead` in your user settings. To undo all of it, set `sandbox.credentials.preset` to `"none"`. The desktop app has separate rules for admins. In 2.1.341, hiding is paused there, with a few exceptions. In 2.1.345, sandboxed commands in the Code tab can read the logins again when only `allowedWorkspaceFolders` turns the sandbox on.

## What changes for scripts and CI?

The biggest point for CI, in my view: an install bug that had been there since July. The 2.1.345 changelog: "Fixed `npm install` on Node.js 18 and 20 installing 2.1.197, a version from June". An explanation is in the `engines` field, 2.1.197 allows Node.js 18, 2.1.198 requires Node.js 22 or later, as do 2.1.332 and 2.1.341, and 2.1.345 allows Node.js 18 again. 2.1.198 came out on 1 July. I could not establish whether Node.js 18 and 20 still get 2.1.197 now, while `latest` points to 2.1.341. If you run Claude Code in CI on an older Node version without a pinned version number, run `claude --version` to see what really runs. On 11 December, 2.1.345 is still under `next`, not under `latest`.

Also:

- **Accept edits mode asks before every `mv`** (2.1.340). Headless runs, background sessions and scheduled tasks in that mode now need an allow rule, such as `Bash(mv *)`.
- **`claude -p` stops before it continues another account's or API key's session** (2.1.341, rolling out). `--allow-account-switch` or `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` lets it continue.
- **Key hints in dialogs are lower case**, such as `enter to confirm` (2.1.341). Update scripts that look for the old text.
- **The binaries are compiled ahead of time** (2.1.339). They ignore `BUN_INSPECT` and most `BUN_OPTIONS`. On Linux, Claude Code may fail to start with `vm.overcommit_memory=2` or with some `ulimit -d` values under 7 GB. Look there if a container no longer starts after the update.
- **`claude -p` shows the error** when a built-in command such as `/compact` fails, instead of a blank line (2.1.341).
- **Numeric environment variables keep their unit** (2.1.339): `64k` means 64000. Durations like `60s` are ignored instead of read as 60.
- **Admins can lock the effort level** with `lockedEffortLevel` in managed settings (2.1.340).

## Why does Claude Code sometimes switch models?

On 8 December, Anthropic extended its [Usage Policy for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis). You may no longer use Claude to develop "novel or improved methods to break widely used cryptography". The added safeguards are live on Opus 5.5, Fable 5.2 and Mythos 5.2. According to Anthropic, they are expected to affect less than 0.006 percent of sessions on Opus. The announcement says ordinary work shouldn't be affected, such as adding encryption to an app or replacing an outdated cipher suite. Anthropic does add that the safeguards may flag permitted work by mistake; you report such a case with `/feedback`.

When a message is flagged this way, Claude Code 2.1.345 switches automatically: from Fable 5.2 to Fable 5.1 and from Opus 5.5 to Opus 5. 2.1.341 fixes Remote Control on phones and the web not telling you when such a switch happened.

Also around fast mode: since 2.1.345, subscribers see a notice in `/fast`, and at startup when fast mode is on, that fast mode is paid from usage credits. That is not a new rule. The [fast mode documentation](https://code.claude.com/docs/en/fast-mode) already said it is available on subscriptions "via usage credits only". 2.1.341 fixes `/model` and `/fast` sometimes saying fast mode was on when it wasn't.

## What else changes in the CLI?

### Claude's questions without previews

2.1.339 removes the option previews and the "Chat about this" row from the multiple-choice questions Claude asks in the terminal. Instead, you type your own answer on any option, and Esc moves what you typed to the prompt. A user reports in [#115029](https://github.com/anthropics/claude-code/issues/115029) that questions with previews have given an `InputValidationError` since that version. Since 2.1.345, other actions Claude had planned in the same reply no longer run after it asks you a question. Claude decides again with your answer.

### /changelog and resumable workflows

Since 2.1.345, `/release-notes` is called `/changelog`. It shows what's new since your last update and can be searched; the old name still works. A workflow that failed or that you stopped can be resumed in `/workflows` with the `p` key. Agents that had already finished don't run again.

### Plan mode and memory

Since 2.1.345, in plan mode Claude decides itself whether to use the Explore and Plan agents. It suggests plan mode only when the right approach is unclear. Auto memory can again act on a go-ahead you asked it to remember, such as "always push after you commit", without asking each time. If you turn auto memory off, Claude really stops saving memories in an open conversation.

### Plugins

Since 2.1.339, open sessions load newly installed plugins by themselves, without `/reload-plugins`. `/plugin install <name>@<marketplace>` installs at user scope right away. Plugins load faster when you have many, especially on Windows (2.1.341). Edits to a third-party marketplace's listing now usually reach you only with a new version or a reinstall (2.1.340).

### Smaller

- The prompt can appear up to 2 seconds sooner at startup (2.1.345).
- Shift-click selects text in fullscreen without dragging, in terminals that pass Shift-clicks on (2.1.345).
- `claude login` and `claude logout` now point you to `claude auth login` and `claude auth logout` (2.1.345).
- Edit rewrote every line ending in files that mix CRLF and LF. 2.1.339 fixes that.
- `/btw` after a break made your next message pay for the whole conversation again. In 2.1.339 it follows `promptCacheTtl`.
- The first message after a pause or after resuming was occasionally sent twice and counted twice toward usage (fixed in 2.1.339).
- Haiku 5.5 is in `/model` on Bedrock, Vertex and Foundry (2.1.339).

## What's new in the VS Code extension?

Since 2.1.339, the new look is the default for new installs (see above). It came with suggested follow-up tasks that start in a new session with one click, Find in the chat with Ctrl+F, and Claude can rename its session. 2.1.339 has 42 VS Code lines, 28 of them fixes.

New in 2.1.345: tools that let Claude see your recent terminal commands with their output and list your open tabs. With permission rules you can make each ask first or turn it off. Two fixes from the same version: pressing Enter twice after a message under a permission prompt approved the request, and the session list started your MCP servers and session hooks each time a window opened. Since 2.1.341, chats only start in folders you trust, including your home folder. On Windows, folders you trusted in VS Code were asked about again in a terminal; that is fixed. JetBrains is mentioned once in the four changelogs, in a fix for double pasting in the terminal on Linux.

## What happened outside the CLI?

No new model and no price change. But this:

- **Claude Tag in Slack is generally available** on Team and Enterprise, since 8 December. According to the [announcement](https://claude.com/resources/articles/claude-tag-generally-available-in-slack), adding Claude to Slack has no per-seat charge; work in channels is billed by usage. It isn't available to organizations with zero data retention or the HIPAA configuration. Admins can now open GitHub repositories read-only (2.1.341).
- **Claude Desktop ignores four managed settings from 17 December** at 12:00 PM Pacific, in current and later versions; earlier versions go on reading them. According to the [configuration changelog](https://claude.com/docs/third-party/claude-desktop/configuration-changelog), these are `coworkTabEnabled`, `chatTabEnabled` and `chatAdvancedFileAnalysisEnabled`, replaced by `desktopHome`, and `sessionRetentionHold`. With that last one, the idle sessions it kept are then permanently deleted, and users get no warning about it. Since 2.1.340, the Claude Code gateway warns at startup about "four settings" that Desktop stops accepting on that date; the changelog names only `chatTabEnabled`.
- **The standalone Claude Design site closes on 14 December**. That has been in the [Claude changelog](https://claude.com/changelog/claude-design-has-moved-into-claude) since 1 December. If you have projects there, move or download them before Monday 14 December.
- **On the Claude Platform**, async tools arrived on the Messages API, and permission policies for custom tools in Claude Managed Agents, with the value `auto` (9 December, [release notes](https://platform.claude.com/docs/en/release-notes/overview)). Security Center is out of beta for Enterprise.

## Which problems are users reporting this week?

The reports below come from users on GitHub. As far as I could see, Anthropic has not confirmed them. I only read titles, labels and reaction counts. Between 5 and 11 December, over 2,300 issues were opened.

- [#114233](https://github.com/anthropics/claude-code/issues/114233) (5 Dec) is by far the largest: Claude in Chrome reportedly blocks all of amazon.com "due to safety restrictions" since 5 December, Amazon Ads and KDP reports included. On 11 December the issue had 325 reactions and 217 comments. At least eight similar reports sit next to it, including [#114246](https://github.com/anthropics/claude-code/issues/114246) about the AWS Console on Windows.
- [#115029](https://github.com/anthropics/claude-code/issues/115029) (8 Dec): questions with option previews are reportedly refused since 2.1.339.
- [#115034](https://github.com/anthropics/claude-code/issues/115034) (8 Dec): `@` imports in CLAUDE.md with Windows paths with backslashes are reportedly skipped silently.
- [#115947](https://github.com/anthropics/claude-code/issues/115947) (9 Dec), labelled data-loss: Claude Code reportedly ran an unrequested `rd /s /q` over SSH on a Windows PC, and broken quoting wiped user data.
- [#116200](https://github.com/anthropics/claude-code/issues/116200) (10 Dec): limits reportedly run out much faster since 10 December with parallel agents and subagents. As in earlier weeks, reactions are few and no changelog line matches it.

## Update or stay on stable?

My advice, and this is an opinion. On your own development machine: update to 2.1.341. On Windows you then get the new backslash handling and the fixes for commands that kept running. If you use a hook that doubles backslashes, remove it first. 2.1.345 has the most fixes, but is still under `next`.

For CI and build servers: first check which version really runs, especially on Node.js 18 or 20. If you work in accept edits mode, add an allow rule for `mv`. If a script resumes sessions of another account, test `claude -p` with the new account check. If you run auto mode behind a gateway, check in `/status` that `Auto mode server` reads `Enabled` before you move to 2.1.345. Stable is still on 2.1.332 and has none of this yet.

## Frequently asked questions

### What is the newest version of Claude Code?

On 11 December 2026, the npm label `latest` points to 2.1.341, from 9 December. Version 2.1.345, from 10 December, is under `next`. The `stable` label points to 2.1.332. You check your version with `claude --version`.

### Does /ship work on Windows now?

Yes. According to the documentation, the `/ship` and `/steward` watch starts on native Windows with Git for Windows and Claude Code 2.1.339 or later. For a repository on GitHub you also need the GitHub CLI 2.63 or later.

### Why can't Claude use my SSH key in the sandbox anymore?

Since 2.1.341, the sandbox on macOS, Linux and WSL2 hides locations such as `~/.ssh` and `~/.aws` from sandboxed commands. You bring back one path with `sandbox.filesystem.allowRead`; all of them with `sandbox.credentials.preset` set to `"none"`.

### Do I need to change backslashes in my Windows instructions?

Yes, if you doubled them. Since 2.1.340, Bash treats backslashes the way Git Bash does. The changelog asks you to check skills and instructions for two backslashes in a row, and to remove a `PreToolUse` hook that doubles backslashes.

### Why is my session suddenly using Fable 5.1 or Opus 5?

Since 2.1.345, Claude Code switches when its safeguards flag a message as cryptanalysis: from Fable 5.2 to Fable 5.1 and from Opus 5.5 to Opus 5. This follows from the Usage Policy that Anthropic extended on 8 December.

### How do I turn off the new look in VS Code?

Turn off `claudeCode.newLook` in the VS Code settings. Since 2.1.339, new installs start with the new look.

## Further reading on this site

- [FRIDAY Claude Code news, 4 December 2026](https://www.vandeblaak.com/blog/friday-claude-code-nieuws-2026-12-04/?lang=en), the previous overview: auto-compact near 400K, REVIEW.md and the new look in VS Code.
- [Letting Claude Code work autonomously: auto mode, the Ralph loop and tmux](https://www.vandeblaak.com/blog/claude-code-autonoom-laten-werken-de-complete-gids/?lang=en). This week, auto mode's safety check changed.
- [Claude Code for Windows maintenance](https://www.vandeblaak.com/blog/claude-code-windows-onderhoud/?lang=en), a hands-on report on Windows 11 about what Claude Code does well there and what it doesn't.
- [AgentShield explained: see and limit what Claude Code does on your computer](https://www.vandeblaak.com/blog/agentshield-claude-code-beveiligen/?lang=en), for anyone who uses hooks for security.
- [Claude Code in the terminal: every mode and mod you can switch on](https://www.vandeblaak.com/blog/claude-code-terminal-modi-mods/?lang=en), the background to plan mode, auto mode and plugins.

## Sources and further reading

### Official documentation

- [Permission modes](https://code.claude.com/docs/en/permission-modes), section "Server-side classifier review", Anthropic, accessed 11 December 2026.
- [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing), Anthropic, accessed 11 December 2026.
- [The /ship command](https://code.claude.com/docs/en/ship-command), prerequisites for a watch on native Windows, Anthropic, accessed 11 December 2026.
- [Local code review with /code-review](https://code.claude.com/docs/en/code-review-local), section on REVIEW.md, Anthropic.
- [Sandboxing](https://code.claude.com/docs/en/sandboxing), section "Credentials hidden by default", Anthropic.
- [Fast mode](https://code.claude.com/docs/en/fast-mode), Anthropic.
- [Loading plugins](https://code.claude.com/docs/en/plugins/loading), default for automatic updates, Anthropic.
- [Setup and release channels](https://code.claude.com/docs/en/setup), Anthropic.
- [Claude Desktop configuration changelog](https://claude.com/docs/third-party/claude-desktop/configuration-changelog), settings that lapse on 17 December 2026, Anthropic.
- [Help article on Projects on Team and Enterprise](https://support.claude.com/en/articles/18672918), Anthropic, accessed 11 December 2026.

### Releases

- [Claude Code changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), Anthropic on GitHub, versions 2.1.339 through 2.1.345, fetched 11 December 2026.
- [Changelog in the documentation](https://code.claude.com/docs/en/changelog), Anthropic, with the date per version.
- [npm registry, package @anthropic-ai/claude-code](https://www.npmjs.com/package/@anthropic-ai/claude-code): publish times, dist-tags and the `engines` field, queried 11 December 2026.
- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview), Anthropic, 5 through 11 December 2026.

### Announcements

- [Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis), Anthropic, 8 December 2026.
- [Claude Tag is now generally available in Slack](https://claude.com/resources/articles/claude-tag-generally-available-in-slack), Anthropic, 8 December 2026.
- [Claude Design has moved into Claude](https://claude.com/changelog/claude-design-has-moved-into-claude), Anthropic, 1 December 2026.

### User reports

- Issues in the [anthropics/claude-code](https://github.com/anthropics/claude-code/issues) repository on GitHub, opened between 5 and 11 December 2026: #114233, #114246, #115029, #115034, #115947, #116109 and #116200, plus the status of #113413, #113427 and #113634 from the previous overview. Not confirmed by Anthropic.
