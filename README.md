<p align="center">
  <img src="assets/icon.png" width="128" alt="Flick icon">
</p>

<h1 align="center">Flick</h1>

<p align="center">
  <b>Your trackpad, supercharged.</b><br>
  Snap windows with a swipe, draw gestures to launch anything, keep a clipboard history,<br>
  cap your battery at 80%, and get a buzz when your AI coding agent is done. All from the menu bar.
</p>

<p align="center">
  <a href="https://github.com/lolpopach/flick-mac/releases/latest"><img src="https://img.shields.io/github/v/release/lolpopach/flick-mac?label=download&color=f05a28" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-black?logo=apple" alt="macOS 13+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%26%20Intel-universal-555" alt="Universal">
  <img src="https://img.shields.io/badge/size-~6%20MB-555" alt="~6 MB">
  <img src="https://img.shields.io/badge/tracking-none-2ea44f" alt="No tracking">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="https://flick-site.yangchanhee11.workers.dev">Website</a> ·
  <a href="#pricing">Pricing</a> ·
  <a href="https://github.com/lolpopach/flick-mac/issues">Report a bug</a>
</p>

<p align="center">
  <img src="assets/hero.gif" width="800" alt="Flick: swipe on a title bar to snap a window">
</p>

## Install

Paste this into **Terminal**. It's one line, with no security prompts:

```bash
curl -fsSL https://flick-site.yangchanhee11.workers.dev/install.sh | bash
```

The [script](https://flick-site.yangchanhee11.workers.dev/install.sh) does four things:
1. Downloads the app.
2. Verifies its SHA-256 checksum.
3. Copies it to `/Applications`.
4. Opens it.

Read it before you run it. We'd encourage that.

<details>
<summary><b>Prefer a ZIP?</b></summary>

1. Download `Flick-x.y.z.zip` from [Releases](https://github.com/lolpopach/flick-mac/releases/latest), unzip it, and move **Flick** to Applications.
2. Open Flick. When macOS says it can't verify the developer, click **Done**. Don't click *Move to Trash*.
3. Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.

You only do steps 2 and 3 once, because Flick isn't notarized yet. Updates install from inside the app, with no prompts.
</details>

## Features

| | |
|---|---|
| **🪟 Window snapping with your trackpad**<br>Swipe two fingers on any title bar to get halves, maximize, or send the window to another display. A live preview shows where it'll land. | **✍️ Custom gestures and a pie menu**<br>Draw a shape on the trackpad to launch an app, run a shortcut, or open a radial menu. |
| <img src="assets/custom-gestures.jpg" alt="Custom gestures"> | <img src="assets/menubar.jpg" alt="Menu bar"> |
| **📋 Clipboard history (⌘⇧V)**<br>Keeps 200 items: text, images, and files. You can pin and search them. Password-manager items are never recorded. New screenshots go straight to the clipboard. | **🔄 Convert files from Finder**<br>Convert between PNG, JPEG, HEIC, PDF, video, and audio with a right-click. Everything runs locally. |
| <img src="assets/system.jpg" alt="System status"> | <img src="assets/convert.jpg" alt="File conversion"> |
| **🔋 Battery charge limit**<br>Stop charging at 80% or any level you choose. Low Power Mode can turn on automatically, and Flick tracks battery health over time. | **🤖 AI coding agent alerts** (off by default)<br>Your trackpad buzzes when Claude Code or Codex finishes or needs approval. You can also get a phone notification. |
| <img src="assets/battery.jpg" alt="Battery"> | <img src="assets/agents.jpg" alt="Agent alerts"> |

There's more:
- **CPU and memory gauge** in the menu bar.
- **Keep awake**.
- **Tidy**, which suggests closing idle windows, tabs, and apps when memory gets tight. It always asks first.
- **Per-app exclusions**.
- **English and Korean**.

## Privacy

- **No account, analytics, ads, or tracking.**
- Flick only uses the network for:
  - checking for updates, signed with [Sparkle](https://sparkle-project.org)
  - checking your license key
  - features you turn on yourself, like phone alerts or feedback
- Clipboard history and settings stay on your Mac, with `0600` file permissions.

## Pricing

- **30-day free trial** with everything unlocked.
- After that, **$9.99 lifetime** or **$1.99/month**. One key works on 3 Macs.
- The menu bar gauge, keep-awake, and menu bar tidy **stay free forever**.

👉 [Buy a license](https://flick-site.yangchanhee11.workers.dev/#pricing)

## FAQ

**Why isn't it notarized?**
Flick is built by one indie developer. Apple's developer program costs $99 a year, and I'll pay for it once Flick earns it. Until then, the one-line installer avoids the prompt entirely.

**Is it open source?**
No. This repo only hosts downloads, release notes, and issues.

**Does it work with external mice or the Magic Trackpad?**
Window snapping and gestures need a trackpad, either built-in or a Magic Trackpad. The other features work with any input.

## Feedback

[Open an issue](https://github.com/lolpopach/flick-mac/issues), or use **Feedback & Report a Problem…** in the Flick menu.

If Flick saves you a few swipes a day, a ⭐ helps other Mac users find it.

---

<p align="center">© Flick · All rights reserved</p>
