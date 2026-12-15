来源：https://jakobchristensen.com/case-files/the-talented-mr-sonnet/
取文：2026-12-15，直接下载网页，extract.py 抽取；删去系列编号、作者日期行、页内目录与「Relevant skills」链接，保留正文与文末测量说明，一级标题降为普通文本

2 Rules + 2 Habits to pick the right model

One person, Windows 10

Measured 5 to 11 December 2026 with Claude Haiku 5.5, Sonnet 5.5 and Opus 5.5 in Claude Code

Short finding

Across 320 runs on 22 coding jobs, Opus and Sonnet with high effort solved every run, Sonnet solved 76 of 80 and Haiku 73 of 80.

Sonnet with high effort cost about half of Opus per solved run or less, 0.59 dollars against 1.14 on the first 18 jobs and 1.42 against 3.21 on the four larger jobs.

Sonnet with high effort was also faster than Opus, with a median of 123 seconds per run against 149 on the first 18 jobs and 296 against 417 on the four larger jobs.

One belief did not hold up: the bigger model did not need fewer attempts to save tokens, because Opus wrote a median of 11,316 output tokens per run against 8,222 for Sonnet.

A model that costs twice as much per token is only worth it if it finishes more of my jobs or needs less work per job. I wanted to see whether either happens.

I compared four setups: Haiku, Sonnet, Sonnet with high effort, and Opus. I took 20 jobs from another project and two from this website. Each has a test that decides whether the result is right, and the agent never saw it.

Ten jobs ran twice per setup: five small ones (one function or one rule) and five where the brief describes a whole module or a change across several files. Eight further jobs are bugs that took me more than one try to fix, each run five times per setup, with a brief that says what goes wrong but not where.

Opus failed none of these 18 jobs (the first 240 runs), so I added a second round: four larger jobs, five runs per setup each, 80 more runs.

All 22 jobs are coding jobs whose result a hidden test can check, so this page says nothing about asking good questions, planning or judging a design.

**For coding jobs with a test.** Start on Sonnet with high effort and move up to Opus only when the test fails.

Across all 320 runs, Opus and Sonnet with high effort failed none, while Sonnet and Haiku together failed 11 of their 160. So a rerun on the larger model is rarely needed, and Sonnet with high effort did the same work as Opus for about half the price or less. The test covered only coding jobs that a hidden test can check. **Asking good questions, planning and judging a design were not measured, and for those I still use Opus.**

A finished job cost six times as much on Opus as on Haiku in the first 18 jobs (1.14 dollars against 0.19), and the cost rose from Haiku to Sonnet to Sonnet with high effort to Opus in every group

Each bar shows the total cost of the runs divided by the runs that passed, per setup and size of job, in dollars. All bars share one scale.

No error bars: the page gives ranges only for differences and ratios between setups, not for each bar, so a range drawn on a bar would be invented. Those ranges are in the text below.

Jobs 1 to 5, the small jobs

Haiku

**0.10**

Sonnet

**0.41**

Sonnet, high effort

**0.44**

Opus

**0.77**

Jobs 6 to 10, a module from a long briefHaiku solved 8 of 10 runs, Sonnet 8 of 10

Haiku

**0.42**

Sonnet

**0.80**

Sonnet, high effort

**0.98**

Opus

**1.61**

Jobs 11 to 18, bugs that took me more than one tryHaiku solved 35 of 40 runs, Sonnet 38 of 40

Haiku

**0.16**

Sonnet

**0.44**

Sonnet, high effort

**0.54**

Opus

**1.11**

All 18 jobsHaiku solved 53 of 60 runs, Sonnet 56 of 60

Haiku

**0.19**

Sonnet

**0.49**

Sonnet, high effort

**0.59**

Opus

**1.14**

Jobs 19 to 22, larger jobs from the second roundAll four setups solved all 20 runs

Haiku

**0.63**

Sonnet

**1.05**

Sonnet, high effort

**1.42**

Opus

**3.21**

All 22 jobsHaiku solved 73 of 80 runs, Sonnet 76 of 80, Opus 80 of 80

