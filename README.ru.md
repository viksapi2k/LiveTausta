# LiveTausta

[English](README.md) · [Русский](README.ru.md) · [简体中文](README.zh-Hans.md)

Живые видеообои для macOS с нативной галереей и настройками для каждого монитора.

> **Статус проекта: закрытая разработка.** LiveTausta пока не выпущена. Репозиторий открыт, но изменения LiveTausta и её сборки пока недоступны. Я опубликую проект, когда буду уверен, что основные функции работают как задумано. Даты релиза и публичной загрузки пока нет.

LiveTausta — форк [LiveWallpaperMacOS](https://github.com/thusvill/LiveWallpaperMacOS), а не новый Wallpaper Engine. От оригинального проекта остались фоновая служба macOS для обоев и воспроизведение через AVFoundation. К ним добавились интерфейс на SwiftUI, библиотека обоев, предпросмотр и настройки для каждого монитора, а также нативный каталог Discover.

## Скриншоты

- **Библиотека / расположение мониторов:**

<img width="1313" height="821" alt="Библиотека" src="https://github.com/user-attachments/assets/10e8f02d-0f2b-4fcb-95c1-07df9654b263" />

- **Discover:**

<img width="1315" height="821" alt="Каталог Discover" src="https://github.com/user-attachments/assets/1b6be5c4-a2af-4436-b220-1e94068ed949" />

- **Настройки:**

<img width="1315" height="821" alt="Настройки" src="https://github.com/user-attachments/assets/c588382f-402f-41e8-bf36-9baea646f698" />

## Что работает в текущей сборке

- См. [доску разработки LiveTausta](https://github.com/users/viksapi2k/projects/1/).

## Системные требования

Текущая сборка рассчитана на macOS 15 и новее. Она проверена на Mac с Apple Silicon. Поддержка Mac с процессорами Intel пока не проверена.

## Авторы и лицензия

- **Оригинальная идея и движок:** [Bios thusvill](https://github.com/thusvill), автор LiveWallpaperMacOS.
- **Концепция редизайна LiveTausta:** [viksapi2k](https://github.com/viksapi2k).

### Необязательные внешние инструменты

Эти инструменты не входят в LiveTausta и не нужны для работы локальных обоев. Они устанавливаются отдельно и используются только в соответствующих интеграциях.

- **[SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)** от Valve: консольный клиент Steam для загрузки поддерживаемых материалов из мастерской Wallpaper Engine.
- **[yt-dlp](https://github.com/yt-dlp/yt-dlp)** от pukkandan и [участников проекта yt-dlp](https://github.com/yt-dlp/yt-dlp/blob/master/CONTRIBUTORS): необязательный инструмент для импорта медиафайлов.
- **[FFmpeg](https://ffmpeg.org/)** от команды проекта FFmpeg: необязательная консольная утилита для конвертации видео в формат, подходящий для воспроизведения обоев.

LiveTausta не связана с Valve, yt-dlp или проектом FFmpeg.
- **Реализация изменений LiveTausta:** Codex.

Форк основан на коммите LiveWallpaperMacOS [`bec6b3f`](https://github.com/thusvill/LiveWallpaperMacOS/commit/bec6b3f3e33a828cecc9de656090004ae018b519) и сохраняет уведомления об авторских правах и лицензии оригинального проекта. Код распространяется по лицензии **GPL-3.0-or-later**, см. [LICENSE](LICENSE). У обоев свои лицензии.
