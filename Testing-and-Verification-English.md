[日本語](Testing-and-Verification) | English

# Testing and Verification

The verification date is October 24, 2026. The subject is v0.81.7-ja.3 at published commit `0871b7872bb9d043ff07acfaf62a3deb0eb6aef2`. Static checks, unit tests, development E2E, product GUI tests, and live authentication are separate forms of evidence.

## Verification populations for the published release

| Check | Result and scope |
| --- | --- |
| R11 related unit tests | 925 tests passed across 88 distinct files. Historical product-verification evidence |
| R12 related unit tests | 34 tests passed across 7 files, covering the size fix, dialog-load failure handling, language changes in open editors, and related behavior |
| R12 type checks | 38 workspaces passed |
| i18n static checks | 27 namespaces and 14,579 keys in each language. No parity differences, empty Japanese values, interpolation mismatches, or missing statically resolvable references |
| Required scripts | 156 passed and 2 failed out of 158. Windows environment-dependent tests described below |
| Sandbox image tests | 15 passed and 2 failed out of 17. EPERM during fixture creation |
| Package24 | Verified correspondence for 1,021 ASAR files and 1,911 ZIP files, plus Native ABI, Worker, PE metadata, LICENSE, and disabling of official updates |

The 925 and 34 test counts are not simply added together and presented as a new verification population. This does not establish that the full suite passes or that the entire product contains zero fixed English strings. The 651 static/dynamic candidates and 382 candidates whose scope is not yet determined are not defect counts either.

## Product GUI and live authentication

R11 verified production email authentication, the IPv4 localhost callback, encrypted storage, restoration of the account display after restart, normal logout, and persistence of the unauthenticated state using a dedicated profile. It also verified an NSIS upgrade installation, startup, normal uninstallation, and preservation of the audited associations and existing settings.

R12 regenerated Package24 from product-code commit `bb7a7b2af7ef60f7df2d92157f45ca09e32a960e`. Verification covered Japanese/English switching, persistence after restart in both languages, input guidance in an open editor, local Wiki creation and renaming, the destination form, cancellation and reopening, a Japanese error when a chunk request was blocked, preservation of the sidebar after closing the dialog, and normal shutdown. R12 did not rerun the final NSIS installer, production authentication, or remote team sharing. Authentication code was confirmed unchanged from R11, and its historical evidence was reused.

## Four Windows environment-dependent tests

1. Symlink creation for the public CLI fixture fails with EPERM.
2. The commit-hook test cannot launch `/bin/sh` and fails with ENOENT.
3. Fixture creation for the sandbox symlink-file rejection test fails with EPERM.
4. Fixture creation for the sandbox symlink-ancestor-directory rejection test fails with EPERM.

The failure locations and causes match R5 and R8 evidence comparing fixed upstream baselines on the same Windows host. The latter two tests stop before testing rejection, so they do not verify the sandbox's rejection behavior itself. Tests were not deleted, skipped, or given weaker expectations to turn these results into passes.

R12 ran the checks preceding the normal push, including bundle size and type checks, and individually executed checks that had not been reached. The publication push used an approved exception limited to these four cases. This is not a general waiver for future pushes, and these failures are separate from the post-publication CI failures below.

## Post-publication GitHub Actions

The current status of runs for the subject commit can be viewed in the [Actions list](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions?query=branch%3Amain). The results checked on October 24, 2026 were:

| Run | Result |
| --- | --- |
| [Android Build](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069697158) | success |
| [CI](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069697146) | failure |
| [iOS Transcript Tests](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069697221) | failure |
| [Build and Release Electron App](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/actions/runs/40069696574) | skipped |

The post-publication CI and iOS failures were unresolved when the initial version of this Wiki was written. They are not included in the four Windows cases. A successful Android build does not replace testing on an Android device.

## Determining regressions

Record file names, test names, and errors from actual logs, then compare with a fixed upstream baseline under the same environment and dependency conditions. Even an unchanged file can regress because of changes in its callees or configuration; the absence of a diff alone does not prove an upstream-origin failure. Preserve a test that reproduces the failure and record the transition from RED to GREEN for a fix.

Measure bundle size for all 7 entries under the same build and gzip conditions. R12 reduced docs-ui from 92,295 to 89,138 bytes while retaining the 92,000-byte limit. Size alone does not establish that the screen works, so the delayed forms must also be verified in the product GUI.

[Compatibility and Limitations](Compatibility-and-Limitations-English), [Building from Source](Building-from-Source-English), and [Following Upstream](Following-Upstream-English).
