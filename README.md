# LiveTausta

Live video wallpapers for macOS, with a native gallery and per-display controls.

> **Project status: private development.** LiveTausta is not publicly available yet. This repository is public, but the LiveTausta changes and builds are not yet available. The project will be published once I'll be confident that the core features work as intended. There is no release date or public download at this stage.

LiveTausta is a fork of [LiveWallpaperMacOS](https://github.com/thusvill/LiveWallpaperMacOS), not a new wallpaper engine. Under the hood, it keeps the original project's macOS wallpaper daemon and AVFoundation playback, then extends them with a SwiftUI interface, a wallpaper library, per-display previews and controls, and a native Discover catalog.

## Screenshots

- **My Library / display setup:**

<img width="1106" height="748" alt="wallpaper-inspector" src="https://github.com/user-attachments/assets/deced7b3-f094-4d59-be17-f7c95563ad90" />

- **Discover:**

<img width="1106" height="748" alt="discover-earlier-build" src="https://github.com/user-attachments/assets/8709b51e-f162-47da-a500-ca007449ad45" />

- **Settings:**

<img width="1106" height="748" alt="settings" src="https://github.com/user-attachments/assets/a1ca3ea8-8eec-4df5-ba3f-5ebbd5a0be3f" />

## What works in the current development build

- **Local wallpapers:** Import MP4 and MOV files, organize them with Favorites and Collections, and adjust wallpaper settings from the inspector.
- **Display controls:** See your monitor layout and wallpaper previews, configure displays independently, and rotate a wallpaper by 0°, 90°, 180°, or 270° without re-encoding the source video.
- **Native interface:** A SwiftUI sidebar, a gallery that uses the full width until a wallpaper is selected, and grouped settings styled after macOS System Settings.
- **Discover:** Search and preview videos from Wikimedia Commons in a native catalog, then download supported media into the library without applying it automatically. Imports are limited to compatible media with identifiable eligible licenses and retain source and attribution information.
- **Optional 30 FPS playback:** Create a cached copy at up to 30 FPS while preserving the original file. The mode is not a guarantee of lower power consumption.

A development build has been compiled and tested on Apple Silicon. The Commons preview and import flow has been exercised with a real media item, and rotation has been checked with test media. This is not a public release or a claim of full hardware coverage.

## System requirements

The development build targets macOS 15 or later. Apple Silicon is the tested configuration; Intel support is not yet verified.

## Roadmap

### Before the first public release

- [ ] Verify playback and rotation on real landscape and portrait displays, including sleep, wake, and display reconnection.
- [ ] Check that live playback, saved stills, and previews agree across scaling modes and monitor configurations.
- [ ] Harden Discover downloads and imports for cancellation, low disk space, unsupported formats, and unavailable results.
- [ ] Verify installation, upgrade, and macOS version compatibility; document the supported configurations.

### After the core features are stable

- [ ] Add more Discover sources where a supported API and media permissions allow it.
- [ ] Measure the performance and disk-space trade-offs of optional video optimization.

## Credits and license

- **Original idea and engine:** [Bios thusvill](https://github.com/thusvill), author of LiveWallpaperMacOS.
- **LiveTausta redesign concept:** [viksapi2k](https://github.com/viksapi2k).
- **Implementation of the LiveTausta changes:** Codex.

The fork is based on LiveWallpaperMacOS at commit [`bec6b3f`](https://github.com/thusvill/LiveWallpaperMacOS/commit/bec6b3f3e33a828cecc9de656090004ae018b519) and retains its copyright and license notices. The code is licensed under **GPL-3.0-or-later**; see [LICENSE](LICENSE). Wallpapers are covered by their own licenses.
