# Kurozen Keyboard

A free, private Android keyboard with a glassmorphism look, swipe typing, Sinhala keys and live backgrounds.

**No internet permission. Nothing you type ever leaves your phone.**

![Version](https://img.shields.io/badge/version-2.4.0-22d3ee) ![Android](https://img.shields.io/badge/Android-8.0%2B-3ddc84) ![Kotlin](https://img.shields.io/badge/Kotlin-native-7f52ff)

---

## Download

Get the latest APK from the [**Releases**](../../releases) page.

## Install

1. Download the APK and allow installs from your browser or file manager if Android asks.
2. Open **Kurozen Keyboard**.
3. Tap **Enable Keyboard**, switch Kurozen on, and accept Android's standard keyboard warning.
4. Tap **Select Keyboard** and choose Kurozen.

The status indicators in the app turn on when everything is set up.

Requires **Android 8.0 (API 26)** or newer.

## Features

**Typing**
- Swipe typing with word suggestions and next-word prediction
- Conservative autocorrect with undo on backspace
- Learns your words on-device (off in password fields, can be cleared)
- Text shortcuts, e.g. `omw` becomes `On my way!` (supports `{date}`, `{time}`, `{day}`, `{datetime}`)
- Slide on the space bar to move the cursor, slide on backspace to delete whole words
- Layouts: QWERTY, QWERTZ, AZERTY, Dvorak, Colemak and **Sinhala (සිංහල)**

**Panels**
- Emoji panel with categories, recents and search
- Clipboard history with pinned items and an edit toolbar (Select all, Cut, Copy, Paste)

**Look and feel**
- Themes: Dark Glass, Midnight Blue, Cyber Cyan, AMOLED Black, Crimson, Forest, Sunset, Rose Gold, Arctic Light
- Custom accent colour, key glow, roundness, spacing and key styles (Glass, Flat, Outline)
- Photo wallpaper from your own picture, with Darken and Blur sliders
- Looping video background and optional background music

**Comfort**
- Adjustable height with presets, separate landscape height and quick resize from the suggestion strip
- One-handed mode (left or right)
- Haptics and key sounds with strength and volume sliders

**Privacy**
- No `INTERNET` permission, nothing logged or transmitted
- Password and secure fields: no suggestions, learning, clipboard capture or swipe
- Incognito mode and on-device settings backup and restore

## Updates

Kurozen never checks the internet by itself. To update, open **About > Check for updates** in the app, or watch this repository's [Releases](../../releases) and compare the latest version with the one shown in the app.

## Follow Kurozen

- GitHub: [kurozen-dev](https://github.com/kurozen-dev)
- TikTok: [@kurozen_dev](https://www.tiktok.com/@kurozen_dev)
- WhatsApp channel: _link coming soon_

## Build from source

Package `com.kurozen.keyboard`, minSdk 26, compile and target SDK 35, Kotlin with native Views, no external dependencies.

**Android Studio:** File > Open this folder, let Gradle sync, then Build > Build APK(s).

**On your phone (free):** open the folder in CodeAssist or AndroidIDE and run **Assemble Debug**. The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Bug reports and ideas

Open an [issue](../../issues) and include your phone model and Android version.

## License

Copyright (c) 2026 **kurozen.dev**. All rights reserved. You can use the app for free, but you may not edit, repackage or redistribute it without written permission. See [LICENSE](LICENSE) for the full terms.
