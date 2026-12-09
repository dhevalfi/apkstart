# ApkStart

[Interface translations](docs/I18N.md) · English · 简体中文 · Português (Brasil) · Русский · Tiếng Việt · Español · 日本語 · 한국어

<p align="center"><img src="docs/images/logo.png" alt="ApkStart logo" width="160" /></p>

[![CI](https://github.com/dhevalfi/apkstart/actions/workflows/ci.yml/badge.svg)](https://github.com/dhevalfi/apkstart/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/dhevalfi/apkstart?include_prereleases&sort=semver)](https://github.com/dhevalfi/apkstart/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6.svg)](#)

**A Windows Android app runner that lets Android apps install, launch, and run like native desktop applications.**

ApkStart is an independent, free, ad-free project. Some features may still be experimental.

## Highlights

- **Install APKs with a double-click.** Register the APK file association and open an APK from File Explorer. ApkStart parses it, installs the app, and creates shortcuts.
- **A desktop shortcut for each app.** Icons are extracted from the APK and converted to Windows ICO files. Launch an app directly from its own shortcut.
- **Each app gets its own window.** ApkStart hosts the Android Emulator window as an app window, applies the app title and icon, and supports portrait, landscape, fullscreen, and resizable window modes.
- **Search apps from Windows.** Shortcuts are created on the Desktop and in the Start menu, so installed apps can be found through Windows Search.
- **Share files with Android.** Files are synchronized between the Windows shared folder at %USERPROFILE%/ApkStartShared and /sdcard/ApkStartShared in Android.
- **A lightweight application shell.** The desktop shell has no third-party runtime dependencies. Android runtime components are managed separately and can be started on demand.

![ApkStart main window](docs/images/app.png)

## Language defaults

The application interface defaults to **English**, and the Android guest system defaults to **English (United States)**. You can choose another interface language under **Settings → Interface Language** and change the Android system language in the runtime settings. Existing installations keep a previously saved language choice; select **English** there once if your current installation still opens in another language.

The project includes translations for Simplified Chinese, English, Russian, Vietnamese, Spanish, Brazilian Portuguese, Japanese, and Korean. The main interface is translated; raw system output and some low-level diagnostic messages from underlying components may still appear in their original language. See [docs/I18N.md](docs/I18N.md) for details.

## Download

**Releases for this English fork:** [dhevalfi/apkstart Releases](https://github.com/dhevalfi/apkstart/releases). This is where fork-specific builds will be published. The fork does not have its own release assets yet.

**Original upstream releases:** [GitHub Releases](https://github.com/RoutineMiku/apkstart/releases) · [Gitee Releases](https://gitee.com/daily-miku/apkstart/releases). These are the original project's builds and do not include the English-default changes from this fork.

Choose the package that best fits your needs:

| Package | Best for |
|---|---|
| Microsoft Store package (.msix) | Store installation and Store-managed updates |
| Full portable ZIP | Running without a conventional installation; the Android runtime is bundled |
| Setup installer (.exe) | Desktop shortcuts, Start menu integration, and an uninstall entry |
| Lightweight portable ZIP | Trying the app with a smaller download; runtime components are downloaded when needed |

Package availability and file names may vary by release. Check the release page for the current assets.

## How it works

When an app is launched, ApkStart ensures that its Android runtime is ready, resolves the app's launcher activity, and presents the emulator window as a desktop app window. It manages its own Android runtime and does not take over other emulator products installed on the computer.

The runtime may include:

| Component | Purpose |
|---|---|
| Android Debug Bridge (ADB) | Installing, launching, and communicating with Android apps |
| Android Emulator | Running the Android virtual device |
| Android system image | Providing the Android operating system |
| Android Emulator Hypervisor Driver (AEHD), optional | Hardware acceleration; Windows Hypervisor Platform (WHPX) is also supported |

Required runtime components are downloaded and prepared by ApkStart when they are not already bundled with the selected package.

## Build from source

### Requirements

- Windows 10 or Windows 11, x64
- Node.js 20 or later
- npm

### Run locally

~~~powershell
npm install
npm start
~~~

The first run may need to download Android runtime components.

### Optional packaging commands

~~~powershell
# Build a lightweight portable package
npm run pack

# Prepare the runtime and build a Windows installer
npm run build:exe

# Build the Microsoft Store package
npm run build:msix

# Register or remove the APK double-click association
npm run assoc:on
npm run assoc:off
~~~

## Tests

Run the full Node.js test suite:

~~~powershell
npm test
~~~

Additional checks are available:

~~~powershell
npm run test:i18n
npm run i18n:check
npm run test:ui
npm run test:ui:en
npm run test:i18n:ui
~~~

Some UI tests require the Electron development dependency to be installed. Real Android app startup should also be tested on a Windows machine with the runtime prepared.

## Documentation

- [Full English user manual](src/ui/manual.en.html)
- [Localization and translation workflow](docs/I18N.md)
- [Contribution guide](CONTRIBUTING.md)
- Chinese reference copies: [README](README.zh-CN.md), [contribution guide](CONTRIBUTING.zh-CN.md), and [user manual](docs/USER-MANUAL.zh-CN.md)

## Project layout

~~~text
src/
  core/       Runtime management, APK parsing, ADB, storage, and utilities
  i18n/       Source-text translation dictionaries
  locales/    Explicit-ID UI and runtime message catalogs
  ui/         HTML, CSS, JavaScript, and bundled user manuals
build/        Packaging and runtime preparation scripts
docs/         Developer and user documentation
test/         Unit, integration, and UI tests
~~~

## License and upstream

ApkStart is distributed under the [MIT License](LICENSE). Android system images, QEMU binaries, and Google components are not redistributed by the project; they are obtained from their respective sources when needed.

This repository is a fork of [RoutineMiku/apkstart](https://github.com/RoutineMiku/apkstart). Please refer to the upstream project for original releases and upstream development.
