# Privacy and Security

## Privacy

- QuickVault has no telemetry.
- QuickVault reads your vault. It does not change your vault.
- QuickVault does not write decrypted data to disk.
- The update check connects only to GitHub.
- App data is in `~/Library/Application Support/QuickVault`.

## Security

- Touch ID unlock uses a key in the Secure Enclave.
- The clipboard clears after 90 seconds by default.
- QuickVault checks the front app before it types. It stops if the app or the site changes.
- The vault locks after 15 minutes by default, and when the Mac sleeps.

## Report a vulnerability

Read [SECURITY.md](https://github.com/ahmetkorkmaz3/bitwarden-quick-access/blob/main/SECURITY.md).
Use the private vulnerability report on GitHub. Do not open a public issue.
