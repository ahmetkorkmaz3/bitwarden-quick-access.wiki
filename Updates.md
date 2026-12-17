# Updates

QuickVault uses Sparkle 2 for updates.

- Use the menu item "Check for Updates…".
- Or turn on "Check for updates automatically" in [[Settings]].

Each update has an EdDSA signature. QuickVault rejects an update with a wrong signature.
The update check connects only to GitHub. QuickVault does not send a system profile.

## Homebrew

```
brew upgrade --cask quickvault
```

After each `brew upgrade`, macOS shows the Gatekeeper block again. Click "Open Anyway" again. Sparkle updates do not need this.

## Release notes

Read the notes of each version on the [Releases](https://github.com/ahmetkorkmaz3/bitwarden-quick-access/releases) page.