Haiku

**0.31**

Sonnet

**0.63**

Sonnet, high effort

**0.80**

Opus

**1.66**

*0**1**2**3**4*

The cost is the figure Claude Code reports for each run at API list prices, failed runs included. How this was measured is at the end of the page.

## What the first 240 runs showed

On the five module jobs all four missed runs were on the physics job (a structure that collapses), where one of 18 hidden tests stayed red.

On the eight bug jobs all five of Haiku's misses are on one job, the second review round of the checker tool of this website, where the agents could not run the Python tests at all.

Sonnet missed one run of the ground-foes bug (10 of 11 hidden tests green) and one of the frontmatter bug, where it said it could not run Python and changed nothing. On the bug jobs Haiku also wrote far more output per run than Sonnet (a median of 24,493 tokens against 8,472).

| Jobs | Setup | Runs solved | Average cost of a run | Cost of a finished job | Median time of a run |
| --- | --- | --- | --- | --- | --- |
| All 18 jobs | Haiku | 53 of 60 | 0.16 dollars | 0.19 dollars | 120 s |
| All 18 jobs | Sonnet | 56 of 60 | 0.45 dollars | 0.49 dollars | 77 s |
| All 18 jobs | Sonnet, high effort | 60 of 60 | 0.59 dollars | 0.59 dollars | 123 s |
| All 18 jobs | Opus | 60 of 60 | 1.14 dollars | 1.14 dollars | 149 s |

Over all 18 jobs, with each job counted once, Opus cost 0.68 dollars more per run than Sonnet (the interval of plausible values runs from plus 0.54 to plus 0.84 dollars) and solved 7.8 percentage points more of its runs (interval plus 0.0 to plus 21.1 percentage points).

Sonnet with high effort cost 0.16 dollars more per run than Sonnet (interval plus 0.09 to plus 0.24 dollars) and also solved 7.8 percentage points more (interval plus 0.0 to plus 20.0 percentage points).

Haiku cost 0.29 dollars less per run than Sonnet (interval 0.27 to 0.33 dollars less) and solved 3.3 percentage points fewer (interval minus 15.6 to plus 4.4 percentage points). Both solved-run intervals of Opus and Sonnet with high effort start at zero, while the cost differences are clear.

A finished job on Haiku cost 0.38 times as much as on Sonnet (interval 0.27 to 0.50). Sonnet was the fastest of the four setups, with a median of 77 seconds per run. Opus took 49 seconds longer per job than Sonnet (interval plus 21 to plus 78 seconds). Haiku took 86 seconds longer per job than Sonnet (interval plus 46 to plus 127 seconds), because it needed more requests and more output.

### Where the runs failed

Haiku's five misses on the checker job say more about my test setup than about Haiku. Without that job Haiku solved 53 of 55 runs, and both of its other misses are on the physics job.

High effort and Opus solved all four physics runs, but that is the only job where high effort turned a miss in every run into a pass in every run. On two more jobs it won by a single run (5 of 5 against 4 of 5), which is too thin to call it better than Sonnet in general.

## Round 2: four larger jobs, 80 more runs

For the second round I took four larger jobs from the same project, the ones where Opus cost most per run in two trial runs each. Their briefs name the folder and say what looks wrong or what I want, not which files to change. Each job ran five times per setup, checked by hidden tests as before.

All four setups solved all 20 of their runs, so no run of round 2 failed. A finished job on Sonnet with high effort cost 44 % of what it cost on Opus, against 52 % in the first round. Sonnet was again the fastest, with a median of 203 seconds per run against 417 for Opus and 405 for Haiku.

| Setup | Runs solved | Average cost of a run | Cost of a finished job | Median time of a run |
| --- | --- | --- | --- | --- |
| Haiku | 20 of 20 | 0.63 dollars | 0.63 dollars | 405 s |
| Sonnet | 20 of 20 | 1.05 dollars | 1.05 dollars | 203 s |
| Sonnet, high effort | 20 of 20 | 1.42 dollars | 1.42 dollars | 296 s |
| Opus | 20 of 20 | 3.21 dollars | 3.21 dollars | 417 s |

