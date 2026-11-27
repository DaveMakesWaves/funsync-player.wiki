# Player

The video player is the core of FunSync — custom controls, heatmap seek bar, device sync, and more.

## Controls

- **Play/Pause**: Space or K key, center overlay click
- **Seek**: click the seek bar (hover for a thumbnail preview); Left/Right arrows ±5 s, J/L ±10 s, Shift+Left/Right one frame
- **Volume**: Up/Down arrows, click volume icon to mute
- **Fullscreen**: F key, F11, or double-click video
- **Replay**: When video ends, play button becomes a replay icon — click or press Space to restart

Controls auto-hide after 1.5 seconds of mouse inactivity during playback.

### Opening a video

A video you open from the library loads **paused**, so a single click never sets a device moving on its own. Three settings in **Settings → Playback → Playback** change how a video opens:

- **Start playing on open** (off by default): play straight away instead of loading paused.
- **Open videos fullscreen** (v0.10.0, off by default): start in fullscreen when you play a video from the library. Escape leaves fullscreen as usual.
- **Remember playback speed** (off by default): keep the current speed for the next video, instead of starting each one at 1×.

### The ⋮ menu

The **⋮** in the player controls holds: **Playback speed**, **VR Format…** (VR videos only), **Loop video** (also **Shift+L**; a small chip shows while it is on), **Script timeline** and **Heatmap strip** (the overlays below), **Device simulator**, **Picture-in-Picture**, **Pop out player**, **Keyboard shortcuts** and **Fullscreen**.

## Heatmap

The progress bar shows a color-coded heatmap of the funscript when loaded:
- **Blue**: slow movements
- **Green/Yellow**: medium speed
- **Red**: fast movements

The heatmap is visible before first play (preview mode) and on seek bar hover. Hidden during active playback to keep the UI clean.

### Script timeline and heatmap strip

Two optional overlays, switched on from the player's **⋮** menu: **Script timeline** (the script's line scrolling past a cursor, like a small editor view) and **Heatmap strip** (the heatmap as a strip over the video, in the same colours as the seek bar since v0.10.0).

In **Settings → Playback → Playback**: **Overlay opacity** sets how solid both look (default 80%), and **Playhead on the heatmap strip** (off by default) draws a line on the strip at the current position.

**Under the video (v0.11.0):** **Settings → Playback → Timeline and heatmap → Under the video** puts both below the picture instead of over it, so the whole picture stays clear (the video gets a little smaller).

## Thumbnail Preview

Hover over the seek bar to see a live thumbnail preview of the video at that position, with the script's strokes at that point under it (v0.11.0). Uses a separate video decoder element with 150ms throttle to avoid playback stuttering.

**Frame strip (v0.11.0):** **Settings → Playback → Frame strip on the seek bar** (off by default) draws a row of frames from the video along the top of the seek bar, so you can see where to jump.

## Subtitles

- Drag-and-drop `.srt` or `.vtt` files onto the player
- Or pair one from the video's options (⋮ on its library card) → **Subtitles** → **Associate Subtitle**
- SRT files auto-converted to WebVTT for HTML5 compatibility
- Subtitle badge (orange captions icon) appears when subtitles are loaded
- **Subtitles inside the file (v0.11.0):** a video with no subtitle file beside it uses the subtitles inside it (MKV and MP4), in the player, the pop-out and on the phone

## Audio files and videos FunSync can't play

*v0.11.0.*

- **An audio file** (mp3, m4a and so on) shows a tile with its name instead of a black screen, and its script plays as usual.
- **A video in a codec Chromium can't decode** (HEVC 4:4:4, MPEG-4 Part 2 and others) offers **Convert to play**. FunSync makes a playable copy and plays that; your own file stays as it is. The copies are listed under **Settings → Data & privacy → Converted copies**, where you can clear them.

## A-B Loop

1. Press **A** to set loop start point
2. Press **B** to set loop end point
3. Video loops between A and B continuously
4. Press **Escape** to clear the loop

## Chapters & Bookmarks

If a funscript carries chapter or bookmark metadata (as many scripters embed), FunSync surfaces it on the seek bar: chapter segments with hover tooltips showing their names, click to jump. Bookmarks appear as markers and also show as lines in the [[Script Editor]]. No configuration — it appears automatically when the loaded script has the metadata.

Keys: **,** and **.** jump to the previous / next chapter; **Shift+B** and **Ctrl+B** to the previous / next bookmark.

With [[Stash]] linked, the scene's **Stash markers** show on the chapter strip too, named "Stash marker: …".

## Pop-out & Mini Player

The player can detach into its own window (browse the library while it plays on another monitor), and with **Keep playing while browsing** on (Settings → Playback; off on new installs), leaving the player view mid-playback docks the video into a corner mini player instead of stopping. Both on their own page: [[Pop-out and Mini Player]].

