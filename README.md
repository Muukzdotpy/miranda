<p align="center"><img src="docs/logo.svg" width="96" alt="Musicplus logo"></p>

<h1 align="center">Musicplus</h1>

<p align="center"><b>A calmer, prettier way to use YouTube Music on Windows.</b><br>
DJ transitions between songs, synced lyrics, looks, a turntable, a mini player and Miranda, the little dancing note.</p>

<p align="center">
  <a href="https://github.com/Muukzdotpy/musicplus/releases/latest/download/Musicplus.exe"><b>Download Musicplus.exe</b></a> ·
  <a href="https://muukzdotpy.github.io/musicplus/">Website</a> ·
  <a href="wiki/Home.md">Guide &amp; wiki</a> ·
  <a href="wiki/FAQ.md">FAQ</a>
</p>

---

## What it is

Musicplus is a free desktop app and browser extension that sits on top of the YouTube Music website.
It uses **your own YouTube Music account** in a normal browser window and gives it a new player:

- **DJ mixing:** beat-matched transitions between songs, also when you skip
- **Synced lyrics** that follow the song, with your own timing fix
- **Looks:** 17 styles, wallpapers, colours and visualizers in one Customize page
- **Turntable:** put a record on and scratch it with your mouse
- **Sound:** 10-band equalizer, volume keeper, sleep timer
- **Mini player** that stays on top (iPod, Card and Phone looks)
- **On your desktop:** a music bar, Miranda on your screen and an OBS overlay for streamers
- **Quick search** with `Ctrl` + `K` and [keyboard shortcuts](wiki/Keyboard-shortcuts.md) for everything

Everything is free. No account, no ads, no tracking.

## Install

1. Download [Musicplus.exe](https://github.com/Muukzdotpy/musicplus/releases/latest/download/Musicplus.exe) (Windows 10/11, no installer).
2. Start it. It opens YouTube Music in its own window with Musicplus built in.
3. Sign in to YouTube Music as usual.

Or paste this into PowerShell (saves Musicplus to your desktop and starts it):

```powershell
iwr https://github.com/Muukzdotpy/musicplus/releases/latest/download/Musicplus.exe -OutFile "$env:USERPROFILE\Desktop\Musicplus.exe"; & "$env:USERPROFILE\Desktop\Musicplus.exe"
```

Musicplus updates itself each time it starts. More in the [installation guide](wiki/Installation.md).

## Guide

The [wiki](wiki/Home.md) explains every part: [getting started](wiki/Getting-started.md), [features](wiki/Features.md),
[desktop & OBS](wiki/Desktop-and-OBS.md), [shortcuts](wiki/Keyboard-shortcuts.md), [FAQ](wiki/FAQ.md) and [troubleshooting](wiki/Troubleshooting.md).

## Legal

- **Musicplus is an independent project. It is not affiliated with, endorsed by or sponsored by YouTube or Google.**
  YouTube and YouTube Music are trademarks of Google LLC. They are named here only to say what Musicplus works with.
- Musicplus does not download, record or redistribute music or videos. It only changes how the YouTube Music website looks and plays in your own browser.
- You need your own YouTube Music access and must follow [YouTube's Terms of Service](https://www.youtube.com/t/terms).
- [Disclaimer](DISCLAIMER.md) · [Terms of use](TERMS.md) · [Privacy](PRIVACY.md) · [License](LICENSE)

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/Muukzdotpy/musicplus/issues).
Please don't post personal data, account details or screenshots of your private library.

---

© 2026 Muukzdotpy. All rights reserved. Musicplus is free to use but not open source: the code, graphics and texts may not be copied, changed or redistributed without permission. See [LICENSE](LICENSE).
