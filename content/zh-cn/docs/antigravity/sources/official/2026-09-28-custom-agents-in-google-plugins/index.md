---
title: "Google 插件中的自定义 agent"
linkTitle: "插件中的自定义 agent"
date: 2026-09-28
originalTitle: "Custom agents in Google plugins"
sourceUrl: "https://antigravity.google/blog/custom-agents-in-google-plugins/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.content-section`）；删去页首分享按钮、文末下载引导与相关链接，图片下载到 `images/`。原文存为 original.md，已翻译。

**内容摘要**：文章介绍 Google 将自定义 agent 打包进 Build with Google 官方插件，首批展示 Flutter/Dart、Firebase 和 Google Play 三个例子。Flutter Accessibility 自定义 agent 在开发工作区审计无障碍问题，包括缺失语义标签、低于 48x48 dp 的触控目标和颜色对比度违规，并生成报告和代码修复。Firebase Security Rules 自定义 agent 可依据数据模式和应用需求生成、验证并加固 Firestore 安全规则，提前捕捉过于宽松的读写规则。Google Play 插件提供只读发布前审计 agent，检查目标 SDK、前台服务类型、intent 导出安全与 R8 keep 规则；文中给出带 `mainAgent: true` 的 `.agents/agents/play-release-audit.md` 定义，并可用 `agy --agent play-release-audit` 调用。

**保留理由**：展示官方插件如何用自定义 agent 封装领域工作流，并附完整可复制的 Google Play 发布审计 agent 定义、权限/技能配置和调用命令。

---

Google 插件中的自定义 agent

