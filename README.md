<div align="center">

<img src="assets/icons/omni-preview-logo.png" alt="Omni Preview logo" width="120">

# Omni Preview

**One app to preview your documents, images, media, code and archives.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Built with Flutter](https://img.shields.io/badge/Built%20with-Flutter-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

[Website](https://nexina.github.io/omni/) · [Report a bug](https://github.com/nexina/omni-preview/issues) · [Contribute](CONTRIBUTING.md)

<img src="docs/screenshots/home.png" alt="Home screen listing recently opened files" width="800">

</div>

## Features

- **Many formats, one window:** no need to switch apps to look inside a file
- **Recent files:** reopen what you viewed last, with date and size
- **Open with:** launch a file from your file manager or pass its path on the command line
- **Archive browsing:** look through an archive's folders without extracting it first
- **Adjustable text size** in the text and code viewer

## Screenshots

| Documents | Images |
| --- | --- |
| ![PDF viewer](docs/screenshots/document.png) | ![Image viewer](docs/screenshots/image.png) |
| **Text & code** | **Archives** |
| ![Text viewer](docs/screenshots/code.png) | ![Archive browser](docs/screenshots/archive.png) |

<sub>Captured from the Linux build.</sub>

## Supported formats

| Type | Extensions |
| --- | --- |
| Documents | PDF, DOCX, XLSX, PPTX |
| Images | PNG, JPG, JPEG, GIF, WebP, BMP, WBMP, SVG, ICO |
| Video | MP4, MKV, WebM, MOV, AVI, WMV, FLV, MPG, MPEG, M4V, 3GP, VOB |
| Audio | MP3, WAV, FLAC, OGG, AAC, M4A, WMA, AIFF, MKA, AC3, MIDI |
| Archives | ZIP, CBZ, TAR, TAR.GZ, TAR.BZ2, TAR.XZ |
| Text & code | TXT, Markdown, JSON, XML, YAML, HTML, CSS, JS, Dart, Python, C/C++, Java, Kotlin, Swift, Go, Rust and more |

Markdown and code are shown as plain text. Video and audio playback depends on the codecs available to [media_kit](https://pub.dev/packages/media_kit) on your system.

## Getting started

### Prerequisites

- [Flutter](https://docs.flutter.dev/get-started/install) (stable channel, Dart 3.10.7 or newer)
- On Debian/Ubuntu, for the Linux desktop build:

  ```bash
  sudo apt install clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev libmpv-dev
  ```

### Run from source

```bash
git clone https://github.com/nexina/omni-preview.git
cd omni-preview
flutter pub get
flutter run -d linux      # or: -d windows, or an Android device ID
```

### Build a release

```bash
flutter build linux --release        # Linux
flutter build windows --release      # Windows
flutter build appbundle --release    # Android
```

To publish to the Microsoft Store, Google Play, Flathub or the Snap Store, see [docs/PACKAGING.md](docs/PACKAGING.md).

## Project structure

```
lib/
├── core/                 # config, routing, dependency injection, utilities
└── features/
    ├── main/             # home screen, recent files, settings
    ├── viewer/           # one page per file type
    └── common/           # shared widgets
```

State is managed with [flutter_bloc](https://pub.dev/packages/flutter_bloc), navigation with [go_router](https://pub.dev/packages/go_router) and dependencies with [get_it](https://pub.dev/packages/get_it).

## Contributing

Bug reports, feature ideas and pull requests are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Omni Preview is released under the [MIT License](LICENSE). Third-party packages and bundled fonts keep their own licenses.
