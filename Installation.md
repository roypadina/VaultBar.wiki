# Installation

Requires **macOS 14 Sonoma or newer**.

## Homebrew (recommended)

```bash
brew install --cask roypadina/tap/vaultbar
```

## Release zip

Download `VaultBar.zip` from the [latest release](https://github.com/roypadina/VaultBar/releases/latest), unzip it and move `VaultBar.app` to `/Applications`.

## First launch (not notarized)

VaultBar is ad hoc signed (no paid Apple Developer ID) and not notarized, so macOS may block the first launch. Either:

- right-click `VaultBar.app` in `/Applications` → **Open**, then **Open Anyway** in System Settings → Privacy & Security, or
- clear the quarantine flag once:

```bash
xattr -dr com.apple.quarantine /Applications/VaultBar.app
```

Run it from `/Applications`.

## Launch at login

Settings… → **Launch at login**. The login item is a LaunchAgent inside the app, registered with `SMAppService.agent`, so it shows up in System Settings → General → Login Items (Login Items & Extensions on macOS 15+).

- macOS starts VaultBar at login and **restarts it if it crashes**.
- It is **not** restarted after you choose Quit.
- Only one copy runs at a time: a second copy exits right away.

Auto-lock needs VaultBar running, which is why this is on by default.

## Quitting

**Quit VaultBar** while a vault is unlocked asks first, because auto-lock stops while VaultBar is closed:

- **Lock All & Quit**
- **Quit**
- **Cancel**

## Upgrade

```bash
brew upgrade --cask vaultbar
```

## Uninstall

```bash
brew uninstall --zap --cask vaultbar
```

Or turn off **Launch at login** in Settings, quit VaultBar, drag `/Applications/VaultBar.app` to the Trash, and delete `~/.config/vaultbar`. Your vault images stay where they are; VaultBar never deletes an image file.
