[日本語](Account-and-Authentication) | English

# Account and Authentication

Nimbalyst accounts use the official Nimbalyst service. This fork does not provide a separate authentication server or account system. Signing in to Nimbalyst is separate from authenticating individual agents such as Claude, Codex, or Grok.

## Email authentication

1. Start email authentication from the application's account screen.
2. When the email arrives, open its link on the same Windows PC that is running the application.
3. After authentication in the browser, return through the current instance's localhost callback.
4. Confirm that the account display in the application has updated.

The callback is `http://127.0.0.1:<port>/auth/callback`. It has an instance-specific nonce, and acceptance is treated as single-use. Do not share actual callback URLs, nonces, authentication codes, or Magic Links.

`127.0.0.1` refers to the device running the browser itself. Opening the email link on a smartphone attempts to connect to the smartphone, so it cannot return the authentication result to the application on Windows. If the link has been used or expired, request a new email from the application on the PC. Do not rewrite the URL or expose the port externally.

## Storage, restoration, and logout

On Windows, credentials are stored encrypted, and the implementation reflects the signed-in state only after storage succeeds. If encrypted storage fails, it reports an error rather than falling back to plaintext storage. To avoid races between local credentials and logout state, stale asynchronous update responses are prevented from restoring the state.

The v0.81.7-ja.3 release notes record production email authentication, encrypted storage, account restoration after restart, ordinary logout and the signed-out state in an earlier ordinary product build. The final distribution reuses those observations after checking that authentication code is unchanged. This is distinct from repeating sign-in with the final distribution itself.

Removing local information during logout is different from invalidating service-side sessions, covering every token-refresh path, or deleting an account. Service-side invalidation is not guaranteed. Google authentication and some Stytch recovery paths are unverified.

Observed permissions on credential and SQLite-related files do not establish effective NTFS access for every user and group. See the [published release notes](https://github.com/Meistertech-JP/nimbalyst-ja-unofficial/blob/v0.81.7-ja.3/RELEASE_NOTES_v0.81.7-ja.3.md) and [Testing and Verification](Testing-and-Verification-English) for the scope.

## Relationship with the official edition

The Windows edition does not claim the default `nimbalyst://` handler and uses localhost for authentication. Other links using that protocol may open in the application already registered to handle them. Application identifiers and profiles are separate, but running alongside the official edition is not supported.

For problems, see [Troubleshooting](Troubleshooting-English). Do not attach entire profiles, cookies, tokens, or email links to diagnostic reports.