## Orgasm Switch

Hold **X** to swap all connected devices onto a looping finisher (a script or a pattern), release to snap back — see [[Orgasm Switch]] for setup and the press-to-finish mode. Hold **Z** to stop every device while the video plays on — see [[Edge Hold]].

## Funscript Badge

Shows in the player controls when a funscript is loaded:
- Hover for tooltip showing filename, action count, duration
- With multi-axis: lists all axes and their scripts
- With custom routing: shows all device→script assignments (★ marks main)

## Variant Selector

Appears next to the funscript badge when multiple script versions exist:
- Click to open dropdown of available variants. Each is named after its script, the main one is marked *main*, and the one playing is highlighted
- V key cycles forward, Shift+V backward
- "Manage variations..." for rename/delete

## Device Simulator

Press **D** (or use **⋮ → Device simulator**) to toggle the device simulator overlay — a real-time vertical bar showing:
- Current stroke position (0-100)
- Speed indicator
- Visual representation of what the device is doing

Useful for verifying sync without a physical device connected.

**v0.9.2:** it now shows what is actually being *played*, not what the script says. It previously drew the authored script, so during a gap it slid flatly down while your devices were stroking [[Gap Filler]] patterns, and during an [[Orgasm Switch]] finisher — which runs on its own clock — it showed nothing meaningful at all. Restyled after OpenFunscripter in FunSync's colours, with **Device simulator opacity** in **Settings → Playback → Playback** (default 80%).

It still shows *raw* positions, untransformed by per-device settings: range, floor/ceiling, invert and Safety Cap all differ per device, so with several connected there is no single honest value to draw.

**v0.11.0: the 3D simulator.** It is OpenFunscripter's 3D simulator shape in FunSync's colours, and it shows every axis that plays (twist, roll, pitch and so on). Drag it to move it, drag a corner to resize it, turn it with its knob, and right-click it for **Front / Side / Above** views, **Direction** and **Colour**.

## Aspect Ratio

Press **R** to cycle through aspect ratio modes (fit, fill, stretch, etc.).

## Playback Speed

Three ways to change it:

- **Keyboard:** `<` (Shift+,) step down · `>` (Shift+.) step up
- **Overflow menu** (`⋮` in the player controls) → **Playback speed** — the menu item shows the current rate inline, and clicking it opens the preset list
- **Speed chip** — when you're not at 1×, a small `1.5×` (etc.) chip appears in the badge cluster next to the funscript/subtitle badges. Click it to open the same preset list, or to drop back to 1×

Presets: `0.25× · 0.5× · 0.75× · 1× · 1.25× · 1.5× · 1.75× · 2×`

The chip is **hidden at 1×** so the controls bar stays clean during normal-speed playback. It only surfaces when you're in a non-default state — that's how you can tell at a glance whether you're at normal speed without scanning a permanent indicator.

Speed resets to 1× whenever you load a new video (unless **Settings → Playback → Remember playback speed** is on), and audio is pitch-corrected automatically by the browser.

**Device sync at non-1× speeds:** The Handy switches from HSSP (cloud-scheduled) to HDSP (positions sent as the video plays) automatically — the cloud schedules HSSP at 1.0× regardless of your video, so this is the only way to follow rate changes. **Fixed in v0.10.0:** from v0.8.0 to v0.9.2 the Handy stopped at any speed other than 1×. Buttplug.io, TCode and Autoblow devices follow the rate natively. Funscript timing stays matched at every rate: the engine follows the video's own clock rather than wall-clock time.

## VR Flatten (watch VR on a flat screen)

Press **Shift+R** to crop a side-by-side or top/bottom VR video down to a single eye and scale it back to the full player. Useful when you want to watch a VR-encoded file on your monitor without a headset.

State cycles **Off → Left/Top eye → Right/Bottom eye → Off** and the choice is remembered per-video — reopen the same file later and it restores automatically.

- Stereo packing is detected from the filename (`_LR`, `_180x180_3dh`, `_TB`, etc.). If nothing is detected, a toast says **"No VR stereo packing detected on this video"** and nothing changes.
- A mono (single-eye) 180 video is left whole: since v0.10.0 Shift+R no longer halves it.
- Fisheye / equirect / MKX / RF52 / EAC files are deliberately skipped — flattening those needs 3D unprojection, not just a crop, so the quick toggle is a no-op on them (a WebGL pipeline for these is queued as Phase 2).
- Implementation is a CSS transform on the video element, so there's no decoder cost — toggling is instant and doesn't affect playback.

### VR Format panel (manual override)

When auto-detection misses, open the **VR Format** panel:
- **Player overflow** (`⋮` in the player controls) → **VR Format…** *(shown for videos the app counts as VR, including square over-under files since v0.10.0)*
- **Library**: the video's options (`⋮` on a library card) → **VR** → **VR Format…** (see [[Video Options]])

