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

## Chapters & Bookmarks

If a funscript carries chapter or bookmark metadata (as many scripters embed), FunSync surfaces it on the seek bar: chapter segments with hover tooltips showing their names, click to jump. Bookmarks appear as markers and also show as lines in the [[Script Editor]]. No configuration — it appears automatically when the loaded script has the metadata.

## Pop-out & Mini Player

The player can detach into its own window (browse the library while it plays on another monitor), and leaving the player view mid-playback docks the video into a corner mini player instead of stopping. Both on their own page: [[Pop-out and Mini Player]].

## Orgasm Switch

Hold **X** to swap all connected devices onto a looping finisher script, release to snap back — see [[Orgasm Switch]] for setup and the press-to-finish mode.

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

**v0.9.2:** it now shows what is actually being *played*, not what the script says. It previously drew the authored script, so during a gap it slid flatly down while your devices were stroking [[Gap Filler]] patterns, and during an [[Orgasm Switch]] finisher — which runs on its own clock — it showed nothing meaningful at all. Restyled after OpenFunscripter in FunSync's colours, with an opacity slider in **Settings → Playback** (default 80%).

It still shows *raw* positions, untransformed by per-device settings: range, floor/ceiling, invert and Safety Cap all differ per device, so with several connected there is no single honest value to draw.

## Aspect Ratio

Press **R** to cycle through aspect ratio modes (fit, fill, stretch, etc.).

## Playback Speed

Three ways to change it:

- **Keyboard:** `<` (Shift+,) step down · `>` (Shift+.) step up
- **Overflow menu** (`⋮` in the player controls) → **Playback speed** — the menu item shows the current rate inline, and clicking it opens the preset list
- **Speed chip** — when you're not at 1×, a small `1.5×` (etc.) chip appears in the badge cluster next to the funscript/subtitle badges. Click it to open the same preset list, or to drop back to 1×

Presets: `0.25× · 0.5× · 0.75× · 1× · 1.25× · 1.5× · 1.75× · 2×`

The chip is **hidden at 1×** so the controls bar stays clean during normal-speed playback. It only surfaces when you're in a non-default state — that's how you can tell at a glance whether you're at normal speed without scanning a permanent indicator.

Speed resets to 1× whenever you load a new video, and audio is pitch-corrected automatically by the browser.

**Device sync at non-1× speeds:** The Handy switches from HSSP (cloud-scheduled) to HDSP (polled per-tick) automatically — the cloud schedules HSSP at 1.0× regardless of your video, so polled mode is the only way to follow rate changes. Buttplug.io, TCode and Autoblow devices follow the rate natively. Funscript timing stays matched at every rate: the engine reads `video.currentTime` rather than wall-clock time.

## VR Flatten (watch VR on a flat screen)

Press **Shift+R** to crop a side-by-side or top/bottom VR video down to a single eye and scale it back to the full player. Useful when you want to watch a VR-encoded file on your monitor without a headset.

State cycles **Off → Left/Top eye → Right/Bottom eye → Off** and the choice is remembered per-video — reopen the same file later and it restores automatically.

- Stereo packing is detected from the filename (`_LR`, `_180x180_3dh`, `_TB`, etc.). If nothing is detected, a toast says **"No VR stereo packing detected on this video"** and nothing changes.
- Fisheye / equirect / MKX / RF52 / EAC files are deliberately skipped — flattening those needs 3D unprojection, not just a crop, so the quick toggle is a no-op on them (a WebGL pipeline for these is queued as Phase 2).
- Implementation is a CSS transform on the video element, so there's no decoder cost — toggling is instant and doesn't affect playback.

### VR Format panel (manual override)

When auto-detection misses, open the **VR Format** panel:
- **Player overflow** (`⋮` in the player controls) → **VR Format…** *(only shown for VR-detected videos)*
- **Library kebab** (`⋮` on a library card) → **VR Format…**

The panel lets you set per-video:
- **Projection** — pick from Flat (not VR), the four planar stereo packings (SBS half/full, TB half/full), or the disabled "Coming soon" spherical entries (fisheye / equirect / MKX / RF52 / EAC — Phase 2).
- **Eye** — Left/Right (SBS) or Top/Bottom (TB).
- **Zoom** — 1.0×–4.0× uniform magnification, the same value as the Ctrl+scroll / pinch gesture below. Move the slider and the video zooms; zoom with the gesture and the slider follows. (Before v0.9.2 this slider drove a one-axis packing correction, so raising it stretched the picture sideways instead of magnifying it. Any value you had set is preserved and still applied, it just no longer has a control.)
- **Reset to auto** — clears the per-video entry; auto-detection takes over again.
- **Apply to all in folder** — copies the current configuration to every other video in the same folder. Non-recursive. Shows a confirmation with the count and how many existing per-video settings will be overwritten.

When you change anything in the panel, the current video updates live. Settings persist across app restarts. The lightweight **Mark as VR / Mark as Flat** kebab toggle still exists for users who only want to fix the library filter; the VR Format panel takes precedence when both are set.

### Zooming a VR video (v0.9.2)

Watching VR on a flat screen usually means you want a closer look. Zoom works directly on the video:

- **Ctrl+scroll**, or **pinch on a trackpad** — these are the same thing to the app, so either works with no setup
- **Ctrl+=** and **Ctrl+-** if you would rather use the keyboard
- **Ctrl+0** resets

On a **flattened** video (SBS/TB) this magnifies uniformly and you can **drag to pan** once zoomed in. Panning is limited so the picture can never be dragged out of frame, and zooming back out recentres it for you.

On a **spherical** video (equirect / fisheye) zoom narrows the field of view instead, which is the correct way to zoom a projected sphere, and dragging already pans the view.

The zoom is saved per video, so a file reopens where you left it, and it stays in sync with the Zoom slider in the VR Format panel.

### Looks-like-VR hint

If you load a video whose filename has no recognised VR tag but whose aspect ratio suggests VR (≥3.5:1 for SBS, ≥1.9:1 for mono), a one-time toast nudges you to set the format from the player menu. Per-session, per-video — it won't pester you on the same file twice.

### Spherical projections (equirect / fisheye VR180)

The VR Format panel now ships **equirect-180** and **fisheye-180** as enabled projections. Selecting one switches the player from the CSS-crop pipeline to a WebGL renderer that unprojects the source frame onto a flat viewport — the same approach desktop VR viewers (DeoVR, SkyBox, HereSphere) use.

When a spherical projection is active you get extra controls:

- **FOV slider** (60°–120°, default 90°) — wider FOV shows more of the scene at once but distorts the centre; narrower zooms in.
- **Drag-to-pan** — click and drag anywhere on the player to look around. ~0.2° per pixel, matches DeoVR convention. Pitch clamps to ±85° so you can't roll past the pole. Movement under 6px is treated as a click and toggles play/pause.
- **Double-click** — recenters the view (yaw and pitch back to 0).
- **Shift+Arrow keys** — pan ±10° per press from the keyboard.
- **Recenter view** button inside the panel — same as double-click.

All settings (projection, eye, FOV, yaw, pitch) persist per-video. The renderer uses zero-copy texture upload on hardware-decoded sources (Windows / Linux Chromium), so playback cost is essentially unchanged from native playback. Apply-to-folder copies the entire config including FOV and pan — useful when a studio's whole rip pack uses identical encoding.

**What's still "Coming soon"**: equirect-360, fisheye-190°/200°, MKX200, RF52, EAC. Listed disabled in the dropdown. Will land in Phase 2b once user demand justifies the per-projection math validation.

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
