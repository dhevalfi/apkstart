# ApkStart v0.6.7 — English Fork

This is the first English-default release of the `dhevalfi/apkstart` fork, based on upstream ApkStart v0.6.6.

## What's changed

- The application interface defaults to **English** for new installations and configurations without a saved language preference.
- The Android guest system defaults to **English (United States)**.
- Existing saved language preferences are preserved. Choose **Settings → Interface Language → English** to switch an existing installation.
- The README, contribution guide, and primary Markdown manual entry are English-first. Original Chinese documentation is preserved in language-specific copies.
- The built-in English manual and interface translations are retained.
- Software update checks now use this fork's GitHub Releases, so upstream releases cannot overwrite fork-specific changes.
- Android runtime package discovery uses this fork's GitHub Releases, with the upstream Gitee mirror remaining available for runtime components.

## Notes

- The fork's release assets are published at https://github.com/dhevalfi/apkstart/releases.
- Raw system output and some low-level diagnostic messages from underlying components may still appear in their original language.
- Existing Android apps and user data are not intentionally removed by these language and release-source changes.

## Validation

Run the following checks from the repository root before distributing a build:

```powershell
npm ci
npm test
npm run i18n:check
npm run test:ui:en
```
