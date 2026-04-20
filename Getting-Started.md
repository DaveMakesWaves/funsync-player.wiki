# Getting Started

## Installation

1. Download the latest installer from [GitHub Releases](https://github.com/DaveMakesWaves/funsync-player/releases)
2. Run `FunSync Player Setup X.X.X.exe`
3. Windows SmartScreen may warn you (app is not code-signed yet) — click "More info" → "Run anyway"
4. The app installs per-user (no admin required) and launches automatically

**Linux:** Download the `.AppImage` file, make it executable (`chmod +x`), and run it.

## First Launch

On first launch you'll see an empty library with an "Add Source Folder" button.

1. Click **+ Add Source Folder** (or use the gear icon → Settings → Sources)
2. Browse to your video folder
3. Give it a name (e.g. "Videos", "VR", "Scripts")
4. Your library populates with thumbnails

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

Click the **gear icon** (⚙) next to the Devices button:
- **Sources** — add, rename, remove video source folders
- **Playback** — gap skip, motion smoothing, speed limit
- **Data** — export/import backup of all settings