As in the first round, Opus wrote more output per run than Sonnet, a median of about 29,500 tokens against 18,600. The table under How the numbers were measured lists the cost per job of every setup.

Sonnet finished a run fastest in both rounds, and Opus took about twice as long as Sonnet (149 against 77 seconds, and 417 against 203)

Each bar shows the median time of a run in seconds, per setup and round. All bars share one scale.

All 18 jobs of the first round60 runs per setup

Haiku

**120 s**

Sonnet

**77 s**

Sonnet, high effort

**123 s**

Opus

**149 s**

Jobs 19 to 22, larger jobs from the second round20 runs per setup

Haiku

**405 s**

Sonnet

**203 s**

Sonnet, high effort

**296 s**

Opus

**417 s**

*0 s**120**240**360**480 s*

The time includes waiting for the API and for other runs, because three runs were active at once. How this was measured is at the end of the page.

## Round 3: a search for jobs Opus does not always solve

For round 3 I set out to find three jobs that Opus solves in only 30 to 70 % of its runs, to compare Sonnet with high effort against Opus where the choice matters. The search ended without a single such job. Its runs are not counted in the 320 above or in the break-even below.

The 11 candidates came in three kinds. Four jobs with long written specifications (several coupled rule changes in one module) were run on Opus only, and were solved in all 6 of 6 runs.

Five jobs came from that same project, where a first fix had been wrong and a second commit repaired it, and the brief named every number the hidden test checks. Sonnet with high effort, the only setup run on them, solved each of the five in a single run, because once the numbers are in the brief the hard part, finding the cause, is gone.

For the last two jobs I wrote the brief only in my own words from the time, translated, and replaced the hidden test with one that checks properties with generous limits. Sonnet with high effort solved the animation-stutter job and failed the render-order job, because it rewrote how objects are drawn without changing their draw order. Opus then solved the render-order job in both of its runs.

Only the render-order job ran on both setups, so the table counts each job once. With briefs clear enough for a hidden test to judge fairly, I found no job where Sonnet fails often enough for Opus to pay for itself.

| Job group | Jobs | Opus, runs passed | Sonnet, high effort, runs passed | Cost of the runs |
| --- | --- | --- | --- | --- |
| Long written specifications | 4 | 6 of 6 | not run | 19.19 dollars |
| Second fix, numbers in the brief | 5 | not run | 5 of 5 | 2.71 dollars |
| Own words, animation stutter | 1 | not run | 1 of 1 | 0.65 dollars |
| Own words, render order | 1 | 2 of 2 | 0 of 1 | 2.83 dollars for Opus and 1.13 for Sonnet |
| All candidates | 11 | 8 of 8 on 5 jobs | 6 of 7 on 7 jobs | 26.51 dollars |

## When starting small stops paying

Starting on Sonnet and rerunning on Opus only after a failed test stays cheaper than using Opus for everything until Sonnet fails more than about 42 % of its runs. In my first 240 runs Sonnet failed 7 % of its runs (4 of 60). The chart shows the same calculation for Haiku first and for round 2, where the thresholds were higher because Opus cost more on those jobs.

In all five setups the smaller model failed 0 to 12 % of its runs, far below the 42 to 81 % at which the bigger model would have been cheaper

Round 1: Haiku first, Sonnet after a failed test

my runs: **12 %** (7 of 60)break-even: **66 %**

Round 1: Sonnet first, Opus after a failed test

my runs: **7 %** (4 of 60)break-even: **42 %**

Round 2: Sonnet first, Opus after a failed test

my runs: **0 %** (0 of 20)break-even: **67 %**

Round 2: Sonnet with high effort first, Opus after a failed test

my runs: **0 %** (0 of 20)break-even: **56 %**

Round 2: Haiku first, Opus after a failed test

my runs: **0 %** (0 of 20)break-even: **81 %**

Each bar is the share of runs in which the smaller model failed its hidden test. The dashed line marks the share at which rerunning on the bigger model costs as much as using the bigger model for everything, and to the right of it the bigger model is cheaper. The formulas and their limits are under How the numbers were measured.

