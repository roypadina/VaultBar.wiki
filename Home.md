# VaultBar

**Your encrypted vaults, one click from the menu bar.** A small native macOS menu bar app that locks and unlocks encrypted disk-image vaults (AES-256 APFS sparse bundles), and locks them again on sleep, screen lock or idle. The password is never stored anywhere.

```bash
brew install --cask roypadina/tap/vaultbar
```

## Pages

- **[Installation](Installation)**: Homebrew, release zip, first launch (not notarized), login item, upgrade, uninstall.
- **[Usage](Usage)**: menu bar icon, unlocking (read-only, private mount), auto-lock, pause, panic lock, notifications and history, change password, config, URL scheme, Raycast.
- **[Command line](Command-line)**: `vaultbar status|path|lock|unlock|open`, exit codes, JSON.
- **[Where plaintext can leak](Where-plaintext-can-leak)**: QuickLook, Recent Items, screenshots, clipboard managers, AI apps, and what's safe by construction.
- **[Security model](Security-model)**: how the password is handled, what is and isn't protected.
- **[Permissions](Permissions)**: what macOS may ask for.
- **[Troubleshooting](Troubleshooting)**: icon missing, damaged app, wrong password, busy vault, stale mounts.
- **[FAQ](FAQ)**: lost password, synced folders, Spotlight, local AI agents.
- **[Building from source](Building-from-source)**: SwiftPM, tests, `package_app.sh`.
- **[Feature requests and contributing](Feature-requests-and-contributing)**: how to ask, supporters first, PR rules.

## Quick start

1. Install with the command above and open **VaultBar** from `/Applications`. A menu bar icon appears (no Dock icon) and a Welcome window explains the basics; reopen it from Settings → Welcome Guide….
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
| Read-only unlock | Per vault or once (⌥ in the menu, `?readonly=1`, `--readonly`) |
| Private mount | Mount at a folder you choose, optionally hidden from Finder; the folder exists only while unlocked |
| Panic lock | Global hotkey (default ⌃⌥⌘L) locks everything; ⌥-click the icon locks all without forcing |
| Notifications and history | Idle and screen-lock auto-locks (sleep locks are silent), pre-force warning with "Keep unlocked 15 min", failed locks; last 50 events in memory |
| Change password | `diskutil image chpass`, checked afterwards |
| Automation | `vaultbar://` URL scheme, the `vaultbar` command line and optional Raycast Script Commands |
| Always running | Login item with crash restart; one copy at a time |

**Requirements:** macOS 14 Sonoma or later · Apple Silicon and Intel (universal binary). No network access except the optional update check, one anonymous daily usage report you can turn off, and reports you send yourself (see [Security model → Network](Security-model#network)).

## Support

If VaultBar keeps your private files one click away (and locked when you walk off), you can support its development — it's optional and always appreciated.

Once in a while, VaultBar asks too. A small receipt card shows up about 10 seconds after you lock a vault. It only appears after you have locked vaults more than 20 times with VaultBar, and at most 3 times a year. "Ask me in 2 weeks" snoozes it, and "Nope, don't ask again" keeps it away until the next major version. If you unlock a vault or open a VaultBar window while the card is still open, it closes and counts as a snooze; one left unanswered for 5 minutes, or when you step away (2 minutes without input, sleep or screen lock), fades and counts as a snooze too. It never shows after an auto-lock or while auto-lock is paused, never takes keyboard focus, and its counts stay on your Mac.

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/roypadina)
