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

## Screenshot

Press **S** to capture the current frame as an image.

## Info Overlay

Press **I** to toggle the info overlay showing video metadata (resolution, codec, etc.).
