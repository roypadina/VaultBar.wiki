# VaultBar

**Your encrypted vaults, one click from the menu bar.** A small native macOS menu bar app that locks and unlocks encrypted disk-image vaults (AES-256 APFS sparse bundles), and locks them again on sleep, screen lock or idle. The password is never stored anywhere.

```bash
brew install --cask roypadina/tap/vaultbar
```

## Pages

- **[Installation](Installation)**: Homebrew, release zip, first launch (not notarized), login item, upgrade, uninstall.
- **[Usage](Usage)**: menu bar icon, unlocking, auto-lock, pause, new and existing vaults, config, URL scheme, Raycast.
- **[Security model](Security-model)**: how the password is handled, what is and isn't protected.
- **[Permissions](Permissions)**: what macOS may ask for.
- **[Troubleshooting](Troubleshooting)**: icon missing, damaged app, wrong password, busy vault, stale mounts.
- **[FAQ](FAQ)**: lost password, synced folders, Spotlight, local AI agents.
- **[Building from source](Building-from-source)**: SwiftPM, tests, `package_app.sh`.

## Quick start

1. Install with the command above and open **VaultBar** from `/Applications`. A menu bar icon appears (no Dock icon).
2. Click the icon, then **New Vault…** (or **Add Existing Vault…**).
3. **Save the password in your password manager first.** There is no recovery key.
4. Left-click the icon to unlock or lock your default vault. Right-click for the full menu.
5. Once per new vault, stop Spotlight from indexing it: `sudo mdutil -i off "/Volumes/<volume name>"`.

## What it does

| Feature | Details |
|---|---|
| One click | Left-click toggles the default vault; right-click opens the menu |
| Password popup | Takes the keyboard at once; no Keychain, no "remember password", no clipboard |
| Auto-lock | On sleep, screen lock and idle; the screen-lock and idle locks re-check before forcing |
| Pause auto-lock | 1 hour, for long unattended jobs; sleep still locks |
| Menu bar icon | Closed padlock when locked, amber open padlock when unlocked, warning badge while paused |
| Automation | `vaultbar://` URL scheme and optional Raycast Script Commands |
| Always running | Login item with crash restart; one copy at a time |

Requires **macOS 14 Sonoma or newer**. No network access.

## Support

If VaultBar keeps your private files one click away (and locked when you walk off), you can support its development — it's optional and always appreciated.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
