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

Kebab menu (⋮) → "Associate Funscript" opens the association modal with three modes:

### Single Axis

The default. One funscript drives all connected devices.

- Shows fuzzy-ranked suggestions from your library
- Browse fallback for files outside the library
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

**Setup:**
1. Select "Multi Axis" radio
2. Each axis has a searchable dropdown populated from your library
3. Auto-detected companions are pre-filled
4. "Use Buttplug.io for vibrations" checkbox routes the vib axis to vibrate devices

All axes are loaded and routed to devices based on their axis assignment in the connection panel.

### Custom Routing

For assigning completely different funscripts to different devices — the most flexible option.

**Use case:** You have 2 scripts from a creator (one for stroker, one for vibrator) and 2 devices. Each should play its own script.

**Setup:**
1. Select "Custom Routing" radio
2. **Main route** (★) — pick a device and script. This supports variations.
3. Click **"+ Add Route"** for additional device/script pairs
4. Each route has a device dropdown (all ever-connected devices listed) and script picker (fuzzy search)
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

Settings → Playback → **Default Playback** has a Single/Multi toggle:

- **Single axis (default)** — videos with companion files are loaded as single-axis until you explicitly switch in their Associate Funscript modal.
- **Multi-axis when available** — FunSync auto-assigns multi-axis playback to every video with detected companion files (twist, surge, etc.). One-shot promoter: switching back to Single does NOT revert already-promoted videos.

Useful if your library is mostly multi-axis and you'd rather opt-out per-video than opt-in. The confirmation dialog when toggling on tells you how many existing videos will be affected.

## Drive Letter Migration

If your external drive mounts with a different letter (E: → F:), FunSync automatically migrates associations by matching filenames. No manual re-association needed.
