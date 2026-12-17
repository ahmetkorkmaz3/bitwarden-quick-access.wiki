# Build from Source

## Requirements

- Xcode 27.
- Rust with the targets `aarch64-apple-darwin` and `x86_64-apple-darwin`.
- XcodeGen: `brew install xcodegen`.

## Build

1. Clone the repository.
2. Run `scripts/build-app.sh`.

You can give a version and a build number: `scripts/build-app.sh VERSION BUILD`.

The script signs the app with "QuickVault Self-Signed" if that identity exists. Otherwise it signs ad hoc.

## Test and contribute

Read [CONTRIBUTING.md](https://github.com/ahmetkorkmaz3/bitwarden-quick-access/blob/main/CONTRIBUTING.md).

## Release

Read [docs/RELEASING.md](https://github.com/ahmetkorkmaz3/bitwarden-quick-access/blob/main/docs/RELEASING.md).
