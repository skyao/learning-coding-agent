来源：https://antigravity.google/blog/antigravity-ide-extensions/
取文：2026-12-14，直接下载网页，extract.py 抽取（div.content-section）

Introducing IDE extensions

When we launched Google Antigravity, our goal was to prove what software development looks like when built from the ground up around autonomous agents. With [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2), we established our flagship standalone application optimized for end-to-end multi-agent coordination and have since expanded it to support multi-root workspaces and scoped permissions.

As AI models become more capable, we believe software development will increasingly take place inside agent-first surfaces like Antigravity 2.0 or the CLI. That being said, there are always moments when you need to drill down into the implementation details, inspect specific lines of code, or step through complex logic with an interactive debugger inside an IDE.

That is why we are introducing **Antigravity Extensions** for your favorite development environments: [**Visual Studio Code**](https://code.visualstudio.com/), [**Visual Studio**](https://visualstudio.microsoft.com/), [**Zed**](https://zed.dev/), [**JetBrains**](https://www.jetbrains.com/products/), and [**Xcode**](https://developer.apple.com/xcode/).

[动图：Antigravity IDE extensions in action](https://antigravity.google/assets/image/blog/ide-extensions-demo.gif)

## Supported IDEs

In an agentic development paradigm, your primary workflow shifts from manual typing to orchestrating agents that read code, run tests, and synthesize entire features inside Antigravity 2.0.

However, the editor remains an essential tool. Just as developers rely on debuggers for deep inspection rather than working directly with raw machine instructions, you still need your editor when you want to inspect specific code paths, review compiler diagnostics, or make localized adjustments.

Rather than trying to turn traditional editors into heavy multi-agent hubs, we built lightweight, high-performance integrations across all supported editors. Developers can easily install Antigravity to gain access to conversations, customizations, and multi-agent orchestration that shares context with the rest of the Antigravity ecosystem.

### Visual Studio Code

For Visual Studio Code, Antigravity is available as a lightweight extension in the Visual Studio Code Marketplace. Follow these steps to install it:

1. Open the Extensions view in Visual Studio Code (`Ctrl+Shift+X` / `Cmd+Shift+X`) or visit the [**Visual Studio Code Marketplace**](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity).
2. Search for **Google Antigravity** and click **Install**.
3. Click the Antigravity icon in the Activity Bar to sign in and begin setup.

![Antigravity in Visual Studio Code](images/img-02-4744a6.png)

### Visual Studio

For Visual Studio, Antigravity installs through the Visual Studio Marketplace or directly within the IDE’s extension manager. Follow these steps to install it:

1. Open **Extensions** > **Manage Extensions** inside Visual Studio or visit the [**Visual Studio Marketplace**](https://marketplace.visualstudio.com/items?itemName=Google.GoogleAntigravity).
2. Search for **Google Antigravity** and click **Download**.
3. Restart Visual Studio to complete installation and launch Antigravity from the main toolbar.

For detailed setup instructions, keyboard shortcuts, and configuration options across all IDEs, check out our [documentation](https://antigravity.google/docs/ide/extensions).

![Antigravity in Visual Studio](images/img-03-2674d9.png)

### JetBrains

Antigravity supports the full suite of [**IntelliJ-based IDEs**](https://www.jetbrains.com/products/) (including IntelliJ IDEA, PyCharm, WebStorm, GoLand, CLion, Rider, and more) starting with version 2026.2.1, with one-click installation directly inside the IDE (Enterprise support is currently in Preview).

![Antigravity in JetBrains](images/img-04-20bd30.png)

### Zed

Antigravity integrates directly into [**Zed**](https://zed.dev/) for high-performance, agentic editing within your native workflow, available through a one-click install directly inside the editor (Enterprise support is currently in Preview).

![Antigravity in Zed](images/img-05-d350bd.png)

### Apple

You can now access Antigravity directly inside [Xcode](https://developer.apple.com/xcode/) to build across Apple’s ecosystem (such as macOS, iOS, and iPadOS) without leaving Xcode. To get started, onboard through the Intelligence settings panel in Xcode 27 beta 6 or later.

![Antigravity in Xcode](images/img-06-643efc.png)

## Built for individual developers to enterprise

Antigravity IDE extensions support the full security, compliance, and governance tiers of the Antigravity platform.

### Individual developers

Sign in with your Google account with any Antigravity plan from the [pricing](https://antigravity.google/pricing) page (including the free tier).

### Enterprise teams

Sign in with Gemini Enterprise or your Google Cloud project credentials (support for JetBrains and Zed is currently in Preview). Sessions operate under the Google Cloud Terms of Service—your data is never used to train foundation models, and all interactions respect your organization’s IAM policies and VPC Service Controls.

![Antigravity in Gemini Enterprise - Client Login and Settings](images/img-07-d74e2e.jpg)

Antigravity in Gemini Enterprise - Client Login and Settings

![Antigravity in Gemini Enterprise - AI Developer Tools Settings](images/img-08-a15926.jpg)

Antigravity in Gemini Enterprise - AI Developer Tools Settings