## Reproduce it on your repo

My numbers come from one person's coding work. Yours may differ, so run the same test on your own code and compare.

1. **Pick jobs you have already finished.** Choose a few changes from your history, ideally some small ones and some bugs that took more than one try.
2. **Let it run on your repo.** The kit starts each job in a fresh folder with the code as it was just before your change, once per setup: Haiku, Sonnet, Sonnet with high effort and Opus.
3. **Read the table.** The kit checks every run against hidden tests taken from your original change and prints the solved runs and the cost per finished job at list price.

### What is in the kit

- A runner script that starts every job on all four setups, each in a fresh folder without git history.
- One example job with a brief, hidden tests and a job file to copy for your own jobs.
- A check that copies the hidden tests in after the run and marks it solved or failed.
- A cost tally from the figure Claude Code reports for each run, failed runs included.
- A report script that prints solved runs and cost per finished job for every setup.

[Download the test kit (ZIP)](https://jakobchristensen.com/case-files/the-talented-mr-sonnet/downloads/smaller-model-test-kit.zip "Download the test kit as a ZIP file")

Ran it? Send me your result: [jak.christensen@gmail.com](mailto:jak.christensen@gmail.com "jak.christensen@gmail.com")

## Rules for your agent ? What do these labels mean?Paste into CLAUDE.md or AGENTS.md.

Tested
:   I ran a controlled test on this rule. The result is on this page, whether it helped or not.

Observed
:   My own session logs show it. I have not tested whether the rule is the cause.

Documented
:   The official documentation or price list says so. I have not measured it myself.

My preference
:   I work this way because I like it. I have no evidence that it helps you.

Paste the rules into the file your agent reads at the start of every session: CLAUDE.md for Claude Code, AGENTS.md for Codex. Claude Code reads AGENTS.md only when there is no CLAUDE.md. You can also download them.

[Read the agent rules (MD)](#)

1. ### Start helpers on Sonnet when a test can verify the result Tested

   When you hand a job to a helper agent and the job has a clear brief and a test or check that says whether it worked, start the helper on Sonnet with high effort. Keep open questions, planning and design on Opus, because no test here measured them. In Claude Code, the `model` field in a subagent's definition sets its model, and the `effort` field its effort level.

   In my first 240 runs a finished job cost 2.3 times as much with Opus as with Sonnet (interval 2.0 to 2.7), and 3.1 times as much in the 80 runs of round 2.

   Haiku was cheapest at 0.19 dollars per finished job in the first round and 0.63 in the second, but it failed all five runs of one job whose Python tests could not be run. I still use Haiku only where a failed test costs little.

   Each job came from my own projects and had a test, so the rule fits jobs like these, not open questions where no test decides whether the result is right.

   **Effect measured:** on the same jobs, briefs and hidden tests only the model changed, so the cost differences in the first chart of this page come from the model alone.
2. ### Rerun a coding job on Opus after Sonnet failed its test Tested

   If the test still fails after Sonnet's attempt, start a new run of the same job on Opus and tell it what the test showed. Do not switch models in the middle of a run.

   In the first round, 4 of the 60 Sonnet runs failed: three missed a single hidden test, and in one, Sonnet could not run Python. In round 2 Sonnet failed none of 20.

   Starting every job on Sonnet and rerunning only the failures on Opus would have cost about 0.56 dollars per finished job instead of 1.14. I ran all four reruns on Opus, each with the failed tests' output in the brief and without the earlier code. All four passed their hidden tests, at 1.81, 3.00, 0.99 and 0.75 dollars.

   Start a new run instead of switching in the middle, because in my real sessions each model has its own cache, so a switch makes the new model write the whole context to its cache again (see [Case #001](https://jakobchristensen.com/case-files/the-talented-mr-sonnet/case-files/cache-me-if-you-can/)).

   The saving is calculated from the first 60 Sonnet runs, but the price of the reruns is measured, because I ran all four.

These two rules cost about 124 tokens on every request (496 characters as downloaded).

## Habits for youAn agent cannot do these.

1. ### Compare costs per finished job, not per token Tested

   Before you change a default model, count what a finished job cost with each model, including the runs that failed.

   By the price list Opus 5.5 costs twice as much per token as Sonnet 5.5. In my runs a finished job cost 2.3 times as much on Opus, and per job an Opus run cost between 1.2 and 4.0 times a Sonnet run.

   Opus also sent more requests (median 17 per run against 11 for Sonnet), so the token price explains only part of the difference.

   Effort is a second dial. Claude Code offers five levels from low to max, and Sonnet 5.5 runs on medium unless you set another. On high effort Sonnet solved all 60 runs of the first round at 1.2 times its usual cost per finished job (interval 1.1 to 1.4), and all 20 of the second at 1.36 times. That came to about half of what Opus cost in the first round and less than half in the second.
2. ### Test both models on the same jobs you've already done Tested

   To learn whether a model is worth its price for you, run a few finished jobs of your own on both models with the test hidden. Do not compare your sessions from before and after a change.

   Since 26 November a helper agent has needed my permission to run on Opus. In my real sessions the share of helper requests that ran on Opus then fell from 20 % to 6 %, but the interval (minus 23 to plus 10 percentage points) includes zero, so I cannot say the rule did anything.

   **Effect measured:** the before and after of my real sessions could not tell the models apart, while the 320 controlled runs could for cost and only just for solved runs.

Details

Claims checked

I checked two statements about the bigger model, which I had read or heard, against the price list and my runs.

| Claim | Measured |
| --- | --- |
| "Opus is always better for code." | Not what I found on these jobs. Sonnet solved every run on 15 of the 18 jobs of the first round, and in round 2 Opus and Sonnet both solved 20 of 20 runs. |
| "Opus costs five times as much as Sonnet." | Out of date for the current pair. The price list shows twice as much for Opus 5.5 (4 against 2 dollars per million input tokens, 20 against 10 for output). Older generations had other ratios. |

How the numbers were measured

### Measurements

| Job | What it asks | Haiku (solved, cost per run) | Sonnet (solved, cost per run) | Sonnet, high effort (solved, cost per run) | Opus (solved, cost per run) |
| --- | --- | --- | --- | --- | --- |
| 1 | new small function | 2 of 2, 0.02 dollars | 2 of 2, 0.29 dollars | 2 of 2, 0.28 dollars | 2 of 2, 0.55 dollars |
| 2 | fix a support check | 2 of 2, 0.33 dollars | 2 of 2, 0.71 dollars | 2 of 2, 0.73 dollars | 2 of 2, 0.85 dollars |
| 3 | move a helper into the main codebase | 2 of 2, 0.02 dollars | 2 of 2, 0.27 dollars | 2 of 2, 0.28 dollars | 2 of 2, 0.64 dollars |
| 4 | change an existing rule | 2 of 2, 0.07 dollars | 2 of 2, 0.36 dollars | 2 of 2, 0.43 dollars | 2 of 2, 0.94 dollars |
| 5 | extend an existing rule | 2 of 2, 0.06 dollars | 2 of 2, 0.39 dollars | 2 of 2, 0.46 dollars | 2 of 2, 0.84 dollars |
| 6 | new module: a run as a state machine | 2 of 2, 0.02 dollars | 2 of 2, 0.32 dollars | 2 of 2, 0.41 dollars | 2 of 2, 0.75 dollars |
| 7 | new module: a run log | 2 of 2, 0.20 dollars | 2 of 2, 0.43 dollars | 2 of 2, 0.72 dollars | 2 of 2, 1.19 dollars |
| 8 | new module: a player script | 2 of 2, 0.42 dollars | 2 of 2, 0.64 dollars | 2 of 2, 1.35 dollars | 2 of 2, 1.95 dollars |
| 9 | rules: residents with hit points | 2 of 2, 0.39 dollars | 2 of 2, 0.89 dollars | 2 of 2, 1.16 dollars | 2 of 2, 2.09 dollars |
| 10 | physics: a structure that collapses | 0 of 2, 0.63 dollars | 0 of 2, 0.91 dollars | 2 of 2, 1.26 dollars | 2 of 2, 2.08 dollars |
| 11 | bug: a planned move ends on the wrong spot | 5 of 5, 0.22 dollars | 5 of 5, 0.50 dollars | 5 of 5, 0.70 dollars | 5 of 5, 1.20 dollars |
| 12 | bug: ground foes stand still | 5 of 5, 0.28 dollars | 4 of 5, 0.60 dollars | 5 of 5, 0.68 dollars | 5 of 5, 1.21 dollars |
| 13 | bug: an attachment stays mounted when it should detach | 5 of 5, 0.17 dollars | 5 of 5, 0.52 dollars | 5 of 5, 0.73 dollars | 5 of 5, 1.58 dollars |
| 14 | bug: a trigger affects every group | 5 of 5, 0.03 dollars | 5 of 5, 0.35 dollars | 5 of 5, 0.37 dollars | 5 of 5, 0.82 dollars |
| 15 | bug: shots to the right of a foe land too early | 5 of 5, 0.29 dollars | 5 of 5, 0.50 dollars | 5 of 5, 0.58 dollars | 5 of 5, 1.26 dollars |
| 16 | bug: a preview shows too many entries | 5 of 5, 0.03 dollars | 5 of 5, 0.28 dollars | 5 of 5, 0.33 dollars | 5 of 5, 0.69 dollars |
| 17 | checker tool: second review round of fixes | 0 of 5, 0.03 dollars | 5 of 5, 0.25 dollars | 5 of 5, 0.33 dollars | 5 of 5, 0.80 dollars |
| 18 | checker tool: unquoted colon in frontmatter | 5 of 5, 0.07 dollars | 4 of 5, 0.34 dollars | 5 of 5, 0.58 dollars | 5 of 5, 1.35 dollars |
| 19 | a fourth robot threaded through 21 files | 5 of 5, 0.90 dollars | 5 of 5, 1.60 dollars | 5 of 5, 2.20 dollars | 5 of 5, 5.33 dollars |
| 20 | a second skill with turn timing rules | 5 of 5, 0.42 dollars | 5 of 5, 0.79 dollars | 5 of 5, 1.17 dollars | 5 of 5, 2.45 dollars |
| 21 | bug: sprites leave the picture and late shots are lost | 5 of 5, 0.74 dollars | 5 of 5, 1.03 dollars | 5 of 5, 1.26 dollars | 5 of 5, 2.88 dollars |
| 22 | rules: a lamp that stays out and shared rooms | 5 of 5, 0.44 dollars | 5 of 5, 0.76 dollars | 5 of 5, 1.05 dollars | 5 of 5, 2.16 dollars |

The cost figures are the average cost of the runs of a setup on a job. The 320 counted runs cost 266.94 dollars at list price, 140.98 for the first 240 and 125.96 for round 2.

### Method and limitations

- Each run started in a fresh folder with the code as it was just before my original change, without the docs, art and Markdown files. One headless run of Claude Code (`claude -p`) got the brief and could read, edit and write files, search, run the test runner and the type checker, and look at the git status and diff, with no web access. My own settings, hooks and global rules file were switched off and the project's hooks removed, so these runs show the models without my setup.
- Runs on code from the other project started with a rules file of unrelated project text, so that the start matched the size of my real sessions (median 75k tokens at the first request). The two website jobs kept the rules file of the website repository.
- A run counts as solved when all hidden tests of my original change pass (between 2 and 117 tests per job). The agent never saw them and wrote its own tests. Every hidden test was red on the code before my change and green on the code after it.
- Python commands were not on the list of commands the agent could run, which was written for the other project, so the two website jobs could not run their Python tests. This made all five Haiku runs of job 17 and one Sonnet run of job 18 fail, and I counted them as failures.
- The cost is the figure Claude Code reports at API list prices, not what my subscription charges. The time includes waiting for the API and for other runs, because three runs were active at once. No counted run ended without a normal finish.
- I fixed the model versions per run (Claude Haiku 5.5, Sonnet 5.5, Opus 5.5) and read the version Claude Code reported. Only the high-effort setup set an effort level, and every other run used the default of its model.
- I wrote the briefs from my original changes. The module briefs (jobs 6 to 9) nearly sketch the code, so they test how well a model follows a long description more than how it solves an open problem. My own sessions had already solved every job, with Claude as co-author in the commit lines, which could favor Claude models.
- Opus solved all 30 trial runs on 15 candidate bugs, so no job showed the mixed result I had planned to select by. I took the eight candidates with the highest Opus cost instead, so the bug jobs are selected for effort, not for failure.
- Runs that failed for a reason outside the model (a session limit, a full disk, a missing shell, broken test dependencies) were run again, and the discarded runs are in no number. One run of Sonnet with high effort on the trigger bug lost its test result to the full disk. Its saved change passed all 71 hidden tests on a fresh copy of the code, so I count it as solved. Without this correction Sonnet with high effort would stand at 59 of 60. In round 2 the agents ran their commands in PowerShell, not Bash.
- The intervals come from drawing whole jobs again with replacement (1,000 draws, seed 7), because the runs of one job resemble each other. With 18 jobs they are wide, and a solved-run interval that starts at zero means the difference may be nothing. Round 2 has four jobs and no intervals.
- When a model solves every run, its share of solved runs cannot rise, so neither round can show what the extra price of Opus buys on harder jobs. The numbers support that Sonnet solves jobs like these almost as often for less than half the price, not that Opus is never needed.
- The break-even is a calculation, not a measured failure rate. For Sonnet first it is (1.14 - 0.45) / 1.64 = 42 %, with 0.45 dollars for the average Sonnet run, 1.14 for the average Opus run and 1.64 for the average of the four measured Opus reruns. For Haiku first it is (0.45 - 0.16) / 0.44 = 66 %, with 0.16 dollars for the average Haiku run and 0.44 for the average Sonnet run on the two jobs Haiku failed. No rerun on Sonnet was run, and Sonnet itself failed the physics job that Haiku missed, so the Haiku figure is optimistic. Round 2 uses the average Opus run of that round (3.21 dollars) as the price of a rerun, which I did not measure there. The calculation counts dollars only, not waiting time, assumes that every rerun solves the job, and rests on a failure share of 4 runs in 60.
- Round 3 ran one Sonnet run per candidate job and one or two Opus runs, so each job result is a single observation. Its candidates were picked for Opus difficulty, so they are not a fair sample of my work, and the search shows that I found no such job, not that none exists. One Opus run of the render-order job first counted as failed because the test runner crashed twice before producing a result. The hidden test, run again by hand on the unchanged result, passed. Every candidate job failed on the code before the first fix and on the wrong first fix, and passed on the real fix.
- The 22 jobs come from two codebases: a separate project (20 jobs) and this website (2 jobs), written in TypeScript and Python.

### Changes to this page

On 2026-12-11: shortened the page and took out side results that carry no rule, such as the blind readability rating, the three-step ladder, the usage figures of my own sessions and the trial runs before rounds 2 and 3. The shortening changed no rule.

Also on 2026-12-11: added the run time of each setup to the short finding, the text and a new chart, and limited the main box and rules 1 and 2 to coding jobs with a test, naming Sonnet and Opus instead of the smaller and the larger model.

Sources

- [Anthropic, pricing](https://platform.claude.com/docs/en/about-claude/pricing): the price per million tokens of Opus 5.5 and Sonnet 5.5, twice as much for Opus
- [Claude Code, model configuration](https://code.claude.com/docs/en/model-config): model aliases and defaults, no numbers on which model is better for what
- [Claude Code, costs](https://code.claude.com/docs/en/costs): costs grow with the context, and Opus as the default is named as a usual reason for high spending
- [Anthropic, effort](https://platform.claude.com/docs/en/build-with-claude/effort): effort as a second setting next to the model, read only as an overview
- [Using Claude Code with your Pro or Max plan](https://support.claude.com/en/articles/11145838): weekly and 5-hour limits, no factor between models
