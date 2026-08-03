# Getting Started

## Installation

### Windows

1. Download `FunSync Player Setup X.Y.Z.exe` from [GitHub Releases](https://github.com/DaveMakesWaves/funsync-player/releases).
2. Run the installer. Windows SmartScreen may warn you (the app isn't code-signed yet) — click **More info** → **Run anyway**.
3. NSIS wizard: pick an install directory (default is per-user, no admin required) and whether to create a desktop shortcut.
4. The app launches automatically when the wizard finishes.

### Linux

1. Download the `FunSync-Player-X.Y.Z.AppImage` from [GitHub Releases](https://github.com/DaveMakesWaves/funsync-player/releases).
2. Mark it executable: `chmod +x FunSync-Player-*.AppImage`.
3. Run it: `./FunSync-Player-*.AppImage` — or double-click in your file manager.
4. Older distros (Ubuntu < 22.04) may need `libfuse2` installed (`sudo apt install libfuse2`).

### Portable (Windows, run from a USB stick)

A portable `.exe` is attached to each release alongside the installer (v0.8.0):

- No installation — run it from anywhere, including a removable drive.
- All settings and data stay in a folder **next to the exe** instead of the Windows profile, so your library setup travels with the stick.
- Auto-update is disabled in portable mode (grab new versions manually).
- Note: the saved Handy connection key is stored unencrypted in portable mode (Windows' encrypted store is tied to the machine profile, which a portable app can't rely on).

## First Launch

### Language prompt

On the very first launch, FunSync detects your OS language and shows a small toast: *"中文 detected. Switch interface to 中文?"* (or whichever locale FunSync recognises). Click **Switch** to apply or **Keep English** to dismiss.

You can change the interface language any time later under **Settings → Appearance → Language**. Eight languages ship with the app — see [[Multi-Language]] for the full list.

### Adding your first source folder

After dismissing the language prompt you'll see an empty library with an "Add Source Folder" button.

1. Click **+ Add Source Folder** (or use the gear icon → Settings → Sources).
2. Browse to your video folder.
3. Give it a name (e.g. "Videos", "VR", "Scripts").
4. Your library populates with thumbnails.

FunSync scans all subfolders recursively — organize however you like.

## Adding Funscripts

FunSync auto-pairs funscripts to videos by filename matching:
- `MyVideo.mp4` + `MyVideo.funscript` → auto-paired
- `MyVideo (Soft).funscript` → detected as a variation
- `MyVideo.vib.funscript` → detected as multi-axis companion

If auto-matching fails, use the kebab menu (⋮) on any video → "Associate Funscript" to manually pair.

## Playing a Video

- Click any video in the library to play
- If a funscript is paired, the heatmap appears on the seek bar
- Connected devices start syncing automatically

## Connecting a Device

Click the **Devices** button in the top-right nav bar to open the connection panel:
- **Handy** tab — enter your connection key
- **Buttplug.io** tab — connect to Intiface Central
- **TCode** tab — select serial port for OSR2/SR6
- **Autoblow** tab — enter device token
- **VR** tab — server URLs for Quest + PCVR companion

See [[Device Setup]] for detailed instructions per device.

## Settings

Click the **gear icon** (⚙) next to the Devices button. The Settings modal has five tabs:

- **Sources** — add, rename, remove, drag-reorder, enable/disable video source folders. Per-source toggle keeps an archive/offline drive in the list without scanning it.
- **Playback** — Gap Skip mode + threshold, Up Next autoplay countdown, Multi-Axis default playback toggle, Motion Smoothing (Linear / PCHIP / Makima), speed limit, Buttplug linear-strategy + lookahead + min-stroke. Every field has a `↻` reset-to-default button.
- **Appearance** — Theme (System / Light / Dark), **Interface style (Classic / Modern)** — Modern (v0.8.0) keeps the same palette but adds depth, softer corners, and press/hover feedback throughout; Classic is the original look — Language (eight locales, live-switching), and library preview toggles.
- **Data** — Backup & Recovery (automatic rolling snapshots — manual "Snapshot Now", restore from list, open backup folder), Export & Import (portable `.funsync-backup` zip for moving settings between machines).
- **Help** — Report a Problem (in-app bug-report dialog that prefills a GitHub issue), Diagnostic Logs (open the folder containing the app log), Keyboard Shortcuts (`?`-overlay), About (version + GitHub + license links).

### Filing a bug report

Settings → Help → **Report a problem** opens a dialog that auto-bundles app version, OS, recent log lines, and device-connection flags. You see and can edit every field before clicking send. Three send paths: open a prefilled GitHub Issue in your browser, copy to clipboard, or save to a file. Nothing leaves your machine without your click.
