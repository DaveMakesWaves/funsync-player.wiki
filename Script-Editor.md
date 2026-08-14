# Script Editor

FunSync includes a built-in OFS-style funscript editor. Toggle with the **E** key or the editor button in the player controls.

## Overview

The editor shows an action graph below the video with a centered playhead. Actions are displayed as dots connected by Fritsch-Carlson monotone cubic splines (same interpolation visual as the actual device output).

## Toolbar

| Button | Function |
|--------|----------|
| Script selector | Switch between scripts (multi-axis/custom routing) |
| Undo / Redo | Ctrl+Z / Ctrl+Y (100 steps) |
| Delete | Remove selected actions |
| Cut | Cut selected to clipboard |
| Invert | Flip selected actions (100-pos) |
| Simplify | RDP simplification (reduce point count) |
| Modify dropdown | Half/Double Speed, Reverse, Remap Range, Offset Time, Remove Pauses, Generate Pattern |
| Metadata | Edit script metadata (creator, description, etc.) |
| Bookmark | Add bookmark at current position (B key) |
| Fill Gaps | Fill empty sections with generated patterns |
| Waveform | Toggle audio waveform overlay (W key) |
| Beats | Generate actions from beat detection |
| Zoom In/Out/Fit | +/- keys or buttons |
| Speed | Playback speed (0.25x - 2x) |
| Save | Ctrl+S (manual save) |
| Autosave | Checkbox + status indicator |
| Snap | Snap action timestamps to 30fps frame grid |

## Placing Actions

The editor canvas needs focus before keyboard shortcuts work — it auto-focuses when the editor opens, but if you click off it (e.g. into the player controls) you can click back onto the canvas to restore focus. The active editor canvas has a subtle outline.

**Numpad 0-9** (or the regular 0-9 keys) places an action at the current video playhead. Maps to round 10s, matching OpenFunscripter exactly:

| Key | Position |
|-----|----------|
| 0 | 0 (fully retracted) |
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |
| 4 | 40 |
| 5 | 50 |
| 6 | 60 |
| 7 | 70 |
| 8 | 80 |
| 9 | 90 |
| (none) | 100 (fully extended — placed via `9` and then bump up, or via Alt+Click at the very top) |

**Workflow — building a script from scratch:**
1. Open editor (E) and let it auto-focus the canvas.
2. Press a numpad key → action placed at the current frame.
3. Move the playhead (J/L for ±10s, **Left/Right for one frame**, **Ctrl+Left/Right for fast frame step** ~6 frames by default).
4. Press a numpad key → next action placed at the new frame.
5. Repeat.

**Tweak vs new placement** — the editor disambiguates intent automatically:

- If you press numpad **without moving the playhead** since your last placement, it tweaks the just-placed action's height (so you can quickly try positions: place at 5, see it's wrong, hit 7).
- If you press numpad **after seeking the playhead** to a different frame, it places a new action at the new frame.

So you never have to manually deselect — just move the playhead between placements.

**Alt+click** on an empty area of the canvas inserts an action at the click position (OFS-style). Useful for placing precisely without seeking the video first.

**Recording mode** — toggle with the recording button in the toolbar to insert actions live during playback at the actual playhead time, without pausing.

### Fast-scripting hotkeys

- **`Q`** — Alternating insert. Places an action at the playhead with the position flipped from the last existing action (≥50 → 0; otherwise → 100). Faster than toggling between numpad 1/9 manually.
- **`Home`** — Repeat last stroke. Duplicates the trailing two-action up-down pattern at the playhead, preserving delta-time and positions. The two new actions are selected so you can immediately nudge the whole stroke.
- **`Shift+B` / `Ctrl+B`** — Jump to next / previous bookmark (relative to the playhead). Seeks the video, recenters the graph, toasts the bookmark name.
- **`[` / `]`** — Step playback speed down / up one preset (`0.25 · 0.5 · 0.75 · 1 · 1.25 · 1.5 · 1.75 · 2×`).
- **`E`** — Equalize selected. Redistribute the *middle* actions in the selection evenly in time. The first and last `at` timestamps are preserved exactly so the pattern's envelope doesn't drift. No-op for selections under 3 actions.
- **`End`** — Move single-selected action to the playhead. Useful for nudging a just-placed action that landed slightly off. No-op when 0 or 2+ are selected.
- **`Ctrl+Alt+Left` / `Ctrl+Alt+Right`** — Select everything strictly before / after the playhead. Replaces the current selection. Great for "delete everything after this point" or "equalize the second half."

## Navigation (OFS-style arrow keys)

The arrow keys follow OFS conventions: **horizontal = playhead time**, **vertical = action selection**, **Shift = "edit selected" instead of move playhead**.

