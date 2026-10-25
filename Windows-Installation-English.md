[日本語](Windows-Installation) | English

# Windows Installation and Updates

This distribution targets Windows x64. v0.81.7-ja.3 is an unsigned stable release, not a preview or beta. Running it alongside the official Nimbalyst application is not supported.

## Downloading and verifying files

The [release](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/releases/tag/v0.81.7-ja.3) contains these files:

| File | Purpose |
| --- | --- |
| `nimbalyst-0.81.7-ja.3-windows-x64-setup.exe` | NSIS installer |
| `nimbalyst-0.81.7-ja.3-windows-x64-portable.zip` | Windows edition run from an extracted directory |
| `nimbalyst-0.81.7-ja.3-source.zip` | Corresponding source |
| `SHA256SUMS.txt` | SHA-256 values for the three files above |

Use the filenames shown in the published release. Older descriptions in the source still contain Japanese local-build filenames. The release's ASCII filenames were standardized for publication.

In PowerShell, specify the full path of the downloaded file.

```powershell
$artifact = Read-Host 'Full path of the file to verify'
Get-FileHash -LiteralPath $artifact -Algorithm SHA256
```

Compare the displayed 64-digit hash with the value for the same filename in `SHA256SUMS.txt` from the same release. Letter case does not affect the value. If they differ, do not run or extract the file.

The application and installer have no Authenticode signature. SmartScreen or other security products may display warnings. Instructions for disabling protection are not provided. SHA-256 confirms byte-for-byte correspondence with the distribution file; it is not a code signature that authenticates the publisher or proof of safety.

## Installer edition

1. Save your edits and close both this edition and the official application.
2. Run the verified setup.exe and confirm that the product name is “Nimbalyst 日本語版（非公式）”.
3. Use an installation path separate from the official edition. This is a per-user configuration; an administrator installation is not provided.
4. After installation, launch this edition from its shortcut. The installer is configured not to launch it automatically on completion.

The default installation path is `%LOCALAPPDATA%\Programs\nimbalyst-ja-unofficial`, and user data is stored at `%APPDATA%\Nimbalyst 日本語版（非公式）`. Official-edition data is not automatically moved or deleted. This edition adds its own entry to Markdown's Open with options, but is configured not to change the default application, Explorer's UserChoice, or the default `nimbalyst://` registration.

## ZIP edition

Extract the entire ZIP into a new writable directory and run `Nimbalyst 日本語版（非公式）.exe`. Do not extract only the EXE or run it directly from inside the ZIP. Keep the bundled DLLs, `resources`, and other contents together.

“Portable” means a distribution that does not use an installer. It does not mean that settings are saved next to the EXE. By default, it uses the same edition-specific profile as the installer edition. Moving or deleting the ZIP's extracted directory is separate from moving or deleting that profile.

## Quitting, updating, and removing

Use Quit in the File menu and wait for shutdown to finish. Before updating, save documents, shut down this edition normally, and back up project documents. Automatic official updates and manual official-update checks are disabled. Read the changes and limitations for the target version in this fork's Releases, verify the new distribution, and update manually.

For the ZIP edition, extract the full contents into a new directory rather than overwriting the old directory. Do not run different versions against the same profile simultaneously. Profile compatibility when reverting to an older version is not guaranteed.

To remove the installer edition, select this edition in Windows's app list. The uninstaller is configured to remove registrations and shortcuts owned by the current installation while preserving user data. For the ZIP edition, its extracted directory can be deleted after normal shutdown. Distinguish application removal from deletion of documents, credentials, and settings.

For v0.81.7-ja.3, upgrade installation, startup and ordinary uninstallation were observed in an earlier ordinary product build. The final distribution was checked for startup, languages and form display after regeneration, but its NSIS installer and production authentication were not rerun. [Testing and Verification](Testing-and-Verification-English) describes the scope.

Continue to [Display Language](Display-Language-English) and [Account and Authentication](Account-and-Authentication-English). For problems, see [Troubleshooting](Troubleshooting-English) and [Compatibility and Limitations](Compatibility-and-Limitations-English).
