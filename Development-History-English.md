[日本語](Development-History) | English

# Development History

Each release and tag identifies its source and available distributions.

## v0.81.7-ja.1

The first [source-only prerelease](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.1) included Japanese desktop UI, display-language settings, distinct Windows identifiers, disabled official updates and localhost authentication. No Windows binaries were provided.

## v0.81.7-ja.2

The next [source-only prerelease](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.2) incorporated changes through upstream commit `e14ddf383a8dbb40e511fc2c2ea50273d08e3579`. It included Local Wiki static export and language selection, plus protection against backup collisions.

## v0.81.7-ja.3

The [Windows x64 stable release](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.3) was published on October 24, 2026. It provides unsigned NSIS and portable ZIP distributions, matching source and SHA256SUMS. The tag points to `0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`.

Changes include Japanese text in About, settings, tutorials and authentication notices; Windows Worker placement and resource checks; encrypted credential storage; and protection against logout races. Create and rename forms load on demand, and import failures remain inside the dialog. Independent editor roots follow display-language changes.

The [release notes](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/RELEASE_NOTES_v0.81.7-ja.3.md) distinguish authentication and installation checks on an earlier product build from checks on the rebuilt final distribution. See [Testing and Verification](Testing-and-Verification-English) for post-release CI failures and development-branch corrections.

## v0.82.1-ja.1

This [Windows stable release](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.82.1-ja.1) uses the [fixed upstream v0.82.1 commit](https://github.com/nimbalyst/nimbalyst/commit/583ae0244dae266667be579733d6c571fd74e037). Changes include Japanese text for new features, language-aware completion-menu and session-reference accessibility labels, and suppression of the development debugging port in packaged startup. Production email sign-in, language persistence, upgrade, clean installation and ordinary uninstall were checked in the ordinary product build.
