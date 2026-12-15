来源：https://kortress.com/en/archive/claude-ship-code-hosts-human-review-gaps
取文：2026-12-15，直接下载网页，extract.py 抽取；删去栏目日期行、目录、页尾同站推荐，一级标题降为普通文本，图表已下载到 images/

Claude Ship launches: where it works by code host, and the settings that let PRs merge without a human

Anthropic released Claude Ship on November 23, 2026. It bundles three agents: Code Review, which reviews pull requests; PR Steward, which works on review feedback and failing checks; and Claude Approvals, which decides whether a PR is approved under a policy the team writes. Code Review is already generally available, and the other two are in beta. It is offered to organizations on Claude Team and Enterprise plans, for GitHub repositories.

Reading the documentation end to end makes two things clearer than the announcement does. First, the only place all three agents run is effectively github.com; repositories on GitLab, Bitbucket, or Azure DevOps get only part of the `/ship` command that runs on a developer's own machine. Second, depending on how its policy and the GitHub settings combine, Claude Approvals can open a path for a PR to merge when nobody but its author has looked at it, and the docs list those cases themselves.

This post covers what each agent does, the code host coverage we compiled from the docs, the settings that can remove human review, the published impact figures and billing model, the Hacker News reaction, and what development teams in Korea should check before turning it on.

## What each agent handles

After opening a PR, a developer usually waits for review, goes back to old code to address comments, waits for another review, and then looks for someone to approve. Anthropic's announcement positions Claude Ship as taking over that second half. The work is split across three agents.

| Agent | What it does | Status |
| --- | --- | --- |
| Code Review | Several agents read the change and surrounding code, verify candidate findings, and post inline comments ranked by severity. It neither approves nor blocks | Generally available |
| PR Steward | Pushes commits for failing checks, merge conflicts, and feedback from people and review bots. Designed not to approve or merge | Public beta |
| Claude Approvals | Reads the `.claude/approvals.yml` policy and adds a check that reports who still has to approve. Where the policy allows, Claude posts an approving review | Public beta |

Code Review offers three review levels, Quick, Standard, and Deep, which can differ per repository. The docs say it works from the diff and surrounding code without building or running anything. Bugs that only show up when tests run are still CI's job.

PR Steward is fenced in on Anthropic's side. Its security page says that, in an Anthropic-hosted environment, Anthropic's service refuses requests from a PR Steward session acting as its GitHub App to approve a PR, change branch protection, delete a branch, or push tags. Merging, enabling auto-merge, and force-pushing are left to GitHub's branch rules. For those, two checks run (permission rules and a model's judgment), and the docs themselves note that a command written another way can pass both. The docs therefore recommend requiring reviews through branch rules and keeping the Claude GitHub App off any bypass list.

Individual developers can get a similar flow with the `/ship` command in Claude Code. In a github.com repository that isn't a fork, it commits and pushes the change, opens the PR, reviews it with `/code-review`, and then keeps working on failing checks and review comments, which the docs call a "watch." The developer merges. There are exceptions: in a public repository it does not commit your uncommitted changes, and in a private repository with a file whose name suggests a secret, such as `.env`, it commits and pushes nothing. It needs Claude Code v2.1.330 or later and, for a GitHub repository, GitHub CLI 2.63 or later. No watch starts on native Windows.

## Coverage depends on where the repository lives

The announcement only says "repositories on GitHub," but each component's docs set a different scope. We pulled the code host conditions from the four components' pages and lined them up on one grid.

![Figure 1. Code host conditions taken from the Claude Code docs pages for Code Review, PR Steward, Claude Approvals, and /ship, compiled by Kortress. "Not in docs" means the page does not mention that host; it is not confirmation that it fails there. "Not supported" means the docs list only GitHub hosts. Only the Claude Approvals docs name GHE Cloud (without data residency) explicitly, and the /ship docs say only "GitHub Enterprise," without separating Server from ghe.com.](images/img-01-6036ed.svg)

Repositories on github.com get all four. The Claude Approvals docs say it works on github.com, including GitHub Enterprise Cloud. Self-hosted GitHub Enterprise Server appears in the docs only for Code Review and PR Steward (when connected on port 443); the Claude Approvals docs do not mention it. GHE Cloud with data residency (ghe.com) is named only in the Code Review docs.

GitLab, Bitbucket, and Azure DevOps fall outside the documented scope of all three agents. What remains is `/ship` and `/steward` on a developer's machine. There, the developer has to push the branch and open the merge request first; `/ship` then reviews the change and watches the branch for up to seven days. That watch needs Claude Code v2.1.331 or later and git 2.38 or later. Per the docs, Claude can use the git sign-in to resolve conflicts, merge in other people's pushes, and push its own commits, but has no command to reply to comments, re-run a check, or read CI logs on those hosts.

