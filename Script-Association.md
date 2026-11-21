# Script Association

FunSync supports three modes for associating funscripts with videos.

## Auto-Detection

FunSync automatically pairs scripts by filename:
- **Exact match**: `video.mp4` ↔ `video.funscript`
- **Fuzzy match** (98% threshold): catches minor name differences (resolution tags, formatting)

> **Much better in v0.9.2.** Near-identical pairs used to score badly enough to bury the right answer, and the manual association list offered unrelated scripts. Four things changed: numbers are compared by value (so `Episode 02` matches `Episode 2` — previously `Episode 3` outscored it and the app confidently offered the **wrong episode**), accents are folded (`Café` = `Cafe`), release tags and VR boilerplate no longer dominate the score, and a script named for the scene now matches a video carrying release tags. `Scene.Name.2024.1080p.WEB-DL.x265-GROUP` against `Scene Name` went from 26 to 83.
>
> Worth knowing: scoring moved for **every** library, not only mis-matched ones, and auto-pairing uses the same path. If something pairs oddly after updating, that is worth reporting.
- **Same-directory preferred**: if both are in the same folder, they pair even without global uniqueness

## Manual Association

Open the video's options (the **⋮** on its library card) → **Script** → **Change…** (or **Associate Funscript** when it has none yet). That opens the **Associate Funscript** window with three modes: **Single Axis**, **Multi Axis** and **Custom Routing**. See [[Video Options#script]] for everything else in the Script section: variations, embedded axes, **Unpair** and **Locate**.

To give several videos the same script at once, select them in the library and use **Assign Script** in the selection bar.

### Single Axis

The default. One funscript drives all connected devices.

- Shows fuzzy-ranked suggestions from your library. If no script is named like the video, it lists every script in the video's folder instead
- **Browse...** for files outside the library
- **Search EroScripts...** to find and download a script for this video on the spot (see [[EroScripts Integration]])
- Current script info shown at top (with remove button)
- **Variations section** at the bottom for managing alternate scripts

### Multi Axis

For TCode companion files that follow the naming convention:
- `video.surge.funscript` → L1 (forward/back)
- `video.sway.funscript` → L2 (left/right)
- `video.twist.funscript` → R0
- `video.roll.funscript` → R1
- `video.pitch.funscript` → R2
- `video.vib.funscript` → V0
- `video.suck.funscript` → suction (since v0.9.2; see [[Device Setup]] for the T-Code channel notes)

**Setup:**
1. Select "Multi Axis" radio
2. Each axis has a searchable dropdown populated from your library
3. Auto-detected companions are pre-filled
4. "Use Buttplug.io for vibrations" checkbox routes the vib axis to vibrate devices

All axes are loaded and routed to devices based on their axis assignment in the connection panel.

**Axes embedded in the main script**: some scripts carry their extra axes inside the main `.funscript` file. The library card shows a multi-axis badge for them ("Multi-axis — N axes embedded in the script"), and the video's options → **Script** → **Extract embedded axes (N)…** saves them as companion files, without having to play the video first. The script editor lists embedded axes too. Merged *funscript 2.0* files are read as the format describes, but have not been tried with a real file yet.

### Custom Routing

For assigning completely different funscripts to different devices — the most flexible option.

**Use case:** You have 2 scripts from a creator (one for stroker, one for vibrator) and 2 devices. Each should play its own script.

**Setup:**
1. Select "Custom Routing" radio
2. **Main route** (★) — pick a device and script. This supports variations.
3. Click **"+ Add Route"** for additional device/script pairs
4. Each route has a device dropdown (all ever-connected devices listed), a script picker (fuzzy search) and a **Test** button that fires a short pulse so you can confirm which device is selected
5. Click **Save**

**How it works:**
- Main route → L0 axis (heatmap, editor, variations)
- Additional routes → synthetic axes (CR1, CR2, etc.)
- Each device only receives commands from its assigned script
- Unassigned devices stay silent (no fallback to main script)

**Device list:** Populated from ALL devices that have ever connected — Handy, Buttplug devices, TCode, Autoblow. You don't need devices connected to set up routing.

**Persistence:** Custom routing configs are saved per-video and survive app restarts, drive letter changes, and device reconnections.

## Switching Modes

When switching from a more complex mode to a simpler one (e.g. Custom Routing → Single Axis), a confirmation dialog warns that the existing config will be replaced.

## Default Playback: Multi-axis when available

**Settings → Playback → Multi-Axis → Default playback**:

- **Multi-axis when available (default)** — FunSync auto-assigns multi-axis playback to every video with detected companion files (twist, surge, etc.). One-shot promoter: switching back to Single does NOT revert already-promoted videos; use **Change…** on a video to undo it there.
- **Single axis** — videos with companion files are loaded as single-axis until you explicitly switch them in the Associate Funscript window.

Multi-axis is the default for new installs since v0.10.0. An install updated from an earlier version may keep the value it had: check the setting if your companion files play single-axis. The confirmation when switching to Multi-axis tells you how many existing videos will be affected.

## A missing script never removes the pairing

A pairing you made is never removed just because its script cannot be found right now (an unplugged drive, a renamed folder). The video's options say **Script not found** and offer **Locate**, which opens the file picker where the script should be. While your chosen script can't be read, the video plays its own same-name script, if it has one, and your pairing is kept.

## Drive Letter Migration

If your external drive mounts with a different letter (E: → F:), FunSync automatically migrates associations by matching filenames. No manual re-association needed.
