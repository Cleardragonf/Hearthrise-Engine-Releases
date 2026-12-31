# macOS engine release contract

Publish only native-tested artifacts built from the Hearth source repository. Use the existing `hearthrise-engine-v<VERSION>` tag convention (optional numeric build suffix). Do not replace existing Windows assets. Use a new test release when needed; do not publish untested artifacts as production downloads.

| Platform | Installer | Manifest |
|---|---|---|
| windows-x64 | Hearthrise-Engine-<VERSION>-windows-x64.exe | engine-release.json |
| macos-arm64 | Hearthrise-Engine-<VERSION>-macos-arm64.dmg | engine-release-macos-arm64.json |
| macos-x64 | Hearthrise-Engine-<VERSION>-macos-x64.dmg | engine-release-macos-x64.json |

Each installer must include its adjacent `<installer>.sha256` asset. Each manifest contains version, capability, platform, exact approved origin, filename, sha256 and bytes. Verify all values against the built artifact before uploading. Never upload private saves, credentials or signing keys.

## macOS install and upgrade acceptance

1. Verify checksum and DMG integrity. Test each architecture on a matching Mac without Node or Rust installed.
2. Install the app in Applications, open it and verify browser cold start and reconnect using the approved origin. Test Safari and Chromium browsers.
3. Before replacing the app, select Stop engine and exit in the menu bar and wait for successful shutdown. Back up `~/Library/Application Support/com.hearthrise.launcher/` before testing upgrades. Never delete it during reinstall.
4. Verify account Realm and Sandbox saves survive replacement, reinstall and reconnect. Confirm a second launch cannot start a second writer.
5. Ad hoc signed test builds are not Developer ID signed or notarized. Production distribution requires signing and notarization validation. Do not instruct users to disable Gatekeeper.

Automatic upgrade enforcement and server-side macOS discovery are not supplied by this document. No release is published by adding this file.
