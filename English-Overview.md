[日本語](Home) | [English](Home-English)

# English documentation entry

Full English articles are available from [English Home](Home-English), including separate user, developer, and project guides. Every article links to its Japanese counterpart. This existing overview remains available as a release-specific summary; the full articles provide the detailed procedures and verification scope.

This is an independent Japanese-language fork of Nimbalyst desktop v0.81.7. It is not affiliated with, endorsed by, or supported by Nimbalyst, Inc. Workspace editing, agents, trackers, and collaboration originate upstream; this fork adds Japanese UI resources and host integration, along with distribution-specific Windows changes.

## Current release

[v0.81.7-ja.3](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.3) is a regular, unsigned Windows x64 release, not a Preview or Beta. It provides an NSIS installer, a portable ZIP, a source ZIP, and SHA256SUMS.txt. Verify the matching filename and SHA-256 before running a download. Checksums establish byte equality, not publisher identity or safety. Windows security warnings must not be treated as verification results.

The ZIP requires complete extraction. “Portable” does not mean settings are stored beside the executable. The default profile is `%APPDATA%\Nimbalyst 日本語版（非公式）`, and the application ID is `jp.meistertech.nimbalyst.ja.unofficial`. Running this edition alongside the official application is unsupported. Official automatic updates and manual update checks are disabled; updates are obtained manually from this fork's Releases.

## Language and authentication

Application Settings → Advanced selects Japanese, English, or the system preference. Japanese system locales resolve to Japanese; other system locales resolve to English. The selection persists across restarts. `uiLanguage` controls application UI, separately from `preferredAgentLanguage`. Existing documents, conversations, external responses, and already-created tutorial content are not automatically translated.

Email authentication uses the official Nimbalyst service and a nonce-protected localhost callback. Open the email on the same Windows PC running the application. A phone's 127.0.0.1 refers to that phone, not the PC. The Windows edition does not claim the default nimbalyst:// handler. Do not share authentication links or tokens.

## Source, builds, and verified scope

The release is pinned to upstream `e14ddf383a8dbb40e511fc2c2ea50273d08e3579`, not the latest official main. Published source commit: `0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`. Use Node.js 24 or later and the repository-pinned pnpm 12.9.1 with pnpm-lock.yaml. See [Building from source](Building-from-Source-English).

Translation resources have 27 namespaces and 14,579 keys per language. Matching resources do not prove complete runtime translation coverage. The published release records 38-workspace typecheck and 34 related tests, plus checks of language switching, restart persistence, selected Wiki dialogs, import-failure handling and shutdown. Authentication and installation observations came from an earlier ordinary product build; final-package NSIS execution and production sign-in were not repeated. See [Testing and Verification](Testing-and-Verification-English) for the distinction.

Four known Windows environment-dependent failures include two sandbox symlink cases that fail before rejection behavior can be exercised. Failed post-release CI results and subsequent successful development-branch runs are recorded separately under [Testing](Testing-and-Verification-English). Google sign-in, some recovery paths, all-user effective ACL access, all screens and DPI combinations, and non-Windows native operation remain outside completed verification. See [Limitations](Compatibility-and-Limitations-English).

## Documentation and license

English guides: [Getting started](Getting-Started-English), [Windows installation](Windows-Installation-English), [Display language](Display-Language-English), [Authentication](Account-and-Authentication-English), [Troubleshooting](Troubleshooting-English), [Localization architecture](Localization-Architecture-English), and [Following upstream](Following-Upstream-English). Corresponding Japanese guides are listed on [Japanese Home](Home).

The [MIT License](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/LICENSE) and original `Copyright (c) 2024-2026 Nimbalyst Inc.` are retained. Third-party components retain their own licenses and notices, included under resources/legal in Windows packages. See [License and attribution](License-and-Attribution-English).

[Source repository](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial) · [Upstream](https://github.com/nimbalyst/nimbalyst) · [English Home](Home-English)
