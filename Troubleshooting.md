# Troubleshooting

## Installation

### Windows SmartScreen Warning
FunSync is not code-signed yet. On first run:
1. Click "More info"
2. Click "Run anyway"

This is safe — the app is open source and you can verify the code on GitHub.

### Installer Fails (Symlink Error)
Enable Windows Developer Mode: Settings → For Developers → Developer Mode → On. Then retry install.

## Video Playback

### Video won't play
- Check the file format: MP4 (H.264/H.265), WebM, MKV, AVI, MOV are supported
- H.265/HEVC requires Windows codec pack on some systems
- Try a different video to isolate the issue

### Seek bar thumbnail shows wrong video
Restart the app — this occurs if thumbnails from the previous video weren't cleared.

### Controls don't auto-hide
Move the mouse, then stop. Controls hide after 1.5 seconds of no movement. If still visible, the cursor might be over the controls area.

## Library

### Videos not appearing
- Check that source folders are configured (Settings → Sources)
- The library caches scan results — restart the app to pick up new files
- If on an external drive, wait 30 seconds for hot-plug detection

### Funscript not auto-matching
- Filenames must be similar (FunSync uses 98% token overlap threshold)
- Use kebab menu → "Associate Funscript" for manual pairing
- Check the "Unmatched" tab to see which videos lack scripts

### Library shows "Loading..." forever
Check that the source folder path exists and is accessible. Disconnected external drives will show a toast notification.

## Device Connection

### Handy not connecting
- Verify connection key is correct (found at handyfeeling.com)
- Ensure The Handy is powered on and connected to WiFi
- Check internet connection (Handy uses cloud API)

### Handy not moving / wrong stroke length
- Open Devices → Handy tab, verify stroke range sliders
- Stroke zone is applied on connect — if changed after connecting, it may need reconnect
- Try the re-sync button

### Buttplug.io "Connection failed"
- Ensure Intiface Central is running on your PC
- Check the port matches (default: 12345)
- If Intiface was restarted, click Connect again in FunSync

### Device connected but nothing happens
- Click the "Test" button on the device card to verify commands are reaching it
- Check the Source dropdown — ensure it's set to "Main Script" (not a specific axis with no data)
- Verify a funscript is loaded (heatmap visible on seek bar)
- Check the command activity LED (nav bar) — it should pulse during playback

### E-stim intensity too low/high
- Check Max Intensity slider in the device card (default 70%)
- Disable Ramp-up for immediate full intensity on play
- The safety cap is per-device — check the right device's settings

### TCode port not found
- Click Refresh in the TCode tab
- Ensure the device is connected via USB
- Check Device Manager for the COM port number
- Try a different USB cable (some are charge-only)

## VR

### "Backend not running" in VR tab
The Python backend failed to start. Common causes:
- Port 5123 is in use by another process
- Old `funsync-backend.exe` in `backend-dist/` is running — kill it in Task Manager
- Restart the app

### Can't connect to HereSphere from Quest
- Enable "Timestamp Server" in HereSphere settings
- A video MUST be playing (port only opens during playback)
- Ensure PC and Quest are on the same WiFi (not guest network)
- Check Windows Firewall for port 23554 block

### VR sync feels laggy
- Adjust the Offset slider to -200 to -400ms (negative = send commands early)
- The VR timestamp server updates once per second — some lag is inherent
- Ensure WiFi is stable (Quest ping should be <50ms)

### Videos not showing in headset
- Verify the server URL is correct (shown in VR tab)
- Ensure source folders have videos
- Try refreshing the server list in HereSphere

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

## General

### App slow to start
Normal — the splash screen shows while the backend starts and library loads. First launch is slower as thumbnails generate.

### High memory usage
Large libraries with many thumbnails can use significant memory. The thumbnail cache is in-memory. Restart the app to clear it.

### Settings lost after update
Settings are stored in `%APPDATA%/funsync-player/config.json` — this survives updates. If lost, check if the file still exists. Use the Export Backup feature regularly.

### External drive associations broken
If a drive mounts with a different letter, FunSync auto-migrates associations by filename. This should be seamless. If not, manually re-associate via the kebab menu.
