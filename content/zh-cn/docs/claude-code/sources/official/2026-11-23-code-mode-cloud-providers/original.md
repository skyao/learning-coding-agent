来源：https://claude.com/changelog/code-mode-on-cloud-providers
取文：2026-12-15，直接下载网页，extract.py 抽取；删去页面导航、产品与部门标签、页面尾部“Earlier updates”列表

![Terminal launching Claude Code with Code Mode on Bedrock, above a short Code Mode script](images/img-01-03b72d.png)

If you use Claude Code through Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, or Claude Platform on AWS, you can now turn on [Code Mode](https://code.claude.com/docs/en/code-mode) in terminal sessions. Claude combines related tool calls into one piece of JavaScript, which suits jobs that need many of them, like an edit repeated across files.

To start, update to [version 2.1.331](https://code.claude.com/docs/en/changelog#2-1-331) or later, check the [requirements](https://code.claude.com/docs/en/code-mode#requirements), and launch Claude Code with Code Mode on:

```
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

Code Mode is experimental and stays off until you turn it on.
