# Player

The video player is the core of FunSync — custom controls, heatmap seek bar, device sync, and more.

## Controls

- **Play/Pause**: Space or K key, center overlay click
- **Seek bar**: Click to seek, hover for thumbnail preview
- **Volume**: Up/Down arrows, click volume icon to mute
- **Fullscreen**: F key, F11, or double-click video
- **Replay**: When video ends, play button becomes a replay icon — click or press Space to restart

Controls auto-hide after 1.5 seconds of mouse inactivity during playback.

## Heatmap

The progress bar shows a color-coded heatmap of the funscript when loaded:
- **Blue**: slow movements
- **Green/Yellow**: medium speed
- **Red**: fast movements

The heatmap is visible before first play (preview mode) and on seek bar hover. Hidden during active playback to keep the UI clean.

## Thumbnail Preview

Hover over the seek bar to see a live thumbnail preview of the video at that position. Uses a separate video decoder element with 150ms throttle to avoid playback stuttering.

## Subtitles

- Drag-and-drop `.srt` or `.vtt` files onto the player
- Or associate via library kebab menu
- SRT files auto-converted to WebVTT for HTML5 compatibility
- Subtitle badge (orange captions icon) appears when subtitles are loaded

## A-B Loop

1. Press **A** to set loop start point
2. Press **B** to set loop end point
3. Video loops between A and B continuously
4. Press **Escape** to clear the loop

## Funscript Badge

Shows in the player controls when a funscript is loaded:
- Hover for tooltip showing filename, action count, duration
- With multi-axis: lists all axes and their scripts
- With custom routing: shows all device→script assignments (★ marks main)

## Variant Selector

Appears next to the funscript badge when multiple script versions exist:
- Click to open dropdown of available variants
- V key cycles forward, Shift+V backward
- "Manage variations..." for rename/delete

## Device Simulator

Press **D** to toggle the device simulator overlay — a real-time vertical bar showing:
- Current stroke position (0-100)
- Speed indicator
- Visual representation of what the device is doing

Useful for verifying sync without a physical device connected.

## Aspect Ratio

Press **R** to cycle through aspect ratio modes (fit, fill, stretch, etc.).

## VR Flatten (watch VR on a flat screen)

Press **Shift+R** to crop a side-by-side or top/bottom VR video down to a single eye and scale it back to the full player. Useful when you want to watch a VR-encoded file on your monitor without a headset.

State cycles **Off → Left/Top eye → Right/Bottom eye → Off** and the choice is remembered per-video — reopen the same file later and it restores automatically.

- Stereo packing is detected from the filename (`_LR`, `_180x180_3dh`, `_TB`, etc.). If nothing is detected, a toast says **"No VR stereo packing detected on this video"** and nothing changes.
- Fisheye / equirect / MKX / RF52 / EAC files are deliberately skipped — flattening those needs 3D unprojection, not just a crop, so the shortcut is a no-op on them.
- Implementation is a CSS transform on the video element, so there's no decoder cost — toggling is instant and doesn't affect playback.

## Screenshot

Press **S** to capture the current frame as an image.

## Info Overlay

Press **I** to toggle the info overlay showing video metadata (resolution, codec, etc.).

## Up Next (autoplay countdown)

When a video reaches its trailing edge (the last action, or end-of-file if there's no funscript), an **Up Next** card slides in showing the next video in the queue plus a countdown.

- **Auto** mode (default): the countdown ticks down (default 10 s), then auto-plays the next.
- **Off**: card never appears.

Configure in Settings → Playback → **Up Next**. Mode + countdown duration are independent. The next-video selection respects the current playlist / category / collection context, so playing from a playlist queues the next playlist entry; playing from "All Videos" queues the next library video.

## Backend status

If the Python backend dies mid-session (crash, OOM, killed externally), a banner appears at the top of the window: **"Backend not responding"** with **Restart Backend** + **View Logs** buttons. The poll runs every 5 seconds. Most features survive — playback continues — but thumbnails / metadata / VR server stop working until the backend is back.
