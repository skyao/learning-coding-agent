---
title: "Codex 文档：功能总览"
linkTitle: "功能总览"
date: 2026-12-04
originalTitle: "Features"
sourceUrl: "https://learn.chatgpt.com/docs/features"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 功能更新]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面是文档站 Features 的目录页，说明 ChatGPT 把项目和长时间对话与网页浏览、文件、图片、插件结合起来，并给出命令、设置和故障排查参考。目录分为 Workflows、Capabilities、Sites、ChatGPT dots、ChatGPT Space、Reference 六个部分。Workflows 含 Projects and chats、Codex on mobile、Build plugins、Scheduled tasks、Long-running work、Notifications、Pets、Codex Micro 等；Capabilities 含 Browser、Computer use、ChatGPT Voice、Plugins、Web search、Image generation、Appshots 等；Reference 含 Commands、Slash commands、Settings、Troubleshooting。页面本身只有各子页标题、描述和链接，没有正文。

**保留理由**：记录 2026-12 时点文档站的功能版图（含 Sites、dots、Space 等新板块），可与其他篇对照产品范围的变化。

---

Features

<CodexDocsOverviewLanding
  title="功能"
  description="探索在 ChatGPT 中工作的工作流、能力、命令和设置。"
  intro="ChatGPT 把项目和长时间对话与网页浏览、文件、图片和插件结合起来。命令、设置和故障排查参考完善了这些工作流，从选择合适的工作流，到为每个对话提供所需的上下文和工具。"
  primaryCta={{
    label: "探索项目和对话",
    href: "/codex/projects",
  }}
  hero={{
    illustration: "features-menu",
    backgroundImage: "/images/codex/codex-wallpaper-1.webp",
    alt: "用于对话、插件和内容工具的 Codex 导航与 Add 菜单",
  }}
  sections={[
    {
      title: "工作流",
      description: "组织、分派和审阅工作的方式。",
      pages: [
        {
          title: "项目和对话",
          description: "把相关的对话、上下文和工作放在一起。",
          href: "/codex/projects",
          icon: "folder",
        },
        {
          title: "移动端 Codex",
          description:
            "从手机启动任务、批准操作并审阅工作。",
          href: "/codex/mobile",
          icon: "connect",
        },
        {
          title: "构建插件",
          description:
            "在与 ChatGPT 的对话中创建和完善可复用工作流。",
          href: "/codex/build-plugins",
          icon: "plugin",
        },
        {
          title: "可视化",
          description:
            "把想法和信息变成可交互的视觉化解释。",
          href: "/codex/visualizations",
          icon: "sparkles",
        },
        {
          title: "定时任务",
          description: "安排重复性的工作并审阅已完成的结果。",
          href: "/codex/automations",
          icon: "calendar",
        },
        {
          title: "长时运行的工作",
          description: "让你离开时 ChatGPT 继续工作。",
          href: "/codex/long-running-work",
          icon: "threads",
        },
        {
          title: "通知",
          description:
            "选择 ChatGPT 在工作中需要关注时如何通知你。",
          href: "/codex/notifications",
          icon: "chat",
        },
        {
          title: "宠物",
          description: "选择一位伙伴，开始对话，并关注动态。",
          href: "/codex/pets",
          icon: "customize",
        },
        {
          title: "Codex Micro",
          description:
            "通过 Work Louder 键盘监控和控制 ChatGPT 对话。",
          href: "/codex/features/codex-micro",
          icon: "key",
        },
      ],
    },
    {
      title: "能力",
      description:
        "ChatGPT 可以用来理解、创造和采取行动的工具。",
      pages: [
        {
          title: "浏览器",
          description:
            "让 ChatGPT 浏览网站并采取行动，同时由你保持控制。",
          href: "/codex/browser",
          icon: "webSearch",
        },
        {
          title: "计算机使用",
          description:
            "让 ChatGPT 通过可视化界面与应用交互。",
          href: "/codex/computer-use",
          icon: "computerUse",
        },
        {
          title: "ChatGPT Voice",
          description:
            "在 ChatGPT 桌面应用的 Chat、Work 和 Codex 中试用语音。",
          href: "/codex/features/voice",
          icon: "chat",
        },
        {
          title: "Composer Predictions",
          description: "在 Codex 中获得下一条消息的建议。",
          href: "/codex/features/composer-predictions",
          icon: "chat",
        },
        {
          title: "插件",
          description:
            "安装可复用工作流、已连接的工具和共享上下文。",
          href: "/codex/plugins",
          icon: "plugin",
        },
        {
          title: "用 ChatGPT 登录",
          description:
            "在其他应用中使用你的 ChatGPT 账号，并选择它们如何使用你的方案。",
          href: "/codex/sign-in-with-chatgpt",
          icon: "connect",
        },
        {
          title: "Web 搜索",
          description:
            "查找当前信息并把来源带入任务。",
          href: "/codex/web-search",
          icon: "webSearch",
        },
        {
          title: "图像生成",
          description: "在工作中创建和编辑图像。",
          href: "/codex/image-generation",
          icon: "customize",
        },
        {
          title: "图像输入",
          description: "把截图和图片用作 ChatGPT 的上下文。",
          href: "/codex/image-inputs",
          icon: "computerUse",
        },
        {
          title: "Appshots",
          description: "捕获应用状态，用于可视化检查和调试。",
          href: "/codex/appshots",
          icon: "workspace",
        },
        {
          title: "浏览器扩展",
          description:
            "在 ChatGPT 中使用 Chrome、Edge、Brave、Opera 或 Vivaldi。",
          href: "/codex/chrome-extension",
          icon: "connect",
        },
        {
          title: "处理文件",
          description:
            "创建、预览和完善文档及其他生成的文件。",
          href: "/codex/artifacts-viewer",
          icon: "stack",
        },
      ],
    },
    {
      title: "站点",
      description: "在 ChatGPT 中构建、连接、发布和管理网站。",
      pages: [
        {
          title: "概览",
          description:
            "探索你能构建什么，并了解可用性和限制。",
          href: "/codex/sites",
          icon: "workspace",
        },
        {
          title: "创建站点",
          description: "在 ChatGPT 中描述、构建和完善一个网站。",
          href: "/codex/sites/creating-a-site",
          icon: "workspace",
        },
        {
          title: "数据与连接",
          description:
            "保存记录、连接应用，并为你的站点添加登录。",
          href: "/codex/sites/data-and-connections",
          icon: "workspace",
        },
        {
          title: "发布与分享",
          description:
            "审阅你的站点、选择受众并邀请编辑者。",
          href: "/codex/sites/publishing-and-sharing",
          icon: "workspace",
        },
        {
          title: "管理站点",
          description:
            "查看分析、更改设置并管理站点版本。",
          href: "/codex/sites/managing-a-site",
          icon: "workspace",
        },
        {
          title: "用量与成本",
          description:
            "查看托管额度、费率以及预估的月度成本。",
          href: "/codex/sites/usage-and-cost",
          icon: "workspace",
        },
      ],
    },
    {
      title: "ChatGPT dots",
      description: "设置你的 dot 并管理它持续进行的工作。",
      pages: [
        {
          title: "概览",
          description: "了解你的 dot 及其连接。",
          href: "/codex/dots",
          icon: "robot",
        },
        {
          title: "开始使用",
          description: "创建你的 dot 并给它一项职责。",
          href: "/codex/dots/getting-started",
          icon: "chat",
        },
        {
          title: "消息传递",
          description: "在 ChatGPT 和已连接的渠道中联系你的 dot。",
          href: "/codex/dots/channels",
          icon: "connect",
        },
        {
          title: "任务与记忆",
          description: "了解定时工作、上下文和研究。",
          href: "/codex/dots/tasks-and-memory",
          icon: "calendar",
        },
        {
          title: "计算机与应用",
          description: "连接工具并检查计算机上的工作。",
          href: "/codex/dots/computers-and-apps",
          icon: "computerUse",
        },
        {
          title: "控制",
          description: "查看动态、管理规则并停止工作。",
          href: "/codex/dots/controls",
          icon: "settings",
        },
      ],
    },
    {
      title: "ChatGPT Space",
      description:
        "与 ChatGPT 和协作者在 Pages 中共同开展共享工作。",
      pages: [
        {
          title: "Space 概览",
          description:
            "查找文件和 Pages，并用 ChatGPT 开展你的工作。",
          href: "/codex/space",
          icon: "workspace",
        },
        {
          title: "开始使用",
          description: "起草你的第一个 Page。",
          href: "/codex/space/getting-started",
          icon: "folder",
        },
        {
          title: "Pages",
          description: "撰写、组织和修订你的工作。",
          href: "/codex/space/pages",
          icon: "stack",
        },
        {
          title: "与 agent 协作",
          description: "给 ChatGPT 上下文、边界和清晰的任务。",
          href: "/codex/space/agents",
          icon: "chat",
        },
        {
          title: "协作",
          description: "选择谁可以查看、评论或编辑你的工作。",
          href: "/codex/space/collaboration",
          icon: "connect",
        },
      ],
    },
    {
      title: "参考",
      description: "查找 ChatGPT 桌面应用的命令和设置。",
      pages: [
        {
          title: "命令",
          description: "使用应用命令、键盘快捷键和深层链接。",
          href: "/codex/reference/commands",
          icon: "terminal",
        },
        {
          title: "斜杠命令",
          description: "使用常见交互操作的快捷方式。",
          href: "/codex/reference/slash-commands",
          icon: "code",
        },
        {
          title: "设置",
          description: "配置 ChatGPT 桌面应用的偏好设置。",
          href: "/codex/reference/settings",
          icon: "settings",
        },
        {
          title: "故障排查",
          description: "解决 ChatGPT 桌面应用中的常见问题。",
          href: "/codex/reference/troubleshooting",
          icon: "tools",
        },
      ],
    },
  ]}
/>