- **Left/Right**: Step one video frame
- **Ctrl+Left/Right**: Fast frame step (default 6 frames — set `editor.fastStepFrames`)
- **Up/Down**: Select previous / next action and seek video to it
- **Ctrl+Up/Down**: Same, but considers action timestamps from every loaded multi-axis script (so you can hop to a Roll/Pitch action even while editing L0)
- **Shift+Left/Right** (with selection): Move selected action(s) by ±1 frame in time
- **Ctrl+Shift+Left/Right** (with selection): Move selected action(s) by ±N frames in time
- **Shift+Up/Down** (with selection): Nudge selected position ±5 (coarse)
- **Ctrl+Shift+Up/Down** (with selection): Nudge selected position ±1 (fine)
- **Double-click**: Seek video to that time
- **Scroll wheel**: Zoom in/out
- **Shift+Scroll**: Pan left/right
- **Middle-click drag**: Pan

> **Shift on its own with no selection** falls through to plain frame-step, so it's not a dead key.

## Selection

- **Click action**: Select it
- **Ctrl+Click**: Add to selection
- **Shift+Drag on dot**: Move selected actions
- **Rubber-band**: Drag on empty area to select range
- **Ctrl+A**: Select all
- **Escape**: Clear selection

## Modifiers

Access via the Modify dropdown:
- **Half Speed**: Half as many strokes across the same stretch of video
- **Double Speed**: Twice as many strokes across the same stretch of video
- **Reverse**: Reverse action order
- **Remap Range**: Scale positions to new min/max
- **Offset Time**: Shift all timestamps by N ms
- **Remove Pauses**: Collapse gaps between action groups
- **Range Extend**: Stretch or compress the selection in time by a scale factor
- **Generate Pattern**: Sine, sawtooth, square, triangle, escalating, random
- **Export Heatmap PNG…**: Render the script's heatmap to a 1200×80 image (matches the player's progress-bar strip exactly) and download as a `.png` next to the funscript stem name.

**About Half and Double Speed (fixed in v0.9.1).** Both work in *movements* and keep the selection covering the same span of time — they change how much happens in that time, not where it sits on the timeline. Before v0.9.1 they were broken in opposite ways: Double Speed added points without changing the motion at all, so it did visibly nothing, and Half Speed thinned the script in a way that flattened alternating up/down patterns into a dead line. If you tried these on an earlier version and concluded they did not work, they now do. A selection too short to lose a movement without going flat is returned untouched rather than ruined.

### Simplify modal

The **Simplify** toolbar button opens a modal with an epsilon slider (0.1–20, step 0.1) and a live preview line: *"Will remove N of M points (keep K)"*. The preview updates as you drag — pick the right epsilon for your script before committing. Applies RDP simplification when you click Apply.

## Multi-Script Editing

When a video has multi-axis or custom routing configured, a **script selector dropdown** appears in the toolbar. Switch between scripts without leaving the editor.

- Undo history is cached per script (switch away and back — history preserved)
- Save writes to the correct file for whichever script is selected

## Snap-to-Frame

When the "Snap" checkbox is enabled (default), inserted actions snap to the nearest 30fps frame boundary. This prevents sub-frame timing jitter.

## Live Device Preview

When placing or moving actions via numpad, FunSync sends an HDSP position command to The Handy so you can feel the position in real-time while editing. Only works when the sync engine is NOT actively playing (avoids conflicts).

## Waveform & Beats

Three independent audio-analysis overlays on the action graph — turn on whichever combination helps:

- **`W`** — Audio waveform (single band). Mirrored amplitude trace behind the action graph.
- **`Shift+W`** — Multi-band waveform. Splits the audio into three stacked traces (Low 40–250 Hz / Mid 250 Hz–3 kHz / High 3–12 kHz) with band-specific tints (purple / teal / amber). Voice fundamentals show up in mid, slap transients spike in high, body/impact in low — strong visual signature for audio scripting.
- **`V`** — Voice-activity track. A thin coloured strip at the top of the draw area that lights up wherever speech is happening. Energy-based stopgap today; a silero-vad backend swap is queued for better accuracy.
- **Beats button** — Spectral-flux onset detection, then generate actions at detected beats with configurable mapping styles (alternating / sine / energy).

All three can be on at once. Waveform extraction is async — progress shows in the editor status bar; subsequent toggles on the same video are instant from the in-memory cache.

## Saving

- **Ctrl+S**: Manual save to disk
- **Autosave**: When enabled (checkbox), saves 1 second after each change
- After save: actions reload into the engine, heatmap updates, Handy re-uploads the script
- If no file path exists, a Save As dialog appears