Data settings add conditions too. None of the three agents is available to organizations with Zero Data Retention, the HIPAA configuration, or customer-managed encryption keys (CMEK). Claude Approvals cannot be started with FERPA or Access Transparency settings. The docs do not state any regional restriction.

## Settings that let a PR merge without human review

The announcement says Claude Approvals "works like a smarter CODEOWNERS file." The policy sets how many approvals (seats) each path needs, and whether Claude approves (`claude: approves`), only comments (`comments`), or blocks (`blocks`). The catch is that the check can drift apart from the GitHub settings around it. The cases listed in the docs' "Merges without human review" section are below.

| Setting | What happens | What the docs recommend |
| --- | --- | --- |
| Claude Approvals check not required | The check does not block merges, and normally not in observe mode either | Make it a required check in GitHub |
| `seats: 1` | The author can fill the seat, so nobody else has to look | Exclude authors with `from: [humans, "!pr/authors"]` |
| `seats: 0` | A bot-written PR can merge with no person looking | A rule requiring one person who isn't an author |
| A rule with `claude: approves` alone | That value starts no review, so Claude can approve a change nothing has read | Approve only when Code Review passes |
| GitHub requires one approval | Claude's approving review counts as that one | Require no more than one in GitHub and ask for more through seats |
| Auto-merge or merge queue | With a policy that needs no person, a change can merge without anyone acting | A rule asking for one non-author, plus the required check |

The docs also note that a machine user (a user account driven by a script or agent) can count as a person, that files no rule covers produce a neutral result that GitHub treats as passing, and that conditions reading a classifier's answer can be steered by the PR's own text. A direct push to the default branch gets no check at all, so the docs say to require pull requests there.

The announcement says Claude "can approve routine changes on its own if the policy allows it." Read next to that list, the sentence describes a capability; the safeguards live in the team's policy and GitHub configuration. Anthropic itself recommends starting in observe mode and enforcing only once the check's decisions match what reviewers decide.

## Published impact figures

There is no public benchmark for Claude Ship. The announcement carries a single figure measured by Anthropic itself: on the Claude Code team, where Claude's review is one layer of a broader process, merged PRs more than doubled from June to September while the share of reverted PRs fell by more than 40%.

This is a vendor measuring its own team. The baseline PR counts and other changes over the same period (model upgrades, headcount) were not published, and the announcement does not separate Code Review's contribution. Two engineering executives from customers are quoted, without numbers.

The one outside measurement we found comes from a competitor. Qodo, which sells an AI code review tool, published a benchmark in March 2026 that injected 580 issues into 100 PRs across eight open-source repositories. There, Code Review scored 79% precision, 52% recall, and 62.7% F1, against 79% precision, 71% recall, and 74.7% F1 for Qodo's extended configuration. In other words, what it flagged was usually right, but it found roughly half of the planted issues. The measurer is a direct competitor, and the numbers predate Claude Ship. Other companies' comparison tables show up in search, but we could not confirm their test conditions from the original pages, so we left them out.

## How billing works

All three agents bill by tokens against the organization's usage credits, separately from the usage included in the plan. The Code Review docs say there is no flat per-review price. Cost scales with the review level, the size of the change, the complexity of the surrounding code, and how many candidate issues need verification, and review frequency follows each repository's setting. A repository added from the admin page starts at "After every push," which multiplies cost by the number of pushes.

Claude Approvals has no base charge, but the Code Reviews and classifier runs a policy triggers are billed, and the docs state plainly that observe mode is billed. PR Steward has no spend limit of its own until an admin sets one. Running `/ship` counts as regular Claude Code usage. Anthropic is offering eligible paid Enterprise organizations $10,000 to $50,000 in Claude Ship credits, depending on active Claude Code seats, to be claimed by January 15, 2027 and used within 30 days of claiming. Per the terms, Team plans, organizations billed through a reseller, and organizations that claimed the earlier free Code Review offer are excluded, and `/ship` usage is not covered.

## Hacker News reaction

