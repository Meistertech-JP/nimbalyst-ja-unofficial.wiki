[日本語](Compatibility-and-Limitations) | English

# Compatibility and Limitations

This page describes the published v0.81.7-ja.3 release, an unsigned stable release for Windows x64. It does not represent testing across every Windows version, DPI setting, security product, or machine configuration.

## Separation from the official edition

| Item | Policy for this edition |
| --- | --- |
| Application identifier | `jp.meistertech.nimbalyst.ja.unofficial` |
| Product name | Nimbalyst 日本語版（非公式） |
| Default installation path | `%LOCALAPPDATA%\Programs\nimbalyst-ja-unofficial` |
| Default user-data path | `%APPDATA%\Nimbalyst 日本語版（非公式）` |
| Official updates | Automatic retrieval, application, and manual checks are disabled |
| Windows URL registration | Does not claim the default `nimbalyst://` handler |
| Authentication | Localhost callback with an instance-specific nonce |

Separation does not guarantee compatibility with simultaneous use of the official edition. Running both editions alongside each other is not supported. This edition is configured not to move or delete existing official-edition data. Non-authentication `nimbalyst://` links may open in the application already registered for that protocol.

## Verified scope

The v0.81.7-ja.3 verification record distinguishes an earlier product build used for authentication and installation from the final distribution. The earlier build was tested for production email authentication, encrypted storage, account restoration, ordinary logout and NSIS upgrade/uninstall. The final distribution was checked for startup, Japanese/English switching and restart persistence, local Wiki creation, renaming and destination display, load-failure notifications with the screen preserved, and normal shutdown. NSIS and production authentication were not repeated with the final package. See the [release notes](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/RELEASE_NOTES_v0.81.7-ja.3.md).

Google authentication, some Stytch recovery paths, service-side session invalidation, and NTFS effective access covering other users and groups are unverified. An unverified area is not a confirmed malfunction or vulnerability.

## Translation and platforms

Matching 14,579 keys in each language across 27 namespaces is not proof that translation is complete on every screen. The static audit's 651 dynamic candidates and 382 candidates with undetermined translation scope have not received complete runtime verification. Their counting scope differs from the historical counts of 119 and 370; these are not counts of missing keys or defects.

English may remain in user documents, external-service responses, technical identifiers, existing notifications, and older collaboration data. The disabled administrator-installation option in NSIS has an English note. Complete display verification covering unvisited screens, tooltips, accessibility labels, and Browser/Embed hosts has not been performed.

macOS, Linux, Android, and iOS distributions and behavior on actual devices are outside the verification scope of this Windows release. Successful GitHub Actions builds and behavior on actual devices are distinct results.

The four Windows environment-dependent tests and post-publication CI failures are recorded in [Testing and Verification](Testing-and-Verification-English). See [Troubleshooting](Troubleshooting-English) for handling problems and [Windows Installation](Windows-Installation-English) for distribution signing and verification.
