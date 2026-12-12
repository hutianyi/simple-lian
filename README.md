# Simple Lian (简单练)

An on-device iPad app for reviewing missed questions. A parent prepares question sets outside the app, the learner works the questions on paper, and then records results in the app. A spaced schedule brings weak question types back for practice.

[Sample question bank](示例题库.json) · [Design notes in Chinese](简单练_iPad_App_开发方案.md) · [中文说明](#中文说明)

## Import, practice, and review

1. Open the [sample question bank](示例题库.json) to see the expected format. Prepare your own JSON or a `simplelian-json` fenced code block and preview it before importing.
2. Open the daily queue to practice one variation per new or due question type. Solve it on paper, check the answer, and mark the result yourself.
3. Complete corrections or mark a problematic question as unavailable. Three unsuccessful correction attempts send that item for explanation. The app tracks mastery over three review stages and can resume interrupted sessions.

Imports validate structure and Markdown and flag duplicates. The app also supports question-bank management and JSON backup and restore. This standalone version uses manual grading and local storage. It has no built-in AI API, OCR, Apple Pencil input, or cloud sync.

## Build and run from source

Use a Mac with Xcode and the **iPadOS 27 SDK**, plus a compatible iPad or simulator. Open [SimpleLian.xcodeproj](SimpleLian.xcodeproj/) and select the **SimpleLian** scheme. For a physical iPad, choose your development team in **Signing & Capabilities**, set a unique bundle identifier if needed, select the connected iPad, and run.

Run the existing core checks from the repository root:

```sh
swift test --package-path Core --scratch-path /private/tmp/simplelian-core-build
```

For an unsigned simulator build:

```sh
xcodebuild -project SimpleLian.xcodeproj \
  -scheme SimpleLian \
  -destination 'generic/platform=iOS Simulator' \
  -derivedDataPath /private/tmp/SimpleLianDerivedData \
  CODE_SIGNING_ALLOWED=NO build
```

The [design master](Design/AppIcon-master.png) and [Xcode icon asset](SimpleLian/Resources/Assets.xcassets/AppIcon.appiconset/AppIcon.png) show the practice card, checkmark, and three review stages. This repository does not include a standalone license file.

## Related project

[Simple Learn](https://github.com/hutianyi/simple-learn) integrates a version of 简单练 into its iPad learning suite. That edition also documents TXT file imports.

## 中文说明

家长可在 ChatGPT 等外部工具中准备题库，再把 JSON 或 `simplelian-json` 代码块导入 App。孩子在纸上做题，回到 App 手动核对。掌握度分为 1/3、2/3、3/3，复习间隔包含 7 天、14 天和订正后 3 天。应用只支持 iPadOS 27 或更新版本，数据保存在设备本机。题库格式见 [示例](示例题库.json)。
