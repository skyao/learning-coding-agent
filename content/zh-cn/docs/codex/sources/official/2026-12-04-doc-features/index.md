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
collectedAt: 2026-12-15
tags: [产品形态, 功能更新]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：Capabilities 新增 Skydive 条目，ChatGPT Voice 的描述改为「Talk to ChatGPT or Codex in the desktop app」；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面是文档站 Features 的目录页，说明 ChatGPT 把项目和长时间对话与网页浏览、文件、图片、插件结合起来，并给出命令、设置和故障排查参考。目录分为 Workflows、Capabilities、Sites、ChatGPT dots、ChatGPT Space、Reference 六个部分。Workflows 含 Projects and chats、Codex on mobile、Build plugins、Scheduled tasks、Long-running work、Notifications、Pets、Codex Micro 等；Capabilities 含 Browser、Computer use、ChatGPT Voice、Skydive、Plugins、Web search、Image generation、Appshots 等；Reference 含 Commands、Slash commands、Settings、Troubleshooting。页面本身只有各子页标题、描述和链接，没有正文。

**保留理由**：记录 2026-12 时点文档站的功能版图（含 Sites、dots、Space 等新板块），可与其他篇对照产品范围的变化。

---

功能

<CodexDocsOverviewLanding
  title="功能"
  description="探索在 ChatGPT 中工作的工作流、能力、命令和设置。"
  intro="ChatGPT 把项目和长时间运行的聊天与网页浏览、文件、图片和插件结合在一起。命令、设置和故障排查参考补全了这些工作流，从选择合适的工作流，到为每个聊天提供所需的上下文和工具。"
  primaryCta={{
    label: "探索项目与聊天",
    href: "/codex/projects",
  }}
  hero={{
    illustration: "features-menu",
    backgroundImage: "/images/codex/codex-wallpaper-1.webp",
    alt: "Codex 导航栏以及用于聊天、插件和内容工具的 Add 菜单",
  }}
  sections={[
    {
      title: "工作流",
      description: "组织、分派和审阅工作的方式。",
      pages: [
        {
          title: "项目与聊天",
          description: "把相关的聊天、上下文和工作放在一起。",
          href: "/codex/projects",
          icon: "folder",
        },
        {
          title: "移动端的 Codex",
          description:
            "在手机上启动任务、批准操作并审阅工作。",
          href: "/codex/mobile",
          icon: "connect",
        },
        {
          title: "构建插件",
          description:
            "与 ChatGPT 对话来创建并完善可复用的工作流。",
          href: "/codex/build-plugins",
          icon: "plugin",
        },
        {
          title: "可视化",
          description:
            "把想法和信息转化为交互式可视化解释。",
          href: "/codex/visualizations",
          icon: "sparkles",
        },
        {
          title: "定时任务",
          description: "安排重复性工作并审阅已完成的结果。",
          href: "/codex/automations",
          icon: "calendar",
        },
        {
          title: "长时间运行的工作",
          description: "在你离开时让 ChatGPT 继续工作。",
          href: "/codex/long-running-work",
          icon: "threads",
        },
        {
          title: "通知",
          description:
            "选择 ChatGPT 在工作需要关注时如何通知你。",
          href: "/codex/notifications",
          icon: "chat",
        },
        {
          title: "宠物（Pets）",
          description: "选择一位伙伴、开始聊天并跟进动态。",
          href: "/codex/pets",
          icon: "customize",
        },
        {
          title: "Codex Micro",
          description:
            "从 Work Louder 键盘监控和控制 ChatGPT 聊天。",
          href: "/codex/features/codex-micro",
          icon: "key",
        },
      ],
    },
    {
      title: "能力",
      description:
        "ChatGPT 可用于理解、创造和采取行动的工具。",
      pages: [
        {
          title: "浏览器",
          description:
            "让 ChatGPT 浏览网站并采取行动，同时由你保持控制。",
          href: "/codex/browser",
          icon: "webSearch",
        },
        {
          title: "计算机操作（Computer use）",
          description:
            "让 ChatGPT 通过可视化界面与应用交互。",
          href: "/codex/computer-use",
          icon: "computerUse",
        },
        {
          title: "Skydive",
          description:
            "通过语音控制你的 Mac，并在 ChatGPT 工作时操控它。",
          href: "/codex/features/skydive",
          icon: "computerUse",
        },
        {
          title: "ChatGPT Voice",
          description: "在桌面应用中与 ChatGPT 或 Codex 对话。",
          href: "/codex/features/voice",
          icon: "chat",
        },
        {
          title: "Composer 预测（Composer Predictions）",
          description: "在 Codex 中获得下一条消息的建议。",
          href: "/codex/features/composer-predictions",
          icon: "chat",
        },
        {
          title: "插件",
          description:
            "安装可复用的工作流、连接的工具和共享上下文。",
          href: "/codex/plugins",
          icon: "plugin",
        },
        {
          title: "使用 ChatGPT 登录",
          description:
            "在其他应用中使用你的 ChatGPT 账户，并选择它们如何使用你的套餐。",
          href: "/codex/sign-in-with-chatgpt",
          icon: "connect",
        },
        {
          title: "网页搜索",
          description:
            "查找最新信息并把来源带入任务。",
          href: "/codex/web-search",
          icon: "webSearch",
        },
        {
          title: "图片生成",
          description: "在工作过程中创建和编辑图片。",
          href: "/codex/image-generation",
          icon: "customize",
        },
        {
          title: "图片输入",
          description: "把截图和图片用作 ChatGPT 的上下文。",
          href: "/codex/image-inputs",
          icon: "computerUse",
        },
        {
          title: "Appshots",
          description: "捕获应用状态以进行可视化检查和调试。",
          href: "/codex/appshots",
          icon: "workspace",
        },
        {
          title: "浏览器扩展",
          description:
            "在 Chrome、Edge、Brave、Opera 或 Vivaldi 中使用 ChatGPT。",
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
      title: "Sites",
      description: "在 ChatGPT 中构建、连接、发布和管理网站。",
      pages: [
        {
          title: "概览",
          description:
            "探索你可以构建的内容，并查看可用性与限制。",
          href: "/codex/sites",
          icon: "workspace",
        },
        {
          title: "创建站点",
          description: "在 ChatGPT 中描述、构建和完善网站。",
          href: "/codex/sites/creating-a-site",
          icon: "workspace",
        },
        {
          title: "数据与连接",
          description:
            "保存记录、连接应用，并为你的站点添加登录功能。",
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
            "查看分析数据、更改设置并管理站点版本。",
          href: "/codex/sites/managing-a-site",
          icon: "workspace",
        },
        {
          title: "用量与成本",
          description:
            "查看托管额度、费率和每月预估成本。",
          href: "/codex/sites/usage-and-cost",
          icon: "workspace",
        },
      ],
    },
    {
      title: "ChatGPT dots",
      description: "设置你的 dot 并管理它的持续工作。",
      pages: [
        {
          title: "概览",
          description: "了解你的 dot 及其连接。",
          href: "/codex/dots",
          icon: "robot",
        },
        {
          title: "入门",
          description: "创建你的 dot 并赋予它一项职责。",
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
          description: "了解计划任务、上下文和研究。",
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
          description: "查看活动、管理规则并停止工作。",
          href: "/codex/dots/controls",
          icon: "settings",
        },
      ],
    },
    {
      title: "ChatGPT Space",
      description:
        "与 ChatGPT 和协作者在 Pages 中共同开发共享工作。",
      pages: [
        {
          title: "Space 概览",
          description:
            "查找文件和 Pages，并与 ChatGPT 一起推进你的工作。",
          href: "/codex/space",
          icon: "workspace",
        },
        {
          title: "入门",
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
          title: "与智能体协作",
          description: "为 ChatGPT 提供上下文、边界和明确的任务。",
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
          description: "使用应用命令、键盘快捷键和深度链接。",
          href: "/codex/reference/commands",
          icon: "terminal",
        },
        {
          title: "斜杠命令",
          description: "使用常用交互操作的快捷方式。",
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
