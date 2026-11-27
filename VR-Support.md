# VR Support

FunSync supports VR in two parts: a **content server** that streams your library to HereSphere on your Quest, and **device sync**, which follows HereSphere's playback position so every device connected to your PC moves with the video. Device sync works on Quest standalone, Quest Link and PCVR.

Both are set up in the **VR** window: click **VR** in the nav bar. It has a built-in **Setup guide** (its toggle button) with the same steps as below.

> **Watching VR on a flat monitor?** See the [[Player]] page's **VR Flatten** and **VR Format panel** sections — the panel handles per-video projection override (planar SBS/TB plus enabled spherical projections equirect-180 and fisheye-180) with FOV slider, drag-to-pan, and apply-to-folder. The flat-screen path doesn't need a headset at all.

## Library Streaming (Quest Standalone)

FunSync serves your video library directly to HereSphere on your Quest headset over WiFi. No file transfers needed.

### One-Time Setup

1. Open FunSync on your PC
2. Click **VR** in the nav bar
3. Copy the **HereSphere URL** shown (e.g. `http://192.168.1.119:5123/heresphere`)
4. On your Quest, open HereSphere
5. **Type the URL into HereSphere's URL bar** at the top of the home screen and press Enter — the FunSync library page loads
6. *Optional:* bookmark / favourite the page so you don't have to retype next launch

> **Note:** there's no separate "External Server" option in HereSphere settings — the URL bar at the top of the HereSphere home screen *is* the entry point. If you don't see it, tap the address area to bring up the keyboard.

### Every Session

1. Open FunSync on PC (the server starts automatically with the app)
2. Put on headset, open HereSphere
3. Browse your library, pick a video, play
4. Devices auto-sync — no manual steps on PC

### Features

- **Full library browsing** from inside the headset, in a sensible order, with its whole metadata sent in one request (v0.10.0)
- **Video streaming** with HTTP Range requests (seeking works)
- **Funscripts auto-served** alongside videos
- **Thumbnails** generated server-side; audio files show the app logo with their title instead of a black tile
- **VR format detection** from filenames (_180_sbs, _360, _MKX200, etc.)
- **Smart grouping**: "🥽 VR Videos" and "With Funscript" at the top
- **Chapter markers** every 5 minutes for quick navigation
- **Filters**: append `?filter=vr`, `?filter=flat` or `?filter=scripted` to the URL
- Category, playlist and VR / Flat changes you make on the desktop reach the headset straight away (v0.10.0)

## Device Sync

When you pick a video in HereSphere, FunSync automatically:
1. Detects the Quest's IP from the HTTP request
2. Connects to HereSphere's timestamp server
3. Reads the playback position and syncs ALL connected devices

This means Bluetooth devices (via Buttplug.io on your PC) work with a Quest: the headset never touches Bluetooth.

### Setting up HereSphere's timestamp server

1. In HereSphere, open **Settings > Timestamp Server**.
2. **Enable the timestamp server**. It is required for FunSync to drive anything other than a Handy.
3. Check that the **IP field** shows your Quest's current IP. If it is blank or stale (for example, your Quest got a new IP since you set this up), press the auto-find button next to it.
4. FunSync auto-detects your Quest and connects when you open a video in HereSphere.

### The Device Sync section

- **HereSphere host (Quest IP)** and **Connect** / **Disconnect**, for connecting by hand. FunSync remembers the host and reconnects to it on the next launch. If the IP is on a different network from your PC, it warns you.
- **Status**: *Connected — receiving timestamps*, or *Waiting for HereSphere to send timestamps* (connected, but HereSphere isn't sending; check that Timestamp Server is on), or *Failed*.
- **Offset (all videos)**: -1000 to +1000 ms (see [VR Offset](#vr-offset)).
- **This video**: an offset for the video that is playing in the headset only (v0.10.0), the same per-video offset as Devices → Sync → This video.

**Reconnects on its own** (v0.10.0): after HereSphere is put in the background or the headset sleeps, the link comes back by itself. A long pause no longer drops it, and a failed connect no longer breaks the next one.

### PCVR

HereSphere on your PC (through SteamVR, Virtual Desktop, Quest Link and so on) works the same way: turn on its Timestamp Server and connect with host `127.0.0.1`.

FunSync's device sync follows HereSphere's timestamp server only. The VR window no longer offers DeoVR, because FunSync's sync did not work with DeoVR's timestamps.

### Requirements

- PC and Quest on the same WiFi network, with no VPN in the way
- HereSphere with **Timestamp Server** enabled
- Sufficient WiFi bandwidth (WiFi 5 or 6 recommended for high-bitrate VR files)

## VR Offset

The **Offset (all videos)** slider (-1000 ms to +1000 ms) in the VR window compensates for the latency chain:
- VR player position update: ~500ms average
- Device command transmission: 50-150ms (Handy)
- Mechanical movement: 50-200ms

**Recommendation:** Set to -200 to -400ms (negative = send commands early). Adjust until devices feel in sync with the video.

It stacks on top of each device's own offset. The Devices panel's **Sync** tab shows the combined effective value per device while VR is driving playback. See [[Device Setup#offset--sync-panel]].

## Phone and headset

Only one phone or VR headset drives your devices at a time; connecting one takes over from the other (see [[Session Card]]). When a headset session ends, the PC's own video goes back to its own script and axes (v0.10.0).

## New in v0.11.0

- **Flat view on the phone:** the [[Web Remote]] can play a VR video flat, without a headset. Drag to look around, pinch to zoom.
- **Zoom without Ctrl** on the desktop: = and - (and the numpad's + and -), or keys you pick in Settings → Keyboard → VR zoom keys. See [[Player]].
- **Fisheye 180 fixed:** fisheye videos were drawn upside down and mirrored. They are the right way up now, and the update switched off a Rotate 180° set on a fisheye video to get around it.

## Troubleshooting

The VR window's **Setup guide** has these too.

**"Backend not running" in the VR window:**
The Python backend needs to be running. Restart the app. If using dev mode, ensure no old backend process is on port 5123.

**"VR companion can't reach HereSphere's timestamp server", or only the Handy moves while other devices stay silent:**
- Press the **auto-find button next to the IP field** in HereSphere's Timestamp Server settings, to capture your Quest's current IP
- Toggle the timestamp server **off and back on** to clear a stuck state
- As a last resort, type the Quest's IP and port **23554** into the fields by hand
- Check the firewall isn't blocking TCP on port 23554

**Nav-bar VR icon yellow / status reads "Waiting":**
FunSync is connected, but HereSphere isn't sending timestamp packets. Make sure Timestamp Server is on, and that a video is playing.

**Videos not showing in headset:**
- Ensure FunSync has source folders configured with videos
- Check the URL is correct (use the one shown in the VR window)
- Both devices must be on the same WiFi network, and a VPN must be off

**Video looks wrong in the headset:**
Adjust the projection mode in HereSphere (SBS, fisheye, etc.).

**Buffering/stuttering:**
- High-bitrate VR files (8K, 60+ Mbps) need WiFi 5 or WiFi 6
- Connect PC via ethernet to reduce WiFi congestion
- Try lower-resolution encodes

## Known limits (v0.10.0)

- HereSphere has not yet been seen sorting and filtering from the new one-request library data in a headset.
- [[Stash]] Groups are not in HereSphere yet.
