# Installation

## Download the DMG

1. Open the [latest release](https://github.com/ahmetkorkmaz3/bitwarden-quick-access/releases/latest).
2. Download `QuickVault-<version>.dmg`.
3. Open the DMG.
4. Drag QuickVault to the Applications folder.

## Install with Homebrew

```
brew tap ahmetkorkmaz3/quickvault https://github.com/ahmetkorkmaz3/bitwarden-quick-access
brew install --cask quickvault
```

## Open the app the first time

The project has no Apple Developer account. A self-signed certificate signs the app. Apple does not notarize it.
macOS blocks the app at the first start.

1. Open QuickVault. macOS shows a block message.
2. Open System Settings, then Privacy & Security.
3. Click "Open Anyway" next to the QuickVault message.
4. Open QuickVault again.

## Give the Accessibility permission

QuickVault needs this permission to fill the front app. It also reads the browser address with it.

1. Open System Settings, then Privacy & Security, then Accessibility.
2. Turn on QuickVault.

QuickVault does not ask for the Automation permission.

Next step: [[Sign-in]].
