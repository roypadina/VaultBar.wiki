# Troubleshooting

## No menu bar icon

- **A menu bar manager hides it.** Bartender, Ice, Hidden Bar, [SmartHiddenBar](https://github.com/roypadina/SmartHiddenBar) and similar apps hide new items by default. Show hidden items and **⌘-drag** the VaultBar icon to the visible part of the bar. Run VaultBar from `/Applications` so macOS and menu bar managers see one stable app (an ad hoc build in another folder counts as a different app).
- **The notch.** On MacBooks with a notch, items that don't fit are hidden behind it. Quit a few menu bar apps or use a menu bar manager.
- **macOS menu bar settings.** On recent macOS versions check System Settings → Menu Bar and make sure VaultBar is allowed.
- **It isn't running.** `pgrep -fl VaultBar`. Open it again from `/Applications` (or Raycast): that also opens Settings, so a hidden icon is no dead end.

## After an upgrade VaultBar doesn't start at login

Quit VaultBar if it is running (menu → **Quit VaultBar**) and open it once from `/Applications`. That installs its login item for the app at that path; it then hands over to the copy macOS supervises.

Background: versions 0.1.1–0.2.0 registered the login item with `SMAppService`, which pins the exact app binary. After an upgrade macOS couldn't start the new one (`launchctl print gui/$(id -u)/com.padina.vaultbar.agent` shows `last exit code = 78: EX_CONFIG` and `needs LWCR update`). From 0.2.1 the login item is a LaunchAgent that runs the app by path (`~/Library/LaunchAgents/com.padina.vaultbar.login.plist`), so upgrades just work; 0.2.1 removes the old registration the first time it runs.

Check the login item:

```bash
launchctl print gui/$(id -u)/com.padina.vaultbar.login | grep -E "state|pid"
log show --predicate 'subsystem == "com.padina.vaultbar"' --info --last 10m
```

## The panic hotkey does nothing

Another app may own the same shortcut; VaultBar records "Panic hotkey … is taken by another app" in **History**. Pick another preset in Settings → Panic lock.

## No notifications

VaultBar asks for permission after your first unlock. Allow them in System Settings → Notifications → VaultBar. VaultBar works the same without them.

## "… isn't empty. VaultBar only mounts on an empty folder."

A vault's private mount folder must be empty (or missing; VaultBar creates it). Something was saved into it while the vault was locked, or another vault used the same folder. Move those files away, or choose another folder in Settings.

## "VaultBar is damaged" or "can't be opened"

VaultBar isn't notarized, so macOS quarantines the download. Clear the flag once:

```bash
xattr -dr com.apple.quarantine /Applications/VaultBar.app
```

or click **Open Anyway** in System Settings → Privacy & Security. See [Installation](Installation#first-launch-not-notarized).

## Wrong password

VaultBar shows "Wrong password. Try again." and reopens the popup. Check Caps Lock and the keyboard layout. There is no recovery: see [FAQ](FAQ#i-lost-the-password-can-it-be-recovered).

## "Vault busy — force lock?"

Something still has a file open in the vault (an app, a Terminal in that folder, a Finder window preview, a background job). Close it and lock again. **Force Lock** detaches anyway and can lose unsaved changes.

## A stale mount named `<Volume> 1`

If a volume with the same name is already mounted, macOS names the next one `<Volume> 1`. VaultBar matches vaults by their image file, so it still shows the right state. To clean up, lock the vault, make sure nothing else uses the name, and unlock again.

## The vault is in a synced folder

Sync tools upload or two-way-merge the image's bands while it is mounted, which can corrupt it. Move it out of iCloud Drive, Desktop & Documents, cloud storage folders, Syncthing or Synology Drive folders. See [FAQ](FAQ#can-i-keep-a-vault-in-a-synced-folder).

## Couldn't unlock

The error text from `hdiutil` is shown. Common causes: the image is already mounted elsewhere, the file moved (edit the path by removing and re-adding the vault), or the disk holding it isn't connected.

## "VaultBar can't read its config"

`~/.config/vaultbar/vaults.json` is unreadable or invalid. Fix or delete the file, then reopen VaultBar.

## Auto-lock didn't fire

- VaultBar must be running (check **Launch at login**).
- **Pause auto-lock** is on (warning badge on the icon).
- Idle only counts keyboard and mouse, and `idleMinutes: 0` turns it off.
- A busy vault waits 30 s (screen lock) or 60 s (idle) and is forced only if you're still away.

## Still stuck

Open an [issue](https://github.com/roypadina/VaultBar/issues/new/choose) with your macOS version and the VaultBar version. Never include your password.
