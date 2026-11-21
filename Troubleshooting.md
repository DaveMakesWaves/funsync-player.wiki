# Troubleshooting

## Reporting a bug

If something's broken and the recipes below don't help, the fastest path is the **in-app bug-report dialog**:

1. Open Settings (⚙ button in the nav bar).
2. Click **Help** in the list on the left.
3. Click **Report a problem**.
4. The dialog auto-collects the app version, OS and the last ~80 lines of the app log. You can review and edit everything before sending.
5. Pick one of three send paths:
   - **Open GitHub Issue** — launches your browser at a prefilled new-issue form on the FunSync repo (requires a GitHub account).
   - **Copy to clipboard** — paste into Discord or wherever you prefer.
   - **Save to file** — write to a `.txt` you can attach manually.

The dialog never sends anything until you click a button — what you see is what gets sent. Connection keys, tokens and login cookies are masked on every log line (v0.10.0); file names are hidden too if you turn on **Hide file names in logs** (below).

If the in-app dialog isn't reachable (e.g. the app won't launch), grab the log file directly from:

- Windows: `%APPDATA%\funsync-player\logs\main.log`
- Linux: `~/.config/funsync-player/logs/main.log`

> **Before pasting a log publicly (v0.9.2):** Settings → **Security** → **Hide file names in logs** rewrites `D:\VR\Clip Name.mp4` as `D:\VR\[hidden].mp4`. The folder and the extension stay, because that is what makes a log diagnostic — the filename is usually the only revealing line in it. **Off by default**, since a redacted log is simply a worse log when you are only reading your own. Since v0.10.0, turning it on also hides the names already in the log.