The Hacker News post of the announcement had 88 points and 33 comments when checked on November 25 ([thread](https://news.ycombinator.com/item?id=50618513)). The reaction mixed wariness about automatic approval with "we already built this ourselves."

On the positive side, user bob1029 said much of their team's code is written with OpenAI models and that "using a different provider's models to do the code review part seems like a pretty good separation of responsibilities" ([comment](https://news.ycombinator.com/item?id=50621722)). User variety8675 said their teams had already settled into this workflow with custom tooling and were not surprised to see it bundled ([comment](https://news.ycombinator.com/item?id=50621298)).

On the critical side, user grobelr asked whether "the author and the approver being the same vendor's model counts as a second pair of eyes" ([comment](https://news.ycombinator.com/item?id=50636340)). User viklove argued that a bot that reads review comments and pushes fixes is not hard for an engineering team to build, and that teams will build model-agnostic pipelines to avoid vendor lock-in ([comment](https://news.ycombinator.com/item?id=50623482)). Others pointed at adoption barriers: user unstatusthequo regretted that it is not available to Zero Data Retention organizations ([comment](https://news.ycombinator.com/item?id=50626520)), and user sambucini reported that the new `/ship` command overrides their team's own skill of the same name, with apparently no way to disable just that command ([comment](https://news.ycombinator.com/item?id=50625808)).

We found no substantive discussion on Reddit.

## What teams in Korea should check

The first question is where the code lives. Teams on github.com can try all three agents, but teams on a self-hosted GitLab or Bitbucket get nothing beyond individual developers' `/ship`, and even that loses comment replies and CI log access on those hosts. For those teams this launch looks less like something to adopt now and more like a reference point against the existing approach of running Claude Code in GitLab CI themselves.

The second is data settings. Organizations in sectors such as finance or healthcare that require Zero Data Retention or customer-managed keys cannot turn on Claude Ship today. For them, calling Claude through the API from their own CI runners appears to remain the realistic route to automated review.

For github.com teams, the order of rollout seems to matter. Run Code Review on a few repositories with reviews set to "Once after PR creation" to learn the average cost per review, turn on PR Steward with the manual start (`@claude steward`) the docs suggest, and run Claude Approvals in observe mode to collect its decisions. Before enforcing, it is safer to walk through the table above against each repository's settings. In repositories that use `seats: 1` or a merge queue, the docs recommend adding a rule that requires one person other than the author first.

Teams with shared skills should also check for name collisions. PR Steward and `/steward` read `.claude/skills/steward/SKILL.md` in the repository as instructions; how that skill file format took shape is covered in our [post on Agent Skills moving to AAIF](https://kortress.com/archive/agent-skills-aaif-donation-skill-md-check). If a team already has a skill named `ship` or `steward`, testing the override reported on Hacker News is worth doing first.

## Limitations

| Item | Detail |
| --- | --- |
| Not run ourselves | We did not enable Claude Ship on a real repository. Coverage and risky settings come only from the official docs as checked on November 25, 2026 |
| Meaning of "Not in docs" | In Figure 1, "Not in docs" means the page does not mention that host. It is not confirmation that it fails there |
| Performance figures | The figures shown are Anthropic's own and a benchmark by competitor Qodo. Other comparison tables were left out because we could not check their original pages |
| Cost | No per-review price is published, so we did not calculate costs. The docs themselves tell each organization to measure an average with a pilot |
| Beta | PR Steward and Claude Approvals are in beta, so behavior and docs may change |
| Community reaction | The quoted comments are individual users' opinions from the first two days after launch |

## Sources

- [Introducing Claude Ship (Anthropic, 2026-11-23)](https://claude.com/resources/articles/introducing-claude-ship)
- [Claude Ship docs](https://code.claude.com/docs/en/claude-ship) · [Code Review](https://code.claude.com/docs/en/code-review) · [Code Review costs](https://code.claude.com/docs/en/code-review-costs) · [PR Steward](https://code.claude.com/docs/en/pr-steward) · [What PR Steward can access](https://code.claude.com/docs/en/pr-steward-security)
- [Claude Approvals](https://code.claude.com/docs/en/approvals) · [Claude Approvals and your GitHub rules](https://code.claude.com/docs/en/approvals-github-rules) · [Set up Claude Approvals](https://code.claude.com/docs/en/approvals-setup) · [Policy file reference](https://code.claude.com/docs/en/approvals-policy)
- [/ship and /steward](https://code.claude.com/docs/en/ship-command)
- [Claude Ship promotional credit terms (Claude Help Center)](https://support.claude.com/en/articles/17603594-free-code-review-promotional-credits-for-claude-enterprise)
- [We benchmarked Claude's code review tool (Qodo, 2026-03-12)](https://dev.to/nnennandukwe/we-benchmarked-claudes-code-review-tool-heres-what-the-data-shows-35b9)
