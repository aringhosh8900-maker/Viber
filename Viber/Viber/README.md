# Viber – Liquid Glass Music Player

A modern Android music player with a liquid glass UI.

## Features
- **Liquid Glass UI** – Translucent frosted-glass cards with soft gradients
- **Local Songs** – Scans and plays music from your phone
- **Working Seek Bar** – Drag to jump to any point in the song
- **Background Playback** – Keeps playing when the app is minimized (with notification)
- **Playlist Support** – Plays through your full song list
- App name: **Viber**

## How to Run
1. Download and extract this project
2. Open the `Viber` folder in **Android Studio**
3. Let Gradle sync
4. Grant storage / media permissions when asked
5. Run on a real device (recommended for local songs)

## Requirements
- Android Studio (latest recommended)
- Android 7.0+ (API 24)
- Real device preferred for full local music access

## Notes
- The glass effect is created with translucent surfaces and gradients (true blur requires additional libraries).
- Background playback uses Media3 MediaSessionService.
- Playlists are currently the full list of local songs (easy to extend with custom playlists).

Enjoy Viber!