The panel lets you set per-video:
- **Projection** — pick from Flat (not VR), the four planar stereo packings (SBS half/full, TB half/full), or the disabled "Coming soon" spherical entries (fisheye / equirect / MKX / RF52 / EAC — Phase 2).
- **Eye** — Left/Right (SBS) or Top/Bottom (TB).
- **Zoom** — 1.0×–4.0× uniform magnification, the same value as the Ctrl+scroll / pinch gesture below. Move the slider and the video zooms; zoom with the gesture and the slider follows. (Before v0.9.2 this slider drove a one-axis packing correction, so raising it stretched the picture sideways instead of magnifying it. Any value you had set is preserved and still applied, it just no longer has a control.)
- **Reset to auto** — clears the per-video entry; auto-detection takes over again.
- **Apply to all in folder** — copies the current configuration to every other video in the same folder. Non-recursive. Shows a confirmation with the count and how many existing per-video settings will be overwritten.

When you change anything in the panel, the current video updates live. Settings persist across app restarts. The lightweight VR / Flat choice in the video's options (**VR → This video is**: Automatic, VR or Flat) still exists for users who only want to fix the library filter; the VR Format panel takes precedence when both are set.

### Zooming a VR video (v0.9.2)

Watching VR on a flat screen usually means you want a closer look. Zoom works directly on the video:

- **Ctrl+scroll**, or **pinch on a trackpad** — these are the same thing to the app, so either works with no setup
- **Ctrl+=** and **Ctrl+-** if you would rather use the keyboard
- **Ctrl+0** resets
- **= and -** with no Ctrl (v0.11.0), and the numpad's **+** and **-**: one hand on the keyboard is enough. Pick other keys in **Settings → Keyboard → VR zoom keys**; a key the player already uses is refused, with the reason.

These three keys zoom the video only while a VR video is open in the player. Everywhere else they change the **interface size** (Settings → Appearance → Interface size); v0.9.2 had taken them for VR zoom everywhere, and v0.10.0 gave them back.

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
- **Rotate 180°** — for footage from a camera rig mounted upside down.

**v0.11.0:** before this release every fisheye 180 video was drawn upside down and mirrored, so Rotate 180° left its text reading backwards. Fisheye is the right way up now, and the update switched off any Rotate 180° set on a fisheye video to get around it (once; a Rotate 180° you set afterwards stays).

All settings (projection, eye, FOV, yaw, pitch) persist per-video. The renderer uses zero-copy texture upload on hardware-decoded sources (Windows / Linux Chromium), so playback cost is essentially unchanged from native playback. Apply-to-folder copies the entire config including FOV and pan — useful when a studio's whole rip pack uses identical encoding.

**What's still "Coming soon"**: equirect-360, fisheye-190°/200°, MKX200, RF52, EAC. Listed disabled in the dropdown. Will land in Phase 2b once user demand justifies the per-projection math validation.

## The queue beside the video

*v0.11.0.* Open the queue panel and press its dock button (**Dock beside the video**): the queue sits beside the picture instead of over it, and the video gets a little smaller.

## Screenshot

Press **S** to capture the current frame as an image.

## Info Overlay

Press **I** to toggle the info overlay showing video metadata (resolution, codec, etc.).

## Up Next (autoplay countdown)

When a video reaches its trailing edge (the last action, or end-of-file if there's no funscript), an **Up Next** card slides in showing the next video in the queue plus a countdown.

- **Show countdown card** (default): the countdown ticks down (3-20 s, default 10), then moves on to the next video. Hover the card to pause the countdown; click × or press Esc to dismiss it.
- **Off**: the card never appears.

Configure in **Settings → Playback → Up Next**. In the same group:
- **Auto-play the next video** (off by default): when Up Next or the queue moves on by itself, start the next video playing instead of loading it paused. Pressing **N** / **P** or a next / previous button always plays.
- **Random script variation**: see [[Script Variations]].
 The next-video selection respects the current playlist / category / collection context, so playing from a playlist queues the next playlist entry; playing from "All Videos" queues the next library video. **N** and **P** follow the videos you added with **Add to queue** first. In a playlist, when the next video has a saved position, the card offers **Resume** or **Start over** (see [[Playlists]]).

## A video that will not play

If a video cannot be played, FunSync shows one message naming the file, and puts the reason in the log (main.log). A video whose picture cannot be decoded (HEVC 4:4:4, for example) says so since v0.10.0, instead of playing sound over a black screen. See [[Troubleshooting#video-playback]].

## Backend status

If the Python backend dies mid-session (crash, OOM, killed externally), a banner appears at the top of the window: **"Backend not responding"** with **Restart Backend** + **View Logs** buttons. The poll runs every 5 seconds. Most features survive — playback continues — but thumbnails / metadata / VR server stop working until the backend is back.
