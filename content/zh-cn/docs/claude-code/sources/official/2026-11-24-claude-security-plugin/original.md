来源：https://claude.com/changelog/claude-security-plugin-triages-findings
取文：2026-12-15，直接下载网页，extract.py 抽取；删去页面导航、产品与部门标签、页面尾部“Earlier updates”列表

The [Claude Security plugin](https://claude.com/marketplace/plugins/claude-security) for Claude Code now triages a findings list you already have. It takes findings from your existing scanners as a SARIF file, checks each one, and returns the ones it judges valid, in fix order. Check what it rejects, and use only a list from a source you trust.

The plugin now analyzes a repository's attack surface, and it also reviews pull requests in GitHub Actions. Pull request review runs through the plugin's GitHub Action, which needs a GitHub-hosted Linux runner on GitHub.com and Claude API access or a third-party provider. It can't sign in with a Claude subscription.

Use pull request review only in a repository where you trust everyone who can push, because text or code in a pull request can steer the scan, have it run that code, and use the job's credential. In a public repository, its results can disclose a live vulnerability.

By default, the GitHub Action's job fails on pull requests from forks. With the sample workflow, Dependabot pull requests pass with no scan, and so do draft pull requests from a branch of your repository until they're marked ready for review. You review and apply any suggested patch or fix yourself.

The plugin runs on a paid plan, the Claude API, Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry. On Pro, turn on dynamic workflows in `/config` before you use it.

To install the plugin, run `/plugin install claude-security@claude-plugins-official` in Claude Code, as the [Claude Security plugin docs](https://code.claude.com/docs/en/claude-security) show. For pull request review, add the workflow file to your repository. Each run of triage or attack surface analysis counts toward your usage, and pull request review counts toward the account that owns the job's credential.
