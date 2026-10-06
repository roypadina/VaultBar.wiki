# Usage

VaultBar lives in the menu bar and has no Dock icon.

## The menu bar icon

| State | Icon |
|---|---|
| Everything locked | Monochrome notebook with a closed padlock |
| Any vault unlocked | Amber open padlock (however it was mounted: VaultBar, Finder, Terminal) |
| Auto-lock paused | Orange warning badge |

- **Left-click**: lock or unlock the default vault.
- **Right-click** (or Control-click): the menu.

## Menu

- One entry per vault, showing its state (Locked / Unlocked) with **Unlock…** or **Lock**, and **Open in Finder**
  (when locked: **Unlock & Open…**)
- **Lock All**
- **Pause auto-lock for 1 hour** (becomes "Auto-lock paused until … — Resume" while active)
- **New Vault…**, **Add Existing Vault…**
- **Settings…**
- **About VaultBar**, **Support on Ko-fi**
- **Quit VaultBar**

## Unlocking and locking

1. Start an unlock by left-click, the menu, or a `vaultbar://unlock` link.
2. The password popup takes the keyboard at once, so you can type right away. **Enter** unlocks, **Esc** cancels. Paste works.
3. The vault mounts in Finder like any disk.

A wrong password shows "Wrong password. Try again." and reopens the popup.

**Open in Finder after unlocking** (Settings, off by default) opens the vault in Finder after every unlock: the menu
bar click, the menu's **Unlock…**, `vaultbar://unlock` and the Raycast Unlock script. **Open in Finder** /
**Unlock & Open…**, `vaultbar://open` and the Raycast Open script always open it.

Locking cleanly unmounts the vault. If it is busy (a file is open), VaultBar asks before forcing. Forcing can lose unsaved changes in open apps.

## New Vault…

Creates an encrypted AES-256 APFS sparse bundle. You choose a name, a folder, a maximum size in GB (default 100; the file starts small and grows) and a password. The volume name is optional and defaults to the vault name.

- Save the password in your password manager first. There is no recovery key.
- It warns about passwords under 12 characters.
- It warns about folders that sync to a cloud: iCloud Drive, Desktop & Documents, `~/Library/CloudStorage`, Syncthing and Synology Drive folders. See [FAQ](FAQ#can-i-keep-a-vault-in-a-synced-folder).
- After creating, stop Spotlight from indexing it (VaultBar shows the command with a Copy button):

```bash
sudo mdutil -i off "/Volumes/<volume name>"
```

## Add Existing Vault…

Any encrypted `.sparsebundle` or `.dmg`. Unencrypted images are rejected, and a vault already in the list is refused.

## Auto-lock

Applies to every vault. Set in **Settings…**.

| Trigger | Behaviour |
|---|---|
| Sleep | Forced, immediately |
| Screen lock | Clean unmount; if a file is still open, forced after 30 s, but only if the screen is still locked |
| Idle for N minutes | Clean unmount; if busy, forced after 60 s, but only if you're still away |

The screen-lock and idle locks re-check before forcing, so coming back cancels the force. Idle time counts keyboard and mouse only. `0` idle minutes turns idle locking off.

## Pause auto-lock for 1 hour

For long unattended jobs that work inside a vault. Idle and screen-lock auto-lock are skipped; **sleep still locks**. The icon gets a warning badge. The pause ends after an hour, on **Resume**, or when VaultBar quits (it is never saved).

## Config

`~/.config/vaultbar/vaults.json` (mode 600, never holds a password). Settings edits it for you:

```json
{
  "defaultVault": "Personal",
  "autoLock": { "onSleep": true, "onScreenLock": true, "idleMinutes": 15 },
  "launchAtLogin": true,
  "raycastScriptsDir": "~/Raycast",
  "openAfterUnlock": false,
  "vaults": [
    { "name": "Personal", "imagePath": "~/Vaults/Personal.sparsebundle" },
    { "name": "Work", "imagePath": "~/Vaults/Work.sparsebundle" }
  ]
}
```

- `idleMinutes: 0` turns idle locking off. `raycastScriptsDir` is optional (no scripts without it).
- `openAfterUnlock: true` opens the vault in Finder after every unlock (default `false`).
- Vaults are matched by their image file, so a volume that macOS renamed to `Personal 1` still shows the right state.
- Removing a vault in Settings only removes it from the list. VaultBar never deletes an image file.

## URL scheme

```
vaultbar://unlock/<name>
vaultbar://lock/<name>
vaultbar://toggle/<name>
vaultbar://open/<name>
```

The name is URL-encoded (`My%20Vault`); an empty name means the default vault.

| Action | Vault locked | Vault unlocked |
|---|---|---|
| `unlock` | Password popup (then Finder, if **Open in Finder after unlocking** is on) | Nothing |
| `lock` | Nothing | Locks (asks before forcing a busy vault) |
| `toggle` | Like `unlock` | Like `lock` |
| `open` | Password popup, then opens it in Finder (Cancel does nothing) | Opens it in Finder |

## Raycast

Pick your Raycast script directory in **Settings → Raycast Script Commands**. VaultBar then keeps three scripts per vault there, **Unlock**, **Lock** and **Open** (`vaultbar-unlock-<slug>.sh`, `vaultbar-lock-<slug>.sh`, `vaultbar-open-<slug>.sh`). The slug is the vault name in lowercase, with spaces and symbols turned into dashes (e.g. `My Vault` → `my-vault`). VaultBar updates them on every launch and when you add, rename or remove a vault. **Regenerate Raycast scripts** rewrites them on demand.

Each script only runs `open "vaultbar://unlock|lock|open/<name>"`; the password goes into VaultBar's popup, never through Raycast. VaultBar only ever deletes scripts it wrote itself (marked `# @raycast.packageName VaultBar`).

## Checking state from Terminal

```bash
/Applications/VaultBar.app/Contents/MacOS/VaultBar --status
```
