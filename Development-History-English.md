[日本語](Development-History) | English

# Development history

This history summarizes public tags and verification records. Historical work identifiers are not Release numbers. Published source and distribution files are distinguished from intermediate test packages.

## Initial localization and preservation (R1–R4)

Starting from v0.71.2, Japanese display was connected to Electron menus and settings and common Runtime UI. The work introduced `uiLanguage` and shared resources, then extended coverage to file management, sessions, trackers, dialogs, and other areas. Localization was subsequently preserved for v0.81.7, and the uncommitted implementation and tests were preserved and audited. Not every intermediate package was distributed as a stable release.

## Source-only publication (R5)

[v0.81.7-ja.1](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.1) was published as a source-only Prerelease. Windows binaries were not distributed merely because they had been generated: installation and authentication verification were incomplete. The edition uses distinct identifiers, disables official updates, and uses localhost authentication.

## Upstream integration and the next source edition (R6–R8)

Changes through fixed upstream commit `e14ddf383a8dbb40e511fc2c2ea50273d08e3579` were integrated, and new features, i18n resources, and lazy-loaded Wiki functionality were verified. [v0.81.7-ja.2](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.2) was also source-only. It includes Local Wiki static output and language selection, protection against backup collisions, and related changes.

## Windows product builds and host verification (R9–R11)

Remaining English in About, settings, tutorials, authentication notifications, and other product screens was investigated; Japanese connections and regression tests were added. Worker placement, format, and resource checks were established to address SQLite Worker behavior affected by external Node.js module settings or installation layout. Development Electron results and packaged-application results were treated separately.

R11 Package21 verified Japanese/English switching and persistence after restart, update installation and uninstall, production email authentication, encrypted storage, restoration of the account display, and normal logout in a normal Windows product build. The related 88 files and 925 tests belong to this verification stage.

## Initial-load budget and publication (R12)

During stable-release preparation, docs-ui reached 92,295 gzip bytes, exceeding its 92,000-byte limit. The increase was not attributed unconditionally to the documentation changes between R11 and R12. Initial dependency boundaries were investigated, and create/rename forms and destination dependencies were moved to on-demand loading.

An error boundary that preserves the workspace after a load failure, translation of the empty-editor prompt, and a language-snapshot issue in independent React roots were also addressed. Final docs-ui size was 89,138 bytes. Typechecking across 38 workspaces and 34 related tests were run. Package24 was rebuilt and checked for Japanese/English GUI display, forms, failure notifications, and normal exit.

On October 24, 2026, [v0.81.7-ja.3](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.3) was published as an unsigned stable Release for Windows x64. It provides NSIS, portable ZIP, matching source ZIP, and SHA256SUMS. The published commit is `0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`.

Post-release CI and iOS test failures are documented separately under [testing and verification](Testing-and-Verification-English). Historical successes do not imply that post-release CI passed. See the [Release Notes](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/RELEASE_NOTES_v0.81.7-ja.3.md) for version-specific details and unverified scope.
