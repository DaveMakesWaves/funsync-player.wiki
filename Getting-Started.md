# Getting Started

## Installation

### Windows

1. Download `FunSync-Player-Setup-X.Y.Z.exe` from [GitHub Releases](https://github.com/DaveMakesWaves/funsync-player/releases).
2. Run the installer. Windows SmartScreen may warn you (the app isn't code-signed yet): click **More info** → **Run anyway**.
3. NSIS wizard: pick an install directory (default is per-user, no admin required) and whether to create a desktop shortcut.
4. The app launches automatically when the wizard finishes.

The installed version updates itself: when a new release is out it downloads in the background and offers **Restart Now**. Your pairings, playlists, categories, resume points and settings carry over.

### Linux

1. Download the `FunSync-Player-X.Y.Z.AppImage` from [GitHub Releases](https://github.com/DaveMakesWaves/funsync-player/releases).
2. Mark it executable: `chmod +x FunSync-Player-*.AppImage`.
3. Run it: `./FunSync-Player-*.AppImage`, or double-click it in your file manager.
4. Older distros (Ubuntu < 22.04) may need `libfuse2` installed (`sudo apt install libfuse2`).

### Portable (Windows, run from a USB stick)

A portable `.exe` is attached to each release alongside the installer (v0.8.0):

- No installation: run it from anywhere, including a removable drive.
- All settings and data stay in a folder **next to the exe** instead of the Windows profile, so your library setup travels with the stick. **Settings → Help → About** shows that folder.
- Auto-update is disabled in portable mode (grab new versions manually).
- Note: saved keys (the Handy connection key, the [[Stash]] API key) are stored unencrypted in portable mode, because Windows' encrypted store is tied to the machine profile, which a portable app can't rely on.

The installer, the portable exe and the AppImage all carry their own ffmpeg, so thumbnails and video info work without ffmpeg installed on your system (fixed in v0.10.0: packaged builds used to look in the wrong folder).

## First Launch

### Language prompt

On the very first launch, FunSync detects your OS language and shows a small toast: *"中文 detected. Switch interface to 中文?"* (or whichever locale FunSync recognises). Click **Switch** to apply or **Keep English** to dismiss.

You can change the interface language any time later under **Settings → Appearance → Language**. Eight languages ship with the app; see [[Multi-Language]] for the full list.

### Adding your first source folder

After dismissing the language prompt you'll see an empty library with an "Add Source Folder" button.

1. Click **+ Add Source Folder** (or use the gear icon → Settings → Sources).
2. Browse to your video folder.
3. Give it a name (e.g. "Videos", "VR", "Scripts").
4. Your library populates with thumbnails.

FunSync scans all subfolders recursively, so organise however you like. A subfolder FunSync isn't allowed to read is skipped; the rest of the source still shows (v0.10.0).

## Adding Funscripts

FunSync auto-pairs funscripts to videos by filename matching:
- `MyVideo.mp4` + `MyVideo.funscript` → auto-paired
- `MyVideo (Soft).funscript` → detected as a variation
- `MyVideo.vib.funscript` → detected as multi-axis companion

If auto-matching fails, open the video's options (the **⋮** on its card) → **Script** → **Change…** to pair one by hand, or **Find on EroScripts…** to search for one. See [[Video Options]] and [[Script Association]].

## Playing a Video

- Click any video in the library. It opens in the player **paused**, so a click never sets a device moving on its own. Press **Space** (or the play button) to start. If you would rather it started straight away, turn on **Settings → Playback → Start playing on open**.
- If a funscript is paired, the heatmap appears on the seek bar
- Connected devices start syncing when you press play

## Connecting a Device

Click the **Devices** button in the top-right nav bar (or press **H**) to open the connection panel:
- **Handy** tab: enter your connection key
- **Buttplug.io** tab: connect to Intiface Central
- **TCode** tab: pick a serial port, a UDP address or a WebSocket URL for OSR2/SR6
- **Autoblow** tab: enter your device token
- **Audience** tab: drive viewers' Handys during a stream (see [[Audience Broadcast]])
- **Sync** tab: offsets for every device

**VR** (Quest server + HereSphere sync) and **Web Remote** (your phone) have their own buttons in the nav bar.

See [[Device Setup]] for detailed instructions per device.

## Settings

Click the **gear icon** (⚙) next to the Devices button. Settings opens with a **rail of areas down the left side**. Click an area to open it; the long areas also list their groups under the area name, and clicking a group jumps straight to it.

- **Sources**: add, rename, remove, drag-reorder, enable/disable video source folders, and **Recheck** which ones are reachable. The per-source toggle keeps an archive/offline drive in the list without scanning it. **Stash** sits at the bottom: the read-only link to your own Stash server (see [[Stash]]).
- **Playback**, in groups:
  - *Playback*: Interpolation (Linear / PCHIP / Makima / Step, see [[Motion Smoothing]]), Speed Limit, Stretch limited-range scripts, Preview range on the device, overlay opacity for the script timeline and heatmap strip, Playhead on the heatmap strip, Device simulator opacity, **Keep playing while browsing** (the mini player), Remember playback speed, **Open videos fullscreen** and **Start playing on open**.
  - *Up Next*: the countdown card and its length, **Auto-play the next video**, and **Random script variation**.
  - *Gap Skip*: mode and threshold (see [[Gap Auto-Skip]]).
  - *Gap Filler*: gentle strokes through the blank stretches instead of skipping them (see [[Gap Filler]]).
  - *Orgasm Switch*: the finisher (a script file or a pattern) and the X key behaviour (see [[Orgasm Switch]]).
  - *Edge Hold*: the Z key behaviour, and whether Z stops the devices or plays a pattern (see [[Edge Hold]]).
  - *Global hotkeys*: play/pause, Orgasm Switch and Edge Hold keys that work while another app has focus (see [[Keyboard Shortcuts#global-hotkeys]]).
  - *Multi-Axis*: default playback (single, or multi-axis when available).
  - *Video & performance* (Linux only): hardware video decoding.

  Most fields have a `↻` reset-to-default button. The Buttplug.io output tuning (strategy, lookahead, min stroke) is **not** here: it is in **Devices ▸ Buttplug.io ▸ Output tuning** (see [[Device Setup]]).
- **Editor**: **Position keys**, the keys that place a point at a position in the [[Script Editor]]. The defaults (0-9 and Numpad 0-9 for 0, 10 … 90; Shift+0, `-` or Numpad `-` for 100) always work; add your own bindings on top, for example for a MIDI keyboard through a MIDI-to-key translator. A key an editor command already uses is refused, and a binding that overrides a default says so.
- **Appearance**: Theme (System / Light / Dark); **Interface style** (Classic / Modern: Modern, from v0.8.0, keeps the same palette but adds depth, softer corners and press/hover feedback; Classic is the original look); **Interface size** (80-150%, also Ctrl+= / Ctrl+- / Ctrl+0); Language (eight locales, live-switching); *Library* (moving previews, folder previews, heatmap and tags on library cards, resume progress in playlists, hide duplicate names, one-video folders); and **Navigation bar** (untick the nav-bar buttons you never use).
- **Data**: Backup & Recovery (automatic rolling snapshots: **Snapshot Now**, **Restore From Backup…**, **Open Backup Folder**), Export & Import (a portable `.funsync-backup` file for moving to another machine), and **Duplicates → Find duplicates…** (see [[Find Duplicates]]).
- **Security**: **Hide file names in logs**, for when you share a log (see [[Troubleshooting]]).
- **Help**: Report a Problem (in-app bug-report dialog that prefills a GitHub issue), Diagnostic Logs (open the folder containing the app log), Keyboard Shortcuts (the `?` overlay), About (version, GitHub and license links), and Support the project (Discord and Ko-fi links).

### Finding a setting (v0.11.0)

Type in **Search settings** at the top of Settings to find any setting by what it does, in your language, including the ones that live elsewhere in the app.

### Backups and your keys (v0.11.0)

**Settings → Data & privacy → Export Backup File** leaves your Handy key, EroScripts login, Autoblow token and Audience keys out of the file unless you tick **Include keys and logins**. Leave it unticked for a backup you send someone, for support say, so it can't be used to get into your accounts.

### Filing a bug report

Settings → Help → **Report a problem** opens a dialog that bundles the app version, OS and the last ~80 lines of the app log. You see and can edit every field before sending. Three send paths: **Open GitHub Issue** (a prefilled issue in your browser), **Copy to clipboard**, or **Save to file**. Nothing leaves your machine without your click.
