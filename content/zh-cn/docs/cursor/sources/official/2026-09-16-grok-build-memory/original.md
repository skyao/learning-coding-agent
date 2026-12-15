来源：https://grok.com/news/grok-build-memory
取文：2026-12-15，Wayback 快照 20261209214703

Grok Build now has memory. As you work, it keeps notes on the conventions, decisions, and project facts that come up, and later sessions read those notes before touching related code. Grok Build gets better the more you use it.

## [What it remembers](#what-it-remembers)

Memory holds the details most likely to matter in a later session: how the team writes and reviews code, decisions and the reasoning behind them, and durable facts about the project, from where a subsystem lives to which command runs the suite. Task state, tentative conclusions, secrets, and anything the repository or its docs already cover are left out.

Notes are kept per project, plus a global set for preferences that apply everywhere.

## [Written in the background](#written-in-the-background)

Capture runs after a turn completes and never blocks the session. Grok reviews the finished turn, writes anything worth keeping as a markdown note, and continues. Over time, `/dream` folds those notes into topic files, one per subject, so each project ends up with a small set of organized references.

When you return to a project, Grok reads the topics that cover the area it is about to work in. Instructions in the current conversation take precedence over anything in a note.

## [Browsing memory](#browsing-memory)

`/memory` opens a read-only browser of every memory file, grouped by scope, with a preview of the selected file. It is the fastest way to see what a session produced, and to find the file to edit when a note is wrong.

## [New commands](#new-commands)

- `/memory` opens the browser above.
- `/dream` organizes recent notes into topic files, for example `topics/testing.md`. Dream also runs on its own periodically in the background.

## [Availability](#availability)

Memory is available in Grok Build now. It applies to new sessions: run `/new` or start a fresh `grok`, and notes begin after the first completed turn.
