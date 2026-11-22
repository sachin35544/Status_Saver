# Status Saver

**An Android app for discovering, previewing, and saving WhatsApp and WhatsApp Business image and video statuses.**

<p>
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Flutter-3.13.7-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Kotlin-Native%20Integration-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Min%20Android-11%20(API%2030)-34A853?style=for-the-badge&logo=android&logoColor=white" alt="Minimum Android 11" />
</p>

Status Saver uses Android's **Storage Access Framework (SAF)** to access status folders with user-granted, persisted permissions—without requesting broad storage access. Selected media can be previewed and saved to `Pictures/StatusSaver`.

## Screenshots

_App screenshots:_

| Status Gallery | Folder Access | Media Viewer |
|:---:|:---:|:---:|
| ![Status gallery](screenshots/image.png) | ![Folder access](screenshots/image%20(1).png) | ![Media viewer](screenshots/Image%20(2).png) |

## Features

- Switch between **WhatsApp** and **WhatsApp Business** status folders.
- Select status folders through Android's native folder picker and retain access across app launches.
- Browse supported image and video files in a two-column gallery.
- Refresh statuses with pull-to-refresh or the refresh action.
- Preview images with zoom and pan; play videos with native playback.
- Reuse cached video thumbnails to reduce repeated processing.
- Save selected media to `Pictures/StatusSaver`.
- Share the app and open its policy, terms, disclaimer, and store links.

## Engineering Highlights

- **Flutter–Kotlin MethodChannel:** Connects the Dart UI to native Android storage and media operations.
- **Scoped storage with SAF:** Uses `ACTION_OPEN_DOCUMENT_TREE`, persisted URI permissions, `DocumentFile`, and `ContentResolver`.
- **Native media pipeline:** Enumerates supported files and stages document-URI content in the app cache for Flutter-side rendering.
- **Background file operations:** Performs native media enumeration and copying away from the main UI thread.
- **Thumbnail caching:** Generates 300 × 300 JPEG video thumbnails and reuses cached files based on the source URI hash.
- **Lifecycle-aware playback:** Initializes native video playback for the selected item and disposes the controller when the viewer closes.
- **Local-first architecture:** Uses device storage and Android APIs; no backend, remote database, or API credentials are required.

## Tech Stack

| Area | Technologies |
|---|---|
| App UI and logic | Flutter, Dart, Material Design |
| Native Android | Kotlin, Android Storage Access Framework, DocumentFile |
| Platform bridge | Flutter MethodChannel |
| Local persistence | SharedPreferences, app cache, Android content URIs |
| Media | `better_native_video_player`, `fc_native_video_thumbnail` |
| Sharing | `share_plus` |
| Android build | Gradle Kotlin DSL, Android Gradle Plugin 9.1.0, Kotlin plugin 2.4.0 |
| Android build targets | Minimum SDK 30, Android SDK 36, JVM 17 |

## Source Code Access

This repository is intended as a **project showcase**; the complete application source is not included here. For a technical walkthrough or read-only source access, contact the maintainer using the links below.

## Project Structure

```text
Status_Saver/
├── lib/
│   └── main.dart                  # Flutter app, UI, state, and media workflows
├── android/
│   └── app/src/main/
│       ├── AndroidManifest.xml
│       ├── kotlin/.../MainActivity.kt  # Native SAF and file-operation bridge
│       └── res/                    # App icons and Android themes
├── pubspec.yaml                   # Flutter dependencies and package metadata
├── analysis_options.yaml          # Dart lint configuration
├── README.md
└── LICENSE                        # MIT License
```

## Contact

For a code walkthrough, implementation details, or read-only source access:

<p align="center">
  <a href="mailto:sachinkumawat.n@gmail.com">
    <img src="https://img.shields.io/badge/Email-sachinkumawat.n%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email sachinkumawat.n@gmail.com" />
  </a>
  <a href="https://github.com/sachin35544">
    <img src="https://img.shields.io/badge/GitHub-sachin35544-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub sachin35544" />
  </a>
</p>

## Disclaimer

Status Saver is an independent application and is **not affiliated with, endorsed by, or sponsored by WhatsApp or Meta**. WhatsApp names and trademarks belong to their respective owners. Save or share status content only when you have the right or permission to do so.

---

<p align="center">Built with Flutter and native Android technologies.</p>
