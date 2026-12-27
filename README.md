<p align="center">
  <img src="assets/MacPad-1024.png" width="128" height="128" alt="MacPad icon" />
</p>

<h1 align="center">MacPad</h1>

<p align="center">
  Turn the edges and corners of your MacBook trackpad into custom controls.<br/>
  <a href="https://www.trymacpad.pro/">Website</a> ·
  <a href="https://www.trymacpad.pro/guides">Guides</a> ·
  <a href="https://www.trymacpad.pro/blog">Blog</a> ·
  <a href="https://github.com/r2hu1/macpad-releases/releases/latest">Download Latest</a> ·
  <a href="TROUBLESHOOTING.md">Troubleshooting</a> ·
  <a href="PRIVACY.md">Privacy Policy</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## Highlights

- **Edge & corner gestures** — slide, tap, double tap, or hold on any of the four edges and four corners.
- **Built-in system controls** — volume, mute, display brightness, keyboard backlight, media playback, scrubbing, scrolling, app switching, Shortcuts, keystrokes, URLs, and optional confirmed scripts.
- **Per-app profiles** — different controls automatically in QuickTime, Safari, Xcode, or globally.
- **Describe To Build** *(macOS 26+)* — type what you want in plain English using on-device Apple Intelligence.
- **Liquid Glass HUD** — quiet, non-focusing on-screen indicator across every display and full-screen app.
- **Private by design** — zero analytics, all touch data stays on your Mac.

## Guides

- [Mac Trackpad Edge & Corner Gestures](https://www.trymacpad.pro/guides/trackpad-edge-gestures-mac) — turn the 4 edges and 4 corners into custom controls without affecting normal pointer movement
- [Per-App Trackpad Shortcuts on Mac](https://www.trymacpad.pro/guides/per-app-trackpad-shortcuts) — automatic profile switching for QuickTime, Final Cut Pro, Safari, and Global fallback
- [Control Brightness, Volume, and Video Scrubbing from the Trackpad](https://www.trymacpad.pro/guides/trackpad-brightness-volume-scrub) — continuous edge slides for display brightness, volume, and timeline scrubbing
- [All MacPad Guides](https://www.trymacpad.pro/guides) & [macOS Trackpad Blog](https://www.trymacpad.pro/blog)

## Requirements

- macOS 14.0 or later (Apple silicon & Intel universal binary)
- On-device plain-language setup (**Describe To Build**) requires macOS 26.0+ with Apple Intelligence

## Install

1. Download the latest **`MacPad-*.dmg`** and **`.sha256`** file from [Releases](https://github.com/r2hu1/macpad-releases/releases/latest).
2. *(Optional)* Verify the checksum:
   ```sh
   shasum -a 256 -c MacPad-*.dmg.sha256
   ```
3. Open the DMG and drag **MacPad.app** into **Applications**.
4. Open **MacPad** once. Because MacPad is signed with a persistent self-signed certificate (so Accessibility permissions survive updates) rather than notarized by Apple, macOS may block the first launch:
   - Click **Done**, open **System Settings → Privacy & Security**, scroll to **Security**, and click **Open Anyway**.
5. Enter your license key from [www.trymacpad.pro](https://www.trymacpad.pro/) to activate MacPad (each license covers up to **2 Macs**).
6. Grant **Accessibility** permission when guided during onboarding.

## Documentation

- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) — Gatekeeper, permissions, Safe Mode, licensing, and uninstall steps
- [PRIVACY.md](PRIVACY.md) — Privacy policy
- [CHANGELOG.md](CHANGELOG.md) — Release history

## Support

Questions, license help, or bug reports: [rrahulrajput2006@gmail.com](mailto:rrahulrajput2006@gmail.com)

---

© 2026 MacPad. All rights reserved. This repository distributes compiled releases and public documentation only.
