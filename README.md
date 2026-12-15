# LiveTausta

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh-Hans.md)

Live video wallpapers for macOS, with a native gallery and per-display controls.

> **Project status: private development.** LiveTausta is not publicly available yet. This repository is public, but the LiveTausta changes and builds are not yet available. The project will be published once I'll be confident that the core features work as intended. There is no release date or public download at this stage.

LiveTausta is a fork of [LiveWallpaperMacOS](https://github.com/thusvill/LiveWallpaperMacOS), not a new wallpaper engine. Under the hood, it keeps the original project's macOS wallpaper daemon and AVFoundation playback, then extends them with a SwiftUI interface, a wallpaper library, per-display previews and controls, and a native Discover catalog.

## Screenshots

- **My Library / display setup:**

<img width="1313" height="821" alt="Library" src="https://github.com/user-attachments/assets/10e8f02d-0f2b-4fcb-95c1-07df9654b263" />

- **Discover:**

<img width="1315" height="821" alt="Discover" src="https://github.com/user-attachments/assets/1b6be5c4-a2af-4436-b220-1e94068ed949" />

- **Settings:**

<img width="1315" height="821" alt="Settings" src="https://github.com/user-attachments/assets/c588382f-402f-41e8-bf36-9baea646f698" />

## What works in the current development build

- Check the [LiveTausta Dev Board](https://github.com/users/viksapi2k/projects/1/)

## System requirements

The development build targets macOS 15 or later. Apple Silicon is the tested configuration; Intel support is not yet verified.

## Credits and license

- **Original idea and engine:** [Bios thusvill](https://github.com/thusvill), author of LiveWallpaperMacOS.
- **LiveTausta redesign concept:** [viksapi2k](https://github.com/viksapi2k).

### Optional external tools

These tools are not bundled with LiveTausta and are not required to use local video wallpapers. They are installed separately and are only used by the corresponding integrations.

- **[SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)** by Valve: the Steam command-line client used for supported Wallpaper Engine Workshop downloads.
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** by pukkandan and the [yt-dlp contributors](https://github.com/yt-dlp/yt-dlp/blob/master/CONTRIBUTORS): an optional media import tool.
- **[FFmpeg](https://ffmpeg.org/)** by the FFmpeg project: an optional command-line tool used to convert videos for wallpaper playback.

LiveTausta is not affiliated with Valve, yt-dlp, or the FFmpeg project.
- **Implementation of the LiveTausta changes:** Codex.

The fork is based on LiveWallpaperMacOS at commit [`bec6b3f`](https://github.com/thusvill/LiveWallpaperMacOS/commit/bec6b3f3e33a828cecc9de656090004ae018b519) and retains its copyright and license notices. The code is licensed under **GPL-3.0-or-later**; see [LICENSE](LICENSE). Wallpapers are covered by their own licenses.
