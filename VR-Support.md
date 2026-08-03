# VR Support

FunSync supports VR playback through two modes: a **content server** (for Quest standalone) and a **companion bridge** (for PCVR).

> **Watching VR on a flat monitor?** See the [[Player]] page's **VR Flatten** and **VR Format panel** sections — the panel handles per-video projection override (planar SBS/TB plus enabled spherical projections equirect-180 and fisheye-180) with FOV slider, drag-to-pan, and apply-to-folder. The Player-tab path doesn't need a headset at all.

## VR Content Server (Quest Standalone)

FunSync serves your video library directly to HereSphere or DeoVR on your Quest headset over WiFi. No file transfers needed.

### One-Time Setup

1. Open FunSync on your PC
2. Click Devices → **VR** tab
3. Copy the URL shown (e.g. `http://192.168.1.119:5123/heresphere`)
4. On your Quest, open HereSphere
5. **Type the URL into HereSphere's URL bar** at the top of the home screen and press Enter — the FunSync library page loads
6. *Optional:* bookmark / favourite the page so you don't have to retype next launch

> **Note:** there's no separate "External Server" option in HereSphere settings — the URL bar at the top of the HereSphere home screen *is* the entry point. If you don't see it, tap the address area to bring up the keyboard.

### Every Session

1. Open FunSync on PC (server starts automatically with the app)
2. Put on headset, open HereSphere
3. Browse your library, pick a video, play
4. Devices auto-sync — no manual steps on PC

### Features

- **Full library browsing** from inside the headset
- **Video streaming** with HTTP Range requests (seeking works)
- **Funscripts auto-served** alongside videos
- **Thumbnails** generated server-side
- **VR format detection** from filenames (_180_sbs, _360, _MKX200, etc.)
- **Smart grouping**: "🥽 VR Videos" and "🎮 With Funscript" at the top
- **Chapter markers** every 5 minutes for quick navigation
- **Filters**: append `?filter=vr` or `?filter=scripted` to the URL

### Device Sync

When you pick a video in HereSphere, FunSync automatically:
1. Detects the Quest's IP from the HTTP request
2. Connects the companion bridge to HereSphere's timestamp server
3. Reads playback position and syncs ALL connected devices

This means Bluetooth devices (via Buttplug.io on PC) work with Quest — the headset never touches Bluetooth.

### Requirements

- PC and Quest on the same WiFi network
- HereSphere with "Timestamp Server" enabled (Settings → Timestamp Server → On)
- Sufficient WiFi bandwidth (WiFi 5 or 6 recommended for high-bitrate VR files)

## PCVR Companion Bridge

For DeoVR or HereSphere running on your Windows PC (via SteamVR, Virtual Desktop, etc.).

### Setup

1. Open DeoVR/HereSphere on PC
2. Enable Remote Control (DeoVR: Settings → Remote Control; HereSphere: Settings → Timestamp Server)
3. In FunSync VR tab → PCVR Companion section
4. Select player (DeoVR/HereSphere), host = `127.0.0.1`
5. Click Connect

### How It Works

- FunSync connects to the VR player's TCP API (port 23554)
- Reads playback position (~1 update per second, interpolated between updates)
- Matches the playing video to your library
- Loads the funscript and syncs all devices
- Auto-reconnects if connection drops

## VR Offset

The **Offset slider** (-500ms to +500ms) in the VR tab compensates for the latency chain:
- VR player position update: ~500ms average
- Device command transmission: 50-150ms (Handy)
- Mechanical movement: 50-200ms

**Recommendation:** Set to -200 to -400ms (negative = send commands early). Adjust until devices feel in sync with the video.

## DeoVR vs HereSphere

| | DeoVR | HereSphere |
|---|---|---|
| Server support | `/deovr` endpoint | `/heresphere` endpoint |
| Timestamp server | "Remote Control" setting | "Timestamp Server" setting |
| Funscript loading | Via `fleshlight` field | Via `scripts` field |
| Device sync (built-in) | Handy only | Handy + Keon (PCVR) |
| Device sync (FunSync) | All devices | All devices |
| Free | Yes | Yes (SideQuest/itch.io) |
| Recommendation | Good for streaming | Better for local + device sync |

## Troubleshooting

**"Backend not running" in VR tab:**
The Python backend needs to be running. Restart the app. If using dev mode, ensure no old backend process is on port 5123.

**Can't connect companion bridge:**
- Ensure the VR player is open AND a video is playing (port 23554 only listens during playback)
- For HereSphere: enable "Timestamp Server" in settings
- For DeoVR: enable BOTH "Remote Control" AND "Haptics" in developer settings
- Check firewall isn't blocking outbound TCP on port 23554

**Videos not showing in headset:**
- Ensure FunSync has source folders configured with videos
- Check the URL is correct (use the one shown in the VR tab)
- Both devices must be on the same WiFi network

**Buffering/stuttering:**
- High-bitrate VR files (8K, 60+ Mbps) need WiFi 5 or WiFi 6
- Connect PC via ethernet to reduce WiFi congestion
- Try lower-resolution encodes
