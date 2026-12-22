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
  <img src="https://img.shields.io/badge/download-~8%20MB-555" alt="~8 MB download">
  <img src="https://img.shields.io/badge/languages-12-2ea44f" alt="12 languages">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="https://flick-site.yangchanhee11.workers.dev">Website</a> ·
  <a href="#pricing">Free</a> ·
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
| <img src="assets/gestures.jpg" alt="Window snapping"> | <img src="assets/custom-gestures.jpg" alt="Custom gestures"> |
| **📊 System status at a glance**<br>A tiny CPU and memory gauge in the menu bar. Click it to see storage, battery, temperatures, network, and the apps using the most CPU. | **🔄 Convert files from Finder**<br>Convert between PNG, JPEG, HEIC, PDF, video, and audio with a right-click. Everything runs locally. |
| <img src="assets/system.jpg" alt="System status"> | <img src="assets/convert.jpg" alt="File conversion"> |
| **🔋 Battery charge limit**<br>Stop charging at 80% or any level you choose. Low Power Mode can turn on automatically, and Flick tracks battery health over time. | **🤖 AI coding agent alerts** (off by default)<br>Your trackpad buzzes once when Claude Code or Codex finishes, twice when it needs approval. You can set a gesture that jumps to the session that is waiting. Cursor and Antigravity report "finished" only. |
| <img src="assets/battery.jpg" alt="Battery"> | <img src="assets/agents.jpg" alt="Agent alerts"> |

There's more:
- **Clipboard history (⌘⇧V)**: keeps 200 items (text, images, and files) that you can pin and search. Password-manager items are never recorded. New screenshots go straight to the clipboard.
- **Workspaces**: save a window layout and reopen it from the menu or with a gesture.
- **Widget panel**: 18 widgets you can drag around, including a timer, your next event, and Bluetooth battery.
- **Volume per app and per browser tab** (per app needs macOS 14.2 or later).
- **Korean HWP and HWPX to PDF** from Finder, offline after a one-time converter download.
- **Keep awake**.
- **Tidy**, which suggests closing idle windows, tabs, and apps when memory gets tight. It always asks first.
- **Per-app exclusions**.
- **12 languages**: English, Korean, Japanese, Chinese (Simplified and Traditional), German, French, Spanish, Italian, Portuguese (Brazil), Dutch, and Polish.

## Privacy

- **No account and no ads.**
- **One thing is counted:** how many Macs run Flick. The update check sends a random number made at install. No name, IP address, or device details are stored with it. Turn off automatic update checks in Settings and it isn't sent.
- Flick only uses the network for:
  - checking for updates (updates are signed and verified with [Sparkle](https://sparkle-project.org))
  - features you turn on yourself, like phone alerts or feedback
- Clipboard history and settings stay on your Mac, with `0600` file permissions.

## Pricing

- **Free right now**, every feature, no sign-up or card.
- Flick may become paid later. Macs that ran version 1.4.1 to 1.5.0 stay free for life, updates included.

## FAQ

**Who makes this?**
I do, LOLPOPACH, a solo developer. Questions and bug reports go to [Issues](https://github.com/lolpopach/flick-mac/issues).

**How do I remove it?**
Quit Flick and move it to the Trash. If you installed the optional battery charge helper, remove it first in Settings → Battery. If you connected AI agents, disconnect them first in Settings → Coding & Agents.

**Why isn't it notarized?**
Apple's developer program costs $99 a year, and I'll pay for it once Flick earns it. Until then, the one-line installer avoids the prompt entirely.

**Is it open source?**
No. This repo only hosts downloads, release notes, and issues.

## Feedback

[Open an issue](https://github.com/lolpopach/flick-mac/issues), use the [web form](https://flick-site.yangchanhee11.workers.dev/feedback/?lang=en), or use **Feedback & Report a Problem…** in the Flick menu.

If Flick saves you a few swipes a day, a ⭐ helps other Mac users find it.

---

<p align="center">© LOLPOPACH · All rights reserved</p>