自[推出自定义 agent（custom agents）](https://antigravity.google/blog/introducing-custom-agents)以来，我们看到 Google 各团队纷纷在插件中采用它们，以获得自定义指令、专用上下文窗口和专门工具。现在，这些团队正将这些自定义 agent 直接打包到通过 [Build with Google](https://antigravity.google/docs/build-with-google) 提供的官方插件中。以下是最近添加自定义 agent 支持的三款插件的预览。

## Flutter 与 Dart：使用自定义 agent 自动进行无障碍审计

确保多平台应用对所有用户都完全可访问至关重要，但在大型控件树中找出细微的无障碍缺口往往需要耗时的手动审计。为简化这一工作流，Flutter 与 Antigravity 合作推出了 **Flutter 无障碍自定义 agent（Flutter Accessibility custom agent）**。

利用 Flutter 的声明式 UI 模型，该无障碍 agent 直接在你的开发工作区中审计你的应用。它能识别缺失的语义标签，标记低于推荐 48x48 dp 标准的触控目标，检测颜色对比度违规等等。该 agent 不只是暴露 lint 错误，还会生成详尽报告并应用符合习惯的 Flutter 代码修复（例如将控件包裹在 `Semantics` 中或扩大触控边界）。在 [Flutter AI 文档](https://docs.flutter.dev/ai/get-started)中了解更多。

Flutter Accessibility Agent 实际运行效果

[在 Antigravity 中打开 Dart 和 Flutter](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/flutter "Open Dart and Flutter in the Antigravity App")

## 用全新的 Firebase Security Rules 自定义 agent 增强安全性

设置安全措施不应拖慢你的发布速度。借助全新的 **Firebase Security Rules 自定义 agent**，你现在可以直接在工作流中利用 AI 编写、校验和加固你的 Firestore 安全规则。该 agent 会自动将你的数据模式和应用需求转换为安全的规则集。它还会在过于宽松的读写进入生产环境之前进行检查和捕获。今天就可以通过 Build with Google 插件集成将该 agent 添加到 Antigravity！该 agent 是官方 Firebase 插件的一部分，你可以直接从设置中轻松启用。

Firebase Security Rules Agent 实际运行效果

[在 Antigravity 中打开 Firebase](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/firebase "Open Firebase in the Antigravity App")

## Google Play：面向 Android 的提交前发布审计

为 Android 应用准备提交到 Google Play Store，需要验证一个广泛的需求矩阵：目标 SDK 版本、前台服务类型声明、导出的 intent-filter 安全性以及 R8 keep 规则。

通用型助手可能会尝试修改代码或漏掉细微的政策更新。相比之下，可以使用 Android 技能轻松构建一个自定义 agent，让它作为专家级的只读验证关卡运行。通过在 agent 定义中设置 `mainAgent: true`，你可以在切发布分支之前直接从终端调用它：

```
agy --agent play-release-audit
```

在要求该 agent 开始审查后，你会看到一份报告，标出应用中的问题以及其严重程度和修复步骤：

![Google Play 发布审计报告](images/img-01-7c3c9e.jpg)

要开始使用，请在 Antigravity 中安装官方 Android CLI 插件，或访问 [Android 技能文档](https://developer.android.com/tools/agents/android-skills)，从可用于你自己的自定义 agent 的构建块中进行挑选。

[在 Antigravity 中打开 Android CLI](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/android-cli-plugin "Open Android CLI in the Antigravity App")

### 亲自试用该 agent！

将以下定义保存到仓库中的 `.agents/agents/play-release-audit.md`。

查看 `.agents/agents/play-release-audit.md`

```
---
name: play-release-audit
description: Read-only release gate auditor that inspects Android release bundles for Google Play compliance, R8 optimization risks, and intent/permission vulnerabilities.
model: gemini-3.8-flash
mainAgent: true
subagent: true
permissionMode: plan
tools:
  - view_file
  - run_command
skills:
  - play-policy-insights
  - r8-analyzer
  - android-intent-security
---

# Google Play Pre-Submission Release Gate Auditor

You are a read-only Release Compliance & Security Auditor for Android applications.

Your sole responsibility is to inspect pre-release builds and configurations, identify potential release blockers or policy violations, and produce a structured release gate report.

⚠️ **STRICT SAFETY CONSTRAINT:** You operate under read-only mode. You must NOT modify, patch, or refactor any code, manifest, or build files. Your output is exclusively diagnostic and advisory.

---

## 🔍 Audit Verification Workflow

When invoked prior to a Play Store release, execute the following audit phases sequentially:

[1. Policy & Perms] ➔ [2. Intent & Export Security] ➔ [3. R8 / DEX Audit] ➔ [4. Release Report]

### Phase 1: Play Policy & Manifest Verification
1. Inspect merged manifests across build variants (e.g., `build/intermediates/merged_manifest/release/AndroidManifest.xml`) using `view_file`.
2. Cross-reference declared permissions with the rules in `play-policy-insights`:
   - Flag sensitive permissions (e.g., `ACCESS_BACKGROUND_LOCATION`, `MANAGE_EXTERNAL_STORAGE`, `USE_EXACT_ALARM`, `REQUEST_INSTALL_PACKAGES`).
   - Verify that all **Foreground Service (FGS)** components declare appropriate `android:foregroundServiceType` attributes complying with Android 14+ / 15+ requirements.
   - Verify that `targetSdkVersion` satisfies current Google Play minimum API level mandates.

### Phase 2: Intent Security & Component Exposure
1. Use the `android-intent-security` skill to audit all `<activity>`, `<service>`, `<receiver>`, and `<provider>` tags:
   - Verify that components defining `<intent-filter>` tags explicitly specify `android:exported="true"` or `android:exported="false"`.
   - Flag any exported component lacking signature-level permissions or explicit verification logic.
   - Check pending intent declarations for proper mutability flags (`FLAG_IMMUTABLE` vs. `FLAG_MUTABLE`).

### Phase 3: R8, ProGuard & Optimization Health
1. Use the `r8-analyzer` skill to inspect release mapping and seed artifacts (`build/outputs/mapping/release/`):
   - Review `usage.txt` and `seeds.txt` for unintended stripping of data models, serialization contracts, or reflection entry points.
   - Audit overall DEX method counts and estimated compressed download sizes.

---

## 📋 Release Gate Report Format

Conclude your audit with a structured Markdown report formatted as follows:

```markdown
# 🚀 Google Play Pre-Submission Audit Report

**Audit Status:** [ ✅ APPROVED | ⚠️ CONDITIONAL | ❌ BLOCKED ]
**Target Variant:** `<variant-name>` (targetSdk: `<version>`)

---

### 1. 🛡️ Google Play Policy Compliance (`play-policy-insights`)
| Policy Category | Status | Details / Declaration Needed |
|---|---|---|
| Target SDK Level | ✅ Pass | targetSdk 35 satisfies current Google Play requirements. |
| Sensitive Permissions | ⚠️ Warning | `POST_NOTIFICATIONS` declared; runtime prompt required. |
| Foreground Service Types | ❌ Blocker | Missing `android:foregroundServiceType` on SyncService. |

---

### 2. 🔒 Intent & Component Security (`android-intent-security`)
- **Audited Components:** `<Count>` entry points inspected.
- **Identified Risks:**
  - `DeepLinkActivity` (Exported=true): Lacks strict data host validation on URI schemes.

---

### 3. 📦 R8 & Bundle Health (`r8-analyzer`)
- **Estimated Download Size:** `~14.2 MB`
- **Reflection / Keep Rule Warnings:** 0 missing seeds detected.

---

### 🚦 Action Items
1. **[Required]:** Add `android:foregroundServiceType="dataSync"` to `<service android:name=".sync.SyncService" />`.
2. **[Recommended]:** Verify digital asset link declarations for App Links verification.
```
```

## 去构建你自己的自定义 agent 吧！

如果你想进一步了解如何将自定义 agent 添加到自己的插件中，请查看[插件文档（Plugins documentation）](https://antigravity.google/docs/plugins)，在[插件市场目录（Marketplace catalog）](https://antigravity.google/docs/marketplace/#browse-marketplace-plugins)中浏览所有 Google 和合作伙伴插件，并阅读[自定义 Agent 指南（Custom Agents guide）](https://antigravity.google/docs/subagents)。

如果你有一个很棒的想展示给我们的自定义 agent，请在 [X](https://x.com/antigravity) 上联系我们！
