# Contributing to ApkStart

Issues and pull requests are welcome. The project aims to keep the desktop shell lightweight, predictable, and easy to maintain.

## Development environment

- Windows 10 or Windows 11, x64
- Node.js 20 or later
- npm

Install dependencies and start the app:

~~~powershell
npm install
npm start
~~~

The first run may download Android runtime components.

## Checks before submitting

Run the Node.js test suite:

~~~powershell
npm test
~~~

For interface changes, also run the relevant UI checks:

~~~powershell
npm run test:ui
npm run test:ui:en
npm run test:i18n:ui
npm run i18n:check
~~~

A screenshot smoke test can help catch layout regressions:

~~~powershell
electron . --smoke test/shot.png
~~~

## Code and architecture guidelines

- Avoid adding third-party runtime dependencies to the desktop shell. Prefer Node.js built-in modules where practical.
- The renderer uses native HTML, CSS, and JavaScript; do not introduce a frontend framework for a small feature.
- Route Android-side operations through src/core/adb.js rather than assembling ADB commands throughout the codebase.
- Communicate between the main and renderer processes only through the allowlisted APIs exposed by preload.js. Keep context isolation enabled.
- Write new documentation and general-purpose code comments in English.
- Preserve existing localization source keys. The source-text localization system currently uses Chinese UI strings as lookup keys for compatibility. Do not rename or translate those keys as part of an unrelated UI or documentation change.
- Keep identifiers, configuration keys, IPC channel names, package names, file paths, command-line arguments, and log-parsing patterns stable unless a change specifically requires updating them.

## Internationalization

The application supports multiple interface languages. When changing user-visible text:

- Keep the source-text keys and explicit message IDs stable.
- Add or update translated strings in the appropriate files under src/i18n/ and src/locales/.
- Preserve every interpolation placeholder, such as {name} or {0}.
- Do not put ADB or emulator commands, package names, file paths, configuration keys, or IPC channel names in translation catalogs.
- Run npm run i18n:check and the relevant language tests.
- Keep the English and Chinese bundled manuals structurally aligned, including section anchors.

See [docs/I18N.md](docs/I18N.md) for the catalog format and localization behavior.

## Test guidelines

- Tests should not depend on external network access. For network-related behavior, use a local HTTP server.
- APK parsing tests can use the APKSTART_TEST_APK environment variable to point to a local APK:

~~~powershell
$env:APKSTART_TEST_APK="C:/path/to/sample.apk"
npm test
~~~

- Add regression coverage for bug fixes and new behavior where practical.

## Commit messages

Use the Conventional Commits style, for example:

~~~text
feat(engine): support importing qcow2 images from a custom path
fix(axml): correct the attribute table base offset
docs: explain how to enable WHPX
~~~

## Legal and distribution boundaries

- Do not commit Android system images, QEMU binaries, or Google components. ApkStart obtains these from their respective sources when required.
- Do not submit commercial APKs, cracked tools, or material that infringes third-party copyrights.
