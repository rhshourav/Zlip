# Zlip Privacy Policy

**Last updated:** December 31, 2026
**Applies to:** Zlip for Windows

Zlip is a clipboard manager. Your clipboard history stays on your PC. Zlip has no accounts, analytics
or advertising, and the developer does not run a server that receives your data.

## What Zlip records

While it runs, Zlip saves the text, images and files you copy, so you can paste them again. This
includes passwords you paste or copy from its password generator, subject to the rules below.

## What Zlip does not save to disk

- Content that another app marks as excluded from clipboard history, as many password managers do
- Copies from apps or window titles on the blocklist in your settings
- Anything copied while **Private mode** is on
- Text recognised as a secret, such as a long random password or API key. It is kept in memory only
  and wiped after 1 minute by default.

Secret detection is not perfect. A short or unusual password may be saved like ordinary text.

## Where data is stored

| Data | Location |
|---|---|
| History and images | `%LOCALAPPDATA%\zlip` |
| Logs | `%LOCALAPPDATA%\zlip\logs` |
| Settings | `%APPDATA%\zlip\config.toml` |
| Encryption key | Windows Credential Manager, `dev.rhshourav.zlip/history-key` |

Copied content and images are encrypted with XChaCha20-Poly1305. Some details about each item, such
as its type, category, folder, time and size, are not encrypted. Encryption does not protect against
software that is already running under your Windows account.

Check a log before attaching it to a GitHub issue, because issues are public.

## Network use

Zlip does not send your clipboard history or settings anywhere.

- **Update check:** only when you press **Settings → About → Check**, Zlip asks GitHub
  (`api.github.com`) for the latest release. As with any web request, GitHub receives your IP address
  and standard request details. See
  [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
- **WebView2:** Zlip's window uses Microsoft Edge WebView2. The installer may download it from
  Microsoft, and Microsoft's component may send diagnostic data according to your Windows settings.
  See the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).

## Keeping and deleting data

By default, Zlip keeps up to 500 items for up to 30 days. Pinned items stay until you remove them.
You can change these limits in the settings.

Uninstalling Zlip leaves your history and settings. To remove everything, quit Zlip, delete the
`%LOCALAPPDATA%\zlip` and `%APPDATA%\zlip` folders, and remove the key listed above from Windows
Credential Manager.

## Changes

This page is updated when Zlip's data handling changes.

## Contact

Open an issue at <https://github.com/rhshourav/Zlip/issues>. Do not include personal information or
copied content. Report security problems privately through the repository's **Security** tab.
