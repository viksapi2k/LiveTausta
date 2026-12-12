# LiveTausta

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh-Hans.md)

适用于 macOS 的动态视频壁纸应用，提供原生壁纸库和独立的多显示器控制。

> **项目状态：非公开开发中。** LiveTausta 尚未公开发布。此仓库是公开的，但 LiveTausta 的改动和构建版本暂未公开。等我确认核心功能都能按预期工作后，就会发布。目前没有公布发布日期，也不提供公开下载。

LiveTausta 是 [LiveWallpaperMacOS](https://github.com/thusvill/LiveWallpaperMacOS) 的分支，并未另写一套壁纸引擎。它沿用了原项目的 macOS 壁纸守护进程和基于 AVFoundation 的播放功能，在此基础上加入了 SwiftUI 界面、壁纸库、各显示器的独立预览和控制，以及原生的「发现」目录。

## 截图

- **我的壁纸库 / 显示器布局：**

<img width="1313" height="821" alt="壁纸库" src="https://github.com/user-attachments/assets/10e8f02d-0f2b-4fcb-95c1-07df9654b263" />

- **发现：**

<img width="1315" height="821" alt="发现" src="https://github.com/user-attachments/assets/1b6be5c4-a2af-4436-b220-1e94068ed949" />

- **设置：**

<img width="1315" height="821" alt="设置" src="https://github.com/user-attachments/assets/c588382f-402f-41e8-bf36-9baea646f698" />

## 当前开发版本已支持的功能

- 请查看 [LiveTausta 开发看板](https://github.com/users/viksapi2k/projects/1/)。

## 系统要求

开发版本面向 macOS 15 或更高版本。目前已在配备 Apple 芯片的 Mac 上进行测试，尚未验证对 Intel Mac 的支持。

## 致谢与许可证

- **原始创意与引擎：** [Bios thusvill](https://github.com/thusvill)，LiveWallpaperMacOS 的作者。
- **LiveTausta 的重新设计构想：** [viksapi2k](https://github.com/viksapi2k)。

### 可选的外部工具

这些工具不随 LiveTausta 一起分发，使用本地视频壁纸也不需要安装它们。它们需单独安装，仅供相应的集成功能使用。

- **[SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)**（Valve）：Steam 命令行客户端，用于下载受支持的 Wallpaper Engine 创意工坊内容。
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)**（pukkandan 和 [yt-dlp 贡献者](https://github.com/yt-dlp/yt-dlp/blob/master/CONTRIBUTORS)）：可选的媒体导入工具。
- **[Telluride](https://github.com/frostwire/telluride)**（FrostWire 团队）：另一款可选的媒体导入工具。

LiveTausta 与 Valve、yt-dlp 或 FrostWire 均无隶属关系。
- **LiveTausta 改动的实现：** Codex。

本分支基于 LiveWallpaperMacOS 的提交 [`bec6b3f`](https://github.com/thusvill/LiveWallpaperMacOS/commit/bec6b3f3e33a828cecc9de656090004ae018b519)，并保留原项目的版权和许可声明。代码采用 **GPL-3.0-or-later** 许可证，详见 [LICENSE](LICENSE)。壁纸适用各自的许可证。