Attach that file to a manually-filed [GitHub Issue](https://github.com/DaveMakesWaves/funsync-player/issues/new).

## Installation

### Windows SmartScreen Warning
FunSync is not code-signed yet. On first run:
1. Click "More info"
2. Click "Run anyway"

This is safe — the app is open source and you can verify the code on GitHub.

### Windows Defender flags `funsync-backend.exe` as a virus (`Program:Win32/Wacapew.A!ml`)

This is a **known false positive** that affects almost every PyInstaller-built binary on Windows. The `!ml` suffix means it came from Defender's machine-learning heuristic, not from a real signature match. The model treats unsigned single-file Python bundles as suspicious because malware authors use similar packaging.

**What to do as a user:**
1. **Verify the source first.** If you downloaded FunSync from anywhere other than the official GitHub releases page (https://github.com/DaveMakesWaves/funsync-player/releases), delete it. Only files from there are vouched-for.
2. **Restore the file** from Defender quarantine: Windows Security → Virus & threat protection → Protection history → find the FunSync entry → Allow.
3. **Add the install folder as an exclusion** so Defender stops rescanning it: Windows Security → Virus & threat protection → Manage settings → Add or remove exclusions → Add an exclusion → Folder → pick `C:\Users\<you>\AppData\Local\Programs\funsync-player\` (or wherever you installed it).
4. **Report the false positive to Microsoft** (helps everyone): https://www.microsoft.com/en-us/wdsi/filesubmission — pick "Submit a file for malware analysis", attach `funsync-backend.exe`, and select "I believe this file should not be detected as malware."

**What we're doing about it:**
- Starting in **v0.7.x** the backend ships with UPX compression turned off — UPX is the biggest single trigger for Defender's ML model on PyInstaller binaries. Backend grows ~30MB but most reports indicate this alone resolves the detection.
- The only permanent fix is code-signing the binaries with an EV (Extended Validation) certificate. That's on the long-term roadmap; until then false positives are possible on every new release because each new binary has a different hash that Microsoft has to evaluate from scratch.

### Chrome / Edge blocks the installer download

Right after a new release, browsers sometimes block the setup exe outright ("This file may be dangerous") — the file has no download reputation yet because it's brand new and unsigned. To keep it anyway: open the browser's Downloads list, find the blocked item, and choose **Keep** (Edge: ⋯ → Keep → Show more → Keep anyway). Or use the **portable exe** from the same release — it typically doesn't trip the check. This clears on its own as the file builds reputation.

### Installer Fails (Symlink Error)
Enable Windows Developer Mode: Settings → For Developers → Developer Mode → On. Then retry install.

### Linux AppImage

- Mark the AppImage executable (`chmod +x funsync-player.AppImage`) before running.
- **AppImage won't launch** — older distros (Ubuntu < 22.04) need `libfuse2`: `sudo apt install libfuse2`. AppImage uses FUSE to mount its filesystem; without it you get an error about "appimagetool" or a cryptic exit code.
- **"Open log folder" / "Open GitHub Issue" doesn't open anything** — those rely on `xdg-utils` to invoke your default file manager / browser. Most desktop distros ship it; minimal / server-style installs may not. `sudo apt install xdg-utils` (or your distro's equivalent) fixes it.
- Don't run as root (no `sudo`, no `--no-sandbox`) — run as your normal user.

## Video Playback

### Video won't play
- Check the file format: MP4 (H.264/H.265), WebM, MKV, AVI, MOV are supported
- H.265/HEVC requires Windows codec pack on some systems
- **MKV files that won't play are remuxed automatically** (v0.8.0): if an `.mkv` has playable streams in a container the player can't read, FunSync losslessly repackages it to MP4 on the fly and plays that — you'll see a brief conversion toast the first time per file.
- **The decode error names the exact reason** (v0.8.0): messages like "H264 High 10 yuv422p not supported" mean the video's bit-depth/profile isn't decodable by the built-in player — re-encode to 8-bit H.264/HEVC yuv420p, or play a different copy. Since v0.10.0 a failure gives one message naming the right file, with the reason in main.log.
- **Sound but a black picture**: since v0.10.0 FunSync says so when a video's picture track cannot be decoded (HEVC 4:4:4, for example), instead of playing sound over black. Re-encode it, or play a different copy.
- Try a different video to isolate the issue

### Videos won't play on Linux with an NVIDIA card (black screen / decode error) — v0.8.1

Some NVIDIA + Linux driver combinations advertise broken VA-API hardware decoding, which makes files error in FunSync that play fine in VLC. Fix: **Settings → Playback → Video & performance → Hardware video decoding → off**, then restart the app — playback falls back to software decoding. (This group only appears on Linux.)

### No thumbnails or video info on a fresh install
Fixed in v0.10.0. Packaged builds looked for their bundled ffmpeg in the wrong folder, so thumbnails and video info only worked where ffmpeg was installed system-wide. The installer, portable exe and AppImage now find their own copy. Update if you are on an older version.

### Seek bar thumbnail shows wrong video
Restart the app — this occurs if thumbnails from the previous video weren't cleared.

### Controls don't auto-hide
Move the mouse, then stop. Controls hide after 1.5 seconds of no movement. If still visible, the cursor might be over the controls area.

## Library

### Videos not appearing
- Check that source folders are configured and switched on (Settings → Sources), and press **Recheck** if a drive was asleep
- New files: press the **Refresh library** button in the library header
- If on an external drive, wait 30 seconds for hot-plug detection
- A folder FunSync isn't allowed to read is skipped; since v0.10.0 the rest of the source still shows
- Check **Filters**: an active Match status, VR or Tags filter hides videos (the chips above the grid show what is active)

### Funscript not auto-matching
- Filenames must be similar (FunSync uses 98% token overlap threshold)
- Pair it by hand: the video's options (⋮) → **Script** → **Change…** (see [[Video Options]])
- **Filters → Match status → Unmatched** shows which videos lack scripts

### Search puts the wrong video first
Typing the exact filename should always put that video first. If it doesn't, check for stray characters in the query — separators (`._-[]()`) are normalised but Unicode whitespace isn't. Clearing and re-typing usually fixes it.

### Library shows "Loading..." forever
Check that the source folder path exists and is accessible. Disconnected external drives will show a toast notification.

### Two source folders show duplicate videos
FunSync dedupes overlapping sources by canonical path — same file won't appear twice in the library even if it's under two sources. If you see duplicates, check the paths are fully distinct (symlinks can confuse the dedupe). For real copies of the same video, see [[Find Duplicates]]; to hide same-named copies from view, **Settings → Appearance → Library → Hide duplicate names**.

### A category or playlist lost its videos while a drive was unplugged
Fixed in v0.10.0 for categories (v0.9.0 for playlists): videos on an offline drive stay, greyed out, and only the remove button takes one out. If it happened on an older version, the videos are likely recoverable from an automatic snapshot (see *Manual script pairings disappeared after a drive or NAS went offline* under General, below).

## Device Connection

### Handy not connecting
- Verify connection key is correct (found at handyfeeling.com)
- Ensure The Handy is powered on and connected to WiFi
- Check internet connection (Handy uses cloud API)

### Handy shows connected via WiFi AND appears as a new Bluetooth device in Intiface
This used to linger — the WiFi path stayed "connected" after you switched the device to BT mode. FunSync now polls the handyfeeling cloud every 10 seconds and clears the WiFi connection within ~10s of the switch. If you see both for longer than that, check your internet connection (the poll itself needs cloud access).

### Handy not moving / wrong stroke length
- Open Devices → Handy tab, verify stroke range sliders
- Stroke zone is applied on connect — if changed after connecting, it may need reconnect
- Try **Re-sync Time**, or **Reconnect**
- At a playback speed other than 1×, the Handy stopped from v0.8.0 to v0.9.2. Fixed in v0.10.0
- On firmware 4 (and the Handy 2), direct moves pushed the slider against its top end stop before v0.10.0

### Handy keeps moving after pause, or sync feels later after pressing Apply
- **Pause:** fixed in v0.10.0. A pause on a slow cloud link could queue behind other requests and let the Handy stroke on for up to 13 seconds. It now goes straight through. If it still happens, report it with a log.
- **Apply in Devices → Sync:** v0.9.2 had the Handy's offset direction backwards (on the Handy, a positive offset is earlier), so its suggestion made the Handy later. If you pressed Apply in v0.9.2, press it again in v0.10.0.

### Handy shows "Connected, responding slowly" or "Connected, not responding"
The Handy is controlled through the handyfeeling cloud, and these mean the cloud link is slow or not answering. Check your internet connection and the Handy's WiFi. A stop that fails tells you, so you know the device may still be moving.

### Buttplug.io "Connection failed"
- Ensure Intiface Central is running on your PC
- Check the port matches (default: 12345)
- If Intiface was restarted, click Connect again in FunSync
- Auto-reconnect tries three times (after 2, 4 and 8 seconds) — if Intiface is still unavailable, reconnect manually

### Device connected but nothing happens
- Click the "Test" button on the device card to verify commands are reaching it. On v0.9.1+ the test reports a failure when the command is rejected; **on earlier versions it always claimed success**, so a passing test there proved nothing
- On a fuck machine, the v0.9.1 test ramps hard enough to actually turn the flywheel. Earlier versions sent a level below the stiction point, so a perfectly working machine tested silent
- Check the Source dropdown — ensure it's set to "Main / Stroke (L0)" (not a specific axis with no data)
- Verify a funscript is loaded (heatmap visible on seek bar)
- Check the command activity LED (nav bar) — it should pulse during playback

### Vibration or e-stim intensity does not match the script's speed
Fixed in v0.9.1. Intensity in **Speed** and **Intensity** modes was derived from how densely the script was written rather than how fast it actually moved, so the same motion could read as 7% or 21% depending on the scripter's style, and thinly-scripted sections could fall low enough to stop a machine while the script was still going. Position mode was never affected. Update and re-test.

### E-stim intensity too low/high
- Check the **Safety Cap** slider in the device card (default 70%)
- Disable **Ramp-up (2s)** for immediate full intensity on play
- The Safety Cap is per-device — check the right device's settings

### TCode port not found
- Click ↻ next to the port list in the TCode tab
- Ensure the device is connected via USB (or use the UDP or WebSocket transport for a wireless setup)
- Check Device Manager for the COM port number
- Try a different USB cable (some are charge-only)
- A failed connect says why (port not found, busy or access denied): close any other program using the port

### T-Code axes stay off-centre
Since v0.10.0, axes a multi-axis video moved ease back to centre on the next video. To park everything by hand, use **Go home** on the TCode tab: it pauses the video and slowly brings every axis to the middle of its range.

### Custom routing: wrong device gets the script
- Open the video's options (⋮) → **Script** → **Change…** → **Custom Routing**
- Re-save the routes. Each route stores the device's stable Intiface index + name. Re-saving picks up the current index.
- Look for `[CustomRouting]` messages in the log (Settings → Help → Open log folder) — they show which devices matched by index vs name.

## VR

### "Backend not running" in the VR window
The Python backend failed to start. Common causes:
- Port 5123 is in use by another process
- Old `funsync-backend.exe` in `backend-dist/` is running — kill it in Task Manager
- Restart the app

### Can't connect to HereSphere from Quest
- Enable "Timestamp Server" in HereSphere settings, and press the auto-find button next to its IP field
- A video MUST be playing (port only opens during playback)
- Ensure PC and Quest are on the same WiFi (not guest network)
- Check Windows Firewall for port 23554 block

### VR drops after the headset sleeps
Fixed in v0.10.0: the link comes back on its own after HereSphere is put in the background or the headset sleeps, and a long pause no longer drops it. See [[VR Support]].

### VR sync feels laggy or too early
- Adjust the Offset slider to -200 to -400ms (negative = send commands early)
- The VR timestamp server updates once per second — some lag is inherent
- Ensure WiFi is stable (Quest ping should be <50ms)
- **Don't double-compensate** — the VR offset stacks on top of each device's own offset. The Sync tab shows the total effective value per-device when VR is active.

### Videos not showing in headset
- Verify the server URL is correct (shown in the VR window)
- Ensure source folders have videos
- Try refreshing the server list in HereSphere

## Web Remote

### Phone can't reach the URL
- PC and phone must be on the same WiFi (not a guest network)
- On Windows, ensure port 5123 inbound is allowed through the firewall
- Use the address (or QR code) shown in FunSync's Web Remote window

### "Web Remote took over from VR Companion" (or vice versa)
One external source was driving devices when the other connected. FunSync uses "last wins" — the earlier source was disconnected so devices stay bound to one source at a time. Reconnect the losing side manually to reverse.

### Phone library works but nothing plays on desktop
- Devices need to be connected on the desktop before the phone can drive them
- Check the session card bottom-right of the desktop — the green device pills indicate what's receiving commands

## Script Editor

### Editor won't open
Press E key or click the editor toggle button. The editor needs a video loaded.

### Actions not saving
- Check that a file path exists (first save requires Save As dialog)
- Enable the Autosave checkbox for automatic saving
- Manual save: Ctrl+S

### Undo not working
- Undo history is per-script and resets when loading a new video
- Maximum 100 undo steps
- Switch between scripts: undo history is cached and restored

### Edits lost or saved to the wrong file
Fixed in v0.10.0. Closing, quitting, reloading, updating, Import / Restore and opening another video now ask **Save / Don't save / Cancel** when the editor has unsaved changes. Saving an associated script writes to that script, not to the video's own same-name `.funscript`, and saving after picking a script in the editor's list keeps its metadata and bookmarks. See [[Script Editor#saving]].

## Stash

See [[Stash]] for setup. Its messages say what is wrong, for example:
- *Can't reach Stash at …* — Stash is not running, or the address is wrong.
- *This Stash has a password. Paste its API key* — in Stash: Settings → Security → API Key.
- *This Stash (…) is too old* — FunSync needs Stash v0.27.0 or newer.
- *This computer does not trust Stash's https certificate* — check the address; for your own server with a self-signed certificate, compare the fingerprint and use **Trust this certificate**.

A sync that is cancelled or stops early never removes anything.

## Global hotkeys

- A hotkey that reads *Not active: the system or another app already uses …* is taken: pick a different one.
- FunSync refuses keys other apps rely on (copy, paste, undo, save, Alt+F4…) and keys without enough modifiers. See [[Keyboard Shortcuts#global-hotkeys]] for what it accepts.
- On Linux under Wayland, global hotkeys are untested and may not work while FunSync is in the background.

## Sharing your log

A log is the fastest route to a fix, and Dave asks for one in #bug-reports on Discord. Get it from **Settings → Help → Open log folder**, then take **main.log**.

**What is in it.** The log records the file paths and names of videos you have opened. Your connection keys, tokens and login cookies are masked on every line, but filenames are not.

**If you would rather not share those:** Settings → **Security** → **Hide file names in logs** (v0.9.2). It replaces video, script and subtitle names with `[hidden]`, while keeping the folder and the file type, so the log still shows which drive a file was on and whether it was an MKV or an MP4. It is **off by default** and takes effect immediately, no restart. Since v0.10.0 it also hides the names already in the log, and they do not come back if you turn it off again. Turn it on, reproduce the problem, then grab the log.

You can also just DM the log rather than posting it publicly.

## General

### A backend warning banner that will not go away
Two different causes, both addressed in v0.9.1.

**During a large scan.** The backend used to go silent for up to 25 seconds while registering a big library, and FunSync took that silence to mean it had died. It was busy, not dead. Registration now runs off the main loop, so it keeps answering while it works, and a scan no longer spawns one operating system thread per video.

**On a packaged build.** If the bundled backend was missing, the app quietly fell back to the developer setup and tried to launch Python, which nobody who installed normally has. The result was a permanent banner you could not act on. It now identifies the real problem and tells you what to do — usually reinstall, or check whether antivirus quarantined `funsync-backend.exe` (see the Windows Defender entry above).

The banner was also reworded so it stops reading like an instruction to rescan, and dismissing it now sticks rather than reappearing on the next health check.

### App slow to start
Normal — the splash screen shows while the backend starts and library loads. First launch is slower as thumbnails generate.

### High memory usage
Large libraries with many thumbnails can use significant memory. The thumbnail cache is in-memory. Restart the app to clear it.

### Settings lost after update
Settings are stored in `%APPDATA%/funsync-player/config.json` (Linux: `~/.config/funsync-player/`) — this survives updates. If lost, check if the file still exists. Automatic snapshots are kept too (Settings → Data → **Restore From Backup…**), and **Export Backup File** gives you a portable copy.

### Importing a backup file
**Settings → Data → Import Backup File** adds the file's playlists, categories and associations to yours (a playlist you already have is kept as it is), and its settings replace your current ones. Keys and logins you already have on this PC are kept. Your current state is saved as a snapshot first, so **Restore From Backup…** can undo it, and the app relaunches to load the result. Fixed in v0.10.0: imports used to leave out playlists and categories, and a damaged backup file could wipe the library. Exports include custom thumbnails.

### TEMP folder filling up
Before v0.10.0 every packaged session left a ~25 MB folder in your TEMP folder. New sessions no longer do; folders left by older versions are not removed, so you can delete them yourself with FunSync closed.

### External drive associations broken
If a drive mounts with a different letter, FunSync auto-migrates associations by filename. This should be seamless. If not, pair it again from the video's options (⋮) → **Script** → **Change…**, or use **Locate** if it says *Script not found*.

### Manual script pairings disappeared after a drive or NAS went offline
**Fixed in v0.9.1**, and recoverable if it already happened to you.

On versions before v0.9.1, an unreachable source looked the same as one whose files had genuinely been deleted, so the library would clear the "missing" pairings. A sleeping NAS, or a drive slow to mount at startup, could therefore wipe manual funscript associations in bulk.

From v0.9.1 nothing is removed unless the location is reachable **and** confirms the file is gone, and if the check errors it leaves everything alone.

**To recover:** FunSync writes dated snapshots of your data automatically, and they are never modified after they are written. Close FunSync first (it rewrites its config file wholesale on exit, which can overwrite a restore), then ask on the [thread](https://discuss.eroscripts.com/t/309393) or Discord and Dave will walk you through picking the right snapshot. Do not keep scanning in the hope it fixes itself — the pairings are in the snapshot, not on the drive.

### Update downloaded but not installed
The auto-updater now requires an explicit "Restart Now" click to install. Closing the app without clicking keeps the download cached — next launch re-offers the install.
